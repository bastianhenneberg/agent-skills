---
name: laravel-rust-performance
description: Measuring and keeping Laravel for Rust pages fast — query budgets per page, feature flag queries (and why feature::all writes defaults on guest requests), what a database cache store costs, per-request memoisation, N+1 that tracing hides, transaction spans, reading query counts from traces or Postgres logs, and reporting numbers for every step. Use when adding or reviewing a page, shared props, middleware, a list, a cache or rate limit, or when asked for query counts, response times or bundle sizes.
---

# Laravel Rust: performance from the start

Checked against **laravel-rust 0.1.5**. The starter skills already say: eager load (`.with`), `with_count`, chunk,
paginate with a fixed `order_by`, slow side effects into jobs. This skill adds how to **measure** and the traps we hit.

## 1. Every step reports numbers

For each new or changed page: SQL queries per request, response time (release build where it matters), bundle size
from `npm run build`. Put the query count into a budget test so it can't grow unnoticed
(`laravel-rust-testing` §3). Indexes belong in the same migration that adds the query that needs them; check plans with
`EXPLAIN` for anything that scans.

## 2. Where queries hide

### 2.1 Each `feature::active(flag)` is its own query — `feature::all()` batches, but writes

**Symptom:** several identical-looking `select name, scope, value from features where name in ($1) and scope in ($2)`
per page. Values are memoised per request, but per flag; same SQL text, different bound flags. `feature::load`
batches *scopes* of one flag; `laravel::feature::all().await?` reads **all** app-wide flags with one `get_many` and
fills the memo — three checks: 3 queries → 1.

**But `all()` settles every registered app-wide flag** (laravel-rust-feature 0.1.5, `check::values` → `settle`): each
flag without a stored value gets its default resolved **and written** to the `features` table — also flags of
packages the page never asks about. Called in `HandleInertiaRequests::share`, a guest's `GET` writes rows, and every
new package flag is decided on the first anonymous request instead of by whoever switches it.

**Rule:** don't call `feature::all()` in shared props or middleware that guests reach. Use it only where the request
is authenticated and the flags are known to be stored (e.g. a super-admin page listing all switches), or store the
defaults deliberately (migration/seeder/console) first. Otherwise accept one query per flag the page really checks,
or memoise the few flags the layout needs with `#[laravel::once]`.

### 2.2 A database cache store costs queries

With `CACHE_STORE=database` every rate limit costs SQL: `check` = 1 read, `attempt`/`hit` = read + compare-and-swap.
Tests with the memory cache under-count this; report the production number. Throttles on every request (global
middleware) are worth Redis or a cheaper key.

### 2.3 Compute per-request values once

Values used by both the handler and shared props (settings, counts, the current user's permissions) go through
`#[laravel::once]`; a settings struct read with `Settings::current()` in five places is five queries without it.

### 2.4 The database opens lazily

The first query opens the connection. A request that never queries (e.g. `/up`) never proves the DB works — and
never pays for it.

## 3. Measuring without touching shared infrastructure

- **In tests:** `db::listen` counter in its own test binary (`laravel-rust-testing` §3). `QueryInfo` has `sql`,
  `elapsed`, `location`, `bindings` (values `None` by default).
- **Traces:** a trace collector that stores per-request summaries (queries, duration, status) and spans with
  `db.query.text` lets you read counts after clicking a page; keep summaries computed at write time — recomputing from
  a truncated trace under-counts.
- **Postgres log:** sqlx uses prepared statements, so the log shows `LOG:  execute sqlx_s_N: …`, not `statement:`.
  Grep `-E "LOG:  (execute|statement)"`, and only on a database you own (`ALTER DATABASE … SET log_statement='all'`,
  reset afterwards).

## 4. What hides an N+1

- The framework writes `db.query.text` also for BEGIN/COMMIT/ROLLBACK/SAVEPOINT/RELEASE. Counting "repeated
  statements" by text then flags every second transaction; drop boundary spans first.
- `#[tracing::instrument]` on a function called in a loop gives each call its own span; a detector keyed on "same
  SELECT under the same parent" misses the classic N+1. Key on grandparent + parent span name + statement.

## 5. Server work off the request path

- Mail, image processing and external APIs belong in jobs. A synchronous "send test mail" must be bounded (and see
  `laravel-rust-backend` §6 for why library timeouts are not total timeouts).
- Image uploads: crop before resize (`crop_imm` then `resize_exact`); `resize_to_fill` on extreme aspect ratios is a
  CPU/RAM bomb (`laravel-rust-security` §8).
- Use `laravel::task::spawn` for in-process concurrency, not `tokio::spawn` — the latter loses the request context.

## 6. Frontend

Only the props a page needs; deferred props for expensive data (render a skeleton for `undefined`); heavy widgets in
their own lazy chunk; prefetch only where a hover-load is harmless (`laravel-rust-inertia` §2.3). Report the page
chunk size and gzip size.

## Review checklist

- [ ] Query count, response time, bundle size reported for every changed page.
- [ ] Budget test per page; no N+1 (`.with`, `with_count`, `#[laravel::once]`); no `feature::all()` on guest requests.
- [ ] Index in the migration for every new filter/sort; `EXPLAIN` for scans.
- [ ] Database-cache costs of rate limits counted.
- [ ] Slow side effects in jobs, bounded in total.
- [ ] Code readable for people: domain names, short steps, framework forms, comments only for the why.
