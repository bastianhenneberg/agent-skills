---
name: laravel-rust-security
description: Security traps in Laravel for Rust apps that the framework docs and starter skills don't warn about — rate limits (GCRA, parallel bypass, no lockout, per-IP budget against credential stuffing), second-factor and recovery-code storage, password checks that skip the throttle, host/IP fallbacks, hiding routes "like an unknown path", side paths that skip a verification step, password-field listeners, ending other sessions, secrets in logs and error texts, admin tools that touch the caller's own account, look-alike names (Unicode confusables), security headers and a strict nonce CSP with Inertia/Radix/Sonner/Vite (laravel-rust-security-headers), proving "no CSP violation" and CSP reports. Use when building or reviewing login, registration, password reset, 2FA, rate limiting, access gates, admin/MCP tools that change accounts, unique names people choose from, response headers/CSP/HSTS/CSP reports, or anything that logs request or mail data.
---

# Laravel Rust: security traps

Checked against **laravel-rust 0.2.0** unless a rule names another version.
The framework skill `auth-and-authorization` stays the base; this skill adds what it misses.

Before building anything new in this area, read the standard first (NIST SP 800-63B, OWASP ASVS/Cheat Sheets, RFCs)
and well-known implementations (Laravel Fortify, Django allauth, Better Auth). When they disagree with a habit, the
standard wins.

## 1. Rate limits

### 1.1 `Limit::per_minute(n)` is a GCRA bucket, not a fixed window

**Symptom:** after 5 wrong codes a second device gets in ~15 s later; a manual test "unlocks" between two tool calls.
**Cause:** `laravel::rate_limit` (laravel-rust-cache) is GCRA: a burst of `n`, then one new attempt every
`span / n` (per_minute(5) → every 12 s, per_hour(20) → every 3 min, per_minute(120) → every 0.5 s). Laravel PHP uses
a fixed window.
**Rule:**
- Don't write "wait a minute" in lock messages; give the seconds from `retry_after()`, rounded **up**
  (`as_millis().div_ceil(1000)`, at least 1), as the framework's `Retry-After` header does. `as_secs()` truncates and
  tells people to retry while still locked.
- For a hard ceiling combine a second, longer limit (`per_hour`) — and see 1.3.
- Measure a lock in **one** script with timestamps per attempt; between two manual steps the bucket refills.
- In tests call `app.freeze_time()` before "n allowed, n+1 refused", otherwise elapsed time refills a slot and the
  test flakes. `app.travel(…)` then proves the refill.
- In a browser check of a lock, send the burst in parallel and keep it running while the browser submits: 31
  sequential tries over 16 s all pass a `per_minute(30)` (8 slots refill meanwhile), and after one burst the next
  slot is free 2 s later, so the click often gets through and shows the ordinary error instead of the lock.

### 1.2 Count the attempt *before* a slow check — the docs' `check`/`hit` login pattern is bypassable

**Contradiction:** `rate-limiting.md` ("Counting only some attempts", still so in 0.2.0) shows a login with `check` →
verify password → `hit` on failure. **Symptom:** sequentially the lock works after 5 tries; 20 parallel requests all
get "wrong password". **Cause:** `check` only reads; bcrypt takes ~1 s, and every request in that window sees a free
counter.

```rust
// right — counted atomically before bcrypt; cleared on success
let key = format!("login:{}|{}", login.email, login.request().ip());
if let Err(throttled) = rate_limit::attempt(&key, LOGINS).await? {
    invalid!(email => trans_with("auth.throttle", [("seconds", retry_seconds(throttled.retry_after()))]));
}
let user = auth.validate(&login.email, &login.password).await?;
// … on success:
rate_limit::clear(&key).await?;
```
Wrong: `rate_limit::check(..)` → `hash::check(..)` → `rate_limit::hit(..)` around anything slow (password, external
call, mail send). Test it with `join_all` over parallel failures, not with a loop.

### 1.3 A rate limit is not a ceiling: guessable factors need lockout and a notice

**Symptom:** TOTP check limited to 5/min + 20/h per account, three reviews passed it — yet an attacker with the
password may guess forever (480/day ≈ 41 % hit chance per year at ±1 step) and the owner never learns.
**Standard:** NIST SP 800-63B-4 §3.2.2 (≤ 100 consecutive failures, then disable the authenticator), RFC 4226 §7.3,
OWASP ASVS 5.0 6.3.5 (notify on partially successful authentication).
**Rule:** for every guessable factor (TOTP, mail/SMS OTP, PIN, recovery code) check three things separately:
1. **Rate** — how fast? (rate limit)
2. **Ceiling** — consecutive failures counted **in the database**, reset only by a valid code; disable the factor at
   the ceiling, unlock via password reset or an admin.
3. **Notice** — mail the owner after a few failures ("someone knows your password"), at most once per hour.

### 1.3a The password needs three budgets, and only one of them comes back on success

**Symptom:** login throttled by `email|ip` (5/min) and per account over every IP (20/h); one IP still tries leaked
pairs on account after account without end (credential stuffing), five per address.
**Standard:** OWASP Credential Stuffing Prevention / Authentication Cheat Sheet (limit per IP across accounts besides
per account), NIST SP 800-63B §3.2.2, RFC 6177 (an IPv6 client by its /64).
**Rule:**
- Count three keys before the hash: `email|ip` (typing errors), **ip over every address** (one client, many
  accounts), account over every IP (many clients, one account); plus the DB-counted ceiling of 1.3.
- Check the per-IP budget before the per-account one: once the IP ran out, its tries no longer spend the accounts'
  budgets, which their owners need on a new device.
- A right password clears only `email|ip`. Some leaked pairs are right; clearing the per-IP budget on each would hand
  the attacker a fresh one.
- Spare a known device (signed device cookie bound to account and password) from the per-IP and per-account budgets,
  so an attacker behind the office IP can't hold up the owner's browser. Slow down instead of hard-locking.
- Same answer for an address with and without an account (status, message, `Retry-After`); test it by comparing both
  responses. Apply the same budget to second-factor codes and password confirmation.

(laravel-rust-authentication 0.6.4 on laravel-rust 0.2.0.)

### 1.4 The bucket counter lives in the cache store

- Keys are stored hashed (`rate_limit:<hex of the first 16 bytes of SHA-256(key)>`, value = TAT in ns); a `LIKE` on
  the plain key never matches. To reset your own probe, find the fresh row by expiration — never delete by pattern
  (that resets other users' limits too).
- With `CACHE_STORE=database`, `check` costs 1 query and `attempt`/`hit` 2; memory-cache tests under-count this.
- Inside a `db::transaction` the cache store joins the transaction: a hit in a rolled-back transaction never counted.
  So a counted check (password, code) never runs inside the transaction it guards: the wrong password fails the
  transaction, and the rollback takes its own hit with it, which allows unlimited guessing. Check it before the transaction. If
  the transaction finds, under its lock, that a password is needed after all and none was checked, refuse there
  without checking one (the client sends it again). Check a password that was sent along up front in any case, so
  a client that sent it isn't asked twice (laravel-rust-permissions 0.2.1, role routes).

## 2. Secrets at rest

### 2.1 Low-entropy codes need a slow, salted hash

**Symptom:** recovery codes "stored hashed" as `sha256(code)`; `printf CODE | sha256sum` is found in the table.
50-bit codes fall to one GPU in a day — for all accounts at once, since there is no salt.
**Standard:** NIST SP 800-63B-4 §3.2.2 (look-up secrets < 112 bits: salted password hash), §4.2.1.1 (≥ 64 bits),
ASVS 5.0 6.5.2.
**Rule:** ask *how much entropy* and *how fast is the hash*. Under 112 bits (recovery codes, typed invite/reset codes,
PINs, short API codes) use `laravel::hash` (bcrypt) per code, ≥ 64 bits of code, invalidate on use. Verify only
against the account's own few codes, and only when the input looks like such a code.

### 2.2 Inertia props stay in browser history

`clear_history()` only drops keys of **encrypted** entries; without `encrypt_history(true)` it does nothing, and
"Back" after logout shows the old props (e.g. a 2FA secret). One-time secrets go into `inertia::flash`, which is not
stored in history; otherwise enable `encrypt_history` and call `inertia::clear_history()?` after the state change.
See `laravel-rust-inertia`.

## 3. One check, one path

### 3.1 A convenience rule next to your own throttled check bypasses it

`#[validate(current_password)]` (0.1.4 to 0.2.0) only compares the hash — no throttle. If the app has its own
throttled `current_password::confirm`, the framework rule must appear nowhere else (`rg 'current_password' src` after
each change). Same for any second way to do a protected thing (two "you can't remove your own rights" checks that
drift apart; a handler that saves directly while the action has the guard). A second path is a silent hole.

### 3.2 A side path that replaces a verification step discards what was set before it

**Symptom:** an admin "activates" an unconfirmed self-registration → a stranger who registered that address logs in
with the password they chose. The admin vouches for the address, not the password.
**Rule:** any side path that replaces a check (admin instead of mail link, support instead of 2FA) must discard
everything that could be set unverified before it — here: drop the registration password, mail a "set your password"
link. Test the chain: attacker sets X → check done another way → is X still effective?

### 3.3 Conditional writes go into the `WHERE`, not into an `if` before

`if user.email_verified_at.is_none() { update!(user { … }) }` races with a parallel writer. Put every condition the
write depends on into the UPDATE and evaluate the row count:

```rust
// only while still unconfirmed, so of two requests at the same time one wins
let changed = update!(User::query()
    .filter(User::id.eq(user.id))
    .filter(User::email_verified_at.is_null()) {
    name: input.name.clone(),
})
.await?;
if changed == 0 {
    invalid!(email => trans("auth.registration.invalid"));
}
user.name = input.name; // the in-memory model is NOT updated by a query update — mail::to(&user) would use the old name
```
A green Rust race test (`tokio::join!` of two requests) proves nothing — the test app may serialise them. Prove a race
with a row held by `SELECT … FOR UPDATE; SELECT pg_sleep(6);` in psql while two real requests run.

### 3.4 A changed password hash is not a new password

`auth.attempt` rehashes on login when the cost differs from `BCRYPT_ROUNDS` and saves the model. A listener on
`Updated<User>` with `changes.has(User::password)` then "revokes tokens" on every such login. Put consequences of a
password **change** (revoke tokens, end sessions) into the actions that set a new password, not on the field. Create
test accounts with the app's cost factor, or the first login changes the state.

### 3.5 `destroy_others` does nothing for file/redis sessions

`SessionStore::destroy_others` has a no-op default; only `DatabaseStore` and `MemoryStore` override it (0.1.4 to
0.2.0). On file/redis only the password fingerprint protects — i.e. only on a password change. To end someone's
sessions without a password change (admin 2FA reset), delete by `user_id` yourself, and refuse with a clear error on a
driver other than `database` instead of silently leaving sessions alive. Before relying on a framework default
method, check which implementations actually override it.

### 3.6 Who a request is belongs to the request, not to its context

**Symptom:** an API-token package noted the request's token as `context::add("api_token_id", id)` and answered
`current_token()` from it. A queued job starts with the values of the code that dispatched it (`docs/context.md`,
"Adding to the context"), so in a job dispatched from a token request `current_token()` still named the token, and any
code that wrote the same key into the context decided what `CurrentToken` held (0.2.0).
**Rule:** context values are for log lines. An authentication fact (which token, which acting user, which abilities)
lives in request-local state that a job never starts with. `Context::local` is internal (the `Internals` trait isn't
exported); use a `#[laravel::once]` slot, which is remembered per request and empty in every job:

```rust
/// The token the request was let in with, for this request alone.
#[laravel::once]
async fn let_in() -> Arc<Mutex<Option<ApiToken>>> {
    Arc::default()
}

// in the guard, after the token works:
laravel::context::add("api_token_id", token.id); // for the logs only
*let_in().await.lock().unwrap_or_else(PoisonError::into_inner) = Some(token.clone());
```
Test both ends: a job (`dispatch_sync`) from a request let in by a token finds none, and a value written into the
context under the old key lets nothing in. Counter-proof: reading from the context again turns both red.

## 4. Request data you can't trust

### 4.1 `request.host()` falls back to `localhost`

`origin()` takes X-Forwarded-Host → Host → URI authority, each only if valid, else `"localhost"`. A check "is this
loopback?" lets an empty or broken `Host` (`""`, `"evil example.com"`, `"x:abc"`) through. For access decisions read
the raw `Host` header (or URI authority on HTTP/2) yourself; missing or invalid → foreign. Same caution for any
convenience accessor with a fallback (`ip`, `scheme`): read the fallback, test with empty and invalid values.
The kernel strips `forwarded`/`x-forwarded-*` from untrusted peers before any middleware — "no proxy header" does not
prove "no proxy". List your proxies explicitly in `trust_proxies`; versions before 0.1.6 had a security bug with
`trust_proxies("*")` — never run those.

### 4.1a The trusted-proxy list belongs to the installation, not the code

**Symptom:** with the app's Docker network inside `172.16.0.0/12`, a login with `X-Forwarded-For: 6.6.6.6` stores
`6.6.6.6` as the session IP, and 8 wrong passwords with a changing `X-Forwarded-For` all pass the 5/min `email|ip`
throttle. The same app in a `192.168.16.0/20` network (Docker's pool once 172.17–31 are taken) stores the proxy's IP
for every user.
**Cause:** `trust_proxies(["127.0.0.1", "172.16.0.0/12"])` hard-coded. Everything in that range may name the client:
other containers on the host, machines in a cloud VPC (AWS's default VPC is 172.31/16), a port Docker's userland
proxy forwards from the gateway. When the real proxy falls outside the list, everyone shares its IP: an attacker locks
one chosen account out with 5 tries a minute, and per-IP limits (password reset) become global. The right-to-left
`X-Forwarded-For` walk itself is correct; only the list is wrong.
**Rule:** read the trusted proxies per installation from the environment (e.g. `TRUSTED_PROXIES`, default
`127.0.0.1`) with `try_trust_proxies`, so a typo is an error, not a panic. Never trust a private /12 or /8 wholesale.
Probe every IP-keyed throttle twice: a spoofed `X-Forwarded-For` from inside the trusted range, and a real proxy
outside it (check `sessions.ip_address`).

### 4.2 `request.uri()`/`path()` return the *original* URI

After a middleware rewrites `request.uri_mut()`, the router matches the new path, but `uri()`, `path()`, `url()` still
return axum's `OriginalUri`. Path checks before routing therefore see the client's path (good against bypasses); for
the internal path read `into_http().uri()`. Test bypasses with raw requests through `into_router().oneshot(..)`.

### 4.3 The test client always sends `Sec-Fetch-Site: same-origin`

Every write in a test passes `PreventRequestForgery` via the fetch-metadata path; the token path is never exercised.
Test it explicitly with `.header("sec-fetch-site", "same-site")`. `X-XSRF-TOKEN` expects the **encrypted** cookie
value, URL-decoded — the test client's `response.cookie()` returns the decrypted value, so read `set-cookie` yourself.
Real browsers over HTTPS rarely see a 419 at all; an expired session redirects silently to login. Secure cookies are
not stored by curl over plain http: probe over HTTPS before calling a 419 a finding.

### 4.4 `Redirect::back()` follows the raw `Referer`

`Redirect::back()` uses the `Referer` header unchecked (0.1.5 to 0.2.0), then the session's previous URL. Behind
`PreventRequestForgery` only same-origin writes reach it, so it is not exploitable there — but never call `back()`
from a `GET` handler or a CSRF-exempt route; redirect to a named route instead.

Without a `Referer` (pages with `Referrer-Policy: no-referrer`, fetches, some privacy settings) `back()` returns
the session's previous URL. `StartSession` records it for every `GET` that matched a route and is neither ajax
(`X-Requested-With`) nor a prefetch (`Sec-Purpose`/`Purpose`/`X-Moz`). A script that polls a JSON route with
`fetch()` therefore becomes "the previous page": a failed form post goes back to JSON. Mark such calls as prefetch,
not ajax — `X-Requested-With` also makes `expects_json()` true and turns error pages into JSON. The framework has
no per-route exemption and `set_previous_url` is crate-private; the key is `_previous.url`
(`Session::previous_url()` reads it).

## 5. "Like a path that doesn't exist"

**A 404 protects nothing by itself.** It only hides that something exists; the real protection is the check behind
it (auth, policy, gate). Use 404 where existence must not leak (other tenants' records, switched-off modules,
developer tools), but never instead of authorisation — and if you promise "indistinguishable", every difference
below is a leak.

**The unknown-path answer depends on the fallback (starter since 0.1.5, laravel/rust#96):** the web fallback is
registered `.without_middleware::<PreventRequestForgery>()`. Before, a POST to an unknown URL got 419 "Page Expired"
instead of 404 — a hidden route that runs CSRF answers 419 where an unknown path answers 404 (seen: `DELETE`/`POST` on
hidden tool routes → 419, unknown path → 404). Apps scaffolded before 0.1.5 must add this to their fallback.

**The debug error page names the route:** the router picks the route before the `web` middleware runs; with
`APP_DEBUG=true` a 500 (panic in the gate, session store down) shows `Handler <crate>::…` and `URI /internal/path`,
an unknown path shows `/{fallback}`. Never run `APP_DEBUG=true` where strangers can reach it.

A route that should answer rejected callers exactly like an unknown path is hard to get right:
- Route middleware runs **after** the `web` group: `StartSession` already set `XSRF-TOKEN`/session cookies, CSRF
  already answered 419 to a POST. An `abort!(404)` there differs in headers.
- Without an app fallback the framework answers non-GET with `Allow: GET,HEAD`; with an app fallback inside `web`,
  session and CSRF run. Since 0.1.5 the starter's fallback has `.without_middleware::<PreventRequestForgery>()`.
- The router picks the route before middleware; with `APP_DEBUG=true` the error page of a 500 names the handler and
  URI.

**Rule:** don't imitate the answer — let the real unknown-path answer be produced, and reject before any middleware
that answers itself (CSRF, throttle). Compare status, header names (minus `date`/`x-request-id`) **and** body bytes
against `/nothing`, with the same method, headers, cookies, cross-site included, with and without a fallback, with
`APP_DEBUG` on and off, and once over the wire through a proxy.

### 5.1 Reads that write

`feature::all()` stores a default for every flag that has none yet — a guest's `GET` then writes to
the `features` table and decides package switches nobody turned on. Writes on anonymous `GET` are a trap for
caches, read replicas and anyone who assumes `GET` is safe. Keep it off guest paths
(`laravel-rust-performance` §2.1).

### 5.2 The session's previous URL is part of the answer

A "hidden" route compared only by status, headers and body can still leak: if `StartSession` records the hidden
route as the previous URL but not the unknown path (or the other way round), a later `back()` without `Referer`
tells the stranger which one exists. This happens as soon as anything changes what the session remembers for the
real routes (a prefetch mark, a different method set, a rewrite). Rules:

- Whatever you change for routes you hide must be undone when you reject: a path only the app's fallback takes is
  remembered with its full URL including the query (`full_url()`, not `url()`), unless the client itself sent ajax/prefetch.
- Decide "is this one of my routes" from **the same table the router registers**, compared the way the router
  compares (exact path, no trailing-slash folding). Two path rules — one for routing, one for marking — drift:
  `/_tool/` counted as the panel for marking while the router took only `/_tool`, so the request fell to the
  app's fallback marked but un-rejected.

**Test it as a table against a twin.** Register nothing under a twin prefix (`/_xtool` for `/_tool`), then for
every gate setting × with/without key × asker (stranger, signed-in stranger, allowed machine) × request kind (GET,
HEAD, XHR, `Sec-Purpose`, `Purpose`, `Accept: application/json`, Inertia) × path form (bare prefix, trailing slash,
query, encoded query, sub-route with trailing slash, unknown sub-path, internal rewrite target) compare status,
body, header names **and** where `back()` goes afterwards (map the twin's URL back before comparing). Collect all
differences and fail once with the list. Prove each guard by mutation: removing it must turn the table red.

## 6. What ends up in logs

- The default `MAIL_MAILER=log` writes `to`, `cc`, `subject`, `text` (and `html` at debug) as fields under
  `laravel::mail`; the SMS log driver writes `to` and `text`. Redacted *spans* don't mean redacted *log
  lines* — check both. Never ship `log` mailer in production.
- Framework error texts quote values: HTTP client status errors append the first 120 chars of the body, SES names
  recipients, redis may quote arguments; a handler error returned with `?` is logged in full under
  `laravel::errors`. Masking one field is not enough — mask `laravel::errors` messages and `error`
  fields, keep `type`/`location`.
- All framework sub-crates are `[lib] name = "laravel"`, so targets are `laravel::<module>` from the module path
  (`laravel-rust-events/src/broadcast.rs` → `laravel::broadcast`), not the package name; `log` records bridged into
  tracing have target `"log"` with the real one in field `log.target`. Prove every target filter with
  the real framework call, not a hand-written line.
- A security filter must fail **closed** on unknown input; heuristics over build paths (`registry/src`, vendor, Nix,
  Bazel, `--remap-path-prefix`) only reduce noise.
- Request lines log at `info` only with `APP_ENV=local`, at `debug` otherwise — but the reverse proxy's access log
  still records every path. Tokens in the path (`/reset-password/{token}`) land there; shorten that log for such
  routes.

## 7. Admin and API tools that change accounts

- An admin tool (`users_update`) that also accepts the **caller's own** account becomes a takeover path with a stolen
  token: refuse password/e-mail changes for `user == me` there; own-account security stays behind the browser flow.
- Policies that ask `me.is_super_admin` know nothing about token scopes; a scope only helps if tools see it and
  otherwise treat the user as a normal admin.
- Granting rights needs an "may grant" check, or "manage users" means "everything but super admin".
- A unique check in the action plus a unique index: under concurrency the index holds, but the loser gets a 500 —
  map the constraint error to a field error.
- Check policy and record **before** validating input, so a denied caller learns nothing from validation errors.

### 7.1 `Valid<T>` runs before an `authorize` in the handler body

**Symptom:** a record hidden from the caller answers 404 to valid input, but an empty form gets 302 back with field
errors (422 for JSON). A missing id answers 404 either way, so counting ids reveals every hidden record. A test that
only sends valid input stays green. (Seen on 0.1.5, fixed and re-checked on 0.2.0.)
**Cause:** extractors run before the handler body. Route-model binding 404s only for a missing row; then
`Valid<T>` validates; only then does `me.authorize(Policy::update, &record)` in the first line run.
**Rule:** for anything that must look "not found", the policy has to run before the rules. Two ways, both in the
framework docs:

1. **Policy on the input type** (`validation.md`, "Authorizing with a policy") — when the type belongs to this route
   alone:

   ```rust
   #[laravel::input]
   #[validate(authorize(ServiceAccountPolicy::update, route("service_account")))]
   pub struct ChangedServiceAccount { /* … */ }
   ```

2. **Validate in the handler, after the checks** (`validation.md`, "Validating in a handler") — when the input type is
   shared with another route (own token vs. someone else's), instead of copying it into a second type. Take `Request`
   instead of `Valid<T>`; `?` on `request.validate()` gives the same redirect-back with errors and old input (422 for
   JSON):

   ```rust
   pub async fn store(
       Authenticated(me): Authenticated<User>,
       account: ServiceAccount,
       request: Request,
   ) -> laravel::Result<Redirect> {
       me.authorize(ServiceAccountPolicy::update, &account).await?;
       laravel::abort_unless(me.may_use_mcp().await?, 403)?;
       let input: NewMcpToken = request.validate().await?;
       // …
   }
   ```

MCP tools: load and authorise the record before `arguments::<T>(input)`. Probe: compare *hidden + invalid input* with
*missing id + invalid input*, not just valid input, and do a counter-proof (move `validate` back above `authorize`;
the probe must turn red).

### 7.2 Names people pick from a list: look-alikes are taken too

**Symptom:** a role "Аdmin" with a Cyrillic "А" next to "Admin"; whoever gives roles can't tell them apart and gives
the wrong one. A `unique` rule or index compares bytes and lets it through.
**Standard:** Unicode Technical Standard #39, §4 Confusable Detection: X and Y are confusable when
`skeleton(X) == skeleton(Y)`. Stored skeletons have to be computed again whenever the Unicode data changes.
**Rule:**
- Compare skeletons with the `unicode-security` crate (unicode-rs, the crate rustc's `confusable_idents` lint uses),
  in memory against the other names, not as a stored column. Equal names have equal skeletons, so one check covers
  both; answer with the same "taken" error.
- Read and write under one lock, or two saves at the same moment both pass: on PostgreSQL run
  `db::query!("SELECT pg_advisory_xact_lock({KEY})").statement()` first in the transaction that compares and writes
  (branch on `db::default_connection()?.driver() == Driver::Postgres` in a package). MySQL and MariaDB have no lock
  that ends with the transaction; say so in the README.
- Test both ways: Cyrillic/Greek letters, a zero width joiner and "rn" for "m" refused; another case ("admin") and a
  longer name ("Admins") accepted. Prove the lock by the order of the recorded statements (`db::listen`), with a
  counter-proof that removes it.

(laravel-rust-permissions 0.2.2 on laravel-rust 0.2.0.)

## 8. Uploads

`image::resize_to_fill(256, 256)` on a 500×1 PNG scales to 128 000×256 first: a 132-byte upload burns 12 s CPU and GBs
of RAM; decoder pixel limits don't apply after decoding. Crop to the centred square (`crop_imm`) first, then
`resize_exact`. Think about the cost *after* decoding, and test with real, valid images just over the limit — a faked
header fails for the wrong reason.

## 9. Response headers and a strict CSP

**Use the package:** `laravel-rust-security-headers` (crates.io, 0.1.0 on laravel-rust 0.2.0) sends everything below
from one provider: nonce CSP for scripts and styles without `'unsafe-inline'`, HSTS (HTTPS only, never `local`),
Referrer-/Permissions-Policy, COOP, CORP, `frame-ancestors` + `X-Frame-Options`, `no-store` on the `web` group,
report-only and a report route. Apps register `SecurityHeadersServiceProvider` and wire the frontend as in 9.3; they
don't write their own header middleware. The traps below are what the package and its first app (05.12.2026) ran
into, so they still apply to reviews and to anything outside the package.

### 9.1 The framework sets only two headers

`SecurityHeaders` (global) adds `X-Frame-Options: SAMEORIGIN` and `X-Content-Type-Options: nosniff` — nothing else,
in 0.1.5 **and** 0.2.0. No CSP, HSTS, `Referrer-Policy`, `Permissions-Policy`, COOP/CORP, no `Cache-Control` on HTML.
Two answers never reach any middleware and carry none of an app's headers: the health route (`/up`), and — outside
`APP_ENV=local` — the framework's `400` for an unknown `Host`. Measure the real response (`curl -skD - <url>`) on a
page, an Inertia XHR (`X-Inertia: true`), a JSON error, a 404 and a static file, and check which headers the proxy
adds — usually none.

### 9.2 HSTS belongs in the app (or a shared package), not in the proxy config

One way for every app, whatever runs in front (Caddy, nginx, a PaaS), testable in a feature test. Send it only when
the request was HTTPS (`request.is_secure()`, which honours `X-Forwarded-Proto` only from `trust_proxies`) and never
with `APP_ENV=local`; make `max-age`, `includeSubDomains` and `preload` configurable (preload off by default). The
proxy then only terminates TLS and sets **no** security headers of its own, or they arrive twice and may contradict.
The CSP can't live in the proxy anyway: its nonce changes per request and has to reach the template.

### 9.3 A nonce CSP works without `'unsafe-inline'` — for scripts and styles

Framework building blocks (0.1.5 and 0.2.0): `view::use_csp_nonce(&nonce)` per request in a middleware; `vite(..)`,
`vite_react_refresh()` and the dev reload script then render `nonce="…"` themselves; templates read
`{{ csp_nonce() }}`. Inertia v3 page data is `<script data-page type="application/json">`, which is never executed
and needs no nonce.

**One tag for the frontend:** `<meta property="csp-nonce" nonce="{{ csp_nonce() }}">` in the root template. Vite reads
exactly this tag (its `nonce` **property**) for the `modulepreload` links of lazy pages and for the styles its dev
server injects — no `html.cspNonce` needed. Read it in `app.tsx` as `document.querySelector<HTMLMetaElement>(
'meta[property="csp-nonce"]')?.nonce`: browsers hide the attribute after load, `getAttribute('nonce')` is `""`. Don't
put the nonce in a `content` attribute, where any script on the page can read it.

| Source of inline code | Behaviour | Fix |
|---|---|---|
| Theme script in the root template (dark mode before paint) | inline `<script>` | `<script nonce="{{ csp_nonce() }}">` |
| Inertia v3 progress bar / dialog | inserts `<style>`; reads `nonce` from its config | `createInertiaApp({ nonce, … })` with the meta tag's nonce |
| Radix / shadcn (`react-remove-scroll` → `react-style-singleton`) | inserts `<style>` via `get-nonce` | `setNonce(nonce ?? '')` from `get-nonce` once in `app.tsx` (already in the tree through Radix) |
| **Sonner 2.x** (toasts) | `__insertCSS` appends an **empty** `<style>` without a nonce, then fills it | allow both texts by hash in `style-src`: Sonner's CSS **and** the empty string (`47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=`); the browser checks the element twice. A Vitest test computes both from `node_modules/sonner` and fails on an update |
| Vite dev server (HMR styles) | inserts `<style>` | nothing more — reads the meta tag above; dev origin in `img-src`/`font-src`/`connect-src`, its `ws(s):` origin in `connect-src` only |
| React `style={{…}}` | set through CSSOM | not affected by CSP |

Why not the obvious Sonner fixes: `import 'sonner/dist/styles.css'` still leaves the blocked runtime `<style>` — a
violation in every page's console and a report per page view; rewriting Sonner's code with a build plugin changes
third-party code (rejected on review, 05.12.2026). The hash allows exactly that text and nothing else; `'unsafe-hashes'`
stays out, so `style=` attributes remain blocked.

Policy: `default-src 'self'; script-src 'nonce-X' 'strict-dynamic'; style-src 'self' 'nonce-X' 'sha256-…';
img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'self';
frame-ancestors 'none'`, plus `upgrade-insecure-requests` on HTTPS. Roll out as `Content-Security-Policy-Report-Only`
first.

**Rule:** before writing `'unsafe-inline'`, grep `node_modules/<lib>/dist` for `createElement('style')`, `nonce` and
`textContent`/`innerHTML` after `appendChild`: most libraries take a nonce or ship their CSS as a file; one that
fills an element after inserting it needs the empty-string hash too.

### 9.4 Proving "no CSP violation" in a browser

- **agent-browser's console shows no CSP violations;** don't rely on any console capture. Collect them with an init script
  (`document.addEventListener('securitypolicyviolation', …)` into `window.__violations`, read after each page) and CDP
  `Log.enable` → `Log.entryAdded`. Report-only violations fire the same event.
- **Positive control first:** inject `<style>` without a nonce on one page; the listener must report `style-src-elem`
  and the style must not apply. A run without that control proves nothing.
- Exercise what inserts code at run time: a toast, a Radix dialog/menu (on mobile the sidebar `Sheet`), an Inertia
  navigation, a lazily loaded page; all pages × desktop/1170×2532 × de/en × light/dark, in dev mode **and** with built
  assets.
- **`Permissions-Policy` with a feature the browser doesn't know** logs "Unrecognized feature" on every page:
  Chromium on Linux knows neither `bluetooth` nor `web-share`. List only features Chromium knows on every platform.
- Log in once and hand the session cookies to the other contexts: a login per combination (8 per run) trips the
  login throttle within two runs.

### 9.5 Violation reports

- **Chromium sends to `report-to` only over HTTPS, and once `report-to` is in the policy it ignores `report-uri`.**
  Over plain HTTP (dev stacks, `http://localhost`) no report arrives at all. Name `report-uri` always and add
  `report-to` + `Reporting-Endpoints` only on HTTPS.
- **Playwright's headless shell never sends Reporting API reports** (not even over HTTPS after 70 s); the full
  Chromium (`executablePath: '/usr/bin/chromium'`) delivers within seconds. Don't call `report-to` broken from a
  headless-shell test.
- A route in the `api` group gets its prefix: `/csp-reports` is `/api/csp-reports` unless the app sets
  `api_prefix("")`.
- Paths hold secrets (`/reset-password/{token}`): log only the first path segment of the page and only the origin of
  a blocked URL; cap body size and rate.
- A route that sends its **own** `Content-Security-Policy-Report-Only` (to try a new policy) counts as having its own
  policy and gets no enforced one from the package; set both on such a route.

### 9.6 Rating and cost

- MDN HTTP Observatory (`@mdn/mdn-http-observatory`, CLI) runs against a local stack: a hostname with TLD that
  resolves to loopback (`sh-e2e.localtest.me`), ports 80/443 on `127.0.0.1` and `::1`, port 80 redirecting to HTTPS
  like the production proxy, a self-made CA trusted via `NODE_EXTRA_CA_CERTS` — and call `src/scan.js` directly,
  because the `bin` wrapper overwrites `NODE_EXTRA_CA_CERTS`. Its postinstall (HSTS preload and TLD lists) is blocked
  by npm's install-script approval; run `src/retrieve-hsts.js` and `src/retrieve-tld-list.js` by hand. Our first
  app: A+, 140, 12/12.
- Cost of the package's middleware: ~7.5 µs per request (release, `APP_DEBUG=false`), 0 queries; in debug mode it
  reads Vite's `public/hot` per request (+~21 µs). Measure middleware cost in the test app against the same setup
  without the provider, with `APP_DEBUG=false` — `for_testing` defaults to debug.

### 9.7 Authenticated pages need `Cache-Control: no-store`

Without it, admin lists and token overviews may stay in the browser or a shared cache (ASVS V14.3). The package's
`NoStore` puts it on every `web` response that sets no `Cache-Control` of its own (redirects included, as they may
carry a flashed secret); static files under `/build` stay cacheable. Test a page, a redirect and a guest 404.

## 10. Passkeys (WebAuthn, webauthn-rs 0.6)

Checked with **webauthn-rs 0.6.2** and laravel-rust-authentication 0.4.0.

- **`start_passkey_registration` asks for `residentKey: "discouraged"`.** The browser then makes a credential the
  authenticator doesn't keep: it works after the address is typed, never in the address field's suggestions or for
  sign-in without an address. For passkeys that sign in alone, set `/publicKey/authenticatorSelection` to
  `residentKey: "required"` and `requireResidentKey: true` in the options JSON before sending them; finishing the
  registration doesn't look at that part. Found only in E2E: a virtual authenticator's `getCredentials` showed
  `isResidentCredential: false`.
- **The counter: store it, compare it in the `UPDATE`, never let 0 reset it.** Two sign-ins at once each pass the
  crate's check against the counter they read; filter the update on `counter < new` and treat "no row updated" as a
  clone. An answer with counter 0 (synced passkeys count nothing) needs `counter = 0` in the filter, or a stale copy
  resets a counting key to 0. Store the registration's own counter, not 0; the crate keeps it (and the backup flags)
  only in its stored JSON form (`cred.counter`, `cred.backup_eligible`) unless you enable `danger-credential-internals`.
- **Bind the user handle to the account.** Find the stored passkey by credential id, then require that the handle the
  answer carries belongs to that same account; a random UUID handle per account, never the user id.
- **Throttle passkey sign-in per credential id and place, plus a budget per place.** A key of `""` makes one budget
  for a whole office behind one IP: the seventh colleague at 8:00 gets "too many attempts". Use the answer's
  credential id (cut to a fixed length) for the narrow budget and keep the wide per-IP one.
- **Verify the signature before anything that writes on the account's behalf.** Logging "sign-in refused: account
  deactivated" before `finish_…authentication` lets anyone with a credential id and handle fill the log without the
  key.
- **Removing a passkey ends what it signed in:** other sessions **and** remembered browsers ("stay signed in"); a
  remember cookie signs a copied passkey's browser in again after its session is gone.
- **"The last required factor stays" across rows needs a row lock.** Count and delete inside one transaction that
  holds the account's passkey rows (`SELECT … FOR UPDATE`); two removals at once otherwise both see two passkeys.
  The test app can't show it (one connection, testing §6): prove it live with two parallel `fetch` DELETEs from the
  signed-in page, and a counter-proof binary without the lock (both answered 204, both passkeys gone).
- **The challenge lives in the session.** It is taken once, expires (5 min) and is bound to its purpose and account;
  a registration challenge must never sign in. Reading and removing it isn't atomic across two requests with the
  same session cookie; the UI must not send twice.
- **Recovery codes belong to the factor that is on.** An account with passkeys but no app needs codes too, shown and
  renewable where the passkeys are, not under an app section that says "off".
- `none` attestation, user verification `required`, RP ID and origin only from `APP_URL` (HTTPS with a domain name,
  localhost while developing); refuse switching passkeys on when `APP_URL` can't have them.

## Review checklist

- [ ] Every throttle around a slow check uses `attempt` before the check; a parallel test proves it.
- [ ] No counted check (password, code) inside a transaction that rolls back when it fails.
- [ ] Lock messages give rounded-up seconds; tests freeze time.
- [ ] Guessable factors: rate **and** DB-counted ceiling **and** owner notice.
- [ ] Password: budgets per `email|ip`, per IP over every address, per account over every IP; success clears only
      the first; known devices spared; same answer with and without an account.
- [ ] Codes under 112 bits stored with a salted password hash.
- [ ] No framework convenience rule beside the app's own guarded check; one path per protected action.
- [ ] Side paths discard unverified state; conditional writes carry their condition in `WHERE`.
- [ ] Password consequences live in actions, not field listeners.
- [ ] Ending sessions checks the session driver.
- [ ] Authentication facts live in request-local state (`#[laravel::once]` slot), never only in context values that
      jobs inherit.
- [ ] No access decision on `host()`/`ip()` fallbacks; trusted proxies per installation from the environment, no
      private /12 or /8; no `Redirect::back()` outside CSRF-protected writes.
- [ ] "Hidden" routes compared byte-for-byte with a real unknown path, debug on and off; fallback without CSRF.
- [ ] Hidden routes: twin table test that also compares the session's previous URL (`back()` without `Referer`);
      marking and routing read one path table.
- [ ] Toolbar/polling `fetch()` to JSON routes marked as prefetch, so `back()` never lands on JSON.
- [ ] 404 never stands in for an authorisation check; `APP_DEBUG` off wherever strangers reach the app.
- [ ] No `feature::all()` (or other writes) on guest `GET`s.
- [ ] No addresses, mail bodies or response bodies in collected logs.
- [ ] Account-changing tools refuse the caller's own password/e-mail; policy before validation.
- [ ] Routes that hide records: policy before the rules (authorize hook on the input type, or `request.validate()`
      after `authorize`), probed with invalid input against a missing id.
- [ ] Names people pick from a list (roles, teams, tenants) compared by UTS #39 skeleton, under a lock.
- [ ] Response headers from `laravel-rust-security-headers`, measured live: HSTS (HTTPS only), nonce CSP without
      `'unsafe-inline'`, `Referrer-Policy`, `Permissions-Policy` (only features Chromium knows), COOP, CORP,
      `frame-ancestors`, `no-store`; `report-to` only over HTTPS.
- [ ] "No CSP violation" proven with a `securitypolicyviolation` listener and a positive control, toasts, dialogs and
      navigation included, dev and build.
- [ ] Passkeys: `residentKey: "required"` for sign-in without an address; counter compared in the `UPDATE`, 0 never
      resets it; handle bound to the account; throttle per credential id and per place; signature checked before
      account-state logging; removal forgets remembered browsers; last-factor rule under a row lock.
- [ ] Code readable for people: domain names, short steps, framework forms, comments only for the why.
