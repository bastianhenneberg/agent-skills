---
name: laravel-rust-packages
description: The one pattern every Laravel for Rust package of ours follows — headless core, optional Inertia/React UI that comes with the crate and is written into the app by `laravel <package>:ui`, exactly one framework feature flag, three ways to the data (Rust, JSON, console), MCP tools that write under concurrency, hooks the app answers, the public API and how a package is built. Use when creating a package, moving code out of an app into a package, adding pages, routes, a menu, MCP tools or app hooks to a package, or reviewing package code. For its tests' plumbing, repository, CI, README outline, versions and publishing, load laravel-rust-package-releasing as well.
---

# Laravel Rust Packages: one pattern for all

Checked against **laravel-rust 0.3.0** and the packages as published on 2026-12-16 (support 0.1.2, permissions 0.8.0,
wayfinder 0.3.5, localization 0.6.0, security-headers 0.3.0, devtools 0.6.3, api-tokens 0.6.3, authentication 0.16.0,
mcp-access 0.10.1, oauth 0.7.0, audit 0.10.1, monitor 0.10.1, multi-tenant 0.2.1).
Whoever knows one of our packages knows all of them: one line, no mixed ways. A deviation needs a reason and the
maintainer's yes, and is written down here. How a package is tested in CI, laid out as a repository, versioned and
published is the companion skill `laravel-rust-package-releasing`; load it as well before a release.

Framework APIs: read `<docs>/packages.md`, `feature-flags.md`, `requests.md`, `console.md` (path via
`.agents/skills/writing-laravel-rust-apps/scripts/docs-path.mjs`). Do not guess an API; the sketches below are checked
against those docs. Models: Laravel Fortify + starter kits, Horizon/Pulse, Filament (`filament:assets`), Wayfinder,
spatie/laravel-permission, Django allauth, Better-Auth, shadcn/ui registry blocks.

## 0. The public API reads like Laravel

**Concepts, not code.** We take over the concept of a Laravel package, not its PHP code and not its conventions. Where
Rust's types make a solution safer, clearer or simpler at compile time, we take that way and the README names the
difference. A Laravel convention binds us only where it is still the best way in Rust.

A package is read far more often than it is written — by whoever installs it, reviews it or checks what it does to
their app. Its public API should read like Laravel's own: a person sees what happens without opening the source.

- Builder and function names say the effect: `DevtoolsServiceProvider::new().with_gate(LoggedIn)`,
  `feature::activate(two_factor)`, `Token::for_user(&user)` — not `configure(opts)` or `init(cfg, true)`.
- No boolean or positional flags in public signatures; a named builder method or an enum per option.
- Few public types, each documented with a runnable example; private plumbing stays `pub(crate)`.
- README and docs use the same words as the code, and the six install steps (§5) read top to bottom.
- Console command names follow the best-known Laravel package for the same job (`permissions:assign-role` like
  spatie's `permission:assign-role`).

### Rust rules for the public API

Where Laravel names things with strings and hides things at runtime (`$hidden`, `__('validation.…')`,
`tokenCan('posts:read')`), a package of ours uses Rust's types. Four rules, each found in a released package:

1. **Errors have a name: `MESSAGES`.** Every error a package reports as text (a validation message, a refusal) is a
   documented `pub const` *and* appears in one exported list, name → English text, the names prefixed with the
   package (`mcp_access_area_closed`). `laravel_rust_support::messages!` declares both from one list, and refuses
   two messages with the same text:
   ```rust
   laravel_rust_support::messages! {
       prefix = "mcp_access_";

       /// The error under `areas` when a new token would reach none.
       AREAS_REQUIRED = "Choose at least one area.";
       /// The error under `areas` when a new token would reach an area its holder may not reach.
       AREA_CLOSED = "You have no access to this area.";
   }
   // MESSAGES == [("mcp_access_areas_required", …), ("mcp_access_area_closed", …)]
   ```
   The app hands this list to its translator (`add_validation_template(name, english)`,
   `ValidationTranslator::with_templates(.., app_list.chain(pkg::MESSAGES.iter().copied()))`) and translates under
   `validation.<name>`. It never keeps a copy of the English text. **Why:** the framework's validation errors carry
   only their English text (laravel-rust 0.2.0 and 0.3.0), so an app that copies the text loses its German translation silently
   the day a patch changes the wording. With the list from the package, the name stays and the text travels with it.
   A new message joins the list (Added, a patch); renaming one is breaking. The app tests that every name of the list
   has a text in each of its languages.
   A package that still writes `MESSAGES` by hand tests that every `pub const …: &str` of `src/` is in the list,
   scanning the whole file from `pub const ` to `";` (rustfmt moves a long text below its name), with a
   counter-proof; with `messages!` the list can't miss one.
2. **Secrets are types with a redacted `Debug`.** A plain token, a key, a stored hash: a newtype whose `Debug` prints
   `Name([redacted])`, without `Serialize` or `Display`, read through a method that says so (`expose()`), as the
   framework's `PasswordHash` and `RememberToken` do. Every public struct that holds a secret, or a request's
   `Parts`/`HeaderMap` (`Authorization` carries the token), gets a hand-written `Debug` that leaves them out; a
   `derive(Debug)` there writes the secret into the log of anyone who writes `tracing::debug!(?value)`. One test per
   type formats it with `{:?}` and asserts the secret isn't there, with a counter-proof against the old code.
   Decide this **before the first release**: `#[model]` makes every field a public column with its type
   (`pub const Token::secret_hash: Column<Token, String>` and the create/update builders), even for a private field,
   so turning a stored `String` into a newtype later is a breaking change. (laravel-rust-api-tokens: `SecretHash`;
   laravel-rust-mcp-access 0.1.1 had to hand-write `Debug` for `Issued` and its request type, its model keeps the hash
   in `Debug` until its next minor.)
3. **Check paths take the type, not the name.** What the package checks against (abilities, areas, permissions,
   tools) is a constant or an enum the app declares, and the functions that check take that type, so a typo is a
   compile error instead of a silent 403. A name that really arrives as text (a form, a stored row) is parsed once at
   the edge; names the app registers as text are checked in `boot` (unique, declared, well-formed), so the app doesn't
   start with a mistake.
4. **Public lists are slices.** `pub const MESSAGES: &[(&str, &str)]`, not `[(&str, &str); 4]`: an array's length is
   part of its type, so a fifth entry would break every app that names the type. A fixed-size array is right only for
   the variants of an exhaustive enum (`Expiry::ALL: [Expiry; 4]`), where a new variant breaks anyway; an enum marked
   `#[non_exhaustive]` lists its variants as a slice.
5. **What only the package builds is `#[non_exhaustive]`:** public enums, events, settings and structs an app reads
   but never builds, struct variants included, so a new variant or field is a patch. An app builds such a struct
   through `new` or a builder. The one exception is a type that is closed for good (a sort `Direction` with its two
   directions); its doc comment says so, and a review asks for that sentence.

## 1. Core without UI, UI optional — and both come with the crate

| Part | Contains | Shipped as |
|---|---|---|
| **Core** (always) | logic, migrations, routes (prefix configurable), middleware, events, texts de/en, the flag, console commands, menu items as data | crate + one `ServiceProvider` |
| **UI** (optional) | Inertia/React pages and components (TSX source), `laravel <package>:ui`, `assert_ui_current` | Cargo feature `ui`, **inside the crate** |

**Installed only through cargo.** There is no npm package of ours: `cargo add` and `cargo update` bring the pages
that belong to the handlers, and `laravel <package>:ui` writes them into the app, where the app's Vite builds them with
its own pages (like Filament's `filament:assets`, Wayfinder's generated files). Rejected: an npm package next to the
crate (a second channel to keep in step), a prebuilt bundle with a shared React instance (Nova's globals: two builds
that must match exactly, no SSR), always-UI, copying pages into the app by hand.

```toml
# right — UI behind a feature; inertia only when ui is on (packages.md: keep default features off)
[dependencies]
laravel-rust = { version = "0.3", default-features = false, features = ["database"] }
[features]
ui = ["laravel-rust/inertia"]
```
Wrong: `inertia` among the core's always-on framework features; pages that exist only in the app.

The framework feature the package switches on itself is exactly one: `database` (the app picks the driver). A
library without own data that integrates with optional framework parts (e.g. localization with `inertia` and
`minijinja`) offers them as optional Cargo features that only forward to `laravel-rust/<feature>`; default on is
fine.

Migrations are declared once at module level (since 0.2) and handed to the app in the provider:
```rust
laravel::db::migrations!(fn migrations = "database/migrations");
// in ServiceProvider::register
app.migrations().add(migrations());
app.discover(env!("CARGO_CRATE_NAME"));   // the package's #[command] functions
```
The package's test harness declares its own test migrations the same way.

### The UI in the app: `laravel <package>:ui`

- **Same layout in the package and the app.** The package keeps its TSX at
  `resources/js/pages/vendor/<package>/…` (pages) and `resources/js/vendor/<package>/…` (components, the lean frame
  of §4, `i18n.ts`, `toasts.ts`), exactly where the app gets them, so relative imports between pages and components work in
  both. Pages render as `inertia::render("vendor/<package>/roles/Index", …)`.
- **Built on `laravel-rust-support`.** The command and the test helper are a few lines around its `Pages` (the crate
  has no service provider, no switch and doesn't depend on `laravel-rust`); the package doesn't write files by hand:
  ```rust
  const PAGES: laravel_rust_support::Pages = laravel_rust_support::pages![
      "pages/vendor/permissions/roles/Index.tsx",
      "vendor/permissions/i18n.ts", /* … */
  ];
  ```
  `pages!` reads each file with `include_str!` when the package compiles and takes name and version from Cargo; a path
  outside `pages/vendor/<package>/` and `vendor/<package>/`, or with `..`, doesn't compile. A unit test keeps the list
  complete: `assert_eq!(PAGES.unlisted(&own)?, Vec::<String>::new())` over the package's own `resources/js`.
  `Cargo.toml`'s `include` lists `/resources/js/pages/vendor/**` and `/resources/js/vendor/**`.
- **The command** is named `<package>:ui` in every package (`permissions:ui`, `mcp-access:ui`), takes `Section<App>`
  and returns `laravel::Result<u8>`: `PAGES.write(&app.resource_path("js"))`, then `console.success(written)` and 0,
  or `console.error(refusal)` and 1. `write` writes nothing and names what to do while a shadcn/ui component the files
  import (`'@/components/ui/<name>'`) is missing, a file without its header line or a folder is in the way, a symbolic
  link is on the way, or a temporary file of an interrupted run is left. Otherwise it writes every file with the
  header line, removes the files with that line the current version no longer has, and the folders that leaves empty.
  `Display` of `Written` and `Refusal` is English; a package that speaks German too builds its own sentences from
  `Refusal`'s parts (missing components, each path with an `Obstacle`, an `Action` with the system's error; both enums
  are `#[non_exhaustive]`, so keep a wildcard arm).
  The app checks the files in: an update shows in the app's diff, the app's Vite, Vitest and Tailwind need no Rust
  build first, and Tailwind v4 scans them without an `@source` line.
- **Toast texts on their own:** the texts of the toasts the package's handlers flash live in
  `resources/js/vendor/<package>/toasts.ts` (`const en`, `const de: Record<ToastKey, string>`,
  `export const toasts = { en, de }`), and `i18n.ts` spreads them into the pages' texts. The app's toaster runs on
  every page, so it imports `@/vendor/<package>/toasts` alone and its startup bundle doesn't carry the pages' texts.
- **The test helper** `pub fn assert_ui_current(resources_js: impl AsRef<Path>)` (with `ui`) is
  `PAGES.assert_current(resources_js.as_ref())`: missing, changed and extra files, with the same message in every
  package (`… Run `laravel <package>:ui`.`). The app calls it in one test, so `cargo update` turns its suite red until
  the command ran.
- **Testing the command:** integration tests point `APP_BASE_PATH` at a folder of their own below
  `env!("CARGO_TARGET_TMPDIR")` (one per test, they run in parallel). One puts stub files at
  `components/ui/<name>.tsx`, runs `app.command("<package>:ui")`, checks a left-over file is gone and the app's own
  files stay, then `assert_ui_current`, and that a changed file makes it fail with the command in the message
  (`catch_unwind`). Another leaves components out and checks the failure names them and the `npx shadcn@latest add`
  line, and that nothing was written. A unit test pins the component names the files import.
- **One `useTranslation` hook in every package** (`i18n.ts`): the language is `locale?.split(/[-_]/)[0] || 'en'`
  (Laravel's `pt_BR` and BCP 47's `pt-BR` alike), each placeholder is replaced by its whole name
  (`/:(\w+)/g`, so `:count` never touches `:counter`), and every lookup with an outside value checks own keys:
  `(Object.hasOwn(messages, language) ? messages[language] : en)[key]`, `Object.hasOwn(replace, name)`. With
  `messages[language] ?? en`, a locale named `constructor`, `__proto__` or `toString` finds the inherited property,
  `??` doesn't apply, and the page throws a `TypeError` instead of showing English. Test those three locales; copy the
  hook from the newest package instead of writing it again.

### Shared pieces: `laravel-rust-support`

A package takes these from the crate instead of keeping its own copy (checked with laravel-rust-support 0.1.2):

| Need | Take | Not |
|---|---|---|
| Pages and `<package>:ui` | `Pages`, `pages!` (above) | a hand-written writer |
| Is this field, header or parameter a secret? (logs, records) | `is_secret_name`, or `SecretNames::default().also(..).except(..)` when the app may add or take out names; `REMOVED` (`[removed]`) as the stored value | an own list: lists drift apart, and a name one package hides leaks through another |
| Whom a rate limit counts | `ClientKey::from(request.ip())` in the key: IPv6 by its /64 (RFC 4291, RFC 6177) | `request.ip()` raw: an IPv6 client changes address inside its /64 and gets new attempts |
| Storing a random secret (token, code, link) | `sha256_hex`, compared with `same_hash` (constant time) | `sha2` + `hex` + `subtle` by hand; never for passwords, they need the framework's slow hash |
| Making a random secret | `random_token(len)`, which returns `NoRandomness` | `laravel::str::random`, which panics when the system has no randomness |
| Handing a secret to its client once | `PlainSecret` (only `expose` shows it; `Debug` prints `[removed]`) | an own plain-text type per package |
| The package's error texts | `messages!` (§0, rule 1) | a hand-written `MESSAGES` |
| A page for the app's menu | `MenuItem::new(label, href, flag)` (§4) | an own `MenuItem` struct |

A name newly counted as a secret can change what a package records; say so in the changelog under Upgrading, with
the names and the way out (`SecretNames::except`, renaming the field).

## 2. Three ways to the data, all from the core

1. **Rust functions** (public API, documented).
2. **JSON** on the same routes when the client asks for it (`request.wants_json()`, like Fortify). Without `ui` the
   routes answer JSON only (`resource!(roles::{index, show, store, update, destroy})`); with it, `create`/`edit` add
   the pages. `201` + the record after store, `204` after destroy, `422` with the messages by field.
3. **Console commands** so the package works with no pages at all (like `passport:client`), registered by
   `app.discover(env!("CARGO_CRATE_NAME"))`. They act as the operator; where the core needs a holder they pass none.

**Why:** a package must be usable without any UI; apps without Inertia build their own pages against these.

```rust
// right — one handler, page or JSON
pub async fn index(catalog: Inject<Catalog>, request: Request) -> laravel::Result<Response> {
    let roles = listed(&catalog).await?;
    #[cfg(feature = "ui")]
    if !request.wants_json() {
        return Ok(inertia::render("vendor/permissions/roles/Index", props! { roles }).into_response());
    }
    Ok(Json(roles).into_response())
}

/// Delete a role; whoever held it loses what it granted.
#[command("permissions:delete-role")]
pub async fn delete_role(name: String, console: &mut Console) -> laravel::Result<()> { /* same core function */ }
```
`Request` (or a body extractor) must be the handler's last argument. Wrong: logic only inside a handler; a command
or JSON route that re-implements what the handler does.

When a route and a Rust function do the same change, they take the same steps in the same order: transaction, lock the
row (`lock_for_update`), read what the checks need, check, write. A function for application code that reads before
it locks checks a stale state: someone else's change in between slips past the check (found in laravel-rust-permissions
0.7.0: `update_as` let a permission be taken away by someone who doesn't hold it, while the route was right). What an
event reports about the record, such as its name, is read with the lock too, not taken from the copy the caller loaded.
Test it by recording the statements (`db::listen`): the first read comes after `begin` and after the row lock, with no
`commit` before the write. Recognize the lock by the start of its statement and require `for update` only off SQLite,
which doesn't write it.


**An MCP tool that writes runs inside someone else's transaction.** laravel-rust-mcp-access wraps every tool call
and its log entry in one `db::transaction`. The symptoms below were met on 0.9.1 (laravel-rust-contacts, laravel-rust
0.3.0, two calls at once through the real endpoint); 0.10 runs a conflicting call again and mostly hides them, but
after three attempts answers `mcp-access.conflict`, and every attempt costs waiting, so the rules still hold:

- *Symptom:* two writing calls at the same time answer `500` instead of one waiting for the other — on SQLite
  "database is locked" (even for two different records), on MariaDB 11 "Record has changed since last read" instead of
  the package's stale error. *Cause:* the tool read before the change (e.g. "does the record exist?" to answer `404`
  before `422`). That read fixes the transaction's snapshot: SQLite can't upgrade it to a write once another wrote, and
  MariaDB's `innodb_snapshot_isolation` refuses a later `for update` on a row changed since.
  *Rule:* on the success path a writing tool reads nothing before the package function locks. Look the record up only
  when the arguments don't pass (to answer `404` before their messages); otherwise let the function's
  `find_or_fail` under the lock answer `404`. On SQLite take the database lock as the tool's first statement (a write
  that matches no row), before the app's own checks read.
- *Symptom:* even so, with an application whose `may()` reads roles from the database, MariaDB 11.8 still answers
  `500` "Record has changed since last read" for two changes of one record, and MySQL 8.4 answers nothing wrong but
  loses the first change (two people end up at the same position). *Cause:* asking the app who may act is itself the
  first consistent read; it fixes the snapshot before the package function waits for its lock. MySQL then reads the
  old state after the wait, MariaDB (`innodb_snapshot_isolation=1` by default) refuses the locking read. *Rule:* the
  tool locks the records its arguments name (`select … for update`, lower key first, those that exist; on SQLite the
  no-op write) as its very first statement, before the rights check, and only then asks the app and runs the package
  function, which locks them again (a no-op inside the same transaction). A record that isn't there is left to the
  function's own `404`. This needs no retry in the MCP server (0.10 retries anyway, see below).
- *Symptom:* a tool that opens something by a unique key (a direct conversation of a pair, the channel of a context),
  which may not exist yet, fails over MCP on MySQL/MariaDB under concurrency: duplicate member (`1062`), deadlock
  (`1213`) on `insert ignore`, or `1020`, even for *different* keys. *Cause:* there is no row to lock first; a locking
  read of a missing key locks the gap around it, and two openings of neighboring keys in one gap deadlock on their
  inserts. Spreading the lock over a few hashed rows doesn't help (16 rows: still 40+ of 50 calls fail), and catching
  the unique violation leaves MariaDB's `1020` with nothing to retry it. *Rule:* seed one lock row in a migration
  (`chat_locks.opening`) and let every such opening lock it first, then the existing record by its key, before the
  app is asked anything; the package function does the same as its first statements (a no-op inside the tool's
  transaction, the real order over the routes). The cost is that openings take turns: the app's checks under MCP run
  under that lock, so say "keep it fast" on the app traits it calls and measure the wait (50 at once: p99 ≈ 1 s).
  Lock the existing record too: without it, a message sent in it meanwhile gives MariaDB's `1020`. A function the app
  may call in its own transaction says to call it first there, before anything locks a record. Checked against
  laravel-rust 0.3.0, mcp-access 0.9.1, MySQL 8.4, MariaDB 11.8.
- *Symptom (0.9.1):* deadlocks on MySQL/MariaDB (e.g. two merges inserting next to each other) end in `500` over MCP,
  while the route retries them. *Cause:* inside an open transaction the framework runs `transaction_with_attempts` once
  (`attempts.min(1)`). *Rule:* remove the deadlock in the function (lock rows before reading their children; insert a
  new row before an update that may find none, since that update locks the gap), don't count on its retries.
- *Since mcp-access 0.10 a writing call runs again* when the database ends it for a conflict (deadlock, serialization
  failure, lock wait timeout, MySQL/MariaDB `1020`, SQLite busy or locked): from the start, three attempts with short
  pauses, then `mcp-access.conflict`. What runs once per attempt is less than "move it into `db::after_commit`"
  suggests (checked in laravel-rust 0.3.0): an event dispatched in the transaction runs its ordinary listeners after
  the commit, once; queued mail and jobs wait for the commit too. Per attempt run only `at_dispatch` listeners and what
  the tool does itself outside the database (an HTTP call, a mail sent at once): those go into `db::after_commit`. A
  counter or throttle in a cache outside the database (Redis, file) survives the rollback, so the next attempt finds
  its own window taken (authentication 0.16's `send_first_password_link` then answers `Wait`); the database cache rolls
  back with the attempt. *Rule:* sort every side effect of a writing tool into one of these three; the package's
  Upgrading names every writing tool with the events it dispatches, and a limit kept in the cache is documented or
  counted after the commit.
- *Since mcp-access 0.10 a tool's refusal tells the client its reason:* a `403` whose error carries a message (the
  package's own `Refused`, `CHANNEL_STAYS_ARCHIVED`, …) reaches the client with that message, as the route shows it;
  only a refusal without one (`or_abort(403)`) still reads "You may not do that." *Symptom after the raise:* the
  package's MCP tests that expected the generic `[mcp-access.forbidden]` text fail with the package's message.
  *Rule:* expect the message the route answers with (the same constant), which also proves the rights check came
  first; say it in the README's tool section and in the CHANGELOG (laravel-rust 0.3.0, mcp-access 0.10.0). The side
  effects sorted as above are proven by a forced rollback: `laravel-rust-testing` §1.
- *Symptom:* a conflict the package function reports as its stale error (e.g. a record that moved or is held) reaches
  the MCP client as "Something went wrong", and the tool log records `failed` (with an error report), while the
  route answers it as `422` on the version field. It shows only under concurrency, and only when the tool's early
  lock already finds it. *Cause:* the early lock runs in the tool before the action's own error mapping; an error
  returned from there with `?` skips the mapping, and mcp-access maps nothing but `404` and `403` itself, every other
  error becomes `Failed`. *Rule:* keep the stale error from the early lock, do the rights check first (no conflict
  answer to someone who may not act), then answer it exactly as the function's own conflict (`InvalidInput` under the
  same field, log entry `invalid`). Prove it over the real endpoint and read the log table: no `failed` row, and a
  counter-proof on the code before the fix that shows one. Checked against laravel-rust 0.3.0, mcp-access 0.9.1.
- *Test:* the suite runs inside a test transaction and can't see this. The probes on every driver, the order pinned
  with `db::listen` and the ignored probes in CI: `laravel-rust-package-releasing` §1.

A command that needs the app's user type (e.g. issuing a token to user 7) gets it through a fn pointer the provider
registers, `app.instance(IssueToUser(issue_to_user::<U>))`, so commands stay non-generic (same trick as §9).

## 3. Exactly one switch: a framework feature flag

Each package has one application-wide flag, `#[flag(name = "<package>")]`, stored in the `features` table, switched only
with `feature::activate` / `feature::deactivate`. An app's admin page, its console and any other app call the same.

**Why:** one way to switch every package — not database here, `.env` there and "always on" elsewhere. Already this
way: `permissions`, `mcp-access`, `authentication`, `api_tokens`, `oauth`, `audit`, `monitor`.

The flag guards the package's **routes**, not its checks: with `permissions` off, the role pages answer 404 and every
permission check keeps working. A package the app has just installed works at once, so the flag defaults to on
unless switching the package on is a decision of its own (`two_factor`). `RequireFeature` answers 400; for "the page
is not there" use a small middleware with `laravel::abort_unless(feature::active(flag).await?, 404)`.

```rust
// right — in the package; #[flag] needs no registration (see feature-flags.md)
#[flag(name = "permissions")]
pub fn administration() -> bool { true }

route.middleware(WhileSwitchedOn).group(|route| { /* … */ });
```
Wrong: `TWO_FACTOR_ENABLED=true` in `.env`; a package trait `fn enabled()`; "always on"; env **and** DB side by side.
In tests, flags use the memory store; `feature::deactivate(flag)` works there without a `features` table.

**The switch is only on/off.** Settings a package keeps beyond it (laravel-rust-mcp-access's areas: each on, reading
only or off) are a flag of their own that carries a value, `#[flag(name = "<package>_<what>")]`
(`mcp-access_areas`), read with `feature::value` and stored with `feature::activate_with`, never folded into the
switch's value. The flag names are public API (`laravel-rust-package-releasing` §3): renaming one before the first release is free, after it an app
needs a migration that carries the stored rows over (what was switched off stays off, a stored default under the new
name gives way), with a test. Switching off and on again leaves them as they were, and the app's admin page, the
package's settings page and its console commands (`mcp-access:enable`/`mcp-access:disable`) all switch the same flag.
Pages that look after what the package holds (revoking tokens) and its settings page are not behind the switch, so
revoking still works and the package can be switched on again. A request that hasn't shown who it is yet reads the
switch alone; `feature::all()`, which reads and stores every flag with one query, comes after that (a request without
a valid token then stores nothing else).

**A value that closes something fails closed.** The store throws away a stored value it can't read into the flag's
type (a variant a newer version or a hand wrote, a downgrade) and stores the flag function's result instead
(`feature-flags.md`). For a value that switches something off, that default opens it again, and the stored decision is
gone. Keep such a value as `serde_json::Value` (`fn area_states() -> Option<Value>`), which always reads, and read it
entry by entry: an entry that doesn't parse closes its part, a value of the wrong shape closes everything, each with a
`tracing::warn!`, and nothing is written back until someone saves the settings. Test it with an app on
`FEATURE_STORE=database` and the row changed by hand (see `laravel-rust-testing` §2.2).

To tell "never stored" (open everything) from "stored once, unreadable now" (close everything) — a row that isn't
JSON at all, or was deleted — the flag function needs a second flag as a note, `<package>_<what>_stored`. The store
calls the flag function for a value it doesn't have *and* for one it can't decode, and it can't tell the function
which; the store's raw values are private (laravel-rust-feature 0.2.0 and 0.3.0). Three rules, all learned from a 500 in
production-like tests:

- **Set the note only after the value is stored**, never inside the flag function: the store stores what the function
  returns *after* it returns. A request reading the flag for the first time at the same moment then sees the note and
  no value, and takes a fresh installation for a broken one. Set it where the value is read (`if
  !feature::active(stored).await? { feature::activate(stored).await? }` after `feature::value(..)`).
- **The flag function never returns `Err` for "unreadable".** `feature::all()` resolves every flag, also in the app's
  shared props, so one flag's error fails every page, not only the package's. Return a value the reader closes
  everything for (a sentinel such as `"unreadable"` that isn't a map), with a `tracing::warn!`. It *is* stored in
  place of the broken row — say so in the README: the broken text is gone, the decision stays closed until saved.
- **Name what stays open.** A value stored by `feature::all()` alone, or by a version before the note existed, has no
  note until the package reads it; broken or deleted before that, it counts as never stored. Put that gap in the
  README's Limitations.

**Three exceptions, each with the maintainer's yes:**

- `laravel-rust-devtools` — a developer tool, not an app module. `.env` and debug builds are only the
  hard lock, so it can never be on in production. **Who** sees it is still the app's decision, through `DevtoolsGate`
  (rule 8); from 0.2.0 the gate may also let someone in itself, e.g. a logged-in super admin plus a switch. The key stays
  the way in for apps without login.
- `laravel-rust-localization` — no flag. **Why:** a language is content, not a module, and there is nothing to turn
  off: every request needs some language. The folders `lang/<locale>` are the switch — a language is on when its
  folder exists, and adding or deleting the folder turns it on or off. The language comes from `Accept-Language`
  among those, otherwise the default (config, `en`). An optional config list (`APP_LOCALES`) may narrow the folders.
  With only one language nothing is detected, and the shared Inertia prop `localeSwitcher` is `false`, so the UI
  hides its switcher. The README says this in its first three sentences.
- `laravel-rust-wayfinder` — no flag (decided 2026-12-04). **Why:** it adds one console command,
  `wayfinder:generate`, and no routes, middleware or anything else that runs while the application serves requests;
  what it produces are TypeScript files the app checks in. There is nothing to switch off, and a flag would pull in
  the `database` feature only for itself. Leaving a handler out is `except([..])` on its provider, not a switch. The
  README says so at "6. Switch it on".

## 4. Pages, menu, look

- **Pages** have their own address (`/admin/roles`), prefix chosen by the app when it mounts `routes`, render inside
  the app's layout and work without any menu entry (like Horizon at `/horizon`).
- **Menu** items are data: label key, link, flag. **Where** they show up, and **who** sees them, is the app's
  decision: the package doesn't know which permission the app mounted its routes behind, so `MenuItem` has no
  permission field; the app shows the item to whoever passes the guard it chose.
- **shadcn/ui from the app** (decided 2026-12-04, replacing "the UI ships every shadcn component it uses"):
  1. **Base components** (`button`, `badge`, `alert`, `field`, `input`, `checkbox`, `dialog`, …) are imported from
     the app at `@/components/ui/<name>`. `<package>:ui` checks they are there and names the `npx shadcn@latest add`
     line for the missing ones (§1). The README lists them under "1. Install", with that line.
  2. **Frames** the app builds itself and shadcn doesn't have (`PageHeader`, `FormSection`, `FormFooter`) come with
     the package, lean, in `resources/js/vendor/<package>/frame.tsx`, built from shadcn components and theme tokens
     only (no `cn`, no `@/lib`: the package relies on nothing of the app but `@/components/ui`).
  3. **The table** is the app's: the app hands its `DataTable` to the pages through `<<Pkg>Ui DataTable={…}>`, a
     context in `resources/js/vendor/<package>/ui.tsx` with the column and props types the pages use. Nothing else
     is handed in. (Earlier decision, unchanged: no datatable repository of our own.)
  Colors, radii, fonts come only from the app's shadcn theme variables. Common libraries (`react`,
  `@inertiajs/react`, and what the app's shadcn components bring) resolve from the app's `node_modules`.

**Why:** shadcn/ui is copied into every app by design, always at `@/components/ui`, with a fixed API — importing it
is the standard way, as shadcn's own registry blocks do. Copying the components into every package would mean
about 1,100 lines per package (the table alone about 570) and a second look next to the app's own; injecting every
component by hand is the same dependency on the app, only less visible. The package does not know the app's menu.

```rust
use laravel::feature::{self, Feature};
pub use laravel_rust_support::MenuItem;   // label, href, flag; #[non_exhaustive], built with `new`

pub async fn menu() -> laravel::Result<Vec<MenuItem>> {
    if !feature::active(administration).await? {
        return Ok(Vec::new());                // switched off: no entries
    }
    // the flag's name comes from the flag, never typed a second time
    Ok(vec![MenuItem::new("permissions.roles.title", route!(roles::index)?, <administration as Feature>::NAME)])
}
```
`#[flag]` makes the function a unit struct that implements `laravel::feature::Feature`, whose `NAME` is the stored
name. Writing `"permissions"` by hand repeats it, and a renamed flag leaves the menu pointing at a name nobody
switches (checked against laravel-rust 0.3.0).
```tsx
// right
import { Button } from '@/components/ui/button';                              // the app's shadcn component
import { PageHeader } from '../../../../vendor/permissions/frame';            // the package's lean frame
const DataTable = useDataTable();                                             // the app's table, handed in
<div className="bg-card text-card-foreground rounded-lg">…</div>
// wrong
import { PageHeader } from '@/components/page-header';    // an app component shadcn doesn't define
import { cn } from '@/lib/utils';                          // anything of the app outside @/components/ui
const { Button, FormSection } = useComponents();          // base components handed in by hand
<div className="bg-[#0a5cff] rounded-[12px]">…</div>       // hard-coded look
```

## 5. Installing: six steps, same for every package

1. `cargo add <pkg> --features ui`, then `laravel <pkg>:ui` (with `ui`)
2. `providers.add(<Pkg>ServiceProvider::new(…))` in `src/app.rs`
3. `laravel migrate`
4. Connect users and permissions (trait on `User`, app's rights) — **the app does this**
5. What only the app can know, e.g. its MCP tools, the permission guarding the routes — **the app does this**
6. Hang the menu items in, switch the flag on

Every package README uses exactly these six headings, plus a "Without Inertia" section (§7). With a UI, step 1
says in one sentence that `laravel <pkg>:ui` writes the pages into `resources/js`, lists the shadcn/ui components the
pages use with their `npx shadcn@latest add …` line, and an "Updating" section says in one sentence to run
`laravel <pkg>:ui` after `cargo update`, which `assert_ui_current` enforces. The "Pages" section shows
`<<Pkg>Ui DataTable={DataTable}>`.

## 6. Boundary rules

1. The core knows nothing about the UI. It compiles and is tested without the `ui` feature, React and Inertia.
2. The UI uses only the core's public API. No side door: if the UI needs a trick, the thing belongs in the core.
3. Page props, component names (`vendor/<package>/…`), translation keys and the shadcn components the pages import
   are public API (semver).

## 7. With or without the shipped UI

- **Apps on Inertia + React use the shipped UI** — the same pages everywhere. `laravel new --rust` brings Inertia +
  React, so this is most apps.
- **Apps without Inertia use the core only** and build their own pages against the JSON routes and Rust functions;
  the README's "Without Inertia" section shows an example with plain HTML views.

## 8. The package asks the app who may do something

A package knows no roles, admins or login structure of the app. It asks the app through a trait or gate the app
implements (`User` trait, `DevtoolsGate`, policies); the answer comes from the app's own rights.

**Why:** the DevTools must not depend on one app's admin structure — the login structure always
comes from the app. Same reason as step 4 of the install: an app's rights are the app's.

```rust
// right — laravel-rust-devtools: the app decides
struct LoggedIn;
impl DevtoolsGate for LoggedIn {
    async fn allows(&self, request: &Request) -> laravel::Result<bool> {
        request.authenticated().await
    }
}
providers.add(DevtoolsServiceProvider::new().with_gate(LoggedIn));
```
Wrong: `if user.role == "super_admin"` inside a package; a package migration that adds roles; importing the app's `User`.

**Every ability that answers with records presupposes the ability to read them.** Abilities a package asks for one by
one (view, create, update, delete, merge) are not independent: a `409` that carries the record as it is now, a merge
that answers with the merged record (or reads any other record by the id in its body), a `201` with possible
duplicates, an update's answer — each shows records. Someone with only `update` or `merge` read whole records that
way (found by review, laravel-rust 0.3.0). Rule: put the read ability on the route group and the route's own ability
on top; say in the docs that an app's role that may change records also needs the read permission; test every route
with every ability but the read one: `403`, and no field of the record in the body.

**An MCP holder trait that hands over the app's user answers with the browser's rights.** A package's tools ask
"who is behind this token" through a holder trait (`fn contacts_user(&self) -> Option<&User>`, likewise the audit's and
the monitor's viewer) and then call the same `may` the routes call. In an app whose tokens grant less than the browser,
such as one where a super admin holds their super powers only through a token that opens a super-admin area, the
README's straightforward wiring gives that super admin every ability through an everyday token (found by an
install probe on the starter kit, laravel-rust 0.3.0, contacts 0.1.0). Rule: the README says so next to the holder
trait and shows the way, e.g. asking `laravel_rust_api_tokens::current_token()` inside `may`; a sentence that only says
"answer as the token lets them act" leaves the reader without the means.

**A hook for what a token keeps back adds to what the person doesn't see; it never replaces it.** When a package
lets the app narrow what an MCP token shows (the audit's `AuditHolder::hidden_through(&ApiToken)` next to
`AuditViewer::hidden_in_audit`), the package itself takes the union of both on every tool path (list, every filter,
show and its "not found"). A first design asked the app to start its hook from `hidden_in_audit`: an app that returned
`Vec::new()` there showed through MCP what the pages hide (found by review, laravel-rust-audit 0.10.0). Rule: the hook
names only what comes on top, its docs say `Ok(Vec::new())` keeps nothing more back, and a test with a token that keeps
nothing back proves the person's own hidden records stay out. A token that keeps a whole kind back names the kind,
not its records (audit 0.10.1: `hidden_kinds_through` with `Kind::of::<Model>()`, which the compiler checks): a list
of ids costs a condition per record and fails past the database's limit of bound parameters.

**A public read function that gets only the account** can't see what a token narrowed: say so in its docs, or offer a
variant that takes the token (`laravel-rust-security` §7.6).

## 9. Building a package

Learnings from laravel-rust-permissions, laravel-rust-mcp-access (first built as laravel-rust-mcp),
laravel-rust-devtools, laravel-rust-localization, laravel-rust-wayfinder, laravel-rust-api-tokens and the packages
after them (laravel-rust 0.1.4 to 0.3.0):

- **Private types stay private:** `Inject<T>` in a `pub` handler pulls `T` into the public API ("type is more private
  than the item"). Resolve inside the handler with `laravel::resolve::<T>().await?` and have the provider always
  register an instance.
- **The app's user type without generics everywhere:** a builder like `keep_for_self::<U>()` stores a fn pointer
  `actor::<U>` that loads `request.user::<U>()` and returns only what the package needs (id, flags). Routes and
  handlers stay non-generic.
- **A request guard in a package** (`RequestGuard` for `Authenticate::via`): on `Ok(None)` the framework answers a
  bare 401 without `WWW-Authenticate` and sends browsers to the login page. An API guard returns
  `Err(laravel::abort_with(401, MSG).with_header(WWW_AUTHENTICATE, challenge))` instead, which reaches the client as
  it is. What the guard found travels through the rest of the request without doc(hidden) API: read the row with
  `laravel::once_for(id, …)` (one query however often it is asked for) and put its id into `laravel::context::add`
  (it reaches logs and queued jobs too).
- **Console output goes to stderr:** `console.info`, `success` and `error` write to stderr in laravel-rust 0.3.0, so
  a command test reads them with `assert_error_output_contains`; `assert_output_contains` sees nothing.
- **Model binding takes the snake_case name of the type** as the route parameter: `ApiToken` binds from
  `{api_token}`; `{token}` compiles and answers 500 at runtime. Test every bound route once.
- **Settings checked when the app boots:** `ServiceProvider::boot` returns `laravel::Result`, so a provider rejects a
  nonsensical choice (`std::future::ready(self.settings.check())` when nothing is awaited). `#[laravel::test]` boots
  before the test body runs, so test it with `#[should_panic(expected = "<the message>")]` on a plain `fn` test, not
  with `app.boot()` inside the test.
- **Trait hooks returning `impl Future`** answered without awaiting anything trip pedantic's
  `unused_async_trait_impl` in the implementing crate: `fn hook(&self) -> impl Future<Output = …> + Send {
  std::future::ready(Ok(..)) }`. The package's defaults do the same.
- **Missing framework helpers (0.2.0 and 0.3.0):** `laravel::str` doesn't re-export `try_random` (`str::random`
  panics when the system has no randomness): use `laravel_rust_support::random_token`.
- **A boot check fails with `laravel::Error::msg(..)`**, never `laravel::abort_with(500, text)`: the text then reaches
  only the log and the console. With `abort_with`, a router that boots at its first request (a test app, a serverless
  start) answered the client with the text as its `500` message even without debug mode (laravel-rust 0.3.0).
- **What `route!` and `SpoofMethods` do that a copy easily misses:** `route!` fails on a positional parameter no
  placeholder takes and counts an empty one as missing; `SpoofMethods` reads `_method` from the query string too, only
  on a `POST` and only into `PUT`, `PATCH` or `DELETE`. Of several `_method` in the query the **last** wins
  (`query_param` uses `rfind`; checked with laravel-rust-http 0.2.0 and 0.3.0). Only the exact key counts, also written
  `%5Fmethod`, with its value in any letter case; `_method[]`, `_Method` or a padded value change nothing. Code that
  builds URLs drops `_method` from every query, including one merged from the current page's URL, and only a form
  helper adds it, so a crafted link can't turn a `POST` into a `DELETE`.
- **A command that writes into the app never overwrites the app's files** (the pages command gets this from
  `laravel-rust-support`'s `Pages`; this is the rule for any other file a command writes): before writing, it checks every target
  path — a file without the command's header line, or a symbolic link on the way, stops it with a message naming the
  path, the reason and what to do — and it writes nothing until all are clear. Each file goes to a temporary file
  next to it, renamed into place: `tempfile::Builder::new().prefix(".<pkg>-").tempfile_in(parent)?`, `write_all`,
  `persist(path)`. Its random name is opened with O_EXCL, so it follows no link and replaces nothing (`fs::write`
  would follow a link, and `rename` would then move the link into the target's place), and `Drop` removes it when
  writing or renaming fails. A killed run runs no `Drop`: the next run names a leftover `.<pkg>-…` file with a
  warning and leaves it, as it may not carry the header yet. A temporary file with a fixed name stays behind after a failure and blocks every later
  run. `tempfile` creates files `0o600`; on Unix set `.permissions(PermissionsExt::from_mode(0o666))` so `umask`
  applies as to any new file (checked with tempfile 3.27, which laravel-rust already depends on). Reading an existing
  file: only `NotFound` and `InvalidData` mean "not ours"; any other error is reported, not taken as "foreign" or
  "out of date". It removes only files with its header and only the directories its removals emptied. Test each case,
  the promise is in the README.
- **Names from Rust code may be Unicode:** `std::any::type_name` returns identifiers such as `grüße::sag_über` as
  written, in NFC (rustc normalizes identifiers). Every Rust identifier (UAX #31 XID) is a JavaScript/TypeScript
  identifier (ID), and upper-casing for camelCase keeps every XID_Continue character XID_Continue (checked over all
  code points), so a generator accepts every XID segment instead of dropping non-ASCII ones. Test segments with
  `unicode_ident::is_xid_start`/`is_xid_continue` (in the tree through `proc-macro2`), not `char::is_alphanumeric`:
  *Alphabetic/Numeric* misses about 14 000 XID_Continue characters (combining marks U+0300…, the virama of Hindi and
  Tamil, `·` U+00B7), and those handlers drop out again without a word. Probe with `नमस्ते::दिखाओ`, `foo_\u{301}bar`
  and `a·b` (combining mark written as a real character in the source; rustc rejects `\u{..}` in identifiers). Such
  test names trip the lint `clippy::disallowed_script_idents` (clippy 1.99 took `·` for Avestan and `x̂` for
  Cherokee); it is checked once per crate, so only `#![expect(clippy::disallowed_script_idents, reason = ..)]` at the
  top of the test file silences it, an `#[expect]` on the function stays unfulfilled. File
  names made from them are NFC; a directory listing may return them decomposed (macOS HFS+), so compare listed names
  after `icu_normalizer::ComposingNormalizerBorrowed::new_nfc().normalize(..)` (already in the tree through `url`),
  or a current file looks stale and gets removed.
- **Filters follow the framework's rule** (`#[laravel::query]`): a value that doesn't parse (`holder=user:abc`) is
  dropped and echoed back as `null`, like every unreadable parameter; a valid value that names nothing, or nothing
  the viewer may see, lists nothing and keeps its echo. A path parameter that doesn't parse is `404`. Test each.
- **Date filters at the edge of the calendar:** day bounds are computed with checked calls (`Date::tomorrow()?`,
  `.in_tz("UTC")?`, never `Timestamp::plus`, which panics on overflow). A `from` past the last day there is lists
  nothing; a `to` on the last day has no upper bound. Test both edges in the package and through every way to the
  same data (HTTP, MCP tool), and look for the same arithmetic in the package's other date filters.
- **A cleanup deletes only the package's own names; its disks belong to it alone** (laravel-rust 0.4.0). A scheduled
  prune that deletes "every file no row keeps" on a disk the app configured also deletes the app's files there (a
  shared `local` disk, or two package disks on one folder). So:
  - Delete only files named exactly as the package names them, as tight as its generator: fixed folder shape, token
    length and alphabet, suffixes (`<id>/<stem>-<16 alnum>.sealed`, not "anything ending in `.sealed`"). Remove a
    folder only when it is empty and named as the package names it. Unit-test the patterns with near misses.
  - The README (every language) says the disks belong to the package alone and names the shapes the prune deletes.
  - Refuse to boot when the package's disks overlap, comparing roots the way the framework resolves them: `LocalDisk`
    resolves a relative root against `App::base_path` (`APP_BASE_PATH`), not the working directory. Use
    `config.section::<App>().base_path.join(root)`; `std::path::absolute` alone refuses valid setups when the app
    starts from another directory.
  - A test puts foreign files (other names, look-alike names, nested folders) on every disk, travels past the age
    limit, runs the prune and asserts they stay; a counter-proof without the name filter turns it red.
- **Cut by concern like Laravel:** authentication (login, registration, reset, verification, 2FA — like Fortify) is
  one package, authorization (roles, permissions) another; 2FA reaches too deep into login to be its own package.
- A test harness that runs one test in a child process must check "1 passed", not only the exit code — a typo in the
  test name runs 0 tests and passes.

## Typical mistakes

- Pages live only in the app instead of the package → foreign apps get a core nobody can operate.
- A second install channel (npm package) next to the crate.
- An edited file under `resources/js/(pages/)vendor/<pkg>` in the app → the next `<pkg>:ui` overwrites it; copy the
  page under its own name instead.
- A `.env` switch next to the DB flag; the flag guarding the checks instead of the routes.
- The UI reads data past the public API (direct query, private module).
- The UI imports something of the app besides `@/components/ui/*`, has base components handed in, copies shadcn
  components into the package, or hard-codes colors.
- `<pkg>:ui` writes the pages although a shadcn component they import is missing → the app's build breaks later with
  a less helpful message.
- A command that writes files into the app replaces one there without its header, or writes through a symbolic link —
  including the link a temporary file name may already be — or leaves a fixed-name temporary file behind on failure.
- A generator that drops handlers with non-ASCII names without a word, or compares listed file names without NFC.
- A runtime that copies a framework rule, checked only against hand-picked examples.
- Settings folded into the switch's value (`{"enabled": true, "areas": …}`) → a second way to switch, and switching
  off can lose them.
- A settings flag named other than `<package>_<what>` (`mcp-access.areas`) → found only after the release, when the
  name already sits in databases.
- A guard that returns `Ok(None)` for an API → a bare 401 without `WWW-Authenticate`, and a browser redirected to the
  login page (§9).
- A route parameter not named like the bound model (`{token}` for `ApiToken`) → 500 at runtime (§9).
- `derive(Debug)` on a struct with a plain token or a request's headers → the token lands in the log (§0, rule 2).
- An app that translates a package's errors by a copy of their English text → a patch with new wording drops the
  translation silently; take `MESSAGES` (§0, rule 1).
- `pub const LIST: [T; N]` → the next entry is a breaking change; a slice (§0, rule 4).
- A `typescript` feature (ts-rs derives behind `cfg_attr`) for types an app's `#[derive(Page)]` passes on → name
  each type for the package's area with `#[ts(rename = "McpToken")]`, because every page's types share one
  `pages.ts`; `serde_json::Value` still comes out as ts-rs's unprefixed `JsonValue`, so the README says so. Rustdoc
  intra-doc links (``[`Catalog`](crate::Catalog)``) land as text in the TS JSDoc. Prove the types with real values:
  serialize them in a test and check the JSON with `satisfies` against the generated declarations; ts-rs doesn't
  check that it matches serde (laravel-rust-inertia §7).
- A public function that reads by a caller's list with `.is_in(ids)` → laravel-rust-database (0.2.0 and 0.3.0) binds one parameter
  per id, and Postgres refuses more than 65 535 (`too many arguments for query`, a clean `Err`, nothing half done).
  Name the limit under `# Errors` or read in chunks; a test with a second holder's row proves the filter is there at all.
- `MenuItem::new(.., "permissions")` with the flag typed by hand → `<flag as Feature>::NAME` (§4).
- Reading a framework cookie through `laravel::cookie::decrypt_value` → the `laravel::cookie` facade doesn't export it (laravel-rust 0.2 and 0.3); a
  package decrypts with `request.encrypter()?` itself and names the gap in a comment, until the framework exports it.
- A package's HTML page (login, panel) with a hand-written `escape` for the CSRF token → `laravel::session::csrf_field()`
  returns the escaped field. Package views (`laravel::view`) need the `minijinja` feature, which a package built with
  `default-features = false` would force on every app, release builds too: keep such a page a `format!` of trusted
  parts plus `csrf_field()`.
- A secret in a `Section` (`#[env]`) as `Option<String>` → it reaches `Debug` and log lines. A newtype with a masked
  `Debug`, no `Display`, a `pub(crate)` accessor and an **infallible** `FromStr`: a length or format check belongs in the
  `boot` of the build that uses the secret, so a build that ignores it never refuses to start. A field that isn't an
  `Option` takes its type's `Default` when the variable is unset; `Env` tries the value itself first and then its
  yes/no spellings (`1`, `on`, `off` → `true`/`false`), so a tri-state enum's `FromStr` only needs `true`/`false`.
- A setting a build ignores (debug-only tools in a release build) ignored without a word → `tracing::warn!` in that
  build's `boot`, naming the variable and where to remove it; test it with a `tracing_subscriber` layer under
  `tracing::subscriber::with_default` on a current-thread runtime, and a counter-proof without the warning.
- Waiting synchronously inside a tracing layer or store (a flush before a console command ends) → it holds a Tokio worker
  and every task queued on it. `tokio::task::block_in_place` hands them to another thread, but **panics on a
  current-thread runtime** (`#[laravel::test]`, `#[tokio::test]`): call it only when
  `Handle::try_current().map(|h| h.runtime_flavor())` is `Ok(RuntimeFlavor::MultiThread)` (what `Application::run`
  starts), wait in place otherwise. Test both flavors; on a one-worker multi-thread runtime a task spawned beside the
  waiting one must run meanwhile.
- A UI state the browser keeps (`localStorage`) honored on every screen → a place chosen on a desktop, or kept from an
  older version, comes back where it no longer fits (a toolbar across a phone's lower edge). Derive what is shown from
  the kept value and the screen, and keep the value unchanged; a fix that changes only the default misses every browser
  that already stored one.
- A handler that takes `Request` before another extractor → "this function can't handle requests" (`Handler` not
  implemented). `Request` is the **last** argument (laravel-rust 0.3.0).
- Saving a set (a role's permissions) by writing only the difference, `added = after − before`, with `before` read
  through a filter (only what the catalog declares now) while the rows that stay are chosen from `after` → a row that
  is stored but outside `before` (a switched-off group's permission, a name no module declares any more) and is in
  `after` stays **and** is inserted again: `duplicate key … unique` with a 500, where the old "delete all, insert all"
  worked. Diff against the same set the rows are kept from: keep `after ∩ before` (plus what is kept by rule), so
  whatever is new is deleted first if stored and inserted once. Test every combination of {kind of row} × {stored and
  given, stored and left out, only given}, with a check that counts rows (`count == 1`), on every driver
  (laravel-rust 0.3.0).
- An event dispatched after the row is deleted that carries only its id → an app's listener (an audit entry) can no
  longer name what was deleted. Put what a listener needs to say what happened (name, kind) into the event, as the
  role events carry the role (`#[non_exhaustive]` makes it additive).
- A per-request value the package sets up (a locale scope, a context) that the README tells apps to rebuild with
  `new` for their own choice → the rebuilt value loses whatever the package's middleware put in from configuration
  (here: sending Inertia translations once), and every page sends them again; the middleware also keeps reporting its
  own choice (a `Content-Language` header naming the detected language). Give a `with_<field>(self, …)` that changes
  one thing and keeps the rest, let the middleware note what the app switched to, and show that in the README. Test
  with an app middleware in the test app, not only the package's own path (laravel-rust 0.3.0).
- A limit (tries to issue a token, guesses at a password) only as middleware on the package's own route → an app's own
  form and another package that call the same public function (`create_token`) run unlimited (OWASP API4:2023). Make
  the middleware public for routes that check a password, and count in the operation itself too, but only in a request
  (`laravel::context::Context::current().is_some_and(|c| c.is_request())`), so jobs, seeders, console commands and
  tests without a request stay free. The middleware marks its request so a try counts once, with a value only the
  package reaches: one private function `async fn counted() -> Arc<AtomicBool> { laravel::once(|| async {
  Arc::new(AtomicBool::new(false)) }).await }`, called from both places (`once` keys by the closure's type, so a second
  call site would get its own value). Not a hidden context value (`add_hidden` with a string key): any code can set or
  remove it, and it travels into every job dispatched from the request. `Context::local` isn't public in 0.3.0. A
  stricter limit on what used to pass is a patch only as a security fix with an Upgrading note (laravel-rust 0.3.0).
- A limit refused with `TooManyAttempts` (`.await??`) → a browser form gets the framework's bare 429 page, a JSON
  client "Too Many Attempts." without the wait. Refuse as a field error with the seconds, as the login throttle does:
  an `InvalidInput` under a field every form of the operation has, with a message constant holding `:seconds` (and a
  one-second variant) in `MESSAGES`, so localization translates it from the template with no app code. Give it status
  422: framework and localization send a form back with its errors only at 422. For JSON turn it into 429 with
  `Retry-After` in an `Errors::respond` hook the provider registers, recognized by a private marker type wrapped around
  the input (`anyhow::Error::new(invalid).context(Marker { seconds })`: `laravel::Error::downcast_ref` reaches both).
  The handler doesn't see the request where the operation runs, so the status can't be chosen there (laravel-rust
  0.3.0).
- A page prop named like one the application shares (`links` in the starter) → the package's tests pass, and the
  app's `wayfinder:generate` refuses the page. Name props for the package's area (`contact_links`) and run
  `<pkg>:ui`, `wayfinder:generate` and `types:check` in a fresh copy of the starter before a release.
- A prune that deletes whatever no row keeps, or matches only a suffix → it deletes the app's files on a shared disk;
  match the package's exact names and refuse overlapping disks at boot (§9).
- A `[patch]` on `../neighbor` left in `Cargo.toml` → green where the neighbor lies beside it, red in a clean checkout;
  before a push `grep '^\[patch' Cargo.toml` is empty and a clone in an empty folder passes `cargo metadata --locked`.

## Review checklist

- [ ] Core builds and its tests pass **without** `ui`; Inertia only behind `ui`.
- [ ] Exactly one `#[flag(name = "<package>")]` in front of the routes, on/off only; further settings in a flag of their own named `<package>_<what>`; checks, revoking and the settings page work while it is off; no env/trait/always-on switch (DevTools, localization and Wayfinder excepted, §3).
- [ ] Filters drop what doesn't parse (echo `null`) and list nothing for a valid value naming nothing; date filters use checked arithmetic, both calendar edges tested (§9).
- [ ] Every UI action reachable as Rust function, JSON (`wants_json`) and console command (`app.discover`).
- [ ] Routes under a prefix the app chooses, guarded by the flag; pages work without a menu entry.
- [ ] Every route with a bound model tested once; guard errors carry their `WWW-Authenticate` challenge; whatever a guard provides is tested with a real credential, not `acting_as` (§9, `laravel-rust-package-releasing` §1).
- [ ] Menu items as data (label, href, flag); the flag from `<flag as Feature>::NAME`; no menu placement or permission inside the package.
- [ ] With a UI: files in `resources/js/(pages/)vendor/<pkg>`, listed in `pages!` of `laravel-rust-support` and tested with `unlisted`; `laravel <pkg>:ui` checks the shadcn components first (exact `npx shadcn@latest add` line, writes nothing), then writes with the header line, replacing and removing only its own files (§9); toast texts in `toasts.ts`; `assert_ui_current` with the uniform message; all tested.
- [ ] UI takes base components from `@/components/ui`, ships its lean frame, gets only the `DataTable` handed in, uses only theme variables; README lists the shadcn components at Install.
- [ ] UI imports nothing from the core but its public API.
- [ ] Who-may checks go through a trait/gate the app implements; no app roles or admin names in the package.
- [ ] Texts de + en inside the package; props, component names, keys and required shadcn components treated as semver API.
- [ ] No private type in a public signature; `i64` ids.
- [ ] Errors as documented constants and in `MESSAGES` (names prefixed with the package); the app takes the list, no copy of the text (§0).
- [ ] Secret names, rate-limit keys and stored random secrets through `laravel-rust-support` (`is_secret_name`/`SecretNames`, `ClientKey`, `sha256_hex`/`same_hash`), no own list or hash.
- [ ] Every secret a newtype with redacted `Debug`; no `derive(Debug)` on a public struct holding a secret or request headers; a `{:?}` test with counter-proof per type (§0).
- [ ] Check paths take the declared type; names arriving as text are checked in `boot` (§0).
- [ ] Public lists are slices, not arrays of fixed length (§0).
- [ ] A command that writes into the app stops at files without its header and at symbolic links, writes each file through a `tempfile` that `Drop` removes on failure, keeps `umask` permissions, and writes nothing then (§9).
- [ ] Every route that answers with records needs the read ability as well; each tested with every ability but that one (§8).
- [ ] A holder trait for MCP that returns the app's user: the README shows how `may` answers as the token lets someone act, not only as the browser does (§8).
- [ ] A writing MCP tool locks the records it names (lower key first, SQLite's lock included) before it asks the app's rights or reads anything else (record lookups only when the arguments fail), the order pinned by a `db::listen` test, and was probed with two calls at once on all four databases with an account that reads its rights from the database, the probe a guarded ignored test that CI runs on every driver (§2).
- [ ] A cleanup deletes only names shaped exactly like the package's own (near misses tested), the README says the disks are the package's alone, boot refuses overlapping disks resolved against `App::base_path`, and a test with foreign files on every disk proves they stay (§9).
- [ ] Any deviation from this skill has the maintainer's yes and is listed here.
- [ ] The plan names the Laravel concept and where Rust does it better.
- [ ] Public API reads like Laravel: names say the effect, no flag arguments, documented examples.
- [ ] Tests, repository, CI, versions and release: the checklist of `laravel-rust-package-releasing`.
