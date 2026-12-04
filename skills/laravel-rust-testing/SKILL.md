---
name: laravel-rust-testing
description: What the framework's testing skill leaves out for Laravel for Rust apps — stale acting_as users, memoised feature flags, frozen time for rate limits, the test database and ignored .env, query budgets with db::listen, paths outside HTTP (console, jobs, MCP), counter-proofs (mutations) so a green test can fail, parallel tests for throttles, tracing subscribers, Vitest + React Testing Library setup, and proof standards for E2E checks. Use when writing or reviewing tests in tests/ or resources/js/tests/, setting up frontend tests, or deciding whether a check actually proves something.
---

# Laravel Rust: testing beyond the starter skill

Checked against **laravel-rust 0.1.5**. Base: the framework skill `testing-laravel-rust-apps` (feature tests first,
fakes, endpoint checklist). Sources: AI Brain memories (#id).

## 1. A test proves something only if it can fail

The most common failure in our reviews was not a bug in code but a test that stayed green with the protection removed.

- **Counter-proof every protection:** remove the guard (throttle, policy, filter, limit) for a moment and watch the
  test go red. Back up the file first (`cp`), restore by copy — never `git checkout <file>` on a tree with other
  uncommitted work (#6291, #6446).
- **A green mutation is a finding**, usually in the test: does the assertion hit exactly the spot? Does the value
  appear more than once in the output? Does the setup reach the mutated branch at all, or does an early return win?
- **A test that guards configuration must run the path that reads it** (#6319): the app opens its DB connection only
  on the first query, so "boots on SQLite" plus `GET /up` proves nothing. Run `db::query!("SELECT 1")`.
- **Don't fake the input of the thing under test** (#6356, #6335): a log-target filter tested with a hand-written
  `tracing::info!(target: …)` proves the filter's logic, not that it ever matches the framework's real lines. Call the
  real framework function (`broadcast::event` with `BROADCAST_CONNECTION=log`, a real `log::warn!` with the bridge
  installed).
- **Effort isn't visible in the response:** a removed `.limit()`, eager load or cache returns the same JSON. Assert on
  the queries (§3), not on the answer.
- **Source-scanning guard tests** need their own counter-proof for every pattern (`auth.attempt(`, `Auth::login(` …);
  one missing spelling lets the guard pass forever.
- `cargo test` without `--no-fail-fast` stops after the first red test binary — counts look too small.
- In Vitest `describe.each` multiplies tests; take counts from the reporter, not by counting `it(` (#6436).

## 2. Test-app state that surprises

### 2.1 `acting_as(&user)` uses the in-memory object (#6273, #6285)

After `PUT /profile/locale` with an empty value the next `acting_as(&user)` request still sees `locale = "en"`.
`acting_as` passes the instance, nothing is reloaded; followed redirects also use the old object.

```rust
user.refresh().await?;                     // after a change made through HTTP
// or a real session when the next page must see the new state:
let login = app.post(route!(session::store)?)
    .form([("email", "anna@example.com"), ("password", "geheim123")])
    .await;
app.get(route!(profile::edit)?).with_cookies_from(&login).await.assert_ok();
```
When "the change has no effect" in a test, suspect a stale object before suspecting the middleware.

### 2.2 Feature-flag values are memoised for the whole test body (#6274)

The framework caches resolved flag values per "request"; in a test that is the whole test function. Calling
`Theme::current()` before a `PUT` keeps the old value afterwards. Check the effect over HTTP (`GET` +
`assert_see_html` / Inertia prop) instead of reading the flag directly before the change.

### 2.3 Rate limits refill while the test runs (#6470)

GCRA buckets refill with elapsed time. Before "n allowed, n+1 refused" call `app.freeze_time()`; prove the refill
with `app.travel(1.seconds())`. See `laravel-rust-security` §1.

### 2.4 Followed redirects keep request headers (#6285)

`follow_redirects()` re-sends headers: an `x-inertia` header without version gets 409 on the follow-up. Make the
second request yourself with `with_cookies_from`. Assert a toast on the **target page**
(`follow_redirects()` + `assert_inertia().flash("toast", json!(…))`), not in the session.

### 2.5 CSRF is always passed in tests (#6457)

The test client sends `Sec-Fetch-Site: same-origin`, so the token path never runs. Provoke a 419 with
`.header("sec-fetch-site", "cross-site")` (plus `x-inertia` for the Inertia branch); test the token path with
`same-site`.

## 3. Query budgets

Count queries per page in a test, not in the shared database log (#6333):

```rust
// src/testing.rs
pub fn count_queries() -> Arc<AtomicUsize> {
    let count = Arc::new(AtomicUsize::new(0));
    let counter = Arc::clone(&count);
    laravel::db::listen(move |_| {
        counter.fetch_add(1, Ordering::SeqCst);
    });
    count
}
```
- `db::listen` is global: keep budget tests in their **own test file** (own binary) so other tests don't count.
- `QueryInfo` also reports BEGIN/COMMIT/ROLLBACK/SAVEPOINT — filter them when counting work inside transactions.
- `acting_as` loads the user without SQL; what you count is middleware + handler.
- Name the budget in the test (`a_page_costs_at_most_one_query_more`) so a new N+1 turns it red.
- Memory cache in tests hides the queries a database cache costs in production (rate limits: 1–2 per check). Say
  so in the evidence. See `laravel-rust-performance`.

## 4. Paths outside HTTP need their own tests (#6424)

`laravel_localization::Scope` is a task-local set only by the `DetectLocale` middleware. In console commands, jobs,
the scheduler or MCP calls `trans()` returns the raw key — the mail sent from the console had
`app.two_factor.mail.reset.subject` as subject, while all HTTP tests were green. For every action reachable from
console/job/MCP write one test that goes exactly that way and asserts the translated text.

## 5. The test database

- Each `#[laravel::test]` runs on its own database copy in a rolled-back transaction (`refresh_database()`); tests
  need a reachable Postgres at `DATABASE_URL` (or SQLite set explicitly).
- **Ignored `.env` decides the database** (#6315): locally `.env` points to SQLite and everything is green; in a fresh
  clone or CI the starter default (Postgres on 127.0.0.1) is used and every test fails at boot. Set the connection in
  `src/testing.rs` (`.with_envs([("DB_CONNECTION", "sqlite"), ("DATABASE_URL", "sqlite::memory:")])`) or commit a
  `.env.testing` — and run the gates once in a fresh `git clone` with `--locked`. Ignored files (`.env`,
  `public/build`, `node_modules`) fake green gates.
- A package's tests bring their own driver under `[dev-dependencies]`; check which database they really use before
  writing "packages test on SQLite".
- Never hard-code IDs; sequences are not reset by rollbacks.

## 6. Concurrency

- Throttles and "only once" logic: fire requests in parallel (`futures::future::join_all`) — a sequential loop never
  shows the check/hit race (#6349).
- A green Rust race test is weak evidence: the test app may run the second request after the first finished. Measure
  with `Instant` that both really read first, or hold a row with `SELECT … FOR UPDATE` in psql while two real
  requests run (#6401).
- Unique index + parallel inserts: assert the loser gets a field error, not a 500 (#6476).

## 7. Tracing in tests (#6331)

A `tracing::subscriber::set_default` subscriber sees only its own thread. sqlx-sqlite, `spawn_blocking` and foreign
runtimes finish spans on worker threads: parent spans never close, events go missing. Tests that rely on span close
or cross-thread events need their own test file with a global subscriber (`OnceLock` + `set_global_default`) and a
multi-thread runtime. Check under a global subscriber before reporting "span never closes" upstream.

## 8. Frontend tests (Vitest + React Testing Library)

Setup that works with the starter's Vite Plus (#6368, #6369, #6442):
- Runner: `vp test` (Vitest from vite-plus, import from `vite-plus/test`), plus `@testing-library/react`,
  `@testing-library/dom` (peer), `@testing-library/user-event`, `happy-dom`. No jsdom, no jest-dom needed.
- **Tests never under `resources/js/pages/`:** the Inertia Vite plugin globs `./pages/**/*.tsx`, so
  `Foo.test.tsx` becomes a lazily loaded "page" with all test libraries in the production bundle. Use
  `resources/js/tests/` (and `packages/*/resources/js/tests/`), point Vitest `include` there, and after setting up
  tests build once and search the assets for `.test.`.
- **laravel-vite-plugin refuses to start under `CI=true`** ("You should not run the Vite HMR server in CI"). Leave it
  out under Vitest instead of setting `LARAVEL_BYPASS_ENV_CHECK`, and restore its `@` alias:
  ```ts
  plugins: lazyPlugins(() => [
      ...(process.env.VITEST ? [] : [laravel({ /* … */ })]),
      inertia(), react(), tailwindcss(),
  ]),
  test: {
      include: ['{,packages/*/}resources/js/tests/**/*.test.{ts,tsx}'],
      alias: { '@': '/resources/js' },
  },
  ```
  Reproduce locally with `CI=true npx vp test run`.
- `setup.ts` mocks `usePage`, neutralises `Head`, spies on `router.visit/get/post/put/patch/delete/reload` (`useForm`
  uses the same router singleton). A `page.ts` helper sets props per locale with the **real** `lang/*.json`, so every
  test runs in de and en.
- A test that reads source text should use `node:fs` (`globSync` + `readFileSync`), not `import.meta.glob(…?raw)`:
  knip treats the glob as imports and then considers every file used (#6449).
- Prove "test code is not in the bundle" with byte-identical builds of the commit and its parent
  (`sha256sum` over `public/build`), not similar sizes (#6367).

## 9. E2E evidence

Tests are not enough; look at the running app. What makes an E2E check count (#6284, #6306, #6371, #6279, #6299):
- **Own throwaway account** with neutral settings (locale NULL, appearance system). A shared test account's saved
  language/theme overrides `Accept-Language` and media emulation. Create it with the app's bcrypt cost (a hash with
  another cost is rewritten on first login, see security §3.4), delete it and its sessions/tokens afterwards.
- Match URLs on `pathname` only: `waitForURL(/manager/)` already matches a host containing "manager". Use
  `waitForURL(u => !new URL(u).pathname.startsWith('/login'), { waitUntil: 'commit' })`.
- Timing races: create every input first, log the state right before the trigger (e.g. dialog still mounted,
  `data-state=closed`), run setup and test in **one** call. A device run must print its environment (innerWidth,
  devicePixelRatio, `pointer: coarse`); identical numbers on two "devices" are a warning sign.
- Prefetch: hover and click are separate requests (or none). Prove server side effects on click in the browser — the
  feature test always sends a real request.
- Measure against geometry, not screenshots: compute the expected crop from element rects and compare with
  `magick compare -metric RMSE`; screenshot resampling alone adds ~0.03.
- New `lang/*.json` keys are loaded at app start — restart the app before judging texts.
- Cover de and en, light and dark, desktop and a phone viewport (1170×2532); look at every screenshot yourself.
- A deletion answer ("ok") is no proof; check the effect (count before/after, 404 per id).

## Review checklist

- [ ] Every protection has a counter-proof that turns a test red.
- [ ] No stale `acting_as` object, no flag read before the change it checks.
- [ ] Rate-limit tests freeze time; throttles tested in parallel.
- [ ] Query budget test in its own binary for every new or changed page.
- [ ] Console/job/MCP paths tested with translated output.
- [ ] Gates also green in a fresh clone.
- [ ] Frontend tests outside `pages/`; bundle unchanged by tests.
- [ ] E2E with an own account, de/en, light/dark, desktop/phone, screenshots looked at.
