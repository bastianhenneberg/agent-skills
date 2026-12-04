---
name: laravel-rust-project-setup
description: Setting up, upgrading and gating a Laravel for Rust app or package so it stays clean — which skills win, workspace lints, cargo-deny, pinning the CI Rust version and reproducing CI locally, cargo-deny-action's old toolchain, automated version bumps with GITHUB_TOKEN, cleanliness tools (cargo-shear, knip, oxlint, clippy rules, dead translation keys), removing starter examples, framework upgrades (lockfile plus scaffold diff), the shared cargo build-dir, fresh-clone gates, and vetting third-party laravel-* crates. Use when creating a new app or package, upgrading laravel-rust, changing CI, adding a dependency, or when local gates are green but CI is red.
---

# Laravel Rust: project setup, upgrades and gates

Checked against **laravel-rust 0.1.5** (CLI 0.3.0, Rust 1.100). Sources: AI Brain memories (#id) and the wiki
article "Rust-Projekte sauber aufsetzen".

## 1. Skills and their order

| Source | For | How |
|---|---|---|
| Framework skills (`writing-laravel-rust-apps`, `database-and-models`, `validation-and-input`, `auth-and-authorization`, `testing-laravel-rust-apps`, `queues-and-workflows`, `inertia-frontend`) | everything the framework covers | ship with `laravel new --rust` in `.agents/skills/` |
| `apollographql/skills@rust-best-practices` | plain Rust: borrowing, errors, clippy discipline | `npx -y skills add apollographql/skills@rust-best-practices -y` |
| This repo's skills | our learnings on top | `npx -y skills add bastianhenneberg/laravel-rust-skills -y` |
| Rust API Guidelines, Microsoft Pragmatic Rust Guidelines | reference for package APIs | read, no skill |

**On conflict the framework skills win** for handlers, models, input, auth, tests, errors: `laravel::Result`, not
`anyhow`; feature tests assert several things about one request. Write this order into `AGENTS.md`. Rejected:
generic Tokio skills that recommend `anyhow` and `tokio::spawn` (loses the request context — use `laravel::task`).
Commit `skills-lock.json`; read a skill before installing (it runs with full agent rights).

Known errors in the framework skills (0.1.5): `u64` ids in examples (use `i64`, see `laravel-rust-backend` §1); the
login example in `rate-limiting.md` with `check`/`hit` around bcrypt is bypassable in parallel
(`laravel-rust-security` §1.2).

## 2. Lints for app and packages at once

```toml
# root Cargo.toml (the app is the workspace root)
[workspace.lints.rust]
unsafe_code = "forbid"

[workspace.lints.clippy]
pedantic = { level = "warn", priority = -1 }
unwrap_used = "deny"
expect_used = "deny"
redundant_clone = "warn"
needless_collect = "warn"
# no leftovers; CI turns warnings into errors with -D warnings
dbg_macro = "warn"
todo = "warn"
unimplemented = "warn"
print_stdout = "warn"
print_stderr = "warn"
allow_attributes = "warn"
allow_attributes_without_reason = "warn"   # also catches #[expect] without reason
missing_errors_doc = "allow"               # packages re-enable in lib.rs
must_use_candidate = "allow"

[lints]
workspace = true
```
```toml
# clippy.toml — tests may unwrap
allow-unwrap-in-tests = true
allow-expect-in-tests = true
```
Packages: `[lints] workspace = true` and `#![warn(missing_docs, clippy::missing_errors_doc, clippy::must_use_candidate)]`
in `lib.rs`. Don't enable `unreachable_pub`: package migrations must be `pub` (#6436).
Fix a lint rather than silencing it; when silencing is right, `#[expect(clippy::…, reason = "…")]`, never `#[allow]`.

**Lint packages through the workspace:** a package depends on `laravel-rust` with `default-features = false,
features = ["database"]`; without a driver `laravel-rust-database` doesn't compile (`non-exhaustive patterns:
AnyTransaction`). `cargo clippy -p <pkg>` fails — not your bug; use `cargo clippy --workspace --all-targets`. Package
tests run with `-p` if they list a driver under `[dev-dependencies]`.

## 3. Dependencies: cargo-deny and justification

Every new dependency: licence, maintenance (last release, maintainers), size, and why the framework doesn't cover it.
`cargo deny check` and `npm audit` stay green on every push.

```toml
# deny.toml
[graph]
all-features = true
[advisories]
unmaintained = "workspace"
yanked = "deny"
[licenses]
confidence-threshold = 0.9
allow = ["MIT", "Apache-2.0", "Apache-2.0 WITH LLVM-exception", "BSD-2-Clause", "BSD-3-Clause",
         "BSL-1.0", "ISC", "Zlib", "Unicode-3.0", "CDLA-Permissive-2.0"]   # BSL-1.0 comes via xxhash-rust ← redis
[licenses.private]
ignore = true
[bans]
multiple-versions = "allow"
wildcards = "deny"
allow-wildcard-paths = true
[sources]
unknown-registry = "deny"
unknown-git = "deny"
```
Keep the licence list exact; cargo-deny warns about allowed licences nobody uses.

**cargo-deny-action brings Rust 1.85** (#6440): its image's cargo can't parse the `include` in the starter's
`.cargo/config.toml` → "failed to parse key `include`". Set the toolchain:
```yaml
- uses: EmbarkStudios/cargo-deny-action@v2
  with:
      rust-version: '1.99'   # the image's 1.85 cargo can't read .cargo/config.toml's include
```
A container action checks with **its image's** tools; "green locally" says nothing — reproduce the image.

**Third-party `laravel-*` crates** (#6432): many appeared in bulk as AI ports of PHP packages, tests only in the repo,
some pinned to old framework versions. Before adopting one: download the `.crate`, run `cargo generate-lockfile` +
`cargo deny check` in a throwaway probe project, read the source, and check repo age/commit history and the author's
other crates. Prefer our own thin layer over a faithful PHP port.

## 4. CI: same Rust as locally, every gate reproducible

- **Pin the CI toolchain in a file** (`.github/rust-version`, e.g. `1.100.1`) and read it in the workflow
  (`echo "RUST_VERSION=$(cat .github/rust-version)" >> "$GITHUB_ENV"`). `stable` changes between your local run and
  the push: clippy 1.100 newly flags `opt.map(f).unwrap_or_default()` (→ `map_or_else`), and applies
  `allow-expect-in-tests` to helper functions in `tests/*.rs` — an `#[expect(clippy::expect_used)]` there is needed on
  1.99 and an error on 1.100. Write code that needs neither (#6441).
- **Reproduce CI locally:** a script (`scripts/rust-like-ci.sh`) runs fmt, clippy and tests in `rust:<version>` with
  `rustup component add rustfmt clippy`, `--user $(id -u):$(id -g)`, CARGO_HOME/target under `~/.cache`, and its own
  Postgres in its own Docker network. Run it before every push, next to the local toolchain.
- A second job on `stable` with `continue-on-error` and a `::warning::` shows new lints without turning main red.
- **Automated toolchain bumps with `GITHUB_TOKEN`** (#6443): a push touching `.github/workflows/` is rejected (no
  `workflows` permission) — hence the version lives outside `ci.yml`; events caused by `GITHUB_TOKEN` start no
  workflows except `workflow_dispatch`/`repository_dispatch` — so `ci.yml` has `workflow_dispatch` and the bump
  workflow runs `gh workflow run ci.yml --ref <branch>` (`actions: write`); "Allow GitHub Actions to create and approve
  pull requests" must be on. Latest stable: `https://static.rust-lang.org/dist/channel-rust-stable.toml`,
  `[pkg.rust] version`.
- Pin every action by SHA; Dependabot for cargo, npm and actions, weekly, grouped. Tools installed in CI by version
  (e.g. `taiki-e/install-action` with `tool: cargo-shear@<v>`) aren't bumped by Dependabot — bump them by hand.
- **Vitest in CI:** laravel-vite-plugin aborts under `CI=true`; leave it out under Vitest (`laravel-rust-testing` §8).
- A push counts as done only when every CI job is green.

## 5. Cleanliness that can't get worse unnoticed (#6446, #6449)

- **Unused Rust:** `cargo shear --deny-warnings` (MIT). It knows lib names like `laravel` (no false alarm, unlike
  cargo-machete/udeps) and finds `.rs` files no `mod` line reaches. Add migration folders as
  `[package.metadata.cargo-shear] ignored-paths` per package (`[workspace.metadata]` only covers the root package).
  Without `--deny-warnings` it exits 0 on findings. `cargo install cargo-shear --locked` (without `--locked` it fails).
- **Unused frontend:** knip. Inertia pages are loaded by the Vite plugin → list them as `entry`; add
  `resources/css/**/*.css` to `project` so packages loaded by CSS `@import` (fontsource, tailwindcss, tw-animate-css)
  aren't reported; exempt shadcn `components/ui/**` only for exports/types via `ignoreIssues`. A test that does
  `import.meta.glob('/resources/js/**', { query: '?raw' })` makes every file "used" — read source with `node:fs`.
- **Leftovers:** oxlint via `vp` in `vite.config.ts` `lint.rules`: `no-console`, `no-warning-comments`,
  `typescript/ban-ts-comment`, `unicorn/no-abusive-eslint-disable`; clippy rules in §2.
- **Dead translation keys:** a test that reads all sources and treats `${…}`, `format!("…{key}…")` and template
  concatenation as patterns (placeholder = one segment), literals naming one node as covering its subtree; the
  validation group is read by the localisation crate itself. Write dynamic keys out in TS
  (`satisfies Record<Union, TranslationKey>`) so the test sees them.
- **Every check needs a counter-proof** (violate it on purpose → red). Shell traps found that way: `git grep -E` has
  no reliable `\s`/`\w` (use `-P`); a function at the end of a pipe runs in a subshell (`shopt -s lastpipe`);
  `git grep` without `--untracked` misses new files.

## 6. The starter and upgrades

- **Remove the starter's examples** with the first feature (`laravel-rust-backend` §2.3), and review the whole tree
  against the scaffold commit once.
- **An upgrade is lockfile + scaffold diff** (#6445, #6450): the crate's changes are small; the template changes more
  (0.1.5: web fallback `.without_middleware::<PreventRequestForgery>()` so a POST to an unknown URL is 404 not 419,
  corrected skills, `docs-path.sh`, `.gitattributes`, `npm run dev` watching migrations, `User::id: u64` — don't take
  that one). Generate a fresh scaffold with `~/.laravel/bin/laravel new --rust` into a throwaway folder (the Composer
  installer has no `--rust`) and diff; compare crate docs in `~/.cargo/registry/src/*/laravel-rust-<v>/docs`. GitHub
  releases/tags are incomplete — crates.io is the source. Diff copied framework files (`resources/views/vendor/…`)
  against the new version. Re-check every learning tagged with the old version and bump its version.
- A fresh scaffold has no `with_providers` call in `src/app.rs` yet; package READMEs must say where it goes.

## 7. Build directories and fresh clones

- The starter's `.cargo/config.toml` sets `build.build-dir = "{cargo-cache-home}/build/laravel-rust"`: **all checkouts
  share intermediate artefacts**, even with another `CARGO_TARGET_DIR`. A second worktree with a different state of a
  path package poisons the cache ("no `X` in the root") (#6436, #6356). For throwaway clones set both
  `CARGO_TARGET_DIR` and `CARGO_BUILD_BUILD_DIR` (≈ 7 GB, delete afterwards); after an accident `cargo clean -p <pkg>`.
  To start warm, copy the existing target with `cp -a --reflink=auto` into your own directory.
- **Gates count only from a fresh clone** too (`git clone`, `--locked`): ignored `.env`, `public/build`, `node_modules`
  make local gates green that fail in CI (#6315).
- Mutations and builds that would rewrite `public/build` or trigger a file watcher run in a copy (worktree or rsync
  without `target/node_modules`, `node_modules` symlinked), never in a tree others use (#6367).

## Checklist for a new app or package

1. Framework skills + `rust-best-practices` + this repo; precedence in `AGENTS.md`; starter examples removed.
2. `[workspace.lints]`, `clippy.toml`, `[lints] workspace = true` in every package.
3. `deny.toml`, Dependencies job with pinned `rust-version`; Dependabot; actions pinned by SHA.
4. `.github/rust-version`, CI reads it, `scripts/rust-like-ci.sh` reproduces it.
5. CI covers the workspace: `fmt --all`, `clippy --workspace --all-targets -D warnings`, `test --workspace`, frontend
   check/types/test/build, cleanliness job (cargo-shear, knip, leftover rules, translation test).
6. `i64` ids; product rules (languages, toasts, layout, performance numbers) in `AGENTS.md`.
