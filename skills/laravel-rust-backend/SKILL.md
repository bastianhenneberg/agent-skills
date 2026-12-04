---
name: laravel-rust-backend
description: Backend patterns and traps for Laravel for Rust apps beyond the starter skills — i64 ids (not the starter's u64), one action per operation shared by handler, console and MCP, one way per thing, model updates that leave memory stale, transactions that swallow everything, input structs without serde(flatten) and transforms that only run on Valid<T>, runtime module switches via feature flags, per-user language and texts outside a request, mail and job timeouts (lettre, spawn_blocking), private types in package handlers, and running the built-in WebSocket server. Use when writing handlers, actions, models, migrations, input structs, feature flags, localisation, mail, jobs or console commands.
---

# Laravel Rust: backend patterns and traps

Checked against **laravel-rust 0.1.5**. Base: the framework skills `writing-laravel-rust-apps`,
`database-and-models`, `validation-and-input`, `queues-and-workflows`, and the bundled docs
(`.agents/skills/writing-laravel-rust-apps/scripts/docs-path.sh`). Never guess an API from Laravel PHP.

## 0. Code is written for people to read and check

Laravel's whole spirit is code a person reads once and understands — to check what it does, not only to run it. Hold
Rust code to the same bar; a reviewer must be able to verify a rule by reading, without running a debugger.

- Name things after the domain (`actions::users::invite`, `may_remove_own_rights`), not after the mechanism
  (`process`, `handle_data`, `Manager`, `utils`).
- Short functions that read top to bottom like the steps of the operation; early returns over nested `match`/`if`.
- The framework's expressive forms over hand-rolled plumbing: `route!`, `redirect!`, `props!`, `invalid!`,
  `abort_if`, `Valid<T>` — the same words the docs and the next reader use.
- No clever generics, macros or trait layers for a single caller; repeat two lines rather than hide them.
- Comments only for a non-obvious *why*. If code needs a comment to say *what* it does, rename or split it.

```rust
// readable — every line is a step of "invite a user"
pub async fn invite(input: InviteUser) -> laravel::Result<User> {
    let user = User::create_invited(&input).await?;
    mail::to(&user).send(Invitation::new(&user)).await?;
    Ok(user)
}
```
Wrong: a generic `ResourceService<T, R: Repository>` with one implementor; a `process()` that does five things.

## 1. Ids are `i64` — the starter's `u64` is wrong for us

**Contradiction:** since 0.1.5 `laravel new --rust` generates `User::id: u64`, and the framework skills' examples use
`u64` (community PR laravel/rust#129, template only). **Rule:** primary and foreign keys stay `i64`.
**Why:** `docs/models.md` still names `i64` for auto-increment keys; Postgres has no unsigned `bigint`; switching
touches every model, test and package API for no gain. Re-evaluate only when the framework docs themselves move to
`u64`. When you sync a new starter, don't take this change over.

## 2. One action per operation, one way per thing

### 2.1 Logic lives in an action, never only in a handler

Handlers, console commands, jobs and MCP tools call the same `src/actions/<domain>.rs` function, which does
authorisation-relevant checks, validation that isn't on the input struct, the write and the follow-ups. Half in the
handler, half in an action means the second caller (console, MCP) skips half the rules. Policies and validation are
the same for every caller; check policy and record **before** validating input.

```rust
// handler
pub async fn update(Authenticated(me): Authenticated<User>, user: User, Valid(input): Valid<UpdateUser>)
    -> laravel::Result<Redirect> {
    actions::users::update(&me, user, input).await?;
    Toast::success("app.users.saved").flash()?;
    Ok(redirect!(users::index))
}
// console command and MCP tool call actions::users::update(&me, user, input) too.
```

### 2.2 A second way for the same thing is a bug waiting to happen

Our cleanliness review of a whole app found ~16 "second ways": toasts written three ways, a password check with and
without throttle, the same guard in middleware and in actions, URLs half from `route!` and half hard-coded, texts
translated half on the server and half on the client, the "can't remove your own rights" rule built twice — one copy
drifted and became a hole. **Rule:** before adding code, search for the existing way and use it; if two exist, remove
one in the same change. URLs always come from the server (`route!`).

### 2.3 Starter examples run in production until you delete them

The starter wires live examples: `example_middleware` on every web request, `schedule.command("inspire").hourly()`,
a private channel `example-channel` that returns `true` for everyone, `/api/version` revealing the framework version,
`ExampleEvent`/`handle_example`, a Sentry config stub, unused dependencies (`thiserror`, tokio `fs`). Remove them with
the first real feature. Diff reviews never see them — review the whole tree against the scaffold commit once
(`git archive <scaffold> | tar -x -C <tmp>`). See `laravel-rust-project-setup`.

## 3. Models and the database

### 3.1 A query update doesn't touch the model in memory

`update!(User::query().filter(..) { name, .. })` writes only to the database; `mail::to(&user)` afterwards still uses
the old name. And `update!(user { .. })` on a model writes only columns that differ from the in-memory state — with a
stale model, changes are silently dropped. After a conditional query update, set the fields you still use in memory or
reload the model.

### 3.2 Conditions of a write belong in its `WHERE`

See `laravel-rust-security` §3.3: `if` before `update!` races; filter in the query and check the row count.

### 3.3 A transaction takes everything with it

Inside `db::transaction` every query joins — also model queries not using `tx`, and the database cache, session and
queue stores. Nested `db::transaction` is a savepoint. Use it: "must not lock yourself out" = write the change
(`sync_roles`, …), then check the permission inside the same transaction and abort with `invalid!` — everything rolls
back. Simpler and more correct than re-computing rights up front. But a rate-limit hit inside a rolled-back
transaction is rolled back too.

### 3.4 Unique check + unique index

Validate uniqueness in the action **and** keep the unique index. Under concurrency the index wins and the loser gets a
database error — map it to the field error instead of a 500.

### 3.5 Migrations

Forward only; never edit a migration that ran anywhere shared — add a new one with a current timestamp. Put every
index the new queries need into the same migration. `truncate` refuses filtered queries since 0.1.5.

## 4. Input

- `#[laravel::input]` / `Validate` rejects `#[serde(flatten)]` (validation-macros, names.rs) — declare fields
  directly, or use a newtype.
- `#[transform(lowercase)]` and friends run only through `Valid<T>`, `ValidRequest`, `request.parse()`, `json()`,
  `Query<T>` — not through `serde_json::from_value` + `validate()` (e.g. in an MCP tool). Normalise in the action.
- Deserialize a settings struct directly instead of copying it field by field into an input struct.
- Framework convenience rules next to an app's own guarded check are a bypass (`current_password`, security §3.1).

## 5. Feature flags, modules, settings

- **Runtime switches, not Cargo features:** turn modules on per installation with a feature flag stored in the
  `features` table (`#[flag(name = "module.crm")]`, `feature::activate`/`deactivate`), switched by a super-admin page
  or console. Cargo features mean one build and deploy per customer and N test combinations, for a few MB.
  All migrations always run, so switching on is instant.
- One app-wide flag per package or module, nothing else (no `.env` switch next to it) — see `laravel-rust-packages`.
- `RequireFeature` answers **400**; a switched-off module should look like it doesn't exist → guard with your own
  check that aborts 404.
- A flag without a stored value gets its default resolved and **stored** on first check; `feature::all()` does this
  for every registered flag at once, so never call it on guest requests (`laravel-rust-performance` §2.1). Decide
  defaults deliberately. In tests a flag value is memoised for the whole test (`laravel-rust-testing` §2.2).

## 6. Mail, jobs and timeouts

### 6.1 Texts outside a request have no translator

`laravel_localization::Scope` is task-local and set only by the `DetectLocale` middleware. Console, jobs, scheduler
and MCP get `Scope::current() == None`, and `trans()` returns the key. Take the translator from the container:

```rust
pub async fn in_language_of<F: IntoFuture>(user: &User, work: F) -> F::Output {
    let (translator, supported) = match Scope::current() {
        Some(scope) => (scope.translator().clone(), scope.supported().unwrap_or_default().to_vec()),
        None => match (laravel::resolve::<Translator>().await, laravel::resolve::<Detector>().await) {
            (Ok(translator), Ok(detector)) => ((*translator).clone(), detector.supported().to_vec()),
            _ => return work.await,
        },
    };
    let locale = user.chosen_locale(&supported).unwrap_or_else(|| translator.default_locale().clone());
    Scope::new(translator, locale).with_supported(supported).run(work.into_future()).await
}
```
Mails go out in the **recipient's** language, not the sender's.

### 6.2 The user's language is a scope, not a cookie

Store the choice in `users.locale` (NULL = follow the browser). A middleware in the `web` stack before Inertia runs the
rest of the request in `Scope::new(scope.translator().clone(), locale).with_supported(..)` and sets
`Content-Language`; `trans()`, the Inertia `locale` prop and validation messages follow. Setting the `locale` cookie
instead fails: the web stack encrypts cookies while `DetectLocale` reads them raw, and a cookie is per device.

### 6.3 A library "timeout" is rarely a total timeout

The framework ships no SMTP transport; apps add one (e.g. lettre) as a custom driver in `src/support/`. What we learnt:
- lettre's async `timeout` covers only `TcpStream::connect`; greeting, TLS, AUTH and DATA have none. Wrap the whole
  send in your own limit — and prove it with a server that accepts and stays silent.
- An outer `tokio::time::timeout` around a **pooled** connection returns a half-used connection to the pool; the next
  mail reads the late reply and every answer is shifted.
- Without a pool, lettre sends QUIT inside the same future: a hanging QUIT turns an accepted mail into a timeout, and
  the retry sends it twice.
- `spawn_blocking` can't be cancelled: the job gives up, the thread keeps sending, the retry sends again. Socket
  timeouts bound each step, not the sum.
- Everything after the point of no return (SMTP "250 queued", commit, payment) must be bounded short and fit inside
  the **worker's** limit (laravel-rust-queue default 60 s), or success is reported as failure and repeated.

**Rule:** for work with a non-idempotent side effect, know what the library does on drop and after success, bound the
part whose failure justifies a retry, and test the server side: does the connection really end?

### 6.4 Mail layout and logs

Copied framework mail views (`resources/views/vendor/…`) must be diffed against each new framework version; the
default layout is English (`lang="en"`, footer) until you translate it. The `log` mailer writes recipients and bodies
into the log (`laravel-rust-security` §6).

## 7. Container types and packages

- `Inject<T>` in a `pub` handler of a package pulls `T` into the public API ("type is more private than the item").
  Keep `T` internal and call `laravel::resolve::<T>().await?` in the handler; the provider always registers an
  instance (an empty default if needed).
- A package that needs the app's user type stores a generic fn pointer (`actor::<U>` loading
  `request.user::<U>()`) from a builder like `keep_for_self::<U>()`, so its routes and handlers stay non-generic.

## 8. Console, scheduler, WebSockets

- Keep scheduled callbacks thin (call an action or dispatch a job) so they're testable without `schedule:run`.
- Declare every module in `lib.rs`/`mod.rs`: `#[job]`, `#[command]`, `#[listener]` are discovered only in compiled
  modules; a missing `mod` line silently disables them (`cargo shear` finds such files).
- The built-in WebSocket server (`<app> reverb:start`, laravel-rust-reverb 0.1.5) is documented as "for local
  development", but its core (HMAC-signed API with constant-time compare, connection/message/channel limits,
  back-pressure, graceful SIGTERM) holds for a single server without scaling. Missing is operations: logs only with
  `--debug`, no metrics, unsafe defaults (origins `*`, no rate limit). Set origins, rate limit, max connections and
  sizes explicitly, run under a supervisor bound to 127.0.0.1 with TLS at the proxy, probe `/up` and `connections`.
  Split "dev only" in docs into core vs operations by reading the source before deciding.

## Review checklist

- [ ] Reads like Laravel: domain names, short steps, framework forms, no single-use abstraction.
- [ ] `i64` ids everywhere, including new packages.
- [ ] Every operation in one action used by all callers; no second way left behind.
- [ ] No starter example code left running.
- [ ] Models reloaded or updated after query updates; write conditions in `WHERE`.
- [ ] Unique violations map to field errors; indexes in the migration.
- [ ] No `serde(flatten)` on inputs; normalisation in the action when not going through `Valid<T>`.
- [ ] Modules switched by runtime flags; disabled modules answer 404.
- [ ] Texts rendered outside requests use the recipient's language and a tested path.
- [ ] Side effects in jobs bounded in total, nothing slow after the point of no return.
