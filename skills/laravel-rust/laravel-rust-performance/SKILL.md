---
name: laravel-rust-performance
description: Measuring and keeping Laravel for Rust pages fast — query budgets per page, feature flag queries (feature::all writes defaults on guest requests), the cost of a database cache store, per-request memoization, saving a set by difference, conditions from unbounded ID lists, N+1 that tracing hides, transaction spans, the database queue's index, bcrypt hashes per request, query counts from traces or Postgres logs, proving every query has an index, translations sent once, guest pages without the app frame, and reporting numbers for every step. Use when adding or reviewing a page, shared props, middleware, a list, a filter that hides records, a cache or rate limit, a set or pivot save, a queue, hashed secrets, a layout, or when asked for query counts, response times, indexes or bundle sizes.
---

# Laravel Rust: performance from the start

Checked against **laravel-rust 0.3.0**. The starter skills already say: eager load (`.with`), `with_count`, chunk,
paginate with a fixed `order_by`, slow side effects into jobs. This skill adds how to **measure** and the traps we hit.

## 1. Every step reports numbers

For each new or changed page: SQL queries per request, response time (release build where it matters), bundle size
from `npm run build`. Put the query count into a budget test so it can't grow unnoticed
(`laravel-rust-testing` §3). Indexes belong in the same migration that adds the query that needs them; check plans with
`EXPLAIN` for anything that scans.

**A foreign key brings no index.** `foreign_id(..).references(..)` creates only the column and the constraint
(laravel-rust 0.3.0). Postgres and SQLite don't index a foreign key on their own (InnoDB does), so every delete of the
parent (the cascade or restrict check) and every `WHERE <fk> = ?` reads the whole child table. Add `table.index("<fk>")`
in the same migration and prove it with `connection.schema().has_index(table, vec!["<fk>"])` in a test.

## 2. Where queries hide

### 2.1 Each `feature::active(flag)` is its own query — `feature::all()` batches, but writes

**Symptom:** several identical-looking `select name, scope, value from features where name in ($1) and scope in ($2)`
per page. Values are memoized per request, but per flag; same SQL text, different bound flags. `feature::load`
batches *scopes* of one flag; `laravel::feature::all().await?` reads **all** app-wide flags with one `get_many` and
fills the memo — three checks: 3 queries → 1.

**But `all()` settles every registered app-wide flag** (laravel-rust-feature 0.1.5 to 0.3.0, `check::settle`): each
flag without a stored value gets its default resolved **and written** to the `features` table — also flags of
packages the page never asks about. Called in `HandleInertiaRequests::share`, a guest's `GET` writes rows, and every
new package flag is decided on the first anonymous request instead of by whoever switches it.

**Rule:** don't call `feature::all()` in shared props or middleware that guests reach. Use it only where the request
is authenticated and the flags are known to be stored (e.g. a super-admin page listing all switches), or store the
defaults deliberately (migration/seeder/console) first. Otherwise accept one query per flag the page really checks,
or memoize the few flags the layout needs with `#[laravel::once]`.

A working pattern for web pages: a first web middleware that takes `Auth<User>` and calls `feature::all()` only when
`auth.user().await?` is `Some` — guests keep reading flag by flag.

**Bearer-token endpoints are guests at middleware time.** An endpoint that checks its token inside the handler (MCP,
a JSON API) runs group middleware *before* that check. `feature::all()` in such middleware runs for every
unauthenticated or wrong-token `POST` too, and on a fresh installation writes the default of every flag — not only
the one the endpoint reads. Either accept that consciously (one write per flag per installation, defaults only), call
it only when an `Authorization` header is present, or load the flags after authentication.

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

### 2.5 Saving a set of rows: write the difference — against what the table holds

**Symptom:** saving a pivot set (a role's permissions, a user's tags) costs a query per row and grows with the set:
delete everything, then one `insert` per row (on MySQL two). Unchanged, a role with five permissions cost 19 queries
where one with none cost 14.

**Rule:** one `delete … where owner = $1 and value not in (…stays…)`, then one multi-row insert of only what is new
(`Model::insert(rows.map(|v| row!(Model { owner, value: v })))`, skipped when empty), and forget caches only when the
set really changed. The count then no longer depends on the size of the set; prove it with a `db::listen` test that
saves 0 and 5 rows unchanged and asserts equal counts and no `insert`.

**Trap — "before" must be the rows the table holds, not a filtered view of them.** Symptom: `duplicate key value
violates unique constraint …` (MySQL `Duplicate entry`) on a save that worked before the rewrite. Cause: "new" was
computed as `after − before`, with `before` read through a filter (only rows the app still declares, or only active
ones). A row that is stored but filtered out counts as new, survives the delete because it is in `after`, and is
inserted a second time. Fix: keep only `after ∩ before` in the delete's "stays" list (plus rows kept on purpose), so
anything counted as new is deleted first, then written once — or read `before` unfiltered. Test every combination:
{filtered-out, visible} × {stored and given again, stored and left out, only given}.

Without a lock on the owner's row, a concurrent insert of the same value now hits the unique index (an error) where
delete-all-and-rewrite silently won; lock the owner first if two writers are possible.

**On MySQL and MariaDB, "before" must not come from a plain read made earlier in the transaction.** That read fixes
the snapshot, and the difference then misses what another request committed in between: a sync reported success and
left a role standing. Let the delete carry its condition (as in the rule above), and lock before any plain read
(`laravel-rust-backend` §3.3). Where that can't be guaranteed, delete-all-and-rewrite under the owner's lock is the
correct form; the saved queries are not worth a wrong set.

### 2.6 A limited eager load, and its count

Where one parent may have thousands of children (an organization's people), loading all of them with every read
bloats every list the parent appears in. `.with(Parent::children.query(|q| q.order_by(..).order_by(id).limit(50)))`
limits **per parent** (one `row_number() over (partition by …)` query; fine on Postgres, MySQL 8, MariaDB and SQLite).
`.with_count(Parent::children)` adds **one more grouped query** (`count(*) … group by <fk>`), not a subquery: the page
budget grows by one. `children.count()` panics on a model read without `with_count`, so every read path uses the same
builder. The full list gets its own paginated query in the same order.

### 2.7 A condition built from every ID of a table grows with the data

**Symptom:** a list that hides some records (by permission, by area, for one reader) is fast in tests and in a fresh
installation, slow once the hidden table has a few thousand rows, and finally fails with a generic error. In one app
an audit log hid every note from a token without the notes' area: 26 ms with 100 notes, 6.5 s with 5,000, a failed
call with 20,000.

**Cause:** the code first read every ID of the hidden kind and handed them to the query as a list; each became its own
`NOT (… = $n …)` with several bound values. Postgres takes at most 65,535 bound parameters per statement, and the
planner works through one condition per ID before that.

**Rule:** hide by a property the rows share (`subject_type NOT IN (…kinds…)`, a join or `NOT EXISTS` against the
table that decides), never by a list read from a table that can grow. A short list that is bounded by design (other
admins, a handful of roles) is fine. Both columns of such a filter must be `NOT NULL` (or the condition must handle
NULL), or `NOT IN` hides rows whose value is NULL. Test it as a budget: seed one record and then many (copy the row
with `INSERT … SELECT … generate_series` to make 20,000 cheaply) and assert the **same query count** and that the hidden
rows stay out. Prove the test by putting the list back and watching it fail.

## 3. Measuring without touching shared infrastructure

- **In tests:** `db::listen` counter in its own test binary (`laravel-rust-testing` §3). `QueryInfo` has `sql`,
  `elapsed`, `location`, `bindings` (values `None` by default). Count with 1 and with 50+ rows per list: an N+1 shows as
  a count that grows with the rows. Prove the counter by planting one (`Model::find_or_fail` inside the list loop) and
  watching the count jump.
- **A second data state must grow what an N+1 would key on.** More rows of the same two authors hide a per-author N+1:
  the second state adds authors (or pinners, conversations: whatever the endpoint would load one by one). Prove the
  test can see it: plant an N+1 that fires only past the first two keys (one `find_or_fail` per key in `.skip(2)`), so
  the first state stays green and the second turns red; the same probe against the old test stays green there. In a
  package, plant the probe in a throwaway copy through `[patch.crates-io]`, never in its tree.
- **Traces:** a trace collector that stores per-request summaries (queries, duration, status) and spans with
  `db.query.text` lets you read counts after clicking a page; keep summaries computed at write time — recomputing from
  a truncated trace under-counts.
- **Postgres log:** the driver prepares statements, so the log shows `LOG:  execute s<N>: …` (`<unnamed>` with
  `statement_cache_capacity=0`), not `statement:` (laravel-rust 0.3.0; 0.2 showed `sqlx_s_N`).
  Grep `-E "LOG:  (execute|statement)"`, and only on a database you own (`ALTER DATABASE … SET log_statement='all'`,
  reset afterwards).
- **A change's query cost comes from a diff, not from totals.** Log every statement (`log_statement=all`,
  `log_line_prefix='%a '`, an `application_name` per release in `DATABASE_URL`), mark each step with `SELECT 'MARK-…'`,
  run the steps several times and take the last run: a first one carries warm-ups per process and the session clean-up
  lottery (`delete from sessions where last_activity < $1`) in arbitrary requests. Strip the prepared statements' names
  and `diff` both releases' lists per step; what remains is the change. Clear the throttle keys between runs, or
  repeated sign-ins hit the limit and look like a fault of the change (laravel-rust 0.7.0).
- **Index decisions:** `EXPLAIN (ANALYZE, BUFFERS)` the framework's real query on a throwaway database
  (`CREATE DATABASE <name>`, drop it afterwards) with a realistic shape of data, before and after.
- **Does every query of every page have an index? Prove it in one run.** With few test rows Postgres seq-scans even
  where an index exists, so a plain `EXPLAIN` proves nothing. Start a throwaway Postgres with
  `-c enable_seqscan=off -c shared_preload_libraries=auto_explain -c auto_explain.log_min_duration=0`, run the query
  budget tests (or a probe visiting all pages) against it, then grep the log for `Seq Scan` and `Sort`: what still
  seq-scans or sorts has no matching index (e.g. `ORDER BY name, id` on an index of `name` alone, or on `lower(name)`).
  **Don't take timings from that run:** the artificial costs push plans over `jit_above_cost`, Postgres JIT-compiles
  (`JIT: Functions 43` in the plan) and a 10 ms page takes 700 ms. Measure times in a separate run with defaults.
- **A test that keeps one index in use** can run `SET LOCAL enable_seqscan = off` and `EXPLAIN` inside
  `db::transaction` and assert the index name and no `Sort` in the plan. **A plan of hand-written SQL doesn't follow
  the app:** when the list's `order_by` changes, the index goes unused and the test stays green. Tie it to the real
  query: in the same test, request the page with a `db::listen` recorder and assert that the list's `select … limit`
  carries the `order by` the plan was read for (e.g. `order by "users"."name" asc, "users"."id" asc`). Prove it by
  changing the order in the action and watching the test fail.
- **Where a slow Inertia form spends its time:** in the browser, `performance.getEntriesByType('resource')` gives the
  XHR's total `duration`. With a redirect back, that is the handler plus the following `GET`; time the `GET` alone by
  loading the page, and the rest is the handler.

## 4. What hides an N+1 — and what only looks like one

- The framework writes `db.query.text` also for BEGIN/COMMIT/ROLLBACK/SAVEPOINT/RELEASE. Counting "repeated
  statements" by text then flags every second transaction; drop boundary spans first.
- `#[tracing::instrument]` on a function called in a loop gives each call its own span; a detector keyed on "same
  SELECT under the same parent" misses the classic N+1. Key on grandparent + parent span name + statement.
- **"Repeated" by text is not a duplicate when the bindings differ.** A developer-tools warning such as "1 repeated
  statement" counts identical SQL text; listeners don't see bound values (they're `None` unless bound visibly). On an
  edit page of another account the same text legitimately runs twice for two different rows:
  `select "users".* … where "users"."id" = $1` for the signed-in user (auth) and for the route-bound one, or a
  permission-holdings query for the actor (a permission middleware, which runs before route binding) and for the
  edited account. Both rows are needed; merging would mean the middleware knowing the route's record. **Rule:** before
  "fixing" a repeated statement, find out which call sites run it and for which row; only the same row read twice is a
  duplicate. Feature flags read one by one are the same case (§2.1). Report the count honestly, before = after, with
  the reason.
- **One rights check per request, when middleware and handler ask the same.** The middleware's answer is the
  handler's; a second identical check costs a query per page. Keep the second one only where the handler is public
  and an app may mount it without the middleware (a package's handler): there it is the protection, and the query is
  its price. Say so at the check.

## 5. Server work off the request path

- Mail, image processing and external APIs belong in jobs. A synchronous "send test mail" must be bounded (and see
  `laravel-rust-backend` §6 for why library timeouts are not total timeouts).
- Image uploads: crop before resize (`crop_imm` then `resize_exact`); `resize_to_fill` on extreme aspect ratios is a
  CPU/RAM bomb (`laravel-rust-security` §8).
- Use `laravel::task::spawn` for in-process concurrency, not `tokio::spawn` — the latter loses the request context.
- **Several bcrypt hashes in one request: hash them side by side.** Symptom: a form that issues a set of hashed
  secrets (recovery codes, backup codes, several tokens) takes seconds. The page keeps the old state the whole time,
  and leaving it meanwhile brings the old state back. Cause: `hash::make` in a loop. Each call is one bcrypt at the
  configured rounds (on a blocking thread), and the loop waits for each one in turn. With eight codes that took 4.8 s
  in a debug build. Rule: hash with `laravel::task::map`, store the rows in one multi-row `insert`, and hash before the
  transaction where you can. `task::map` needs owned items (a `Vec<String>`): a borrowing iterator held across the
  `.await` breaks `Send` for the handler (`implementation of Send is not general enough` at the route). Keep bcrypt for
  secrets under 112 bits (NIST SP 800-63B §5.1.2.2); only the order changes.

  ```rust
  let secrets: Vec<String> = codes.iter().map(|code| code[SELECTOR..].to_owned()).collect();
  let verifiers = task::map(secrets, codes.len(), hash::make).await?;
  db::table(TABLE).insert(rows_from(&codes, &verifiers)).await?;   // one statement, not one per code
  ```

  Test the shape, not the time: a `db::listen` test that expects exactly one `insert` stays stable on CI, a timing
  assertion doesn't.
- **Database queue: index `jobs (queue, id)`.** The worker asks for the oldest available jobs of one queue
  (`WHERE queue = $1 AND (available…) ORDER BY id LIMIT 5`). With the old index on `queue` alone, Postgres walks the
  primary key and skips every other queue's rows: a small queue behind 198 000 waiting jobs of another took 21.5 ms per
  poll, with `(queue, id)` 0.07 ms; the big queue stays at ~0.06 ms either way. `queue::tables!` builds the new index
  since 0.2; databases created before need a migration that swaps it (guarded by `has_index`, see
  `laravel-rust-project-setup` §6).

## 6. Frontend

Only the props a page needs; deferred props for expensive data (render a skeleton for `undefined`); heavy widgets in
their own lazy chunk; prefetch only where a hover-load is harmless (`laravel-rust-inertia` §2.3). Report the page
chunk size and gzip size.

**Shared translations are resent on every Inertia visit.** Symptom: a client-side page change returns tens of kB
although the page's own props are small; most of the JSON is `translations`. Cause: translation groups shared as an
ordinary shared prop (e.g. through the localization package's Inertia helper in `share`) are part of every response,
partial reloads and navigations included. In one app they were 23 of 26 kB (89 %) of a list page's visit. Rule: share
texts that only change with the locale as an Inertia v3 once prop (`Prop::once()`, with a key per locale via
`once_as`), so the client keeps them across visits; check with a second `X-Inertia` request that `translations` is
absent and listed under `onceProps`. Share only the groups every page needs; page-specific groups belong to the page.
laravel-rust-localization does this itself: `translations_once` since 0.5.2, on by default since 0.6 (a partial reload
brings the translations only when it asks for `translations`). With it on, the language menu calls
`router.flushAll()` after a change, or the client keeps the old language's texts; a middleware that switches the
language uses `scope.with_locale(..)`, since a new `Scope::new(..)` drops the setting (`laravel-rust-backend` §6.2);
from 0.9 on it calls `switch_to_locale_of(..)`.
**Measure the full load and a navigation separately.** The texts travel with the first page of a language and with every
full reload, not with an Inertia navigation. From 0.9 on they are all texts of `lang/`: a page grew from 7.8 to 14.9 kB
gzip on a full load and stayed the same on a navigation. Measure behind the deployment's compression, since the raw size
more than doubled; and keep what only the server says out of `lang/` (`laravel-rust-security` §2.2a).

**Guest pages download the app frame.** Symptom: the sign-in page's JavaScript is as big as a page inside the app;
`public/build/manifest.json` shows the app layout (sidebar, navigation, their icons) among the static imports of the
entry. Cause: `app.tsx` imports the app layout statically to hand it to `createInertiaApp`'s `layout` option, so every
page pays for it, sign-in, password reset and error pages included. Rule: choose the frame per page name and load it
**with** the page in `resolve`, then hand it over from a map:

```tsx
const layouts = new Map<string, LayoutComponent | undefined>();

createInertiaApp({
    resolve: async (name) => {
        const [page, layout] = await Promise.all([loadPage(name), layoutsOf(name)]);  // layoutsOf: `await import('@/layouts/app-layout')` only for app frames
        layouts.set(name, layout);
        return page;
    },
    layout: (name) => layouts.get(name),
});
```

Inertia v3 (React) calls `layout` only when it renders, after `resolve` has settled, so there is no flash of an empty
frame. In one app this took the sign-in page from 193 to 159 kB gzip and the entry from 178 to 126 kB. Measure gzip
of the static-import closure from the manifest (entry plus `pages/<Name>.tsx`), against the commit right before, so a
tool upgrade isn't counted. Guard it with a test that fails on a static `import … '@/layouts/app-layout'` in the
entry **and** in the module that picks frames: a `vi.mock` counter only notices the latter.

## Review checklist

- [ ] Query count, response time, bundle size reported for every changed page.
- [ ] Budget test per page; no N+1 (`.with`, `with_count`, `#[laravel::once]`); no `feature::all()` on guest requests
      — including middleware of token-checked endpoints, which runs before the token check.
- [ ] Each budget's second data state grows the key an N+1 would load by, proven with a probe past the first keys.
- [ ] A set of rows saved by difference (one delete, one multi-row insert); "new" computed against the rows the table
      holds, every stored/given combination tested.
- [ ] No condition built from an ID list read from a table that can grow; hiding by a shared property, tested with
      one and with 20,000 rows at the same query count.
- [ ] A "repeated statement" warning traced to its call sites and rows before anything is merged; one rights check
      per request unless the handler is public without its middleware.
- [ ] On MySQL/MariaDB a set saved by difference reads nothing plain before its lock.
- [ ] Index in the migration for every new filter/sort; `EXPLAIN` for scans; index proof run with
      `enable_seqscan=off` + `auto_explain`, timings taken elsewhere; an index test also checks the app's real
      `order by`.
- [ ] Database-cache costs of rate limits counted.
- [ ] Slow side effects in jobs, bounded in total; database queue indexed on `(queue, id)`.
- [ ] No `hash::make` awaited in a loop; a set of hashed secrets hashed with `task::map` and stored in one insert.
- [ ] Shared props that only change with the locale or rarely (translations) are once props, not resent per visit.
- [ ] Guest pages don't import the app frame; frames load with their page in `resolve`.
- [ ] Code readable for people: domain names, short steps, framework forms, comments only for the why.
