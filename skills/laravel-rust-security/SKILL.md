---
name: laravel-rust-security
description: Security traps in Laravel for Rust apps that the framework docs and starter skills don't warn about — rate limits (GCRA, parallel bypass, no lockout), second-factor and recovery-code storage, password checks that skip the throttle, host/IP fallbacks, hiding routes "like an unknown path", side paths that skip a verification step, password-field listeners, ending other sessions, secrets in logs and error texts, admin tools that touch the caller's own account. Use when building or reviewing login, registration, password reset, 2FA, rate limiting, access gates, admin/MCP tools that change accounts, or anything that logs request or mail data.
---

# Laravel Rust: security traps

Checked against **laravel-rust 0.1.5** unless a rule names another version. Each rule names its source (AI Brain
memory #id). The framework skill `auth-and-authorization` stays the base; this skill adds what it misses.

Before building anything new in this area, read the standard first (NIST SP 800-63B, OWASP ASVS/Cheat Sheets, RFCs)
and well-known implementations (Laravel Fortify, Django allauth, Better Auth). When they disagree with a habit, the
standard wins.

## 1. Rate limits

### 1.1 `Limit::per_minute(n)` is a GCRA bucket, not a fixed window (#6415, #6360, #6438, #6470)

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

### 1.2 Count the attempt *before* a slow check — the docs' `check`/`hit` login pattern is bypassable (#6349)

**Contradiction:** `rate-limiting.md` ("Counting only some attempts") shows a login with `check` → verify password →
`hit` on failure. **Symptom:** sequentially the lock works after 5 tries; 20 parallel requests all get "wrong
password". **Cause:** `check` only reads; bcrypt takes ~1 s, and every request in that window sees a free counter.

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

### 1.3 A rate limit is not a ceiling: guessable factors need lockout and a notice (#6501)

**Symptom:** TOTP check limited to 5/min + 20/h per account, three reviews passed it — yet an attacker with the
password may guess forever (480/day ≈ 41 % hit chance per year at ±1 step) and the owner never learns.
**Standard:** NIST SP 800-63B-4 §3.2.2 (≤ 100 consecutive failures, then disable the authenticator), RFC 4226 §7.3,
OWASP ASVS 5.0 6.3.5 (notify on partially successful authentication).
**Rule:** for every guessable factor (TOTP, mail/SMS OTP, PIN, recovery code) check three things separately:
1. **Rate** — how fast? (rate limit)
2. **Ceiling** — consecutive failures counted **in the database**, reset only by a valid code; disable the factor at
   the ceiling, unlock via password reset or an admin.
3. **Notice** — mail the owner after a few failures ("someone knows your password"), at most once per hour.

### 1.4 The bucket counter lives in the cache store (#6407, #6470)

- Keys are stored hashed (`rate_limit:<hex of the first 16 bytes of SHA-256(key)>`, value = TAT in ns); a `LIKE` on
  the plain key never matches. To reset your own probe, find the fresh row by expiration — never delete by pattern
  (that resets other users' limits too).
- With `CACHE_STORE=database`, `check` costs 1 query and `attempt`/`hit` 2; memory-cache tests under-count this.
- Inside a `db::transaction` the cache store joins the transaction: a hit in a rolled-back transaction never counted.

## 2. Secrets at rest

### 2.1 Low-entropy codes need a slow, salted hash (#6502)

**Symptom:** recovery codes "stored hashed" as `sha256(code)`; `printf CODE | sha256sum` is found in the table.
50-bit codes fall to one GPU in a day — for all accounts at once, since there is no salt.
**Standard:** NIST SP 800-63B-4 §3.2.2 (look-up secrets < 112 bits: salted password hash), §4.2.1.1 (≥ 64 bits),
ASVS 5.0 6.5.2.
**Rule:** ask *how much entropy* and *how fast is the hash*. Under 112 bits (recovery codes, typed invite/reset codes,
PINs, short API codes) use `laravel::hash` (bcrypt) per code, ≥ 64 bits of code, invalidate on use. Verify only
against the account's own few codes, and only when the input looks like such a code.

### 2.2 Inertia props stay in browser history (#6411)

`clear_history()` only drops keys of **encrypted** entries; without `encrypt_history(true)` it does nothing, and
"Back" after logout shows the old props (e.g. a 2FA secret). One-time secrets go into `inertia::flash`, which is not
stored in history; otherwise enable `encrypt_history` and call `inertia::clear_history()?` after the state change.
See `laravel-rust-inertia`.

## 3. One check, one path

### 3.1 A convenience rule next to your own throttled check bypasses it (#6430)

`#[validate(current_password)]` (0.1.4/0.1.5) only compares the hash — no throttle. If the app has its own throttled
`current_password::confirm`, the framework rule must appear nowhere else (`rg 'current_password' src` after each
change). Same for any second way to do a protected thing (two "you can't remove your own rights" checks that drift
apart; a handler that saves directly while the action has the guard). A second path is a silent hole.

### 3.2 A side path that replaces a verification step discards what was set before it (#6397)

**Symptom:** an admin "activates" an unconfirmed self-registration → a stranger who registered that address logs in
with the password they chose. The admin vouches for the address, not the password.
**Rule:** any side path that replaces a check (admin instead of mail link, support instead of 2FA) must discard
everything that could be set unverified before it — here: drop the registration password, mail a "set your password"
link. Test the chain: attacker sets X → check done another way → is X still effective?

### 3.3 Conditional writes go into the `WHERE`, not into an `if` before (#6401, #6403)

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

### 3.4 A changed password hash is not a new password (#6510)

`auth.attempt` rehashes on login when the cost differs from `BCRYPT_ROUNDS` and saves the model. A listener on
`Updated<User>` with `changes.has(User::password)` then "revokes tokens" on every such login. Put consequences of a
password **change** (revoke tokens, end sessions) into the actions that set a new password, not on the field. Create
test accounts with the app's cost factor, or the first login changes the state.

### 3.5 `destroy_others` does nothing for file/redis sessions (#6419)

`SessionStore::destroy_others` has a no-op default; only `DatabaseStore` and `MemoryStore` override it (0.1.4/0.1.5).
On file/redis only the password fingerprint protects — i.e. only on a password change. To end someone's sessions
without a password change (admin 2FA reset), delete by `user_id` yourself, and refuse with a clear error on a driver
other than `database` instead of silently leaving sessions alive. Before relying on a framework default method, check
which implementations actually override it.

## 4. Request data you can't trust

### 4.1 `request.host()` falls back to `localhost` (#6405)

`origin()` takes X-Forwarded-Host → Host → URI authority, each only if valid, else `"localhost"`. A check "is this
loopback?" lets an empty or broken `Host` (`""`, `"evil example.com"`, `"x:abc"`) through. For access decisions read
the raw `Host` header (or URI authority on HTTP/2) yourself; missing or invalid → foreign. Same caution for any
convenience accessor with a fallback (`ip`, `scheme`): read the fallback, test with empty and invalid values.
The kernel strips `forwarded`/`x-forwarded-*` from untrusted peers before any middleware — "no proxy header" does not
prove "no proxy".

### 4.2 `request.uri()`/`path()` return the *original* URI (#6417)

After a middleware rewrites `request.uri_mut()`, the router matches the new path, but `uri()`, `path()`, `url()` still
return axum's `OriginalUri`. Path checks before routing therefore see the client's path (good against bypasses); for
the internal path read `into_http().uri()`. Test bypasses with raw requests through `into_router().oneshot(..)`.

### 4.3 The test client always sends `Sec-Fetch-Site: same-origin` (#6457, #6285)

Every write in a test passes `PreventRequestForgery` via the fetch-metadata path; the token path is never exercised.
Test it explicitly with `.header("sec-fetch-site", "same-site")`. `X-XSRF-TOKEN` expects the **encrypted** cookie
value, URL-decoded — the test client's `response.cookie()` returns the decrypted value, so read `set-cookie` yourself.
Real browsers over HTTPS rarely see a 419 at all; an expired session redirects silently to login. Secure cookies are
not stored by curl over plain http: probe over HTTPS before calling a 419 a finding.

## 5. "Like a path that doesn't exist"

**A 404 protects nothing by itself.** It only hides that something exists; the real protection is the check behind
it (auth, policy, gate). Use 404 where existence must not leak (other tenants' records, switched-off modules,
developer tools), but never instead of authorisation — and if you promise "indistinguishable", every difference
below is a leak.

**The unknown-path answer depends on the fallback (starter 0.1.5, laravel/rust#96):** the web fallback is registered
`.without_middleware::<PreventRequestForgery>()`. Before, a POST to an unknown URL got 419 "Page Expired" instead of
404 — a hidden route that runs CSRF answers 419 where an unknown path answers 404 (seen: `DELETE`/`POST` on hidden
tool routes → 419, unknown path → 404). Apps scaffolded before 0.1.5 must add this to their fallback.

**The debug error page names the route (#6508):** the router picks the route before the `web` middleware runs; with
`APP_DEBUG=true` a 500 (panic in the gate, session store down) shows `Handler <crate>::…` and `URI /internal/path`,
an unknown path shows `/{fallback}`. Never run `APP_DEBUG=true` where strangers can reach it.

A route that should answer rejected callers exactly like an unknown path is hard to get right (#6409, #6413, #6508):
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

`feature::all()` stores a default for every flag that has none yet (#6512, corrected) — a guest's `GET` then writes to
the `features` table and decides package switches nobody turned on. Writes on anonymous `GET` are a trap for
caches, read replicas and anyone who assumes `GET` is safe. Keep it off guest paths
(`laravel-rust-performance` §2.1).

## 6. What ends up in logs

- The default `MAIL_MAILER=log` writes `to`, `cc`, `subject`, `text` (and `html` at debug) as fields under
  `laravel::mail`; the SMS log driver writes `to` and `text` (#6336). Redacted *spans* don't mean redacted *log
  lines* — check both. Never ship `log` mailer in production.
- Framework error texts quote values: HTTP client status errors append the first 120 chars of the body, SES names
  recipients, redis may quote arguments; a handler error returned with `?` is logged in full under
  `laravel::errors` (#6346, #6362). Masking one field is not enough — mask `laravel::errors` messages and `error`
  fields, keep `type`/`location`.
- All framework sub-crates are `[lib] name = "laravel"`, so targets are `laravel::<module>` from the module path
  (`laravel-rust-events/src/broadcast.rs` → `laravel::broadcast`), not the package name; `log` records bridged into
  tracing have target `"log"` with the real one in field `log.target` (#6356, #6335). Prove every target filter with
  the real framework call, not a hand-written line.
- A security filter must fail **closed** on unknown input; heuristics over build paths (`registry/src`, vendor, Nix,
  Bazel, `--remap-path-prefix`) only reduce noise (#6345).

## 7. Admin and API tools that change accounts (#6476)

- An admin tool (`users_update`) that also accepts the **caller's own** account becomes a takeover path with a stolen
  token: refuse password/e-mail changes for `user == me` there; own-account security stays behind the browser flow.
- Policies that ask `me.is_super_admin` know nothing about token scopes; a scope only helps if tools see it and
  otherwise treat the user as a normal admin.
- Granting rights needs an "may grant" check, or "manage users" means "everything but super admin".
- A unique check in the action plus a unique index: under concurrency the index holds, but the loser gets a 500 —
  map the constraint error to a field error.
- Check policy and record **before** validating input, so a denied caller learns nothing from validation errors.

## 8. Uploads

`image::resize_to_fill(256, 256)` on a 500×1 PNG scales to 128 000×256 first: a 132-byte upload burns 12 s CPU and GBs
of RAM; decoder pixel limits don't apply after decoding (#6291). Crop to the centred square (`crop_imm`) first, then
`resize_exact`. Think about the cost *after* decoding, and test with real, valid images just over the limit — a faked
header fails for the wrong reason.

## Review checklist

- [ ] Every throttle around a slow check uses `attempt` before the check; a parallel test proves it.
- [ ] Lock messages give rounded-up seconds; tests freeze time.
- [ ] Guessable factors: rate **and** DB-counted ceiling **and** owner notice.
- [ ] Codes under 112 bits stored with a salted password hash.
- [ ] No framework convenience rule beside the app's own guarded check; one path per protected action.
- [ ] Side paths discard unverified state; conditional writes carry their condition in `WHERE`.
- [ ] Password consequences live in actions, not field listeners.
- [ ] Ending sessions checks the session driver.
- [ ] No access decision on `host()`/`ip()` fallbacks.
- [ ] "Hidden" routes compared byte-for-byte with a real unknown path, debug on and off; fallback without CSRF.
- [ ] 404 never stands in for an authorisation check; `APP_DEBUG` off wherever strangers reach the app.
- [ ] No `feature::all()` (or other writes) on guest `GET`s.
- [ ] No addresses, mail bodies or response bodies in collected logs.
- [ ] Account-changing tools refuse the caller's own password/e-mail; policy before validation.
