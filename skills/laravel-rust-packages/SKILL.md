---
name: laravel-rust-packages
description: The one pattern every Laravel for Rust package of ours follows — headless core, optional Inertia/React UI shipped as a dependency, exactly one framework feature flag. Use when creating a package, moving code out of an app into a package, adding pages or a menu to a package, writing a package README, or reviewing package work.
---

# Laravel Rust Packages: one pattern for all

Checked against **laravel-rust 0.1.5**. Source: Bastian, 04.12.2026, decision memory #6500, learning #6504, task #10673.
Whoever knows one of our packages knows all of them. Bastian: „ich will keinen gemischten Weg haben … es muss eine
einheitliche Linie da drin sein.“ A deviation needs a reason and Bastian's yes, and is written down here.

Framework APIs: read `<docs>/packages.md`, `feature-flags.md`, `requests.md` (path via
`.agents/skills/writing-laravel-rust-apps/scripts/docs-path.sh`). Do not guess an API; the sketches below are checked
against those docs. Models: Laravel Fortify + starter kits, Horizon/Pulse, Django allauth, Better-Auth.

## 1. Core without UI, UI optional as a dependency

| Part | Contains | Shipped as |
|---|---|---|
| **Core** (always) | logic, migrations, routes (prefix configurable), middleware, events, texts de/en, the flag, console commands | crate + one `ServiceProvider` |
| **UI** (optional) | Inertia/React pages, profile sections, menu items as data | Cargo feature `ui` + npm package, **as a dependency** |

**Why:** apps without Inertia must be able to use the core; our apps must get page updates with the package update
(„Wenn da Updates in den Seiten sind, sollten die schon mitkommen“, 04.12.2026, #6500). Rejected: always-UI, two UIs,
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

**Why:** task #10673 — „ohne jede Oberfläche bedienbar“; Weg-2 apps build their own pages against these.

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

**Why:** Bastian, 04.12.2026: „Nicht einmal Datenbank, ENV, immer aktiv. Also es muss eine einheitliche Linie da drin
sein.“ (#6500). Already this way: `module.manager`, `module.crm`, `mcp`, `authentication`, `theme`.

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

**Why:** Bastian, 04.12.2026 (#10673): the package does not know the app's menu; relying on the app's components breaks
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

**Why:** Bastian, 04.12.2026: the DevTools must not depend on our super-admin structure — the login structure always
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
- [ ] Any deviation from this skill has Bastian's yes and is listed here.
