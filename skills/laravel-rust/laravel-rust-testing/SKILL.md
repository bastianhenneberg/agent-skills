---
name: laravel-rust-testing
description: What the framework's testing skill leaves out for Laravel for Rust apps — stale acting_as users, memoized feature flags, frozen time for rate limits and calendar days, the test database and ignored .env, query budgets with db::listen, paths outside HTTP (console, jobs, MCP), counter-proofs (mutations) and positive controls so a green test can fail, a retried transaction aborted once, a write whose answer is lost, tests that fail only under load, parallel tests for throttles and count limits, tracing subscribers, Vitest + React Testing Library setup, and proof standards for E2E checks (including a real MCP client and real touch on phones). Use when writing or reviewing tests in tests/ or resources/js/tests/, setting up frontend tests, or deciding whether a check actually proves something.
---

# Laravel Rust: testing beyond the starter skill

Checked against **laravel-rust 0.3.0**. Base: the framework
skill `testing-laravel-rust-apps` (feature tests first, fakes, endpoint checklist).

## 1. A test proves something only if it can fail

The most common failure in our reviews was not a bug in code but a test that stayed green with the protection removed.

- **Counter-proof every protection:** remove the guard (throttle, policy, filter, limit) for a moment and watch the
  test go red. Back up the file first (`cp`), restore by copy — never `git checkout <file>` on a tree with other
  uncommitted work.
- **Prove "same behaviour" after a refactor with a before/after dump.** When log entries or rows must stay as they
  were, a throwaway test dumps them (ordered by id) to a file; run it on the new code and again with only the changed
  `src/` files taken from the base commit (in a copy, not the shared tree), and diff the two dumps with ids and
  timestamps normalised. `assert_database_has` sees neither order nor extra entries. Checked against laravel-rust 0.4.0.
- **Every negative check gets a positive control with the same tool.** "The secret is not in the log" needs a line
  that *is* in the same capture; "refused" needs the same request with a valid credential that passes. For an error,
  assert the particular reason (the message, the field, the status), not only "failed": a test that refuses for some
  other reason (a missing CSRF token, a typo in the route) stays green on code without the guard. "The old cookie stays
  signed out" was green only because the browser had received a guest cookie in between: ask for the leak first, before
  any other request, and run every new check on the version before, where it must fail.
- **A test that something stays, or doesn't happen, must also prove that the action works.** Symptom: a test changes
  A and asserts B untouched, and stays green when A is never stored; "a refused call changed nothing" stays green on
  a fixture where the call can't work at all (a tenant row without its database: without the guard the call fails
  with 500 anyway). Rule: assert A after every step, next to B, and next to "refused, nothing changed" make the same
  call without the refused part (the surplus field, the missing right) and assert that it changes the value. Counter-
  proofs: turn the write into a no-op and expect red; remove the guard once and read *why* the test fails: on the
  changed value, not on another error (laravel-rust-permissions 0.13.1, laravel-rust-multi-tenant 0.8.1).
- **A check of absence with a key that can't exist proves nothing.** After translation keys changed from dotted names
  to English text, `lacks_text("app.users.hint")` stays green whatever the page sends. When a key format changes,
  search the tests for checks of absence in the old format; rewrite each to the new key, or delete it if the text is
  gone everywhere.
- **A local full run proves the steps it runs.** Name them in the verdict and compare them with
  `.github/workflows/ci.yml` (`laravel-rust-package-releasing` §3, CI).
- **"Never test the framework" has one exception: a security decision that rests on framework behavior.** The
  official testing skill is right that the framework's own features need no app tests. Where your protection relies
  on a fallback of the framework (an unknown path's answer, `host()` without a header, the router's 405), test that
  behavior in your app, since an upgrade can change it under you (`laravel-rust-security` §4.1, §4.2a, §5).
- **"It waits for the commit" is proven by a rollback after the side effect was set up.** A writing MCP tool runs in
  one transaction with its log entry and, since mcp-access 0.10, may run again; the claim that its broadcasts, jobs,
  listeners and `db::after_commit` work (a file removed) go out only on commit needs its own test. Give the test app a
  listener that refuses the change's event inside the transaction,
  `events.listen_at_dispatch(async |_: Event<MessageDeleted>| -> laravel::Result<()> { Err(…) })`, call the tool over
  the endpoint, and assert nothing went out: `broadcast::fake()` with `assert_not_broadcasted::<…>()`,
  `queue::fake()` with `assert_nothing_pushed()`, a fake disk where the file still `exists`, a plain `events.listen`
  counter still at 0, the rows unchanged. Install `queue::fake()` only after the setup: sending the setup's message
  pushes jobs of its own. Counter-proof: drop the refusing listener; the test must go red (the event broadcast, the
  file gone, the counter at 1). Turning the counter into a second `listen_at_dispatch` proves nothing: the refusing
  listener before it ends the dispatch, so it never runs (laravel-rust 0.3.0, mcp-access 0.10.0). Such a test proves
  "in the same transaction" only when the step under test itself fails: when an earlier step fails, no row is there
  even if the call comes after the commit.
- **A counter-proof counts only if cargo built the mutant.** Cargo decides by modification time and by the source paths
  in its dep-info, not by content, and runs a stale binary without a word:
  - a file restored or copied in with an older mtime than the last build counts as unchanged: `touch` the mutated files
    before every `cargo test` of a series (symptom: the *original* fails exactly like the last mutant);
  - a target warmed by `cp -a --reflink` from another folder names that folder's sources: `cargo clean -p <crate>` in it
    before the first run;
  - two copies of one crate (a worktree and its probe, two clones) with one `CARGO_TARGET_DIR`/`CARGO_BUILD_BUILD_DIR`
    run each other's binaries: three mutants stayed green until the sources were touched, then all three went red,
    and a correct tree failed with a mutant's failures. Give every copy its own directories.

  Start each series with an unchanged run that must be green, and look for `Compiling <crate>` in every mutant's log.
  When all mutants stay green, suspect the build before the test. A CI cache kept per name on another machine can run
  the previous library too: a red run that looks like the old code is first a suspect cache.
- **A guard enforced twice survives removing one copy.** Single use of a link checked by the lookup (`find` skips
  spent rows), by the delete's row count, and by "the account no longer awaits it": removing any one leaves the test
  green. That is defence in depth, not a weak test — but only a mutant that removes **all** copies proves the test
  sees the property. Write down which single mutants stay green and why (one guard is the race guard between two
  requests, which a sequential test can't reach). A single mutant that stays green for no such reason is a gap: add
  the case (here: the account got its password some other way while the link was still open).
- **When two steps end the same thing, assert after each.** Every test of "switching an account off ends its access"
  switched it on again before checking, and switching on ends it too: with switching off revoking nothing, one test went
  red in the browser and none over MCP. Assert the state between the steps (rows in `sessions`, `api_tokens`, OAuth
  grants), and counter-prove each place with that effect on its own (off and on, browser and MCP, handler and console),
  selected by `MUT` with one build. Likewise a test of the end state doesn't guard a lock when a second path (a webhook)
  repairs the same case later.
- **A time limit can hide the old behavior.** A test that proves "this no longer waits" must stay below every
  timeout of the old code. A store whose writer barrier waited at most 2 s: with a backlog of 4 MiB the old code hit
  the 2 s limit, returned with work still pending and passed the first case. With a backlog the writer clears in
  ~0.2 s, the old code fails every time. Run the counter-proof and check *which* case goes red.
- **A back-off must be tested with the traffic that writes the same state.** A supervisor kept a failing child's
  retry delay only in a shared column, which queueing a job and a later step set too. With one job the test was green;
  with a job queued every 0.5 s the broken child started every ~2 s. Keep the back-off where only its owner reads it
  (an in-memory "waiting until"), and test it with new work arriving while it waits. Counter-proof the reset too:
  removing the "clear after success" *call* (not the helper) must turn a test red.
- **Code that reads another program's language is tested against that program.** A function that masks the values in SQL
  passed its hand-written cases and left parts of literals standing (MySQL: double quotes and a backslash; Postgres:
  dollar quoting, and `\'` with `standard_conforming_strings = off`). Generate random literals from the awkward
  characters, run each on the real database to learn what it takes as one value, and require that nothing of it is left
  after masking; fix the seed and print it. Counter-proof: the old function must fail (laravel-rust 0.7.0).
- **A green mutation is a finding**, usually in the test: does the assertion hit exactly the spot? Does the value
  appear more than once in the output? Does the setup reach the mutated branch at all, or does an early return win?
- **A case in a test doesn't prove that its branch ran.** A case "changes to a new address" went through "change at
  once" instead of "wait for the confirmation"; both ended in the expected `500`. Make one counter-proof per place that
  writes (take away exactly this transaction), not one per test. When it stays green, look at the way first, with an
  `eprintln!` at each fork and `--nocapture`, and change the test after that.
- **A mutation proves an assertion only if that assertion fails.** Compare the panic's line with the one you meant: a
  mutation that also changes the answer's text fails earlier and proves nothing about the log. To try several with
  one build, select them with an environment variable (`MUT=3`) in a throwaway commit, and run once without it first.
- **Assert the stored state before the answer.** A test of "it still counts when a listener fails" that checks the
  status first stops at the `500` and never shows whether the count was lost.
- **Moving texts between files: compare the whole map.** Load every key of every language from the old and the new state
  with a script and compare the values. Green tests show only the texts they name, not one that got lost.
- **Test labels by their declared values, not by searching the source.** A search for `text!("…")` misses a label
  that comes through a constant and every label a package declares (backend §6.1). Read what the app registers and
  require each in `lang/de.json`, give the token and OAuth providers the same list, so a new package label goes red by
  itself:

  ```rust
  let mut labels: Vec<Text> = Vec::new();
  for group in app::permissions::declared().groups() {
      labels.push(group.label());
      labels.extend(group.permissions().iter().map(Permission::label));
  }
  labels.extend(app::mcp::abilities().map(|ability| ability.label())); // WRITE included
  ```
  Modules count whether on or off. The place counts too: a page translates from `lang/`, so German only in
  `lang-server/` leaves it English. A list that only keeps a text in use demands no translation. Counter-proofs:
  German missing, German only in `lang-server/`, a label behind a constant, a label from a package.
- **A refusal that changes shape needs the new shape asserted on every path that produces it.** A limit with a minute
  and an hour bucket started answering with a message instead of the bare `429`; the hour was tested only as "JSON gets
  `429`", so reverting just it left the suite green. Assert what is new (body, header, field), once per branch that maps
  into it (laravel-rust 0.3.0).
- **Mutate a rate limit's key, not only its number:** "n allowed, n+1 refused" with one token stays green when the
  key becomes global (`"mcp"`) or per token (`mcp:{holder}:{token_id}`). Test the scope: two credentials of the same
  holder share one budget, and another holder keeps its own.
- **Polymorphic owners (`holder_type` + `holder_id`) need a case with equal ids.** Tested with two users, a per-holder
  limit or list stays green when the `holder_type` filter is dropped: users and service accounts live in different
  tables and rarely share an id. Create the second kind **with the first one's id**
  (`create!(ServiceAccount::factory() { id: user.id })`), give one the full quota and assert the other is unaffected.
  Never rely on two sequences matching: rollbacks don't reset them, so it passes locally and fails in CI. One such test
  covers one query: list the filters (`rg '_kind").eq'`) and drop each alone. An access rule (`member_kind` in the host
  check) could go with the whole suite green while the list beside it had its test (laravel-rust 0.4.0).
- **"Once for each X" needs at least two X in the test.** An event or log entry sent once per record a search
  returns, tested with one record and several lines of it, catches "once per line" but not "once for all": with one
  record both are one. Give the test two records and assert the count and each id; counter-prove with only the first
  kept (`truncate(1)`) and without the dedup. (laravel-rust 0.4.0)
- **`assert_json` checks that the answer contains the expected JSON, not that it equals it:** objects may have more
  keys, lists match item by item from the first and may have more items. `assert_json(json!([]))` is therefore green
  for every list — a "no longer listed" test passed against the code that still listed. For "empty" or "exactly
  these" use `assert_exact_json(json!([]))` or `assert_json_count(0)`, and counter-proof it: a check of something
  missing is the easiest to get green by accident.
- **A test helper that turns a failed response into an empty value empties every negative check built on it.** A
  `tools(app, token)` helper read `response["result"]["tools"]` and returned an empty list on a 401 or a JSON-RPC
  error, so "the tool is not listed" stayed green with a token the server refused (counter-proof: a made-up token,
  test still green). The helper must assert the status and the shape (`assert_ok()`, the array is there), as the
  call helper next to it did. The same goes for `.iter().all(..)`: it is true for an empty list, so check the count
  or the expected entries first. Counter-proof a negative check by breaking its input (a refused token, an empty
  log), not only the code under test.
- **Assert the message the user sees, whole:** a check for a word you expect in it ("Sekunde") breaks on the real
  text ("… in 12 s …") or, worse, passes on an unrelated message that happens to contain the word. Read the field
  error from `response.session("errors")` or `assert_invalid_messages` and compare the full sentence in each language.
- **An error code shared by several causes proves nothing alone.** MCP's `-32602` means "unknown tool" as well as
  malformed arguments; a probe that compared only the code stayed green on the old versions. Assert the message too,
  with a tool the token may call (laravel-rust-mcp-access 0.10.1, rmcp 3.15).
- **Two rules that both answer `403` hide each other.** "A member can't remove the only host" stayed green with the host
  check gone, because the rule about the last host refused it too. Assert the refusal's message, or choose data that
  only one rule refuses, and take out each rule on its own: each must turn a test of its own red.
- **A boundary needs a case on the boundary:** "kept for 365 days" tested at ±1 minute survives `lt` → `le`. Freeze
  time and add the entry exactly at the cut-off when the edge matters. Compute the cut-off from the clock the code
  reads: `app.freeze_second()`, then `laravel::now().timestamp().plus(12.months())`. Taken from `Timestamp::now()`,
  the test's "exactly at the limit" lands a few microseconds under the code's limit, and a `>` → `>=` mutation stays
  green (laravel-rust 0.4.0).
- **A test that guards configuration must run the path that reads it**: the app opens its DB connection only
  on the first query, so "boots on SQLite" plus `GET /up` proves nothing. Run `db::query!("SELECT 1")`.
- **Don't fake the input of the thing under test**: a log-target filter tested with a hand-written
  `tracing::info!(target: …)` proves the filter's logic, not that it ever matches the framework's real lines. Call the
  real framework function (`broadcast::event` with `BROADCAST_CONNECTION=log`, a real `log::warn!` with the bridge
  installed).
- **Effort isn't visible in the response:** a removed `.limit()`, eager load or cache returns the same JSON. Assert on
  the queries (§3), not on the answer.
- **Source-scanning guard tests** need their own counter-proof for every pattern (`auth.attempt(`, `Auth::login(` …);
  one missing spelling lets the guard pass forever. It also asserts how many places it found at least: when the source
  changed its form (texts moved into constants), the pattern matched nothing, the loop ran empty and the test stayed
  green for all of them.
- **Headers set more than once:** `assert_header` / `assert_header_contains` read only the **first** value. A response
  with several `Vary` lines (`X-Inertia`, then `Accept-Language`, then `Cookie`) fails `assert_header_contains("vary",
  "Accept-Language")` although the header is there. Collect all values:
  `response.headers().get_all("vary").iter().filter_map(|v| v.to_str().ok()).collect::<Vec<_>>()`.
- **Requests with a header twice:** the test client's `.header()` replaces a header of the same name, so two
  `Authorization` headers can't be sent through `app.post(..)`: the "refused" test then sends one and proves nothing.
  Build the request as `axum::http::Request` with two `.header(..)` calls, wrap it with `Request::from_http(..)`, and
  call the function that reads the header (a guard's `authenticate`, a small `sole_bearer_token`) directly.
- **Files named after `std::process::id()` are shared by every test of the binary** (its tests are threads of one
  process, §6): two probes added up their counts. Name them per test, or run with `--test-threads=1`. A passing test's
  `eprintln!` shows only with `-- --nocapture`.
- **The sum of all `test result` lines counts child processes too.** A test that starts its own binary again prints a
  second result, and one that is meant to fail there prints `FAILED` in a green run. Count with
  `cargo test <the run's features> -- --list | grep -c ': test$'`, or only the lines with `0 filtered out` (966 in the
  sum, 619 tests; elsewhere 654 to 660 for 636, another sum in each run); the exit code decides. "0 tests", or fewer
  than expected, is not green.
- **"All passing in a run of every CI job on <date>" is true only of the commit that run was on.** Counts and date in a
  README change with the tests: write the numbers from `--list`, then let the full run on that commit confirm them. A
  run on the commit before doesn't count. Without the run, take the sentence out.
- **What a guide says about the framework gets a test too.** A draft said `logout_other_devices` signs out the current
  browser; the test showed that its session stays while every remembered browser ends, the current one's included.
- **Doctests need a build directory of their own when another build runs beside them** (`CARGO_BUILD_BUILD_DIR`). Else
  all of them go red with "extern location … does not exist".
- `cargo test` without `--no-fail-fast` stops after the first red test binary — counts look too small, and a
  mutation run can name the wrong test as its killer.
- In Vitest `describe.each` multiplies tests; take counts from the reporter, not by counting `it(`.

## 2. Test-app state that surprises

### 2.1 `acting_as(&user)` uses the in-memory object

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
A change made in the database directly doesn't reach the object either: a query-builder `update`, raw SQL, or the
same row loaded a second time and saved. The handler then sees the old value (an old password timestamp, a role
before it changed). Call `user.refresh().await?` before the next `acting_as`, or change the very instance the test
acts as with `update!(user { … })` (`let mut user`), which updates it in place.

When "the change has no effect" in a test, suspect a stale object before suspecting the middleware.

### 2.2 Feature-flag values are memoized for the whole test body

The framework caches resolved flag values per "request"; in a test that is the whole test function. Calling
`Theme::current()` before a `PUT` keeps the old value afterwards. Check the effect over HTTP (`GET` +
`assert_see_html` / Inertia prop) instead of reading the flag directly before the change.

The same goes for anything memoized with `#[laravel::once]`, and the read can be hidden in a helper. In one app,
granting a permission read which modules are on (a memoized function). A test helper that switched a module on and
then granted the permission froze "on" for the rest of the test, and a later step that switched the module off was
still answered as on. In setup helpers, switch flags last, after every call that might read them, and keep a test
that switches the flag off after the setup. Checked against laravel-rust 0.3.0.
To read a value the requests changed, read it in a fresh scope: `app.scope(Methods::current).await?` gets what is
stored now, a second `Methods::current()` in the test body the first answer, which looks like a lost write. Check the
requests' own answers before blaming the code. Checked against laravel-rust 0.4.0.

Tests also run on the **memory** feature store: no `features` row is written, so `db::table("features")` finds nothing
to change. To test what happens to a stored value a hand or another version changed (it must fail closed, see
`laravel-rust-packages` §3), give that test an app with `.with_envs([("FEATURE_STORE", "database")])` (the `features`
table migrated), let a first request store the default, change the row with `db::table("features")`, and read the
effect over HTTP.

**A fake belongs to the application in whose scope it is called.** A test with a second application on a database of its
own calls `mail::fake()` inside `second.scope(..)`, or the first one records nothing. A user type implemented by hand
has to be in that application's container before `auth.session::<P>()` finds its provider:
`with_services(|app| { app.instance(P); })`.

**An event fake turns the listeners off.** `laravel::event::fake().only::<E>()` holds `E` back, so the
`#[listener]`s on it don't run, and a test that a listener writes (an audit entry) sees nothing. Assert the listener's
work with the real dispatch, and which events came in a step or test of its own with the fake. (laravel-rust 0.4.0.)

### 2.3 Rate limits refill while the test runs

GCRA buckets refill with elapsed time. Before "n allowed, n+1 refused" call `app.freeze_time()`; prove the refill
with `app.travel(1.seconds())`. See `laravel-rust-security` §1.

This holds for the `Throttle` middleware too (checked against laravel-rust 0.4.0): a route limit of n per span gives
one request back every span/n (120 a minute: every 0.5 s), and there is no window, so crossing a minute boundary
changes nothing. Don't explain a stray 200 with a window boundary; look for elapsed time.

Forgetting it shows up only under load: 30 per minute give a try back every 2 s, and when 31 requests with password
hashing take longer, the last one gets 202 instead of 429 — green alone, red on a busy CI host. Find them all at
once: every test with a request loop and a `429`/"wait" assertion but no `freeze`/`travel` (10 in one package).
Prove the fix with a temporary `std::thread::sleep(3 s)` before the last request: red without the frozen clock,
green with it.

A fixed window (a counter in the cache that expires after a minute) fails the other way: when the loop's requests
cross a minute boundary, they are counted in two windows, and the last one gets the endpoint's own refusal (`401`)
instead of `429`. Same fix, `freeze_time()` or `travel_to` the start of a minute; prove it with a `travel` of 30 s
between the halves of the loop (checked against laravel-rust 0.3.0, a token endpoint counting 30 failures a minute).

### 2.4 Inertia GETs and the asset version: pin it for the test app

Inertia checks the asset version on every `GET` with `X-Inertia: true` (a first `GET`, or the follow-up of
`follow_redirects()`, which re-sends the request's headers) before the handler or route-model binding runs; `POST`,
`PUT` and `DELETE` are not checked. Without a `version()` of its own, the app's version is the hash of
`public/build/manifest.json`, and empty without a build. So the result depends on whether `npm run build` left a
manifest in the tree: green in CI (no build), red locally (`expected an Inertia page, got 409 Conflict`). CI-like
runners that copy the tree without git-ignored files never see the manifest: a counter-proof "with manifest" has to
run where the manifest is.

Pin the version for the test app in one place, the idea of Laravel's `withoutVite()`, instead of sending
`X-Inertia-Version` in each test (laravel-rust 0.3.0 has no setting for it):

```rust
impl inertia::Middleware for HandleInertiaRequests {
    // The tests visit pages as a client without built assets, whether or not a build left a manifest in the tree.
    #[cfg(feature = "testing")]
    fn version(&self) -> Option<String> {
        Some(String::new())
    }
}
```

`testing` is the feature the tests' dev-dependency on the app turns on; a release build (`cargo build --release
--bin …`) never gets it (check with `cargo tree -e features -i <crate> --edges normal,build`). Keep one test that the
real behavior still holds: a `GET` with `X-Inertia-Version: an-earlier-build` gets `409` with `x-inertia-location`
set to the page's URL, and the same visit with `page().version` gets the page.

Assert a toast on the **target page** (`follow_redirects()` + `assert_inertia().flash("toast", json!(…))`), not in
the session.

### 2.5 CSRF is always passed in tests

The test client sends `Sec-Fetch-Site: same-origin`, so the token path never runs. Provoke a CSRF refusal (`403`
with `X-CSRF-Error: token-mismatch` since 0.3.0, `419` before) with
`.header("sec-fetch-site", "cross-site")` (plus `x-inertia` for the Inertia branch); test the token path with
`same-site`.

**"This route needs no CSRF token" is green without proving anything** for the same reason: every route passes with the
client's own header. Send `.header("sec-fetch-site", "none")` and a session cookie, and post the same way to an ordinary
route, which must answer `403` (laravel-rust 0.7).

**CSRF probes against the running app (E2E, pentest) are measured on the state, never on the status code.** An app
that turns an Inertia CSRF refusal into a toast plus `Redirect::back()` answers a refused forgery with the same 303 as a
successful save. Pick a target without side conditions (an appearance or locale switch, not a profile form that wants
`current_password` for some fields), read the changed value after every probe, and run two positive controls in the
same series: `Sec-Fetch-Site: same-origin` and the own `X-XSRF-TOKEN` must change it. Without the controls, "refused"
can't be told from "target never reacts". The `XSRF-TOKEN` cookie is encrypted and only valid as `X-XSRF-TOKEN`
header; sent as a form `_token` it is always refused, so it is no positive control for the form path.

### 2.6 Calendar days need a fixed clock

Symptom: a test goes red only in the first minutes after midnight UTC (in CI at 00:01, green the rest of the day),
e.g. "expected Inertia prop `actions` to have 2 items, but it has 0". Cause: the test creates rows at
`laravel::now().minus(N.minutes())` and then filters by `from={today}` / `to={yesterday}`; shortly after midnight
those rows already belong to the previous day. Rule: a test that compares calendar days (today, yesterday, month,
date filters) pins the clock first; spans alone (61 s later, expires in 90 days) don't need it.

```rust
use laravel::time::civil::date;

app.travel_to(date(2026, 12, 5).at(12, 0, 0, 0).in_tz("UTC")?);
```
`laravel::now()` and `laravel::time::today()` in the test body follow the test app's clock. Prove the day boundary
with its own test at 00:05 UTC: rows at 00:02 and at 23:55 the day before, `from=today` returns only the first,
`to=yesterday` only the second. Counter-proof: the unpinned test set to 00:05 fails with the original error. When
searching for the pattern, look for `today`/`yesterday` or `from=`/`to=` in the same test as `now().minus(...)`.

**Freeze the clock before the first `travel`.** `app.travel(29.seconds())` moves on from the current time, which
keeps running until the first travel; code that stores whole seconds then sees 30 when the run crosses a second
boundary first, now and then under load. Call `app.freeze_time()` right after the app is built. Counter-proof: a
1.1 s sleep before the first `travel` turns the test red without the freeze. (laravel-rust 0.4.0.)

### 2.7 A test must not measure the machine it runs on

Symptom: a package's CI goes red on one machine and stays green on the others, or on the same machine later the same
day; one assertion on an overall status, e.g. `expected "pass" at "status", got "warn"` from a health endpoint.
Cause: the endpoint measures the real host (free disk under `storage` via `statvfs`, warning from 90 % used), and the
feature test pinned the overall status, so the CI machine's disk decided the result. Rule: a feature test doesn't
assert a value that depends on the host (disk, memory, load, CPU count, hostname). It checks what the code decides
(the key, the headers, the checks it controls), and the classification gets unit tests on a snapshot built in the
test, both sides of each threshold (89 % pass, 90 % warn, no measurement). Counter-proof: set the threshold to 0, as if
every disk were full; the feature test stays green and the old one goes red at its status line.

**A test that fails only on a busy machine usually measures the machine too:**
- *Time limits.* Three seconds for an upload also measured the wait for its neighbors' uploads. Compare two pieces of
  work with each other (a strip takes at most five times what a square takes), not one with the clock.
- *Throttles.* A request that waits too long for its turn is answered `429` without being counted. Ask again one after
  the other and assert the total, not how many of the parallel ones got through.
- *Unexpected answers.* Match the statuses you expect and fail on any other by name. A `500` counted as "let through"
  made a database out of connections look like a broken throttle.
- *Spans below a few seconds.* `app.travel(..)` moves the clock but leaves it running, so a test that travels 200 ms and
  expects "shorter than a second" also counts the time it spends itself. Call `app.freeze_time()` first, in the test or
  its helper; `travel` then moves a stopped clock.
- *Query counts.* Freeze the clock around the measurement: a token notes its last use again after a minute, so a slow
  run costs one query more.

- *Crowds.* A test database has one connection, and every query wakes all who wait for it, so the cost grows with the
  square of the crowd: 100 requests at once took about 9 s of computing. Test the limit with the smallest crowd that
  shows it (§6).

To reproduce such a failure run the same test binary twelve times at once on two cores
(`taskset -c 0,1 nice -n 19 <binary> <test>`), before and after the fix: 10 of 12 red, then 0 of 12.

**"It was the load" is an explanation only once it is measured.** Keep the error text of every red run, in a log of its
own per run; two red tests stayed unexplained because only their names were left. Then run the test alone against a
slowed database (`docker update --cpus 0.1`, afterwards back to the number of cores: `--cpus 0` doesn't lift the limit),
and in turns against the published version. Green while slow, or red only with the change: look for another cause. One
such "load" was two tests that dropped each other's database (§6).

### 2.8 `response.cookie()` decrypts, so it doesn't show what the browser gets

Symptom: a test asserts `response.cookie("locale") == Some("de")` for a cookie that must stay plaintext (read by a
middleware before `EncryptCookies` decrypts), and stays green when the cookie is set from inside the `web` group and
arrives encrypted. Cause: `TestResponse::cookie` decrypts an encrypted value before returning it (checked against
laravel-rust 0.3.0). Rule: when it matters whether a cookie is plain or encrypted, or which attributes it carries,
read the raw header: `response.headers().get_all("set-cookie")`, and assert `locale=de;` plus `HttpOnly`,
`SameSite`, `Path`, `Max-Age`. Add a round trip (`with_cookies_from(&response)` on the next request) that only passes
when the reader actually finds the value.

A test of a removal sends the cookie first: the localization package's `forget_locale()` removes its cookie only when
the request brought one, so without it there is no `Set-Cookie` and nothing is tested. Save the choice, then pass that
answer on with `with_cookies_from` (laravel-rust-localization 0.8 and 0.9).

Know where the defaults come from before you count a surviving mutation as a gap or as harmless: in laravel-rust
0.3.0 the `Path`, `Domain`, `Secure` and `SameSite` a cookie doesn't set come from the session config (`SESSION_PATH`,
`SESSION_DOMAIN`, `SESSION_SECURE_COOKIE`, `SESSION_SAME_SITE`), and `HttpOnly` is on. With the defaults a plain
`Cookie::new(name, value)` comes out as `HttpOnly; SameSite=Lax; Path=/`, so removing `.path("/")` or
`.same_site(SameSite::Lax)` leaves the header the same and the mutation survives. That doesn't make the call
redundant: an application with `SESSION_PATH=/app` gets `Path=/app` without it. The same holds for a removal,
`without_cookie(name)` or `Cookie::new(name, "")`: without the path it was set on, it expires a cookie on the session
path, which the browser doesn't match, and the visitor keeps the old one. To make such a call testable, run the test
in an app whose session config differs (`.with_envs([("SESSION_PATH", "/app")])`) and assert the attribute in the raw
header of both the set and the removal (`cookie.split("; ").any(|a| a == "Path=/")`). Print the raw header once with
and without the call to tell the two apart.

- **A real local server in a test never sees the request.** The HTTP client is faked in `#[laravel::test]`: a
  request no pattern matches gets an empty `200` and never reaches the network. A test that starts a
  `TcpListener` and calls it through the client gets an empty body (a stream that ends at once) while the server
  waits forever, so it looks like a parser bug. Let the address through:
  `let _http = client::fake().allow_stray_requests([format!("{local}/*")]);`, and counter-prove that the server
  answered (without the line, the test must fail). Checked against laravel-rust 0.4.0.

## 3. Query budgets

Count queries per page in a test, not in the shared database log:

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
  An upper bound (`assert!(counted <= 6)`) in a shared binary is no budget: it must stay loose for the other tests'
  queries, and a new query per row stays under it. Count page and JSON exactly, in a binary of their own.
- **Leave out what runs by lottery.** The database session driver sweeps old sessions (`delete from "sessions" where
  "last_activity" < $1`) and the cache sweeps its locks now and then within a request; a counter that sees them makes
  the budget fail one run in five. Filter those statements in the counter (or switch the lottery off for the budget
  app), and prove it with 60 runs in a row. (laravel-rust 0.4.0.)
- **Repeat with the built test program, not with `cargo test`.** Its path is in
  `cargo test --no-run --message-format=json` (`executable`). One round takes seconds, so 60 in a row are cheap.
- **Plant the counter-proof's query where the route really goes, as a real query.** A second call of a value memoized
  per request (`Methods::current()`) costs nothing, and the proof stays green for the wrong reason; plant
  `db::table(..).count()` in the function the route calls.
- `QueryInfo` also reports BEGIN/COMMIT/ROLLBACK/SAVEPOINT — filter them when counting work inside transactions.
  Since 0.3 a `#[laravel::test]` runs in a transaction of its own, so the app's `db::transaction` shows up as
  `savepoint laravel_savepoint_N` … `release savepoint laravel_savepoint_N`, never as `begin` … `commit`.
- `db::listen` reports only statements that succeeded. A statement the database refused (a deadlock's victim, a
  missing table) never shows up, so a count of `for update` statements can't tell whether a transaction ran again.
  Prove a retry by a counter-proof with one attempt, not by the listener. Checked against laravel-rust 0.3.0.
- `acting_as` loads the user without SQL; what you count is middleware + handler.
- Name the budget in the test (`a_page_costs_at_most_one_query_more`) so a new N+1 turns it red.
- **List the endpoints from the handlers, not from the route names.** A route can answer a page or JSON by the
  request's `Accept` (a handler branching on `request.wants_json()`, as a package's conversation view does): it needs a
  page budget *and* a JSON budget, and a list of "the JSON routes" read off the router misses it. Grep the handlers
  (also a package's) for `wants_json` before calling the list complete. Checked against laravel-rust 0.3.0.
- **The second, larger data set must grow what an N+1 would scale with, for each budgeted endpoint.** More messages
  in a conversation written by the same two people prove nothing about a query per author on that conversation's
  list; let new authors write in the very record the budget reads.
- Exact budgets (`used != budget`) catch both a new query and a saving nobody wrote down; count the second visit, so
  defaults a first visit stores don't count.
- **Turn the session cleanup lottery off for every test app.** With `SESSION_DRIVER=database` the session middleware
  deletes expired sessions on 2 in 100 requests (`config.session.lottery`, not settable by env), so a count that
  compares two requests is off by one now and then. In the test app builder:
  ```rust
  // src/testing.rs, in configure()
  .with_config(|config, _| config.session.lottery = Lottery::odds(0, 1))
  ```
  Don't loosen the budget instead. A test that needs the cleanup decides the draw itself (`Lottery::always_win()`
  inside the app scope), which wins over the odds. Counter-proof: odds `(1, 2)` turn such a comparison red in a few
  of ten runs.
- **Freeze the clock when the code under test works by the clock.** Work done at most once a minute or hour per
  process (a check, a compaction, a retry) lands in the counted step whenever the run crosses the boundary between
  the warm-up step and the counted one. Symptom: the budget is off by one or two in roughly one run of a few hundred,
  green on retry. Call `app.freeze_time()` at the start of the test, and counter-proof with `app.travel(1.minute())`
  before the counted step, which must turn it red. Checked against laravel-rust 0.3.0.
  A request with a token is such code: `last_used_at` is written at most once a minute, so a run that crosses a minute
  counts one statement more (8 instead of 7). Counter-proof: 61 seconds between warm-up and count (laravel-rust 0.7.0).
- **Reload the user between the warm-up and the counted request** (§2.1). The test's instance is stale after the
  warm-up, so middleware that compares against it (remembering the last visited section) writes again in the counted
  step, a query production never runs. Checked against laravel-rust 0.4.0.
- **Wait for work after the answer by its last statement, never by a fixed sleep.** A handler that answers first and
  works afterwards (a mail sent only for a known address, a log written after the response) keeps running while the
  test goes on. A `sleep(50.milliseconds())` before the listener starts is enough on a quiet machine and too short
  under load: the late statement then lands in the next counted step. Symptom: a comparison of two steps is off by
  exactly that statement (`select … from "users" where "email" = ?`) in a few of ten runs on a loaded CI server,
  green locally. Install a `db::listen` that counts the statement which ends the work and poll until it has come,
  with an upper bound (500 × 10 ms), then assert it came exactly once. Counter-proof: remove the wait and the test
  must turn red every time; to show the old flake, pin the test binary to one core next to busy loops
  (`taskset -c 5`) and give the database container a fraction of a CPU (`docker update --cpus 0.05`). Checked
  against laravel-rust 0.3.0.
- **A `#[laravel::once]` is only proven by a case that asks twice.** If the budgeted page calls the memoized function
  once (no filter set, no entry that needs it), removing `once` changes nothing and the budget stays green. Add the
  case with the filter or data that makes several parts of the page ask, and counter-proof by removing `once`.
- **A test app with `QUEUE_CONNECTION=sync` runs every dispatched job inside the counted request.** A handler that
  only queues follow-up work (a sync of memberships, a cleanup) then pays for the whole job in the budget: three
  queries more instead of the one `INSERT` the request costs with a database queue in production. Symptom: a budget
  has to grow by several queries for a change that only adds a `dispatch()`. Measure with and without the dispatch
  before raising a budget, and say in the test's comment that the job runs inline there, so a later reader doesn't
  hunt for reads in the request. Checked against laravel-rust 0.3.0.
- **A budget helper for changes checks that the change happened.** A helper that counts any 2xx/3xx without session
  errors as success stays green when the request never ran as the user: without `acting_as` it is redirected to
  `/login` and costs one query. Require the signal the app sends only on success (the success toast in the flash, a
  status the endpoint answers only then), so a guest, sudo or two-factor redirect fails the helper itself. Checked
  against laravel-rust 0.4.0.
- **A budget's comment comes from the test that holds the budget.** Record the statements with `db::listen` there and
  name each in the comment; a probe in another setup (file sessions) listed fewer.
- Memory cache in tests hides the queries a database cache costs in production (rate limits: 1–2 per check). Say
  so in the evidence. See `laravel-rust-performance`.

## 4. Paths outside HTTP need their own tests

Up to laravel-rust-localization 0.8, `Scope` is a task-local set only by the `DetectLocale` middleware (from 0.9 on
`lang::get!` works everywhere, `laravel-rust-backend` §6.1; test the language all the same). In console commands,
jobs, the scheduler or MCP calls `trans()` returned the raw key — the mail sent from the console had
`app.two_factor.mail.reset.subject` as subject, while all HTTP tests were green. For every action reachable from
console/job/MCP write one test that goes exactly that way and asserts the translated text.

The same holds for refusals: a check that the web handler and an MCP tool share through one action needs a refusal test
per entry point, or a later shortcut in one of them goes unnoticed. To find the gaps, remove the check in the action
and run the test files of every entry point with `cargo test --no-fail-fast`; each entry point that stays green gets a
test that expects the refusal. Checked against laravel-rust 0.4.0.

When `db::transaction` moves from an action into its callers, search the tests for direct calls of the action: they now
run without a transaction, and "a refused log entry undoes the change" fails though every handler is right. Call the
action in a transaction there too.

A refusal over MCP is visible text, so its test asserts the sentence in the holder's language, not only `isError`.
Field errors (422) usually go through the application's translation of input errors; refusals (403, a package's
`Refused`) go around it, and a German holder gets an English sentence. Assert the translated text for both kinds.
(mcp-access 0.11.3.)

**A tool that panics must leave an entry in the log.** Symptom: a writing MCP tool panics, its change is rolled back,
and the entry that says somebody tried goes with it. Rule: catch the panic around the tool, inside its transaction, so
that the transaction rolls back in order; write the entry (`failed`) in a transaction of its own; report the panic and
keep its text from the client. The test calls a tool that writes and then panics and asserts all four:

```rust
call("notes_add_then_panic")
    .await
    .assert_ok()
    .assert_reported::<ToolPanicked>()
    .assert_json(json!({ "result": { "isError": true } }));
assert_eq!(Note::query().count().await?, 0);
let logged = McpAction::query().get().await?;
assert_eq!(logged.len(), 1);
assert_eq!(logged[0].outcome, Outcome::Failed);
```
Do it at every endpoint that runs tools, with a reading and a writing one: the paths differ, and taking the catch out of
the reading path left the whole suite green until a test called such a tool at `/mcp`. Afterwards one ordinary call must
still work (mcp-access 0.14).

**A package's translations need a test app without the package's `lang/`.** `for_testing(env!("CARGO_MANIFEST_DIR"))`
reads the `lang/` folder of its base path as the **application's** texts, and in a package that is the package's own.
The test then stays green when the provider's `app.translations(..)` is gone, and every app shows English. Give that
test app another base, such as `concat!(env!("CARGO_MANIFEST_DIR"), "/tests")`. Counter-proof: comment the line in the
provider out. And `lang::get!` panics outside the application, so a function that makes a package's error is tested in a
`#[laravel::test]`, not in a plain unit test (laravel-rust 0.5).

**`schedule:run` in a test, where the scheduler path itself is what is tested.** The official testing skill says
never to invoke it, and for a scheduled task's logic that holds: call the action. Two cases need it anyway: proving
that a scheduled command fits the debug stack (`laravel-rust-backend` §8), and a package that watches the scheduler
itself (a monitor's heartbeat per run). Say the reason in a comment at the call.

Console commands specifically (see `laravel-rust-backend` §8.1):
- Test once per language: one app as the installation ships it, one built `.with_envs([("APP_LOCALE", "en")])`.
  A **package's** test app usually has no localization provider: `laravel_rust_localization::locale()` then answers
  English whatever `APP_LOCALE` says, so the German test needs `.with_localization()` too. Each test binary compiles
  `tests/common` on its own, so a helper only some files use is dead code there: define that app in the files that
  need it.
- Assert the exit code **and** that nothing else was printed: `.assert_exit_code(1)` plus
  `.assert_error_output_missing("panic")`. `assert_failed()` alone passed a command whose `laravel::abort(1)` printed
  "`1` isn't an HTTP status code" after its own message.
- **`console.success(..)` and `console.error(..)` go to stderr**, as do `info`, `step` and `warn`.
  `assert_output_contains` reads stdout only, so a command that printed exactly the expected success line still fails it
  ("expected stdout to contain …", stdout empty). Assert those lines with `assert_error_output_contains`. Checked
  against laravel-rust 0.3.0 and 0.4.0.
- Run it as a script would: `app.command_args(["users:create", email, "--no-interaction"])` must create nothing;
  `expects_question(..)` covers the interactive way.
- **A package's test binary doesn't discover commands defined in the test itself.** A `#[command]` in `tests/common`
  (an app's own command calling the package's public function) is unknown until the test app registers
  `.with_commands(|commands, _| { commands.discover(env!("CARGO_CRATE_NAME")); })`.

## 5. The test database

- Each `#[laravel::test]` runs on its own database copy in a rolled-back transaction (`refresh_database()`); tests
  need a reachable Postgres at `DATABASE_URL` (or SQLite set explicitly). Give the port (`…@host:5432/…`): tests that
  put a proxy in front of the database's socket address fail with "invalid socket address" without it.
- Test databases are always **fresh**: a migration that assumes an older schema the framework now builds differently
  fails at boot of every test — good, that's the check for "safe on fresh and old databases". The old case needs a
  manual run against a copy of an existing database.
- **Ignored `.env` decides the database**: locally `.env` points to SQLite and everything is green; in a fresh
  clone or CI the starter default (Postgres on 127.0.0.1) is used and every test fails at boot. Set the connection in
  `src/testing.rs` (`.with_envs([("DB_CONNECTION", "sqlite"), ("DATABASE_URL", "sqlite::memory:")])`) or commit a
  `.env.testing` — and run the gates once in a fresh `git clone` with `--locked`. Ignored files (`.env`,
  `public/build`, `node_modules`) fake green gates.
- **"timed out waiting for a database connection" at the first test of a binary, now and then, under load:** every
  fresh slot runs `CREATE DATABASE … TEMPLATE`, which rewrites the template on disk, and on a busy disk a new connection
  waits longer than the 5 s acquire timeout. Reproduced with an I/O-throttled Postgres (4 of 10 runs), gone with the
  test Postgres on `--tmpfs /var/lib/postgresql` in CI and the local CI script (0 of 60). Don't raise the timeout.
- **Every throwaway database keeps its data in RAM**, locally and in the CI scripts, not only Postgres. Symptom: the
  same full run takes 23 minutes once and 47 the next time, while the CPU is idle. Cause: the runs wait for a busy
  disk. Rule: `--tmpfs` on the image's data directory: `/var/lib/postgresql` for PostgreSQL 18 and newer,
  `/var/lib/postgresql/data` for older images, `/var/lib/mysql` for MySQL and MariaDB. On the wrong path the image's
  own volume stays on disk and nothing says so: `docker inspect` must list no volume under `Mounts`. Give it a size
  (`:rw,size=2g`); it counts towards the container's `--memory`. It removes the outliers, it doesn't make a run on an
  idle disk faster (one package, one run each, December 2026: 1396 s in RAM, 2836 s on
  disk, 1409 s on disk for the version before).
- A package's tests bring their own driver under `[dev-dependencies]`; check which database they really use before
  writing "packages test on SQLite".
- **SQLite tests run in parallel again since laravel-rust 0.6.** Up to 0.5 `refresh_database()` handed a test's slot to
  the next one before the last connections had closed, and the new test failed while booting with `database is locked`
  (rust-framework#1223, fixed by #1456). Raise the framework, then take out what was built against it:
  `--test-threads=1` in CI and scripts, and a helper that waits for `laravel-sqlite` threads. Before you do, run the
  suite under load, with more threads than cores: 15 of 15 and 12 of 12 runs with 16 threads green in three packages. On
  0.5 and older keep `--test-threads=1` with its reason beside it; one thread makes the failure rare, not impossible. A
  `database is locked` on 0.6 or newer is no longer this: look for its cause. Before writing a framework issue, search
  `laravel/rust-framework` (not `laravel/rust`) for one that exists.
- **A read replica without a second server:** two SQLite files. Migrate and fill the first, copy it with
  `VACUUM INTO '<second>'`, change the first (revoke the token), and start the application with `DATABASE_URL` on the
  first and `DB_READ_HOSTS` on the second. What must hold at once (a revocation) is refused; counter-proof without
  `use_write_connection()` (laravel-rust 0.7).
- **A throwaway Postgres takes 100 connections**, and a large test file uses them up: tests then panic while booting.
  Run it with `-- --test-threads=4`, or start the server with `-c max_connections=300`.
- **The first database test binary after a rebuild is the one that times out under load.** Every change to the
  application's code changes the slots' fingerprint, so the first test binary that uses the database (alphabetically,
  under `cargo test`) rebuilds every slot it borrows, all its tests at once: `CREATE DATABASE`, drop everything, all
  migrations. Later binaries find the slots built. In test mode a connection is acquired with a fixed 5-second limit
  (`min(acquire_timeout, 5 s)`, not configurable), and this cold path is the only one long enough to hit it on a busy
  CI machine with a slow disk. Symptom: several tests of that one file fail at once, before their body runs, with
  `booting laravel::db::provider::DatabaseServiceProvider failed: couldn't acquire a connection to database
  \`<connection>\`: timed out waiting for a database connection`, without the hint "a transaction ... is holding it"
  (the pool had no connection yet); a rerun is green, and the same file takes several times as long as the others
  even in green runs. It is not the tests' fault: don't lower `--test-threads` or move tests around in the app; report
  it to the framework. Checked against laravel-rust 0.3.0.
- Never assume the id a sequence hands out next: rollbacks don't reset sequences, so it depends on the tests that ran
  before. When a test needs a particular or matching id, set it when creating (§1).
  On Postgres, move the sequence past such a row **forward only**:
  `SELECT setval('t_id_seq', GREATEST((SELECT MAX(id) FROM t), (SELECT last_value FROM pg_sequences WHERE
  sequencename = 't_id_seq')))`. A test transaction sees only its own rows, so `MAX(id)` alone can set the sequence
  back below ids other tests already got. A loop that creates rows until the id matches still counts on the sequence.
- **A second connection in a test app** comes from `.with_config(|config, _| { config.database.add_connection(
  "second", ConnectionConfig::new("sqlite:file:<name>?mode=memory&cache=shared")); })`. A `#[config::section]` in
  the test binary was not picked up (`database connection \`second\` isn't defined`), and a copy of the default's
  config points at the base database, which isn't migrated and may not exist (`couldn't acquire a connection`). The
  shared in-memory SQLite is a database of its own that the test creates its table in. Use it for code with
  `#[model(connection = "…")]`: `db::transaction` always takes the **default** connection, and a model query inside it
  on another connection runs outside any transaction. Assert with `db::listen` that the first statement on that
  connection is `BEGIN` or `SAVEPOINT`; counter-prove with the transaction on the default connection. Checked against
  laravel-rust 0.3.0.
- **A request canceled mid-transaction takes the test's data with it** (a framework issue, test mode only). The test
  pool keeps one physical connection with the test's transaction open. When a test drops a request while a
  `db::transaction` of its handler has a query in flight (`task::timeout(..)` around `app.post(..)`), the whole test
  transaction is rolled back and a new, empty one starts, with no error: every row the test created before is gone.
  A plain query dropped mid-flight, or a transaction dropped between two queries, does no harm; production discards
  an unclean connection. Drop at a moment the code under test signals (an `AtomicBool` set right before its slow,
  non-database step, polled with `future::poll_fn`), not after a fixed time. Symptom: a rare red run under load, such
  as `401` for a token the test just issued; count the test's rows right after the cancel, and `0` means the
  transaction is gone, not a code bug. Checked against laravel-rust 0.3.0.
- **A schema change inside a test ends the test's transaction on MySQL.** A test that drops or renames a table to
  force a database error (`drop table monitor_heartbeats`) is green on PostgreSQL and SQLite and red on MySQL with
  `SAVEPOINT laravel_savepoint_1 does not exist`: MySQL commits implicitly on DDL, so the transaction
  `#[laravel::test]` runs each test in is gone, and the application code's savepoint with it. Skip such a test on
  MySQL early, as the monitor package's own tests do, and run it on all three drivers before committing (locally
  with a throwaway `mysql:8.4`, its data on `--tmpfs`), or it turns red only on the full run:

  ```rust
  // MySQL commits the test's own transaction on a schema change; PostgreSQL and SQLite show it.
  if db::transaction(async |tx| Ok(tx.driver())).await? == db::Driver::MySql {
      return Ok(());
  }
  ```
  Checked against laravel-rust 0.3.0.
- **On MySQL and MariaDB, fail a write without DDL.** Skipping MySQL (above) leaves the driver that commits on DDL
  untested. To make a table refuse writes there, shadow it on the test's own connection:
  `CREATE TEMPORARY TABLE <name> (id BIGINT)` causes no implicit commit, and inserts with the real columns fail; on
  Postgres and SQLite drop the table as before. Keep it in one helper (`tests/failing_log/mod.rs`) and run the
  counter-proof on MySQL too (laravel-rust 0.4.0, MySQL 8.4, MariaDB 11.8). The MySQL general log
  (`SET GLOBAL general_log = 1`) shows the test's `BEGIN` and, after a DDL, a bare `SAVEPOINT` on an autocommit
  connection.
- **After an expected database error, prove the connection still writes.** On Postgres an error aborts the
  transaction it happens in (`current transaction is aborted`), and every later statement in it fails for that reason.
  Since laravel-rust 0.4.0 the test connection gets a savepoint of its own at every checkout on Postgres
  (laravel-rust-database `src/db/pools.rs`, `pg_checkout_savepoint`), so a refused write issued as its own query
  doesn't poison the next one. The trap stays for several statements on one checkout: inside one `db::transaction`, a
  held connection, or code that runs both attempts in one closure. A test that checks a CHECK constraint (or any refused
  write) twice there is green without checking anything. Wrap each forbidden write in `db::transaction(async |_| …)
  .await` (a savepoint, only it rolls back), then read the row with a plain query and assert it is unchanged.
  Counter-proof: the CHECK taken out of the migration turns the test red. Green on Postgres, MySQL 8.4, MariaDB 11.8
  and SQLite (laravel-rust 0.4.0).
- **A test meant for one driver is skipped with a word, never silently green.** A test that returns `Ok(())` early on
  SQLite (no database of its own, no trigger that aborts like a deadlock) counts as passed and hides that nothing was
  checked. Print the reason (one line on stderr, `skipped on SQLite: …`) so the run shows what it didn't check, and
  let the CI script's summary count the skipped cases.

## 6. Concurrency

- Throttles and "only once" logic: fire requests in parallel (`futures::future::join_all`) — a sequential loop never
  shows the check/hit race.
- **"At most n per owner" checked by `count()` and then `create!` races the same way.** Two `issue()` calls joined
  with `tokio::join!` at n − 1 both count n − 1 and both insert: n + 1. Decide per limit: a soft hygiene limit may
  stay (say "soft" in its docs); a hard one counts and inserts in one `db::transaction` under
  `pg_advisory_xact_lock(hash(owner_type, owner_id))` or `SELECT … FOR UPDATE` on the owner's row. Test with a
  parallel join and assert the count, not only that one call was refused.
- **An advisory lock (`pg_advisory_xact_lock`) is tested through `pg_locks`, not through timing.** A per-owner limit
  that counts and inserts under `SELECT pg_advisory_xact_lock(hashtextextended({key}, 0))` has no row to lock while
  the owner has nothing yet, so `FOR UPDATE` wouldn't hold there. Test it in two parts: record the SQL with
  `db::listen` and assert the whole sequence equal (the start of the transaction, the lock statement, the count, the
  insert, its end — `begin`/`commit` in a package's own test, a savepoint inside an app test since 0.3); then issue
  for two owners of different kinds with the **same id** and once more for the first, and count the
  advisory locks this backend holds: `SELECT COUNT(*) FROM pg_locks WHERE locktype = 'advisory' AND pid =
  pg_backend_pid()` must be 2. The test runs inside a transaction of its own, so the transaction-scoped locks are
  still held when it asks. Counter-proofs: no lock (sequence red), one global key (count 1), a key without the kind
  (count 1). Prove the waiting once with two `psql` sessions (the second `pg_advisory_xact_lock` on the same key
  returns only after the first commits; another key returns at once).
- **A lock protects only a read whose snapshot is taken after it — on Postgres that means READ COMMITTED.** Under
  `REPEATABLE READ` the transaction's snapshot is taken at its first statement, and that is the
  `SELECT pg_advisory_xact_lock(…)` itself: the snapshot predates the wait, so the following `count` misses what the
  previous holder of the lock inserted and committed. Measured live with a limit of 20 and 50 or 200 issuing at once:
  20 under READ COMMITTED, **29** under REPEATABLE READ (`ALTER DATABASE … SET default_transaction_isolation`), and
  under SERIALIZABLE the limit held but the losers got `500` after `transaction_with_attempts(3, …)` ran out. Laravel
  Rust has no isolation setting, so it takes a changed database, role or URL; say "on PostgreSQL with its default
  isolation level, READ COMMITTED" in the docs. `SET TRANSACTION ISOLATION LEVEL READ COMMITTED` before the lock only
  works in the outermost transaction, not as a savepoint inside the application's own. Measure such a limit live in a
  throwaway stack under every isolation level the docs don't rule out (a barrier, then count the rows), with a
  counter-proof without the lock. For comparison: MySQL 8.4 with `lock_for_update().count()` held under REPEATABLE
  READ and READ COMMITTED (the row locks on the owner's existing rows already serialize), SQLite held with a few `500`
  from its busy timeout.
- **Read nothing in a transaction before its lock — on MySQL, MariaDB and SQLite either.** InnoDB's REPEATABLE READ
  (the default; the framework sends a plain `BEGIN`) takes the transaction's snapshot at its first non-locking
  `SELECT`, and SQLite opens its read there. A change that first reads which parent a row belongs to
  (`select conversation_id from messages where id = ?`) and only then locks the parent waits for the lock with an
  old snapshot: every following plain `SELECT` sees the state before the change it waited for. Symptoms, with three
  changes queued behind a deletion: on MySQL reactions and pins written onto the deleted row and counters drifting
  silently (or a CHECK constraint `500`), on MariaDB `Record has changed since last read` (1020) after all attempts, on
  SQLite `database is locked`; Postgres (READ COMMITTED, a snapshot per statement) stays green. Read such a key
  **before** the transaction when it can't change (a message never moves to another conversation), so the lock is the
  transaction's first statement, and make the `db::listen` order test demand exactly that, with no exception for "a
  read of the key". Test it on a database of its own: one transaction holds the parent's row for 800 ms, the changes
  start 150 ms apart behind it; assert invariants, not an order, because SQLite hands its lock to whichever waiter
  tries first. Checked against laravel-rust 0.3.0.
- **On SQLite a race test's order flips with laravel-rust 0.4.** 0.4 starts every transaction on a writable SQLite
  connection with `BEGIN IMMEDIATE`: a transaction that holds "a row" in the test holds the whole database from its
  first statement. A request that on Postgres, MySQL and MariaDB checks first and waits only at its write (a sign-in
  that checks the old password, then waits for the account row while the password changes) waits on SQLite at its
  first write of any kind (a throttle counted in the database) and checks afterwards: it sees the new state and is
  refused. Symptom: a race test that was green on SQLite under 0.3 expects `204` and gets `422`, on SQLite only. Expect
  the outcome per driver (`db::default_connection()?.driver() == db::Driver::Sqlite`) and assert the invariant the
  test is about on every database, not a proxy for it (a stored digest that differs, where the real property is that
  an old key never pairs with the new digest). Checked against laravel-rust 0.4.0.
- **A concurrency test sees a read before the lock only if something is read there.** An account whose `may()`
  answers from the loaded model reads nothing before the change's lock, so a test with it stays green on code that
  asks for the rights first. In an application `may()` reads roles from the database, and that read is exactly what
  fixes the snapshot. Give concurrency tests an account whose `may()` reads its rights from the database on every call
  (a test user with a marker name is enough), and counter-prove on the old code: red on MariaDB (1020) and MySQL (a
  stale value written), green after the fix.
- **A locking read doesn't fix the snapshot; the first plain read does.** On MariaDB 11.8 (`innodb_snapshot_isolation`
  on by default), a transaction that has only run `SELECT … FOR UPDATE` on row A, waits for row B and then locks it
  gets B's new version, no 1020. So locking several rows one after another as the first statements is safe. Lock them
  in one fixed order (sorted keys): the `db::listen` order test checks that locks come first, not in which order, so a
  missing sort stays green there. Add a concurrency case with the same pair in opposite directions (merge A into B
  while B is merged into A): without the sort, MySQL and MariaDB deadlock in about one call in six.
- **Inside an outer transaction, `transaction_with_attempts` runs once.** A package function that retries on
  1020/1213/1205 in its own transaction gets one attempt when the caller already opened one, as an MCP server does
  around a tool: the deadlock or 1020 that the route retries away becomes a `500` there. Locking the records a change
  names first is not enough then. Rows of *other* records that the change writes after its first plain read can still
  have changed in between, for example:
  - pivot rows it moves to another owner;
  - positions it shifts;
  - rows a foreign key cascade deletes.

  Test such cross-record pairs through the tool, not only through the route (merge a person while someone is placed at
  her organization: 40 of 80 calls failed on MariaDB through MCP, 0 through the route). Either lock those rows before
  the first read, or have the outer transaction retry. Add attempts where the outermost transaction starts (a handler,
  a console command). laravel-rust-mcp-access already runs each tool call in a transaction of its own and repeats the
  whole call on a conflict, so attempts inside a tool change nothing.
- **Rows found only after the first locks: take them with `.skip_locked()`, not by waiting.** A change that locks
  the records it names, then reads again which further rows it needs (the organizations a person's places moved to in
  between), closes a circle when it waits for them: the change holding such a row typically waits for a record the
  first one already holds (MySQL and MariaDB also take a shared lock on a parent row when a child's foreign key
  changes). `.no_wait()` fails the statement, and on PostgreSQL that aborts the whole transaction (`25P02`), so a
  next round would need a savepoint and an error code per driver. `.skip_locked().pluck(id)` returns what it got:
  count the rest as not locked, read again for a fixed number of rounds, then answer a conflict (`409`) to be made
  again. Test it deterministically: a holder keeps the first row, the change starts, the row moves, a second
  transaction locks the new target and then waits for the person; assert the change's `409` within seconds and that
  the second transaction gets the person. Counter-proofs: waiting instead of skipping (deadlock on MySQL/MariaDB,
  `504`), skipped rows counted as locked. Checked against laravel-rust 0.3.0.
- **An error raised before a tool's own error mapping reaches the MCP client as "Something went wrong".** A tool
  that locks first and maps its domain conflicts (a stale version) to field errors only in the step that does the
  change misses the conflict the lock itself raises: mcp-access 0.9.1 answers a raw `409` with the generic failure,
  reports it as a server error and audits it as failed. Hold such an error from the early step, check the rights
  (rights before input stays), then map it like the change's own (`errors.version`). Test the conflict through the
  tool and assert the field error; a test that calls the package function directly sees the right `409` and stays
  green. Counter-proof: return the early error unmapped.
- **A pool that gives up first is testable.** Code that reads on a second connection outside its transaction
  (`connection.outside_transaction()`) and treats "no connection" as "nothing read" must also treat the pool's own
  `DatabaseError::PoolTimedOut` that way, not only its own `task::timeout`.
  Test app: `on_the_database().with_envs([("DB_MAX_CONNECTIONS", "2")]).with_config(|config, _| { ... })` that
  shortens `acquire_timeout` on every connection (to half a second, below the change's own limit), after adding a
  copy of the default connection under another name (`database.add_connection("patient", default.clone())`) with the
  usual wait. The pool counts opening a connection against `acquire_timeout` and abandons the opening at the
  deadline, so on a loaded CI machine a brief pool fails the test's setup before it starts (`couldn't acquire a
  connection` at `migrate:fresh`), and retrying alone doesn't help. Set the database up on the patient connection
  (`migrate:fresh --force --database patient`), open both connections of the brief pool before the measured part
  (begin two transactions at once, retry on `DatabaseError::PoolTimedOut`, roll back; opened, they stay in the pool),
  and keep the brief wait only as short as the test needs. A test transaction holds one connection with a read, the
  change holds the other. Counter-proof: `PoolTimedOut` propagated (`couldn't acquire a connection` after the brief
  wait). On a freshly started MySQL container wait with a real query against the database, not `mysqladmin ping`:
  the image restarts the server once after its setup, and connections opened in that window wait for the full
  `acquire_timeout`. Checked against laravel-rust 0.3.0.
- **Seeing which error a `500` was.** MariaDB has no `performance_schema.events_errors_summary_global_by_error`; load
  `INSTALL SONAME 'sql_errlog'` in the throwaway container and read `sql_errors.log` (1020 per table, 1213, 1205).
  MySQL 8.4 counts them in that `performance_schema` table. Prove that no outer test transaction is involved with
  Postgres' statement log (`log_line_prefix='%p '`): two backend pids, and a real `BEGIN` before the lock.
  Checked against laravel-rust 0.3.0.
- **A retry test on SQLite never retries.** Contention there means waiting for the busy timeout, not failing, so a
  test that should prove side work (taking a rate-limit budget) happens once per retried transaction stays green
  under a mutation that takes it on every attempt. Measure first that a retry happens at all (duration, counter-proof).
  To retry after a given step, provoke a real deadlock on Postgres in an order that puts that step before the cycle:
  the test's transaction locks row B, the request locks A and waits for B, and once `pg_stat_activity` shows the wait
  the test locks A; Postgres cancels the request (`40P01`, contention), which retries. Skip the test on other drivers
  (`db::default_connection()?.driver() != db::Driver::Postgres`). Checked against laravel-rust 0.3.0.
- **A wait helper that fails must still let the others go.** When a holder waits in its transaction for "n
  statements wait" and the next request starts only on a signal the holder sets afterwards, a failed wait ends the
  holder with an error, the signal never comes, and `join!` hangs instead of failing. Set those signals after the
  holder, whether it returned `Ok` or `Err`.
- **`db::listen` reports a statement when it ends,** so one that waits for a lock is invisible there. Evidence of
  waiting is `pg_locks`/`pg_stat_activity` or the processlist, or with a try-lock poll the number of attempts (≥ 2:
  the first may come before the lock).
- **Where an action branches on the fields sent** (roles only, permissions only, both through one call), the
  lock-order test covers every branch that grants something, the one with both fields included.
- **Two calls that must hold each other up:** a fixed pause between their updates doesn't make them meet (20 to 25
  of 30 expected runs, test still green). Let each note its first row as held and wait, bounded, until the other holds
  one, then assert the run count (exactly one retry per pair); on SQLite, which locks the database at the first write,
  skip the wait and expect no retry. Counter-proof: without the wait the count falls short on every row-locking driver.
- **Wait for evidence that the other side waits, never for a fixed time.** Symptom: a race test holds a row lock in
  a second connection, starts the request, sleeps a fixed time (500 ms), then commits. Under load the request reaches
  the lock only after the commit: the test stays green without proving the lock (toothless), or a sleep "until the
  worker ended" is too short and the test turns red. Cause: a fixed sleep guesses the order. `db::listen` can't prove
  the wait either: its callback runs after each *successful* statement, so only after the lock was granted. Rule:
  from a third connection **outside any transaction** poll for a waiter, bounded (10 s), then commit the holder, and
  assert that the wait was seen; commit even when it wasn't, so the request can't hang:

  ```rust
  let watcher = common::server(db).await; // a connection of its own, no transaction
  let mut waited = false;
  for _ in 0..1000 {
      let waiting = watcher
          .query(AssertSqlSafe(
              "SELECT count(*) FROM pg_stat_activity \
               WHERE datname = current_database() AND wait_event_type = 'Lock'",
          ))
          .scalar::<i64>()
          .await?;
      if waiting > 0 {
          waited = true;
          break;
      }
      tokio::time::sleep(Duration::from_millis(10)).await;
  }
  holder.commit().await?; // also when nothing waited, so the request ends
  assert!(waited, "the request never waited for the row lock");
  ```

  A holder run through `psql` with its output in a pipe can't announce itself: `psql` keeps "HELD" in its buffer until
  it ends, so a script that waits for the word hangs or goes on too late. Ask `pg_stat_activity` instead.

  Wait for exactly what the test needs and assert that it came. A loop "until both requests wait" that ends after its
  time limit without an assertion passes when only one ever waited: measured in about half the runs of a settings
  race, 5 s lost each time and the comment claiming more than the run showed.

  Inside one transaction Postgres answers every read of `pg_stat_activity` from the snapshot taken at the first one,
  until the transaction ends: a holder that polls it itself never sees the waiter and runs into its own time limit,
  although a second `psql` shows the request waiting. A holder that has to poll reads
  `SELECT COUNT(*) FROM pg_locks WHERE NOT granted` (live, no snapshot) or runs `SELECT pg_stat_clear_snapshot()`
  before each poll. For a process (a worker, a child), let it note its end (a marker file written after the child
  exits) and wait for that, bounded. Measure a time window from a time the system recorded (the start's second written
  into the marker), not from `Timestamp::now()` at assertion time. Counter-proofs: without `lock_for_update` the test
  turns red; with the guard removed and the competing request made 400 ms slower it must turn red too (a sleep-only
  test stays green there, because the two never met). Checked against laravel-rust-database 0.4.0 on PostgreSQL
  (`pg_locks` against laravel-rust 0.3.0 on PostgreSQL 18).
  On MySQL and MariaDB a prepared statement waiting for a row lock is missing from `innodb_trx`/`innodb_lock_waits`
  (on MariaDB 11.8 from every lock table). Count waiters in `information_schema.processlist WHERE db = database() AND
  id <> connection_id() AND command IN ('Query', 'Execute') AND time >= 1`. Besides the end state, a race test asserts
  the events too: `first_or_create` swallows the unique conflict, so the end state is right even without the lock,
  while the second "created" event shows the race (laravel-rust 0.3.0, MySQL 8.4, MariaDB 11.8).
- **Database races are not races inside `#[laravel::test]`.** All queries of a test go over **one** database
  connection: two `db::transaction`s in `task::map(…, 2, …)` get the same `pg_backend_pid` and take twice as long as
  one (measured: 1.0 s for two `pg_sleep(0.5)`). A "two saves at once" test therefore runs them one after the other
  and stays green with the row lock removed. Name such tests honestly (`…_one_after_the_other_…`) and test the
  mechanism instead of the outcome:
  - Record the SQL with `db::listen` (§3) and require, in order and without the transaction's end in between: its
    start → the lock statement → the first write. Since 0.3 the app's transaction inside the test is a savepoint
    (symptom of a test written for 0.2: it finds no `begin` and fails), so find either shape:

    ```rust
    /// Where the app's transaction starts, and the statement that ends it.
    pub fn app_transaction(statements: &[String]) -> Option<(usize, String)> {
        statements.iter().enumerate().find_map(|(at, statement)| {
            if statement == "begin" {
                return Some((at, "commit".to_owned()));
            }
            statement
                .strip_prefix("savepoint ")
                .map(|savepoint| (at, format!("release savepoint {savepoint}")))
        })
    }
    ```

    Compare lowercased and match the lock statement at **both ends**: its exact start
    (`select "id" from "users" where …`) and that it **ends with** `for update` after `order by "id"`. A mere
    "contains `for update`" also accepts `… for update skip locked` (a second save skips the locked rows, counts an
    empty list and goes through — the very race the lock prevents) and `… for update nowait` (a 500 under load).
  - Counter-proofs: without `lock_for_update`, without `order_by`, with `.skip_locked()`, with `.no_wait()`, and with
    the check moved before the transaction — each must turn a test red.
  - **"Lock before read" is not "read under the lock".** A test that only checks the lock statement's position before
    the read stays green when the lock runs outside any transaction: in autocommit, `FOR UPDATE` is released as soon
    as the statement ends, and the race is back. Anchor at the protected read instead: take the first read, search
    **backwards** for the last transaction start, require the lock statement (exact start, ending in `for update`
    except on SQLite) between the two, and no end of that transaction before the write. Searching forwards from the
    first `begin` is fooled by a nested savepoint that locks the row again after the read. Counter-proof: the lock
    and the read kept, the `db::transaction` around them removed — red. (Checked against 0.3.0.)
  - **Fields of the loaded model that a change reports (a name in an event) go stale too.** Read them in the lock
    statement itself (`pluck` the column instead of the key, under `for update`) so the event tells the state the
    change actually saw; test with a copy loaded before a rename.
  - Prove the waiting once by hand with two real sessions (two `psql` processes against a throwaway Postgres): the
    second `SELECT … ORDER BY id FOR UPDATE` waits, then re-checks the rows and no longer sees the one the first
    transaction changed.
  - Also assert the loser's answer (422 with the field error, never 500), not only the database count.
  - **The row can be gone after the wait.** A `FOR UPDATE` that waited for a concurrent `DELETE` returns no row;
    code that ignores the `pluck` result goes on with the deleted record (a foreign key error and a 500, or a
    second delete that reports success). Make the lock abort (`.first().or_abort(404)?`). One connection can't
    wait, so test the end state deterministically: delete the row in a hook the code under test calls after
    loading the record and before locking (an app-provided trait such as a password check, configured only for
    that test), assert 404 and no orphan rows, and counter-proof without `or_abort`.
  - **A shared lock on several rows says nothing about the ones that are gone.** `SELECT … WHERE id IN (…) FOR
    SHARE` before giving roles waits for a concurrent `DELETE`, then simply returns fewer rows. Code that doesn't
    compare them with the ids it wanted goes on to insert the pivot row: a foreign key error and a `500`
    (`user_roles_role_id_foreign`) instead of a field error. Compare the held ids with the wanted ones and answer
    `422`. When you replace your own lock with a package's, compare what each **checks**, not only what each locks
    (permissions 0.2.2's `hold_for_giving` locked like the app's own but had no count check). Reproduce it live in a
    throwaway stack: `psql -c "BEGIN; DELETE FROM roles WHERE id=$ID; SELECT pg_sleep(3); COMMIT;" &`, and within
    the 3 s send the HTTP request that gives the role; assert the status and that nothing was left behind.
- **A real deadlock needs an app without `refresh_database()`.** Build the test app without it, on a throwaway
  database of its own, never on the test slots: slots are reused, and rows committed on separate connections stay
  for the next test. Create it from an app at `DATABASE_URL` (`DROP DATABASE IF EXISTS` + `CREATE DATABASE`, a name
  unique per run **and per test**, see the next point), point a second app
  at it with `.with_env("DATABASE_URL", …)`, collect the results, drop the database, and only then assert: there is no
  async `Drop`, so an assert before the drop leaves the database behind. Migrate it in the test (`app.command("migrate:fresh --force").await.assert_successful()`) and
  commit the rows. Futures joined with `tokio::join!` in the test body then get pool connections of their own and
  really wait for each other. A scenario that deadlocks every time on MySQL 8.4 and MariaDB 11.8, because InnoDB locks
  rows as it reads them, in the order of the index the condition uses, before it sorts:
  - 5000 rows with `score = 10_000 - id` and an index on `score`.
  - A holder locks id 950 and sleeps 1.5 s.
  - After 0.3 s a change by `score BETWEEN 9000 AND 9100` starts (index order: ids 1000 down to 900).
  - After 0.6 s a change by `id BETWEEN 940 AND 1010` starts (key order).
  - Both stop at 950. When the holder commits, each waits for the other.

  `ORDER BY id … FOR UPDATE` doesn't prevent that there; on Postgres it does, because Postgres sorts and then locks.
  Run such a change in `transaction_with_attempts(3, …)` and counter-prove with one attempt: MySQL and MariaDB fail
  with `Deadlock found when trying to get lock`, Postgres stays green. Keep it as a probe against throwaway
  databases, not in the suite: it depends on timing and needs a database of its own. Checked against laravel-rust
  0.3.0. Without timing: let the opposing transaction write many rows first, so the database doesn't pick it as the
  victim; it holds the secondary index with `shared_lock()`, polls `information_schema.innodb_trx` until the request
  waits, then reaches for the request's row. Run it at least 40 times without the protection: gap locks turned it green
  3 of 40 times, until another row in between separated the gaps (laravel-rust 0.7.0).
- **The process id alone doesn't make a database name unique.** All tests of a file run as threads of one process. Two
  tests with the same prefix (`races_<pid>`) dropped each other's database: red only when both overlap, so the full run
  failed, 15 rounds afterwards were green, and it looked like load (`503` after 30 s). Started together, just those two,
  they failed 12 of 12 times. Build the name from the test's own name plus the process id, and a folder likewise per
  run. After each new test look for doubles:
  `grep -rhoE 'on_own_database\("[a-z_]+"' tests | sort | uniq -d` prints nothing. Counter-proof: give two tests one
  name and start only them. For the same reason no `static Notify` (or any static signal) in a test file: one test
  wakes another. Give each app its own through `app.instance(..)`.
- **An ignored test without `refresh_database()` empties the contributor's database.** Such a test runs on the
  database `DATABASE_URL` names itself, not on a copy, and typically starts with `migrate:fresh --force`. `#[ignore]`
  is no guard: `cargo test -- --include-ignored` is a common habit, and the README tells contributors to point
  `DATABASE_URL` at any database because the normal tests only copy it. Make the test refuse to run unless a variable
  names **the same database** as `DATABASE_URL`, before it touches the database; a flag like `=1` is too easy to
  leave set in a shell:

  ```rust
  pub fn given_a_database_of_its_own() {
      let given = std::env::var("MYCRATE_CONCURRENCY").ok();
      assert!(
          given.is_some() && given == std::env::var("DATABASE_URL").ok(),
          "empties the database of DATABASE_URL: runs only when MYCRATE_CONCURRENCY names the same database"
      );
  }
  ```

  Counter-proof: an SQLite file with a table of its own, `--include-ignored` without the variable and with `=1`; the
  test fails and the foreign table and its rows stay. Checked against laravel-rust 0.3.0.
- **Ignored concurrency tests run in every CI run, on every database.** Left to a script run by hand they don't run,
  and a lock bug that only MySQL, MariaDB or SQLite show stays invisible while CI is green (the read-before-lock bug
  above passed a full green CI on all four drivers). Give each database server in CI a second database
  (`create database concurrency`; for SQLite a file of its own) and run
  `MYCRATE_CONCURRENCY=$url DATABASE_URL=$url cargo test --test <suite> -- --ignored --test-threads=1` after that
  driver's normal tests, in the CI workflow and in the script that mirrors it. Keep timing-dependent probes (a forced
  deadlock) out; tests that assert invariants belong in.
- **A real lock race needs a database of its own.** A `#[laravel::test]` has one pinned connection, so two
  requests "at once" take turns and can never hold a lock against each other: a deadlock or a lost write never shows.
  Give the race test its own migrated database (the starter's `app::testing::on_own_database(name)`, dropped at the
  end), where each request gets its own connection. Force the order with a lock the test holds itself in a
  transaction (`FOR UPDATE` on a child row, or `LOCK TABLE … IN SHARE ROW EXCLUSIVE MODE` on the log table) and
  release it only when `pg_stat_activity` (after `pg_stat_clear_snapshot()`) shows the other side waiting; no `sleep`,
  a bounded wait (5 s) that fails instead of turning green. The counter-proof must turn red at the assertion, not at the
  time limit: release also when the second side finished without waiting. Before writing "no cycle", write down the
  lock order of every pair of write paths and run the critical pairs this way (starter `tests/service_account_races.rs`,
  Postgres 17: client removal against the holder's deletion was a real `deadlock detected`).
- **A crowd of HTTP requests in a test queues on that one connection, and the end of the queue runs into the
  handler timeout.** Every request of the crowd waits for the queries of the ones before it, and the route's default
  `Timeout` of 30 s counts that wait. Symptom: a crowd test (200 failed tokens at once, 6 queries each) green locally
  in 8 s, red on a CI runner with `503` among the statuses, the run itself taking just over 30 s; one CPU core instead
  of eight changes nothing, a few more test binaries against the same Postgres make it fail. Size the crowd by the limit
  under test, not by the production default: give the test app a lower limit (`max_lookups_at_once(40)` instead of
  100) and send about twice as many. Don't accept `503` in the assertion and don't raise the timeout; both hide a real
  error. Counter-proof under load: several copies of the test binary at once against a throwaway Postgres.
- **A window between two transactions of one operation is hit every time by a listener, not by chance.** Two calls
  joined with `tokio::join!` in `#[laravel::test]` run on one connection, one after the other: a test of "what is sent
  while the account is erased doesn't stay" stayed green over 80 rounds against the wrong order (the messages erased
  before the sender was taken out). An event dispatched inside the first transaction runs its listener after that
  transaction commits and before the operation goes on (also under `refresh_database()`, where the app's transaction
  is a savepoint). Let the test app listen to it (`configure().with_events(|events, _| events.listen(async |event:
  Event<…>| …))`), do the competing call in the listener, keep its result in a `static Mutex<Vec<…>>`, and assert it
  (`[Some(404)]`). Counter-proof with the wrong order: red on the first run. No sleep, no test hook in the code.
  Checked against laravel-rust 0.3.0.
- **A probe on a real database rarely hits the window between an application's read and the lock meant to come
  before it.** Moving an application callback (who may open, who takes part) under a lock was probed with an HTTP
  opening joined with a membership change and its sync, 100 rounds each on PostgreSQL, MySQL, MariaDB and SQLite:
  green with the lock, and just as green with the lock removed. The window is a few statements wide. The evidence that
  the lock comes first is a `db::listen` order test (the lock statement's position before the first statement on the
  application's table), counter-proved by removing the lock; the probe only shows that nothing deadlocks or fails.
  Report it that way instead of counting the probe as proof. Checked against laravel-rust 0.3.0.
- **A retried transaction is tested by aborting it once, mid-closure.** A helper that runs a closure again on 40001,
  1213 or 1020 has a second path that load tests rarely reach and that is where a value the request remembered
  breaks it (`laravel-rust-backend` §3.3). Make the database abort the closure once, after its first write, like a
  deadlock would:

  ```sql
  -- Postgres: a sequence counts, and no rollback takes it back
  CREATE SEQUENCE abort_once;
  CREATE FUNCTION abort_once() RETURNS trigger LANGUAGE plpgsql AS $$
  BEGIN
      IF nextval('abort_once') = 1 THEN
          RAISE EXCEPTION 'forced abort' USING ERRCODE = 'serialization_failure';
      END IF;
      RETURN NEW;
  END $$;
  CREATE TRIGGER abort_once BEFORE INSERT ON security_log FOR EACH ROW EXECUTE FUNCTION abort_once();

  -- MySQL/MariaDB: a MyISAM counter, which no rollback resets
  CREATE TABLE abort_count (n INT NOT NULL) ENGINE = MyISAM;
  INSERT INTO abort_count VALUES (0);
  CREATE TRIGGER abort_once BEFORE INSERT ON security_log FOR EACH ROW BEGIN
      UPDATE abort_count SET n = n + 1;
      IF (SELECT n FROM abort_count) = 1 THEN
          SIGNAL SQLSTATE '40001' SET MYSQL_ERRNO = 1213, MESSAGE_TEXT = 'forced abort';
      END IF;
  END
  ```

  A trigger that also runs on `DELETE` ends with `RETURN COALESCE(NEW, OLD)`: `NEW` is null there, and `RETURN NEW`
  silently drops the deletion.

  Assert all or nothing (the change with its log entry, or neither) and that the abort really came (the counter is
  2). On MySQL/MariaDB `CREATE TRIGGER` is DDL: run it on a database of its own ("A real deadlock needs an app
  without `refresh_database()`"). SQLite has no such abort; skip it there with a word. Counter-proof: with the old
  closure, which read `feature::value`, the test is red on all three servers
  (laravel-rust 0.4.0, laravel-rust-authentication 0.17.2).
- **A concurrency probe counts against the old code on the same database.** A green run of a new lock says nothing
  until the old code went red in the same setup: same server, same data directory, same load, same probe. Count every
  answer that isn't a success, not only deadlocks (`1213`, `1205`, `1020`, duplicate key, `409`, `500`), by kind and
  status and for every request, those the change doesn't touch too (one probe counted only the saves and missed the
  `500`s of requests that changed nothing). Use **different** holders as well as one: two first inserts for different
  keys meet in the index gap, one key doesn't. Give each run its own log file, so a later run can't overwrite the
  evidence.
- **A lock order is proven by what the waiter doesn't hold, not by waiting for a deadlock.** Which side loses is the
  database's choice, and a side that runs its transaction again stays green. Hold the rows in the test until the other
  side waits (processlist), then show with `SELECT … FOR UPDATE NOWAIT` that it holds nothing that is needed next. Count
  deadlocks over many pairs from the server, before and after:
  `SELECT count FROM information_schema.INNODB_METRICS WHERE name = 'lock_deadlocks'`. "0 errors" may only mean that
  the other side tried again.
- **A test proves an order only on the databases where it goes red.** MySQL and MariaDB check a foreign key before they
  take the row of an upsert, but not before that of a plain update, so a test of "log entry before count" with an upsert
  is green there in both orders. Swap the order on every database the test names.
- **A rule checked before the transaction and again under the lock needs a test for the second check.** Ordinary tests
  reach only the first: with the check under the lock taken out, four suites stayed green. For each rule let the other
  side hold the row, change what the rule is about, and commit once the request waits; the request must then be refused,
  and the row be as before:

  ```rust
  let race = Race::with_second_side(0);
  let promotion = format!("SELECT id FROM users WHERE id = {id} FOR UPDATE; \
                           UPDATE users SET is_super_admin = true WHERE id = {id}", id = ada.id);
  let held = hold_until(&promotion, &race); // commits once the other side waits
  let calling = async {
      race.holding.wait().await?;
      let change = json!({ "user": ada.id, "is_active": false });
      Ok::<_, laravel::Error>(mcp_call(own, &token, "users_update", change).await)
  };
  let (held, answer) = laravel::task::join!(held, calling);
  ```
  Counter-proof: take out **only** the second check, one rule at a time.
  When the other side changes roles or permissions, let it call the package (`assign_role`, `give_permission`) in its
  held transaction. The package locks the holder first; a plain `INSERT INTO user_roles` doesn't, so the request never
  waits there and the test proves nothing (laravel-rust-permissions 0.14).
- **One connection makes two requests take turns** (`DB_MAX_CONNECTIONS=1`, a database of its own). That hits a window
  between a commit and the next query every time, on every database.
- **Stage a race between a list and a lock without sleeping.** A job reads a list, then locks each row. Register a
  listener on the event the first item dispatches and delete the other items there: the job then meets a row that is
  gone, in one task, every time and on every database.
- **A write that must happen once is tested with a lost answer.** Since laravel-rust 0.5 a statement outside a
  transaction runs again after the connection drops (`laravel-rust-backend` §3.3). Put a small TCP proxy between the app
  and PostgreSQL that lets the statement through and cuts the connection before its answer, then count the rows. Aim it
  at the table in question: "the first `INSERT`" hit another table as soon as the order changed. Counter-proof: without
  the transaction the row stands there twice.
- **In tests every job goes to the default queue connection.** `MAIL_QUEUE_CONNECTION` has no effect there. To let a
  queued mail fail, set `QUEUE_CONNECTION=database` and `DB_QUEUE_TABLE` to a table that doesn't exist.
- **Load tests around sessions run with `SESSION_DRIVER=database`.** The test default `memory` leaves out exactly the
  writes that deadlock: ending other sessions, `destroy_others`, the session row of every request. A load test of
  "switch the second factor on" missed the deadlock in memory; with the database driver the old code failed 32 of
  60 times on MySQL (laravel-rust 0.4.0, MySQL 8.4, MariaDB 11.8). Assert that statements on `sessions` ran at all:
  with none, the test proves nothing about them.
- A green Rust race test outside the database (memory cache, throttles) is weak evidence too: the test app may run the
  second request after the first finished. Measure with `Instant` that both really read first.
- Unique index + parallel inserts: assert the loser gets a field error, not a 500.

## 7. Tracing in tests

A `tracing::subscriber::set_default` subscriber sees only its own thread. sqlx-sqlite, `spawn_blocking` and foreign
runtimes finish spans on worker threads: parent spans never close, events go missing. Tests that rely on span close
or cross-thread events need their own test file with a global subscriber (`OnceLock` + `set_global_default`) and a
multi-thread runtime. Check under a global subscriber before reporting "span never closes" upstream.
- **Reading what a test logged on its own thread:** `#[laravel::test]` runs on a current-thread runtime, so
  `tracing::subscriber::set_default` with `tracing_subscriber::fmt().with_writer(..)` into an
  `Arc<Mutex<Vec<u8>>>` sees everything the request logs there. `tracing-subscriber` already comes with the
  framework; add it as a dev-dependency with the features `fmt` and `std`.
- **A `set_default` capture misses what a parallel test reached first.** Symptom: a log assertion fails now and then
  on CI (more on slower jobs), the captured text holds the test's other lines but not one span or event, and it is
  always green alone. Cause (tracing-core 0.1.36): while at most one dispatcher is registered, a callsite asks only the
  default of the thread that reaches it first and caches that answer for every thread. A test thread without a capture
  answers "never", so the shared callsite (the HTTP client's span, `laravel::db`, a `warn!` in the package) stays off
  for the capture too. Not a thread hop: the test runtime is current-thread. Rule: install once (`std::sync::Once`) a
  global subscriber that enables nothing but returns `Interest::sometimes()` from `register_callsite`, then
  `set_default` the capture; every thread decides for itself again. Prove it with a test whose own `info!` is reached
  first on a spawned thread: red without the global, green with it. Run that proof in a process of its own (the test
  binary started again for that one test): beside other tests that set their own subscribers, each new dispatcher
  rebuilds the interest, and the proof stays green in the full run without the fix (tracing-core 0.1.37,
  laravel-rust 0.4.0). Assertions that something is *absent* from such a capture pass vacuously under this trap; keep
  a positive anchor in the same capture.
- **A secret in an outgoing URL stays out of the logs only with `.redact_url()`, and only a span capture proves it.**
  The HTTP client names the URL in its span (`url`, `url.full`) and in a debug line after the response. Under
  `client::fake()` the debug line isn't written, and `fmt()` prints a span's fields only with an event inside it, so a
  test that reads only events passes with the URL in full. Capture span creation:
  `fmt().with_span_events(tracing_subscriber::fmt::format::FmtSpan::NEW)`, then assert that the host is in the text
  and the secret part of the path isn't; the first assertion keeps an empty log from passing. A fake builds no
  transport either, so `configure_transport` (a redirect policy) can't be tested this way; say so instead of claiming
  it (laravel-rust 0.3.0).
- **A blocking wait in a write is often a test's barrier.** Removing it (a store that made a job wait until its trace
  was on disk) turns tests red that read the files straight away. Give them an explicit barrier through the read API,
  which flushes or polls with a deadline, instead of keeping the wait in production code.
- **Regression test for a self-deadlock in a layer:** run it in its own process with a global subscriber (it has no
  reentrancy guard), do the work on a spawned thread and wait with `recv_timeout`, so a hang fails after seconds
  instead of hanging the run. Example: a field whose `Debug` writes a `tracing::debug!` while a span is opened or a
  field is recorded later in an entered span.

## 8. Frontend tests (Vitest + React Testing Library)

Setup that works with the starter's Vite Plus:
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
  test runs in de and en. Components of a package that read `usePage` (a module switcher, a table) need `setPage(..)`
  in their tests too, or they fail on destructuring `undefined`.
- **Test a package's pages against every shape of the shared props its apps may send.** laravel-rust-localization 0.9
  shares texts by whole key (`translations['users.title']`), earlier versions by group (`translations.users.title`). The
  lookup in the `i18n.ts` of eight packages knew only groups: the app's own wording and translated labels silently fell
  back to the package's. Every package's own tests were green, and so were their reviews; the app that uses them found
  it. Look the whole key up first, then the groups, and run the test on both shapes, for `t()` and for `label()`.
  Counter-proof: with the old `i18n.ts` exactly the flat case goes red. Packages released together are tested together.
- happy-dom applies no CSS: an element shown only below a breakpoint (`sm:hidden`) and its twin shown above it are
  both in the DOM. Assert both copies (`getAllBy…` with the expected count, `closest('.sm\\:hidden')`) instead of
  `getBy…`, and check the real layout in the browser.
- **happy-dom (21.x) matches `:focus-visible` on every focus**, also one from a pointer or touch
  (`button.focus(); button.matches(':focus-visible')` → `true`). Behavior that tells keyboard focus from a tap
  (`onFocus={(e) => e.target.matches(':focus-visible') && open()}`) can't be tested there: such a test fails with the
  fix and passes without it. Prove it in the browser with real touch events (§9.2).
- **A lazily loaded component (`React.lazy`) can outlast `findBy…` on a cold run.** `findBy` waits 1 s; the first
  transform of a chunk with a big dependency (react-day-picker + date-fns) took longer on a cold cache — red once,
  green on every rerun, so CI's cold run is where it fails. Load the chunk once ahead in the test file:
  `beforeAll(() => import('@/components/data-table/day-picker'));` — don't raise the timeout.
- **A test of a part loaded with `lazy()` that fails only on a busy machine** looks for the part right after the click,
  faster than its import. Wait with `findBy…` or `waitFor`. Prove it by delaying the import by 400 ms for one run: red
  before the fix, green after it. Run each such test alone too, since an earlier one may have loaded the part.
- **Flush the effects before the next event.** A test that waits for a text and fires the next event at once can come
  before React ran the effects of that render; a handler kept in a ref then still sees the old state. It passes alone
  and fails under load. Put `await act(async () => {})` between the two. To prove the cause, delay that effect in a copy
  (`setTimeout(() => (latest.current = on), 0)`): without the flush the test fails every time at the same line, with it
  it passes. Starving the CPU proves nothing, it only hits the test's own time limit.
- **happy-dom keeps what a browser changes in a field:** a `<textarea>` there holds CRLF, a browser turns it into LF. A
  form that compares with the opened value (inertia §3.7) is green in Vitest without shaping that value. Assert the
  field's own value (`expect(field.value).toBe('a\nb')`) as well as what is sent, and check once in a browser.
- **A faked `ResizeObserver` must assert `observe`**, or the test stays green when nothing is observed.
- **Calendars and date pickers:** pin the day with `vi.useFakeTimers({ toFake: ['Date'] })` (or
  `{ shouldAdvanceTime: true }` when the test also waits on debounces) plus `vi.setSystemTime(new Date(2026, 11, 5, 12))`,
  then click a day through its grid cell: `within((await screen.findAllByRole('gridcell', { name: '1' }))[0]).getByRole('button')`
  (outside days of the previous month come later in the grid only when the month starts on the week's first day —
  take the first match of the shown month). Assert the query sent (`2026-12-01`) and the label shown per language;
  happy-dom's own locale is en, so a German assertion catches code that formats with the browser's language.
- A test that reads source text should use `node:fs` (`globSync` + `readFileSync`), not `import.meta.glob(…?raw)`:
  knip treats the glob as imports and then considers every file used.
- **Content shown twice, once per width, breaks `getByText`.** `hidden sm:table-cell` next to `sm:hidden` puts the
  text into the document twice; queries for one element fail in the app's tests too. Search the starter's and the
  apps' tests for the changed texts before a package releases such a page.
- **Test what Inertia's router tells with the real router.** Don't dispatch hand-made `inertia:before` events: such a
  test only repeats your assumption about `async`. Let the router begin the visit and call it off before it reaches a
  server: `const stop = router.on('before', () => false);`. If `setup.ts` stubs `router.visit`, restore it in that
  file with `vi.spyOn(router, 'visit').mockRestore()`. `router.reload()` needs an initialized page and throws without
  one; use `router.visit('/', { only: [...], async: true })` for a background visit and check a real reload in a
  browser (Inertia 3.12).
- **Compare a list of exceptions by occurrence, not by name.** A test that scans source for calls with a non-literal
  argument and compares `new Set(found)` with an allow list lets every later call through whose variable is named like
  an exception (`text`, `key`). Compare the sorted list itself.
- **Generate a package's page types from an application without the test routes.** Otherwise `wayfinder:generate` also
  writes an `actions` folder for the test's own handlers.
- Prove "test code is not in the bundle" with byte-identical builds of the commit and its parent
  (`sha256sum` over `public/build`), not similar sizes.

## 9. E2E evidence

Tests are not enough; look at the running app. What makes an E2E check count:
- **Own throwaway account** with neutral settings (locale NULL, appearance system). A shared test account's saved
  language/theme overrides `Accept-Language` and media emulation. Create it with the app's bcrypt cost (a hash with
  another cost is rewritten on first login, see security §3.4), delete it and its sessions/tokens afterwards.
- **Never set an encrypted column by SQL** (such as `two_factor_secret`). The model decrypts it whenever the user
  is loaded, so a plain value ("probe-secret") turns every request of that user into a 500, `/favicon.ico` included
  (`error occurred while decoding column two_factor_secret: The payload is invalid`). Set 2FA up for real through
  the profile: compute the TOTP from the shown key (Python stdlib `hmac` + `base64.b32decode`), enter code and
  password. Plain columns (a count such as `recovery_codes`) may still come by SQL.
- Match URLs on `pathname` only: `waitForURL(/manager/)` already matches a host containing "manager". Use
  `waitForURL(u => !new URL(u).pathname.startsWith('/login'), { waitUntil: 'commit' })`.
- Timing races: create every input first, log the state right before the trigger (e.g. dialog still mounted,
  `data-state=closed`), run setup and test in **one** call. A device run must print its environment (innerWidth,
  devicePixelRatio, `pointer: coarse`); identical numbers on two "devices" are a warning sign.
- Prefetch: hover and click are separate requests (or none). Prove server side effects on click in the browser — the
  feature test always sends a real request.
- Measure against geometry, not screenshots: compute the expected crop from element rects and compare with
  `magick compare -metric RMSE`; screenshot resampling alone adds ~0.03.
- New `lang/*.json` keys are loaded at app start — restart the app before judging texts. The same goes for a new
  `npm run build` against a release binary: it reads the Vite manifest once, and the page loads 404 assets until the
  app restarts.
- Cover de and en, light and dark, desktop and a phone viewport (1170×2532); look at every screenshot yourself.
  With agent-browser, `set device "iPhone 15"` (iPhone user agent) followed by `set viewport 390 844 3` gives exactly
  1170×2532; its device list may not know older models (`Unknown device: iPhone 13`). Print `innerWidth` and
  `devicePixelRatio` once.
- **Languages for guests and for links with a `#`.** A guest's language sticks to the session from its first visit:
  `set headers '{"Accept-Language":"en"}'` alone changes nothing afterwards; clear the session's cookies before each
  language. A signed-in account speaks its profile's language; set that instead. And a link whose token sits in the
  fragment (`/reset-password#token=…`) is not reloaded when opened again: the second `open` of the same URL is a jump
  within the page, so the previous language and scheme stay and the "en" screenshot shows German. Open `about:blank`
  before every `open` of such a link. Read the heading of each language's screenshot, don't trust the file name.
- **Screenshots must show the final code.** A fix made during the E2E round (found on the screenshots) needs new
  screenshots of the fixed state; the old ones prove the bug, not the fix.
- **An error page passes every negative check** (no overflow, no bare keys). Check first that the right page is there
  (its heading), and read addresses from the navigation instead of guessing them. A red step is first the script's fault
  (a button named otherwise, a toast over "Save"): look at the picture before reporting a bug.
- **A check that finds nothing must fail.** "No recording failed" passed though one had: the script read the rows after
  a later step had deleted them. Assert first that the rows are there, and read them before the step that removes them.
- **A script that reads a log line waits for it.** Under `set -e -o pipefail`, `link=$(journalctl … | grep -o 'http.*')`
  ends the script without a word when the line isn't there yet. Poll with a limit, and say what is missing when it
  runs out. The same after a reload of Caddy: wait for `load complete` in its journal, or the counter-proof measures the
  old configuration.
- **A window in time is hit by a state, not by a wait.** Run the worker with `queue:work --sleep 0` and trigger the next
  step when the database shows the state you need. A fixed wait hits it now and then.
- **To test what a page misses before it listens, hold every request to `/broadcasting/auth`**, not only the first: a
  layout may subscribe to other channels before the page does, and the test then delays the wrong one and proves
  nothing. Check both sides: the message is missing while the requests are held, and appears once, without a reload,
  after they go through. For a lost connection put Playwright's `routeWebSocket` between page and Reverb and close it
  there; the server stays up.
- **To test a request that comes between a redirect and its page, put it there with a route.** A race such as "a
  channel's authorization uses up the toast" lives in a gap of some 100 ms and is hit only now and then. In Playwright,
  route the form's request, take its answer with `route.fetch({ maxRedirects: 0 })`, send the other request from the
  page (`page.evaluate` with `fetch`), and only then `route.fulfill({ response })`: the browser follows the redirect
  after it, every time. A request that must arrive late with the old session (after sign-in or password confirmation
  replaced the ID): hold it in a route, replay it from Node with its old `Cookie` header, and fulfil the browser's
  request with that answer. Tag the held request with a header and find it by the tag: the page sends requests of its
  own to the same path. The replay needs `host` (Playwright's `allHeaders()` has none, and the trusted-hosts check
  answers 400) and `content-length`; `route.fulfill` takes several `Set-Cookie` values joined with `\n`. To tell whether
  the session ID changed, compare rows of the `sessions` table, not cookie values: an encrypted cookie differs in every
  answer. Counter-prove on the release without the fix (checked against laravel-rust 0.7.0, laravel-rust-session 0.2.0).
- **Wait until the last message is in the page before measuring where a list stands.** Broadcasts go through the queue,
  and with one worker and several scenes they come seconds late. Log how long each took, so that a slow queue isn't
  taken for a scroll bug.
- **Wait until the toasts of your own setup are gone** before checking an action's toast. A setup request sent with
  `fetch` leaves its flash in the session, the next page shows it, and the check passes on the wrong one. A toast that
  goes missing now and then while the change is saved is no flake (`laravel-rust-backend` §10): assert the stored state
  apart from the toast.
- **On a phone, look for a menu's links inside the open sheet** (`[role=dialog]`). The page behind it holds links to the
  same address that count as visible and can't be tapped.
- **Headless Chrome refuses the wake lock** (`NotAllowedError`), whatever the app does. Check what the app decides, the
  header and `document.featurePolicy.allowsFeature('screen-wake-lock')`, and the lock itself on a real device.
- **WebKit without its libraries on the host:** run it in `mcr.microsoft.com/playwright:<version>-noble` with
  `--network host`, the image's version equal to the installed Playwright's.
- A deletion answer ("ok") is no proof; check the effect (count before/after, 404 per id).
- **Hidden records:** prove "not visible" on every list, filter, count and page text *and* in the page's props
  (`data-page`), for a seeded record that has a name and an action in the log — an empty table proves nothing.
- **A browser `fetch` with `x-inertia` needs the version.** An access check like `fetch(url, { headers:
  { 'x-inertia': 'true' } })` without `X-Inertia-Version` gets `409` for everyone, before any policy runs (2.4), so a
  stranger's "404" reads as a failure and a broken guard would look the same. Fetch without `x-inertia`, or send the
  page's version (`JSON.parse(document.querySelector('script[data-page]')?.textContent || document.querySelector('#app')
  .dataset.page).version`). Then run the same request as someone who may see it: a search that returns `[]` for the
  stranger proves nothing until a permitted user gets hits for the same words (checked against laravel-rust 0.4.0).
- **A throwaway stack without a host server:** run the app's own binary in a container (`archlinux:latest` matches
  the host's glibc), the clone mounted read-only at `/app`, `--tmpfs /app/storage`, `--env-file` from a `.env` made by
  `key:generate` out of `.env.example`, only `DATABASE_URL` and `APP_URL` overridden — that also proves "starts with
  `.env.example`". The DevTools bar exists only in debug builds; run a second container with the debug binary for
  query counts. The CLI reads the `.env` of its **working directory**: started from another checkout it takes that
  one's settings (and its startup check refuses them loudly — good). With `APP_ENV=production` `migrate` asks for
  confirmation and, without a terminal, prints "Command cancelled." — use `migrate --force`. Replacing the binary of
  a running container fails with "Text file busy": stop it, copy, start. Query counts of one request without the
  DevTools bar: `ALTER DATABASE <db> SET log_statement = 'all'` on the throwaway Postgres, restart the app (new
  connections), send the request, count the `statement:`/`execute` lines since its timestamp, then `RESET`. Set
  `DEVTOOLS_ENABLED=false` for browser tests: with the bar on, confirming the password sent people back to the sign-in
  page, most likely through the bar's requests with the old session ID.

- **Runs that share one saved session steal each other's one-time messages.** A token is created, but the dialog that
  shows it once never appears, and only while another scene runs: flashed data goes to whichever request of the
  session comes next. Run scenes in parallel only with their own accounts or sign-ins. Two pages of one session refused
  at the same moment: only one shows the field errors, the other reads as saved and loses its input (8 of 24, with
  `laravel-rust-session` too, since both write `inertia.errors`). Give each page its own session, or submit one after
  the other.
- **Over HTTPS the auth cookies have other names.** The session and "stay signed in" cookies carry the `__Host-` prefix
  there (`__Host-authentication_remember`), over plain HTTP they don't. Filtered by the bare name, none is kept on a
  real server, and "the remembered browser is signed out" passes for the wrong reason. To test the remember cookie
  alone, clear every other cookie and show first that it signs in by itself; after a revocation present its last valid
  copy (laravel-rust-authentication 0.23).
- **A scene that signs the same account in again and again ends up at `/login`.** The sign-in throttle (per account 5 a
  minute from one client, 20 an hour) refuses in some 12 ms, where a checked password takes 200 ms. Count a scene's
  sign-ins before repeating it, and on a throwaway stack delete the `rate_limit` rows of the cache between runs; never
  raise the limit for the test.
- **Expected words don't find an untranslated one.** A check that looks for the German words it expects stays green
  while another label on the page is English. Compare the whole list of labels, or read the page's full text in each
  language.
- **A blank page with status 200 may be the machine, not the app.** *Symptom:* now and then a page stays empty, in
  runs that share the host with others. *Cause:* Chromium ends its open requests with `net::ERR_NETWORK_CHANGED` when a
  network interface comes or goes, and every `docker compose up` or `down` on the host makes one; a script that failed
  to load leaves the page blank. Measured: 5 of 40 page loads blank while networks changed, 0 of 40 in quiet. *Rule:*
  log failed requests in every script, and run the browser in a network namespace of its own that reaches the app
  through a Unix socket:

  ```bash
  # needs socat; $S is a folder of this run
  socat UNIX-LISTEN:"$S/app.sock",fork TCP:127.0.0.1:"$PORT" & outside=$!
  trap 'kill "$outside"' EXIT
  until [[ -S $S/app.sock ]]; do sleep 0.1; done
  unshare -rn bash -c 'ip link set lo up
      socat TCP-LISTEN:"$1",bind=127.0.0.1,fork,reuseaddr UNIX-CONNECT:"$2" & inside=$!
      sleep 0.3; shift 2; "$@"; code=$?; kill "$inside"; exit "$code"' _ "$PORT" "$S/app.sock" node e2e.mjs
  ```
  ```js
  page.on('requestfailed', (r) => console.log('FAILED', r.url(), r.failure()?.errorText));
  ```
  *Counter-proof:* create and remove a Docker network in a loop while the script runs: failures outside the namespace,
  none inside. Never retry a blank page silently; without that log line it may be a real bug.
- **Build the program for the browser after the tests.** `cargo test` builds the binary too, with the dev-dependencies'
  `testing` feature, into the same place: HTTP calls are then faked and broadcasts go nowhere, and the check blames the
  app. Run `cargo build` last, or give the check a build directory of its own. Then make sure the browser meets that
  program: `strings -a <program> | grep -c '<a text only the new state has>'`; a search for "the" binary took an old
  release once, and every scene was green.
- **Social login without a real provider.** Feature tests use `social::fake()`; its user has no claims unless
  `.raw(json!({ "tid": … }))` gives them, and it doesn't check the session's `state`. In the browser let `GITHUB_URL`
  point to a small stand-in that checks the PKCE verifier, so the real redirect, exchange and callback run
  (laravel-rust 0.7.0).
- **Playwright counts as a user gesture.** In Chromium `page.evaluate` and locator waits run with `userGesture: true`,
  so `navigator.userActivation.hasBeenActive` read from the test is always `true`. To prove that audio stays silent
  without activation: set up through `page.request` only, record `hasBeenActive` in an init script, open the page, wait
  without touching it, then read what was recorded.
- **Switching light and dark on an open page** (`emulateMedia`): wait for the colours, not for the `dark` class.
  Components with CSS transitions show the old colours for some 300 ms; compare the computed background with that of
  a page opened in the dark.

### 9.1 A real MCP client

An MCP endpoint counts as working when a real client connects, not when curl gets JSON:
- Make the token the way a person does (the profile dialog), read the shown command from the page into a `0600` file
  in the scratch area — never echo it, never keep a screenshot that shows it.
- Run the client with an **isolated** home and an empty environment, so the real client config and any agent
  session around you stay untouched:
  `env -i PATH="$PATH" HOME="$tmp" XDG_CONFIG_HOME="$tmp/.config" bash -c 'claude mcp add … && claude mcp list'`.
  `claude mcp list` runs the health check (initialize) and prints `✔ Connected` — no Claude login needed.
- Check that the app saw the client (`last_client` such as `claude-code 2.1.x`, `last_used_at` set), then call
  `tools/list` and one read and one write tool with the same token over HTTP, and assert the tool list matches the
  token's areas and the hidden records stay hidden there too.
- Delete the token, its log entries and the isolated home afterwards.
- A super admin's token holds none of their powers without the super-admin scope. For a probe give the person the
  permissions themselves, and keep the refusal as a check of its own.

### 9.2 Phones: real touch, and nothing invisible on top

- **A phone check needs touch events, not mouse events in a phone viewport.** agent-browser's `click` sends mouse
  events (`pointerType: "mouse"`) even after `set device "iPhone 14"`. A floating button that opens on
  `pointerenter` from a mouse is then opened by the hover and closed again by the click, and a bug that only touch
  shows stays hidden: a tap that focuses the button (Chrome/Android do) fires `focus` before `click`, so an
  `onFocus` that opens and an `onClick` that toggles close the bar in the same tap. Tap with Playwright
  (`hasTouch: true, isMobile: true`, `page.touchscreen.tap(x, y)`) or, from agent-browser, over its CDP endpoint
  (`agent-browser get cdp-url`, attach to the page target, `Input.dispatchTouchEvent` `touchStart` + `touchEnd` at
  the element's center). Log the events once (`pointerdown:touch`, `focusin`, `click`) to see that it really is touch.
- **Floating elements: test what a tap hits, not what the screenshot shows.** A closed menu kept in the layout with
  `opacity-0` and `pointer-events-none` still leaves its fixed wrapper as an invisible click target. Scroll to the
  page end and call `document.elementFromPoint` on the center of every action there (it must return that action),
  and walk a 4 px grid over the wrapper's rect outside its button (nothing may land inside the wrapper). The fix is
  `pointer-events-none` on the wrapper and `pointer-events-auto` only on the button and the open menu.

- **1170×2532 is not a phone yet.** In agent-browser, `set viewport <w> <h> <scale>` after `set device …` replaces
  the device's metrics with desktop ones (`mobile: false`, no touch). For 390×844 at DPR 3 set it over CDP
  (`Emulation.setDeviceMetricsOverride` with `mobile: true`, `Emulation.setTouchEmulationEnabled`, a mobile user
  agent) and take the screenshots over the same connection; check `innerWidth`, `devicePixelRatio` and
  `navigator.maxTouchPoints` in the page before trusting the pictures.
- **Measure overflow, don't only look.** At 1170×2532 (DPR 3) and at 360 px wide, every table and its badges end
  inside `[data-slot=table-container]` (`scrollWidth <= clientWidth`, no element's right edge beyond it); 1440 too,
  320, 768 and 1024 as a note. Measure the old page in the same stack with the same data first: when it fits as well,
  the data are too short (long names without a break, German) and the run proves nothing. A layout fix has several
  parts (hide a column, repeat it under the name on the phone, let a badge break): turn back each one alone; the old
  page red as a whole proves only one of them.
  The page's `scrollWidth` doesn't show a form that runs off the edge when an ancestor clips it. Type an address of 80
  characters without a space and compare each field's `getBoundingClientRect().right` with `innerWidth`.

### 9.3 Passkeys with Chrome's virtual authenticator (CDP)

No real devices or accounts: Playwright (`playwright-core` with `/usr/bin/chromium`) and a CDP session per page.
- `WebAuthn.enable`, then `WebAuthn.addVirtualAuthenticator` with `protocol: 'ctap2'`, `transport: 'internal'`,
  `hasResidentKey`, `hasUserVerification`, `isUserVerified`, `automaticPresenceSimulation: true`.
  `WebAuthn.getCredentials` shows whether a credential is resident (`isResidentCredential`) — the check that found
  webauthn-rs' `residentKey: "discouraged"` (security §10).
- **Conditional UI (autofill) fires on its own** while presence simulation is on: a login page with
  `autocomplete="username webauthn"` signs in as soon as it loads, and a button click races it (two sign-ins, a
  stale counter, a refused "clone"). For a screenshot of the login page turn presence off
  (`WebAuthn.setAutomaticPresenceSimulation`), shoot, turn it on and `reload()`: a pending conditional request is not
  released when presence is switched on later. To test the button instead, hide autofill with
  `page.addInitScript(() => { PublicKeyCredential.isConditionalMediationAvailable = async () => false; })`.
  A check of the **password** needs the same, or the passkey signs in first and the check passes without a password.
- **Read a switch before you click it** (`aria-checked`): a setting left on by an earlier step is switched off by the
  click. And move the mouse off a toast before waiting for it to go, it stays as long as the pointer is over it.
- **Carry the credential with its counter.** Moving a passkey into the next browser (`WebAuthn.addCredential`) with the
  `signCount` of an earlier export is a stale copy; a counter check refuses it as a clone. Export after every use. An
  older export is exactly what proves the clone check.
- A second authenticator (`transport: 'usb'`) stands in for a security key; switch the first one's presence off so
  the browser asks the second.
- **Mails that are text only screenshot blank** through `page.setContent(message.HTML)`. Open Mailpit's own view
  (`/view/{id}`) instead; it shows subject, recipient and body for HTML and text.
- Inertia's page data in `<script data-page>` is the **first** load's; reload before reading ids from it (inertia
  §2.8).

## Review checklist

- [ ] Throwaway databases run with their data directory on `--tmpfs`; `docker inspect` lists no volume (§5).
- [ ] A test that forces an error through a schema change skips MySQL (implicit commit on DDL) or shadows the table
      with a temporary one there, and ran on all three drivers; a test for one driver says why it is skipped elsewhere.
- [ ] A rule checked again under the lock has a race test of its own; counter-proof without only that check (§6).
- [ ] Test counts come from `--list`; a README's "all passing on <date>" from the run on exactly that commit (§1).
- [ ] "Needs no CSRF token" tested with `sec-fetch-site: none` and an ordinary route that answers 403 (§2.5).
- [ ] Every retried transaction has a test that aborts it once with 40001/1213 and finds all or nothing.
- [ ] Concurrency probes: the old code red on the same database first; every failure counted; different holders;
      session load with `SESSION_DRIVER=database`.
- [ ] Own test databases and folders are named per test and per run; no name appears twice in `tests/`.
- [ ] A red run called "load" has its error text kept and was measured on a slowed database and the published version.
- [ ] A package's `i18n.ts` tested with flat and grouped shared texts, the old file as counter-proof.
- [ ] Every negative check has a positive control in the same capture, and errors are asserted by their reason.
- [ ] Translations tested over the declared labels (packages' and constants included) in `lang/`, not by a source scan.
- [ ] A mutation's red is the assertion meant (the panic's line), and its log shows `Compiling <crate>` (§1).
- [ ] Two steps with the same effect: the state asserted after each, a counter-proof per place (§1).
- [ ] Phone checks measure `scrollWidth` at 1170×2532 and 360 px against the old page; each part of a layout fix has
      its own counter-proof.
- [ ] A back-off or retry delay tested while new work keeps arriving; the reset after success counter-proofed by
      removing its call.
- [ ] Every protection has a counter-proof that turns a test red — for rate limits also the key's scope; for
      per-owner limits also the owner kind (equal ids, set when creating); for a guard enforced twice a mutant that
      removes every copy, and the single mutants that stay green explained.
- [ ] Mutation series in a warm build cache: `touch` before each run, an original run first that is green; a target
      copied from another folder gets `cargo clean -p <crate>` first; no two copies of a crate share a target dir.
- [ ] No test relies on two sequences or on the next id a sequence hands out; `setval` moves a sequence forward only.
- [ ] Test helpers assert the response before they extract from it; no `.all(..)` over a list that may be empty;
      every negative check counter-proofed with a refused credential or an empty input.
- [ ] Of two rules with the same status each has a test that goes red without it alone.
- [ ] A tool that panics: change undone, `failed` in the log, reported, and the next call works, at every endpoint.
- [ ] Frontend tests flush effects before the next event and wait for `lazy()` parts.
- [ ] Real-time checks hold every channel's sign-in and wait for the last message before measuring.
- [ ] Messages asserted in full, in every language; boundaries tested on the boundary; "empty" or "exactly these"
      checked with `assert_exact_json`/`assert_json_count`, never `assert_json`.
- [ ] No stale `acting_as` object (reloaded after a change through HTTP or straight in the database), no flag read
      before the change it checks.
- [ ] The test app pins its Inertia asset version (results don't depend on a `public/build` in the tree); one test
      proves a stale version still gets 409.
- [ ] E2E scripts log failed requests and run in a network namespace of their own on a shared host; the binary was built
      after the last `cargo test` (§9).
- [ ] Form tests assert the field's value and what is sent; overflow measured per field, not only for the page.
- [ ] Rate-limit tests freeze time; throttles and count limits tested in parallel.
- [ ] No assertion depends on the host (disk, memory, load); thresholds unit-tested on a built snapshot.
- [ ] Crowd tests sized by a lowered limit, far below the 30 s handler timeout on one connection; `503` is never an
      accepted status.
- [ ] A window between two transactions of one operation is hit by a listener on an event of the first one, with
      the wrong order as counter-proof.
- [ ] SQLite race tests expect their own outcome since laravel-rust 0.4 (`BEGIN IMMEDIATE`) and assert the invariant on
      every database.
- [ ] Database "races" in `#[laravel::test]` named as sequential; the lock itself tested via `db::listen` (start and
      end of the statement anchored, inside the writing transaction — `begin` or, since 0.3, its savepoint), with
      counter-proofs incl. `skip_locked`/`no_wait`.
- [ ] A change that locks several rows runs in `transaction_with_attempts` when MySQL/MariaDB are supported, proven
      by a deadlock probe outside the suite with a counter-proof of one attempt; a model on its own connection is
      changed in a transaction on that connection.
- [ ] No plain read in a transaction before its lock (a key that can't change is read before the transaction);
      the order test allows no exception; the ignored concurrency tests run in every CI run on every driver, on a
      database of their own that the guard variable names.
- [ ] Concurrency tests use an account whose `may()` reads the database; several locks are taken in sorted order, with
      a case of the same pair in opposite directions; changes inside an outer transaction (MCP) are tested for rows of
      other records they write, since they get no retry there.
- [ ] A count limit under a lock measured live under every isolation level its docs don't rule out (Postgres:
      REPEATABLE READ breaks an advisory lock before the count), with a counter-proof without the lock.
- [ ] A rare failure in a test that cancels requests is checked against the test's rows first (a cancel mid-query
      loses the test's transaction).
- [ ] Tests that compare calendar days pin the clock with `travel_to`; the day boundary has a test at 00:05 UTC.
- [ ] Query budget test in its own binary for every new or changed page; every `#[laravel::once]` covered by a case
      that asks twice; the session cleanup lottery is off in the test app; the clock is frozen when the code works
      once a minute or hour, a request with a token included.
- [ ] Console/job/MCP paths tested with translated output; console commands per language, exit code plus "no panic",
      a run without a terminal.
- [ ] Gates also green in a fresh clone.
- [ ] A cookie that must stay plaintext, or whose attributes matter, is checked in the raw `Set-Cookie` header
      plus a round trip, not with `response.cookie()` (2.8).
- [ ] Frontend tests outside `pages/`; bundle unchanged by tests; no keyboard-vs-touch focus test in happy-dom;
      lazily loaded chunks loaded ahead in `beforeAll`.
- [ ] E2E with an own account, de/en, light/dark, desktop/phone, screenshots of the final code looked at (language
      read from each screenshot; guests start afresh per language; `#` links opened after `about:blank`); CSRF probes
      measured on the state with positive controls; MCP with a real client; phones with real touch events and
      `elementFromPoint` on actions next to floating elements.
- [ ] Every "stays"/"nothing changed" test has a call next to it that does change it; checks of absence use the
      current key format (§1).
- [ ] Code readable for people: domain names, short steps, framework forms, comments only for the why.
