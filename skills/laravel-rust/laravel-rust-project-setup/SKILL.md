---
name: laravel-rust-project-setup
description: Setting up, upgrading and gating a Laravel for Rust app or package so it stays clean — which skills win, workspace lints, cargo-deny, pinning the CI Rust version and reproducing CI locally, cargo-deny-action's old toolchain, automated version bumps with GITHUB_TOKEN, cleanliness tools (cargo-shear, knip, oxlint, clippy rules, dead translation keys), removing starter examples and the data they left behind, the starter's MIT license in a proprietary app, framework upgrades (lockfile plus scaffold diff), the shared cargo build-dir, fresh-clone gates, a package with its own proc-macro crate, and vetting third-party laravel-* crates. Use when creating a new app or package, upgrading laravel-rust, changing CI, changing the app's license, adding a dependency, or when local gates are green but CI is red.
---

# Laravel Rust: project setup, upgrades and gates

Checked against **laravel-rust 0.3.0** (CLI 0.3.0, CI Rust 1.100.1, MSRV 1.99); the 0.3 → 0.4 notes in §6 against
**laravel-rust 0.4.0**.

## 1. Skills and their order

| Source | For | How |
|---|---|---|
| Framework skills (`writing-laravel-rust-apps`, `database-and-models`, `validation-and-input`, `auth-and-authorization`, `testing-laravel-rust-apps`, `queues-and-workflows`, `inertia-frontend`, `upgrading-laravel-rust`) | everything the framework covers | ship with `laravel new --rust` in `.agents/skills/` |
| `apollographql/skills@rust-best-practices` | plain Rust: borrowing, errors, clippy discipline | `npx -y skills add apollographql/skills@rust-best-practices -y` |
| This repo's skills | our learnings on top | `npx -y skills add bastianhenneberg/agent-skills --skill 'laravel-rust-*' -y` |
| Rust API Guidelines, Microsoft Pragmatic Rust Guidelines | reference for package APIs | read, no skill |

**On conflict the framework skills win** for handlers, models, input, auth, tests, errors: `laravel::Result`, not
`anyhow`; feature tests assert several things about one request. Two places where `rust-best-practices` reads
otherwise and the framework order decides: "ideally one assertion per test" (ch. 5.1) gives way to a feature test that
checks status, database and toast of one request; `thiserror` for a crate's errors (ch. 4.3) gives way to
`laravel::Result` in apps and packages alike, with an error type of its own where a caller must tell cases apart.
Write this order into `AGENTS.md`. Rejected:
generic Tokio skills that recommend `anyhow` and `tokio::spawn` (loses the request context — use `laravel::task`).
Commit `skills-lock.json`; read a skill before installing (it runs with full agent rights).

Known errors in the framework skills (0.1.5, unchanged in 0.3.0): `u64` ids in examples (use `i64`, see
`laravel-rust-backend` §1); the login example in `rate-limiting.md` with `check`/`hit` around bcrypt is bypassable in
parallel (`laravel-rust-security` §1.2).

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
A package inside the app takes `[lints] workspace = true`; a published package has the one lint list of
`laravel-rust-package-releasing` §3 (crate table plus the `lib.rs` header), stricter than the app's. Don't enable
`unreachable_pub`: package migrations must be `pub`.
Fix a lint rather than silencing it; when silencing is right, `#[expect(clippy::…, reason = "…")]`, never `#[allow]`.
`cargo clippy --fix` may rewrite such an attribute and drop its `reason` — read the diff after `--fix`. A field only
tests read gets `#[cfg(test)]` (on the field and where it is set), not an `expect(dead_code)` that is unfulfilled in
the test build.

**Lint packages through the workspace:** a package depends on `laravel-rust` with `default-features = false,
features = ["database"]`; without a driver `laravel-rust-database` doesn't compile. `cargo clippy -p <pkg>` fails — not your bug; use `cargo clippy --workspace --all-targets`. Package
tests run with `-p` if they list a driver under `[dev-dependencies]`.

**A package with its own procedural macro** (laravel-rust-wayfinder's derives, checked with 0.3.5): a proc macro
must live in a crate of its own (`proc-macro = true` exports only macros). Make the repository a workspace
(`[workspace] members = ["macros"]`, root lints become `[workspace.lints.*]`). The macro crate has **versions of its
own** (wayfinder 0.3.5 depends on `laravel-rust-wayfinder-macros` 0.2.2): it is released only when it changed, and the
main crate pins exactly that one, `version = "=0.2.2", path = "macros"`, so the generated code and the runtime it
calls can't drift apart. The main crate re-exports the macros without a feature (`pub use
laravel_rust_wayfinder_macros::Page;`), so apps add one dependency, as with `serde`/`serde_derive`. Test the error
messages with trybuild against committed `tests/ui/*.stderr` (cargo-shear `ignored-paths = ["tests/ui/*.rs"]`); a
`compile_fail` doctest passes for any error. CI and `rust-like-ci` need `--workspace` on clippy, test, doc and
`cargo package --workspace` (packs both and verifies the main crate against the unpublished macro crate). A `jq
'.packages[0]'` over `cargo metadata` picks the wrong package once there are two — select by name. A proc macro
reading files tracks them with `const _: &[u8] = include_bytes!(…)` per file read; a **new** file isn't noticed
(stable Rust can't watch a directory) — document that. Unit-test fixtures as committed folders, not
`std::env::temp_dir()`.

## 3. Dependencies: cargo-deny and justification

Every new dependency: license, maintenance (last release, maintainers), size, and why the framework doesn't cover it.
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
Keep the license list exact; cargo-deny warns about allowed licenses nobody uses.

**cargo-deny-action brings Rust 1.85**: its image's cargo can't parse the `include` in the starter's
`.cargo/config.toml` → "failed to parse key `include`". Set the toolchain:
```yaml
- uses: EmbarkStudios/cargo-deny-action@v2
  with:
      rust-version: '1.99'   # the image's 1.85 cargo can't read .cargo/config.toml's include
```
A container action checks with **its image's** tools; "green locally" says nothing — reproduce the image.

**Third-party `laravel-*` crates**: many appeared in bulk as AI ports of PHP packages, tests only in the repo,
some pinned to old framework versions. Before adopting one: download the `.crate`, run `cargo generate-lockfile` +
`cargo deny check` in a throwaway probe project, read the source, and check repo age/commit history and the author's
other crates. Prefer our own thin layer over a faithful PHP port.

**Every crate that depends on `laravel-rust` blocks your next framework minor.** `^0.1` doesn't allow 0.2, so after
the bump the lockfile holds two `laravel-rust` versions and the app fails with type mismatches between them
(`expected Request, found Request`, a `ServiceProvider` that "isn't implemented"). Check before an upgrade:
`grep -c 'name = "laravel-rust"$' Cargo.lock` must be 1, `cargo tree -i laravel-rust@<old>` names the culprits. A
third-party crate whose author may never move is a liability; a small one is better kept as our own copy (license
and origin kept, unused parts left out) than waited for.

## 4. CI: same Rust as locally, every gate reproducible

- **Pin the CI toolchain in a file** (`.github/rust-version`, e.g. `1.100.1`) and read it in the workflow
  (`echo "RUST_VERSION=$(cat .github/rust-version)" >> "$GITHUB_ENV"`). `stable` changes between your local run and
  the push: clippy 1.100 newly flags `opt.map(f).unwrap_or_default()` and suggests `map_or_default`, which 1.99 doesn't
  have — write `map_or_else(Default::default, f)` (or `String::new`), which both accept; it also applies
  `allow-expect-in-tests` to helper functions in `tests/*.rs` — an `#[expect(clippy::expect_used)]` there is needed on
  1.99 and an error on 1.100. Write code that needs neither (`unwrap_or_else(|error| panic!(…))` in such helpers).
- **Reproduce CI locally:** a script (`scripts/rust-like-ci.sh`) runs fmt, clippy and tests in an image built from
  `rust:1` with the pinned Rust installed by rustup (below), `--user $(id -u):$(id -g)`, CARGO_HOME/target under
  `~/.cache`, and its own Postgres in its own Docker network, the data on `--tmpfs` (`laravel-rust-testing` §5). Run
  it before every push to main, next to the local toolchain. It mounts only the checkout: a `[patch]` pointing outside
  it must be copied in for the run.
- **One full run, on the final commit.** While building, run the tests of what you change; the full run of **every**
  job, with the tests per feature, is mandatory on the final commit before every release, tag and merge to main. A
  commit after it needs a new run; the one exception is a package's lock commit (`laravel-rust-package-releasing` §3).
  Between releases a job that builds each feature alone may only lint. Reason: full
  runs on intermediate states queue up on a shared machine, and they prove nothing about the commit that ships.
- **Watch the disk of the build cache.** A job that builds every feature on its own fills its target directory with
  hundreds of gigabytes, and a full disk breaks every other build on it. `df -h` before a long run; empty that job's
  own `target` and build directory after the last one, never while a run is going.
- **The same goes for Node:** run frontend steps in `node:<the version in ci.yml>` too. `node --test js/` works on
  Node 26 and fails on Node 24 (the directory is taken as a file) — name the test files.
- A second job on `stable` with `continue-on-error` and a `::warning::` shows new lints without turning main red.
- **Never tie the Rust version to a Docker image tag.** Symptom: right after a Rust release, raising
  `.github/rust-version` breaks `rust-like-ci.sh` and `deploy/build-release.sh` with `manifest for rust:1.101.0 not
  found`, while GitHub's jobs pass. Cause: Docker Hub publishes `rust:<version>` days after the release; GitHub
  installs the toolchain with rustup and never waits for it. Rule: start from the floating `rust:1` and install the
  exact version on top, the same way for the pinned Rust, `--rust <version>` and the newest stable:

  ```bash
  printf 'FROM rust:1\nRUN rustup toolchain install %s --profile minimal -c rustfmt,clippy && rustup default %s\n' \
      "$version" "$version" | docker build -q -t "$image" - >/dev/null
  ```

  Don't pull `rust:1` on every run: the cached base keeps the rustup layer cached, and the next run installs nothing
  until `rust:1` itself changes (a machine that doesn't hold the tag locally asks Docker Hub each time and installs
  once after a rebuild there). Layers an image needs more (Node, `pg_dump`) come after the rustup layer, so every
  variant shares it. A release build for an older glibc starts from `rust:1-bookworm` the same way (`--profile
  minimal`, no clippy or rustfmt); its Debian must not be newer than the server's. Don't borrow another project's
  image for a version: it may vanish. Checked with Rust 1.101.0.
- **A new stable brings new lints: lint every repository before raising the pin, not a sample.** Clippy 1.101 added
  `try_from_instead_of_from_str` and flags `items_after_test_module` where 1.100 didn't; each broke one package of
  thirteen that the sample had left out. Run `scripts/rust-like-ci.sh <version>` (or `like-ci.sh --rust <version>
  rust`) in each before the raise. The raise is then two commits: the script change once, and `.github/rust-version`
  plus every doc that names the CI version (README "CI builds with …") in a commit of its own. Example versions in a
  script's comments ("tries another version") stay newer than the pin.
- **"Not run" is red, never "only a warning".** A local script that mimics the stable job may turn its findings into a
  warning, as GitHub's `continue-on-error` does, but only when the result line names a failed lint or test. A job that
  couldn't start (image, toolchain, network) or was killed (137) ends the whole run red, and the summary says why.
  Counter-proof with stand-in `docker`/`cargo`/`curl` for each outcome.
- **Automated toolchain bumps with `GITHUB_TOKEN`**: a push touching `.github/workflows/` is rejected (no
  `workflows` permission) — hence the version lives outside `ci.yml`; events caused by `GITHUB_TOKEN` start no
  workflows except `workflow_dispatch`/`repository_dispatch` — so `ci.yml` has `workflow_dispatch` and the bump
  workflow runs `gh workflow run ci.yml --ref <branch>` (`actions: write`); "Allow GitHub Actions to create and approve
  pull requests" must be on. Latest stable: `https://static.rust-lang.org/dist/channel-rust-stable.toml`,
  `[pkg.rust] version`.
- **Pushing a workflow change from an agent:** the `gh` OAuth token over HTTPS lacks the `workflow` scope ("refusing
  to allow an OAuth App to create or update workflow"). Push over SSH instead
  (`git push git@github.com:<owner>/<repo>.git HEAD:main`); `gh auth status` shows the protocol is ssh.
- Pin every action by SHA; Dependabot for cargo, npm and actions, weekly, grouped. Tools installed in CI by version
  (e.g. `taiki-e/install-action` with `tool: cargo-shear@<v>`) aren't bumped by Dependabot — bump them by hand.
- **Vitest in CI:** laravel-vite-plugin aborts under `CI=true`; leave it out under Vitest (`laravel-rust-testing` §8).
- A push counts as done only when every CI job is green.

## 5. Cleanliness that can't get worse unnoticed

- **Unused Rust:** `cargo shear --deny-warnings` (MIT). It knows lib names like `laravel` (no false alarm, unlike
  cargo-machete/udeps) and finds `.rs` files no `mod` line reaches. Add migration folders as
  `[package.metadata.cargo-shear] ignored-paths` per package (`[workspace.metadata]` only covers the root package).
  A dependency that is only there to switch on a feature of a transitive one (`icu_provider` for `sync`) goes into
  `[package.metadata.cargo-shear] ignored = [..]` with the reason next to it. A proc-macro crate needs no
  `proc-macro2` when it only uses `quote!`/`syn`.
  Without `--deny-warnings` it exits 0 on findings. `cargo install cargo-shear --locked` (without `--locked` it fails).
- **Unused frontend:** knip. Inertia pages are loaded by the Vite plugin → list them as `entry`; add
  `resources/css/**/*.css` to `project` so packages loaded by CSS `@import` (fontsource, tailwindcss, tw-animate-css)
  aren't reported; exempt shadcn `components/ui/**` only for exports/types via `ignoreIssues`. A test that does
  `import.meta.glob('/resources/js/**', { query: '?raw' })` makes every file "used" — read source with `node:fs`.
- **Leftovers:** oxlint via `vp` in `vite.config.ts` `lint.rules`: `no-console`, `no-warning-comments`,
  `typescript/ban-ts-comment`, `unicorn/no-abusive-eslint-disable`; clippy rules in §2. `vp check` also formats the
  JSON inside workspace packages.
- **Dead translation keys:** a test that reads all sources and treats `${…}`, `format!("…{key}…")` and template
  concatenation as patterns (placeholder = one segment), literals naming one node as covering its subtree; the
  validation group is read by the localization crate itself — and texts the localization crate bundles count as known.
  Write dynamic keys out in TS (`satisfies Record<Union, TranslationKey>`) so the test sees them. From
  laravel-rust-localization 0.2.0 an object of CLDR plural forms (`one`, `other`, `=0`, plus `@locale` in exports) is
  one key, and two languages legitimately give different forms of it.
- **Every check needs a counter-proof** (violate it on purpose → red). Shell traps found that way: `git grep -E` has
  no reliable `\s`/`\w` (use `-P`); a function at the end of a pipe runs in a subshell (`shopt -s lastpipe`);
  `git grep` without `--untracked` misses new files.
- **A check script fails closed: "found nothing" is not "didn't look".** `scripts/check-clean.sh` ended with `0` in a
  container and found nothing, not even a TODO planted on purpose: git refused the tree ("detected dubious
  ownership"), and the script read only the output of `git grep … | rule`. `grep`/`git grep` exit `1` for no match
  and `2` or more (`128` for git) when they didn't search. Send every search through a wrapper that passes `0`/`1`
  and reports and fails on anything higher, end every pipeline with `|| failed=1` under `set -o pipefail`, and find
  the root with `root=$(git rev-parse --show-toplevel) || exit 2`. Counter-proof: a fake `git` first in `PATH` that
  passes `rev-parse` through and exits `128` otherwise; the old script exits `0`, the fixed one `1`. A suspiciously
  short run hints at it, but proves nothing (cache).

## 6. The starter and upgrades

- **Remove the starter's examples** with the first feature (`laravel-rust-backend` §2.3), and review the whole tree
  against the scaffold commit once.
- **Removing a module from an app that already ran it: the drop migration cleans every place that names it**, not
  only its table and switch. Symptom: after the drop, rights such as `notes.manage` still sit in role, user and
  service-account permissions, `users.last_module` points at the module, API-token abilities and OAuth grant/code
  scopes still hold its area, and the MCP areas switch still has its key. Rule:
  - Delete the right by its **exact** name, set the last module to NULL, take the ability out of the jsonb arrays with
    `col - 'name' WHERE jsonb_exists(col, 'name')`.
  - Tables that only a build feature creates (MCP, OAuth) are touched only `if tx.schema().has_table(..)`.
  - A switch stored as JSON text in `features.value`: restrict the rows in WHERE (`name = '…'`) and cast
    (`(value::jsonb - 'name')::text`) only in SET, which Postgres evaluates only for the rows WHERE keeps. Other
    features' values need not be JSON.
  - Empty abilities or scopes after that are safe: a token reaches only what it names (or `*`), and an OAuth grant
    with no scopes is refused.
  - Keep the audit log's words for the module's kind and fields: the log is never rewritten, and without them old
    entries show the raw English key in every language.
  - Prove it on a database migrated with the old version, with look-alike data next to the leftovers (`notes.manager`,
    `notes:read`, `*`, nested JSON keys) that must stay.
- **Commands that only write files run with the default features and `APP_ENV=testing`.** With `--all-features` the
  build includes tenancy, and `wayfinder:generate` or `<package>:ui` stops at start because it refuses the `memory`
  cache outside tests.
- **A skill or text copied from someone else keeps their notice.** A `license: MIT` line in a vendored `SKILL.md` isn't
  enough: put a `LICENSE` with their copyright line beside it before the repository becomes public.
- **The starter's license comes with its code.** The scaffold's `LICENSE.md` is MIT, "Copyright (c) Laravel Holdings
  Inc.", and its pages, components and hooks stay in the app byte for byte (an app cut from it still held 161 such
  files months later). Making the app proprietary may not drop that notice: MIT requires it with every copy of a
  substantial part. Keep your own proprietary notice and add the starter's (copyright line plus full MIT text) as a
  third-party section or `THIRD-PARTY-NOTICES.md`. Listing the `laravel-rust-*` crates as MIT doesn't cover code
  copied into the repo. Check with `git diff --quiet <scaffold-commit> HEAD -- <file>` per file.
- **An upgrade is lockfile + `docs/upgrade.md` + scaffold diff.** Since 0.2 the crate ships `docs/upgrade.md`
  (breaking changes, then behavioral changes and optional cleanups) and the starter the skill
  `upgrading-laravel-rust` that walks it. The skill comes only with a fresh scaffold, never with the lockfile — copy
  it in and list it in `AGENTS.md`. The template changes more than the crate (0.1.5: web fallback
  `.without_middleware::<PreventRequestForgery>()` so a POST to an unknown URL is 404 not 419, corrected skills,
  `docs-path.sh`, `.gitattributes`, `npm run dev` watching migrations, `User::id: u64` — don't take that one).
  Generate a fresh scaffold with `~/.laravel/bin/laravel new --rust` into a throwaway folder (the Composer
  installer has no `--rust`) and diff; compare crate docs in `~/.cargo/registry/src/*/laravel-rust-<v>/docs`. GitHub
  releases/tags are incomplete — crates.io is the source. Diff copied framework files (`resources/views/vendor/…`)
  against the new version. Re-check every learning tagged with the old version and bump its version.
- **0.1 → 0.2:** `laravel::db::migrations!` is declared at module level (`laravel::db::migrations!(fn migrations =
  "database/migrations");`) and called as `migrations()` — in the app, in every package and in package test
  harnesses. The rest is behavior: sticky replica reads on by default, a zero `Decimal` keeps its scale, and the
  database queue's index is `jobs (queue, id)` (see `laravel-rust-performance` §5).
- **0.3 → 0.4, what `docs/upgrade.md` doesn't say** (checked with 0.4.0, packages permissions and api-tokens):
  - `RequestGuard::user` takes `&mut Request` instead of `&Request`. Symptom: ``error[E0053]: method `user` has an
    incompatible type for trait``. Change the signature; code that calls a guard's `user` itself passes `&mut request`,
    so a package with a guard in its API names that in its Upgrading notes. `cargo semver-checks` doesn't see it (the
    trait is the framework's).
  - Transactions make larger futures (about 20 KB): clippy pedantic's `large_futures` now fires on
    `db::transaction(…).await` and on every function that awaits one. In a library, box the transaction inside the
    public function (`Box::pin(db::transaction(async |_| { … })).await`), so applications that await it aren't asked
    to box it themselves; in a test, box it there. The step from 0.5 to 0.7 made them larger once more (about 17 KB per
    transaction), and functions that were just below the limit fire now.
  - The new guard chains (`Authenticate::via::<G>().or_session()`, `.optional()`) only fall back when the guard returns
    `Ok(None)`. A guard that answers a missing credential with an error (for example `401` with
    `WWW-Authenticate: Bearer`) stops there: `.optional()` and `.or_session()` then turn every guest away with that
    error. Return `Ok(None)` for "no credential" to make the chains work, and give a plain `via` route its challenge
    some other way.
  - Optional and dev dependencies on packages that depend on the framework move too, or a feature or the test suite
    pulls the old minor back in: `cargo tree -i laravel-rust --all-features -e all --target all` names exactly one
    version.
  - **One crypto stack: the app's own TLS features count too.** 0.4 installs aws-lc-rs as the rustls provider. A
    dependency of the app that picks ring by a convenience feature keeps a second crypto library in the build: lettre's
    `tokio1-rustls-tls` (→ `rustls-tls` → `ring`) did. `cargo tree -e features -i rustls` shows who switches
    `rustls feature "ring"` on. For lettre use `["smtp-transport", "hostname", "tokio1-rustls", "aws-lc-rs",
    "webpki-roots"]` (same roots, aws-lc-rs instead of ring) and ban it in `deny.toml`:
    `[bans] deny = [{ crate = "ring", reason = "aws-lc-rs is the crypto provider, as in laravel-rust" }]`.
    A `[[package]] ring` entry may stay in `Cargo.lock` as an optional dependency of `rustls-webpki`, even in a freshly
    generated lock; it isn't built. Prove "gone" with `cargo tree --locked -i ring --target all` (empty) and the deny
    ban (put the old feature back: `error[banned]`), not by grepping the lock. Check TLS for real: STARTTLS to a public
    submission server (port 587) must get as far as `530 … Authentication Required`.
    A package that uses ring itself puts a second crypto stack into every app: switch it to `aws-lc-rs`
    (`default-features = false, features = ["aws-lc-sys"]`), whose `signature` API is the same; then
    `cargo tree -i ring --all-features -e all` prints nothing. aws-lc-rs can't sign with an RSA key under 2048 bits, so
    a test that a smaller key is refused signs PKCS #1 v1.5 by hand from two fixed primes (no key file, nothing secret
    scanning flags).
  - **`errors::public_message` follows the application's status mappings; `Error::status()` doesn't.**
    `public_message` resolves the status through `errors.status::<T>()` first. Code that branches on `error.status()`
    and shows `public_message` mixes two decisions: an app that maps a refusal's type to `500` gets the whole error,
    context and paths included, in debug mode, and one that maps a cause to another `4xx` gets the cause. Show the
    message only when `public_message` says the same as the error's own message without context, after adding a
    context of your own (so a `5xx` written out whole never matches).
  - **A read-only SQLite connection needs `mode=ro`.** On a writable SQLite connection 0.4 begins every transaction
    with `BEGIN IMMEDIATE` (#1208). A connection locked only by `.initialize("PRAGMA query_only = ON")` then fails at
    its first transaction with "attempt to write a readonly database". Open the file read-only instead: drop any
    `mode=` from the URL and append `mode=ro`. The framework sees it, begins with a plain `BEGIN` and sets no WAL
    pragma, so the file stays byte for byte as it was. Its URL parser takes the last `mode`, so the appended one wins.
    `query_only` also blocks TEMP tables and `ATTACH`, which `mode=ro` doesn't; where arbitrary SQL can run, set both.
- **0.5 → 0.7, what to look at beside `docs/upgrade.md`** (checked with thirteen packages and an application):
  - *Names from the new plural rules* (0.6: `Feedback` reads `feedback` instead of `feedbacks`, `{cach}` is `{cache}`).
    The code still compiles, and a query then hits a table that isn't there. Work out both names for every `#[model]`
    without `table`, every `.constrained()` and every `resource!`; say in a package's Upgrading notes that none changed,
    or which.
  - *Checks that mean "allowed" when a value is missing.* Your own guards set `Scopes`, session checks go on `api` too,
    and the framework's second factor doesn't mix with another sign-in (`laravel-rust-security` §3.9 to §3.11). None of
    the three fails to compile or turns an old test red.
  - *Its messages.* 0.6 and 0.7 say four things more; a test that compares the set of translated messages with the
    framework's finds them.
  - *Workarounds.* The SQLite ones can go (`laravel-rust-testing` §5). Go through every other one with the issue it
    names.
  - *`ASSET_URL`* works at runtime from 0.7 on (`laravel-rust-security` §9.3). Remove it if it was only left over.
- **At every framework minor ask what it does natively now, package by package and one level deeper.** Not only "is
  there an API token package in it now?", but token abilities, second factor, password confirmation, host rules,
  throttles on signing in, fonts and assets. Give each a verdict with its reason: *stays*, *rebuild on the framework*,
  or *align with it*. Example: the framework's personal access tokens can't be extended (a closed store, fixed fields,
  no required expiry, no binding to a resource), and moving to them would end every token already given out: stays, but
  the guard now tells the framework what a token may do.
- **Schema the framework builds itself differs by age.** When a new version's `queue::tables!` (or similar) creates
  the improved schema on a fresh database, a migration that alters the old schema fails there. Check first:
  `if !tx.schema().has_index("jobs", ["queue"]).await? { return Ok(()); }`. Test databases are fresh — the suite
  catches it.
- **Upgrade our dependent packages first, in order:** a package whose public API contains framework types
  (`ServiceProvider`, `Request`) needs a semver-major bump when it moves to a new framework minor (e.g. devtools
  0.2.1 → 0.3.0 for laravel-rust 0.2). Until it is published, point the app at it with `[patch.crates-io]` and a path
  — in a worktree only, never in a tree others build from. A patch path **inside** the app's directory turns the
  crate into a workspace member that inherits the app's `[workspace.package]`; add it to `[workspace] exclude`.
- A fresh scaffold has no `with_providers` call in `src/app.rs` yet; package READMEs must say where it goes.
- **A package's new enum variants vanish behind `_ =>`.** *Symptom:* after raising laravel-rust-authentication the
  security page and the audit log say nothing of social login. *Cause:* its enums are `#[non_exhaustive]`, so the app's
  `match` needs a wildcard arm, and the compiler reports no new variant (`Loosening::SocialLoginOn`,
  `SocialLoginTrusted`). *Rule:* after every raise read the CHANGELOG for new variants and settings, and search the app
  for each `match` on that enum. *Test:* one per variant that asserts its text; counter-proof without its arm.
- **When a package moves a label from a key to English**, keep the German under the new key; deleting it with the old
  key leaves the page English. Look at every page that shows the packages' labels after raising them, OAuth's consent
  page included.
- **Prove that a generator ran.** "`<pkg>:ui` leaves no diff" also holds when the command never started, for example
  because the cache store `memory` stops the boot outside `local`. Check the exit code, and first append a line to
  every file it writes: a clean `git status` afterwards shows that it wrote them.
- **A lift that needs every package's new version goes in two commits.** A test over all MCP tools (every tool has a
  closed schema, `laravel-rust-security` §7.11) is green only once each package with tools has the new version. Commit
  the first lift (the core packages) on its own and take the others in locally by `[patch]`; commit the second lift once
  they are published. Only the lift commits build with `--locked`: in between, `Cargo.toml` already asks for the new
  version.
- **In the build with tenants the `<pkg>:ui` commands need stores in the database:** `APP_ENV=local
  CACHE_STORE=database SESSION_DRIVER=database QUEUE_CONNECTION=database` and an `APP_KEY`.
- **`migrate:status` marks a migration dated before one that already ran as `pending, out of order`**, not `pending`.
  A deploy check that greps `pending$` reports zero while migrations wait. Match ` pending(,|$)` and test the check
  once against a database with something pending. Packages make this common: their migrations carry the package's
  dates; `migrate --force` runs them all the same (laravel-rust 0.5).

## 7. Build directories and fresh clones

- The starter's `.cargo/config.toml` sets `build.build-dir = "{cargo-cache-home}/build/laravel-rust"`: **all checkouts
  share intermediate artifacts**, even with another `CARGO_TARGET_DIR`. A second worktree with a different state of a
  path package poisons the cache ("no `X` in the root"). For throwaway clones set both
  `CARGO_TARGET_DIR` and `CARGO_BUILD_BUILD_DIR` (≈ 7 GB, delete afterwards); after an accident `cargo clean -p <pkg>`.
  To start warm, copy the existing target with `cp -a --reflink=auto` into your own directory.
- **Throwaway builds without debug info and incremental files:** `CARGO_INCREMENTAL=0`, `CARGO_PROFILE_DEV_DEBUG=0`,
  `CARGO_PROFILE_TEST_DEBUG=0`. Without them the build directory for four packages took 46 GB. Old test programs stay
  behind after every change of the app's crate (18 of 36 GB), so look at the size between runs, not only at the end.
  Many feature sets in one directory took it to 255 GB.
- **Gates count only from a fresh clone** too (`git clone`, `--locked`): ignored `.env`, `public/build`, `node_modules`
  make local gates green that fail in CI. `cargo package` refuses a dirty tree: run it (and a remote CI run of a
  worktree) on the committed state, not with uncommitted files around.
- **Check the README's quick start word for word**, in a fresh clone and in CI: `npm run dev`, not `cargo run`.
  Symptom: `npm run dev` in a fresh clone stops with `` `vp dev` at the workspace root needs a target package ``, and
  `concurrently --kill-others` takes the server and the queue down with it. Cause: once the app has npm workspaces (a
  package of its own with a `package.json`), Vite+ wants a target for every `vp` call at the root; `build` had
  `vp -C . build`, `dev` didn't. Rule: every `vp` call at the root of an app with workspaces gets `-C .`
  (`"dev:vite": "vp -C . dev"`). It goes unnoticed when agents and CI start the app with `cargo run`. Have a CI job
  start `npm run dev` (with `LARAVEL_BYPASS_ENV_CHECK=1`, or laravel-vite-plugin refuses under `CI=true`) and check
  `/up`, `/login` and `http://localhost:5173/@vite/client`. Found with Vite+ 1.8.
- Mutations and builds that would rewrite `public/build` or trigger a file watcher run in a copy (worktree or rsync
  without `target/node_modules`, `node_modules` symlinked), never in a tree others use.

## Checklist for a new app or package

1. Framework skills + `rust-best-practices` + this repo; precedence in `AGENTS.md`; starter examples removed.
2. `[workspace.lints]`, `clippy.toml`, `[lints] workspace = true` in every package.
3. `deny.toml`, Dependencies job with pinned `rust-version`; Dependabot; actions pinned by SHA.
4. `.github/rust-version`, CI reads it, `scripts/rust-like-ci.sh` reproduces it (Rust and Node versions).
5. CI covers the workspace: `fmt --all`, `clippy --workspace --all-targets -D warnings`, `test --workspace`, frontend
   check/types/test/build, cleanliness job (cargo-shear, knip, leftover rules, translation test); a package with a
   macro crate also `doc --workspace` and `package --workspace`.
6. `i64` ids; product rules (languages, toasts, layout, performance numbers) in `AGENTS.md`.
7. Readability for people as a review point in `AGENTS.md`: code reads like Laravel (`laravel-rust-backend` §0).
8. License decided; a proprietary app keeps the starter's MIT notice for the code it copied (§6).

## Checklist for a framework upgrade

1. `docs/upgrade.md` of the new version read; `upgrading-laravel-rust` from a fresh scaffold copied in.
2. Every crate depending on `laravel-rust` allows the new version; `Cargo.lock` holds exactly one `laravel-rust`.
3. Our packages bumped first (semver-major when framework types are public), app via `[patch]` until published.
4. What the framework now does natively compared with what you built, one level deeper than whole packages (§6).
5. New checks that fall back to "allowed" listed against your guards and entrances (`laravel-rust-security` §3.9).
6. Optional changes adopted with a measurement (e.g. new indexes), migrations safe on fresh and old databases.
7. Full gates incl. `rust-like-ci` and the tests per feature, on the final commit (§4); learnings re-checked and their
   version stamps raised.
