---
name: laravel-rust-packages
description: The one pattern every Laravel for Rust package of ours follows — headless core, optional Inertia/React UI that comes with the crate and is written into the app by `laravel <package>:ui`, exactly one framework feature flag, one repository layout, one CI, one README outline, one release procedure. Use when creating a package, moving code out of an app into a package, adding pages or a menu to a package, writing a package README, setting up a package repository or CI, releasing a package, or reviewing package work.
---

# Laravel Rust Packages: one pattern for all

Checked against **laravel-rust 0.3.0** and the packages as published on 2026-12-14 (support 0.1.2, permissions 0.7.2,
wayfinder 0.3.5, localization 0.5.3, security-headers 0.3.0, devtools 0.6.2, api-tokens 0.6.2, authentication 0.15.0,
mcp-access 0.9.1, oauth 0.6.1, audit 0.9.2, monitor 0.9.0).
Whoever knows one of our packages knows all of them: one line, no mixed ways. A deviation needs a reason and the
maintainer's yes, and is written down here.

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
switch's value. The flag names are public API (§10): renaming one before the first release is free, after it an app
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
use laravel::feature::Feature;
pub use laravel_rust_support::MenuItem;   // label, href, flag; #[non_exhaustive], built with `new`

pub fn menu() -> laravel::Result<Vec<MenuItem>> {
    // the flag's name comes from the flag, never typed a second time
    Ok(vec![MenuItem::new("permissions.menu.roles", route!(roles::index)?, <administration as Feature>::NAME)])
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

## 9. Building and releasing a package

Learnings from laravel-rust-permissions, laravel-rust-mcp-access (first built as laravel-rust-mcp),
laravel-rust-devtools, laravel-rust-localization, laravel-rust-wayfinder, laravel-rust-api-tokens and the packages
after them (laravel-rust 0.1.4 to 0.3.0):

- **Private types stay private:** `Inject<T>` in a `pub` handler pulls `T` into the public API ("type is more private
  than the item"). Resolve inside the handler with `laravel::resolve::<T>().await?` and have the provider always
  register an instance.
- **The app's user type without generics everywhere:** a builder like `keep_for_self::<U>()` stores a fn pointer
  `actor::<U>` that loads `request.user::<U>()` and returns only what the package needs (id, flags). Routes and
  handlers stay non-generic.
- **No driver, no build:** a package with `database` doesn't compile without a driver, which only an app picks. So
  `cargo doc`, `cargo package` and `cargo publish` run with `--features laravel-rust/database-postgres`, the
  dev-dependencies enable `database-postgres`, and Cargo.toml has
  `[package.metadata.docs.rs] features = ["laravel-rust/database-postgres", …]` so docs.rs builds.
- **Anchor `include` patterns with `/`:** Cargo reads them like `.gitignore`, so `"README.md"` or `"LICENSE"` also
  match `node_modules/*/README.md`; `cargo package` then refuses the "uncommitted" files, or packs them. Write
  `"/README.md"`, `"/src/**"`, …
- **Helpers in integration tests:** `allow-expect-in-tests` in `clippy.toml` doesn't reach `tests/common/mod.rs`
  helpers. Start that file with `#![cfg(test)]` and a comment saying why; then `.expect(…)` is allowed there.
- **Test helpers only some test files use** fail `-D warnings` with `dead_code`, and `#[expect(dead_code)]` fails in
  the files that do use them. Keep `tests/common/mod.rs` to what every file uses; put a helper for a few files (a
  second kind of holder) in `tests/common/<name>.rs` and include it there with
  `#[path = "common/<name>.rs"] mod <name>;`.
- **Per-request memory in tests:** values the package remembers for the request (a holder's permissions, settings)
  stay remembered inside one `#[laravel::test]` after a command or request changed them. Assert on the database
  (`user.roles()`), or read once per test, instead of reading the remembered value twice.
- **A request guard in a package** (`RequestGuard` for `Authenticate::via`): on `Ok(None)` the framework answers a
  bare 401 without `WWW-Authenticate` and sends browsers to the login page. An API guard returns
  `Err(laravel::abort_with(401, MSG).with_header(WWW_AUTHENTICATE, challenge))` instead, which reaches the client as
  it is. What the guard found travels through the rest of the request without doc(hidden) API: read the row with
  `laravel::once_for(id, …)` (one query however often it is asked for) and put its id into `laravel::context::add`
  (it reaches logs and queued jobs too).
- **`acting_as` skips the guard:** `AuthenticateVia` lets a test's acting user through without calling the guard, so
  whatever the guard puts on the request (a token, its abilities) is missing. Extractors and middleware that need it
  answer 401 then; test them with a real credential (`.token(&plain)`), and say so in the README's testing section.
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
- **CI's clippy is newer than a local one:** `map(..).unwrap_or_default()` must be `map_or_default(..)` there, in
  tests too; run `scripts/rust-like-ci.sh` before the first push.
- **Headers a test request can't send:** the framework's test request holds each header once (`.header` replaces)
  and only in visible ASCII (it panics otherwise). A check of a header sent twice or with other bytes (`Origin`,
  protocol headers) therefore reads a `&HeaderMap`, not the `Request`, and gets unit tests that build the map with
  `HeaderMap::append` and `HeaderValue::from_bytes`; a second `.header` call in a feature test only looks like a
  duplicate. Check it with a counter-proof (the old check must turn the test red).
- **The pages' own checks run against stand-ins:** the package has no app, so `vite.config.ts` aliases
  `@/components/ui` to `resources/js/tests/shadcn/` (plain elements with shadcn's prop names) and `tsconfig.json` maps
  the same path. The real shadcn types are checked by the app's `tsc` after `<pkg>:ui`. `resources/js/tests/setup.ts`
  mocks `usePage`, `Head`, `setLayoutProps` and the router as the app's does.
- **A runtime that re-implements a framework rule gets a generated comparison test** (laravel-rust-wayfinder's
  TypeScript builds the URLs `route!` builds): a Rust test calls the framework for many values — positional, named,
  extra query parameters, edge characters, wildcard paths, domains, error cases — and writes the results or errors as
  a JSON fixture, rewritten with the package's bless variable like its other fixtures; a Vitest test makes the same
  calls with the package's code and compares. Hand-picked examples missed two differences that 400 compared calls
  found, and the fixture turns red when a framework update changes the rule.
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
- **`cargo semver-checks` with a database driver:** it builds the crate inside a generated probe crate and can't pass
  a dependency's feature (`--features laravel-rust/database-postgres` is refused: "not allowed to contain slashes"),
  and without a driver `laravel-rust-database` doesn't compile. Compare two scratch copies instead: the published
  version from the registry (`~/.cargo/registry/src/*/<crate>-<old>`, its `Cargo.toml` normalized as
  `[dependencies.laravel-rust]`) and the files of the release commit (`git ls-files`), both with the same driver
  added to their `laravel-rust` dependency, then
  `cargo semver-checks --baseline-root <old> --manifest-path <new>/Cargo.toml`, once with `--all-features` and once
  with `--default-features`. "no semver update required" is what a patch release needs; it doesn't see a changed
  `Debug` output or wording, which the CHANGELOG states.
  Simpler, and the only way when the new version has a feature the old one lacks: let semver-checks read rustdoc JSON.
  A throwaway crate per side depends on the package (`version = "=<old>"` or `path = "<clone>"`, the feature set to
  compare) plus `laravel-rust` with the driver; in it `RUSTC_BOOTSTRAP=1 cargo rustdoc -p <crate> --lib -- -Z
  unstable-options --output-format json`, then `cargo semver-checks check-release --baseline-rustdoc old.json
  --current-rustdoc new.json --release-type patch`. Run it for no features, the default features and all features;
  for "all", the baseline gets the features it has (`ui`), not the new one. Check that the new JSON holds the new
  trait impl (`grep -c '"TS"'`), or the comparison proved nothing.
  Give that `RUSTC_BOOTSTRAP=1` run a build directory of its own (`CARGO_BUILD_BUILD_DIR` too, not only
  `--target-dir`): build scripts that probe for nightly cache it, and the next stable build in the shared directory fails
  with "`#![feature]` may not be used on the stable release channel" (seen in `io-extras`, laravel-rust 0.3.0).
  Simplest for two local trees, checked against laravel-rust 0.3.0: a `git worktree` of each side, both given a
  feature `pg = ["laravel-rust/database-postgres"]` in `[features]`, then from the new one
  `cargo semver-checks --baseline-root <old> --features pg,<the package's own features>`.
- **A minor step in 0.x checks nothing:** from 0.4.x to 0.5.0 semver-checks takes the release as a major one and
  skips every lint ("0 checks: 0 pass, 279 skip", then "no semver update required"). Run it again with
  `--release-type patch` to see what the public API really changed; when that is clean, the CHANGELOG's Semver
  section names where the minor comes from (a migration, a dependency whose types are in the API).
- **A type moved into another crate and re-exported** (`pub use laravel_rust_support::MenuItem;`) shows up as
  `struct_missing` even though `<crate>::MenuItem` still imports: semver-checks doesn't follow a re-export of a foreign
  crate's type. Check the path by hand (`grep 'pub use' src/lib.rs`), and judge the real change yourself (here
  `#[non_exhaustive]` and a constructor): that is the break the Upgrading notes name. Checked with semver-checks 0.52.
- **Measure the public API** without nightly: `RUSTC_BOOTSTRAP=1 RUSTDOCFLAGS="-Z unstable-options --output-format json"
  cargo doc --no-deps`, then read the pub items from the JSON. When types go from `pub` to `pub(crate)`, delete
  `#[cfg(test)]` getters only their own tests call, and move the behavior docs that leave docs.rs.
- **A proc-macro crate's patch:** semver-checks sees only the macros' names, not what they generate. Compare the
  output itself without nightly or `cargo-expand`: `RUSTC_BOOTSTRAP=1 cargo rustc --test <file> -- -Zunpretty=expanded`
  on the old tag and on the release commit (own `CARGO_TARGET_DIR`), then `diff`. `#[derive(TS)]` of ts-rs emits its
  `visit` calls in varying order: compare those lines sorted. Unchanged `tests/ui/*.stderr` with green trybuild show
  the error texts stayed. For a generator, also run it on a real app with old and new (`[patch.crates-io]`,
  `cargo update -p`): its `--check` must stay green (checked with laravel-rust 0.3.0).
- **A `#[deprecated]` alias is tested on its own:** compare each old name with its new one separately
  (`format!("{:?}", new().old())` vs `new().new_name()`). A test of a chain of old names hides an alias turned into a
  no-op when a later call in the chain does the same work.
- **Install like a stranger** before a release: `~/.laravel/bin/laravel new --rust <probe>` (the Composer installer
  has no `--rust`), own throwaway Postgres, follow the README word by word. The fresh scaffold has no `with_providers`
  call yet — the README says it goes into the `Application::configure()` chain. Serve the probe for real (its binary in a
  container, curl with a session), not only through `#[laravel::test]`: tests keep flags in the memory store, so a
  route behind the package's switch hides that a new app has no `features` table (500 `relation "features" does not
  exist`). The README's migrate step adds `laravel::feature::table!();`, and its trait examples compile against the
  starter's `u64` id (`self.id.cast_signed()`) and without fields the starter lacks.
- **"Nothing compiled into release":** build the probe app with `--release` and compare `grep -c -a -F '<text>'` on
  release vs debug binaries (visible texts, header and cookie names). Symbol names like `laravel_rust_<pkg>` are not
  package bytes; take probe strings from the middle of embedded files, not shared Tailwind boilerplate.
- **Bundled frontend in the crate** (devtools only, §10 deviations) needs a license file of the bundled npm packages
  (Vite 8/Rolldown drops `@license` comments) in `include`, and CI checks the checked-in `dist/` against a fresh build.
- **Package + app together:** when the app needs a new package version, build both at once (app against the package
  via `path`/`[patch.crates-io]`), review once, publish after green, then switch path → version. A patch with a new
  version is not used while Cargo.lock holds the old one from crates.io: cargo only warns "patch … was not used in the
  crate graph" and builds the old version. Run `cargo update -p <crate>` and check `cargo tree -i <crate>` shows the
  path before taking any result as evidence for the new version. Code that only builds
  against an unpublished package never goes into a tree others build from.
- **A patch that adds or changes a migration:** prove it on a real app, not only in the package's tests. Build the
  app twice (its Cargo.lock from crates.io = old, `[patch.crates-io]` on the release commit = new, `cargo update -p`
  each; check the binaries differ, e.g. `grep -c -a '<new SQL>'`) with every driver the framework offers. Per driver:
  old `migrate` on an empty database, seed rows of the package's tables, schema dump A and data dump; new `migrate`,
  dump B; new `migrate` on a second empty database, dump C (`pg_dump -s`, `mysqldump --no-data` without
  `AUTO_INCREMENT=`, `mariadb-dump`, `sqlite3 .schema`). Where the old migration ran, A = B and the data are
  unchanged; everywhere B = C, including the half-applied state an old migration that failed on MySQL/MariaDB left
  behind (they commit DDL at once). The framework keeps no checksums of migrations, so editing one that already ran
  re-runs nothing; give it a new file unless it never got through on that driver.
- **A new column the code reads or writes is not a patch**, even for a security fix. `cargo update` pulls a 0.x.PATCH
  without asking, the framework doesn't check for pending migrations at start (laravel-rust 0.3.0: the app starts
  without a warning, only `migrate:status` says `pending`), and every query on the missing column is a 500. Measured:
  a middleware that noted the session on the remember row at each request gave every remembered browser a 500 on
  every page, `/` and the logout included, until `migrate` ran. An app whose deploy runs `migrate --force` before
  switching is safe; every other way isn't, and a CHANGELOG line doesn't reach someone running `cargo update`. Ship
  such a fix in the next 0.MINOR; a patch takes only migrations the old and the new code both run without (an
  index, a column nothing reads yet). Prove it: migrate with the old binary, start the new one without `migrate`,
  sign in and browse.
  To show the public API is untouched: unpack the published `.crate` and the one `cargo package` builds and
  `diff -r` them; identical `src/` is a stronger proof than semver-checks and lists exactly what else changed.
- **A new framework minor is a breaking release of the package** when framework types appear in its public API
  (`ServiceProvider`, `Request`, gates taking `&Request`): `laravel-rust = "0.2"` in a package that was on "0.1" means
  the next minor of a 0.x package (devtools 0.2.1 → 0.3.0), with a CHANGELOG line saying which version apps on the old
  framework stay on. Raise the minimum, then delete code that only served older framework versions.
- **Taking over a third-party crate** (e.g. localization, because its author pinned laravel-rust 0.1): copy it into
  `packages/`, keep its license and a line on its origin in LICENSE, README and CHANGELOG, raise it to our lints and
  docs requirement, and leave out what no app uses instead of maintaining it. `publish = false` until reviewed.
  **The registry download is not the whole project:** crates often leave tests out of the `.crate`
  (`exclude = ["!tests/app.rs"]`, `autotests = false`, explicit `[[test]]` lists). Read the original's Cargo.toml and
  its git repository; count tests per public middleware and provider, not only the total. The copied localization
  had 96 green tests and none for its locale middleware (query, cookie, `Vary`, no cookie on error pages).
- **Cut by concern like Laravel:** authentication (login, registration, reset, verification, 2FA — like Fortify) is
  one package, authorization (roles, permissions) another; 2FA reaches too deep into login to be its own package.
- A test harness that runs one test in a child process must check "1 passed", not only the exit code — a typo in the
  test name runs 0 tests and passes.
- **Moving the history out:** `git subtree split --prefix=packages/<name>`, then `git filter-repo --message-callback`
  that removes people's names, quotes, task/memory ids, reviewer names, internal hosts and tools, finding labels
  (capital letter + number like `B6`, `R1`), plan steps ("Schritt 3") and review conditions — rewriting the sentence
  where it still says something, dropping it only where nothing is left. Show `git log --format=%B` before the push.

## 10. Repository, CI and release: the same for every package

A package grows inside the first app that needs it (`packages/<name>`, `publish = false`) and moves into a
repository of its own before its first release. From then on the app gets it from crates.io like any other
dependency, and changes to it go through `[patch.crates-io]` in a worktree of the app (§9).

### Layout

One public repository per package, named like the crate: `laravel-rust-<name>`. **The crate is the repository root**
(no Cargo workspace), so GitHub and crates.io show the same README, and the package's git history moves over
with `git subtree split --prefix=packages/<name>` unchanged.

```
Cargo.toml  Cargo.lock          the crate; the lockfile is checked in, CI runs --locked
build.rs                        only with migrations: cargo::rerun-if-changed=database/migrations
src/  tests/                    public API tests in tests/, inner workings in the modules
database/migrations/            the package's tables (§1)
resources/lang/{de,en}/         the core's texts, when it has any
resources/js/pages/vendor/<name>/   the pages (§1), where the app gets them
resources/js/vendor/<name>/     components, frame.tsx, ui.tsx (the table hand-over), i18n.ts, toasts.ts
resources/js/tests/             Vitest tests of the UI, setup.ts, shadcn/ stand-ins; not in the crate
package.json  package-lock.json only with a UI: "private": true, devDependencies for the checks; tsconfig.json, vite.config.ts
README.md  README.de.md         §10 README outline; the German one mirrors the English one
CHANGELOG.md  LICENSE           Keep a Changelog; MIT
SECURITY.md                     private reporting via GitHub, latest 0.x minor gets fixes; repo only, not in the crate
rustfmt.toml  clippy.toml  deny.toml  .gitignore (/target, /node_modules)
scripts/rust-like-ci.sh         CI's Rust jobs with the pinned Rust, in Docker (with its own Postgres when needed)
scripts/deny-like-ci.sh         the Dependencies job locally; scripts/check-spelling.sh  American spelling
.github/rust-version            the Rust CI checks with (e.g. 1.100.1)
.github/workflows/ci.yml  .github/workflows/rust-version.yml  .github/dependabot.yml
AGENTS.md  CLAUDE.md (@AGENTS.md)  .agents/skills/
```

Copy `rustfmt.toml`, `clippy.toml`, `deny.toml`, `scripts/`, `.github/`, the frontend config and the lint table from
the newest package repository and change only names; a package does not invent its own CI. **One lint list for
every package:** the Pragmatic Rust Guidelines set plus ours (`unwrap_used`, `expect_used`, `panic`, `todo`,
`dbg_macro` denied, `allow_attributes` warned, `multiple_crate_versions` allowed with its reason) as `[lints.rust]` /
`[lints.clippy]` in the crate (`[workspace.lints.*]` when a macro crate makes it a workspace), and the top of
`lib.rs`:
```rust
#![cfg_attr(docsrs, feature(doc_cfg))]   // docs.rs shows which feature an item needs
#![warn(
    missing_docs,
    missing_debug_implementations,
    clippy::clone_on_ref_ptr,
    clippy::missing_errors_doc,
    clippy::must_use_candidate
)]
```
An app's workspace lints (`laravel-rust-project-setup` §2) are a different list on purpose: an app may leave out
`missing_errors_doc` and `must_use_candidate`, a public crate may not.

### Cargo.toml

```toml
[package]
name = "laravel-rust-<name>"
version = "0.1.0"
edition = "2024"
rust-version = "1.99"                       # the MSRV; CI's MSRV job checks it
description = "Roles and permissions for Laravel for Rust applications."   # one English sentence, the effect
license = "MIT"
repository = "https://github.com/<owner>/laravel-rust-<name>"
readme = "README.md"
keywords = ["laravel", "<up to four more>"]  # at most five, lowercase, each at most 20 characters
categories = ["web-programming"]            # only slugs from crates.io/category_slugs
include = [                                 # anchored with / (§9)
    "/src/**", "/database/**", "/resources/lang/**", "/resources/js/pages/vendor/**", "/resources/js/vendor/**",
    "/build.rs", "/Cargo.toml", "/README.md", "/LICENSE", "/CHANGELOG.md",
]

[package.metadata.docs.rs]
all-features = true                                  # with doc_cfg, each item names the feature it needs
features = ["laravel-rust/database-postgres"]        # §9: no driver, no build

[dependencies]
laravel-rust = { version = "0.3.0", default-features = false, features = ["database"] }  # the oldest that works
```

- No `publish = false`, no `homepage`/`documentation` (docs.rs is found by default).
- Keywords: at most five, lowercase, each **at most 20 characters**. Only crates.io itself checks the length, when
  the version is published; `cargo package` and `cargo publish --dry-run` let a longer one through.
- The framework requirement names the oldest version the package works with; CI's minimum job proves it.
- A dependency gets a comment saying why the framework doesn't cover it and its license (read it from the crate's own
  Cargo.toml, not from memory), or that it already comes with the framework.
- `resources/js/tests` stays out of the crate; `cargo package` warns that `tests/*.rs` aren't included — that's fine.

### CI (`.github/workflows/ci.yml`)

Actions pinned to commit SHAs (Dependabot proposes updates for actions, cargo and, with a UI, npm devDependencies,
weekly). Jobs:

| Job | Steps |
|---|---|
| **Rust** | Rust from `.github/rust-version`; `cargo fmt --all --check`; `cargo clippy --all-targets --all-features --locked -- -D warnings`; `cargo test --all-features --locked`; `RUSTDOCFLAGS=-D warnings cargo doc --no-deps --all-features --locked`; `cargo package --locked` (doc and package with the driver feature, §9) |
| **Core alone** | `cargo clippy --all-targets --no-default-features --locked -- -D warnings` and `cargo test --no-default-features --locked`: rule §6.1. The Core alone job exists only when the package has features; without features the Rust job already is the core alone. |
| **laravel-rust minimum** | `cargo update -p laravel-rust --precise <minimum from Cargo.toml>`, then clippy and tests |
| **Rust (stable)** | clippy and tests on the newest stable, `continue-on-error`, a warning instead of red |
| **MSRV** | `cargo check --all-targets --all-features --locked` on `rust-version` |
| **Dependencies** | `cargo-deny-action` (`rust-version` set, its image's own Rust is too old); `cargo shear --deny-warnings --locked` (installed by pinned version, `ignored-paths` for migrations, trybuild cases and doctest frames); `scripts/check-spelling.sh` (American spelling outside the CHANGELOG's old entries) |
| **Frontend** (with a UI) | Node 24; `npm ci`, `npm audit`, `npm run types:check` (tsc), `npm run check` (vite-plus: oxfmt, oxlint type-aware), `npm test` (Vitest, happy-dom), against the shadcn stand-ins (§9) |

Tests that need a database bring a Postgres service in every job that runs them
(`services: postgres`, `DATABASE_URL=postgres://postgres:postgres@localhost:5432/laravel`); a package with no
database (localization) needs none. `rust-version.yml` proposes the newest stable once a week as a pull request.
`scripts/rust-like-ci.sh` runs the Rust job's steps locally with the pinned version, against a Postgres of its own.

### README outline

```
# Laravel Rust <Name>
<What it does for an application, in two or three sentences.>
This is a community package. It is not made, maintained or endorsed by Laravel. Deutsch: README.de.md
**Early release.** <young, API may change before 1.0, semver via 0.x minors + CHANGELOG.md; in use in a real
application; report vulnerabilities as described in SECURITY.md (absolute GitHub link)> — same sentence in lib.rs
## Requirements            laravel-rust version, Rust version, database, feature table
## 1. Install … ## 6. Switch it on        the six steps of §5, top to bottom, each with its code;
                           1. Install names `<pkg>:ui` and the shadcn/ui components with their `npx shadcn@latest add` line
## Pages                   (with a UI) `<pkg>:ui`, the assert_ui_current test, `<<Pkg>Ui DataTable={…}>`, other libraries
## <topic sections>        what the package does, in the words of its API
## The routes              table: method, path, with ui, as JSON
## Console                 table of commands
## Without Inertia         core only (§7), an example with plain HTML views
## TypeScript              (with a `typescript` feature) the prop types an app's `#[derive(Page)]` passes on
## Configuration
## Updating                (with a UI) one sentence: run `laravel <pkg>:ui` after `cargo update`
## Limitations
## Developing              commands of this repository (CI's steps, frontend checks)
## License
```

SECURITY.md stays out of `include`: GitHub reads it from the repository, where reports are made, and crates.io and
docs.rs ignore it. Link it from the README and the crate docs with an absolute
`https://github.com/<owner>/<repo>/blob/main/SECURITY.md` URL, since a relative link breaks on crates.io and docs.rs
(in `//!`, use a reference link to keep the line short). Enable private vulnerability reporting in the repository
settings, or the "Report a vulnerability" button SECURITY.md points to doesn't exist.

A section the package doesn't need is left out, never filled with "not applicable". Code in the README compiles
against the released version: a doctest, `no_run` with a hidden frame when it needs an app, never `ignore` without
a reason written next to it (the same for `src/` doc comments). The crate compiles the README with
`#[cfg(doctest)] #[doc = include_str!("../README.md")] struct ReadmeDoctests;`, or the framed copies below. Every claim (table names, status codes, licenses)
checked against the code before it goes in.

Doctest the README without showing the frame: GitHub prints rustdoc's hidden `# ` lines as they are (one README had 237
of 732 lines of them). Keep the README's blocks as plain ```` ```rust ```` code a reader would write, and the framed
copies in `docs/readme-examples.md`, which the crate compiles with
`#[doc = include_str!("../docs/readme-examples.md")] #[cfg(doctest)] struct ReadmeExamples;`. A frame every example
shares (the app's `User` model) is one file, `docs/doctests/user.rs`, pulled in with a single hidden line
`# include!(concat!(env!("CARGO_MANIFEST_DIR"), "/docs/doctests/user.rs"));`, in `src/` doc comments too. Put
`/docs/**` into `include`, and `docs/doctests/*.rs` into cargo-shear's `ignored-paths`. A test (`tests/readme.rs`)
compares each README block with the framed copy minus its hidden lines, so they can't drift. A translated README is
compared without comments. Fences indented in a list are found too, or such an example quietly stops being compiled.

### Versions and changelog

- Semver as Cargo reads it for 0.x: **0.MINOR** for anything breaking, **0.x.PATCH** for fixes and additions.
  **The semver rule** (the same words in `laravel-rust-session-start` §10): additive is a patch; whatever an app could
  rely on breaks only in a new minor, including accepting less than before (a refused input, a stricter limit, a
  program that no longer starts). Only a security fix may ship such a break as a patch, with an Upgrading note in the
  CHANGELOG. A crate that registers through `inventory` releases a minor only together with every package that depends
  on it.
- Breaking: the public Rust API, route paths and their prefix default, page props, component names, translation keys,
  a newly required shadcn component, the flag's name, a console command's name or arguments, a migration an app must
  react to, and a new framework minor when framework types are public (§9). A page prop counts in its TypeScript type
  too: an existing field that becomes optional or may be missing (`passkeys: boolean` → `passkeys?: boolean`) breaks
  an app's own code that reads it as `boolean`, so it is a minor even when `cargo semver-checks` sees no Rust change.
  Only a **new** optional field fits a patch (see "Typical mistakes").
- `CHANGELOG.md` in the Keep a Changelog format: one section per version with its date, `Added` / `Changed` /
  `Fixed` / `Removed`; a breaking change says what an app does about it. The first release says where the package
  comes from (it grew inside an application, or the crate it was taken over from).
- Crate and git tag carry the same version: tag `vX.Y.Z` on the release commit.

### Releasing

0. **Before naming the repository**, check that the crate name is free: `https://crates.io/api/v1/crates/<name>`
   answers `404`. Check again right before the first publish: names of the `laravel-rust-*` kind go fast.
   `laravel-rust-<part>` is also the scheme of the framework's own internal crates (`laravel-rust-cache`,
   `-http`, …), and a part still in an open framework pull request already carries its future name there
   (MCP: `laravel-rust-mcp`). Pick a name that says what the package adds (`laravel-rust-mcp-access`), not the bare
   name of a framework part.
   **"Official" is decided by the owners, not by the `repository` field.** Anyone can set `repository`,
   `homepage` and the description to the framework's. `laravel-rust-mcp` appeared on crates.io with
   `repository = github.com/laravel/rust-framework`, but published by a single outside account, pinned to
   `laravel-rust =0.1.3`, while the framework's own MCP was still an unmerged pull request. Check:
   `https://crates.io/api/v1/crates/<name>/owners` against the owners of `laravel-rust`, and whether the commit in
   the `.crate`'s `.cargo_vcs_info.json` exists in the named repository (`gh api repos/<repo>/commits/<sha>`).
1. The release commit is green in CI, and the package and the app that uses it passed one review together (§9). For
   every release after the first, `cargo semver-checks` against the published version agrees with the version number
   (§9).
2. `cargo package --locked` and `cargo publish --dry-run` (with the driver feature); read the file list. Check every
   keyword by hand for at most 20 characters: the dry run doesn't, and crates.io refuses the publish.
3. Publish in dependency order (a package before the packages that depend on it); the registry token is set only for
   that one command, never written to a file, a log or the shell history. An agent doesn't read the token itself: a
   small script fetches it from the secret store and hands it to `cargo publish` as `CARGO_REGISTRY_TOKEN`, so it
   appears in no transcript. A failed publish stops the release; report it, don't retry with changes.
   **A package that depends on another one of the same round** gets its lockfile anew after that one is published.
   Symptom: `cargo package --locked` at the release commit fails with `failed to select a version for the
   requirement laravel-rust-<sibling> = "^X.Y.Z"`, and `Cargo.lock` lists the sibling **without `source` and
   `checksum`**. Cause: the lock was resolved while the sibling came as a path through `[patch.crates-io]`; such a
   path entry doesn't pass `--locked`, not even once the sibling is on crates.io. Rule: after publishing the sibling,
   `cargo update -p laravel-rust-<sibling>`; the lock diff is only `source` and `checksum`, and the checksum equals
   the one crates.io names (`https://crates.io/api/v1/crates/<sibling>/<version>`). Start from the lock the tests
   ran with (the one resolved with the patch), not from an older one in the history: resolved anew from an older
   lock, cargo keeps that lock's versions of third-party crates, and the published package was never tested with
   them (seen with laravel-rust 0.3: 16 crates one patch version below the tested lock). Check it by comparing the
   `(name, version)` pairs of both locks: only the siblings may differ, and only in `source` and `checksum`. Commit that, and review, rebuild
   and publish **that lock commit**: the release hash of a dependent package is fixed only after it, never before.
4. Tag `vX.Y.Z` and push the tag only after `cargo publish` succeeded: a tag pushed first stays on a version that
   was never released when the publish fails.
5. Check the crates.io page (README, metadata, links) and that docs.rs built the version.
6. The app switches `path`/`[patch.crates-io]` to the version, runs `laravel <pkg>:ui`, and drops the copy in
   `packages/`.

A release on crates.io is final; a mistake is fixed by a new version and, when it is harmful, a yank.

### Deviations of laravel-rust-devtools (each with its reason)

- **Workspace** (`crates/laravel-rust-devtools`, `frontend/`) instead of the crate at the root: its UI is a toolbar
  bundled by its own Vite build into the crate's `dist/`, not pages in the app's layout; the frontend is a project of
  its own with Playwright tests. The crate's `readme` is the repository's `README.md` (`readme = "../../README.md"`),
  so GitHub and crates.io still show the same text.
- **Prebuilt bundle instead of `devtools:ui`**: the toolbar is standalone, not part of the app's pages, so it ships
  built, with the licenses of what it bundles, and its own components instead of the app's shadcn/ui.
- **Release build job**: it checks that a release build contains none of the developer tools.
- **No Postgres**: its tests run on in-memory SQLite.
- **Switch**: `.env` and debug builds (§3).
- **Fixed address `/_devtools`** instead of a prefix the app chooses: a developer tool needs one fixed, known
  address, as Telescope and Debugbar have, and the pill finds its own API there on every page.

### Deviations of laravel-rust-wayfinder (each with its reason)

- **No `ui` feature:** it has no pages. Its frontend part is a small TypeScript runtime
  (`resources/js/wayfinder.ts`, in the crate's `include`) that `wayfinder:generate` writes into the app next to the
  generated route functions, as Laravel Wayfinder does.
- **`package.json` without a UI:** `"private": true`, devDependencies only for `tsc`, vite-plus and Vitest of that
  runtime; the Frontend job runs as with a UI, its tests against generated fixture files instead of shadcn stand-ins.
  Still no npm package.
- **No `database`, no Postgres:** the framework without default features; its tests need no database, `.env` or server.
- **Generated files instead of `<pkg>:ui` and `assert_ui_current`:** every file starts with
  `// Generated by `wayfinder:generate`. Do not edit.`; the command replaces and removes only files with that line,
  and `wayfinder:generate --check` in the app's CI fails when the checked-in files don't match the routes.
- **Switch:** none (§3).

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
- Unanchored `include` patterns → `cargo package` trips over `node_modules/*/README.md`.
- `cargo clippy -p <pkg>` fails deep in `laravel-rust-database`: not your bug, lint the workspace (the app brings the DB driver).
- `cargo doc`/`cargo package` without the driver feature → fails in `laravel-rust-database`.
- Framework minor bumped in the package, version only as a patch release → apps get two framework versions.
- A package repository with its own CI shape, lint set or README order → whoever knows one package no longer knows all.
- A command that writes files into the app replaces one there without its header, or writes through a symbolic link —
  including the link a temporary file name may already be — or leaves a fixed-name temporary file behind on failure.
- A generator that drops handlers with non-ASCII names without a word, or compares listed file names without NFC.
- A runtime that copies a framework rule, checked only against hand-picked examples.
- A `const fn` check that panics (path, name, format) behind a macro the package's users call: in a `const` item it
  fails the build, but `let x = the_macro![…]` only panics when it runs. Put the macro's expression in `const { … }`
  (inline const, Rust 1.79), so every form is checked at compile time; for a patch release that only moves
  guaranteed panics to the build, `cargo semver-checks --release-type patch` stays green (laravel-rust-support 0.1.1).
- A `compile_fail` doctest as the only proof of such a check: it passes for *any* error, a missing `include_str!`
  file or a typo included, and rustdoc compares the `E0080` after `compile_fail` only on nightly. Make the snippet
  fail only by the check (input that exists and is otherwise valid), build the same line once in a scratch example
  and read the error, and keep a valid twin that compiles. Remove the `const { }` once: the doctest must go red.
- A test that counts any panic as a refusal (`catch_unwind(..).is_err()`): an index out of bounds inside the check
  passes as well, and mutants in the check survive. Downcast the payload (`&str`, then `String`) and compare the
  message; test the accepted edge cases too (`.a`, `..x`, a name exactly as long as a prefix, an input shorter than
  it). Prefer `split_at_checked` over hand-written length checks in `const fn` parsers: no index can go wrong.
- Settings folded into the switch's value (`{"enabled": true, "areas": …}`) → a second way to switch, and switching
  off can lose them.
- A settings flag named other than `<package>_<what>` (`mcp-access.areas`) → found only after the release, when the
  name already sits in databases.
- A feature test that calls `.header` twice to send a duplicate → the second replaces the first; test duplicates on a
  `HeaderMap` (§9).
- A crate name checked only at `cargo publish` → the repository, commands and texts carry a name that is taken.
- A crate taken for "official" because its `repository` points at the framework → check its owners and its
  `.cargo_vcs_info.json` commit first; the framework's own part may still be an open pull request.
- A keyword longer than 20 characters → the dry run passes, the real publish fails at crates.io.
- A guard that returns `Ok(None)` for an API → a bare 401 without `WWW-Authenticate`, and a browser redirected to the
  login page (§9).
- A route parameter not named like the bound model (`{token}` for `ApiToken`) → 500 at runtime (§9).
- `derive(Debug)` on a struct with a plain token or a request's headers → the token lands in the log (§0, rule 2).
- An app that translates a package's errors by a copy of their English text → a patch with new wording drops the
  translation silently; take `MESSAGES` (§0, rule 1).
- `pub const LIST: [T; N]` → the next entry is a breaking change; a slice (§0, rule 4).
- A field added to an exported TypeScript type of the package's pages (`interface McpToken { every_area: boolean }`)
  as required in a patch → an app whose own tests or pages build that type fails `types:check` after `<pkg>:ui`;
  `cargo semver-checks` doesn't see TypeScript. In a patch a new prop is optional (`every_area?: boolean`) and the page
  treats a missing one as before; check the app's `types:check` after `<pkg>:ui` before releasing.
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
- Trusting `cargo semver-checks` for a changed type of a `pub` field (`Option<bool>` → an enum) → it has no lint for
  that and reports "no semver update required"; such a change is breaking all the same (new minor in 0.x).
- Teaching an existing derive to accept a type it refused (a `Timestamp` field described as `string`) by rewriting
  the field's type by name → a type of the app's own by that name that worked before breaks. Autoref/autoderef
  specialization (pick the old path when the type has the trait, the new one otherwise) closes that hole but opens
  others the compiler checks before any method is chosen: every type the expansion names must be well-formed
  (`Wrapper<String>` fails the app's `T: Copy`), tuples can't hold an unsized alias, and a blanket trait method of
  the same name in the app's scope wins the lookup. Two reviews found four breaks; `cargo semver-checks` sees none of
  them. In a patch, leave such a derive as it is and point to the attribute macro the type can carry instead (a
  type of its own with `#[typescript]`); take the change only into a minor, with trybuild `pass` cases against the
  published version (laravel-rust 0.3.0, ts-rs 12).
- A UI state the browser keeps (`localStorage`) honored on every screen → a place chosen on a desktop, or kept from an
  older version, comes back where it no longer fits (a toolbar across a phone's lower edge). Derive what is shown from
  the kept value and the screen, and keep the value unchanged; a fix that changes only the default misses every browser
  that already stored one.

- A 0.x **minor** of a package that registers through `inventory`/`linkme` (wayfinder's pages, menus, permission
  catalogs), released alone → Cargo can't unify it with the `0.y` the dependent packages ask for, the graph holds
  two copies with two registers, and the app's command reads only one: every page of the dependent packages vanishes
  from the generated output, without an error (seen: wayfinder 0.4 on a branch, all 12 pages of the authentication
  package gone from `pages.ts`). Keep such a change additive and release it as a patch, or release every dependent
  package with it. `cargo tree -i <crate> -d` shows the split; compare the app's generated output before and after.
- Comparing the sha256 of a `.crate` across commits → `cargo package` writes the HEAD commit into
  `.cargo_vcs_info.json`, and in a workspace the main crate's embedded `Cargo.lock` names the macro crate's checksum:
  any commit after the review, even one touching only `package.json`, changes both hashes. Put everything of the
  release into the release commit before the review; if something came after, unpack both and `diff -r` (only
  `.cargo_vcs_info.json` and that one `checksum` line may differ), and report the hashes of the release HEAD.
- Hashing a `.crate` in a clone that lies below a folder with `.cargo/config.toml` holding `[patch.crates-io]` → cargo
  reads every config up the path, so `cargo package` resolves with the patch, rewrites the lock it packs
  (`[[patch.unused]]` or a path entry) and the sha256 differs from a clean clone's and from crates.io's. Hash only in
  fresh clones under a path with no such config (no `.cargo/config.toml` in any parent folder), two of them, and compare.
- A handler that takes `Request` before another extractor → "this function can't handle requests" (`Handler` not
  implemented). `Request` is the **last** argument (laravel-rust 0.3.0).
- A public handler (`roles::edit`) that gains an extractor in a patch, `Request` for something the page now shows →
  a router takes any arity, so apps that mount the package's routes notice nothing, but an app that calls the handler
  itself no longer compiles: that is a break, as the CHANGELOG already calls it for other handlers. `cargo
  semver-checks` reports it (`function_parameter_count_changed`) **only with the feature that compiles the handlers**
  (`ui`); without it, it says "no semver update required". Run it for every public feature set, and move what needs
  the new argument to the next minor (laravel-rust 0.3.0, semver-checks 0.52).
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
  tests without a request stay free; the middleware marks its request with a hidden context value
  (`laravel::context::add_hidden`) so a try counts once. A stricter limit on what used to pass is a patch only as a
  security fix with an Upgrading note (laravel-rust 0.3.0).

## Review checklist

- [ ] Core builds and its tests pass **without** `ui`; Inertia only behind `ui`.
- [ ] Exactly one `#[flag(name = "<package>")]` in front of the routes, on/off only; further settings in a flag of their own named `<package>_<what>`; checks, revoking and the settings page work while it is off; no env/trait/always-on switch (DevTools, localization and Wayfinder excepted, §3).
- [ ] Filters drop what doesn't parse (echo `null`) and list nothing for a valid value naming nothing; date filters use checked arithmetic, both calendar edges tested (§9).
- [ ] Every UI action reachable as Rust function, JSON (`wants_json`) and console command (`app.discover`).
- [ ] Routes under a prefix the app chooses, guarded by the flag; pages work without a menu entry.
- [ ] Every route with a bound model tested once; guard errors carry their `WWW-Authenticate` challenge; whatever a guard provides is tested with a real credential, not `acting_as` (§9).
- [ ] Menu items as data (label, href, flag); the flag from `<flag as Feature>::NAME`; no menu placement or permission inside the package.
- [ ] With a UI: files in `resources/js/(pages/)vendor/<pkg>`, listed in `pages!` of `laravel-rust-support` and tested with `unlisted`; `laravel <pkg>:ui` checks the shadcn components first (exact `npx shadcn@latest add` line, writes nothing), then writes with the header line, replacing and removing only its own files (§9); toast texts in `toasts.ts`; `assert_ui_current` with the uniform message; all tested.
- [ ] UI takes base components from `@/components/ui`, ships its lean frame, gets only the `DataTable` handed in, uses only theme variables; README lists the shadcn components at Install.
- [ ] UI imports nothing from the core but its public API.
- [ ] Who-may checks go through a trait/gate the app implements; no app roles or admin names in the package.
- [ ] Texts de + en inside the package; props, component names, keys and required shadcn components treated as semver API.
- [ ] README follows the §10 outline: six install steps, `<pkg>:ui` sentence and shadcn list at Install, Updating, "Without Inertia" example; README.de.md says the same.
- [ ] No private type in a public signature; `i64` ids.
- [ ] Errors as documented constants and in `MESSAGES` (names prefixed with the package); the app takes the list, no copy of the text (§0).
- [ ] Secret names, rate-limit keys and stored random secrets through `laravel-rust-support` (`is_secret_name`/`SecretNames`, `ClientKey`, `sha256_hex`/`same_hash`), no own list or hash.
- [ ] Every secret a newtype with redacted `Debug`; no `derive(Debug)` on a public struct holding a secret or request headers; a `{:?}` test with counter-proof per type (§0).
- [ ] Check paths take the declared type; names arriving as text are checked in `boot` (§0).
- [ ] Public lists are slices, not arrays of fixed length (§0).
- [ ] From the second release on, `cargo semver-checks` against the published version agrees with the version (§9).
- [ ] Installed like a stranger from the README; release binary checked.
- [ ] Framework bump released as a breaking package version when framework types are public.
- [ ] Taken-over crate: tests of the original repository checked, every public middleware/provider has its own test.
- [ ] A runtime that re-implements a framework rule is compared with the framework by a generated fixture (§9).
- [ ] A command that writes into the app stops at files without its header and at symbolic links, writes each file through a `tempfile` that `Drop` removes on failure, keeps `umask` permissions, and writes nothing then (§9).
- [ ] Header checks a test request can't reach (twice, bytes beyond visible ASCII) are unit-tested on a `HeaderMap`, with a counter-proof (§9).
- [ ] Repository layout, lint set, `deny.toml`, `scripts/` and CI jobs as in §10; actions pinned; all jobs green.
- [ ] Cargo.toml: English description, MIT, repository, readme, ≤ 5 keywords of ≤ 20 characters each (checked by hand, the dry run doesn't), valid categories, anchored `include` list with the UI folders, docs.rs features with the driver, dependency comments with checked licenses; framework minimum proven by the minimum job; `cargo package` file list read.
- [ ] package.json (with a UI, or Wayfinder's runtime) private, only for the checks; `npm audit` clean.
- [ ] Crate name free on crates.io (checked before naming the repository and before the first publish), and not the bare name of a framework part.
- [ ] CHANGELOG entry for the version; crate and tag versions equal; tag pushed after the publish.
- [ ] Repository history and texts hold no secrets, hostnames, internal labels or infrastructure.
- [ ] Any deviation from this skill has the maintainer's yes and is listed here.
- [ ] The plan names the Laravel concept and where Rust does it better.
- [ ] Public API reads like Laravel: names say the effect, no flag arguments, documented examples.
