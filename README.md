# Agent Skills

Agent skills collected from real projects, one folder per family:

| Folder | For |
|---|---|
| [`skills/laravel-rust/`](skills/laravel-rust/) | Building with [Laravel for Rust](https://crates.io/crates/laravel-rust) the way our apps and packages are built |
| [`skills/mobile/`](skills/mobile/) | Native apps on a shared Rust core: Kotlin/Compose on Android, SwiftUI on Apple (planned) |
| [`skills/blood/`](skills/blood/) | Writing and testing programs in [Blood](https://blood-lang.org), including native windows with `pkg/ui` |

## Laravel for Rust

They complement the framework's own skills (`writing-laravel-rust-apps`, `inertia-frontend`, …) that ship with every new
Laravel Rust app under `.agents/skills/`. Where they overlap, the framework skills win for framework APIs; these skills
add our conventions on top.

### Install

```bash
# one skill, into the current project's .agents/skills/ — start with the session skill
npx -y skills add bastianhenneberg/agent-skills@laravel-rust-session-start -y
npx -y skills add bastianhenneberg/agent-skills@laravel-rust-packages -y

# every Laravel for Rust skill (the repo holds other families too)
npx -y skills add bastianhenneberg/agent-skills --skill 'laravel-rust-*' -y

# from a local checkout (the @skill form only works for repos; use --skill)
npx -y skills add ../agent-skills --skill laravel-rust-packages -y
```

Commit the resulting `skills-lock.json` (it pins commit and hash). Skills run with full agent rights: read them before
installing. These are plain Markdown, no scripts.

### Skills

| Skill | Use when |
|---|---|
| [`laravel-rust-session-start`](skills/laravel-rust/laravel-rust-session-start/SKILL.md) | **First, in every new session:** how a session runs — plan, definition of done, gates, E2E, review, releasing. Points to the others. |
| [`laravel-rust-project-setup`](skills/laravel-rust/laravel-rust-project-setup/SKILL.md) | Creating an app or package, upgrading laravel-rust, changing CI or the app's license, adding a dependency, or local gates green but CI red. |
| [`laravel-rust-backend`](skills/laravel-rust/laravel-rust-backend/SKILL.md) | Handlers, actions, models, migrations, input, feature flags, localization, mail, jobs, console, fallback routes, sessions. |
| [`laravel-rust-security`](skills/laravel-rust/laravel-rust-security/SKILL.md) | Login, social login, registration, reset, 2FA, rate limits, access gates, API tokens and OAuth grants, account-changing admin/API tools, switching accounts off, tenant databases and roles, response headers/CSP, logging. |
| [`laravel-rust-performance`](skills/laravel-rust/laravel-rust-performance/SKILL.md) | New or changed pages, shared props, layouts, caches and rate limits, set/pivot saves, hashed secrets; reporting query counts, indexes, times, bundle sizes. |
| [`laravel-rust-testing`](skills/laravel-rust/laravel-rust-testing/SKILL.md) | Writing or reviewing Rust and frontend tests, deciding whether a check proves anything, E2E evidence. |
| [`laravel-rust-inertia`](skills/laravel-rust/laravel-rust-inertia/SKILL.md) | Pages, forms, toasts, shared props, layouts, lazy parts and error boundaries, typed page props, shadcn/Tailwind and the frontend build. |
| [`laravel-rust-packages`](skills/laravel-rust/laravel-rust-packages/SKILL.md) | Building, splitting out or reviewing a Laravel Rust package: core, optional Inertia UI, one feature flag, routes, MCP tools, hooks the app answers. |
| [`laravel-rust-package-releasing`](skills/laravel-rust/laravel-rust-package-releasing/SKILL.md) | A package's tests and CI, repository layout, README outline, versions and semver, CHANGELOG, publishing to crates.io, or by git tag (product packages). |

Each skill only adds what the framework's own skills don't say, and names where they are wrong for us (for example
`i64` ids instead of the starter's `u64`, `rate_limit::attempt` before a slow check instead of the docs' `check`/`hit`).

## Where the rules come from

Every rule comes from a real case in a Laravel for Rust app or package — a bug, a review finding or a decision — and
lands here once it holds, in its short, enforceable form with symptom, cause and code.

Each skill names the `laravel-rust` version its rules were checked against.
When the framework changes, re-check the rule and bump that version instead of guessing.

## Layout

```
skills/<family>/<skill>/SKILL.md   # frontmatter: name, description
```

Same layout as [apollographql/skills](https://github.com/apollographql/skills), so `npx skills add <repo>@<skill-name>`
finds each skill by its folder.

## License

MIT

## Native apps on a Rust core

One Rust core, exported with [UniFFI](https://mozilla.github.io/uniffi-rs/), and a native view on each platform:
Kotlin with Jetpack Compose on Android, SwiftUI on Apple. The skills hold what we measured building our first such
app and point to the official Google and Swift skills for everything they already cover. The Apple parts are a plan
until we have built them, and say so.

### Install

```bash
npx -y skills add bastianhenneberg/agent-skills --skill 'rust-mobile-core' --skill 'android-*' -y
```

### Skills

| Skill | Use when |
|---|---|
| [`rust-mobile-core`](skills/mobile/rust-mobile-core/SKILL.md) | Designing the core's exported API, building it for Android/Apple targets, generating bindings, threads and async across the boundary. |
| [`android-app-setup`](skills/mobile/android-app-setup/SKILL.md) | Setting up or upgrading the Android project, wiring screens to the core, the quality gates (warnings as errors, ktlint, detekt, Lint, R8), release-only crashes, the emulator without KVM. |
| [`android-security`](skills/mobile/android-security/SKILL.md) | Storing tokens (Keystore), backups, pairing and TLS pinning in the core, exported components, permissions, native code. |

## Blood

[Blood](https://blood-lang.org) ships its own agent skill (`blood guide`, installed with the toolchain). These skills
complement it with what we measured porting a desktop application to Blood: the toolchain, traps the official list
doesn't have, porting against the original's outputs, and `pkg/ui` windows tested end to end. Each names the Blood
version it was checked against.

### Install

```bash
npx -y skills add bastianhenneberg/agent-skills --skill 'blood-*' -y
```

### Skills

| Skill | Use when |
|---|---|
| [`blood-language`](skills/blood/blood-language/SKILL.md) | Setting up the toolchain (a miscompiling system Clang, a `BLOOD_CC` wrapper), diagnostics the official skill doesn't explain, porting a program and checking it against the original. |
| [`blood-ui`](skills/blood/blood-ui/SKILL.md) | Building or testing a `pkg/ui` window: pointer coordinates, drawing many pixels, a first tick and timers with file access, windowless input tests, a real window in a headless compositor. |
