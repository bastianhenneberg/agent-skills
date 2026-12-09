---
name: laravel-rust-backend
description: Backend patterns and traps for Laravel for Rust apps beyond the starter skills — i64 ids (not the starter's u64), one action per operation shared by handler, console and MCP, one way per thing, model updates that leave memory stale, transactions that swallow everything, row locks for rules across rows (the last admin), enum columns that fail on unknown stored values, moving data out of old tables in a migration, input structs without serde(flatten), a left-out field means unchanged (never serde(default) on a bool), transforms that only run on Valid<T>, runtime module switches as an enum with typed feature flags, per-user language, the language of mail to someone who chose none, texts outside a request and plural messages (CLDR via ICU4X), mail and job timeouts (lettre, spawn_blocking), errors whose headers only exist after the response boundary (429 Retry-After), private types in package handlers, console commands (language scope, exit codes, &mut Console, no terminal, password links without a request), and running the built-in WebSocket server. Use when writing handlers, actions, models, migrations, input structs, feature flags, localisation, mail, jobs or console commands.
---

# Laravel Rust: backend patterns and traps

Checked against **laravel-rust 0.2.0**. Base: the framework skills `writing-laravel-rust-apps`,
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
`u64` (community PR laravel/rust#129, template only; unchanged in 0.2.0). **Rule:** primary and foreign keys stay
`i64`. **Why:** `docs/models.md` still names `i64` for auto-increment keys; Postgres has no unsigned `bigint`;
switching touches every model, test and package API for no gain. Re-evaluate only when the framework docs themselves
move to `u64`. When you sync a new starter, don't take this change over.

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

### 3.3 A transaction takes everything with it — but it doesn't serialise

Inside `db::transaction` every query joins — also model queries not using `tx`, and the database cache, session and
queue stores. Nested `db::transaction` is a savepoint. An `invalid!` inside rolls back everything written before it,
so a refusal never leaves half a change. But a rate-limit hit inside a rolled-back transaction is rolled back too.

**A rule across several rows needs a lock, not "write, then count".** Under Postgres' default isolation (READ
COMMITTED) each transaction counts the rows as they were before the other one committed. Two requests that each take
a different row away both see the other row still there, both commit, and nothing is left. Found in a review: two
super admins switching each other off at the same moment, or a super-admin service account switching off the last
human, left no active super admin. Lock the rows the rule is about first, in a fixed order, then count, then write:

```rust
db::transaction(async |_| {
    let active: Vec<i64> = db::table("users")
        .filter(col("is_super_admin").eq(true))
        .filter(col("is_active").eq(true))
        .order_by("id") // the same order in every caller, so two of them never deadlock
        .lock_for_update()
        .pluck("id")
        .await?;

    if active == [user.id] {
        invalid!(is_active => trans("validation.last_super_admin"));
    }

    update!(user { is_active: false }).await
})
.await?;
```

The second request waits on the lock; when the first commits, Postgres re-reads the locked rows and the second counts
without the one the first took. Put the check in one function and call it from every action that can take a row away
(switch off, revoke a right, delete), so form, JSON, MCP and console share it (§2.1). Lock only on saves that may take
something away (here: `is_active` false); every other save goes without the lock.

**Testing it:** a "race" test in `#[laravel::test]` that sends two requests through `task::map` runs them on one
connection, one after the other — it stays green without the lock and only proves the outcome. Prove the lock itself:
record the statements with `db::listen` and require `BEGIN` → the lock → `update`, with no `COMMIT` in between,
compared case-insensitively. Anchor the lock at both ends, as in `laravel-rust-testing` §6: `starts_with` on the
select and its table and filter, and `ends_with(r#"order by "id" asc for update"#)`. A bare `contains("for update")`
stays green for `for update skip locked` (skips the locked rows, so the count is wrong) and `for update nowait`
(fails instead of waiting); neither is the lock you meant. Counter-check by removing `lock_for_update`, then
`order_by`, then by appending `.skip_locked()` and `.no_wait()`: the test must go red each time. Touch the source file
before each run, or cargo tests the old build.

**One row locked against a foreign key — and the row that is gone after the wait.** Locking a parent row
`FOR UPDATE` makes every insert that references it wait: the foreign-key check takes `FOR KEY SHARE` on the parent,
which conflicts with `FOR UPDATE` but not with `FOR SHARE` (a `FOR SHARE` lock lets the insert through). That is how a
change to a role waits for someone being given it at the same moment (laravel-rust-permissions 0.2.1). Two traps:
- The locked row may be deleted while you wait. After the wait the select returns no row; code that ignores the
  result goes on with a deleted record — a later insert fails on its foreign key (500), a second delete "succeeds"
  without deleting anything. Check it:

  ```rust
  db::table("roles")
      .filter(col("id").eq(role.id))
      .lock_for_update()
      .pluck::<i64>("id")
      .await?
      .first()
      .or_abort(404)?; // deleted while this change waited for the lock
  ```
- The lock turns a rare race into a sure one: without it, the loser only failed when it hit the gap; with it, it
  always waits behind the delete and then hits it. Load-test with deletes in the mix (measured: 2 % of changes ended
  in 500 without the lock, 5 % with it, 0 after the check).

To see the other order live (the locker first), stop the locking transaction right after its lock from psql:
`begin; lock table <the table it writes next> in exclusive mode; select pg_sleep(3); commit;`. `EXCLUSIVE` lets its
plain selects pass and blocks its first write, so its row lock is held while the other side tries.

### 3.4 Unique check + unique index

Validate uniqueness in the action **and** keep the unique index. Under concurrency the index wins and the loser gets a
database error — map it to the field error instead of a 500.

### 3.5 Migrations

Forward only; never edit a migration that ran anywhere shared — add a new one with a current timestamp. Put every
index the new queries need into the same migration. `truncate` refuses filtered queries since 0.1.5.
Since 0.2 the migrations are declared once at module level — `laravel::db::migrations!(fn migrations =
"database/migrations");` — and registered with `.with_migrations(migrations())`. A migration that changes schema
the framework builds itself (`queue::tables!`, sessions, cache) must check what is there (`has_index`,
`has_column`): a fresh database may already have the newer shape.

**Moving data out of an old table** (a package replacing its own tokens with another package's, 0.1 → 0.2):
- One `INSERT … SELECT` per database (`tx.driver()` picks the SQL; wrap `format!`-built SQL in `AssertSqlSafe` and
  build it only from the file's own constants). Rows that can't move (an id already taken) are counted and logged
  with `tracing::warn!(left_behind, "…")`; so is every silent change of meaning ("never expired" → 365 days) — the
  operator learns it from the log, not from users. Log through `tx.after_commit(move || async move {
  tracing::warn!(…); Ok(()) })`, not directly: a migration that fails later rolls back, and a warning written
  before that reports a change that never happened. Test it: a run that fails at its end
  (`db::transaction(async |tx| { migrate(tx).await?; Err::<(), _>(laravel::abort(500)) })`) logs nothing.
- Say per database what holds: Postgres rolls DDL back with the transaction, MySQL commits every change of a table at
  once, so a failed upgrade there stays half done; sequence fixes written only for Postgres don't hold elsewhere.
  Write it under the package's limitations instead of promising it for all.
- Mark what moved when the new home treats it specially (here `issued_without_checksum = true`), so the special
  case covers those rows only and not every new row that looks alike.
- After explicit ids, set the Postgres sequence beyond the highest id the **old** sequence ever gave, deleted rows
  included (`pg_sequence_last_value(pg_get_serial_sequence('old', 'id')::regclass)`), or a new row takes the id of
  a revoked old one.
- Test it with real old data: reach the old migrations from the test with `#[path = "../database/migrations/…"] mod
  …;`, drop the new tables, rerun the old ones, insert rows exactly as the old version wrote them (hash scheme, ids
  from the sequence, a revoked one deleted as it did), migrate, then assert that each row does exactly what it did
  before — not more, not less — and counter-check by breaking the marking: the test must go red. Warnings are
  captured with a small `tracing::Subscriber` under `tracing::subscriber::set_default` (the test runtime is
  current-thread).

### 3.6 An enum column fails the whole model on a value it doesn't know

**Symptom:** after a variant is removed or renamed, loading the model fails ("unknown variant `lager`, expected
`manager` or `crm`"); for `User` that is a 500 at sign-in for everyone with the old value.
**Cause:** `#[derive(Enum)]` decodes the text through serde (`db::__decode_enum`); `Option<T>` only maps SQL NULL to
`None`, not an unknown string.
**Rule:** an enum column is right when every stored value stays valid (or each removal ships a data migration). For a
set that can shrink and where "unknown" has a harmless meaning (the module used last), keep the column as text and
read it through a lenient accessor, as for a locale:

```rust
pub last_module: Option<String>,

/// The module the user worked in last, unless no module carries that name any more.
pub fn last_used_module(&self) -> Option<ModuleName> {
    self.last_module.as_deref().and_then(ModuleName::named)
}
```

The text column doesn't change what input needs: a `#[laravel::input]` field of an enum type (the module in
`modules_switch`) still needs `#[derive(Enum)]` on the enum — that is what makes it validatable.

### 3.7 `is_in` binds one parameter per value — Postgres stops at 65 535

**Symptom:** a query with `Column::is_in(ids)` (or `col(..).is_in`) over a very long list fails with
`encountered unexpected or invalid data: PgConnection::run(): too many arguments for query: 65536`.
**Cause:** the query builder compiles `is_in` to `in ($2, $3, …)`, one placeholder per value; Postgres (and sqlx) take
at most 65 535 bound values per statement, and the query's other conditions count too. An empty list compiles to
`0 = 1`, and `db::any([])` matches no rows, so an empty list never means "all".
**Behaviour:** it fails closed: the error comes before the statement runs, so a `delete` removes nothing, not part of
the rows; no panic. Duplicate values count against the limit.
**Rule:** a public function that passes a caller's list of any length into `is_in` names the limit in its `# Errors`
(or works in chunks, and then no longer promises "one query"); remove duplicates before binding. Lists the size of a
page are far below it.

## 4. Input

- `#[laravel::input]` / `Validate` rejects `#[serde(flatten)]` (validation-macros, names.rs) — declare fields
  directly, or use a newtype.
- `#[transform(lowercase)]` and friends run only through `Valid<T>`, `ValidRequest`, `request.parse()`, `json()`,
  `Query<T>` — not through `serde_json::from_value` + `validate()` (e.g. in an MCP tool). Normalise in the action.
- Deserialize a settings struct directly instead of copying it field by field into an input struct.
- Framework convenience rules next to an app's own guarded check are a bypass (`current_password`, security §3.1).

### 4.1 In a change, a left-out field means unchanged — never `serde(default)` on a bool

**Symptom:** a JSON or MCP caller that only renames an account switches it off, or strips its roles.
**Cause** (found in a review and its re-check, 05.12.2026): `#[serde(default)] is_active: bool` turns a
missing field silently into `false`; a handler that reads a
missing `roles` as "none" does the same to lists. It was written so because an HTML form sends nothing for an
unticked box or an empty checkbox list — the browser's quirk leaked into the API every other caller uses.
**Rule:** in an update input, every field that may be left out is `Option<T>` (or `Sometimes<T>` when `null` must
mean "clear") with a doc line "Left out, it stays as it is"; the action resolves it with
`changes.is_active.unwrap_or(user.is_active)` and runs its checks ("can't deactivate yourself") on that effective
value. Don't reinterpret `None` in the handler — then "left out" means two things on one endpoint. Make the form say
what is unticked instead (`laravel-rust-inertia` §3.3). Logs record the effective value after the save, not the
`None` of the request. Test every way (form, JSON, MCP): left out stays, `false`/`[]` changes, a wrong type is 422.
In create inputs a default is fine when it is the safe one; say so in the doc line.

## 5. Feature flags, modules, settings

- **Runtime switches, not Cargo features:** turn modules on per installation with a feature flag stored in the
  `features` table, switched by a super-admin page, console or MCP. Cargo features mean one build and deploy per
  customer and N test combinations, for a few MB. All migrations always run, so switching on is instant.
- **A module's identity is an enum, its switch a typed flag.** Not `name: &str` plus
  `feature::find(&format!("module.{name}")).or_abort(500)` — a typo there is a 500 at runtime. Give each module its
  own `#[flag(name = "module.crm")]` (keep the stored name when refactoring, no migration needed) and reach it through
  an exhaustive `match` on `enum ModuleName`; a module without a switch then doesn't compile. Take the enum straight
  from the URL with `Params<ModuleName>`: an unknown name is a 404 before the handler runs. Implement
  `laravel::url::RouteParam` for it so `route!(update, module.name)` works, and keep a test that its `as_str` matches
  the serde name. `feature::find`/`AnyFlag` stays for names that really arrive as text (an admin form over arbitrary
  flags).
- One app-wide flag per package or module, nothing else (no `.env` switch next to it) — see `laravel-rust-packages`.
- `RequireFeature` answers **400**; a switched-off module should look like it doesn't exist → guard with your own
  check that aborts 404.
- A flag without a stored value gets its default resolved and **stored** on first check; `feature::all()` does this
  for every registered flag at once, so never call it on guest requests (`laravel-rust-performance` §2.1). Decide
  defaults deliberately. In tests a flag value is memoised for the whole test (`laravel-rust-testing` §2.2).

## 6. Mail, jobs and timeouts

### 6.1 Texts outside a request have no translator — and plurals follow CLDR

Localisation comes from our crate `laravel-rust-localization` (started as a copy of `laravel-localization` 0.1.0,
MIT). `laravel_rust_localization::Scope` is task-local and set only by the `DetectLocale` middleware. Console, jobs,
scheduler and MCP get `Scope::current() == None`, and `trans()` returns the key (it can't reach the translator
synchronously: built services resolve only asynchronously). Since 0.1.1 `locale()` outside a request is the app's
`APP_LOCALE`, not always English.

**Since 0.1.1 the package has Laravel's `HasLocalePreference`:** implement `PrefersLocale` on the recipient and wrap
the work in `in_locale_of(&user, async { … })`; the preference is matched like `Accept-Language` (`de-AT` finds `de`),
else the default. Use it instead of a hand-rolled helper like this (an app's own `in_language_of`):

```rust
pub async fn in_language_of<F: IntoFuture>(user: &User, work: F) -> F::Output {
    let (translator, supported) = match Scope::current() {
        Some(scope) => (scope.translator().clone(), scope.supported().unwrap_or_default().to_vec()),
        None => match (laravel::resolve::<Translator>().await, laravel::resolve::<Detector>().await) {
            (Ok(translator), Ok(detector)) => ((*translator).clone(), detector.supported().to_vec()),
            _ => return work.await,
        },
    };
    let locale = user.mail_language(&supported).unwrap_or_else(|| translator.default_locale().clone());
    Scope::new(translator, locale).with_supported(supported).run(work.into_future()).await
}
```
Mails go out in the **recipient's** language, not the sender's.

**Plural messages (0.2.0, built 05.12.2026, not yet published):** written as an object of CLDR forms plus exact
numbers, `{"=0": "Keine Rollen", "one": ":count Rolle", "other": ":count Rollen"}`, chosen with
`trans_choice(key, count, params)` / `Translator::choice` / `t_choice` in views; `Locale::plural_forms()` names the
forms a language needs. Each language must give exactly its forms, checked at load (error names file, key, language,
form). Not Laravel's pipe syntax: positional, own rule table, wrong for Polish or Arabic. The browser chooses with
`Intl.PluralRules` (the package's `js/choose.ts`); a key-parity test across languages must treat a plural object as
one leaf. ICU4X traps met on the way:
- Keeping an ICU4X object (`PluralRules`) in a service that requests share needs `icu_provider` with feature `sync`,
  or the middleware isn't `Send`/`Sync` (`Rc<Box<[u8]>>` in the error).
- `PluralOperands: FromStr` exists only under `icu_plurals`'s `datagen` feature; parse decimals with
  `fixed_decimal::Decimal::try_from_str` and convert `From<&Decimal>`. Build operands once in the count, not per call.
- Restricting ICU4X data to the app's locales (`ICU4X_DATA_DIR` + `icu4x-datagen`) applies to every ICU crate in the
  binary; with the framework's mix of ICU crates it doesn't build, and the cardinal table for all languages is only
  ~24 KB source (icu_plurals costs ~48 KB stripped in total). Not worth it.
- `Intl.PluralRules` rounds to 3 fraction digits by default (NumberFormat's `maximumFractionDigits: 3`); ICU4X
  reads every digit. So 1.0001 is `one` in the browser and `other` on the server (en), 2.0004 `few` vs `other`
  (pl). Create it as `new Intl.PluralRules(locale, { maximumFractionDigits: 100 })`, and put a number with 4+
  fraction digits into the cases both sides are tested against. Integers, negatives and 1.5-style decimals agree
  without it; numbers from 1e21 up differ anyway (JS writes them with an exponent).

### 6.2 The user's language is a scope, not a cookie — and the browser's language is no choice

Store the choice in `users.locale` (NULL = follow the browser). A middleware in the `web` stack before Inertia runs the
rest of the request in `Scope::new(scope.translator().clone(), locale).with_supported(..)` and sets
`Content-Language`; `trans()`, the Inertia `locale` prop and validation messages follow. Setting the `locale` cookie
instead fails: the web stack encrypts cookies while `DetectLocale` reads them raw, and a cookie is per device.

**Don't write the browser's language into `locale` at registration.** It then counts as the person's own choice: the
pages stop following the browser, and nobody can tell it from a real choice. But mail sent outside a request (a job,
the console, a reminder) has no browser to ask. Laravel's idea for that is `preferredLocale()` on the recipient; here
it is a column of its own:
- `users.mail_locale`, nullable, `#[serde(skip)]`, holding the language the browser asked for at registration and at
  the last sign-in — **only if the app offers it**, else NULL. Read it with the `Detector`: `Detected { locale, source }`
  has `source: None` when nothing the browser asked for is offered and the default was used; store `None` then.
- Mails pick: chosen `locale` > `mail_locale` > the app's default (`User::mail_language(&supported)`; a method named
  like the column clashes with the `#[model]` column constant, so give it another name).
- Sign-in updates it only when it changed (one `UPDATE` on change, none otherwise). Existing accounts keep what they
  have; no backfill.
- Tests: registration with an `en` browser stores `locale` NULL and `mail_locale` `en`, the mail goes out in English;
  choosing `de` later sends German; a browser language the app doesn't offer (`fr`) gives NULL and the default.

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
- **An access decision the application must make is a required method, not a default.** When another package's
  trait decides it with a default that allows (api-tokens' `may_grant` is `Ok(true)` unless implemented), an
  application that forgets it opens everything, the administration included. Add a required method on your own
  trait, answered with an exhaustive `match` over the enum (`fn may_reach(&self, area: Self::Area)`), and check it in
  addition everywhere the decision falls: issuing, offering and every request. Test with a holder whose default allows
  everything: a token carrying the closed ability still reaches nothing, and counter-check each place.
- A package that needs the app's user type stores a generic fn pointer (`actor::<U>` loading
  `request.user::<U>()`) from a builder like `keep_for_self::<U>()`, so its routes and handlers stay non-generic.
- **An error's headers exist only after the response boundary.** `laravel::Error::into_response()` returns an empty
  response with the error as a `PendingError` extension; the boundary renders body and headers (`Retry-After`,
  `X-RateLimit-*`) later, and the header accessor isn't exported. To answer a `429` in a body of your own (a JSON-RPC
  error, an MCP tool result with the seconds to wait), `error.downcast_ref::<laravel::rate_limit::TooManyAttempts>()`
  and read `retry_after()` (round up to whole seconds, at least 1, as the framework does) and `limit()`, then set the
  headers yourself. A plain `abort(429)` carries no readable wait time: say "try again in a moment", don't invent one.

## 8. Console, scheduler, WebSockets

- Keep scheduled callbacks thin (call an action or dispatch a job) so they're testable without `schedule:run`.
- Declare every module in `lib.rs`/`mod.rs`: `#[job]`, `#[command]`, `#[listener]` are discovered only in compiled
  modules; a missing `mod` line silently disables them (`cargo shear` finds such files).
- The built-in WebSocket server (`<app> reverb:start`, checked on laravel-rust-reverb 0.1.5) is documented as "for
  local development", but its core (HMAC-signed API with constant-time compare, connection/message/channel limits,
  back-pressure, graceful SIGTERM) holds for a single server without scaling. Missing is operations: logs only with
  `--debug`, no metrics, unsafe defaults (origins `*`, no rate limit). Set origins, rate limit, max connections and
  sizes explicitly, run under a supervisor bound to 127.0.0.1 with TLS at the proxy, probe `/up` and `connections`.
  Split "dev only" in docs into core vs operations by reading the source before deciding.

### 8.1 Console commands (checked on laravel-rust 0.2.0, building a "create the first admin" command)

- **A command speaks the installation's language only inside a scope.** Without it `trans()` prints keys (§6.1).
  Wrap the body once in a helper that runs it in `Scope::new(translator.clone(), translator.default_locale().clone())`
  (translator from `laravel::resolve::<Translator>()`), and test the command once per language with an app built
  `.with_envs([("APP_LOCALE", "en")])`.
- **Validation errors of an action arrive untranslated.** An input validated outside a request (`#[derive(Validate)]`
  plus `.validate().await?`) carries the framework's English default messages and keys. Translate the
  `InvalidInput` the same way the MCP tools do (one shared function, e.g. with `ValidationTranslator::with_templates`),
  print each message with `console.error` and end with exit code 1; let every other error through.
- **Exit codes are a `u8`, not `abort`.** `laravel::abort(1)` takes an HTTP status: the command still ends with 1,
  but prints a panic message "`1` isn't an HTTP status code" after your own. Return `laravel::Result<u8>` and
  `Ok(1)` on a refusal, `Ok(0)` on success. Test it: `.assert_exit_code(1)` plus
  `.assert_error_output_missing("panic")` — `assert_failed()` alone stays green with the panic.
- **`&Console` is not `Sync`.** An action that takes `&Console` makes the command's future non-`Send`, and the
  command doesn't compile. Take `&mut Console`. Because `Console` has no public constructor, an action parameter
  `_console: &mut Console` also proves at compile time "only a console command calls this" — a fitting guard for an
  operation that skips the browser's checks (the first super admin of a fresh server).
- **No terminal, no questions.** `console.ask(..).required(true)` fails without a terminal or with
  `--no-interaction` ("can't ask … without an interactive terminal", in English, from the framework). That is the
  right outcome for a command that would otherwise create something half-specified: ask for what is missing, and test
  that a run without a terminal creates nothing. In production `migrate` asks for confirmation and, without a
  terminal, prints "Command cancelled." with exit 0 — deploy scripts need `migrate --force`.
- **The audit actor: name the command yourself.** Call `act_as(&Actor::console("<command>"))` first in the command.
  laravel-rust-audit falls back to the framework's `host()`, but laravel-rust-console 0.2.0 sets it only for commands
  with `with_ticks`; for any other command the entry says just "console", without the name (1.2.12 said otherwise, a
  test matching `Actor::Console { .. }` hid it). Test the name:
  `matches!(&actor, Actor::Console { command: Some(c), .. } if c == "<command>")`.
- **A language scope of your own needs the offered languages too.** `Scope::new(translator, locale)` alone has no
  `supported()`, so code that stores a language only when the installation offers it (a `mail_locale` checked
  against `Scope::current()?.supported()`) silently stores nothing at the console. Add
  `.with_supported(laravel::resolve::<Detector>().await?.supported().to_vec())`.
- **The framework's `Passwords<U>` exists only inside a request** (a `FromRequestParts` extractor; its token key and
  HMAC are private, there is no `Password::createToken` counterpart). A console command can't make a reset token. A
  link made at the console needs a token of its own (random, stored only as SHA-256, single use in a transaction,
  bound to address and account, with an expiry); its redemption can still set the password through the framework's
  reset by minting and spending a reset token inside that request. Never take the password as a command argument: it
  lands in the shell history and the process list.
- **A package's commands speak the installation's language too.** A package has no `lang/` keys in the app, so
  write both texts side by side as its mails do and pick by `laravel_rust_localization::locale()` (outside a request
  the default locale, `APP_LOCALE`). Put numbers after a colon ("Sessions ended: 1") instead of building plurals.
  A command's doc comment is its description in `laravel list`: general notes belong in the module doc.
- **A page reached by one link for two purposes learns the purpose from the link.** The reset page opened by a first
  password link said "Choose a new password". The server never sees the fragment, so the link carries a display flag
  there (`first=1`) that changes only words; what the link may do stays with the token alone. Test that each
  sender sets it and that the plain reset link doesn't.

## Review checklist

- [ ] Reads like Laravel: domain names, short steps, framework forms, no single-use abstraction.
- [ ] `i64` ids everywhere, including new packages.
- [ ] Every operation in one action used by all callers; no second way left behind.
- [ ] No starter example code left running.
- [ ] Models reloaded or updated after query updates; write conditions in `WHERE`.
- [ ] Unique violations map to field errors; indexes in the migration; migrations safe on fresh and old schemas.
- [ ] Data moved out of old tables: what can't move and every changed meaning counted in a log warning after the
      commit, special rows marked, sequences beyond every old id, a test with old data proving "not more, not less",
      and what holds only on Postgres said so.
- [ ] No access decision rests on another trait's allowing default; a required method with an exhaustive `match`.
- [ ] Rules across rows ("the last …") lock those rows `FOR UPDATE` in a fixed order before counting; a test records
      the lock with `db::listen` and goes red without it.
- [ ] A row lock whose row may be deleted meanwhile checks the result (`.first().or_abort(404)`); load tests
      mix deletes in.
- [ ] Enum columns only where removing a variant ships a data migration; otherwise text plus a lenient accessor.
- [ ] Lists of any length passed to `is_in` by a public function: the 65 535-parameter limit named in `# Errors` or
      chunked, duplicates removed.
- [ ] Forms send every shown box and list explicitly via `transform`, proven in Vitest (`laravel-rust-inertia` §3.3).
- [ ] No `serde(flatten)` on inputs; normalisation in the action when not going through `Valid<T>`.
- [ ] Update inputs: left out = unchanged (`Option`/`Sometimes`), no `serde(default)` on bools, no `None` reinterpreted
      in the handler; logs show effective values.
- [ ] Modules: enum identity, typed `#[flag]` per module, `Params<Enum>` for 404, disabled modules answer 404.
- [ ] Texts rendered outside requests use the recipient's language and a tested path.
- [ ] Console commands: body in a language scope, validation errors translated, `Result<u8>` exit codes (no
      `abort(n)`), audit actor set, no secret as an argument, a test without a terminal.
- [ ] Texts that depend on a number are plural messages (CLDR forms), never two keys picked by `if count == 1`.
- [ ] The browser's language is never stored as the person's choice; mail without a choice uses `mail_locale`
      (offered languages only), then the default.
- [ ] Side effects in jobs bounded in total, nothing slow after the point of no return.
