---
name: laravel-rust-security
description: Security traps in Laravel for Rust apps that the framework docs and starter skills don't warn about — rate limits (GCRA, parallel bypass, lockout, credential stuffing), second-factor and recovery-code storage, one check per path (side paths, field listeners, security stamps, ending sessions and remembered browsers, one lock order, the log in the change's transaction, listeners that must not decide whether a guess counts, rights the framework reads from a missing value, its own second factor beside yours, session checks on `api` routes, switching an account off and on), untrusted request data (host/IP fallbacks, values that follow the host, on-demand certificate gates, derived database connections, DNS answers), tenant and provisioning database roles, child process environments and restoring a dump as the app's role, routes hidden like an unknown path, secrets in logs, `Debug` and error texts, translations every guest can read, constant-time comparison, code a package generates, admin/MCP tools that change accounts, agents that call without a token, MCP endpoints for signed callers, look-alike names, uploads, downloads of personal data, security headers and a strict nonce CSP, passkeys, Reverb channels, social login (Google, GitHub, Microsoft). Use when building or reviewing sign-in, social login, registration, reset, 2FA, rate limits, access gates, API tokens and OAuth grants, account-changing admin or MCP tools, tenant provisioning, response headers/CSP, real-time channels, or anything that logs request or mail data.
---

# Laravel Rust: security traps

Checked against **laravel-rust 0.3.0** unless a rule names another version.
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
- "Do X once the limit is used up" (`quota.remaining() == 0` after `attempt`, such as an event that mails the user)
  fires again after **every** refill: with `per_hour(20)` and one try a minute, 11 times in an hour, up to 20 at one
  try every 3 min; and 39 tries got through in those 60 minutes, not 20. For "at most once an hour" guard the
  notice with its own key, `rate_limit::attempt(&format!("…-told:{holder}"), Limit::per_hour(1)).await?.is_ok()`,
  and describe the limit as "n at once, then one every span/n", not "n an hour" (checked on laravel-rust 0.3.0).
- In tests call `app.freeze_time()` before "n allowed, n+1 refused", otherwise elapsed time refills a slot and the
  test flakes. `app.travel(…)` then proves the refill.
- In a browser check of a lock, send the burst in parallel and keep it running while the browser submits: 31
  sequential tries over 16 s all pass a `per_minute(30)` (8 slots refill meanwhile), and after one burst the next
  slot is free 2 s later, so the click often gets through and shows the ordinary error instead of the lock.

### 1.2 Count the attempt *before* a slow check — the docs' `check`/`hit` login pattern is bypassable

**Contradiction:** `rate-limiting.md` ("Counting only some attempts", still so in 0.3.0) shows a login with `check` →
verify password → `hit` on failure. **Symptom:** sequentially the lock works after 5 tries; 20 parallel requests all
get "wrong password". **Cause:** `check` only reads; bcrypt takes ~1 s, and every request in that window sees a free
counter.

```rust
// right — counted atomically before bcrypt; cleared on success
let key = format!("login:{}|{}", login.email, login.request().ip());
if let Err(throttled) = rate_limit::attempt(&key, LOGINS).await? {
    invalid!(email => lang::get!("auth.throttle", seconds = retry_seconds(throttled.retry_after())));
}
let user = auth.validate(&login.email, &login.password).await?;
// … on success:
rate_limit::clear(&key).await?;
```
Wrong: `rate_limit::check(..)` → `hash::check(..)` → `rate_limit::hit(..)` around anything slow (password, external
call, mail send). Test it with `join_all` over parallel failures, not with a loop.

The official `auth-and-authorization` skill (laravel/rust 0.4.0) shows
`auth.attempt(..).throttle(Limit::per_minute(5))`, one budget per sign-in, which is a fine start for a small app. A
sign-in that strangers reach needs the three budgets of §1.3a; keep that stricter form where an account matters.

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

**A request that names nobody yet is counted per network, and generously.** Symptom: at eight o'clock the seventh
colleague of an office can't start signing in with Google. Cause: the limit "per identifier and network" (6 a minute)
ran with an empty identifier, so it became one budget for everybody behind the same address. Rule: where the request
carries no identifier (a passkey's options, the start and the way back of a social login) use only the wide budget per
network, 30 a minute. Test: seven people from one network within a minute all get through, and the 31st request is
refused; counter-proof with the narrow limit (laravel-rust-authentication 0.23.0).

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

### 2.2a Every page brings all of `lang/`, a guest's too

**Symptom:** the HTML of the sign-in page holds the words of the audit log, the mails and the MCP tools' descriptions,
and with them the fact that there are hidden accounts.
**Cause:** from laravel-rust-localization 0.9 on, `inertia::shared()` shares every text of the app's `lang/`, whoever
asks, no longer only the groups you name. Texts registered with `app.translations(..)` are not shared; the server finds
them all the same.
**Rule:** what only the server says (audit log, mails, MCP tools, refusals, validation, console) goes into a folder of
its own, under the same keys, registered at the start of `with_services`:

```rust
app.translations(laravel::embed!("lang-server/app"));
#[cfg(feature = "mcp")]
app.translations(laravel::embed!("lang-server/mcp"));
```

- Each folder holds flat `<locale>.json` files with whole keys (`"audit.hidden_account": "…"`); subfolders are ignored.
- A later set replaces a text of an earlier one, and `lang/<locale>.json` wins over all of them.
- A text a page shows as well stays in `lang/`, and so do the administration's pages: a guest still gets those, so word
  them so that they give nothing away.

**Test:** request a guest's page in each language; no key of `lang-server/` is among its texts, the server still
translates each of them, and one text the page needs is there (or an empty page passes). Counter-proof: put one key back
into `lang/`. That finds only what somebody has moved already: 89 texts of the console and an import still went to every
guest while the test was green. So name the groups no browser needs as well (`app.console.`, `audit.`, `mail.`, `mcp.`,
an import) and assert that no key begins with one of them. In the starter the sign-in page shrank from 14.1 to 7.5 kB
gzip (laravel-rust 0.5, localization 0.9).

### 2.3 Compare secrets in constant time

A token, a signature, an API key or a stored digest compared with `==` returns at the first differing byte, and the
time tells an attacker how much of a guess was right. Compare digests, never the secret itself, with a constant-time
function (`subtle::ConstantTimeEq`, or a shared helper such as `laravel_rust_support::same_hash`), and look a token
up by a selector part, then compare its verifier in constant time. Codes under 112 bits go through `laravel::hash`
(§2.1), whose check is constant-time already. In a review, search for `==` on anything named `token`, `secret`,
`signature`, `hash` or `key`.

### 2.4 A file sealed in authenticated blocks: authenticate the last block before trusting the length

**Symptom:** a file in the STREAM format (aead-stream 0.6, AES-256-GCM, each block with its own tag, the nonce flags
the last block) is cut exactly one tag (16 bytes) past a block boundary. Playback answers 200/206 with the shorter
length and no error; only a full decryption notices.
**Why:** `open` computes the length from the file size, and a remainder of exactly one tag reads as an empty last
block. A reader with random access (`read_at`) never reads past that length, so the supposed last block is never
decrypted, and the full blocks before it pass as "not last". A special check for a remainder of 1..15 bytes covers
only part of it.
**Rule:** `open` decrypts the last block once (at most one block, e.g. 64 KiB). Only the real last block passes with
the last-block flag, so every cut, and a wrong key, fails before a byte goes out. Test: after 1..k full blocks cut at
remainders 0, 1, TAG−1, TAG, TAG+1 and BLOCK−1; `open` refuses each, and a counter-proof without the check in `open`
is red. Applies to every block-wise authenticated format with random access (laravel-rust 0.4.0).

## 3. One check, one path

### 3.1 A convenience rule next to your own throttled check bypasses it

`#[validate(current_password)]` (0.1.4 to 0.3.0) only compares the hash — no throttle. If the app has its own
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
    invalid!(email => lang::get!("auth.registration.invalid"));
}
user.name = input.name; // the in-memory model is NOT updated by a query update — mail::to(&user) would use the old name
```
A green Rust race test (`tokio::join!` of two requests) proves nothing — the test app may serialize them. Prove a race
with a row held by `SELECT … FOR UPDATE; SELECT pg_sleep(6);` in psql while two real requests run.

For a counter that crosses a threshold (lock an account after 100 failures, send one notice), holding the row with
`FOR UPDATE` isn't enough: the waiting tries run one after another once it is free, and the race never shows. Let a
held transaction (`db::begin()`) write the increment that reaches the threshold itself and commit late (300 ms),
while several tries run in parallel (`laravel::task::try_join!`); expect the consequence exactly once. Counter-proof:
drop the threshold condition from the `WHERE` of the stopping `UPDATE`, and the test must turn red
(laravel-rust-authentication 0.13.0 on laravel-rust 0.3.0).

### 3.4 A changed password hash is not a new password

`auth.attempt` rehashes on login when the cost differs from `BCRYPT_ROUNDS` and saves the model. A listener on
`Updated<User>` with `changes.has(User::password)` then "revokes tokens" on every such login. Put consequences of a
password **change** (revoke tokens, end sessions) into the actions that set a new password, not on the field. Create
test accounts with the app's cost factor, or the first login changes the state.

### 3.5 `destroy_others` does nothing for file/redis sessions

`SessionStore::destroy_others` has a no-op default; only `DatabaseStore` and `MemoryStore` override it (0.1.4 to
0.3.0). On file/redis only the password fingerprint protects — i.e. only on a password change. To end someone's
sessions without a password change (admin 2FA reset), delete by `user_id` yourself, and refuse with a clear error on a
driver other than `database` instead of silently leaving sessions alive. Before relying on a framework default
method, check which implementations actually override it.

**"End all sessions" ends the remembered browsers too.** A browser with a "stay signed in" cookie comes back with a
new session on its next request (`remember::restore`), so deleting sessions alone leaves it signed in. Every path that
ends someone's sessions — a console command (also `--all`), an admin action, the owner's "sign out everywhere", a
stolen cookie — deletes the remembered rows as well, in the same transaction and in the crate's lock order (§7.4).
Test it with a remembered browser: after the command, its next request lands at the sign-in page.

**Signing out without a new session ID ends everything the session held.** `session.flush()` and `forget("_auth")` keep
the ID, unlike `auth.logout()` and `invalidate()`; with a driver that merges overlapping requests, what another request
stored meanwhile (a token shown once) must not stay for whoever signs in next (`laravel-rust-backend` §10).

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

### 3.7 Revoking on an event fails open when a build leaves the listener out — check a security stamp when reading

**Symptom:** a listener on `PasswordChanged` revokes the account's API tokens (and OAuth grants end with them). The
app has a Cargo feature that leaves API tokens out. A build without it sees the new password, has no listener and
revokes nothing; the next build with the feature takes the old token again, and an agent refreshes its grant. Same
for any consequence that lives only in code a feature (or a switched-off module) removes.
**Cause:** revoke-on-event is fail-open: the consequence happens only if the code that knows the tokens runs at the
moment of the event. Rows survive in the database whatever code is built.
**Standard:** ASP.NET Identity's security stamp; OAuth 2.0 Security BCP, RFC 9700 §4.14.2 (refresh tokens end on a
password change).
**Rule:**
- Keep one timestamp per account, `credentials_changed_at`, written in the **core** of the app (no `cfg`) by
  listeners for every event that should end access: new password (reset and change), a second factor reset by an
  admin, sessions ended by an admin or the console, an account switched off or on (§3.12). Not for the person's own
  e-mail change or own 2FA setup.
- Check it whenever a token is **read**: the token guard refuses a token whose `created_at < stamp`; the OAuth
  refresh and code exchange refuse a grant/code given before it (`invalid_grant`, revoke the grant with its own
  reason). laravel-rust-api-tokens 0.5.1 asks the holder through `HasApiTokens::tokens_valid_since()` (default
  `None`, so implement it), laravel-rust-oauth 0.4.1 uses the same method. An enum that wraps several holder kinds
  must delegate it, or the default `None` fails open again.
- Use a strict `<`: a token made in the same request right after the change must keep working. DB time columns keep
  microseconds, `Timestamp` nanoseconds; test the boundary with the stamp set to the token's own `created_at`.
- In tests, set the stamp with the app clock (`laravel::now()`), not SQL `now()`: inside the test transaction
  Postgres `now()` is the transaction's start, earlier than the token, and the test proves nothing.
- Backfill the column in its migration only from data that is really there (e.g. the latest matching row of a
  security log), and document what the log's retention misses.
- Keep the immediate revoke listener as tidying; the stamp is the guarantee. Show tokens from before the stamp as
  expired on the token pages, so the UI says what the guard does.
- Test the build sequence directly: write the stamp and leave the token row (what the build without the feature
  does), then in the full build expect 401 for the token and `invalid_grant` for the refresh; counter-proof with
  `tokens_valid_since` returning `None` turns both red.

- Read what can be revoked (a token, a session) from the write server: `ApiToken::query().use_write_connection()`. From
  a read replica a revocation counts only once the replica has caught up (laravel-rust-api-tokens 0.11).

(laravel-rust 0.3.0, laravel-rust-api-tokens 0.5.1, laravel-rust-oauth 0.4.1.)

### 3.8 `Auth::login` tells the app's listeners — call it only once every factor is through

**Symptom:** after the upgrade to laravel-rust 0.4 a listener on `laravel::auth::events::LoggedIn<U>` (or
`UserAuthenticated<U>`) runs for someone who typed the right password but never passed the code, passkey or link step.
**Cause:** since 0.4 `Auth::login` dispatches `LoggedIn` and `UserAuthenticated`, and `Auth::logout` `LoggedOut`. A
flow that logs the user in early and lets a middleware hold them at the second step (or ends the session there) is
safe for the session but tells every listener "signed in".
**Rule:** keep the half-signed-in state in the session under your own key and call `auth.login` only when the last
factor is checked, on every path that reaches a second factor (password, link or code from the mail, passkey without
user verification). Confirming the password for sudo is no sign-in: don't call `login` there. Test each path with
`event::fake()`: after the first step plus a follow-up request `assert_not_dispatched::<LoggedIn<User>>()` and
`UserAuthenticated`, after the factor `assert_dispatched`; counter-proof with `auth.login` moved before the challenge.
(laravel-rust 0.4.0.)

### 3.9 A permission the framework reads from a missing value: your own guard has to set it

**Symptom:** after the upgrade to laravel-rust 0.6 or later a read-only token passes `RequireScopes` on a route, and
`user.token_can("posts:write")` in a policy says yes to it.
**Cause:** the framework reads what a credential may do from `laravel::auth::Scopes` in the request's extensions. A
`RequestGuard` that inserts none counts as "every scope": right for a session, wrong for a limited token. Nothing fails
to compile, and the package's own checks stay green, because they ask the token.
**Rule:** wherever a missing value means "allowed", every guard of your own sets the value, and only when it lets
somebody in. Take the abilities *after* the check of what the holder may still give, not the stored ones, or the token
may do more than its holder:

```rust
async fn user(&self, request: &mut Request) -> laravel::Result<Option<U>> {
    match authenticate::<U>(request).await? {
        // `token.abilities`: what the holder may still give, not what was stored.
        Ok(Authentication { token, holder }) => {
            request.extensions_mut().insert(Scopes::from_iter(token.abilities.0));
            Ok(Some(holder))
        }
        // Nobody found: insert nothing and let the next guard decide.
        Err(Rejection::Missing) => Ok(None),
        Err(rejection) => Err(rejection.into_error()),
    }
}
```

- **An endpoint that checks its callers itself has no such value either** (an MCP endpoint, a webhook for agents):
  behind no guard `token_can` is always `true`, so a policy shared by a route and a tool is strict in the route and open
  in the tool. Ask the token there (`McpRequest::token()`, `CurrentCaller::Token(token)` with `can`), and say so in the
  guide.
- **A right doesn't know the token.** `RequirePermission` asks what the person may do, not what the token may: a token
  for reading, held by an administrator, passes it on a route that writes. Routes a token can reach need both,
  `RequirePermission` and `RequireScopes::all(["orders:write"])`, or `token_can` in the policy. Test with
  `.acting_as(&admin).with_scopes(["orders:read"])` → `403`, and the same with the right scope → through: without
  `with_scopes` a test's user holds every scope and shows nothing.
- At every framework upgrade search the release for new checks that fall back to "allowed", and list your guards and
  entrances against them.

**Test:** a token without the ability is refused by `RequireScopes` and by `token_can`, one with it passes both, and one
whose holder lost the right is refused. Counter-proofs: without the insert, and with the stored abilities; each must go
red (laravel-rust 0.7.0, laravel-rust-api-tokens 0.11).

### 3.10 The framework's own second factor beside yours: refuse to start, and stop at sign-in

**Symptom:** an application with the framework's second factor (0.6: a field `two_factor` on the user type) takes in a
package or a flow of its own for signing in. Everyone enrolled there comes in with the password alone.
**Cause:** only `Auth::attempt` and `.with_two_factor()` ask for the framework's code; `auth.login(&user)` never does.
Two systems for one factor don't know each other.
**Rule:**
- Refuse to start while `U::TWO_FACTOR_FIELD.is_some()`, and name the field.
- That isn't enough: a user type that implements `Authenticatable` by hand can return data from `two_factor()` without
  naming the field. Ask `user.two_factor().is_some()` again at **every** place that signs somebody in, the return by a
  remember cookie included (before the cookie is renewed), and stop there. It costs no query.
- **The message says the safe step first.** "Take the field off and move the accounts" invites the dangerous half: the
  application starts again, and the accounts have no second factor. Write "First move the accounts …; only then take
  the field off."
- The guide's order: a migration that moves the accounts and the removed field in **one** release; stop the old release;
  run `migrate`; only then take requests. Leave the column until a later release. Carry over the last used time step, or
  a code already spent works a second time.
- Warn of the framework's other ways past yours: its recipe for mobile apps (`auth.validate`, then
  `PersonalAccessToken::create`) makes a token without the second factor, lock or expiry; `Auth::confirm_password` asks
  for the password alone.

**Test:** enroll an account through the framework's own routes, then try password, link, mail code, passkey and remember
cookie: nobody comes in; before the enrollment each way worked (the positive control). Run the migration and sign in
with the next code; the spent one is refused (laravel-rust 0.7.0, laravel-rust-authentication 0.22).

### 3.11 A session check on `web` doesn't run on `api` routes that take the session

**Symptom:** an application calls `middleware.stateful_api()` (laravel-rust 0.6) so that its frontend's session works on
`api` routes. A session that is too old, of a locked account, or without the second factor it must have is refused on
`web` and still works on `api`.
**Cause:** `stateful_api()` runs only the cookie, session and CSRF middleware there, not what you or a package appended
to `web`.
**Rule:** append every check of a session to both groups, and tell it which group it is in:

```rust
app.middleware().web(|web| web.append(RequireSecondFactor::on(RouteGroup::Web)));
app.middleware().api(|api| api.append(RequireSecondFactor::on(RouteGroup::Api)));

// first line of the check: a request with a token has no session, and that is no mistake on `api`
if self.group == RouteGroup::Api && request.session().is_err() {
    return Ok(next.run(request).await);
}
```
- On `web` a missing session stays an error, or the check falls away unnoticed when the setup is wrong.
- On `api` the refusal is always `403` as JSON, also without an `Accept` header, never a redirect to a page.

**Test** on an `api` route with the session's cookie: too old, locked, second factor missing; next to them a good
session that passes, and a request with a token that passes and costs no query more than before (count them).
Counter-proof: the `api` line taken out (laravel-rust 0.7.0, laravel-rust-authentication 0.22).

### 3.12 Switching an account off ends its access, and so does switching it on

**Symptom:** an account is switched off and later on again, and an old session, a remembered browser, an open reset or
sign-in link, an API token or a connected agent works again. **Cause:** an `is_active` check only refuses while the
account is off. **Rule:** in the transaction that changes `is_active`, in both directions (accounts switched off by an
older version, or directly in the database, still hold everything):

```rust
db::transaction(async |_| { // only when `is_active` changes: a save that leaves it alone ends nothing
    update!(user { is_active, credentials_changed_at: laravel::now() }).await?; // the stamp of §3.7
    laravel_rust_authentication::revoke_everything(&user).await?; // sessions, remembered browsers, links
    user.revoke_tokens().await?; // API tokens; OAuth grants end through `TokensRevoked`
    Ok(())
})
```
- Drop a pending address change too; for holders that sign in with client credentials remove their OAuth clients.
- Only the stamp stops an authorization code given just before: revoking tokens leaves unused codes, and once the
  account is on again within the code's lifetime it is exchanged for a new grant.
- Whatever creates a token checks `is_active` on the locked row, or a request already running leaves one behind.
- Sessions are found only with `SESSION_DRIVER=database` (§3.5).

**Test** right after switching off, on the database: no row in `sessions`, `api_tokens`, the grants; then switch on and
expect the old cookie, the remembered browser and the token to be refused. Fetch a code, switch off and on, and expect
`400 invalid_grant` for the exchange. Counter-prove each path on its own (browser, MCP, console; off and on): switching
on revokes too and hides a switch-off that ends nothing (`laravel-rust-testing` §1). Checked with laravel-rust 0.7,
laravel-rust-authentication 0.23, laravel-rust-api-tokens 0.11, laravel-rust-oauth 0.14.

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

### 4.1b A host check against DNS rebinding works in every environment and reads the host itself

**Symptom:** an endpoint that local tools reach on `localhost` (an MCP server) is meant to refuse a page on another
site that points its own name at the server. The framework's `TrustHosts` is off in `local` and `testing`, exactly
where such tools run, and `request.host()` turns a missing or broken `Host` into `localhost`.
**Standard:** MCP Streamable HTTP transport ("servers MUST validate the Origin header … to prevent DNS rebinding"),
RFC 9110 §7.2 (one `Host`), RFC 3986 §3.2 (authority, user info).
**Rule:**
- Check in every environment, before anyone signs in, and answer `403`.
- Read `X-Forwarded-Host` (the kernel leaves it only from trusted proxies), else exactly one `Host`, else the URI
  authority (HTTP/2). Refuse no host, `Host` twice, user info (`@`) and anything that doesn't parse.
- Compare the bare name: port removed (`[::1]:8080` keeps its brackets), one trailing dot removed, case ignored.
  Allow the host of `APP_URL`, the loopback names and the configured ones, with `*` for any and `*.x` for
  subdomains only, as `trust_hosts` does.
- Log a refusal with the host it named, or say that none could be read; an empty `host=""` field tells an
  operator nothing.
- Trust every proxy (`trust_proxies(["*"])`) only where the application is reachable through the proxy alone, or
  anyone forwards the host they like.

(laravel-rust-mcp-access 0.7.0 on laravel-rust 0.3.0.)

### 4.1c Something that follows the request's host: only trusted hosts, one spelling, and kept per host

**Symptom:** a value built from the host a request names, such as a per-tenant OAuth issuer (`iss`, the `aud` an
assertion must name, the metadata's endpoints) or a per-host resource URL, is right for normal requests and still
wrong at the edges: `Host: .tenants.example` passes a `*.tenants.example` pattern, one tenant gets two issuers, a
shared cache hands one host's answer to another, or a consent started under one host is answered under another.
**Cause:**
- The framework's host validation accepts a leading dot and empty labels (`.tenants.example`, `a..tenants.example`),
  and `url::Url::parse` keeps them; a suffix match on `.tenants.example` needs a non-empty label before it.
- `Url::parse` already lowercases the host and drops the default port of the URL's *own* scheme. A unit case such as
  `https://t.example:443` therefore never reaches your "drop the default port" branch; only a port of the *other*
  scheme does (`http://t.example:443` when the value uses `https`, as behind a proxy that ends TLS).
- `Host` is part of every cache's key, `X-Forwarded-Host` is not. A response marked `public` that now depends on the
  forwarded host can be cached under the wrong one.
- Session state kept between two requests (a pending consent) is shared across hosts when the session cookie is
  (`SESSION_DOMAIN=.tenants.example`).
**Standard:** RFC 8414 §2/§3.3 (one issuer, the client compares it), RFC 9207 (`iss`), RFC 7523 §3 (`aud`),
RFC 9111 §4.1 (`Vary`).
**Rule:**
- Follow the host only for hosts the application names (`trust_hosts` syntax: a name, `*.x` for subdomains with a
  non-empty label, `*` only behind a host check that already refused the rest); every other host gets `APP_URL`'s
  value, and `APP_URL`'s own host keeps `APP_URL` as written, whatever port it names.
- Write it one way: the scheme of `APP_URL`, lower case, one trailing dot removed, a port only when it isn't that
  scheme's default.
- Send `Vary: X-Forwarded-Host` on a cacheable response that depends on it.
- Store the host-derived value with state that waits for a second request, and refuse an answer under another one
  as expired.
- Mutation-test each branch: test cases for `.x`, the other scheme's default port and `APP_URL`'s host on another port.

(laravel-rust-oauth 0.7.0 on laravel-rust 0.3.0.)

### 4.1d A callback from a service on the same server meets `TrustHosts`

**Symptom:** a service next to the app (a media server's webhook, a neighbour's health probe) posts to
`http://127.0.0.1:<port>/…`, and every request answers `400 Bad request` ("the host `127.0.0.1` isn't trusted"), even
`GET /login`. Feature tests and an E2E stack with `APP_ENV=local` pass.
**Cause:** `trust_hosts([host of APP_URL])` compares the `Host` header, and the sender writes `127.0.0.1`; most such
senders can't set another. `TrustHosts` is off in `local` and `testing`, so nothing before production sees it.
**Rule:**
- Point the callback at the app's public name (`https://app.example.com/…`). On the app's own server that address
  stays on the loopback interface, and the reverse proxy passes the trusted host along.
- Or, when the app's port listens on `127.0.0.1` only, trust the loopback name on purpose, with that reason next to
  the `trust_hosts` call.
- Prove every callback once outside `local`/`testing`: `curl -H 'Host: 127.0.0.1' http://127.0.0.1:<port>/login`
  answers `400`, with the app's host the route answers.

(laravel-rust 0.3.0.)

### 4.1e A certificate gate reads a host with the same rule as the router

**Symptom:** the endpoint a web server asks before it gets a certificate on demand (Caddy's `ask`) says yes to
spellings of a tenant's host that no request is ever answered at: `ａｃｍｅ.example.com` (full-width letters),
`acme。example。com` (U+3002), `acme%2Eexample.com`. Answers that say yes don't count towards a flood limit that
counts refusals.
**Cause:** two readings of one host. The router compares the bare `Host` (trimmed, one trailing dot removed, ASCII
lower case); the gate parsed the asked name with `url::Host::parse`, which percent-decodes and maps through IDNA. What
the parser normalises, a request never does, and the spellings grow with every letter.
**Rule:**
- Say yes only to a name whose parsed form equals its bare form, the spelling a request has; refuse every other one
  and count it. Unicode domains stay reachable as their punycode form: SNI is always an A-label.
- One function for the bare host, used by the router, by the gate's check of the application's own hosts and before
  the parser.
- One test that asks the gate and sends a request for each spelling: full width, `。`, `%2E`, two trailing dots, upper
  case with one trailing dot; mutation-test the equality.

(laravel-rust-multi-tenant 0.3.0 on laravel-rust 0.4.0.)

### 4.1f One function normalizes a host, and nobody normalizes twice

**Symptom:** two packages that must agree on a host don't: a token issued for `https://shop.example` is refused at an
endpoint that calls itself `https://shop.example:443`. Or `Host: shop.example..` counts as the trusted `shop.example`.
**Cause:** each had its own copy of the rule. And a caller that already used the bare name asked a function that takes
one trailing dot off again: one dot each, so two dots passed.
**Rule:** one shared rule (laravel-rust-support 0.3: `bare_host`, `TrustedHosts::trusts`, `TrustedHosts::issuer`). Give
`trusts` the host **as the request named it**, never one you cut before:

```rust
let host = bare_host(named.host()); // to compare with the application's own host
let is_admitted = own.as_ref() == Some(&host) || trusted.trusts(named.host()); // not `trusts(&host)`
```
**Test** with a table of spellings, each run through every package that reads hosts, comparing the answers: upper case,
one trailing dot, two trailing dots, the scheme's own port and another, port 80 behind TLS, a leading dot, an empty
host, a subdomain, a look-alike suffix (`eviltenants.example`), user info, a path, a space, Punycode, IPv6 with and
without brackets, short and long. 26 such spellings gave one issuer in both packages. When you replace old copies, run
old and new on the same generated inputs and explain every difference. Counter-proof: hand the bare host to `trusts`;
the case with two dots must go red.

### 4.2 `request.uri()`/`path()` return the *original* URI

After a middleware rewrites `request.uri_mut()`, the router matches the new path, but `uri()`, `path()`, `url()` still
return axum's `OriginalUri`. Path checks before routing therefore see the client's path (good against bypasses); for
the internal path read `into_http().uri()`. Test bypasses with raw requests through `into_router().oneshot(..)`.

### 4.2a A path check before routing must match every spelling the router takes

**Symptom:** a middleware that hides a route at some hosts with `request.path() == "/.well-known/x"` answers `404`
for the exact path, but `/.well-known/x/` and `/.well-known/x//` still reach the route and answer `200`.
**Cause:** the router also takes a route with one or more trailing slashes (laravel-rust 0.3.0); `path()` is the
client's raw path. Doubled inner slashes, other letter case, `%2F`, `;x` and dot segments don't match a route.
**Rule:** don't compare one exact string. Decide by prefix on a normalized path (lowercase, `%2f` → `/`, empty
segments dropped) in a **global** middleware, before routing, the session and the sign-in, so a guest gets the same
`404` as anyone else instead of a redirect to the login. Test a table of spellings (trailing `/`, `//`, `///`,
leading/inner `//`, `%2F`, `%252F`, case, `;x`, `/./`, `/../`, encoded letters, query) × methods (GET, HEAD, OPTIONS,
the route's write method) and prove the guard by mutation (exact comparison instead → red).

### 4.3 The test client always sends `Sec-Fetch-Site: same-origin`

Every write in a test passes `PreventRequestForgery` via the fetch-metadata path; the token path is never exercised.
Test it explicitly with `.header("sec-fetch-site", "same-site")`. `X-XSRF-TOKEN` expects the **encrypted** cookie
value, URL-decoded — the test client's `response.cookie()` returns the decrypted value, so read `set-cookie` yourself.
Real browsers over HTTPS rarely see a CSRF refusal (`403` with `X-CSRF-Error`, 0.2 and older `419`) at all; an
expired session redirects silently to login. Secure cookies are not stored by curl over plain http: probe over HTTPS
before calling such a refusal a finding.

### 4.4 `Redirect::back()` and the `Referer`

`Redirect::back()` took the `Referer` header unchecked up to 0.2.0; since 0.3.0 it takes it only from the same
origin, then the session's previous URL, then `/`. On 0.2 and older never call `back()` from a `GET` handler or a
CSRF-exempt route. On any version, a `back()` whose target matters (after a form that changed something) is better a
redirect to a named route: the previous URL below is easy to get wrong.

Without a `Referer` (pages with `Referrer-Policy: no-referrer`, fetches, some privacy settings) `back()` returns
the session's previous URL. `StartSession` records it for every `GET` that matched a route and is neither ajax
(`X-Requested-With`) nor a prefetch (`Sec-Purpose`/`Purpose`/`X-Moz`). A script that polls a JSON route with
`fetch()` therefore becomes "the previous page": a failed form post goes back to JSON. Mark such calls as prefetch,
not ajax — `X-Requested-With` also makes `expects_json()` true and turns error pages into JSON. The framework has
no per-route exemption and `set_previous_url` is crate-private; the key is `_previous.url`
(`Session::previous_url()` reads it).

### 4.5 A connection derived from the app's database URL keeps its query, and the query wins

**Symptom:** a per-tenant connection (or a read-only role) is made from the app's `DATABASE_URL` with
`url::Url::set_username`, `set_password` and `set_path`; a unit test on the URL text is green. Yet
`SELECT current_user` on that connection names the **central** role: the app's URL was
`postgres://db/central?user=app&password=…`.
**Cause:** `set_*` changes only the user info and the path; the query stays. The framework's own PostgreSQL URL
parser (laravel-rust-database 0.3, `parse_postgres_url`, which feeds tokio-postgres; not sqlx) reads the URL parts
first and the query **after** them, as libpq does: `user`, `password`, `dbname`, `host` (also a Unix socket path),
`port`, `options`, `sslcert`/`sslkey` override what the code set. It ignores unknown keys silently and reads no `PG*`
environment variables. With `?dbname=` the derived
connection opens the central database, which PUBLIC may connect to by default.
**Rule:**
- Don't carry the query over blindly. Keep only parameters the driver reads and that are harmless (`sslmode`/`ssl-mode`, `sslrootcert`,
  `application_name`, `statement_cache_capacity`/`statement-cache-capacity`; `ssl-ca` and `ssl-root-cert` are MySQL
  or nothing to it, so listing them only hides a CA that is never used), check them with the same `url` query
  parser the driver uses (it decodes `%75ser` to `user`), and refuse to start when the base URL names `user`, `password`, `dbname`, `options`,
  `sslcert` or `sslkey` in its query. Decide on purpose whether `init_sql` of the base connection belongs to the
  derived one.
- Read every part of the URL as the driver does, the path too: the driver decodes `%xx` in the database name, so a
  check on the raw path text (`/central` against `/%63entral`) misses what the driver opens. Take the name after
  decoding, or refuse a path with `%`.
- Test the behavior, not the string: over the derived connection, `SELECT current_user, current_database()` must
  give its own role and database, with the base URL carrying credentials in its query. A test that connects with
  hand-built credentials (to prove "role A can't open B") says nothing about the code's connection.

(laravel-rust 0.3.0.)

### 4.6 A format rule that lets "anything else" through skips the character check

**Symptom:** a field that only gets its own format rule (here a VAT number: strict pattern for EU prefixes, free text
for every other) answers `500` to a value with a NUL byte, and stores a right-to-left override or a zero-width space
unchanged. Every other text field of the same form refuses both as a field error.

**Cause:** the format rule normalizes (strips spaces, dots, dashes, upper-cases) and accepts the "other" branch as it
is. Normalizing is not filtering: control and format characters survive it. Postgres refuses NUL in `text`/`varchar`
on the insert, so the error surfaces as a database failure, not as a validation error. The same input struct behind an
MCP tool has the same hole.

**Rule:** every free-text field gets the app's printable-text rule (no `Cc`/`Cf` characters) **in addition** to its
format rule, including fields whose format rule "mostly" pins the characters down. In the invalid-input test of each
such field, send a NUL and a U+202E once each and expect a field error, not a 500 and not a stored value.

(laravel-rust 0.1.5 to 0.3.0, Postgres 17/18.)

**Check the length of what you store, not of what was typed.** A rule `max_length(20)` on the input, then a
normalizer that upper-cases (`char::to_uppercase`), lets `ß` (→ `SS`) or `ﬃ` (→ `FFI`) grow past the column:
12 × `ß` passes validation and the insert answers `500`. Validate the normalized value (length and allowed
characters), or make the rule run on it. Same for `to_lowercase` on addresses (`İ` → `i̇`).

**The framework's `email` rule is no printable-text rule either.** It refuses `Cc` characters only: a local part with
U+202E (right-to-left override), U+200B (zero width space), U+FEFF or, quoted, U+2028 passes and is stored as typed.
`a<U+202E>moc.evil@x.de` then shows as `aed.x@live.com` in every list. Refuse `Cc`, `Cf`, `Zl`, `Zp` **and**
`Default_Ignorable_Code_Point` (icu_properties): the last catches what isn't `Cf`, such as the Hangul fillers U+3164
and U+115F, U+034F and variation selectors; U+2800 (blank Braille) needs its own check. When you show an
internationalized domain in Unicode, check each label twice (UTS #39): mixed scripts (`pаypal` with a Cyrillic `а`)
and whole-script look-alikes (`раураӏ` all in Cyrillic, `ı`), whose confusables skeleton is ASCII
(`unicode_security::skeleton`; ICU4X has no confusables data). Show either in ASCII, unless, as browsers do, the label
is in exactly one non-Latin script that is also the TLD's (`сосо.рф`). (laravel-rust 0.3.0.)

**A rule of your own skips what the framework counts as blank.** A `ValidationRule` runs on a value only when it isn't
blank, unless `implicit()` returns `true`; and blank is a text of nothing but spaces, `\t`, `\n`, `\r`, NUL and
`\u{b}`. A region of one NUL passes a printable-text rule and reaches the insert (Postgres: `500`). Return `true` from
`implicit()` and let the rule itself pass a missing value. A request's strings come trimmed of NUL and spaces at both
ends (as Laravel's `TrimStrings`), so a route test that sends `"Ada\u{0}"` passes for the wrong reason: put the
character in the middle (`"A\u{0}da"`), and test the ends through the function that takes the input struct. A rule
with nothing to await implements `validate` as `std::future::ready(self.check(field))`, not as an `async fn` (clippy
`unused_async`). (laravel-rust 0.3.0.)

**One rule per kind of field, the same on every way in.** One-line fields (names, street, city, a label, a function)
refuse every `Cc`, `\r`, `\n` and `\t` included; multi-line fields (a note, an address's extra line) keep exactly
`\r`, `\n` and `\t`; names also refuse the bidi embeddings, overrides and isolates (U+202A to U+202E, U+2066 to
U+2069), which show a name as another; LRM/RLM stay allowed, so do Arabic and Hebrew names. Test the refusal through
every way the input struct is reached (create and update, nested lists, a sub-resource, the MCP tool, the function)
and the keeping of line breaks against the stored value, not only the response. (laravel-rust 0.3.0.)

### 4.7 A role that may only sign in still opens every database `PUBLIC` may connect to

**Symptom:** a tenant's role is made `LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT`, its own database gets
`REVOKE CONNECT, TEMPORARY … FROM PUBLIC`, and the test "role A can't open B's database" is green. Yet the role opens
the central database, `postgres` and `template1`. There it makes TEMP tables, reads the catalog (every database, table
and column name, function sources) and calls every function `PUBLIC` may execute. On a database first created before
PostgreSQL 15, `PUBLIC` may also create objects in `public` (the search_path attack of CVE-2018-1058).
**Cause:** PostgreSQL grants `CONNECT` and `TEMPORARY` on every new database to `PUBLIC`. Revoking it on the tenant's
database closes only that one. `dblink`, `postgres_fdw`, `pg_read_file` and `COPY … TO` a file stay refused, as they
need a superuser or a `pg_*` role.
**Rule:**
- Close every database on the server that tenants mustn't open, after granting `CONNECT` to the roles that use them:
  `GRANT CONNECT ON DATABASE app TO app, provisioner; REVOKE CONNECT, TEMPORARY ON DATABASE app, postgres, template1
  FROM PUBLIC;`. Point the provisioning URL at a database it was granted (the app's), not at `postgres`.
- Let the code refuse instead of trusting the setup: before making a tenant, `SELECT datname FROM pg_database WHERE
  datname IN (<central>, 'postgres', 'template1') AND datallowconn AND has_database_privilege('public', oid,
  'CONNECT')` must find nothing.
- Say in docs what the code ensures ("opens no other tenant's database"), not more ("no other database").
- Test with the tenant's real credentials against the central database, `postgres` and `template1`.

(PostgreSQL 18, laravel-rust 0.3.0.)

### 4.8 A role with `CREATEROLE` keeps the `ADMIN OPTION` on every role it made

**Symptom:** a provisioning role (no superuser, `CREATEDB CREATEROLE`) makes a tenant's role, takes it on with `GRANT
tenant TO CURRENT_USER` to make the database the tenant's, and gives it up with `REVOKE tenant FROM CURRENT_USER`. A
test proves it can't open the tenant's database afterwards. Yet one `GRANT tenant TO CURRENT_USER` again, or `ALTER
ROLE tenant PASSWORD '…'`, opens every tenant's database.
**Cause:** from PostgreSQL 16 on, the creator of a role gets a membership `WITH ADMIN OPTION`, granted by the bootstrap
superuser. `REVOKE` removes only the creator's own grant. `REVOKE ADMIN OPTION FOR …` fails with "permission denied to
revoke privileges granted by role postgres", and `createrole_self_grant` changes nothing. Without the ADMIN OPTION the
role couldn't drop or alter the role either, so clean-up needs it.
**Rule:** treat the provisioning credentials like a superuser's. Give them only to the process that makes tenants (a
console command, a central worker), never to the web process or a tenant's process, and say so in the docs. Giving the
role up after use only prevents opening a tenant's database by accident; don't call it a boundary.

**Trap — `remove_env` isn't enough while the variable is in `.env`:** `Env::from_process` reads `.env` from the
working directory and fills in every variable the process doesn't have. A child started with `.remove_env(VAR)` in the
app's folder reads the variable straight back from `.env` (seen with strace: the child's `execve` has no `VAR`, its
`read` of `.env` has it). So:
- Keep such a secret out of `.env`: a file only root reads (`/etc/<app>/provision.env`, 0600), handed by a small sudo
  wrapper to the one command that needs it (`exec runuser -u <app> -- ./app tenants:create "$@"`, no shell), or as a
  systemd `EnvironmentFile=` of that one service.
- Make the child refuse to boot when it sees the variable anyway, naming the variable, never its value.
- Processes of the same user can read each other's `/proc/<pid>/environ`; `ProtectProc=invisible` hides only other
  users' processes. Give each service its own PID namespace (`PrivatePIDs=yes`, systemd 257+): the program runs as
  PID 1 there, so it must handle SIGTERM and reap its children (a laravel-rust 0.3 binary does: restart in ~80 ms, no
  zombies). The console command and its own children still share one namespace and user.
- **`PR_SET_DUMPABLE` doesn't survive `exec`.** A holder of a secret that hides its own `environ` with it gives the
  secret away to every program it starts: `exec` makes the child dumpable again, and `laravel::process::Process`
  passes the whole environment on (seen: `pg_dump` started while a tenant was deleted carried the provisioning URL
  with its password). Start helper programs with `.without_inheriting_env()` and an allowlist (`PATH`, `HOME`,
  `LANG`, `LC_ALL`, `LC_MESSAGES`) plus what the program needs (`PGPASSWORD`); a program that counts as the app itself
  (its process for one tenant) gets at least `.remove_env(VAR)`, with the variable kept out of `.env` (see the trap
  above). Test with a fake program first in `PATH` that writes
  its environment to a file and then `exec`s the real one, and assert the file exists: without that, the test passes
  because the fake never ran. `.quietly()` also empties `error_output()`, so a failure reads "pg_dump failed: " with
  no reason; keep the error output for the message (laravel-rust 0.3.0).

Reviewing:
`SELECT r.rolname, m.admin_option, g.rolname AS grantor FROM pg_auth_members m JOIN pg_roles r ON r.oid = m.roleid
JOIN pg_roles g ON g.oid = m.grantor WHERE m.member = 'provisioner'::regrole`.

(PostgreSQL 16–18.)

**A clean-up doesn't recognize its own by the name.** Discarding a half-made tenant dropped the role and the database
that carried the tenant's name, also when they had been there before and belonged to someone else. Set a mark in the
same step that creates the thing (a comment on the role, a row written with it), bound to your own record, and delete
only what carries it. Test with a foreign role of the same name: it and its database stay (laravel-rust-multi-tenant
0.6).

**Reading `std::env` directly is right here.** `writing-laravel-rust-apps` puts environment access in `src/config/`,
and for settings that holds. A child process's environment is an allowlist built from the parent's real environment
(`std::env::vars()` filtered by name), not configuration; build it next to the spawn and say why in a comment.

### 4.8a A dump of the app's database restored as a superuser runs the app's code as that superuser

**Symptom:** a helper script loads a dump into a throwaway database as `postgres` (`createdb`, then `pg_restore
--no-owner | psql`) only to read something out of it. The real restore runs as the app's role, and every test is green.
Yet a function the app made in its own database, used in a `CHECK`, runs with superuser rights while the data is
loaded, and `COPY … TO PROGRAM` gives a shell as `postgres`.
**Cause:** loading the data evaluates `CHECK` constraints with the rights of the role that loads. With `--no-owner`
that role also owns the tables, so expression indexes built during the load run as it too. `--no-owner` only changes
who owns the objects afterwards; it protects nothing.
**Rule:** treat every dump of an app's database as written by the app, also a `before-restore` dump. Make the database
with `createdb -O <app>` as `postgres`, then load and read it as `<app>`; only `dropdb` stays with `postgres`.
Otherwise a taken-over app crosses the line between the apps through the restore.
**Probe:** the app's role makes a function that writes a file only when `current_setting('is_superuser') = 'on'`, used
in a `CHECK` on one of its tables. Dump it, restore it as `postgres`: the file appears (`uid=…(postgres)`). Restore it
as the app's role: no file, same data. (PostgreSQL 18.)
**Not a wall:** loading as `postgres` with `SET ROLE <app>` or `SET SESSION AUTHORIZATION <app>` in front changes
nothing: the dump's code runs `RESET ROLE` / `RESET SESSION AUTHORIZATION` and is superuser again (probe: both write
the file). The session's *signed-in* role is what counts. The same holds for every read as `postgres` in an app's
database: `SELECT … FROM tenants` as `postgres` finds a view `postgres.tenants` the app made first (search path
`"$user", public`) and runs it as the superuser. Read as the app's role.
**A tenant whose password the script doesn't hold** (multi-tenant: it is encrypted with the app's key): sign in as a
role made for that one load: `LOGIN`, nothing else, `VALID UNTIL` an hour ahead, a `COMMENT` that marks it as yours,
`GRANT <tenant> TO it WITH INHERIT TRUE, SET TRUE`, then `SET ROLE <tenant>` and load in one transaction; afterwards
`REASSIGN OWNED BY it TO <tenant>; DROP OWNED BY it` in the database, `DROP ROLE`. Without INHERIT a dump whose code
resets the role fails with "permission denied for schema public". Name it so no tenant can be called that (`<app>__…`
when slugs start with a letter or digit), stop when a role of that name lacks your mark, and drop a marked leftover of
a killed run first. Hand the server only the SCRAM-SHA-256 verifier, computed client-side (RFC 5802/7677: 4096
iterations, 16-byte salt; it equals what `psql \password` stores for the same salt), so `log_statement = all` or an
error never logs the password; the password reaches `psql` through `PGPASSWORD`, never argv. The secret is not the
limit, though: the role may set its own password (`ALTER ROLE CURRENT_USER PASSWORD …`, probed), so a dump's code can
leave a way in. What bounds it is `VALID UNTIL` and that it holds no more than the tenant's rights.
**Clean up against the tenant:** the tenant owns its database, and its code, as the dump loads, may set `role` or
`default_transaction_read_only` for it (`ALTER DATABASE … SET`), revoke its own `CONNECT` or set `CONNECTION LIMIT 0`,
then `RESET ROLE` and make a table as the load's role. (`ALLOW_CONNECTIONS false` it can't: PostgreSQL refuses it for
the current database, and a tenant reaches no other.) The clean-up as `postgres` in that database then fails or runs
as the tenant, `DROP ROLE` fails, and under `set -e` a failing step ends an `EXIT` trap before it restarts the app.
So: find the databases by owner (`pg_has_role(<role>, datdba, 'MEMBER')`), not by `CONNECT`: a tenant can't change
its database's owner or make one; connect with startup options, which go before database settings
(`PGOPTIONS='-c role=none -c default_transaction_read_only=off -c statement_timeout=0 -c lock_timeout=0 -c
transaction_timeout=0 -c local_preload_libraries='`; `transaction_timeout` only from PostgreSQL 17, an older server
refuses the connection over it); `local_preload_libraries` because a tenant may `ALTER DATABASE|ROLE … SET` it to a
library that doesn't exist, and every connection then ends with FATAL; first `NOLOGIN`, then end the role's sessions
a killed run left (`pg_terminate_backend`);
and write the trap's step as `clean_up || echo … >&2`. Before reading or loading a tenant's database, set it back as
it was made (`ALTER DATABASE … RESET ALL`, `WITH CONNECTION LIMIT -1 IS_TEMPLATE false`, `GRANT CONNECT` to the
owner): a dump without `--create` carries none of that, and otherwise one tenant stops the restore of every tenant
after it. (PostgreSQL 18.7.)
A tenant's role may also change its own password (every role may), and the dump that signs in with the stored one
fails every time; and a session it keeps open can undo the reset before the dump. Before a deletion's dump set the
stored password again (`ALTER ROLE … PASSWORD`, the provisioner has ADMIN on it) and end the role's sessions
(`pg_terminate_backend`); give the membership the provisioner took back when the deletion fails. One that knows the
password can still reconnect in between: the deletion then fails safely (tenant stays suspended, no drop without a
dump) and says so. (laravel-rust-multi-tenant 0.4.4, PostgreSQL 16 to 18.)
**Dumping stays fine:** `pg_dump` as `postgres` runs none of the app's code (search path `''`, `COPY` without
triggers, views not executed, `restrict_nonsystem_relation_kind` since 17.0/16.4); probed with a view, `DEFAULT`,
generated column, statement trigger, forced RLS policy, expression index and materialized view (PostgreSQL 17.12,
18.7). But a database's settings hold for its session: with `ALTER DATABASE … SET role = <owner>` it reads as the owner,
and one table with `FORCE ROW LEVEL SECURITY` stops it ("query would be affected by row-level security policy"); under
`set -e` the nightly backup of every tenant after it and the upload go with it. Start every `pg_dump` as `postgres`
with the same `PGOPTIONS`, and let one tenant's failed dump fail the backup at the end, by name, not stop the others.

### 4.8b A folder a package writes sensitive files to must not be one the app serves

**Symptom:** a package lets the app choose a folder for sensitive files (dumps of deleted tenants, say) and sets it to
`0700` on every write. An app that names `public/…`, `storage/app/public/…` (the default `public` disk, mounted at
`/storage`) or any local disk with a `mount` gets those files served over HTTP; with `""`, `.` or `..` the `0700` hits
the app's own base path.
**Cause:** Laravel for Rust serves `public/` and every `LocalDisk` with a `mount` from the application process itself
(the `public` disk to anyone, a non-public mount through signed URLs). The process that writes the files is the one
that serves them, so `0700` keeps no one out.
**Rule:** refuse at boot (`laravel::Error::msg`, see `laravel-rust-packages`) a folder that is the base path or above
it, `storage` itself, or inside `public_path("")` or inside the root of any `DiskConfig::Local` with `mount.is_some()`
read from `config.filesystems.disks`; don't hard-wire disk names. Resolve like the framework
(`config.app.base_path.join(folder)`, disk roots the same way), then `std::path::absolute`, fold `.`/`..` lexically,
and `canonicalize` the longest existing prefix (`ancestors().find_map(canonicalize)`, then append the rest), so links
such as `public/storage → storage/app/public` or a deploy's `current → releases/<rev>` and `storage → shared/storage`
are followed. Say in the docs that a link made later, or one that points nowhere yet, can't be seen.
**Test:** each refused case; a folder of its own and a disk without a `mount` (both boot); the link case; a deploy
layout through links (boots with the default folder). A counter-proof without the `canonicalize` step turns the link
test red. Such a refusal stops apps that ran before: ship it in a patch release only as a security fix, with an
Upgrading note that quotes the messages. (laravel-rust 0.4.0.)

### 4.9 A DNS answer is data from outside: check each record's name

**Symptom:** a domain proof by TXT record (`_verify.<host>` holds a token) counts although the token stands under
another name in the answer. A counter-proof without the app's own name check stayed green, so "the resolver filters"
looked proven.
**Cause:** hickory-resolver (0.26.4) returns the server's whole message as soon as it holds one record of the asked
name and type and no CNAME was followed ("return complete message to preserve all sections"); `Lookup::answers()`
then carries records of other names too. It filters only when no record of the asked name is in the answer, which is
exactly the case a simple probe builds.
**Rule:** match `record.name()` against the asked name, or the target of a CNAME from the same answer, before reading
the data. Test with a test name server that answers the asked name with some TXT **and** the token under a foreign
name; a counter-proof proves something only if its case builds the dangerous state. (laravel-rust 0.3.0.)

### 4.10 Code a package writes is escaped for its target language

A generator (route helpers in TypeScript, a config file, SQL) puts values from the app into another language's
source. Escape each value for that language and context (a TS string literal, a JSON value, a shell word), not with
the Rust `Debug` of a string, and keep a test with quotes, backslashes, `</script>` and line separators in a value.
URLs built from values must not start with `//`: a route whose first segment is a wildcard, given `/evil.test`,
became `//evil.test/…`, a link to another host. Strip or encode a leading slash of a value that fills the first
segment, and test it (laravel-rust-wayfinder 0.4.1).

**SQL that takes no parameters** (`CREATE ROLE … PASSWORD`, a default in DDL): write the value with the connection's own
`escape`, `db::default_connection()?.escape(text)?`, not with `replace('\'', "''")`. The hand-written form is open where
the server reads backslashes: MySQL by default, Postgres with `standard_conforming_strings = off`. `escape` knows the
driver and doesn't depend on the server's setting; it refuses text with NUL. It escapes **values, not names**: a table
or role name comes from a fixed list or passes a strict pattern. Test with `\'; DROP TABLE x; --` on every driver, on
Postgres with that setting off too; counter-proof with `replace` (laravel-rust 0.7.0).

## 5. "Like a path that doesn't exist"

**A 404 protects nothing by itself.** It only hides that something exists; the real protection is the check behind
it (auth, policy, gate). Use 404 where existence must not leak (other tenants' records, switched-off modules,
developer tools), but never instead of authorization — and if you promise "indistinguishable", every difference
below is a leak.

**The unknown-path answer depends on the method (laravel-rust 0.3.0):** fallbacks handle only `GET` and `HEAD`; any
other method on an unknown path gets a plain `404` without the fallback and its middleware (no session cookie, no
CSRF). A hidden route that runs CSRF answers a write without a token with `403` (`TokenMismatch`, header
`X-CSRF-Error: token-mismatch`; 0.2 and older: `419`) where an unknown path answers `404` — seen: `DELETE`/`POST` on
hidden tool routes. The starters' `.without_middleware::<PreventRequestForgery>()` on the web fallback (since 0.1.5,
for the same reason) is no longer needed and may go.

**The debug error page names the route:** the router picks the route before the `web` middleware runs; with
`APP_DEBUG=true` a 500 (panic in the gate, session store down) shows `Handler <crate>::…` and `URI /internal/path`,
an unknown path shows `/{fallback}`. Never run `APP_DEBUG=true` where strangers can reach it.

A route that should answer rejected callers exactly like an unknown path is hard to get right:
- Route middleware runs **after** the `web` group: `StartSession` already set `XSRF-TOKEN`/session cookies, CSRF
  already answered 403 to a POST. An `abort!(404)` there differs in headers.
- An unknown `GET` runs the app's fallback inside `web` (session cookies); an unknown write runs nothing (0.3.0). A
  hidden route must match both, per method.
- The router picks the route before middleware; with `APP_DEBUG=true` the error page of a 500 names the handler and
  URI.
- A wrong method on a hidden route never reaches any of that: the router answers `405 Method Not Allowed` with an
  `Allow` header (and `OPTIONS` with `Allow`) before route middleware and before the fallback, so `POST` on a GET-only
  hidden page says it exists. Hide it in a **global** middleware that turns a 405, or an `OPTIONS` answer with
  `Allow`, under the hidden prefix into the real unknown-path answer; and give each write-only route under the prefix
  a GET twin that aborts 404, or the GET itself answers 405. Checked against laravel-rust 0.3.0.

**403 or 404 is decided per guard, not per package.** A guard of a whole area (a module switched off, a tenant's
records, developer tools) answers like an unknown path, as the official skill says for tenants. A guard on one action
inside an area the caller may see (a missing permission on a page they reach) answers `403`, so the UI can say why.
Both in one package is no inconsistency (`RequirePermission` 403, `MayManageRoles` 404); write the choice next to
the guard.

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
  compares: in laravel-rust 0.3.0 a route also answers with trailing slashes (§4.2a), so check the router
  you have rather than assume. Two path rules — one for routing, one for marking — drift:
  `/_tool/` counted as the panel for marking while the router took only `/_tool`, so the request fell to the
  app's fallback marked but un-rejected.

**Test it as a table against a twin.** Register nothing under a twin prefix (`/_xtool` for `/_tool`), then for
every gate setting × with/without key × asker (stranger, signed-in stranger, allowed machine) × request kind (GET,
HEAD, XHR, `Sec-Purpose`, `Purpose`, `Accept: application/json`, Inertia) × path form (bare prefix, trailing slash,
query, encoded query, sub-route with trailing slash, unknown sub-path, internal rewrite target) compare status,
body, header names **and** where `back()` goes afterwards (map the twin's URL back before comparing). Collect all
differences and fail once with the list. Prove each guard by mutation: removing it must turn the table red.

### 5.3 A link that names a record by model binding counts the records

**Symptom:** a signed link such as `/profile/email/{user}/confirmation` answers an unknown id with 404, but another
account's id with the page "link invalid". A signed-in stranger can walk the ids and learn which accounts exist.
**Cause:** route-model binding looks the row up and 404s before the handler compares it with the signed-in user.
**Rule:** where the id only has to match someone, take it as a plain number (`Params(id): Params<i64>`), check the
signature first and compare the number with the signed-in account; never look it up. Test the unknown id and the
foreign id for the same answer. Checked against laravel-rust 0.3.0.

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
- **Masking the values in SQL needs the database's dialect.** `"x"` is a name on Postgres and text on MySQL,
  `$tag$…$tag$` is text only on Postgres, a backslash escapes or doesn't. Take `QueryInfo::driver` along, and mask what
  you can't read for certain. Test it against the databases themselves (`laravel-rust-testing` §1).
- A security filter must fail **closed** on unknown input; heuristics over build paths (`registry/src`, vendor, Nix,
  Bazel, `--remap-path-prefix`) only reduce noise.
- Request lines log at `info` only with `APP_ENV=local`, at `debug` otherwise — but the reverse proxy's access log
  still records every path. Tokens in the path (`/reset-password/{token}`) land there; shorten that log for such
  routes.
  Filtering `request>uri` is not enough: Caddy logs the request headers too, and the browser sends the page it comes
  from as `Referer` on every same-origin request (`?search=…`, a signed link's `?signature=…`); a refused form's
  redirect back carries it in `Location`. Add `request>headers>Referer delete` to every log block (site and global
  default); prove it with a request whose Referer carries a term.
  **Inertia repeats full URLs in its own response headers.** After every deploy, a visit with the old asset version
  gets `409` with `X-Inertia-Location: <full URL with query>` (inertia-laravel-rust 0.1.2 `protocol.rs:26`), so each
  search page lands in the log once with its term; a redirect to a URL with a fragment becomes `409` with
  `X-Inertia-Redirect` (`protocol.rs:68`); packages set `X-Inertia-Location` too (social sign-in, authentication's
  full page loads). Filter `request>uri`, `resp_headers>Location`, `resp_headers>X-Inertia-Location` and
  `resp_headers>X-Inertia-Redirect` with **one** regexp in a snippet each field imports (`(myapp-redacted)` with
  `{args[0]} regexp …`, named per app: every app's file lands in one Caddyfile). Count `#` and `%23` among the
  separators (`[?&;#]|%3f|%26|%3b|%23`): a link's secret lives in the fragment (`/reset-password#token=…`), which
  a request URI never has but a redirect header does. The authentication package keeps reset, invitation and magic
  link tokens in the fragment; the framework's own `Passwords::send_reset_link` fills a route parameter `{token}`
  instead, which only a path branch for that route catches. Prove it: an Inertia `GET` with an old
  `X-Inertia-Version` on a search page answers `409` and leaves only `REDACTED` in the log; counter-proof without
  the header line turns red. Before calling a page's search "a JSON call", read its component:
  `router.get(url, { q })` is an Inertia visit, only a raw fetch without `X-Inertia` is not. Caddy blanks `Cookie`,
  `Set-Cookie` and `Authorization` itself, not `X-XSRF-TOKEN`.
- **A secret in an outgoing URL's path needs `.redact_url()`.** The HTTP client strips only user info and the query
  from what it records; the path stays in the `http_client` span (`url`, `url.full`, at `info`, so an OpenTelemetry
  exporter gets it) and in the `debug` line under `laravel::http::client`. Dead man's switch pings
  (`https://hc-ping.com/<uuid>`), Slack/Discord webhooks and similar carry their key in the path: call
  `client::get(url).redact_url()` (the docs' "redact_url" section), and don't promise "logged without its URL" when
  only your own `warn!` leaves it out. Prove it with a test that installs a `tracing_subscriber` at `DEBUG` around
  the call and asserts the path is absent; counter-proof: without `.redact_url()` it turns red (laravel-rust 0.3.0,
  laravel-rust-client 0.3.0).
- **A value type for personal data doesn't derive `Debug`.** `#[derive(Debug)]` on an email address or phone number
  type prints it whole wherever `{:?}` reaches a log, an error chain or a failed `assert_eq!` in CI output. Write a
  masked `Debug` (`EmailAddress("t…@example.com")`, `PhoneNumber("+49…78")`) and test its output (laravel-rust 0.3.0).
- **The framework's database error names the statement.** Its text ends in `(Connection: …, Driver: PostgreSQL,
  SQL: <statement>)`, and that text reaches the log, the console and a job's failure. A statement that carries a
  secret inline (a role's password in `CREATE ROLE … PASSWORD '…'`, which can't be bound) leaks with it. Report only
  the database's own words, `error.downcast_ref::<db::DatabaseError>()` and its `Display`, and give a role's password
  only as a SCRAM verifier (`postgres_protocol::password::scram_sha_256`), never in clear: a server with
  `log_statement = ddl` keeps the statement too. Test it: make the statement fail (a role of that name exists) and
  assert the output contains neither `SCRAM-SHA-256` nor `CREATE ROLE` (laravel-rust 0.3.0).
- **A `4xx` message shown outside HTTP is the renderer's, never `error.chain().last()`.** A tool returned
  `Error::new(403, Refusal(io_err))`: `Refusal` reads "You may not export this.", but the MCP client read "connection
  to 10.0.0.5:5432 refused", because the last link of the chain is the innermost cause, the most technical one. The
  framework's renderer shows for a `4xx` the message of the error that set the status (`#[status]`/`Errors::status`)
  or the error itself without its `.context()`, never its causes. Whoever shows an error to a JSON-RPC client, a job's
  log or a WebSocket rebuilds that: the status-setting error, without context and causes; laravel-rust-mcp-access 0.10
  does it for tools. Test three cases: `.context(..)` with a path, a `source()` with an address, and a `#[status]`
  error behind an anyhow context (laravel-rust 0.3.0).
- **Masking `writeOnly` fields walks the whole schema.** A `#[serde(skip_serializing)]` field (schemars writes
  `writeOnly: true`) in a nested argument or in the values of a `BTreeMap<String, T>` was logged in clear: only the
  top level's `properties` was checked, while `schema::<T>()` inlines nested types, puts maps under
  `additionalProperties` and recursive types behind `$ref`. Walk the schema along the value: `properties`, else
  `additionalProperties` and `patternProperties` (when unsure, mask), `items`/`prefixItems`, `anyOf`/`oneOf`/`allOf`,
  `$ref` (bounded depth); compare secret names without regard to case, as the shared list does. With
  laravel-rust-mcp-access 0.10, name a tool's secret arguments in `Tool::secret_arguments`; test a nested field, a
  map value and a `$ref`.
- **Every way into a log masks the same.** A second writer next to the main one (a "record this for the app" helper,
  a call the browser triggers) stored arguments unmasked while tool calls were masked. Route every writer through
  the one masking function. Inside a secret object, its map *keys* are secret too (an object keyed by the API keys
  themselves): replace them, or number them, not only the values.
- **No derived `Debug` on a type that holds a secret.** `#[derive(Debug)]` on an input with a password or client
  secret, a mail carrying a reset link, a cookie value, an event with a token or a return type such as a presented
  token prints the secret wherever `{:?}` reaches: an error chain, a `tracing` field, a failed `assert_eq!` in CI.
  Write `Debug` by hand with the secret as `"[redacted]"` (or wrap it in a type whose `Debug` masks), and test the
  output; a counter-proof with the derive turns the test red. Removing `Debug` from a public type is breaking, a hand
  written one is a patch.
- **A `4xx` from a tool or job is the caller's mistake, not an internal error.** Don't turn it into "Something went
  wrong." and log it as a server error. Hand errors to `laravel::report` and let the framework decide (it leaves 4xx
  out of the log), show the client only texts the app wrote for it (`abort_with`), never the text of a wrapped error:
  `Error::new(409, error)` showed SQL with its values and an internal address. A type the app maps to 500
  (`errors.status::<T>(500)`) stays hidden.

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

MCP tools: load and authorize the record before `arguments::<T>(input)`. Probe: compare *hidden + invalid input* with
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

### 7.3 "May grant" has to count what is stored but dormant

**Symptom:** permissions of a switched-off module stay stored on roles and accounts and grant again once the module
is back on. A "you may only grant/take what you hold" check that compares only what grants *now* lets a role manager
give themselves a role carrying such a permission (it fires the moment the module is switched on) or delete a role
that takes it from its holders. No test catches it while every test runs with all modules on.
**Rule:** keep two sets per holder: what grants now (for `has_permission`) and what grants now *or once its group is
on* (for giving, taking, "may change this account"). Compare the second on both sides: what the role or account
stores, and what the actor holds through roles or directly. A system/super role counts with the dormant ones too.
Show stored dormant permissions in the forms ticked and disabled (no `name`, so a save never sends them). Never let
the "kept for yourself" (anti-lockout) check use the dormant set: it is about what grants now.
**Probe:** test with a catalog that has a group switched off; counter-proof against the old check.
**In the app, after upgrading to a check that counts dormant permissions** (laravel-rust-permissions 0.6.1/0.7.1):
a form never offers a dormant permission, and naming it directly is already refused as undeclared, so the way in is
through a *role* that stores it: giving that role to a person or service account, or deleting it. Write the probe that
way, in the browser and through tokens. Expect existing tests to turn red where an actor without the dormant permission
changes an account that holds it (now 403 "holds permissions you don't"): those tests encoded the hole, so give the
actor the permission there and add the refused case beside it. Frontend fixtures of `UserAccess` need the new
`switched_off` field.

### 7.4 One lock order everywhere: row lock first, then the advisory lock

**Symptom:** `ERROR: deadlock detected` (40P01) when an HTTP handler that takes `lock_for_update()` on a row and then
`pg_advisory_xact_lock` runs at the same moment as library code that takes the advisory lock first and then writes the
same row. Postgres aborts one side; nothing hangs, but one request fails.
**Rule:** every path that takes both locks takes them in the same order. If the public API (`delete_as`) can run
without the handler's row lock, take the row lock inside it before the advisory lock, or document the order.
**Proving a race:** `#[laravel::test]` runs inside one transaction, so two requests in a test never run concurrently.
Prove the lock order by the recorded statements (`db::listen`), and the race itself with two `psql` sessions against
a throwaway database (one sleeps inside its transaction).
**Limit:** one order per transaction holds only for one row. Code that changes two rows in one transaction (row A,
advisory, row B) still deadlocks against a change of B alone; document "one change per transaction" or lock all rows
first.

(laravel-rust-permissions 0.6.1/0.7.0 on laravel-rust 0.3.0.)

**Bringing in a lock order means checking every transaction of the crate against it**, console commands and
clean-up jobs included, not only the path that deadlocked. One path left in the old order makes new deadlocks: after
"account row first" went into the web paths, the console's `end-sessions`, left in its old order, failed in 53 of 60
rounds against them, where it had failed in none before the change. Make
a table of every `db::transaction` in the crate with what it locks first, or why its order can't close a circle
(laravel-rust-authentication 0.17.2).

### 7.5 Check what you read under the lock, not what you read before it

**Symptom:** the route refuses to take a permission the actor doesn't hold, but the same change from the library's
public API (`update_as`, `delete_as`, an MCP tool) lets it through when someone else grants that permission at the same
moment. The recorded statements show the read of the current state *before* `begin`/the first savepoint.
**Cause:** the API reads `before`, runs the "may grant / may take" check on it, and only then opens the transaction and
takes the row lock. A change committed in between is overwritten or deleted unchecked; the event's `before` is stale
too (wrong audit entry).
**Rule:** every check that compares against stored state reads that state after the row lock, in the transaction that
writes: lock, read, check, write. A handler that does it right doesn't make the shared function right; give the API
the same order or route the handler through it.
**Probe:** in the recorded statements, the read of the stored state comes after `... for update`; the race itself with
two `psql` sessions (one reads, sleeps, writes; the other grants in between).

**The same with an advisory lock taken by `try`, before something is destroyed.** A clean-up command for records left
half made (`discard` of a tenant still `provisioning`) read the status, then took the run's advisory lock with
`pg_try_advisory_xact_lock`, and dropped database, role and row. A run that set `active` and ended its lock between
the two was destroyed whole, a few rounds into a probe with offsets of 0–4 ms. **Rule:** after taking the lock, read
again (`SELECT status … FOR UPDATE` in the lock's own transaction) and decide only on that read; let the run set its
final state in the transaction that holds its lock, so the lock ends with the state. Probe: a connection that holds
the same lock, sets the final state and commits while the clean-up starts, looped with growing offsets; it must never
succeed (laravel-rust 0.3.0, PostgreSQL 18).

### 7.6 A package hook that gets only the account can't see what the token narrowed

**Symptom:** an app narrows a token (a super admin's everyday token acts without super-admin powers) and its own
tools honor that, but a package's viewer or policy hook still shows what the token should hide: over MCP, such a
token read the other super admins' entries in the audit log.
**Cause:** the hook receives the account, not the request or the token (`AuditViewer::may_read_audit(&self)`,
`hidden_in_audit(&self)`); `is_super_admin()` on it is the account's, not the token's.
**Rule:** wherever a package hands you only the account, ask the request's token yourself
(`laravel_rust_api_tokens::current_token().await`, request-scoped; OAuth access tokens are API tokens too) and
apply the same narrowing, or have the package pass the request. Test with the narrowed token of a privileged
account, not only with an unprivileged one. Checked against laravel-rust 0.3.0, laravel-rust-audit 0.9.2 and
laravel-rust-api-tokens 0.6.2.
**Since laravel-rust-audit 0.10** the audit passes the token: `AuditHolder::hidden_through(&ApiToken)` is required
and names what a client with that token doesn't see on top of `hidden_in_audit`, which the tools still apply
themselves; from 0.10.1 whole kinds go into `hidden_kinds_through` (`Kind::of::<Model>()`) instead of a list of
record ids. Answer `hidden_through` from the token's narrowing, not `Ok(Vec::new())` by habit, and keep the
`current_token()` rule for every other package hook that gets only the account.
**A visibility filter covers every column that names a person**, the holder and "made by" alike, and fails closed
for a column it doesn't know. A filter that hid entries *about* hidden people still showed entries *made by* them.
A package's own read function that receives only the account warns in its docs that it can't see a token's narrowing,
or offers a variant that takes the token.
**Kinds without an area stay visible to every token.** `hidden_kinds_through` hides only the kinds you list, so a
kind missing from your map is read by a token that reaches nothing but the audit log. That includes kinds no model
writes any more: entries of a removed module or from before a rename keep the kind they were written with
(`Kind::named("note")`, `Kind::named("organization")`). List them too; a leftover whose area is gone maps to no area
and is hidden from every token. Find them in the history (old subjects, the log's translated kind names, drop and
rename migrations), not only in today's models, and probe with a token that reaches only the audit log: it should
read entries about people and nothing else (laravel-rust-audit 0.10.1).

**`current_token()` is `None` for a caller without a token**, in the browser and for an agent that comes in another way
(§7.6a). `None` alone therefore never means "the person in the browser, everything allowed". Ask who is calling
instead (§7.6b).

### 7.6a A second way in without a token must not get the holder's full rights

**Symptom:** MCP lets in agents that sign their requests and bring no token. A tool narrowed for tokens gives them more
than any token has: a super admin's agent acts with super-admin powers, or reads the whole audit log.
**Cause:** the narrowing hangs on the token. `current_token().is_none_or(|token| token.can(..))` and "no token, so it is
the browser" were right as long as there was only one other way in.
**Rule:** whoever comes without a token reaches only what was opened for that way. Nobody ticked an area for an agent,
so give it at most the areas a new token has preselected, and never those for super admins, the MCP administration, the
audit log or the tenants:

```rust
async fn may_reach(&self, area: Area, reach: Reach<'_>) -> laravel::Result<bool> {
    if matches!(reach, Reach::Agent(_)) && !area.ability().is_preselected() {
        return Ok(false);
    }
    // … as for a token
}

// a power on top of an area: only a token that carries it
let as_super_admin = actor.is_super_admin()
    && request.token().is_some_and(|token| token.can(Area::SuperAdmin.ability()));
```
- Search for `is_none_or`, `map_or(true, ..)` and `let Some(token) = .. else` beside every token check.
- A tool for what belongs to the token's person (sign-in, devices, password) answers an agent as if it weren't there. A
  tool that reads across records asks the app, and the default is no.

**Test:** through a real entrance, not with a hand-made request object. The app that opens none gets one for its tests,
under `#[cfg(feature = "testing")]`. Call every tool as a super admin's agent, and once with a token that has the area,
so that "refused" means something. Counter-proof: `is_some_and` turned into `is_none_or`, and the area check taken out;
each must go red. The test entrance believes whatever account a request names, so prove that it doesn't ship: search
the release binary for its path and header, and find both in the test binary with the same command (mcp-access 0.14).

**Refusing an agent one tool doesn't close the way to its result.** Symptom: a tool turns agents away, its tests pass,
and an agent still gets what the tool would have given. Cause: another tool hands out a signed address, a request to it
carries no agent any more, and a third tool approves what the agent started itself (a guest link, posted to, then
let in from the lobby: a room token for the agent). Rule: name the result you protect, list every way to it, signed
routes included, and refuse the agent the step where a person approves, not only the link, which it may read
elsewhere. Write the detour as a test that walks it over HTTP (mcp-access 0.14.1).

### 7.6b Code that gets only the account asks who is calling

**Symptom:** a package's `may()` receives only the account and keeps a super admin's powers with
`current_token().is_none_or(..)`. Over MCP the token is narrowed correctly, but the same super admin's agent at an
entrance gets every power: it has no token either.
**Cause:** "no token" was read as "the browser".
**Rule:** keep who is calling as an enum next to the request, set once where the caller is known, and match on it:

```rust
// laravel-rust-mcp-access 0.14.3
pub enum CurrentCaller {
    Token(ApiToken),
    Agent(Agent),
}

async fn may(&self, ability: Ability) -> laravel::Result<bool> {
    let as_super_admin = self.is_super_admin()
        && !matches!(current_caller().await, Some(CurrentCaller::Agent(_)));
    // …
}
```
- Set it at the entrance, right after the caller is known and before the rate limit, `may_reach` and the tools; at
  `/mcp` right after the token is authenticated. A caller that is turned away (403, 401) is no caller: `None`.
- Keep it in the request's context (`#[laravel::once]`, a value that can be set once and not replaced), not in a
  global: it then holds in `laravel::task::spawn`, in a time limit and in the panic wrapper, and two holders at the
  same time each see their own.
- A queued job has a context of its own and sees `None`; so does one started with `dispatch_sync` in the middle of
  a call. Decide before you start it.
- Not `#[non_exhaustive]`: a new way in must make every app decide (backend §7).

**Test:** an agent at the entrance (in the call, in `task::spawn`, after a pause), a token at `/mcp`, two holders at
once with a pause inside the tool, a panic and a time limit that leave nothing behind, a browser route that sees
`None`, and a turned-away token. Counter-proofs: set it before the check, one value per process, `is_none_or` in the
example; each must go red.

### 7.7 Answers to a change can show the record to someone who may not read it

**Symptom:** abilities are separate (view, create, update, delete, merge), and an account without view still reads any
record: a delete with a wrong version answers `409` with the record as it is now, a merge reads the other record by an
id from the body the same way, a successful update returns the whole record, and "possible duplicates" on create
name who already has an email address.
**Cause:** the route checks only its own ability, but its answers (a conflict's `current`, the changed record,
duplicate hints) are reads.
**Rule:** every route whose answer carries record data needs the read ability too: put the view check on the route
group and each route's own ability on top, and say so where the abilities are documented. Test it with an account
that has every ability but view: every route `403`, and no answer contains a field of the record. Checked against
laravel-rust 0.3.0.

### 7.8 A security log entry written after its change's transaction lets the change through unseen

**Symptom:** an administrator moves an account to another address (or the owner moves it without a confirmation
link); the security log can't write (full disk, lost connection) and the answer is `500`, yet the account signs in
with the new address and the log shows nothing: exactly the silent move the entry exists to prevent (OWASP ASVS
6.3.7).
**Cause:** the action saves the change in its own `db::transaction` and returns; the entry is written afterwards, by
the handler or an "announce" step that also sends the mail. Its failure can't roll back what was already committed.
**Rule:** an entry whose purpose is to make a change visible goes into the transaction that saves the change, so a
change the log can't record doesn't happen. Mail and notifications about it go out after the commit. Every path that
makes the change needs this, not only the main one (admin form, own change without a link, change through a link).
Settle what the entry needs before the transaction opens: the confirmation that names who made the change (the
sudo of the person in the browser) is checked and refused there, so nothing is written for a change that may not
happen, and the mail after the commit names the same person.
**One exception: the answer to an attack.** When a stolen remember cookie comes back, ending the sessions and the
remembered browsers must not depend on the log: lock the account, end everything and commit, then write the log
entry (and its event) in a second transaction. A broken log then costs the entry, never the lock-out; the thief gets
an error and is signed out either way (laravel-rust-authentication 0.17.2).
Test each path with a trigger that refuses inserts into the log table
(`CREATE TRIGGER … BEFORE INSERT … EXECUTE FUNCTION refuse()`): error answer, no success toast, record unchanged,
no log or audit entry, no mail; and prove the test red against the old order. Checked against laravel-rust 0.3.0.

### 7.8a A listener must not decide whether a guess counts

**Symptom:** the lock after 100 wrong passwords never comes, and the hundredth try with the right password signs in. Or
a wrong password answers `500` for an address that has an account and `422` for one that has none.
**Cause:** the counter, the lock or the used-up code is written in one transaction with an event or a mail, or after
them. An `at_dispatch` listener that fails rolls the count back; one that fails before the count keeps it from being
written; and its error, passed on with `?`, comes only for accounts that exist, or only for the right password of a
locked one. That is an account oracle.
**Rule:** the transaction holds only the log entry, then the counter, then the marks (locked, code used), in this order.
Events and mails follow after it, each on its own, and an error is reported, not passed on:

```rust
let stored = db::transaction(async |_| {
    log::write(&entry).await?;
    let failures = count_failure(&account).await?;
    lock_at_the_limit(&account, failures).await
})
.await?;

reported(SignInFailed { user_id: account.id }.dispatch()).await;
if stored.locked_now {
    reported(mail_about_the_lock(&account)).await;
}

/// Awaits a step after the count; its error goes to the log, not into the answer.
async fn reported(step: impl Future<Output = laravel::Result<()>>) {
    if let Err(error) = step.await {
        laravel::report(error);
    }
}
```

A panic in a listener does the same damage as its error: catch it in `reported` as well (`catch_unwind` around each
poll), or a `500` only for existing accounts gives them away. The steps after a detected attack (a stolen remember
cookie, a cloned passkey) follow the same rule: log entry, mail and event each on their own, or a broken listener takes
the owner's warning (laravel-rust-authentication 0.22).

Not through `db::after_commit`: when one callback fails, the framework skips the ones after it (0.5) and the transaction
returns an error, so a failing listener takes the owner's mail about the lock with it. The same goes for signing out:
end the session first, then write the entry and dispatch the event.
**Test:** an app with a listener that always fails, once waiting for the commit and once `listen_at_dispatch`, and one
whose mail queue is broken: the count rises, the hundredth try locks, the mail goes out. Compare status, headers, JSON
and form answer for an unknown address, a wrong password and the right one of a locked account. Assert the stored state
**before** the answer, or the test stops at the `500` and never shows whether the count was lost. Counter-proof: the old
order; every case must go red (laravel-rust-authentication 0.19, red 16 of 16 on four databases).

### 7.9 An MCP endpoint for callers that sign their requests

For callers that prove themselves by a signature instead of a token. `McpEntrance` of laravel-rust-mcp-access 0.14 keeps
these rules; an endpoint of your own needs all of them.

- **Check the signature over the raw bytes before anything interprets the body.** The `Content-Type` isn't signed.
  Symptom: a correctly signed request with `multipart/form-data` as its type got `403`, because the framework had read
  the body into fields first. Nothing about the body (no JSON, a batch, an unknown version) is answered before the
  caller is known.
- **An unknown caller gets `403` and nothing else**, with `id: null`, also when the check itself fails, panics or takes
  too long. A `401` makes an MCP client start signing in with OAuth, which such a caller can't.
- **A known caller never gets `401`, `429` or `5xx`:** the client would give the connection up. Limit, time limit and
  panic answer `200`, for a tool call as its error (`isError`), otherwise as a JSON-RPC error (`-32000`); a
  refusal by the limit names the seconds to wait (`retryAfter`). The same holds for an error of the app's own hooks
  after the check: a `401` or `429` from `may_reach` is reported, not passed on.
- **The limit's key holds the holder**, `mcp:<entrance>:<holder>:session:<session>`, and only a session the signature
  covers. `Mcp-Session-Id` is the client's choice: with a new one per request the limit never fills up, and without the
  holder two people with the same session name share one limit.
- **Read the body inside the time limit.** A client that announces a body and never sends it otherwise runs into the
  framework's own `Timeout` and gets its `503`. Give the route a `Timeout` a few seconds longer than yours; the one
  nearest to the route counts.
- A change committed just before the limit is saved although the client reads "try again": make writing tools safe to
  repeat.

What the framework refuses before the route runs keeps its status (`405`, `413`, and `400` or `408` for a form it reads
for `_method`), so don't promise `403` for those.
**Test:** each case with a signed and an unsigned request, status and body; the body sent as JSON, form, multipart and
`text/plain`; one that never ends; two holders with the same session name; a new `Mcp-Session-Id` per request.
Counter-proofs: the check after the body, the holder out of the key, a panic as `500` (laravel-rust 0.5).

### 7.10 Direct and inherited rights: one field, one meaning, in both directions

**Symptom:** an account keeps a permission after the role that granted it is gone, or loses one given directly after
a save; an agent reads a record, sends it back, and the role's permissions become the account's own.
**Cause:** a tool answers `direct_permissions` and `permissions` (roles included) but takes the direct ones as
`permissions`; a form leaves out a direct permission because a role grants it too (inertia §3.6).
**Rule:**
- A field means the same when read and when written. For a new tool give it the same name in both directions.
- Where the names differ, the description names the source and the field: "pass the values you read under
  `direct_permissions` as `permissions`". "Send back direct_permissions" is read as a field name: the agent sends a
  field of that name, it is ignored, and the answer says "saved".
- Refuse a field the input doesn't know instead of dropping it without a word; for MCP tools see §7.11.
- Keep direct and inherited apart: a direct permission stays when a role with the same permission is changed,
  taken away or deleted, or all roles are cleared.

**Test:** give X directly and through a role, then change the role, take it away, delete it, clear all roles: X is
there each time. Walk the round trip of the tool: read, send back what the description says, compare the stored rows.
If only the form is wrong these tests stay green, so test what the form sends too (laravel-rust-permissions 0.13.1,
mcp-access 0.15.1).

### 7.11 Unknown fields: refuse them after the right and the record

**Symptom:** an agent sends `colour` where the tool reads `color`, the tool answers "saved", and nothing changed. Once
unknown fields are refused, a check placed in the reader answers "unknown field" before "not found" or "not allowed":
a stranger learns which records exist, and a tool that reads in two steps (the record first, the rest after its
check) is refused for a field it would still read.
**Cause:** which fields a call used is known only when the tool is done; a check before that guesses.
**Rule** (laravel-rust-mcp-access 0.15.2):
- Check after the tool has succeeded, against the fields it read, and roll the tool's transaction back on a refusal.
  The rights check and the lookup come first, so a stranger gets the same answer with or without a surplus field.
- A tool whose effect leaves its transaction (another database, a mail sent at once, an outside service) calls
  `refuse_unknown_arguments()?` after its last `arguments` read and **before** that effect; the rollback can't take it
  back.
- Only the fields of the call itself are checked, not those inside one of them: validate a nested object yourself.
  What `arguments` reads in a task the tool spawns doesn't count as read.
- A schema says the same: `additionalProperties: false` closes an object only next to `properties` (even
  `"properties": {}`); without them the server sees no declared fields and checks nothing. Never put it beside `oneOf`:
  then the schema refuses every call. `{"type": "object"}` alone takes any field.
- Who has the right can now try a call for free: a surplus field makes `users_create` tell whether an address is
  taken without creating anything. Count such attempts in the same limits as real ones, and log them.

**Test:** one test per app walks `tools/list` and asserts every tool's schema is closed. Per writing tool, a call with
a surplus field leaves the database as it was **and** the same call without the field changes it (testing §1); a call
with a surplus field from a caller without the right gets the plain refusal. Counter-proofs: check before the tool
(the stranger learns of the record), check nothing, count every field as read.
For "the right before the record" compare the refusals **with each other**: the caller's own, a stranger's and a missing
id give the same answer, word for word. A test that compares two ways of calling for one id stays green with the order
turned round.

## 8. Uploads

`image::resize_to_fill(256, 256)` on a 500×1 PNG scales to 128 000×256 first: a 132-byte upload burns 12 s CPU and GBs
of RAM; decoder pixel limits don't apply after decoding. Crop to the centered square (`crop_imm`) first, then
`resize_exact`. Think about the cost *after* decoding, and test with real, valid images just over the limit — a faked
header fails for the wrong reason.

**Limits per upload are not limits per server.** Decoder caps (`max_image_width/height`, `max_alloc`) bound one
request; nothing bounds how many decode at once. A 4096² PNG of one color is ~49 KB on the wire and ~50 MB decoded,
plus a copy for the crop and one for `to_rgba8`. Twenty parallel uploads from one ordinary account took a 1 GiB
process to the OOM killer; one after another stayed at ~160 MiB. `spawn_blocking` runs them all.
**Rule:** put a semaphore (1–2 permits) around decoding, throttle uploads per account *before* decoding (but after the body is read, see below), set the
pixel cap near what the client really sends (a crop dialog sending 512² needs no 4096²), and give the service a
`MemoryMax=` so a spike can't take the database on the same host with it. Test with N parallel valid images, not one
(laravel-rust 0.3.0, image 0.25).

**The permit belongs to the blocking task, not to the request.** Symptom: the semaphore says two, yet more decode at
once. Cause: `let _turn = SEM.acquire().await?; spawn_blocking(..).await` holds the permit in the request's future.
When the client disconnects, the server drops that future and frees the permit, but `spawn_blocking` cannot be
canceled and keeps decoding; eight uploads aborted after 2 ms ran eight decodes side by side. Rule: move the permit
into the closure (a `static` semaphore gives `SemaphorePermit<'static>`, which is `Send`; otherwise `acquire_owned`
on an `Arc`), and test it by canceling `render` with `tokio::time::timeout` and asserting no permit came back while
the work still runs.

```rust
let turn = DRAWING.acquire().await?;
spawn_blocking(move || {
    let _turn = turn; // released when the decoding ends, not when the request does
    draw(&upload)
})
.await?
```

**Refuse an upload after its body is read, not before.** Symptom: the throttle message never shows in the browser;
the form says the upload failed, while `curl` gets a clean 302/422. Cause: a route middleware that answers before the
handler reads the multipart body (`invalid!` or `Throttle` → 429) makes the server respond and close while the browser
is still sending. curl waits on `Expect: 100-continue` and never notices; Chrome sends without it, its XHR ends with no
status, and Inertia calls neither `onSuccess` nor `onError`. Rule: count uploads in the handler, after `Valid<T>` has
read the body (bounded by `LimitUploads`, 16 MB by default, and the field's `max_kilobytes`) and before the expensive
work. Reproduce upload error paths in a real browser, never only with curl (laravel-rust 0.3.0).

**A voice recording from a browser is a "video" by its bytes.** Symptom: a recording made with `MediaRecorder` is
refused as "not a sound" although it plays. Cause: content sniffing (`infer` 0.19, and every sniffer that reads the
container) types the container, not the codec: Chrome's `audio/webm;codecs=opus` is a WebM container and comes back
`video/webm`, Safari's `audio/mp4` comes back `video/mp4`; only a bare Ogg stream reads as `audio/opus`/`audio/ogg`.
Rule: an allow-list for recordings names the containers browsers write (`video/webm`, `video/mp4`, `audio/m4a`,
`audio/aac`, `audio/ogg`, `audio/opus`, `audio/mpeg`, `audio/x-wav`), still typed from the bytes, never from the
browser's `Content-Type`; prove it with a real recording from a browser (Chrome with
`--use-fake-device-for-media-stream`), not with a file you made by hand.

## 9. Response headers and a strict CSP

**Use the package:** `laravel-rust-security-headers` (crates.io, 0.3.0 on laravel-rust 0.3.0) sends everything below
from one provider: nonce CSP for scripts and styles without `'unsafe-inline'`, HSTS (HTTPS only, never `local`),
Referrer-/Permissions-Policy, COOP, CORP, `frame-ancestors` + `X-Frame-Options`, `no-store` on the `web` group,
report-only and a report route. Apps register `SecurityHeadersServiceProvider` and wire the frontend as in 9.3; they
don't write their own header middleware. The traps below are what the package and its first app (05.12.2026) ran
into, so they still apply to reviews and to anything outside the package.

### 9.1 The framework sets only two headers

`SecurityHeaders` (global) adds `X-Frame-Options: SAMEORIGIN` and `X-Content-Type-Options: nosniff` — nothing else,
from 0.1.5 to 0.3.0. No CSP, HSTS, `Referrer-Policy`, `Permissions-Policy`, COOP/CORP, no `Cache-Control` on HTML.
Two answers never reach any middleware and carry none of an app's headers: the health route (`/up`), and — outside
`APP_ENV=local` — the framework's `400` for an unknown `Host`. Measure the real response (`curl -skD - <url>`) on a
page, an Inertia XHR (`X-Inertia: true`), a JSON error, a 404 and a static file, and check which headers the proxy
adds — usually none.

### 9.2 HSTS belongs in the app (or a shared package), not in the proxy config

One way for every app, whatever runs in front (Caddy, nginx, a PaaS), testable in a feature test. Send it only when
the request was HTTPS (`request.is_secure()`, which honors `X-Forwarded-Proto` only from `trust_proxies`) and never
with `APP_ENV=local`; make `max-age`, `includeSubDomains` and `preload` configurable (preload off by default). The
proxy then only terminates TLS and sets **no** security headers of its own, or they arrive twice and may contradict.
The CSP can't live in the proxy anyway: its nonce changes per request and has to reach the template.

### 9.3 A nonce CSP works without `'unsafe-inline'` — for scripts and styles

Framework building blocks (0.1.5 to 0.3.0): `view::use_csp_nonce(&nonce)` per request in a middleware; `vite(..)`,
`vite_react_refresh()` and the dev reload script then render `nonce="…"` themselves; templates read
`{{ csp_nonce() }}`. Inertia v3 page data is `<script data-page type="application/json">`, which is never executed
and needs no nonce.

**One tag for the frontend:** `<meta property="csp-nonce" nonce="{{ csp_nonce() }}">` in the root template. Vite reads
exactly this tag (its `nonce` **property**) for the `modulepreload` links of lazy pages and for the styles its dev
server injects — no `html.cspNonce` needed. Read it in `app.tsx` as `document.querySelector<HTMLMetaElement>(
'meta[property="csp-nonce"]')?.nonce`: browsers hide the attribute after load, `getAttribute('nonce')` is `""`. Don't
put the nonce in a `content` attribute, where any script on the page can read it.

| Source of inline code | Behavior | Fix |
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

**With `ASSET_URL` (laravel-rust 0.7) the built files come from another origin**, such as a CDN. Set it for the
frontend's build **and** at runtime. Allow that origin in `img-src` and `font-src` (laravel-rust-security-headers 0.6
does it by itself; take out a source you added by hand). The CDN itself must send `Access-Control-Allow-Origin`, which
module scripts and fonts need, and `Cross-Origin-Resource-Policy: cross-origin` instead of the app's `same-origin`.
Without the variable nothing changes.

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
- **An address browsers call without a CSRF token (reports, beacons) belongs outside the middleware groups**
  (`routing.routes(..)`), not in `api`. With `stateful_api()` the `api` group checks CSRF as soon as a session cookie
  comes along, and `without_middleware::<PreventRequestForgery>()` doesn't reach that check (laravel-rust 0.7). Give the
  route its own body limit and throttle. laravel-rust-security-headers 0.6 moved its address from `/api/csp-reports` to
  `/csp-reports`.
- Paths hold secrets (`/reset-password/{token}`): log only the first path segment of the page and only the origin of
  a blocked URL; cap body size and rate.
- Cap a public endpoint that writes to the log twice: per client **and** overall. A limit per client alone lets many
  clients fill the disk. Check the per-client limit first, so one client that is refused doesn't use up the overall
  budget; a test with one noisy client and one quiet one keeps that order (laravel-rust-security-headers 0.4.1).
- A route that sends its **own** `Content-Security-Policy-Report-Only` (to try a new policy) must still get the
  enforced policy: up to laravel-rust-security-headers 0.2.x it got none, from 0.3.0 the package adds it. Only a
  route's own `Content-Security-Policy` decides alone.
- A report is the sender's text. Before logging, replace control characters (`char::is_control`), the line and
  paragraph separators U+2028/U+2029 and the UAX #9 direction controls (U+061C, U+200E/F, U+202A–202E, U+2066–2069) so a
  report can't forge or hide a line, and drop
  `user:password@` from reported URLs. **Parse first, cut second:** cutting each value to N characters before
  splitting the URL leaves a long password without its `@`, and the "origin" then is `https://user:secret…`. Take
  origin/first segment of the whole value, then cap and clean the result; test with a password longer than the cap
  (laravel-rust 0.3.0).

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

### 9.8 A download of personal data: type, name, cache, and the format's own rules

An export (GDPR access, vCard, JSON) is a `Download` with headers you set yourself:
- `Content-Type` exactly as the format's RFC registers it. Read its IANA section, not a draft or a sister format:
  JSContact (RFC 9553, section 3.1) is `application/jscontact+json` with only an optional `version`; a `;type=card`
  copied from JSCalendar is wrong. vCard (RFC 6350, section 10.1) is `text/vcard`.
- `Content-Disposition: attachment` with a file name made of the record's key alone, so no name lands in a header, a
  proxy log or the download history.
- `Cache-Control: no-store`.
- `X-Content-Type-Options: nosniff` on the route itself only matters where an app removes `SecurityHeaders`; a feature
  test sees the global header anyway, so only a test app without that middleware proves the route's.

A text format with line rules (vCard: CRLF, folding at 75 octets) breaks on the console: `console.line()` adds its own
`\n`, so `console.line(text.trim_end())` ends the last line in a bare `\n`. Strip only the final `\n`
(`strip_suffix('\n')`) and keep the `\r`. Prove such a writer with hostile input in every text field (CR, LF, NEL,
U+2028, NUL, escapes, bidi, a 4-octet character at a fold) against a second parser, and count `BEGIN:` lines: exactly
one. (laravel-rust 0.3.0.)

### 9.9 A service worker only for the visitors it serves

A privacy notice said guests' browsers keep only a session and an XSRF cookie, yet a guest page left a registered
service worker and a Cache Storage of build assets: the frame registered the worker on every Inertia page, signed in
or not. Register a worker only for the visitors it serves (`page.props.auth.user` set, when it exists for
notifications or offline data), and unregister it on sign-out. Check claims about the device's storage in the running
browser (`navigator.serviceWorker.getRegistrations()`, `caches.keys()`, local and session storage, `set-cookie`
headers), not from the feature's code. (laravel-rust 0.4.0.)
Inertia's history encryption (`encryptHistory`) keeps a per-tab key, `historyKey`, in session storage for every
visitor, guests included: a notice that lists the device's storage names it too. A sign-out answering
`Clear-Site-Data: "cache", "storage"` removes the worker and its caches; a session that only expires does not, so the
former account's worker stays registered. (Inertia v3.)
That header leaves every cookie in place: a UI preference (`sidebar_state`) and laravel-rust-authentication's device
cookie (`authentication_device`, OWASP device cookie, `forever()`) survive sign-out by design; the remember cookie goes
only because the package removes it. `forever()` sets `Max-Age` to 400 days (laravel-rust-core 0.4, the longest
browsers allow), so the notice says "up to 400 days".
Measure the cookies signed in, signed in with "remember me", and after sign-out before writing the notice.
(laravel-rust-authentication 0.17.5.)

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
- **A passkey the app uses for something else is never reported as unknown.** Symptom: a passkey made for signing a
  document disappears from the password manager after someone tries it at the sign-in. Cause: the sign-in doesn't know
  its credential id and calls `signalUnknownCredential`, which tells the authenticator to remove or hide it (WebAuthn
  L3 §5.1.10.2). Rules:
  - Such a passkey gets a `user.id` of its own: one with the same `rp.id` and `user.id` replaces the sign-in passkey on
    the same authenticator (L3 §5.4).
  - Before signalling, ask the app whether it uses the credential id elsewhere
    (`uses_passkey_elsewhere`, laravel-rust-authentication 0.21), only for ids the package doesn't know, after the
    throttle and the challenge, before the user handle; an error of the app answers `500` without the signal.
  - The answer for "no" stays byte for byte the old one; test each step's order with a counter-proof, and with a
    virtual authenticator that the passkey stays (`credentialDeleted` only for a truly unknown one).
- **No ceremony in a cookie session.** The framework's default session driver is `cookie`, and the webauthn-rs state
  holds every allowed credential: a few passkeys outgrow the 4 KB a browser keeps (measured: 3 passkeys for a
  confirmation, 15 with 64-byte ids for a registration, 20 for the second step ≈ 9–11 KB). laravel-rust 0.3 lost the
  session silently; 0.4 answers 500 in debug/testing and drops the cookie in production. Refuse every options route
  with a readable `409` that names `SESSION_DRIVER=database`, **before** loading the account's passkeys (or an empty
  list answers 404 and tells who has passkeys), and refuse switching passkeys on; keep listing and removing usable.
  Test each route with the driver set to `cookie`. (laravel-rust 0.4.0.)

## 11. Real-time channels (Reverb)

### 11.1 Reverb checks who may listen only when a page subscribes

Symptom: a member removed from a group still sees its new messages on a page that stayed open; after a reload they
don't. Cause: the channel authorization (`channel.private(...)`, answered at `POST /broadcasting/auth`) runs once per
subscription; Reverb has no way to end one subscription from the server (`terminate_connections` closes only connections with a presence `user_id`; a page that never joins a presence channel escapes it), so a shared channel such as
`private-chat.conversations.{id}` keeps delivering to everyone who subscribed while they were allowed. Rule: when
membership can end, don't give the group a channel. Read the recipients after the change's own lock and broadcast to
each one's own channel (`private-….person.{id}`): who left before the change isn't among them, however long their page
stays open. Keep the recipients in a `#[event(skip)]` field and return their channels from `broadcast_on`; the
framework splits more than 100 channels into several API calls. Cost measured on one node: 300 recipients, 20
messages/s, p99 8 ms instead of 5 ms, Reverb under 10 % of one core, nothing lost. Prove it live: one page subscribed
through the app's real auth route, removed, then every kind of event sent; it must hear nothing more. What still
outlives a lost right is the person's own channel and any presence channel, until they reconnect.

### 11.2 Client events are on by default; switch them off

Symptom: none in the app; any subscriber can send `client-*` events to everyone else on a private or presence channel
(a fake "typing" or a fake message), past the server's rights, throttle and audit log. Cause: Reverb's
`REVERB_APP_ACCEPT_CLIENT_EVENTS_FROM` defaults to `members`. Rule: an app that sends everything through its own routes
runs Reverb with `REVERB_APP_ACCEPT_CLIENT_EVENTS_FROM=none` (Reverb then answers a client event with code 4301 "The
app does not have client messaging enabled." and passes nothing on), names it in its README and its deploy recipe, and
has a check that sends one client event and expects 4301. "Typing" goes through a throttled route that broadcasts with
the member the session names.

## 12. Social login (Google, GitHub, Microsoft, your own provider)

Checked with **laravel-rust 0.7.0** (`laravel::auth::social`) and laravel-rust-authentication 0.23.0. The framework
brings the redirect, `state`, PKCE and the exchange; it sends no `nonce`. Whom the profile belongs to is up to you.

### 12.1 The key of a person is issuer and subject, never the address

**Symptom:** none until two people share a number: account 42 of a company's own GitHub server signs in as account 42 of
github.com, or a person of one Microsoft tenant as one of another.
**Cause:** the profile's `id` is unique only at whoever gave it out, and one provider name can stand for many.
**Rule** (OpenID Connect Core §5.7, OWASP ASVS 6.8.1): store a unique key of provider, issuer and id.

```rust
fn subject_hash(user: &social::User) -> String {
    sha256_hex(json!([user.provider, issuer(user), user.id]).to_string())
}
```
- **Microsoft:** the tenant `tid` (in `user.raw`) **and** the object id `oid` (the framework's `user.id`); never `oid`
  or `sub` alone.
- **GitHub:** the server's address when `GITHUB_URL` isn't github.com.
- Decide this before the first release: a stored hash can't be recomputed later. A hash also spares you MySQL's
  comparison without upper and lower case.

**Test:** two `social::User::fake` with the same id and different `tid` are two people; counter-proof without the
issuer.

### 12.2 Never link by email

**Symptom:** whoever gets hold of an address at a provider (a tenant whose administrator writes any address, a domain
that changed hands, a provider that doesn't check) is signed in to the account with that address here.
**Rule:** a link is made only by the person who is signed in **and** has just confirmed it is them (sudo). A provider's
account nobody linked gets one answer: "not linked here; sign in another way and link it in your settings". The
framework's documentation shows linking by verified address; an app where an account matters leaves that out.
- With registration closed the answer is the same whether an account with that address exists or not, or the way back
  tells who has one. Test by comparing both answers. With it open, an account is offered only for an address the
  provider calls verified, so at most the address's owner sees a difference.
- An identity that belongs to another account is refused, never moved. Mail the owner on linking and on unlinking.
- Counter-proof: an existing account with the provider's verified address must stay signed out.

### 12.3 The way back is open to everybody

- Log the provider's error text only when **this** browser had started a sign-in; anyone can open the callback with any
  text. Count requests per network (§1.3a).
- Keep in the session what the journey was for (sign in, link, confirm), for ten minutes and one use, as an enum: a
  journey begun to sign in must not end as a link.
- The app's own second factor is asked for after the provider, as after a password, unless an administrator trusts that
  provider.
- With `SESSION_SAME_SITE=strict` the browser comes back without its session: don't let the provider be switched on, and
  say why.
- Every tenant with an `APP_URL` of its own needs its own callback address registered at the provider.

### 12.4 Confirming again: `prompt=login` is a wish

Microsoft takes `prompt=login`, but whoever controls the browser can take the parameter out of the address. Check
`auth_time` in the claims against the moment the journey began, with a small allowance for clocks. Microsoft sends it
only if the app's registration lists it as an optional claim for ID tokens; say so in the guide. Google and GitHub offer
only `select_account`, so freshness can't be proven there: where it matters, ask for the second factor too.

### 12.5 The last way in stays, and an agent only closes doors

- Accounts made through a provider have no password. Unlinking and removing a passkey ask "is there another way in?"
  **under the lock** on the account; without it two removals at once each still see the other way. Switching a provider
  off can't ask everybody: keep "forgot password" or a link to a first password as the way back. Unlinking ends the
  other sessions and remembered browsers, as with a passkey (§10), and the account's tokens and agents
  (`IdentityUnlinked`).
- Switching a provider on, or trusting it to replace the second factor, is a loosening: only a person who just confirmed
  it is them, with an entry in the log. An MCP token may switch a provider **off**, never on. Test both directions with
  the same token; counter-proof without the rule.

## Review checklist

- [ ] Every throttle around a slow check uses `attempt` before the check; a parallel test proves it.
- [ ] No counted check (password, code) inside a transaction that rolls back when it fails.
- [ ] Lock messages give rounded-up seconds; tests freeze time.
- [ ] Guessable factors: rate **and** DB-counted ceiling **and** owner notice.
- [ ] Password: budgets per `email|ip`, per IP over every address, per account over every IP; success clears only
      the first; known devices spared; same answer with and without an account.
- [ ] A request that names nobody is counted only per network, generously: seven people of one office get through.
- [ ] Social login (§12): the key holds the issuer (Microsoft `tid` + `oid`, the GitHub server); never linked by email;
      one answer whether an account exists or not; `auth_time` checked; the last way in decided under the lock; a token
      switches a provider off, never on.
- [ ] Codes under 112 bits stored with a salted password hash.
- [ ] No framework convenience rule beside the app's own guarded check; one path per protected action.
- [ ] Side paths discard unverified state; conditional writes carry their condition in `WHERE`.
- [ ] Password consequences live in actions, not field listeners.
- [ ] Ending sessions checks the session driver and ends the remembered browsers too, on every path (console
      `--all` included).
- [ ] One lock order for the whole crate, checked against every transaction, console commands included.
- [ ] Secrets, signatures and digests compared in constant time; no `==` on them.
- [ ] No derived `Debug` on types holding secrets; every writer into a log masks through the same function, map keys
      in secrets too; a 4xx from a tool or job is shown, not reported as a server error.
- [ ] Generated code escapes values per target language; no URL from a value starts with `//`; SQL without parameters
      uses the connection's `escape` (§4.10).
- [ ] Public endpoints that log are capped per client and overall, per-client first.
- [ ] A reader of a block-wise sealed file (STREAM) authenticates the last block in `open`, before it trusts the length; cuts at every remainder around a block boundary tested (§2.4).
- [ ] `auth.login` only after the last factor on every path; `LoggedIn`/`UserAuthenticated` tested as not dispatched
      while a factor is still asked for.
- [ ] Authentication facts live in request-local state (`#[laravel::once]` slot), never only in context values that
      jobs inherit.
- [ ] Access that should end on a new password, admin 2FA reset or ended sessions is refused at read time against a
      security stamp written in the core (no `cfg`); not only revoked by a listener a build can leave out; strict `<`
      and the build sequence tested.
- [ ] Every guard of your own sets the framework's `Scopes`, from what the holder may still give, only on success;
      `token_can` isn't relied on behind no guard (§3.9). Routes a token reaches check the right **and** the scope.
- [ ] A second factor of the framework beside your own sign-in: refused at boot and again at every sign-in; the message
      and the guide move the accounts first (§3.10).
- [ ] Session checks run on `api` too, do nothing without a session, answer `403` as JSON (§3.11).
- [ ] Switching an account off **and on** ends sessions, remembered browsers, links, tokens, agents and open codes in
      its transaction, asserted after each step (§3.12).
- [ ] One shared function reads a host; it gets the host as the request named it; a table of spellings tests it (§4.1f).
- [ ] No access decision on `host()`/`ip()` fallbacks; an anti-rebinding host check runs in every environment; trusted proxies per installation from the environment, no
      private /12 or /8; no `Redirect::back()` outside CSRF-protected writes.
- [ ] Connections derived from the app's database URL drop or refuse `user`/`password`/`dbname`/`options` in its
      query; a test checks `current_user`/`current_database()` over the derived connection.
- [ ] "Hidden" routes compared byte-for-byte with a real unknown path, debug on and off; fallback without CSRF.
- [ ] Hidden routes: twin table test that also compares the session's previous URL (`back()` without `Referer`);
      marking and routing read one path table.
- [ ] Toolbar/polling `fetch()` to JSON routes marked as prefetch, so `back()` never lands on JSON.
- [ ] A wrong method and `OPTIONS` under a hidden prefix answer like an unknown path (global middleware, GET twins
      for write-only routes); links that only need to match someone take the id as a number, not by model binding.
- [ ] 404 never stands in for an authorization check; `APP_DEBUG` off wherever strangers reach the app.
- [ ] No `feature::all()` (or other writes) on guest `GET`s.
- [ ] No addresses, mail bodies or response bodies in collected logs; outgoing URLs with a key in the path use
      `.redact_url()`.
- [ ] Account-changing tools refuse the caller's own password/e-mail; policy before validation.
- [ ] Powers a token narrows also apply in package hooks that receive only the account (viewer/policy traits): they
      ask `current_token()`; the audit's `hidden_through`/`hidden_kinds_through` answer from the token; probed with
      the narrowed token of a privileged account.
- [ ] A caller without a token (agent) reaches only what was opened for that way; no `is_none_or` on a token; tested
      through an entrance that exists only with `testing` and is proven missing from the release binary (§7.6a).
- [ ] Code that gets only the account asks `current_caller()` and matches `Agent`; set at the entrance after the check,
      kept in the request's context; jobs, `dispatch_sync` included, decided before they start (§7.6b).
- [ ] Every way to a result refused to agents is listed and walked over HTTP, signed routes included (§7.6a).
- [ ] A tool field means the same when read and written, or the description names source and field; unknown fields
      refused; a direct right survives every change of the role that grants it too (§7.10).
- [ ] Unknown fields refused after the tool, with rollback, behind the rights check and the lookup; effects outside
      the transaction come after `refuse_unknown_arguments()`; every schema closed with `properties` (§7.11).
- [ ] A passkey the app uses elsewhere is asked about before `signalUnknownCredential` and has its own `user.id` (§10).
- [ ] An MCP endpoint for signed callers: signature over the raw body first, unknown callers only `403`, known ones
      never `401`/`429`/`5xx`, the limit per holder and signed session (§7.9).
- [ ] A refusal shown outside HTTP carries the status-setting error's message only, no causes or context;
      `writeOnly`/secret arguments masked at every depth of the schema.
- [ ] Records from a DNS answer (or another resolver) checked by name against the asked one; tested with a mixed
      answer.
- [ ] Every program a holder of a secret starts gets its environment from an allowlist (or at least without the
      secret); `PR_SET_DUMPABLE` doesn't survive `exec`; the test proves the fake program ran.
- [ ] Routes whose answers carry a record (409 `current`, the changed record, duplicate hints) also need the read
      ability; probed with an account that has every ability but view.
- [ ] Routes that hide records: policy before the rules (authorize hook on the input type, or `request.validate()`
      after `authorize`), probed with invalid input against a missing id.
- [ ] Names people pick from a list (roles, teams, tenants) compared by UTS #39 skeleton, under a lock.
- [ ] Checks against stored state (may take, may grant, kept for self) read it under the row lock, on every path:
      routes and the public API.
- [ ] Response headers from `laravel-rust-security-headers`, measured live: HSTS (HTTPS only), nonce CSP without
      `'unsafe-inline'`, `Referrer-Policy`, `Permissions-Policy` (only features Chromium knows), COOP, CORP,
      `frame-ancestors`, `no-store`; `report-to` only over HTTPS.
- [ ] "No CSP violation" proven with a `securitypolicyviolation` listener and a positive control, toasts, dialogs and
      navigation included, dev and build.
- [ ] Passkeys: `residentKey: "required"` for sign-in without an address; counter compared in the `UPDATE`, 0 never
      resets it; handle bound to the account; throttle per credential id and per place; signature checked before
      account-state logging; removal forgets remembered browsers; last-factor rule under a row lock; no ceremony in a cookie session (409
      before the passkeys are loaded).
- [ ] Every free-text field carries the printable-text rule, also beside a format rule; tests send NUL and U+202E.
- [ ] A download of personal data: registered media type, key-only file name, `no-store`, `nosniff`.
- [ ] Length rules check the normalized value that is stored, not the typed one.
- [ ] Image uploads: decoding bounded in parallel (semaphore, permit moved into the blocking task), throttled per
      account, service has `MemoryMax=`.
- [ ] Tenant and provisioning roles: the central database, `postgres` and `template1` closed to `PUBLIC`, and
      checked by the code before a tenant is made; the provisioning URL guarded like a superuser's: never in `.env`
      (a child reads it back despite `remove_env`), a tenant's process refuses to boot when it sees it.
- [ ] Every dump of an app's or tenant's database is loaded signed in as its role (or a role made for that load), never
      as `postgres` with `SET ROLE`; every read in such a database as its role too. The clean-up after it survives the
      tenant's own database settings, and an `EXIT` trap under `set -e` goes on when a step fails.
- [ ] A folder a package writes sensitive files to is refused at boot when it is the base path, `storage`, inside
      `public` or a local disk with a `mount`, with links followed before `..` is folded.
- [ ] No secret inline in a statement whose text reaches an error; only `DatabaseError` words reported.
- [ ] A clean-up that destroys decides on what it read after its lock, in the lock's transaction.
- [ ] A security log entry that makes a change visible is written in the change's transaction, on every path.
- [ ] No listener, event or mail decides whether a guess counts, a factor is used up or a lock is set: only log, counter
      and marks in the transaction, the rest after it, each reported on its own; answers compared with a failing
      listener.
- [ ] Nothing only the server says lies in `lang/`; a test reads a guest's page for the keys of the server's folder.
- [ ] A clean-up deletes only what carries its own mark, not what has the right name.
- [ ] Recording uploads allow the containers browsers write (WebM/MP4 sniff as `video/*`), proven with a real recording.
- [ ] No shared real-time channel for a group whose membership can end: broadcast to each member's own channel, the
      recipients read after the change's lock; a live test proves a removed member hears nothing more.
- [ ] Reverb runs with `REVERB_APP_ACCEPT_CLIENT_EVENTS_FROM=none` unless the app needs client events.
- [ ] A value that follows the request's host: trusted hosts only, one spelling, `Vary: X-Forwarded-Host` when
      cached, kept with state that waits for a second request.
- [ ] A callback from a service on the same server reaches the app with a trusted `Host`, proven outside
      `local`/`testing`.
- [ ] A gate that hands out certificates for hosts reads a name with the router's rule and refuses every other
      spelling (`%2E`, full width, `。`).
- [ ] Code readable for people: domain names, short steps, framework forms, comments only for the why.
