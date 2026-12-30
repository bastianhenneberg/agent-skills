---
name: laravel-rust-package-releasing
description: Tests, CI, repository and release of a Laravel for Rust package of ours — test helpers and stand-ins a package needs, the database driver and anchored include patterns for cargo doc/package, cargo-semver-checks and what it misses, when a change is a patch, a minor or breaking, one repository layout, one Cargo.toml, one CI, one README outline, CHANGELOG and Upgrading, publishing and comparing .crate hashes, product packages released by git tag, moving a package out of an app. Use when setting up or changing a package's tests, repository or CI, writing its README or CHANGELOG, choosing a version, publishing, or reviewing a release. The package's design (core, UI, flag, routes, MCP tools, app hooks) is laravel-rust-packages; load that one for code.
---

# Laravel Rust Packages: tests, CI and releasing

Checked against **laravel-rust 0.3.0** and the packages as published on 2026-12-16. This is the second half of
`laravel-rust-packages`: that skill says what a package is (core, UI, flag, the three ways to the data, hooks), this
one how it is tested in CI, kept in a repository, versioned and published. "packages §N" below means a section of
`laravel-rust-packages`. Whoever knows one package's repository knows all of them; a deviation needs a reason and the
maintainer's yes, and is listed in §3.

## 1. Tests and packaging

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
  The same holds for a feature: a helper only the tests behind `#[cfg(feature = "mcp")]` use (a test app, a counter)
  is dead code in the Core alone job's `clippy --no-default-features` while every other job is green. Put it inside
  the `#[cfg(feature = …)]` module of the helpers, with its imports (laravel-rust 0.3.0).
- **Per-request memory in tests:** values the package remembers for the request (a holder's permissions, settings)
  stay remembered inside one `#[laravel::test]` after a command or request changed them. Assert on the database
  (`user.roles()`), or read once per test, instead of reading the remembered value twice.
- **`acting_as` skips the guard:** `AuthenticateVia` lets a test's acting user through without calling the guard, so
  whatever the guard puts on the request (a token, its abilities) is missing. Extractors and middleware that need it
  answer 401 then; test them with a real credential (`.token(&plain)`), and say so in the README's testing section.
- **A login page in a test crate is not found by itself:** the framework discovers `#[laravel::auth::page(login)]` in
  the app's crate only, so a package's test app answers a browser guest `401` instead of redirecting to the login
  page. Register the test crate: `auth.session::<…>().discover(env!("CARGO_CRATE_NAME"))`. Test that redirect once:
  a package's own rights middleware that answers a missing user with `401` makes `Authenticate` in front of it
  untested for JSON, and a mutant without `Authenticate` survives every JSON test.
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

**Writing MCP tools under concurrency** (the rules — early locks, retries since mcp-access 0.10, stale errors —
are packages §2):

- *Test:* the suite runs inside a test transaction and can't see this. Prove it with a probe on a real database
  without `refresh_database` (PG, MySQL, MariaDB, SQLite), two `tools/call` requests joined, each with its own token
  (mcp-access limits calls per token), and a counter-proof on the code before the fix. Keep the probe in the
  repository as an `#[ignore]`d test with a script that starts the four databases.
  - *Symptom:* the counter-proof without SQLite's first lock still passes. *Cause:* the test account's `may()` reads
    nothing from the database, so nothing reads before the package function's own lock. *Rule:* on every driver the
    probe signs in with an account whose rights are read from the database each time, as an application with roles
    does. On MySQL the probe asserts an invariant (distinct positions, every change counted), since nothing fails there.
  - Pin the order in the normal suite too: record the statements with `db::listen` and assert that between `begin` and
    the first read of the rights only the record locks come, as many as the arguments name.
  - The ignored probes run in every CI run on every driver, each on a database of its own; the guard requires the
    probe's variable to name exactly the URL in `DATABASE_URL`. Give MariaDB a `mariadb://` URL, or the driver treats
    it as MySQL.
  - *Symptom:* `cargo test -- --include-ignored` empties the developer's own database. *Cause:* without
    `refresh_database` the test runs on the database `DATABASE_URL` names, not on a copy, and starts with
    `migrate:fresh`. *Rule:* the test asserts an environment variable only its script sets, before anything else.

## 2. Versions, semver and the release of a package with its app

Learnings from laravel-rust-permissions, laravel-rust-mcp-access, laravel-rust-devtools, laravel-rust-localization,
laravel-rust-wayfinder, laravel-rust-api-tokens and the packages after them (laravel-rust 0.1.4 to 0.3.0):

- **`cargo semver-checks` with a database driver:** it builds the crate inside a generated probe crate and can't pass
  a dependency's feature (`--features laravel-rust/database-postgres` is refused), and without a driver
  `laravel-rust-database` doesn't compile. Let it read rustdoc JSON instead. It doesn't see a changed `Debug` output or
  wording, which the CHANGELOG states.
  A throwaway crate per side depends on the package (`version = "=<old>"` or `path = "<clone>"`, the feature set to
  compare) plus `laravel-rust` with the driver; in it `RUSTC_BOOTSTRAP=1 cargo rustdoc -p <crate> --lib -- -Z
  unstable-options --output-format json`, then `cargo semver-checks check-release --baseline-rustdoc old.json
  --current-rustdoc new.json --release-type patch`. Run it for no features, the default features and all features;
  for "all", the baseline gets the features it has (`ui`), not the new one. Check that the new JSON holds the new
  trait impl (`grep -c '"TS"'`), or the comparison proved nothing.
  Give that run a build directory of its own (`CARGO_BUILD_BUILD_DIR` too, not only `--target-dir`): build scripts cache
  that they found nightly, and the next stable build there fails ("`#![feature]` may not be used").
  Simplest for two local trees, checked against laravel-rust 0.3.0: a `git worktree` of each side, both given a
  feature `pg = ["laravel-rust/database-postgres"]` in `[features]`, then from the new one
  `cargo semver-checks --baseline-root <old> --features pg,<the package's own features>`.
- **A changed signature in an impl of a framework trait is invisible to it:** laravel-rust 0.4.0 made
  `RequestGuard::user` take `&mut Request`; the package's guard changed with it, and semver-checks still reported
  235/235 against the release before, as the trait isn't the package's. Name such a change in the Upgrading notes
  yourself.
- **A public type that loses `Copy` often takes `const` with it:** its consuming `const fn` methods no longer compile as
  `const`. Both are breaks and belong in the CHANGELOG.
- **A minor step in 0.x checks nothing:** from 0.4.x to 0.5.0 semver-checks takes the release as a major one and
  skips every lint ("0 checks: 0 pass, 279 skip", then "no semver update required"). Run it again with
  `--release-type patch` to see what the public API really changed; when that is clean, the CHANGELOG's Semver
  section names where the minor comes from (a migration, a dependency whose types are in the API).
  The same holds with your own rustdoc JSONs (`--baseline-rustdoc`, the way for a package that builds only with a
  driver): `0.20` → `0.21` counts as major, and without `--release-type minor` it reports success after 0 checks.
  Read the count in the output, never only "no semver update required". Its generated crate ignores
  `[patch.crates-io]`: on an unpublished sibling it can't run until that one is out; say "not runnable" in the report.
- **Packing against an unpublished sibling.** `cargo package` resolves the sibling from crates.io and fails before
  it is out. To test the `.crate` anyway: `cargo package --allow-dirty --exclude-lockfile --no-verify`, unpack it,
  and run `cargo --config 'patch.crates-io.<sibling>.path="<clone>"' test --doc` there; the real `cargo package`
  follows the sibling's publish. In a throwaway worktree of a dependent repository write the `[patch.crates-io]` into
  its `Cargo.toml` (never the real tree's): `--config 'patch…'` didn't take effect for clippy there.
- **`RUSTC_BOOTSTRAP` for rustdoc alone.** Set for the whole build it can break a dependency whose build script probes
  for nightly features (`cap-primitives`: "`#![feature]` may not be used"). Name a wrapper in `RUSTDOC` instead, a
  script holding `RUSTC_BOOTSTRAP=1 exec rustdoc "$@"`.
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
- **Test the crate as it is published.** `cargo package` builds the crate but runs no tests: a doctest that reads a
  file with `include_str!` passes in the repository and fails in the `.crate` when `include` leaves the file out
  (support 0.1.4). Before a release unpack the `.crate` into an empty folder and run `cargo test --locked` there, and
  diff `cargo package --list` against the previous release.
- **A lock update can change checked-in generated files.** After `cargo update` a patch of laravel-rust-wayfinder may
  write different TypeScript (0.4.2 encodes the leading slash of a first wildcard), and the package's "types are
  current" test fails though no route changed. Run its bless test and the page checks, and commit the regenerated
  file with `Cargo.lock`.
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
- **Bundled frontend in the crate** (devtools only, §3 deviations) needs a license file of the bundled npm packages
  (Vite 8/Rolldown drops `@license` comments) in `include`, and CI checks the checked-in `dist/` against a fresh build.
- **Package + app together:** when the app needs a new package version, build both at once (app against the package
  via `path`/`[patch.crates-io]`), review once, publish after green, then switch path → version. A patch with a new
  version is not used while Cargo.lock holds the old one from crates.io: cargo only warns "patch … was not used in the
  crate graph" and builds the old version. Run `cargo update -p <crate>` and check `cargo tree -i <crate>` shows the
  path before taking any result as evidence for the new version. Code that only builds
  against an unpublished package never goes into a tree others build from.
  **Keep the patch out of the repositories:** `[patch.crates-io]` goes into `.cargo/config.toml` of the folder **above**
  the clones. `cargo shear`, `cargo deny` and containers that mount that folder see it too, which `--config` doesn't
  reach. Don't change the file during a `--locked` run, and take it away before you pack or hash a crate (Typical
  mistakes). Check that shared crates are there once (`grep -c 'name = "laravel-rust-support"' Cargo.lock` → 1): two
  versions are two `Text` types, and the package alone doesn't show it.
  After each publish delete that crate's line, run `cargo fetch` (`cargo update -p` answers "did not match any
  packages") and compare `src/`, `resources/` and `lang/` of the published crate with the clone you tested. Once the
  published one was newer than the clone, and only this showed it.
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
- **Moving the history out:** `git subtree split --prefix=packages/<name>`, then `git filter-repo --message-callback`
  that removes people's names, quotes, task/memory ids, reviewer names, internal hosts and tools, finding labels
  (capital letter + number like `B6`, `R1`), plan steps ("Schritt 3") and review conditions — rewriting the sentence
  where it still says something, dropping it only where nothing is left. Show `git log --format=%B` before the push.

## 3. Repository, CI and release: the same for every package

A package grows inside the first app that needs it (`packages/<name>`, `publish = false`) and moves into a
repository of its own before its first release. From then on the app gets it from crates.io like any other
dependency, and changes to it go through `[patch.crates-io]` in a worktree of the app (§2).

### Layout

One public repository per package, named like the crate: `laravel-rust-<name>`. **The crate is the repository root**
(no Cargo workspace), so GitHub and crates.io show the same README, and the package's git history moves over
with `git subtree split --prefix=packages/<name>` unchanged.

```
Cargo.toml  Cargo.lock          the crate; the lockfile is checked in, CI runs --locked
build.rs                        only with migrations: cargo::rerun-if-changed=database/migrations
src/  tests/                    public API tests in tests/, inner workings in the modules
database/migrations/            the package's tables (packages §1)
resources/lang/{de,en}/         the core's texts, when it has any
resources/js/pages/vendor/<name>/   the pages (packages §1), where the app gets them
resources/js/vendor/<name>/     components, frame.tsx, ui.tsx (the table hand-over), i18n.ts, toasts.ts
resources/js/tests/             Vitest tests of the UI, setup.ts, shadcn/ stand-ins; not in the crate
package.json  package-lock.json only with a UI: "private": true, devDependencies for the checks; tsconfig.json, vite.config.ts
README.md  README.de.md         §3 README outline; the German one mirrors the English one
CHANGELOG.md  LICENSE           Keep a Changelog; MIT
SECURITY.md                     private reporting via GitHub, latest 0.x minor gets fixes; repo only, not in the crate
rustfmt.toml  clippy.toml  deny.toml  .gitignore (/target, /node_modules)
scripts/rust-like-ci.sh         CI's Rust jobs with the pinned Rust, in Docker (with its own Postgres when needed)
scripts/deny-like-ci.sh         the Dependencies job locally
scripts/check-spelling.sh       American spelling; scripts/spelling-exceptions  what it may skip, each with its reason
docs/readme-examples.md  docs/doctests/   the README's examples with their frames (§3 README outline)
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
include = [                                 # anchored with / (§1)
    "/src/**", "/database/**", "/resources/lang/**", "/resources/js/pages/vendor/**", "/resources/js/vendor/**",
    "/build.rs", "/Cargo.toml", "/README.md", "/docs/readme-examples.md", "/docs/doctests/**", "/LICENSE",
    "/CHANGELOG.md",
]

[package.metadata.docs.rs]
all-features = true                                  # with doc_cfg, each item names the feature it needs
features = ["laravel-rust/database-postgres"]        # §1: no driver, no build

[dependencies]
laravel-rust = { version = "0.3.0", default-features = false, features = ["database"] }  # the oldest that works
```

- No `publish = false`, no `homepage`/`documentation` (docs.rs is found by default).
- Keywords: only crates.io itself checks their length, when the version is published; `cargo package` and
  `cargo publish --dry-run` let a longer one through.
- The framework requirement names the oldest version the package works with; CI's minimum job proves it.
- A dependency gets a comment saying why the framework doesn't cover it and its license (read it from the crate's own
  Cargo.toml, not from memory), or that it already comes with the framework.
- `resources/js/tests` stays out of the crate; `cargo package` warns that `tests/*.rs` aren't included — that's fine.

### CI (`.github/workflows/ci.yml`)

Actions pinned to commit SHAs (Dependabot proposes updates for actions, cargo and, with a UI, npm devDependencies,
weekly). Jobs:

| Job | Steps |
|---|---|
| **Rust** | Rust from `.github/rust-version`; `cargo fmt --all --check`; `cargo clippy --all-targets --all-features --locked -- -D warnings`; `cargo test --all-features --locked`; `RUSTDOCFLAGS=-D warnings cargo doc --no-deps --all-features --locked`; `cargo package --locked` (doc and package with the driver feature, §1) |
| **Core alone** | `cargo clippy --all-targets --no-default-features --locked -- -D warnings` and `cargo test --no-default-features --locked`: rule 1 of packages §6. The Core alone job exists only when the package has features; without features the Rust job already is the core alone. |
| **Default features** | what an app gets that names no feature: `cargo clippy --all-targets --locked -- -D warnings`, `cargo test --locked` and `cargo package --locked` with the driver feature alone. Only when `default` isn't empty; the other jobs don't cover it |
| **laravel-rust minimum** | `cargo update -p laravel-rust --precise <minimum from Cargo.toml>`, then clippy and tests |
| **Rust (stable)** | clippy and tests on the newest stable, `continue-on-error`, a warning instead of red |
| **MSRV** | `cargo check --all-targets --all-features --locked` on `rust-version` |
| **Dependencies** | `cargo-deny-action` (`rust-version` set, its image's own Rust is too old); `cargo shear --deny-warnings --locked` (installed by pinned version, `ignored-paths` for migrations, trybuild cases and doctest frames it reports, never a pattern that matches nothing); `scripts/check-spelling.sh` (American spelling; the same script in every package, see "Typical mistakes") |
| **Frontend** (with a UI) | Node 24; `npm ci`, `npm audit`, `npm run types:check` (tsc), `npm run check` (vite-plus: oxfmt, oxlint type-aware), `npm test` (Vitest, happy-dom), against the shadcn stand-ins (§1) |

Tests that need a database bring a Postgres service in every job that runs them
(`services: postgres`, `DATABASE_URL=postgres://postgres:postgres@localhost:5432/laravel`); a package with no
database (localization) needs none. `rust-version.yml` proposes the newest stable once a week as a pull request.
`scripts/rust-like-ci.sh` runs the Rust job's steps locally with the pinned version (rustup on `rust:1`,
`laravel-rust-project-setup` §4), against a Postgres of its own (data on `--tmpfs`, `laravel-rust-testing` §5).
Put the spelling check and cargo-shear at its start, with the version `ci.yml` names. Before a release is handed to
review, also run what it still leaves out (cargo-deny, the frontend's `npm ci`/`audit`/`types:check`/`check`/`test`,
MSRV, laravel-rust minimum).
**The reviewer compares the run with `ci.yml`.** Symptom: the full local run is green, the push is red in "American
spelling". Cause: the verdict rested on `rust-like-ci.sh`, which left that step out. Rule: list the steps of
`.github/workflows/ci.yml`, run each one the script leaves out, and name in the verdict what ran. In the starter,
`like-ci.sh` without arguments leaves out `rust-features`; run it as well. Publish only once the hosted CI is green in
every job on exactly the release commit.
Before raising `.github/rust-version`, lint every package with the new Rust (`laravel-rust-project-setup` §4).

### README outline

```
# Laravel Rust <Name>
<What it does for an application, in two or three sentences.>
This is a community package. It is not made, maintained or endorsed by Laravel. Deutsch: README.de.md
**Early release.** <young, API may change before 1.0, semver via 0.x minors + CHANGELOG.md; in use in a real
application; report vulnerabilities as described in SECURITY.md (absolute GitHub link)> — same sentence in lib.rs
## Requirements            laravel-rust version, Rust version, database, feature table
## 1. Install … ## 6. Switch it on        the six steps of packages §5, top to bottom, each with its code;
                           1. Install names `<pkg>:ui` and the shadcn/ui components with their `npx shadcn@latest add` line
## Pages                   (with a UI) `<pkg>:ui`, the assert_ui_current test, `<<Pkg>Ui DataTable={…}>`, other libraries
## <topic sections>        what the package does, in the words of its API
## The routes              table: method, path, with ui, as JSON
## Console                 table of commands
## Without Inertia         core only (packages §7), an example with plain HTML views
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
`# mod user { include!(concat!(env!("CARGO_MANIFEST_DIR"), "/docs/doctests/user.rs")); }` and `# use user::User;`, in
`src/` doc comments too: rustdoc wraps an example with a statement in `fn main`, where a bare `include!` of a file of
items fails (`non-statement macro in statement position: include`, `expected expression, found keyword pub`), and a
module may stand in a function body. Add a hidden `# fn main() {}` only to an example made of items alone; next to an
expression at the top level (`# laravel::Application::configure()…`) rustdoc warns `the main function of this doctest
won't be run as it contains expressions at the top level`, and points at the file's last line, not at that example.
Put `"/docs/readme-examples.md"` and `"/docs/doctests/**"` into `include`. In a workspace package (devtools) both
belong in the crate's folder, next to its `Cargo.toml`: `include` can't reach the repository root, and a holder that
reads `../../../docs/readme-examples.md` builds in the repository but not from the published crate. Add
`docs/doctests/*.rs` to cargo-shear's `ignored-paths` only when `cargo shear` reports a
file there (a frame that only another frame includes, such as an `account.rs` that includes `user.rs`): with
`--deny-warnings`, cargo-shear 1.14.1 also fails on a pattern that matches nothing (`redundant ignored paths
pattern`). Run the pinned shear after every change to that list; `scripts/rust-like-ci.sh` doesn't run it. A test (`tests/readme.rs`)
compares each README block with the framed copy minus its hidden lines, so they can't drift. A translated README is
compared without comments. Fences indented in a list are found too, or such an example quietly stops being compiled. Every file a
doctest holder pulls in with `include_str!` (a translated `README.de.md`, `docs/…`) is in `include` too:
`cargo package` and docs.rs build without it and notice nothing, but `cargo test --doc` on the published crate fails.
Run it with `--all-features` in the unpacked `.crate` (§2).

### Versions and changelog

- Semver as Cargo reads it for 0.x: **0.MINOR** for anything breaking, **0.x.PATCH** for fixes and additions.
  **The semver rule** (the same words in `laravel-rust-session-start` §10): additive is a patch; whatever an app could
  rely on breaks only in a new minor, including accepting less than before (a refused input, a stricter limit, a
  program that no longer starts). Only a security fix may ship such a break as a patch, with an Upgrading note in the
  CHANGELOG. A crate that registers through `inventory` releases a minor only together with every package that depends
  on it.
- Breaking: the public Rust API, route paths and their prefix default, page props, component names, translation keys,
  a newly required shadcn component, the flag's name, a console command's name or arguments, a migration an app must
  react to, and a new framework minor when framework types are public (§2). A page prop counts in its TypeScript type
  too: an existing field that becomes optional or may be missing (`passkeys: boolean` → `passkeys?: boolean`) breaks
  an app's own code that reads it as `boolean`, so it is a minor even when `cargo semver-checks` sees no Rust change.
  Only a **new** optional field fits a patch (see "Typical mistakes").
- **A dependency whose types the package shows** (a trait it implements for its own public type, a trait bound or
  parameter of a public function, a re-export, a supertrait) is part of the public API. Raising it to a version Cargo
  counts as incompatible (in 0.x: `0.5` → `0.6`) is a new minor of the package, with an Upgrading note that names
  the dependencies to raise in the same step: an app on the new dependency would otherwise build two copies of it,
  and their types don't match. Behind an optional feature it counts the same. Measure before deciding: a dependency
  only in `[dev-dependencies]` reaches no app, so raising it needs no release at all, and it starts no cascade among
  the packages that require this one. `cargo semver-checks` sees none of this (235/235 green for two such raises,
  0.52); grep `src/` for the dependency's paths and read which ones stand in `pub` items. Checked with
  laravel-rust 0.3.
- **A dependency's own release that refuses more** (rmcp 3.13 answering a tool call with `"arguments": null`
  by -32602, where 3.12 let it through to the tool's rules): the package refuses nothing of its own, and everyone on
  the package's current version gets it from `cargo update` within the requirement already. Raise the requirement to
  that version, so every lock answers alike, in a **patch** with an Upgrading note naming the new answer; a minor
  would only make every dependent package follow for something upstream already does. Before deciding, probe the
  answers on the old and the newest version (crates.io may have several newer ones than the pull request names),
  check that the refusal comes before any authorization or lookup and tells nothing, and test the new answer with a
  counter-proof on a lock with the old version (laravel-rust 0.3.0, mcp-access 0.10.1).
- **A security raise of a dev dependency (vite-plus) needs no release** when it is in `devDependencies` and
  `package.json` is not in the crate's `include`: raise it on main, leave the version alone. Take the fixed version from
  **every** advisory, not from the one you were told about: `npm audit` counts packages, and "1 high" was one package
  with five, four fixed in 1.11.1 and the fifth only in 1.12.0
  (`npm audit --json | jq -r '.vulnerabilities[].via[] | objects | "\(.url) \(.range)"'`). Raise the core alias with it
  (`laravel-rust-inertia` §5), in `overrides` too; then only vite-plus's tree may move in the lock, and the count of
  `"libc"` stays. Check every repository that has it, those released by git tag too.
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
   **The name also fixes the UI.** `pages!` derives `<package>` from the crate name without `laravel-rust-`, and a
   page outside `pages/vendor/<package>/` and `vendor/<package>/` doesn't compile: renaming the crate (for example
   because the name turned out to be taken) moves both folders, renames every Inertia page (`vendor/<package>/…`) and
   the `<package>:ui` command, and the app has to write the pages again and follow in its own paths (aliases,
   exclusions, imports). Other commands of the package (`tenants:create`) keep their names. Checked against
   laravel-rust-support 0.1.2.
   **"Official" is decided by the owners, not by the `repository` field.** Anyone can set `repository`,
   `homepage` and the description to the framework's. `laravel-rust-mcp` appeared on crates.io with
   `repository = github.com/laravel/rust-framework`, but published by a single outside account, pinned to
   `laravel-rust =0.1.3`, while the framework's own MCP was still an unmerged pull request. Check:
   `https://crates.io/api/v1/crates/<name>/owners` against the owners of `laravel-rust`, and whether the commit in
   the `.crate`'s `.cargo_vcs_info.json` exists in the named repository (`gh api repos/<repo>/commits/<sha>`).
1. The release commit passed the full run of **every** job, with the tests per feature, on exactly this commit (a
   commit after the run needs a new one, except the lock commit in 3); it is green in CI, and the package and the app
   that uses it passed one review together (§2). For
   every release after the first, `cargo semver-checks` against the published version agrees with the version number
   (§2).
   **Before any publish, prove the exact release commits in the starter app** (or the app the package is made for):
   `[patch.crates-io]` on each package's release hash, `cargo update -p` and `cargo tree -i` to see the paths, then
   the app's full test run, its UI commands (`<pkg>:ui`, `wayfinder:generate`) and a look at the changed pages. In
   one round this probe found what the package's review and its builder had both missed: a retried transaction that
   saved a setting without its log entry. A hash changed after the probe needs the probe again.
   **Raising a sibling also raises it in the prose.** README (translations included), guide and Upgrading notes name
   versions in install lines and sentences that no compiler, doctest or test checks. Before the release commit search
   them for every sibling's name and the package's own previous version, and compare each with `Cargo.toml`; name the
   version in the notes ("raise `laravel-rust-mcp-access` to 0.15").
   **Commit messages of a public repository are English**, titles included; check `git log --format=%B <tag>..` before
   the review. To reword afterwards: `git rebase --exec` with a script that runs `git commit --amend -F <new message>`
   for each commit; `git diff <old HEAD> HEAD` must be empty. The hashes are new, so the full run and the review's
   sha256 are too.
2. `cargo package --locked` and `cargo publish --dry-run` (with the driver feature); read the file list.
   **Pack exactly as you publish, and before main is pushed.** Symptom: every CI job, the full run and the review are
   green, and the publish stops in `cargo package`; main is pushed and has no tag. Cause: the crate's `default` had
   `passkeys` without `ui`, a set nobody had built: CI ran all features and none, the reviewer packed with `ui`. Rule:
   the reviewer packs with the default features and builds the library with every combination:
   ```bash
   F=(passkeys ui typescript mcp testing); red=0
   for ((b = 0; b < 1 << ${#F[@]}; b++)); do
       s=laravel-rust/database-postgres
       for i in "${!F[@]}"; do ((b >> i & 1)) && s+=",${F[i]}"; done
       cargo clippy --lib --locked --quiet --no-default-features --features "$s" -- -D warnings ||
           { echo "red: $s"; red=1; }
   done
   exit $red
   ```
   `--lib`, because the dev-dependencies of the tests switch `testing` on and hide the gap.
   Counter-proof: both checks go red on the commit before the fix. When it happens after the push: never rewrite main,
   put the fix on top and keep the version, since nothing was released under it; the new hash needs its own full run,
   review and sha256 (laravel-rust-authentication 0.23.0).
3. Publish in dependency order (a package before the packages that depend on it); the registry token is set only for
   that one command, never written to a file, a log or the shell history. An agent doesn't read the token itself: a
   small script fetches it from the secret store and hands it to `cargo publish` as `CARGO_REGISTRY_TOKEN`, so it
   appears in no transcript. A failed publish stops the release; report it, don't retry with changes.
   A round goes out in waves: the core first, then what depends on it, each with its lock commit on the published core,
   then what depends on those.
   **A package that depends on another one of the same round** gets its lockfile anew after that one is published.
   Symptom: `cargo package --locked` at the release commit fails with `failed to select a version for the
   requirement laravel-rust-<sibling> = "^X.Y.Z"`, and `Cargo.lock` lists the sibling **without `source` and
   `checksum`**. Cause: the lock was resolved while the sibling came as a path through `[patch.crates-io]`; such a
   path entry doesn't pass `--locked`, not even once the sibling is on crates.io. Rule: after publishing the sibling,
   `cargo update -p laravel-rust-<sibling>`; the lock diff is only `source` and `checksum`, and the checksum equals
   the one crates.io names (`https://crates.io/api/v1/crates/<sibling>/<version>`). (When the sibling's release hash is
   fixed, its sha256 can go in before it is out; a new hash of the sibling then needs a new one.) Start from the lock
   the tests
   ran with (the one resolved with the patch), not from an older one in the history: resolved anew from an older
   lock, cargo keeps that lock's versions of third-party crates, and the published package was never tested with
   them (seen with laravel-rust 0.3: 16 crates one patch version below the tested lock). When `cargo update -p` doesn't
   find a path entry, write `source` and `checksum` from the index into the lock yourself; `cargo metadata --locked`
   says whether it holds. Check it by comparing the
   `(name, version)` pairs of both locks: only the siblings may differ, and only in `source` and `checksum`. Commit that, and review, rebuild
   and publish **that lock commit**: the release hash of a dependent package is fixed only after it, never before.
   In a chain of packages each gets its own lock commit right before its release, and `git diff --stat <reviewed> HEAD`
   shows only `Cargo.lock`. The reviewer packs that commit themselves in a fresh clone and compares the sha256 with the
   builder's; one that only repeats the builder's number proves nothing.
   **The lock commit needs no second full local run** when all of this holds: the diff to the fully tested commit is
   only `source` and `checksum` of siblings, their published content is what was tested, and on the lock commit, without
   any patch, `cargo deny`, MSRV, `cargo package --locked`, the doctests in the unpacked `.crate` and the tests on one
   database are green. The hosted CI must still be green in every job on it. Any other changed line needs the full run.
   To put the lock commit between the change and the release without `-i`: `git checkout --detach <change>`,
   `git cherry-pick <lock> <release>`, `git branch -f main HEAD`; `git diff <old head> HEAD` must show only the lock.
   **Dev-dependencies count for the order too:** `cargo package` resolves them, so a package that needs a sibling only
   in its tests still comes after it.
   **The package's own entry in `Cargo.lock` follows the version only when cargo runs.** Symptom: after the release
   commit raises `version` in `Cargo.toml`, the next local build rewrites one line of `Cargo.lock`, the package's own
   version; a release commit without that line fails every `--locked` step of CI. Cause: nothing ran cargo between
   the edit and the commit. Rule: after raising the version, run
   `cargo metadata --format-version 1 > /dev/null` (or any build) and commit the one-line lock diff in the release
   commit; `git status` before the commit shows it.
   **In a workspace publish by name:** `cargo publish -p <crate>`, never `--workspace`. Symptom: the sha256 differs from
   the review's, and `--locked` fails inside the crate. Cause: an unchanged macro crate, long published, was packed
   along, and the lock in the main crate then carries its local checksum.
   **A `git bundle` made with `origin/main..HEAD` names `HEAD`, not `main`:** look with `git bundle list-heads`, fetch
   that ref, and compare the hash; a failed fetch leaves the old state in place.
4. Tag `vX.Y.Z` and push the tag only after `cargo publish` succeeded: a tag pushed first stays on a version that
   was never released when the publish fails.
5. Check the crates.io page (README, metadata, links) and that docs.rs built the version.
   To see whether a published crate is what a clone holds, compare contents: unpack the `.crate` and `cmp` each file
   with the clone's, `Cargo.toml.orig` with its `Cargo.toml`. A commit hash or `diff -rq` over both folders reports
   differences that are none (the normalized `Cargo.toml`, files `include` leaves out). Read the diff of `Cargo.lock`
   too: an edge that is gone shows a dropped dependency.
6. The app switches `path`/`[patch.crates-io]` to the version, runs `laravel <pkg>:ui`, and drops the copy in
   `packages/`.
   `<pkg>:ui` belongs to **every** raise of a package with pages, a patch too: each file's header names the version.
   Without it the app's `assert_ui_current` test fails with "the pages … aren't the ones of version x.y.z", which looks
   like a fault in the code. Run it for each package raised, then `wayfinder:generate`, and commit both with the lock.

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
- **Switch**: `.env` and debug builds (packages §3).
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
- **Switch:** none (packages §3).

### Product packages: released by git tag, never on crates.io

A product package (a feature of one product, such as chat, contacts or meetings, built on our packages) differs from
the framework packages above in one way: it never goes to crates.io. Its repository is public on GitHub, its version
is the git tag `vX.Y.Z` on a commit whose CI is green, and the app depends on it with `git = "…", tag = "vX.Y.Z"`.
Everything else (layout, lints, README outline, CHANGELOG, semver, reviews) is as above.
- **No `cargo package` and no publish step** once it depends on another product package by git tag: `cargo package`
  refuses with `all dependencies must have a version requirement specified when packaging. dependency
  laravel-rust-<other> does not specify a version`. A CI copied from a crates.io package (the Rust job,
  `rust-like-ci.sh`) has that step; remove it and say why in a comment there and in `AGENTS.md`. The clean
  `--locked` build of CI at the tagged commit covers what an app builds from the tag. Run `cargo package --locked`
  once locally when setting the CI up: it fails at once, not at the end of a full run.
- Tag only after the release commit is green in CI and passed review; a tag that moves later changes what apps build.
  A fix is a new tag, never a moved one.

## Typical mistakes

- A companion file with its own version (`package.json` of the tooling, a lock, a manifest) left behind at the
  release → the package says two versions. Raise it in the release commit and keep a test that compares it with
  `CARGO_PKG_VERSION`.
- A `pub` item nothing uses → clippy can't see it in a library (everything public counts as used), and it becomes API
  to keep. Search each `pub fn`/`pub struct` outside `src` and the tests (`rg -w <name>` over the README, the app and
  the other packages) before a release, and make it `pub(crate)` or remove it (before 1.0 in a minor).
- A workaround for a framework gap spread over the code → nobody knows when it can go. Keep such code in one place
  (`src/framework_gaps.rs` or a module of that name) with the issue it waits for and the condition to remove it, and
  look at it with every framework release.
- A `const fn` check that panics (path, name, format) behind a macro the package's users call: in a `const` item it
  fails the build, but `let x = the_macro![…]` only panics when it runs. Put the macro's expression in `const { … }`
  (inline const, Rust 1.79), so every form is checked at compile time; for a patch release that only moves
  guaranteed panics to the build, `cargo semver-checks --release-type patch` stays green (laravel-rust-support 0.1.1).
- A `compile_fail` doctest as the only proof of such a check: it passes for *any* error, a missing `include_str!`
  file or a typo included, and rustdoc compares the `E0080` after `compile_fail` only on nightly. Make the snippet
  fail only by the check (input that exists and is otherwise valid), build the same line once in a scratch example
  and read the error, and keep a valid twin that compiles. Remove the `const { }` once: the doctest must go red.
  Write the code after it (`compile_fail,E0080`); without nightly, `RUSTC_BOOTSTRAP=1 cargo test --doc` (in a build
  directory of its own) makes rustdoc compare it too.
- A test that counts any panic as a refusal (`catch_unwind(..).is_err()`): an index out of bounds inside the check
  passes as well, and mutants in the check survive. Downcast the payload (`&str`, then `String`) and compare the
  message; test the accepted edge cases too (`.a`, `..x`, a name exactly as long as a prefix, an input shorter than
  it). Prefer `split_at_checked` over hand-written length checks in `const fn` parsers: no index can go wrong.
- A required field added to an exported TypeScript type of the pages in a patch → an app that builds that type fails
  `types:check` after `<pkg>:ui`. In a patch a new prop is optional and the page treats a missing one as before.
- An optional dependency left behind by a rebuild (a feature used to need it, now a dependency always there brings it)
  → nothing fails. `cargo shear --deny-warnings` names it (`misplaced_optional_dependency`); run it after every change
  of the features, not only in CI.
- Trusting `cargo semver-checks` for a changed type of a `pub` field (`Option<bool>` → an enum), a parameter or a return
  value (`&T` → `Option<&T>`) → it has no lint for that and reports "no semver update required"; such a change is
  breaking all the same (new minor in 0.x).
- Teaching an existing derive to accept a type it refused (a `Timestamp` field described as `string`) in a patch → every
  way breaks somebody: rewriting the field's type by name hits an app's own type of that name, and autoref
  specialization fails on `Wrapper<String>`, unsized aliases and a trait method of the same name in scope (two reviews
  found four breaks; `cargo semver-checks` sees none). In a patch leave the derive and point to the attribute macro the
  type can carry (`#[typescript]`); change it only in a minor, with trybuild `pass` cases against the published version
  (laravel-rust 0.3.0, ts-rs 12).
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
- Raising `package-lock.json` with an old npm → 11.6.2 dropped the `libc` fields of all optional packages (28 → 0), and
  `npm ci` may then pick the wrong binary. Use a current one, `npx npm@latest install --package-lock-only`, and count
  `"libc"` in the file before and after.
- Hashing a `.crate` in a clone below a folder whose `.cargo/config.toml` holds `[patch.crates-io]` → `cargo package`
  resolves with the patch, rewrites the lock it packs, and the sha256 differs from crates.io's. Hash only in fresh
  clones with no such config in any parent folder, two of them, and compare.
- A `[[patch.unused]]` entry left in `Cargo.lock` by such a patch → `cargo deny` fails, though every test is green.
  Before the release commit run `cargo update -w` without the patch, and `grep -c 'patch.unused' Cargo.lock` must print
  0. The same entry means a patch never took effect: one whose version doesn't meet the requirement in `Cargo.toml`
  (`"0.1.0"` with a patched 0.2.0) builds the published crate, with only a warning, and a comparison compares it with
  itself. Raise the requirement, then check the crate's `source` in `Cargo.lock`.
- A public handler (`roles::edit`) that gains an extractor in a patch, `Request` for something the page now shows →
  a router takes any arity, so apps that mount the package's routes notice nothing, but an app that calls the handler
  itself no longer compiles: that is a break, as the CHANGELOG already calls it for other handlers. `cargo
  semver-checks` reports it (`function_parameter_count_changed`) **only with the feature that compiles the handlers**
  (`ui`); without it, it says "no semver update required". Run it for every public feature set, and move what needs
  the new argument to the next minor (laravel-rust 0.3.0, semver-checks 0.52).
- A removed name in British spelling (`labelled`) still named in the README or the docs → `check-spelling.sh` fails
  the Dependencies job, although the name is gone from the code. Outside the CHANGELOG's old entries call it "the old
  alias" (laravel-rust-audit 0.10.0).
- A default exception written as a prefix (`/_devtools*` for another package's routes) → the monitor compares route
  *patterns*, not paths, so the prefix also hid an app's own routes such as `/_devtools_reports/{report}`. A default
  exception names exactly the patterns the other package registers (`/_devtools-routes`, `/_devtools-routes/*`), and
  its tests check what it must **not** match (`/_devtoolsx`, `/_devtools_reports/{report}`) next to what it must
  (laravel-rust-monitor 0.10.1).
- A CI check that reads its exceptions file as code → a pull request that changes only that file switches the job
  off or runs code in it. Seen in the spelling check: a value pasted into the perl source ran `system(..)`, `skip` as a
  git pathspec turned the check off with an empty value, `src` or `*`, and a failing `git grep` counted as "nothing
  found". Rules: exceptions are data and reach a program through the environment
  (`WORD=$w perl -pe 's/(?<![\w-])\Q$ENV{WORD}\E(?![\w-])//gi'`), never its source; `skip` takes only an existing
  file as `:(exclude,literal)`, `word` only one whole word that is itself a finding; anything else, and any exit code
  of `git grep` but 0 and 1, ends with 2. Probe each form with an attack (code, a regex break-out, an empty value, a
  folder, a glob, part of a word): exit 2 and no side effect. Copy the shared `scripts/check-spelling.sh` from the
  newest package instead of writing one; a package's own spellings go into `scripts/spelling-exceptions`, one per line
  (`skip <file>`, `word <word>`) with its reason above it (laravel-rust 0.3.0).
- A doc example that calls `laravel::now()` → it compiles and panics when run: the clock needs an application.
  Parse a fixed timestamp instead, and run `cargo test --doc` after every change to an example; clippy and
  `cargo doc` don't run examples (laravel-rust 0.5.0).
- A new variant of an enum the package stores or serializes → the release before it can't read rows the new one
  wrote, so an app's rollback ends with the first such row. Say so in the Upgrading notes, or ship the reading side
  one release ahead (`laravel-rust-backend` §3.6).
- Vendored framework skills refreshed file by file, or only the `SKILL.md`s → stale scripts stay (`docs-path.sh` beside
  laravel-rust 0.4.0's `docs-path.mjs`). Replace each framework skill folder whole from the framework's tag and check
  `diff -r` is empty; leave third-party skills (`skills-lock.json`) alone. `docs-path.mjs` prints with `console`, so
  oxlint's `no-console` refuses it under `.agents/skills` and the `.claude/skills` link: put both into
  `lint.ignorePatterns` with the reason, as an application from the starter does (checked with laravel-rust 0.4.0).

## Review checklist

- [ ] README follows the §3 outline: six install steps, `<pkg>:ui` sentence and shadcn list at Install, Updating, "Without Inertia" example; README.de.md says the same.
- [ ] From the second release on, `cargo semver-checks` against the published version agrees with the version (§2).
- [ ] Installed like a stranger from the README; release binary checked.
- [ ] Framework bump released as a breaking package version when framework types are public.
- [ ] Taken-over crate: tests of the original repository checked, every public middleware/provider has its own test.
- [ ] A runtime that re-implements a framework rule is compared with the framework by a generated fixture (§1).
- [ ] Header checks a test request can't reach (twice, bytes beyond visible ASCII) are unit-tested on a `HeaderMap`, with a counter-proof (§1).
- [ ] Repository layout, lint set, `deny.toml`, `scripts/` and CI jobs as in §3; actions pinned; all jobs green.
- [ ] Cargo.toml: English description, MIT, repository, readme, ≤ 5 keywords of ≤ 20 characters each (checked by hand, the dry run doesn't), valid categories, anchored `include` list with the UI folders, docs.rs features with the driver, dependency comments with checked licenses; framework minimum proven by the minimum job; `cargo package` file list read.
- [ ] package.json (with a UI, or Wayfinder's runtime) private, only for the checks; `npm audit` clean; its version
      follows the crate's, kept by a test.
- [ ] Full run of every job, with the tests per feature, on the release commit itself (§3 Releasing).
- [ ] Packed with the default features, and the library built with every feature combination, before main is pushed.
- [ ] Before the publish: the starter (or the target app) built and tested against the exact release hashes.
- [ ] Packages with pages: tested in the app together with the versions they are released with (shared props included).
- [ ] The reviewer's own sha256 of the final commit equals the builder's; since the reviewed commit only `source` and
      `checksum` in `Cargo.lock`, no `[[patch.unused]]`; a workspace crate published with `-p`.
- [ ] Commit messages since the last tag in English; after rewording, the diff to the old HEAD is empty.
- [ ] The app ran `<pkg>:ui` for every raised package with pages, patches included.
- [ ] No dead `pub` item; framework workarounds in one place, each with the condition to remove it.
- [ ] Crate name free on crates.io (checked before naming the repository and before the first publish), and not the bare name of a framework part.
- [ ] CHANGELOG entry for the version; crate and tag versions equal; tag pushed after the publish.
- [ ] Repository history and texts hold no secrets, hostnames, internal labels or infrastructure.
- [ ] README examples compile from the published crate: `docs/readme-examples.md` and `docs/doctests/` beside the crate's `Cargo.toml` and in `include`; unpacked `.crate` passes `cargo test --doc --all-features`.
- [ ] `scripts/check-spelling.sh` is the shared one; `scripts/spelling-exceptions` holds only `skip <file>` / `word <word>` lines with reasons.
- [ ] Product package: tag on a green, reviewed commit; no `cargo package`/publish step when it depends on another one by git tag.
- [ ] Any deviation from this skill has the maintainer's yes and is listed in §3.
