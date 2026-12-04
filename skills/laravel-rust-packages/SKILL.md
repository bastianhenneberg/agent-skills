---
name: laravel-rust-packages
description: The one pattern every Laravel for Rust package of ours follows — headless core, optional Inertia/React UI shipped as a dependency, exactly one framework feature flag. Use when creating a package, moving code out of an app into a package, adding pages or a menu to a package, writing a package README, or reviewing package work.
---

# Laravel Rust Packages: one pattern for all

Checked against **laravel-rust 0.1.5**.
Whoever knows one of our packages knows all of them: one line, no mixed ways. A deviation needs a reason and the
maintainer's yes, and is written down here.

Framework APIs: read `<docs>/packages.md`, `feature-flags.md`, `requests.md` (path via
`.agents/skills/writing-laravel-rust-apps/scripts/docs-path.sh`). Do not guess an API; the sketches below are checked
against those docs. Models: Laravel Fortify + starter kits, Horizon/Pulse, Django allauth, Better-Auth.

## 0. The public API reads like Laravel

A package is read far more often than it is written — by whoever installs it, reviews it or checks what it does to
their app. Its public API should read like Laravel's own: a person sees what happens without opening the source.

- Builder and function names say the effect: `DevtoolsServiceProvider::new().with_gate(LoggedIn)`,
  `feature::activate(two_factor)`, `Token::for_user(&user)` — not `configure(opts)` or `init(cfg, true)`.
- No boolean or positional flags in public signatures; a named builder method or an enum per option.
- Few public types, each documented with a runnable example; private plumbing stays `pub(crate)`.
- README and docs use the same words as the code, and the six install steps (§5) read top to bottom.

## 1. Core without UI, UI optional as a dependency

| Part | Contains | Shipped as |
|---|---|---|
| **Core** (always) | logic, migrations, routes (prefix configurable), middleware, events, texts de/en, the flag, console commands | crate + one `ServiceProvider` |
| **UI** (optional) | Inertia/React pages, profile sections, menu items as data | Cargo feature `ui` + npm package, **as a dependency** |

**Why:** apps without Inertia must be able to use the core; our apps must get page updates with the package update,
which a copied UI never does. Rejected: always-UI, two UIs,
copying the UI into the app.

```toml
# right — UI behind a feature; inertia only when ui is on (packages.md: keep default features off)
[dependencies]
laravel-rust = { version = "0.1", default-features = false, features = ["database"] }
[features]
ui = ["laravel-rust/inertia"]
```
Wrong: pages under the app's `resources/js/pages/` (state of MCP and permissions on 04.12.2026); `cp -r` of package pages into the app.

## 2. Three ways to the data, all from the core

1. **Rust functions** (public API, documented).
2. **JSON** on the same routes when the client asks for it (`request.wants_json()`, like Fortify).
3. **Console commands** so the package works with no pages at all (like `passport:client`).

**Why:** a package must be usable without any UI; Weg-2 apps build their own pages against these.

```rust
// right — one handler, page or JSON
pub async fn index(request: Request) -> laravel::Result<Response> {
    let tokens = Token::for_user(&user).await?;
    if request.wants_json() {
        return Ok(Json(tokens).into_response());
    }
    Ok(inertia::render("Mcp/Tokens", props! { tokens }).into_response()) // only with feature "ui"
}

/// Revoke a token by id.
#[command("mcp:revoke")]
pub async fn revoke(console: &mut Console /* , args … */) { /* calls the same core function as the handler */ }
```
Wrong: logic only inside a handler; a command or JSON route that re-implements what the handler does.

## 3. Exactly one switch: a framework feature flag

Each package has one application-wide flag, `#[flag(name = "<package>")]`, stored in the `features` table, switched only
with `feature::activate` / `feature::deactivate`. Our super-admin page calls these; a foreign app calls the same.

**Why:** one way to switch every package — not database here, `.env` there and "always on" elsewhere. Already this way: `module.manager`, `module.crm`, `mcp`, `authentication`, `theme`.

```rust
// right — in the package; #[flag] needs no registration (see feature-flags.md, laravel-rust-mcp's `mcp`)
#[flag(name = "two_factor")]
fn two_factor() -> bool { false }

route.prefix(&config.path).middleware(RequireFeature::new(two_factor)).group(|route| { /* … */ });
```
Wrong: `TWO_FACTOR_ENABLED=true` in `.env`; a package trait `fn enabled()`; "always on"; env **and** DB side by side.
**Only exception:** `laravel-rust-devtools` — a developer tool, not an app module. `.env` and debug builds are only the
hard lock, so it can never be on in production. **Who** sees it is still the app's decision, through `DevtoolsGate`
(rule 8); from 0.2.0 the gate may also let someone in itself, e.g. a logged-in super admin plus a switch. The key stays
the way in for apps without login.

## 4. Pages, menu, look

- **Pages** have their own address (`/mcp/tokens`), prefix configurable by the app, render inside the app's layout and
  work without any menu entry (like Horizon at `/horizon`).
- **Menu** items are data: name, route, required permission, flag. **Where** they show up is the app's decision.
- **shadcn**: the UI ships every shadcn component it uses. Colours, radii, fonts come only from the app's shadcn theme
  variables, with shadcn defaults as fallback. The app adds one `@source` line for the package files.

**Why:** the package does not know the app's menu; relying on the app's components breaks
as soon as the app builds one differently.

```rust
// shape of a menu item (our convention, not a framework type)
pub struct MenuItem { pub label: &'static str, pub route: String, pub permission: &'static str, pub flag: &'static str }
pub fn menu() -> Vec<MenuItem> { /* … */ }
```
```css
/* right — app's resources/css/app.css */
@source '../../node_modules/laravel-rust-mcp/resources/js';
```
```tsx
// right — package-local component, theme tokens only
import { Button } from '../ui/button';       // shipped by the package
<div className="bg-card text-card-foreground rounded-lg">…</div>
// wrong
import { Button } from '@/components/ui/button'; // the app's component
<div className="bg-[#0a5cff] rounded-[12px]">…</div>  // hard-coded look
```

## 5. Installing: six steps, same for every package

1. `cargo add <pkg> --features ui` and `npm install <pkg>`
2. `providers.add(<Pkg>ServiceProvider::new(…))` in `src/app.rs`
3. `laravel migrate`
4. Connect users and permissions (trait on `User`, app's rights) — **the app does this**
5. What only the app can know, e.g. its MCP tools — **the app does this**
6. Hang the menu items in, switch the flag on

Every package README uses exactly these six headings, plus a "Without Inertia" section (Weg 2).

## 6. Boundary rules

1. The core knows nothing about the UI. It compiles and is tested without the `ui` feature, React and Inertia.
2. The UI uses only the core's public API. No side door: if the UI needs a trick, the thing belongs in the core.
3. Page props and translation keys are public API (semver).

## 7. Weg 1 / Weg 2

- **Our apps: always Weg 1** — the shipped UI, everywhere the same.
- **Foreign apps without Inertia: Weg 2** — core only, own pages against JSON/Rust functions; README shows an example
  with plain HTML views. `laravel new --rust` already brings Inertia + React, so most apps fit Weg 1.

## 8. The package asks the app who may do something

A package knows no roles, admins or login structure of the app. It asks the app through a trait or gate the app
implements (`User` trait, `DevtoolsGate`, policies); the answer comes from the app's own rights.

**Why:** the DevTools must not depend on our super-admin structure — the login structure always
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

Learnings from laravel-rust-permissions and laravel-rust-devtools (laravel-rust 0.1.4/0.1.5):

- **Private types stay private:** `Inject<T>` in a `pub` handler pulls `T` into the public API ("type is more private
  than the item"). Resolve inside the handler with `laravel::resolve::<T>().await?` and have the provider always
  register an instance.
- **The app's user type without generics everywhere:** a builder like `keep_for_self::<U>()` stores a fn pointer
  `actor::<U>` that loads `request.user::<U>()` and returns only what the package needs (id, flags). Routes and
  handlers stay non-generic.
- **Measure the public API** without nightly: `RUSTC_BOOTSTRAP=1 RUSTDOCFLAGS="-Z unstable-options --output-format json"
  cargo doc --no-deps`, then read the pub items from the JSON. When types go from `pub` to `pub(crate)`, delete
  `#[cfg(test)]` getters only their own tests call, and move the behaviour docs that leave docs.rs.
- **Install like a stranger** before a release: `~/.laravel/bin/laravel new --rust <probe>` (the Composer installer
  has no `--rust`), own throwaway Postgres, follow the README word by word. The fresh scaffold has no `with_providers`
  call yet — the README says it goes into the `Application::configure()` chain.
- **"Nothing compiled into release":** build the probe app with `--release` and compare `grep -c -a -F '<text>'` on
  release vs debug binaries (visible texts, header and cookie names). Symbol names like `laravel_rust_<pkg>` are not
  package bytes; take probe strings from the middle of embedded files, not shared Tailwind boilerplate.
- **Bundled frontend in the crate** needs a licence file of the bundled npm packages (Vite 8/Rolldown drops
  `@license` comments) in `include`, and CI checks the checked-in `dist/` against a fresh build.
- **Package + app together:** when the app needs a new package version, build both at once (app against the package
  via `path`/`[patch.crates-io]`), review once, publish after green, then switch path → version. Code that only builds
  against an unpublished package never goes into a tree others build from.
- **Cut by concern like Laravel:** authentication (login, registration, reset, verification, 2FA — like Fortify) is
  one package, authorisation (roles, permissions) another; 2FA reaches too deep into login to be its own package.
- A test harness that runs one test in a child process must check "1 passed", not only the exit code — a typo in the
  test name runs 0 tests and passes.

## Typical mistakes

- Pages live in the app instead of the package → foreign apps get a core nobody can operate.
- A `.env` switch next to the DB flag.
- The UI reads data past the public API (direct query, private module).
- The UI imports the app's shadcn components or hard-codes colours.
- Missing `@source` line → package pages render without Tailwind styles.
- `cargo clippy -p <pkg>` fails deep in `laravel-rust-database`: not your bug, lint the workspace (the app brings the DB driver).

## Review checklist

- [ ] Core builds and its tests pass **without** `ui`; UI only behind `ui` + npm package.
- [ ] Exactly one `#[flag(name = "<package>")]`; no env/trait/always-on switch (DevTools excepted).
- [ ] Every UI action reachable as Rust function, JSON (`wants_json`) and console command.
- [ ] Routes under a configurable prefix, guarded by the flag; pages work without a menu entry.
- [ ] Menu items as data (name, route, permission, flag); no menu placement inside the package.
- [ ] UI ships its own shadcn components, uses only theme variables; README documents variables and `@source`.
- [ ] UI imports nothing from the core but its public API.
- [ ] Who-may checks go through a trait/gate the app implements; no app roles or admin names in the package.
- [ ] Texts de + en inside the package; props and keys treated as semver API.
- [ ] README: six install steps + Weg 2 example.
- [ ] No private type in a public signature; `i64` ids.
- [ ] Installed like a stranger from the README; release binary checked; bundled licences shipped.
- [ ] Any deviation from this skill has the maintainer's yes and is listed here.
- [ ] Public API reads like Laravel: names say the effect, no flag arguments, documented examples.
