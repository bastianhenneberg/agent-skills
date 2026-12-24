---
name: laravel-rust-session-start
description: How a working session on a Laravel for Rust app or package runs, from first read to "done" — which skills to load, what a plan must answer, the definition of done per endpoint, counter-proofs, the gates (fmt, pedantic clippy with CI's toolchain, cargo-deny, cargo-shear, knip, translations), performance numbers, the E2E matrix, fresh review with readability as its own point, and releasing a crate (semver-checks per feature set, version before review, reviewed hash = published hash). Load it first when you open a new session to build, fix, review or release in a Laravel for Rust app or package, or in any Rust app that wants the same discipline.
---

# Laravel Rust: starting a session

Checked against **laravel-rust 0.3.0**. This skill is the *way of working*. The knowledge lives in the other skills;
each step below says which one to open. Read this once at the start of a session, then work through it.

## 0. Load the right skills

| Skill | Open it when |
|---|---|
| Framework skills in `.agents/skills/` (`writing-laravel-rust-apps`, `database-and-models`, `validation-and-input`, `auth-and-authorization`, `testing-laravel-rust-apps`, `queues-and-workflows`, `inertia-frontend`) | always — they own every framework API |
| `rust-best-practices` | plain Rust beyond the framework |
| `laravel-rust-backend`, `-inertia`, `-security`, `-performance`, `-testing` | the area you touch |
| `laravel-rust-packages` | anything inside a package: its design, routes, UI, MCP tools, hooks |
| `laravel-rust-package-releasing` | a package's tests and CI, repository, README, versions, publishing |
| `laravel-rust-project-setup` | CI, lints, dependencies, upgrades |

On conflict the framework skills win for framework APIs (`laravel::Result`, not `anyhow`). Known exception: ids are
`i64`, not the starter's `u64` (`laravel-rust-backend`).

## 1. Read before you plan

- `AGENTS.md`/`CLAUDE.md` of the repo: commands, product rules, definition of done.
- The framework docs **of the installed version** (`writing-laravel-rust-apps` shows where they are). Never guess an
  API from Laravel PHP or another Rust framework.
- **Ask the framework first.** Search the docs before writing a helper: field-missing types, newtypes for columns,
  typed routes with query parameters and feature gates have all been rebuilt by hand although the framework had them.
  An older note saying "framework gap" is not proof.
- Two or three sibling files of what you are about to add. Match their layout, names and test style.
- The test count before you start (`cargo test -- --list | grep -c ': test$'`, frontend test count). You report it
  again at the end; it may only grow.

## 2. Plan

Every plan answers, in writing, before code:

1. **Laravel idea and Rust advantage.** Which Laravel feature does this take the *idea* of, and where does Rust do it
   better (types checked at compile time instead of strings, enums instead of state flags, newtypes for secrets)?
2. **Each piece in one of three boxes:** take over, do differently because Rust can, leave out (it only compensated
   for a PHP weakness). An old app you port from is reference only; say what you improved.
3. **Standards with sources** (RFC, OWASP ASVS, NIST, W3C, the spec of the protocol) and how established crates solve
   it. When a crate deviates from the standard, the standard wins.
4. **Every new dependency justified:** license, last release and maintainers, how widely used, why the framework
   doesn't cover it. Established and maintained, yes; days-old ports, read as a template only.
5. **Query budget per page or endpoint** you will add or change, and the indexes the migration brings.
6. **Tests you will write**, per endpoint (§4).

## 3. Build

- Logic lives in one **action** that the handler, the console command and any API/MCP tool call. No logic only in a
  handler; no second way to do the same thing (`laravel-rust-backend`, "one action per operation").
- Every visible text in every language the app ships, including validation messages, toasts and aria-labels.
- Every change answers with a toast; pages use the shared layout and components (`laravel-rust-inertia`).
- **Readable for people:** domain names that read like sentences, files that tell their story top-down, short
  functions, no layers on reserve, comments only for a non-obvious *why*. Rename before publishing — afterwards it
  costs a breaking release.
- Code that only builds against an unpublished package version never goes into a tree others build or run from; build
  it in your own clone or worktree.

## 4. Definition of done

An endpoint (or API/MCP tool) is done when it has tests for **all four**:

| Case | Asserts |
|---|---|
| Guest / no token | redirect to login or 401, nothing written |
| Missing permission | 403 (or "not found" where hiding is the rule), nothing written |
| Invalid input | field errors (redirect back for forms, 422 for JSON) in each language, nothing written |
| Success | status, toast/flash, **and the database state afterwards** |

Plus:

- **Permission and record before input.** A caller without the right, or asking for a record they may not see, gets
  the same answer whether the input is valid or not — otherwise error messages reveal hidden records. One test per
  tool or endpoint that sends invalid input without the right.
- **Counter-proof:** for every fix or protection, one test that is **red without it**. Remove the guard in your own
  copy, watch the test fail, restore. A green mutation is a finding, usually in the test
  (`laravel-rust-testing`, "a test proves something only if it can fail").
- Paths outside HTTP (console, jobs, scheduled code, MCP) have their own tests.
- Test count before and after; no test deleted or weakened to get green.

## 5. Gates

All green locally **with the toolchain CI pins** (a newer clippy finds more), then green in CI after the push:

- `cargo fmt --all --check`
- `cargo clippy --workspace --all-targets -- -D warnings` with `pedantic`, no `unwrap`/`expect` outside tests, no
  `unsafe`. Fix a lint; when silencing is right, `#[expect(lint, reason = "…")]`.
- `cargo test --workspace --no-fail-fast` (without it, counts stop at the first red binary)
- `cargo deny check`, `npm audit`
- Dead code: `cargo shear --deny-warnings`, `npm run knip`, plus the repo's own leftover scan if it has one
- Frontend: tests, typecheck, lint/format (`vp check` also formats `Cargo.toml`, Markdown and YAML — a long line in
  `Cargo.toml` turns CI's frontend job red while every Rust gate is green)
- Translations: no key in only one language, no key nothing uses
- Generated files current (`wayfinder:generate --check`)
- Once per release or larger step: the gates in a **fresh clone**, so nothing depends on local leftovers.
- **While building, run the tests of what you change; the full run comes once, on the final commit**, and is mandatory
  before every release, tag and merge to main: every job, with the tests per feature. A commit after it needs a new
  run (`laravel-rust-project-setup` §4).

Details and CI setup: `laravel-rust-project-setup`.

## 6. Performance numbers

For every new or changed page report: **SQL queries** (with a budget test), **response time** (release build where
measurable), **bundle size** from the production build. No N+1, an index for every new filter or sort, fixed
`order_by` with pagination, slow side effects in jobs. See `laravel-rust-performance`.

## 7. E2E: look at it

Tests are not enough. In the running app, with an **own throwaway account** (neutral language and theme):

- desktop and device emulation at **1170×2532**
- every language the app ships, **light and dark**
- every changed page and dialog, every toast, a validation error
- **look at every screenshot yourself**; a deletion "ok" is no proof — check the effect

Proof standards and timing traps: `laravel-rust-testing`, "E2E evidence". Delete the account, its sessions and
tokens afterwards.

## 8. Review

- A **fresh reviewer** (someone or a session that did not build it) checks every step before it counts: full suite,
  coverage per endpoint, code review, E2E. Give them the code and the goal, not your conclusions.
- The reviewer works in its **own clone**, never in the builder's working tree; probes and mutations happen there.
- **Readability is its own section** of the review: can a person follow each file top-down without jumping? Do names
  say the effect? Does the public API read like Laravel?
- Also: dead code, duplicates, narrating comments, leftovers (debug output, commented-out code, unused exports,
  translations, dependencies), idioms from `rust-best-practices`.
- Small findings (wording, docs, a missing test, looks) are fixed without a new round. Security findings and real
  bugs get a fresh review again.

## 9. Security, briefly

- Who acts belongs in the type, not in an `Option`: a missing actor is refused, never "console, may do everything".
- Secrets are newtypes with a redacted `Debug`; never in props, JSON, events, logs, error texts or audit entries.
- Count a rate-limited attempt **before** the slow check; test throttles in parallel.
- Security headers and a strict nonce CSP without `unsafe-inline`/`unsafe-eval`, from one shared provider
  (`laravel-rust-security`, "response headers"); prove "no violation" in the browser with a positive control.
- Metadata in its own column or field, never inside user-supplied payloads.

Everything else: `laravel-rust-security`.

## 10. Packages and releases

Published crates have users; crates.io can yank, never take back. The full procedure is in
`laravel-rust-package-releasing` ("versions, semver", "repository, CI and release"); these are the points a session
must not miss:

- **Semver strictly.** In 0.x an additive change (a new function, a new variant at the end of a `#[non_exhaustive]`
  enum, an optional new prop) is a patch; a break is a new minor, named in the CHANGELOG with what an app must do.
  **The semver rule** (the same words in `laravel-rust-package-releasing`, "Versions and changelog"): additive is a patch;
  whatever an app could rely on breaks only in a new minor, including accepting less than before (a refused input, a
  stricter limit, a program that no longer starts). Only a security fix may ship such a break as a patch, with an
  Upgrading note in the CHANGELOG. A crate that registers through `inventory` releases a minor only together with
  every package that depends on it.
- **Breaks the compiler doesn't see are still breaks:** a program that no longer starts or refuses what it accepted
  before, a renamed page prop, translation key or error text an app translates, a required new field in an exported
  TypeScript type, a public framework type moving to a new framework minor.
- **`#[non_exhaustive]`** on public events, enums, config sections and structs only the package builds — struct
  variants included, or a new field breaks every destructuring.
- **`cargo semver-checks`** against the published version for **no features, default and all features** (via rustdoc
  JSON when the crate needs an app's database driver). It doesn't see `Debug` output, wording, TypeScript, the changed
  type of a `pub` field or `Eq`/`Hash` semantics — read those diffs yourself and write them down.
- **Version before review:** commit the bump (Cargo.toml, Cargo.lock, dated CHANGELOG entry) *before* the fresh
  review, so the reviewed hash is the published hash. Package and app are reviewed together in one round.
- **Publish only after green**, in dependency order, the token handed in by a script for that one command, never
  read into a transcript or log. Before: `cargo package --locked` at HEAD (an old `.crate` is not overwritten), check
  `.cargo_vcs_info.json` points at HEAD, check keywords ≤ 20 characters (only the server checks). After: crates.io
  checksum equals the reviewed one, then tag and push the tag; a failed publish stops the release.
- Trust a crate's origin from crates.io `/owners`, never from its `repository` field.
- Commit messages and texts in public repos describe the change itself: no internal ticket codes, reviewer names,
  hostnames or customer names.

## 11. Traps that cost the most time

| Symptom | Where |
|---|---|
| Test green, protection removed — still green | `laravel-rust-testing` (counter-proofs) |
| `acting_as` user stale after an update in the test | `laravel-rust-testing` (test-app state) |
| Guest page view writes to the database | `laravel-rust-performance`, `laravel-rust-security` (`feature::all()`) |
| `serde(default)` on a `bool` silently turns a missing field into `false` | `laravel-rust-backend` (input) |
| Login throttle bypassed by parallel requests | `laravel-rust-security` (rate limits) |
| `useForm` keeps a submitted password as the new default | `laravel-rust-inertia` (forms) |
| Local clippy clean, CI red | `laravel-rust-project-setup` (CI) |
| Starter example routes still live in production | `laravel-rust-backend` (starter examples) |
| New translation keys not shown in E2E | `laravel-rust-testing` (E2E): keys load at app start |
| Parallel SQLite tests fail at boot now and then | run SQLite test jobs with `--test-threads=1` (framework issue) |

## 12. End of session

- [ ] Plan answered §2; deviations from it named.
- [ ] Four cases per endpoint/tool; permission before input; counter-proof red without the fix.
- [ ] Test count before → after, both stated.
- [ ] All gates of §5 green with CI's toolchain, the full run on the final commit; CI green after the push.
- [ ] Queries, response time, bundle size reported.
- [ ] E2E matrix done, screenshots looked at, test account deleted.
- [ ] Fresh review green; readability checked; small findings fixed.
- [ ] No dead code, leftovers, unused keys or dependencies; README/CHANGELOG current.
- [ ] Packages: semver-checks per feature set, version committed before review, checksum compared, tag set.
- [ ] Learnings written down where the next session finds them — as a rule in the matching skill, with symptom,
      cause, rule and the framework version it was checked against.

## 13. Plain Rust apps

Without Laravel for Rust the same discipline holds; only the tools differ. Keep §1 (docs of the installed versions,
sibling files), §2 (standards, justified dependencies), §4 (tests for every entry point, counter-proofs), §5 (fmt,
pedantic clippy with the pinned toolchain, `cargo deny`, `cargo shear`), §8 (fresh review, readability) and §10
(semver, publishing). Use `rust-best-practices`, the Rust API Guidelines and Microsoft's Pragmatic Rust Guidelines
as reference.
