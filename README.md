# Laravel Rust Skills

Agent skills for building with [Laravel for Rust](https://crates.io/crates/laravel-rust) the way our apps and packages are built.
They complement the framework's own skills (`writing-laravel-rust-apps`, `inertia-frontend`, …) that ship with every new
Laravel Rust app under `.agents/skills/`. Where they overlap, the framework skills win for framework APIs; these skills
add our conventions on top.

## Install

```bash
# one skill, into the current project's .agents/skills/
npx -y skills add bastianhenneberg/laravel-rust-skills@laravel-rust-packages -y

# every skill in this repo
npx -y skills add bastianhenneberg/laravel-rust-skills -y

# from a local checkout (the @skill form only works for repos; use --skill)
npx -y skills add ../laravel-rust-skills --skill laravel-rust-packages -y
```

Commit the resulting `skills-lock.json` (it pins commit and hash). Skills run with full agent rights: read them before
installing. These are plain Markdown, no scripts.

## Skills

| Skill | Use when |
|---|---|
| [`laravel-rust-project-setup`](skills/laravel-rust-project-setup/SKILL.md) | Creating an app or package, upgrading laravel-rust, changing CI, adding a dependency, or local gates green but CI red. |
| [`laravel-rust-backend`](skills/laravel-rust-backend/SKILL.md) | Handlers, actions, models, migrations, input, feature flags, localisation, mail, jobs, console. |
| [`laravel-rust-security`](skills/laravel-rust-security/SKILL.md) | Login, registration, reset, 2FA, rate limits, access gates, account-changing admin/API tools, logging. |
| [`laravel-rust-performance`](skills/laravel-rust-performance/SKILL.md) | New or changed pages, shared props, caches and rate limits; reporting query counts, times, bundle sizes. |
| [`laravel-rust-testing`](skills/laravel-rust-testing/SKILL.md) | Writing or reviewing Rust and frontend tests, deciding whether a check proves anything, E2E evidence. |
| [`laravel-rust-inertia`](skills/laravel-rust-inertia/SKILL.md) | Pages, forms, toasts, shared props, layouts, shadcn/Tailwind and the frontend build. |
| [`laravel-rust-packages`](skills/laravel-rust-packages/SKILL.md) | Building, splitting out, reviewing or documenting a Laravel Rust package (core, optional Inertia UI, one feature flag). |

Each skill only adds what the framework's own skills don't say, and names where they are wrong for us (for example
`i64` ids instead of the starter's `u64`, `rate_limit::attempt` before a slow check instead of the docs' `check`/`hit`).

## Where the rules come from

Every rule starts as a decision or learning in our project memory, gets written up as a wiki article, and lands here
once it holds:

1. **Memory** — the decision with the exact quote and date (e.g. AI Brain memory #6500, learning #6504).
2. **Wiki** — the explained version with context and examples.
3. **Skill** — the short, enforceable form an agent loads while working.

Each rule names its source (case, date, decision or task) and the `laravel-rust` version it was checked against.
When the framework changes, re-check the rule and bump that version instead of guessing.

## Layout

```
skills/<skill-name>/SKILL.md   # frontmatter: name, description
```

Same layout as [apollographql/skills](https://github.com/apollographql/skills), so `npx skills add <repo>@<skill-name>`
finds each skill by its folder.

## License

MIT
