---
name: laravel-rust-backend
description: Backend patterns and traps for Laravel for Rust apps beyond the starter skills — i64 ids, one action per operation shared by handler, console and MCP, stale models after query updates, transactions and row locks (rules across rows, get-or-create in someone else's transaction, retried transactions and what the request remembers, saves that start from the locked row, MySQL snapshots, index-only locks and lock paths, writes repeated after a lost connection), unique checks, migrations that move or rename data, enum columns with unknown values, input structs (left-out fields, format rules, times from input that overflow, unknown enum values), runtime module switches as typed feature flags, per-user and per-mail language with laravel-rust-localization (cookies, plurals, field labels, background tasks), mail and job timeouts, the context per database, errors whose headers exist only after the response boundary, console commands, WebSockets, error pages rendered after all middleware, queued jobs across a release, and sessions of overlapping requests (laravel-rust-session). Use when writing handlers, actions, models, migrations, input structs, feature flags, localization, mail, jobs, console commands or fallback routes.
---

# Laravel Rust: backend patterns and traps

Checked against **laravel-rust 0.3.0**. Base: the
framework skills `writing-laravel-rust-apps`, `database-and-models`, `validation-and-input`, `queues-and-workflows`, and
the bundled docs (located by the `writing-laravel-rust-apps` skill's docs script). Never guess an API from Laravel PHP.

## 0. Code is written for people to read and check

Laravel's whole spirit is code a person reads once and understands — to check what it does, not only to run it. Hold
Rust code to the same bar; a reviewer must be able to verify a rule by reading, without running a debugger.

- Name things after the domain (`actions::users::invite`, `may_remove_own_rights`), not after the mechanism
  (`process`, `handle_data`, `Manager`, `utils`).
- Short functions that read top to bottom like the steps of the operation; early returns over nested `match`/`if`.
- The framework's expressive forms over hand-rolled plumbing: `route!`, `redirect!`, `props!`, `invalid!`,
  `abort_if`, `Valid<T>` — the same words the docs and the next reader use.
- No clever generics, macros or trait layers for a single caller; repeat two lines rather than hide them.
- Comments only for a non-obvious *why*. If code needs a comment to say *what* it does, rename or split it. In a
  library, a *why* may take a short paragraph when the reason is a race or a database quirk the reader can't see.
- No TODO notes in code: do it, or put it in the tracker. That is stricter than `rust-best-practices`, which accepts
  a TODO with an issue.
- Line counts are a search aid, not a rule. A long function that reads as ordered steps (a migration,
  `app::configure`, a mail's texts) stays whole, as `writing-laravel-rust-apps` says: don't extract mechanically to
  meet a limit. A review that lists functions over 60 lines reads each one before calling it a finding.

```rust
// readable — every line is a step of "invite a user"
pub async fn invite(input: InviteUser) -> laravel::Result<User> {
    let user = User::create_invited(&input).await?;
    mail::to(&user).send(Invitation::new(&user)).await?;
    Ok(user)
}
```
Wrong: a generic `ResourceService<T, R: Repository>` with one implementor; a `process()` that does five things.

## 1. Ids are `i64` — the starter's `u64` is wrong for us

**Contradiction:** since 0.1.5 `laravel new --rust` generates `User::id: u64`, and the framework skills' examples use
`u64` (community PR laravel/rust#129, template only; unchanged in 0.3.0). **Rule:** primary and foreign keys stay
`i64`. **Why:** `docs/models.md` still names `i64` for auto-increment keys; Postgres has no unsigned `bigint`;
switching touches every model, test and package API for no gain. Re-evaluate only when the framework docs themselves
move to `u64`. When you sync a new starter, don't take this change over.

## 2. One action per operation, one way per thing

### 2.1 Logic lives in an action, never only in a handler

Handlers, console commands, jobs and MCP tools call the same `src/actions/<domain>.rs` function, which does
authorization-relevant checks, validation that isn't on the input struct, the write and the follow-ups. Half in the
handler, half in an action means the second caller (console, MCP) skips half the rules. Policies and validation are
the same for every caller; check policy and record **before** validating input.

```rust
// handler
pub async fn update(Authenticated(me): Authenticated<User>, user: User, Valid(input): Valid<UpdateUser>)
    -> laravel::Result<Redirect> {
    actions::users::update(&me, user, input).await?;
    Toast::success("app.users.saved").flash()?;
    Ok(redirect!(users::index))
}
// console command and MCP tool call actions::users::update(&me, user, input) too.
```

### 2.2 A second way for the same thing is a bug waiting to happen

Our cleanliness review of a whole app found ~16 "second ways": toasts written three ways, a password check with and
without throttle, the same guard in middleware and in actions, URLs half from `route!` and half hard-coded, texts
translated half on the server and half on the client, the "can't remove your own rights" rule built twice — one copy
drifted and became a hole. **Rule:** before adding code, search for the existing way and use it; if two exist, remove
one in the same change. URLs always come from the server (`route!`).

### 2.3 Starter examples run in production until you delete them

The starter wires live examples: `example_middleware` on every web request, `schedule.command("inspire").hourly()`,
a private channel `example-channel` that returns `true` for everyone, `/api/version` revealing the framework version,
`ExampleEvent`/`handle_example`, a Sentry config stub, unused dependencies (`thiserror`, tokio `fs`). Remove them with
the first real feature. Diff reviews never see them — review the whole tree against the scaffold commit once
(`git archive <scaffold> | tar -x -C <tmp>`). See `laravel-rust-project-setup`.

## 3. Models and the database

### 3.1 A query update doesn't touch the model in memory

`update!(User::query().filter(..) { name, .. })` writes only to the database; `mail::to(&user)` afterwards still uses
the old name. And `update!(user { .. })` on a model writes only columns that differ from the in-memory state — with a
stale model, changes are silently dropped. After a conditional query update, set the fields you still use in memory or
reload the model.

### 3.2 Conditions of a write belong in its `WHERE`

See `laravel-rust-security` §3.3: `if` before `update!` races; filter in the query and check the row count.

### 3.3 A transaction takes everything with it — but it doesn't serialize

Inside `db::transaction` every query joins — also model queries not using `tx`, and the database cache, session and
queue stores. Nested `db::transaction` is a savepoint. An `invalid!` inside rolls back everything written before it,
so a refusal never leaves half a change. But a rate-limit hit inside a rolled-back transaction is rolled back too.

**A rule across several rows needs a lock, not "write, then count".** Under Postgres' default isolation (READ
COMMITTED) each transaction counts the rows as they were before the other one committed. Two requests that each take
a different row away both see the other row still there, both commit, and nothing is left. Found in a review: two
super admins switching each other off at the same moment, or a super-admin service account switching off the last
human, left no active super admin. Lock the rows the rule is about first, in a fixed order, then count, then write:

```rust
db::transaction(async |_| {
    let active: Vec<i64> = db::table("users")
        .filter(col("is_super_admin").eq(true))
        .filter(col("is_active").eq(true))
        .order_by("id") // the same order in every caller, so two of them never deadlock
        .lock_for_update()
        .pluck("id")
        .await?;

    if active == [user.id] {
        invalid!(is_active => trans("validation.last_super_admin"));
    }

    update!(user { is_active: false }).await
})
.await?;
```

The second request waits on the lock; when the first commits, Postgres re-reads the locked rows and the second counts
without the one the first took. Put the check in one function and call it from every action that can take a row away
(switch off, revoke a right, delete), so form, JSON, MCP and console share it (§2.1). Lock only on saves that may take
something away (here: `is_active` false); every other save goes without the lock.

**The re-read covers only the locked row's own columns, and only if it was updated** (checked on 0.3.0, Postgres 17).
After the wait, Postgres checks the `WHERE` again (EvalPlanQual) only when the other transaction *updated* the locked
row, and even then an `EXISTS` on another table reads the old snapshot. A filter that lives in another table — `has`,
`doesnt_have_where` — is therefore not re-checked: `Project::query().doesnt_have_where(Project::members,
ProjectMember::role.eq(ProjectRole::Lead)).lock_for_update()` waits behind a transaction that locked the project (its
own `lock_for_update` before changing the team) and made someone lead, and then still returns the project as "without
a lead". The next statement sees the new state (READ COMMITTED takes a snapshot per statement). **Rule:** after such a
lock, read the related rows again and decide on that read (skip a project whose team has a lead by now), not on the
locking query's filter. Reproduce in psql: A `begin; select id from p where id = 1 for update; update m set role =
'lead' where …; select pg_sleep(2); commit;`, B `select id from p where not exists (select 1 from m where m.pid = p.id
and role = 'lead') for update;` started during the sleep — B returns the row anyway.

**Testing it:** a "race" test in `#[laravel::test]` that sends two requests through `task::map` runs them on one
connection, one after the other — it stays green without the lock and only proves the outcome. Prove the lock itself:
record the statements with `db::listen` and require the start of the app's transaction → the lock → `update`, with
no end of it in between, compared case-insensitively. Since 0.3 a test's own transaction makes the app's one a
savepoint: `db::listen` sees `savepoint laravel_savepoint_N` … `release savepoint laravel_savepoint_N`, not `begin` …
`commit` (`laravel-rust-testing` §6). Anchor the lock at both ends, as in `laravel-rust-testing` §6: `starts_with` on
the select and its table and filter, and `ends_with(r#"order by "id" asc for update"#)`. A bare
`contains("for update")` stays green for `for update skip locked` (skips the locked rows, so the count is wrong) and
`for update nowait` (fails instead of waiting); neither is the lock you meant. Counter-check by removing
`lock_for_update`, then `order_by`, then by appending `.skip_locked()` and `.no_wait()`: the test must go red each
time. Touch the source file before each run, or cargo tests the old build.

**A count under `lock_for_update` deadlocks on MySQL and MariaDB while nothing matches yet** (checked on 0.3.0,
MySQL 8.4, MariaDB 11.8). A limit such as "at most N grants per person" counts `… FOR UPDATE` and then inserts. When
the person has no row yet, InnoDB locks only the gap in the index where that row would go, and gap locks don't
conflict: two first requests at the same moment both get it, both insert into that gap, each waits for the other, and
the database ends one with `1213 Deadlock found when trying to get lock` — a `500` for the second request. With one
row already there the record lock serializes them and nothing happens, so the bug only shows on a person's very first
rows. Postgres (an advisory lock per key) is not affected. Run such a count-then-insert in
`db::transaction_with_attempts(3, …)` instead of `db::transaction`: the retry sees the other's committed row and counts
it. If it still fails after the last attempt, answer something a client can retry (`503` with `Retry-After`) rather
than a bare `500`. A listener with `at_dispatch` runs again on each attempt (its database writes roll back with the
failed one, effects outside the database don't); listeners that wait for the commit hear the event once. Prove it
with the app on its own connections (`laravel-rust-testing` §6, "A real deadlock needs an app without
`refresh_database()`"): ten rounds of two first exchanges through `task::map` on MySQL — `[200, 500]` with
`db::transaction`, `[200, 200]` with the retries.

**A retried transaction must not decide on anything the request remembers** (checked on laravel-rust 0.4.0,
Postgres 18, MySQL 8.4, MariaDB 11.8). Symptom: once in a while under load, a sign-in setting is saved as loosened
without its security log entry, audit entry, events or mail. Cause: a helper that retries the transaction on a
deadlock or serialization failure (40001, 1213, 1020) ran the closure again. The first attempt had read the setting
through `feature::value` and written the new value; the framework keeps both for the rest of the request, and the
rollback takes back the rows, not that memory. The second attempt read "before" equal to the new value, saw no change
and wrote no entry. The same holds for `auth.user()`, the session and the cache: nothing outside the database rolls
back. **Rule:** a closure that may run again decides only on what it reads from the database inside the transaction,
after its lock. Whatever comes from the request (the session id, a code hashed already, a budget taken in the cache)
is settled before the transaction and only used inside. When the closure needs a memoized value, run it once
(`db::transaction`, no retry) and let a database abort be an error. In the review, list every retried closure of the
crate with what it reads. **Test:** make the database abort the closure once, after its first write, with a
serialization failure, and assert all or nothing: the change with its log entry, or neither; assert as well that the
abort really came (`laravel-rust-testing` §6).

**On MySQL and MariaDB, never read first and then write "only the difference"** (checked on laravel-rust 0.4.0,
MySQL 8.4, MariaDB 11.8). Symptom: syncing a holder's roles reports success and leaves a role that another request
gave in between (MySQL), or fails with `1020 Record has changed since last read` (MariaDB). Cause: under REPEATABLE
READ the first plain `SELECT` fixes the snapshot, and every later plain `SELECT` sees that old state, also behind a
`FOR UPDATE` on another row. A `remove = before − after` computed from such a read misses what was committed since.
**Rule:** let the statement carry the condition (`DELETE … WHERE holder_id = ? AND role_id NOT IN (…)` hits the
current rows), or lock first and read nothing plain before the lock (a locking read doesn't fix the snapshot,
`laravel-rust-testing` §6). Postgres takes a fresh snapshot per statement under READ COMMITTED, so it stays green
there; `laravel-rust-performance` §2.5 holds only under this rule.

**A decision taken before the lock is a decision on old data, also when the read was in the handler** (found in
review, laravel-rust-authentication 0.17.2 and laravel-rust-permissions 0.9.1). Symptoms: saving the sign-in settings
through a token, which may only tighten, silently turned back a tightening another admin had just saved (every
database); and on MySQL a role sync after another admin had just taken a role away reported "no change" and wrote
neither its event nor its audit entry (MariaDB: `1020`, a `500`). Cause: the state a decision rested on ("is this a
loosening, does it need sudo?", "may this person grant to that holder?", the "before" of the audit entry) was read
in the handler or the check, before the action's lock — from the request's memo or with a plain `SELECT`, which on
MySQL also fixes the snapshot for every later plain read. The lock came later and protected the write, not the
decision. **Rule:** every read a decision rests on happens inside the transaction, after `lock_for_update` on the row
it is about; the handler passes the input in and gets the decision back, and decides nothing on a value it read
itself. A memoized value (`feature::value`, a permission memo) is never "before". **Test:** record the statements with
`db::listen` and require the lock before the first read of that row; and change the row between the handler's first
read and the action, then assert the decision and the audit entry followed the new state.

**A holder without a foreign key is locked first by every write path** (starter, laravel-rust-oauth 0.9,
laravel-rust-api-tokens 0.7). Tokens and OAuth clients name their holder polymorphically, so nothing stops a client
made while its service account is deleted from surviving, and removing a client (client → grant → token) while the
holder is deleted (token → grant → client) deadlocks. Rule: every transaction that saves, deletes or changes the
holder, its tokens or its clients starts with `lock_for_update` on the holder's row and reads it anew (404 when gone),
in the browser, over MCP and on the console; the actions take an already held holder. The permission check runs once,
on the row read under the lock: permissions are memoized per request, so an earlier check in the same request fixes
the later one; before the lock only `view`. A package path that cannot take the holder first (a revocation that runs
token → grant, issuing by `client_credentials`) must not take it afterwards either, or it builds the cycle.

**What the request remembers has to be forgotten after the lock, or the second check repeats the first** (laravel-rust
0.7, laravel-rust-permissions 0.14). A rule decided before the transaction and again on the held row is worth nothing
the second time when permissions are memoized: it gets the old answer. Hold, forget, decide, in one function that every
changing path calls:

```rust
/// Holds `user` and decides on the account as it stands whether `me` may change them.
async fn hold_to_change(me: &impl HasPermissions, user: &User) -> laravel::Result<User> {
    let held = hold(user).await?; // `lock_for_update`, read anew, 404 when gone
    forget_permissions_of(&held).await;
    UserPolicy::changing(me, &held).await?.authorize()?;

    Ok(held)
}
```
It forgets the holder's permissions, not whether they are a super admin: that comes from the row just read. Cost in one
application: two queries more per save, one per deletion. Test: take the right away while the request waits for the
lock; counter-proof without `forget_permissions_of`. It only goes red where the request read the holder's rights before
the lock. A path that didn't has nothing to forget, so see the race test red without the call before you rely on it.

**The save starts from the locked row, not from the model the request loaded** (laravel-rust 0.7.0). Symptom: a rename
puts back an address its owner moved a moment ago, switches an account on again that somebody just switched off, or
the audit log says the renamer did it. Cause: `hold` read the row anew, but the values and the model are from before the
lock, and `update!` compares with the model in memory. Rule: make the locked row the model, and take from the request
only what the caller changed, as `Option`s decided against the row the caller saw; `None` is the held value:

```rust
let new_name = changes.name.filter(|name| *name != user.name); // against the row read before the lock
let new_active = changes.is_active.filter(|active| *active != user.is_active);

let held = hold_to_change(me, user).await?;
*user = held; // the whole row: `update!` and the audit log compare with it
let name = new_name.unwrap_or_else(|| user.name.clone());
let is_active = new_active.unwrap_or(user.is_active);
update!(user { name, is_active }).await?;
```
- Taking over only the field under discussion (`user.is_active = held.is_active`) leaves the next one open.
- "What the caller saw" is the form when it opened, not the start of the request. The server can't know that, so the
  form sends only what changed (`laravel-rust-inertia` §3.3, §3.7).
- Test: let the other side change **every** column of the form while the request waits for the lock, then assert the
  row, the answer and the audit entry's fields and actor. Counter-proofs: without `*user = held`, and one `Option`
  replaced by the value from before the lock. That race covers only the time from request to lock; the time the form
  stood open needs a browser test that changes the row after the form has opened.

**A late answer needs more than a lock.** Symptom: a webhook's `410 Gone` clears an address someone changed while the
event was on its way. Cause: `FOR UPDATE` orders only changes that overlap; an answer that comes after the save reads
the new address and clears that. Rule: the job carries what its answer refers to (the address, never the secret), and
under the lock the row changes only while it still holds that value; keep accepting jobs already queued without it.
Test both: the save still holding the row, and the save long finished; counter-prove without the lock and without the
comparison (laravel-rust 0.7.0).

**Switches in `laravel::feature` have no row to lock before the first one is stored, and are memoized too.** Two changes
at once then both log the same "before". Write a flag that means nothing first: its row is the lock everybody waits for,
and only then read the switches, for the first time in this request:

```rust
feature::activate(changing).await?;    // the row lock: every change writes this flag first
let before = Self::current().await?;   // not read earlier in the request, or the memo answers
```
Measured with two changes at once, 60 rounds: logs with a wrong "before" 59 → 0 on Postgres and MySQL, 10 → 0 on MariaDB
(laravel-rust-mcp-access 0.16). While an old and a new release run side by side they don't share this lock.

**A clean-up wrapped in a transaction takes part in the lock order.** Symptom: `prune` ends a grant and its tokens in
one transaction, so that a crash leaves no half; afterwards deleting people whose expired grants are being pruned fails
more often on MariaDB (`1020`): with three attempts 25 of 432 deletions instead of 2, without a retry 212 of 288 instead
of 107. MySQL and Postgres stayed at 0 with the retries. Cause: what used to be several short statements now holds its
locks until the commit, against a deletion that reaches the same rows another way. Rule:
- Take the locks in the order of the other writers, with the same hold function, or clean up in smaller chunks. Wrapping
  `delete` and then `revoke` as they stand turns the order round. (Neither was measured yet for the case above.)
- Compare old and new on the **same** database, on all four drivers, with the rows really contested (delete exactly the
  owners being pruned), with and without the retry, and give the numbers. "No deadlock on Postgres" says nothing about
  MariaDB.
- A clean-up that got safer may still be the right trade: there the old one failed itself on Postgres. Say what got
  worse, and by how much.
- **A single statement deadlocks too** on MySQL and MariaDB: an `UPDATE` or `DELETE` by primary key locks the row, then
  its secondary index entries; a clean-up that deletes by an indexed column takes them the other way round. Symptom:
  rare `500`s under load. `transaction_with_attempts` covers only what runs inside it, so give **every** write path the
  same retry, inserts and deletes included, and retry only on `ErrorKind::Deadlock` (a session driver whose saves
  already retried still failed 9 of 438 on MariaDB in the statement that only renews; with every path 0 of 140 400).

**Get-or-create inside a transaction you don't own: lock one row that is always there** (checked on 0.3.0, Postgres
17, MySQL 8.4, MariaDB 11.8, SQLite). Symptom: opening "the" conversation of a pair or "the" channel of a project
fails as a `500` when two do it at once, but only on MySQL/MariaDB, and only when called from an outer transaction such
as an MCP tool's: `Duplicate entry … for key '…_unique'` (MySQL), `1020 Record has changed since last read` (MariaDB)
or `1213 Deadlock` at the `insert ignore`. Three causes add up:
- Inside an open transaction the framework doesn't retry: `transaction_with_attempts` runs once (`attempts.min(1)`),
  so the net the core function relies on is gone.
- Whatever the app reads before the lock (a permission check, `may()`) fixes the REPEATABLE READ snapshot. The later
  "is it there yet?" read is stale and the insert hits the unique index. A test app whose permission check reads no
  database never shows this: let the test app read its rights from a table.
- Locking a key that isn't there yet locks only the index gap. Gap locks don't conflict, so openings of **different**
  but neighbouring keys deadlock at the insert (measured: 36 of 50 parallel openings of different channels in the
  core, 49 of 50 through MCP).

Rule: every get-or-create locks one fixed row first (a table such as `chat_locks` with a row `opening`, inserted by
the migration), then the existing row if there is one, then reads. Take that lock before the app's callbacks in the
outer transaction. Measured, 50 parallel openings: 0 failures on all four databases. Spreading the lock over 16 rows
by hash brings the gap deadlocks back (40-47 of 50), so it has to be one row. Its price is that openings run one
after another: p99 0.9-1.5 s for 50 at once through MCP (0.3-0.6 s through the core's own short transaction). Every
callback that runs under the lock adds to everyone's wait: +50 ms in `may()` gives p99 3.3-4.1 s, +1.1 s ends in the
framework's 30 s request timeout (`503`). Keep callbacks under such a lock fast, and say so in their docs. Don't
create the row lazily (`insert ignore` + `for update` deadlocks itself on MySQL, S then X); a missing row is an
error that names the migration.

**On SQLite a change that reads first and writes later fails at once when another change writes** (checked on 0.3.0).
SQLite has no row locks, so `lock_for_update` leaves its clause out there, and a transaction begins deferred: its read
takes a shared lock, its first write must upgrade it, and while another connection holds the write lock that upgrade
would deadlock, so SQLite answers `SQLITE_BUSY` without waiting for the busy timeout. Symptom: "the SQLite database is
locked by another connection's write, and the busy timeout passed" or "another connection wrote to the SQLite database
after this transaction read it" as a `500`, also for changes of **different** rows (measured: 81 of 160 parallel
changes of neighbouring contacts; the loser of two changes on one version got `500` instead of `409`). Retries alone
are not enough, as the framework retries at once (in a repeated run 1 of 160 still failed after five attempts). On SQLite, take the
database's write lock first with a write that changes nothing, then read; the write waits for the busy timeout:

```rust
// SQLite has no row locks and ignores `for update`: a write that changes nothing takes the database's lock first.
if db::default_connection()?.driver() == Driver::Sqlite {
    db::table("contacts").filter(col("id").eq(id)).update(values! { version: col("version") }).await?;
}
let contact = Contact::query().lock_for_update().find_or_fail(id).await?;
```

Keep `transaction_with_attempts` around it as the net for deadlocks on the other databases. Test the order with
`db::listen` per driver (SQLite: an `update` of the table first, then the `select`), and prove the waiting with an app
on its own connections against a real SQLite file (`laravel-rust-testing` §6): 0 of 800 failed afterwards.

**One row locked against a foreign key — and the row that is gone after the wait.** Locking a parent row
`FOR UPDATE` makes every insert that references it wait: the foreign-key check takes `FOR KEY SHARE` on the parent,
which conflicts with `FOR UPDATE` but not with `FOR SHARE` (a `FOR SHARE` lock lets the insert through). That is how a
change to a role waits for someone being given it at the same moment (laravel-rust-permissions 0.2.1). Two traps:
- The locked row may be deleted while you wait. After the wait the select returns no row; code that ignores the
  result goes on with a deleted record — a later insert fails on its foreign key (500), a second delete "succeeds"
  without deleting anything. Check it:

  ```rust
  db::table("roles")
      .filter(col("id").eq(role.id))
      .lock_for_update()
      .pluck::<i64>("id")
      .await?
      .first()
      .or_abort(404)?; // deleted while this change waited for the lock
  ```
- The lock turns a rare race into a sure one: without it, the loser only failed when it hit the gap; with it, it
  always waits behind the delete and then hits it. Load-test with deletes in the mix (measured: 2 % of changes ended
  in 500 without the lock, 5 % with it, 0 after the check).

**`FOR SHARE` that reads only indexed columns locks only the index entry** (InnoDB, MySQL 8.4; checked on
laravel-rust 0.4.0). A check "is the role still what I checked?" as `select id … for share`, answered from a
secondary index, locks that index entry and not the row: a change of the row's other columns goes through while the
check holds. Read a column outside every index under the lock (`is_system`), or take `FOR UPDATE`. Test it with a
race on its own connections, after `ANALYZE TABLE` in the test's own database, and don't rely on the optimizer's
choice: in the measurement only MySQL went red, MariaDB stayed green only because its optimizer read the row.

**MySQL and MariaDB lock the way to a row, not only the row** (laravel-rust 0.5, MySQL 8.4, MariaDB 11.8). Symptom:
disconnecting a client while another request exchanges its code answers `500` with `1213`, though both sides lock "the
same rows" (17 of 120 pairs). Cause: `FOR UPDATE` over a secondary index (all tokens of a holder) locks the index entry
first and then the primary key; a delete or update by key takes the key first and the index entry after it. Each side
holds one half of the same row. Rows a filter reads and throws away are locked too. **Rule:** every path locks the same
rows the same way. Read the keys without a lock before the transaction, then lock by primary key in the package's one
order, and check the locked rows again:

```rust
let ids: Vec<i64> = Token::query().filter(Token::grant_id.eq(grant.id)).order_by(Token::id).pluck(Token::id).await?;
// in the transaction, on every path:
let held = Token::query().filter(Token::id.is_in(&ids)).order_by(Token::id).lock_for_update().get().await?;
```

One helper per table (`hold_all(ids)`) that all writers call keeps it that way. Where a parent is deleted and its
children go by `cascade_on_delete`, lock first the children another path locks first. What stays is a missing row:
a lock on a key that isn't there locks a gap, at the end of the table when the newest row is gone, right where others
insert. No order helps there, only running the transaction again (`transaction_with_attempts`). Counter-proof: one path
back to the lock over the index, and the race test (`laravel-rust-testing` §6) goes red on MySQL.

**A function that runs its transaction again says so in its docs.** Listeners with `at_dispatch` run once per attempt:
what they write to the database rolls back with the failed attempt, a mail sent at once or an HTTP call doesn't. The
caller doesn't see that, so the doc comment of every public function around `transaction_with_attempts` names it.
Counter-proof in a test: abort the first attempt and count the listener's calls (2) and its rows (1).

**A single statement outside a transaction may run twice** (laravel-rust 0.5, `database.md`). When the connection drops,
the framework reconnects and runs the statement once more, writes included; inside `db::transaction` it never does. If
only the answer was lost, `count + 1` counts twice, an insert stands there twice, and "did this call delete the row?"
answers no for the call that did. Put counters, log entries and every write whose row count decides something into a
transaction, even when it is one statement; a unique index covers the rest. Test: `laravel-rust-testing` §6, a proxy
that swallows the answer.

**An insert that names a parent locks the parent.** A log entry with a foreign key to `users` takes a shared lock on
that user's row. In a transaction that also writes a counter row, insert the entry first, so that the order stays
`users`, then the package's own rows, as on every other path.

**An app's hook that records a change runs inside the change's transaction**, under its lock, and only when something
changed. Let `revoke` and `remove` return `bool`, "was it this call?": of two at once only one writes the log entry.
And hand the reason for a refusal out of the transaction as its result. Reading it again afterwards decides on a state
that may be another one by now: a wrong try ended the access the right one had just been given.

To see the other order live (the locker first), stop the locking transaction right after its lock from psql:
`begin; lock table <the table it writes next> in exclusive mode; select pg_sleep(3); commit;`. `EXCLUSIVE` lets its
plain selects pass and blocks its first write, so its row lock is held while the other side tries.

**Locking two rows doesn't lock their children: decide on the children as they are when you write** (checked on
0.3.0, Postgres 18, MySQL 8.4). Symptom: `duplicate key value violates unique constraint` (MySQL `Duplicate entry`), a
`500`, when two merges run at once: two people, and at the same time two organizations they belong to, with a link
table under `UNIQUE (person_id, organization_id)`. Cause: each merge locked only its own two parent rows and decided
which link rows were duplicates from the relations it had eager-loaded with them. The other merge moved those link
rows in between, so `UPDATE … SET person_id = <into> WHERE person_id = <from>` produced a pair that already existed.
Retrying on the unique error doesn't help, the same plan meets the same rows. Rule: inside the transaction, read the
child rows the write depends on again, with `lock_for_update()` and a fixed `order_by(id)`; decide duplicates from that
read, and update by the ids you read (`filter(col("id").is_in(&ids))`), not by the parent key. The other writer locks
the same rows in the same order and waits. Test it deterministically with a listener of an at-dispatch event that runs
the other side's change inside the transaction after the first read, and prove the lock with two tasks against a real
Postgres and MySQL: without `lock_for_update` the failures came back in 60 of 60 and 55 of 60 rounds.

**A state that belongs to a key is not guarded by locking some other row** (checked on laravel-rust 0.3.0, Postgres 18,
MySQL 8.4, MariaDB 11.8, SQLite). Symptom: blocking one email address "by hand" through two contacts that both list it,
at the same moment, answers success twice, with two audit entries for one stored row (Postgres 39 of 40 rounds, MySQL
40 of 40), and MariaDB answers `500` (40 of 40). Unblocking twice "succeeds" twice the same way. Cause: each request
locked its own contact, then asked "is the address blocked?" and wrote (upsert or delete). The block belongs to the
address, not to the contact, so the two locks never met and both reads saw the old state. Rule: let the key's own row
decide, at once, before anything else in the transaction:
- Create: `insert_or_ignore` the key's row first and look at the rows it inserted: `0` means "exists already", a field
  error, not a second success. A later refusal (say the address isn't the contact's) rolls the insert back.
- Remove: read the key's row with `lock_for_update()` first, then delete it. `None` means "not there".
- Take the key's row before the parent row on every path, so creating and removing lock in the same order. On SQLite
  take the write lock first, as above.
Answer and event carry what was stored, not what the request asked for. Prove it with two contacts sharing the key and
both changes at once, on all four databases: a test that runs the two on one connection stays green without the fix.

### 3.3a Deleting many of one owner's models at once

A function that deletes all models of one owner (every client of a holder) reads them once, under the same lock order
as the single delete (the owned rows first, as the other writers take them), and deletes by key in one transaction;
it dispatches the package's own event for each, as the single `remove` does. A query `delete` skips the framework's
`Deleted<Model>` (laravel-rust 0.4.0 docs, models.md), so say in the docs which event listeners get, and keep the
one-by-one function. Budget test: one and many owned rows cost the same; a positive control looping over the single
delete shows the counter sees the difference. (laravel-rust-oauth 0.9.0 `Client::remove_acting_for_holder`.)

### 3.4 Unique check + unique index

Validate uniqueness in the action **and** keep the unique index. Under concurrency the index wins and the loser gets a
database error — map it to the field error instead of a 500.

### 3.5 Migrations

Forward only; never edit a migration that ran anywhere shared — add a new one with a current timestamp. That holds
for a clean-up too: a shipped migration isn't rebuilt because it is long or reads badly. Put every
index the new queries need into the same migration. `foreign_id(..).constrained()` / `.references(..)` adds the
foreign key but **no index** (0.3.0): Postgres and SQLite then read the whole child table for every filter on that
column and for every `ON DELETE CASCADE` check when a parent is deleted (only MySQL/MariaDB index a foreign key on their
own). Add `table.index("parent_id")` unless a unique or composite index already starts with the column, and keep it
in a test with `schema().has_index(table, columns)`. `truncate` refuses filtered queries since 0.1.5.
Since 0.2 the migrations are declared once at module level — `laravel::db::migrations!(fn migrations =
"database/migrations");` — and registered with `.with_migrations(migrations())`. A migration that changes schema
the framework builds itself (`queue::tables!`, sessions, cache) must check what is there (`has_index`,
`has_column`): a fresh database may already have the newer shape.

**Moving data out of an old table** (a package replacing its own tokens with another package's, 0.1 → 0.2):
- One `INSERT … SELECT` per database (`tx.driver()` picks the SQL; wrap `format!`-built SQL in `AssertSqlSafe` and
  build it only from the file's own constants). Rows that can't move (an id already taken) are counted and logged
  with `tracing::warn!(left_behind, "…")`; so is every silent change of meaning ("never expired" → 365 days) — the
  operator learns it from the log, not from users. Log through `tx.after_commit(move || async move {
  tracing::warn!(…); Ok(()) })`, not directly: a migration that fails later rolls back, and a warning written
  before that reports a change that never happened. Test it: a run that fails at its end
  (`db::transaction(async |tx| { migrate(tx).await?; Err::<(), _>(laravel::abort(500)) })`) logs nothing.
- Say per database what holds: Postgres rolls DDL back with the transaction, MySQL commits every change of a table at
  once, so a failed upgrade there stays half done; sequence fixes written only for Postgres don't hold elsewhere.
  Write it under the package's limitations instead of promising it for all.
- A later migration that drops the old columns guards on **the copy having run**, not on "every old row has its
  copy": the new table lives on in between, and its owner may delete rows there (a second factor switched off, an
  admin reset), so a missing copy then means "removed since", and a data-based guard stops exactly the deploy that
  should drop those leftovers. Ask the `migrations` table instead (checked on 0.3.0, which records each migration in
  the transaction that ran it): `db::query!(tx, "SELECT COUNT(*) FROM migrations WHERE migration = {THE_COPY}")` with
  the copying file's name without `.rs`; a misspelled name already fails the test database's own migrate. Test: copy,
  delete a row in the new table, drop — it goes through and the deleted row doesn't come back.
- Mark what moved when the new home treats it specially (here `issued_without_checksum = true`), so the special
  case covers those rows only and not every new row that looks alike.
- After explicit ids, set the Postgres sequence beyond the highest id the **old** sequence ever gave, deleted rows
  included (`pg_sequence_last_value(pg_get_serial_sequence('old', 'id')::regclass)`), or a new row takes the id of
  a revoked old one.
- Test it with real old data: reach the old migrations from the test with `#[path = "../database/migrations/…"] mod
  …;`, drop the new tables, rerun the old ones, insert rows exactly as the old version wrote them (hash scheme, ids
  from the sequence, a revoked one deleted as it did), migrate, then assert that each row does exactly what it did
  before — not more, not less — and counter-check by breaking the marking: the test must go red. Warnings are
  captured with a small `tracing::Subscriber` under `tracing::subscriber::set_default` (the test runtime is
  current-thread).

#### 3.5.1 Renaming a table, and rewriting stored names (checked on 0.3.0, Postgres 17)

**Symptom:** a migration that renames a table and then its primary key fails with
`constraint "old_pkey" … does not exist`; after a rename that went through, `\d new` still shows `old_id_seq` and the
old index names.
**Cause:** `tx.schema().rename("old", "new")` on Postgres renames the table **and** its `old_pkey` constraint, but not
the id sequence and not the other indexes.
**Rule:**
- Don't rename the primary key yourself. Rename each index in an `alter` (`table.rename_index("old_name_unique",
  "new_name_unique")`), and the sequence on Postgres only:
  `if tx.driver() == Driver::Postgres { tx.query("ALTER SEQUENCE old_id_seq RENAME TO new_id_seq").statement().await?; }`.
- A foreign key of another table keeps working across the rename, but keeps its old name; drop it by its old name
  (`drop_foreign("projects_old_id_foreign")`, `drop_index(..)`), rename the column, and add it again.
- `tx.query` takes only a string the compiler can trust (`SqlSafeStr`, a literal): a `format!` doesn't compile.
  Keep per-table SQL as `const` literals and loop over them. `db::query!(tx, "… {value}")` binds values instead, and
  a literal brace inside an SQL string (a JSON literal `'{"a":1}'`) is taken for a placeholder: bind the JSON text
  as a variable. To rewrite a jsonb array of names (token abilities, OAuth scopes), read it into a newtype with
  `#[derive(Serialize, Deserialize, db::Json)] struct Names(Vec<String>)` inside a `#[derive(db::FromRow)]` row,
  change it in Rust, and write it back with `UPDATE … SET abilities = {row.names} WHERE id = {row.id}`.
- A migration that can't decide something on its own (a new required parent for existing rows) refuses with
  `laravel::Error::msg(..)` before changing anything, and its message names a way out that really goes through. Test
  that way, not only the refusal: build the old schema with the old migration (`#[path]`), insert a row as the old
  version wrote it, see the refusal, follow the message step by step, migrate again, and assert the result.
- Logs (audit entries) written before the rename keep the old names: they are history. Map old to new where they are
  shown, not in the stored rows.

### 3.6 An enum column fails the whole model on a value it doesn't know

**Symptom:** after a variant is removed or renamed, loading the model fails ("unknown variant `warehouse`, expected
`manager` or `crm`"); for `User` that is a 500 at sign-in for everyone with the old value.
**Cause:** `#[derive(Enum)]` decodes the text through serde (`db::__decode_enum`); `Option<T>` only maps SQL NULL to
`None`, not an unknown string.
**Rule:** an enum column is right when every stored value stays valid (or each removal ships a data migration). For a
set that can shrink and where "unknown" has a harmless meaning (the module used last), keep the column as text and
read it through a lenient accessor, as for a locale:

```rust
pub last_module: Option<String>,

/// The module the user worked in last, unless no module carries that name any more.
pub fn last_used_module(&self) -> Option<ModuleName> {
    self.last_module.as_deref().and_then(ModuleName::named)
}
```

The text column doesn't change what input needs: a `#[laravel::input]` field of an enum type (the module in
`modules_switch`) still needs `#[derive(Enum)]` on the enum — that is what makes it validatable.

**A new variant makes a rollback unsafe.** Symptom: after rolling back to the previous release, pages answer 500 with
`error occurred while decoding column …: unknown variant`. Cause: the migration is additive and the old binary starts
fine, but rows the new release wrote hold a value the old enum can't decode. Rule: ship the variant so the old release
can read it (or falls back) one release before the first write, or write down that the rollback ends with the first
such row. Rehearse it: the old binary on the migrated database with one row of the new kind (laravel-rust 0.5.0).

### 3.7 `is_in` binds one parameter per value — Postgres stops at 65 535

**Symptom:** a query with `Column::is_in(ids)` (or `col(..).is_in`) over a very long list fails with
`encountered unexpected or invalid data: PgConnection::run(): too many arguments for query: 65536`.
**Cause:** the query builder compiles `is_in` to `in ($2, $3, …)`, one placeholder per value; Postgres (and sqlx) take
at most 65 535 bound values per statement (SQLite 32 766: `too many SQL variables`; Postgres may already refuse a
very long list with `value too large to transmit`), and the query's other conditions count too. An empty list compiles to
`0 = 1`, and `db::any([])` matches no rows, so an empty list never means "all".
**Behavior:** it fails closed: the error comes before the statement runs, so a `delete` removes nothing, not part of
the rows; no panic. Duplicate values count against the limit.
**Rule:** a public function that passes a caller's list of any length into `is_in` names the limit in its `# Errors`
(or works in chunks, and then no longer promises "one query"); remove duplicates before binding. Lists the size of a
page are far below it.

### 3.8 A time from the caller can be finer than the column

A time handed in by a caller can be finer than the column keeps. Cut it to the connection's `time_precision` before
you write and return it, or the broadcast and the answer differ from what a later read gives (laravel-rust 0.5.0).

### 3.9 One unreadable `Encrypted` column fails the whole list

Loading a model decrypts its `Encrypted` columns, and a value no key reads (after a key change, a damaged row) fails
the whole query: a job or page that lists many rows stops for all of them. Where a list doesn't need the secret, read
only its columns, `db::table("providers").select((Provider::id, Provider::webhook_url))` or `pluck`
(models have no `select` in 0.7.0), and load the model where one row is handled. Look at every new `.get()` of such a
model. Test: make one row unreadable by SQL, the others must still work; green CI can't show it, every secret there is
readable (laravel-rust 0.7.0).

## 4. Input

- `#[laravel::input]` / `Validate` rejects `#[serde(flatten)]` (validation-macros, names.rs) — declare fields
  directly, or use a newtype.
- `#[transform(lowercase)]` and friends run only through `Valid<T>`, `ValidRequest`, `request.parse()`, `json()`,
  `Query<T>` — not through `serde_json::from_value` + `validate()` (e.g. in an MCP tool). Normalize in the action.
- Deserialize a settings struct directly instead of copying it field by field into an input struct.
- Framework convenience rules next to an app's own guarded check are a bypass (`current_password`, security §3.1).
- Every free-text field carries the printable-text rule (`laravel-rust-security` §4.6), not only those beside a
  format rule (§4.2): a name, a label, a note.

### 4.1 In a change, a left-out field means unchanged — never `serde(default)` on a bool

**Symptom:** a JSON or MCP caller that only renames an account switches it off, or strips its roles.
**Cause** (found in a review and its re-check, 05.12.2026): `#[serde(default)] is_active: bool` turns a
missing field silently into `false`; a handler that reads a
missing `roles` as "none" does the same to lists. It was written so because an HTML form sends nothing for an
unticked box or an empty checkbox list — the browser's quirk leaked into the API every other caller uses.
**Rule:** in an update input, every field that may be left out is `Option<T>` (or `Sometimes<T>` when `null` must
mean "clear") with a doc line "Left out, it stays as it is"; the action resolves it with
`changes.is_active.unwrap_or(user.is_active)` and runs its checks ("can't deactivate yourself") on that effective
value. Don't reinterpret `None` in the handler — then "left out" means two things on one endpoint. Make the form say
what was unticked or emptied instead (`false`, `[]`), and on a change nothing the person left alone
(`laravel-rust-inertia` §3.3). Logs record the effective value after the save, not the
`None` of the request. Test every way (form, JSON, MCP): left out stays, `false`/`[]` changes, a wrong type is 422.
In create inputs a default is fine when it is the safe one; say so in the doc line.

### 4.2 A format rule may accept more shapes than the column holds (checked on 0.3.0)

**Symptom:** saving a color `#aabbccdd` answers 500 (an MCP tool: "Something went wrong."); `#abc` is stored,
although the model and the tool's schema promise `#rrggbb`.
**Cause:** the built-in `hex_color` rule accepts `#` plus 3, 4, 6 or 8 hex digits, and ignores one trailing `\n`
(as Laravel's does). A `string("color").length(7)` column then refuses the longest form with a database error, and
the shorter ones pass the check but break the contract readers rely on.
**Rule:** before using a built-in format rule, read what it accepts (`validation/text.rs` in laravel-rust-http) and
match it to the column and to what the rest of the app promises. When the contract is narrower, say it exactly —
`#[validate(required, regex(r"^#[0-9a-fA-F]{6}$"))]` or a rule of your own — and size the column for every form you
accept. Test the longest and the shortest form the built-in rule would take, through every caller (form and MCP):
both answer as invalid input, none as 500.

A rule of your own that lets "anything else" through as text (a VAT number outside the countries it knows) still needs
the printable-text rule next to it: a NUL byte reaches Postgres as a 500, a bidi override is stored. Put both on the
field, and test a NUL and a bidi character through every caller.

### 4.3 An unknown enum value in a body fails before your rules run (checked on 0.3.0)

**Symptom:** a body field typed as an enum (`kind: ContactKind`) answers a value it doesn't know with the framework's
generic message, while the same value in a query string, parsed by your own code, answers with yours: two texts for
one mistake.
**Cause:** the unknown variant fails while the body is deserialized, before the rules with their messages run.
**Rule:** where the wording matters, replace the field's error after `request.parse()`: take the `InvalidInput`,
rebuild it with your message under that field and the others unchanged. Test the body and the query with the same
wrong value and assert the same message.

### 4.4 A time from input plus a span can leave jiff's range and panic (checked on 0.4.0)

**Symptom:** a meeting planned for the year 9999 is accepted and stored. The scheduled sweep then panics on that row
on every run, while it computes "start + 24 hours".
**Cause:** `plus`/`minus` on a `Timestamp` or a date panic when the result leaves the years -9999 to 9999 (the
framework's docs say so and point to `checked_add` for user input). A date rule that checks the format lets such a
year through, and the overflow happens later, far from the request, in a job or a scheduled task.
**Rule:** bound every time from input where it is validated, to the range the product means (e.g. at most 12 months
ahead), with a message at the field. Where stored rows may predate the bound, cap the value before computing with it
(`min(starts_at, created_at + 12 months)`), or use `checked_add` and treat the error as "out of range". Test the year
9999 through every caller (form and MCP): invalid input, no 500, and the scheduled task still runs.

## 5. Feature flags, modules, settings

- **Cargo features decide what a build contains; feature flags decide what is on.** A Cargo feature is right for a
  part whose absence saves something: a dependency with its own license (passkeys bring MPL-2.0 crates), binary
  size, a driver (`redis`, `sqs`), a package's `ui` or `typescript`. Every feature then needs CI that builds without
  it (`--no-default-features`) and with each one alone, and code behind `#[cfg(feature = "…")]`. What an
  installation switches on or off (a module, a package) is a flag in the `features` table, set by an admin page,
  console or MCP: one build for everyone, all migrations always run, switching is instant. An app may decide to have
  no build features at all and switch everything by flag.
- **A module's identity is an enum, its switch a typed flag.** Not `name: &str` plus
  `feature::find(&format!("module.{name}")).or_abort(500)` — a typo there is a 500 at runtime. Give each module its
  own `#[flag(name = "module.crm")]` (keep the stored name when refactoring, no migration needed) and reach it through
  an exhaustive `match` on `enum ModuleName`; a module without a switch then doesn't compile. Take the enum straight
  from the URL with `Params<ModuleName>`: an unknown name is a 404 before the handler runs. Implement
  `laravel::url::RouteParam` for it so `route!(update, module.name)` works, and keep a test that its `as_str` matches
  the serde name. `feature::find`/`AnyFlag` stays for names that really arrive as text (an admin form over arbitrary
  flags).
- One app-wide flag per package or module, nothing else (no `.env` switch next to it) — see `laravel-rust-packages`.
- `RequireFeature` answers **400**; a switched-off module should look like it doesn't exist → guard with your own
  check that aborts 404.
- A flag without a stored value gets its default resolved and **stored** on first check; `feature::all()` does this
  for every registered flag at once, so never call it on guest requests (`laravel-rust-performance` §2.1). Decide
  defaults deliberately. In tests a flag value is memoized for the whole test (`laravel-rust-testing` §2.2).
- **`feature:purge` without names deletes every stored switch.** Symptom: after a deploy that "cleans up old flags",
  modules an admin had switched on are off, and settings kept as flags are back at their defaults. Cause: the command
  is meant for flags computed by a rule; it removes the stored values, and the next check stores the default. Rule: a
  deploy runs only `feature:purge --except-defined`, which removes flags the code no longer defines. Test with a switch
  turned away from its default and a row of a flag that no longer exists: afterwards the first is unchanged, the second
  gone; counter-proof with plain `feature:purge`. A flag of a part this build leaves out isn't defined and goes too
  (laravel-rust 0.7.0).

## 6. Mail, jobs and timeouts

### 6.1 Texts outside a request have no translator — and plurals follow CLDR

**Since laravel-rust-localization 0.9 the framework translates** (`laravel::lang`, laravel-rust 0.5), and the package
only decides into which language. `Scope`, `Translator`, `trans` and `current_locale` are gone. Where this skill still
shows them, the rule holds and the call is another:

| Up to 0.8 | From 0.9 |
|---|---|
| `trans("app.title")`, `trans_with(..)` | `lang::get!("app.title")`, `lang::get!("app.hello", name = name)` |
| `trans_choice("app.roles", n, ())` | `lang::choice!(n, "app.roles", "app.roles", count = number(n))` |
| `scope.with_locale(locale).run(next.run(request))` | `switch_to_locale_of(&user).await?`, then `next.run(request)` |
| `current_locale()`, `Scope::current()` | `laravel_rust_localization::locale()`, or `lang::locale()` |
| an own scope in a job or command | nothing: `lang::get!` works there; for a recipient `in_locale_of(&user, ..)` |

`laravel::task::spawn` keeps the language, and a job runs in the one it was dispatched in. Two traps remain:
- **A fresh context has no language.** The framework's context holds it. A package that runs work in a
  context of its own (for a tenant's database, so that memoized flags don't leak) loses it, and the texts come in
  `APP_LOCALE`: a German page showed English module names. Hand it on: read the locale before, set it on the fresh
  context. Test with a request in a language other than `APP_LOCALE`; without the hand-over the test is red.
- **One request has one language.** Tasks started with `spawn` that each call `in_locale_of` mix their languages up.
  Use `join!`, or one job per recipient.

**A text named in one place and shown in another gets a type of its own.** Menu entries, toasts and module titles are
declared in Rust and translated later, on the page or in the request. As `&'static str` any string fits, and only a
test that reads the source with a regex finds a text without a translation. Let a macro be the only way to make one:

```rust
pub struct Text(&'static str);

macro_rules! text {
    ($english:literal) => {{
        const TEXT: $crate::text::Text = $crate::text::Text::spelled($english);
        TEXT
    }};
}

NavItem::new(text!("Users"), route!(users::index)?, NavIcon::Users)
```
`spelled` is a `const fn` that asserts the text is no key such as `app.profile.title`. Name the constant: `cargo check`
doesn't evaluate a `const { … }` block, so the mistake would only show in the build. Counter-proof: a plain `"Users"`
(E0308) and `text!("app.profile.title")` (E0080) must both fail `cargo check` (laravel-rust 0.5).

Our packages take the same type from `laravel_rust_support::{Text, text}` (0.2.1) for every label a person reads:
permissions, MCP areas, tenant settings.
- Keep the `Text` and translate where it is shown: `lang::get!(label.english())`, while a request (or a command, a
  job) runs, never ahead into a `static` or `OnceLock`, which would also keep one language for everyone. Outside the
  application `lang::get!` panics: a constructor that translates says so under `# Panics`.
- In page props the field stays a `Text`, `#[cfg_attr(feature = "typescript", ts(type = "string"))]`: the JSON is the
  same, and the page translates it. Turning it into `&'static str` with `.english()` saves a major now and costs one
  later.
- Match and log by the stable name, never by the label; then a label that changes needs nothing in old log entries.

The type proves the form, not the translation: test the declared labels, not the spelled ones (testing §1). A scan
for `text!(` in the app's source misses the labels a package declares (`laravel_rust_mcp_access::WRITE`) and those
behind a constant, and a German page then shows English.

Localization comes from our crate `laravel-rust-localization` (started as a copy of `laravel-localization` 0.1.0,
MIT). `laravel_rust_localization::Scope` is task-local and set only by the `DetectLocale` middleware. Console, jobs,
scheduler and MCP get `Scope::current() == None`, and `trans()` returns the key (it can't reach the translator
synchronously: built services resolve only asynchronously). Since 0.1.1 `locale()` outside a request is the app's
`APP_LOCALE`, not always English.

**`laravel::task::background` doesn't carry the scope either** (checked on laravel-rust 0.3.0,
laravel-rust-localization 0.4.0). The work it starts keeps the application context (`url::to`, `resolve`), but `Scope`
is a Tokio task-local of the request's task, and a spawned task starts without it: inside, `locale()` is `APP_LOCALE`
and `trans()` speaks the installation's language, whatever the page spoke. Decide the language in the handler, before
`background`, and move it in as a value (a `Locale`), never as the raw `Accept-Language` header. The request's language
is the one its scope holds (the app's choice, such as a language switch); only without a scope, as in a package's
route outside the app's `DetectLocale`, fall back to the browser's header, negotiated against the offered languages:

```rust
let asked = laravel_rust_localization::current_locale()
    .or_else(|| request.header("accept-language").and_then(|header| negotiate(header, &offered)))
    .unwrap_or(default);
laravel::task::background(async move { send_sign_in_link(&email, asked).await })?;
```

**Since 0.1.1 the package has Laravel's `HasLocalePreference`:** implement `PrefersLocale` on the recipient and wrap
the work in `in_locale_of(&user, async { … })`; the preference is matched like `Accept-Language` (`de-AT` finds `de`),
else the default. Use it instead of a hand-rolled helper like this (an app's own `in_language_of`):

```rust
pub async fn in_language_of<F: IntoFuture>(user: &User, work: F) -> F::Output {
    let (translator, supported) = match Scope::current() {
        Some(scope) => (scope.translator().clone(), scope.supported().unwrap_or_default().to_vec()),
        None => match (laravel::resolve::<Translator>().await, laravel::resolve::<Detector>().await) {
            (Ok(translator), Ok(detector)) => ((*translator).clone(), detector.supported().to_vec()),
            _ => return work.await,
        },
    };
    let locale = user.mail_language(&supported).unwrap_or_else(|| translator.default_locale().clone());
    Scope::new(translator, locale).with_supported(supported).run(work.into_future()).await
}
```
Mails go out in the **recipient's** language, not the sender's.

**Plural messages (laravel-rust-localization since 0.2.0):** written as an object of CLDR forms plus exact
numbers, `{"=0": "Keine Rollen", "one": ":count Rolle", "other": ":count Rollen"}`, chosen with
`trans_choice(key, count, params)` / `Translator::choice` / `t_choice` in views; `Locale::plural_forms()` names the
forms a language needs. Each language must give exactly its forms, checked at load (error names file, key, language,
form). Not Laravel's pipe syntax: positional, own rule table, wrong for Polish or Arabic. The browser chooses with
`Intl.PluralRules` (the package's `js/choose.ts`); a key-parity test across languages must treat a plural object as
one leaf. ICU4X traps met on the way:
- Keeping an ICU4X object (`PluralRules`) in a service that requests share needs `icu_provider` with feature `sync`,
  or the middleware isn't `Send`/`Sync` (`Rc<Box<[u8]>>` in the error).
- `PluralOperands: FromStr` exists only under `icu_plurals`'s `datagen` feature; parse decimals with
  `fixed_decimal::Decimal::try_from_str` and convert `From<&Decimal>`. Build operands once in the count, not per call.
- Restricting ICU4X data to the app's locales (`ICU4X_DATA_DIR` + `icu4x-datagen`) applies to every ICU crate in the
  binary; with the framework's mix of ICU crates it doesn't build, and the cardinal table for all languages is only
  ~24 KB source (icu_plurals costs ~48 KB stripped in total). Not worth it.
- `Intl.PluralRules` rounds to 3 fraction digits by default (NumberFormat's `maximumFractionDigits: 3`); ICU4X
  reads every digit. So 1.0001 is `one` in the browser and `other` on the server (en), 2.0004 `few` vs `other`
  (pl). Create it as `new Intl.PluralRules(locale, { maximumFractionDigits: 100 })`, and put a number with 4+
  fraction digits into the cases both sides are tested against. Integers, negatives and 1.5-style decimals agree
  without it; numbers from 1e21 up differ anyway (JS writes them with an exponent).

### 6.2 The user's language is a scope, not a cookie — and the browser's language is no choice

Store the choice in `users.locale` (NULL = follow the browser). A middleware in the `web` stack before Inertia runs the
rest of the request in the current scope switched to that language, `scope.with_locale(locale).run(next.run(request))`
(laravel-rust-localization 0.5.3 and later); `trans()`, the Inertia `locale` prop and validation messages follow.
`with_locale` keeps the translator, the offered languages and `translations_once`; a fresh `Scope::new(..)` knows
neither, so every page got all translations again. Since 0.6 it matches the language against the offered ones as the
browser's header is matched (`de-AT` gives `de`; one the app doesn't offer leaves the scope as it was), and the package
names the switched language in `Content-Language` itself (the last switch to start wins): don't set the header in the
middleware. Writing the `locale` cookie yourself fails (the web stack encrypts cookies, `DetectLocale` reads them raw),
and a cookie is per device: a browser's own choice goes through the package's `remember_locale`, an account's into
the column.

**Following the browser again removes the package's cookie on the package's path.** A "browser language" entry calls
`laravel_rust_localization::forget_locale()` (0.6): the middleware removes the cookie `remember_locale` set, on `/`.
Removing it by hand with `Redirect::without_cookie("locale")` uses the session's path: under `SESSION_PATH=/manager`
the browser keeps the cookie, because it deletes only on matching name **and** path, and a test with
`assert_cookie_expired("locale")` stays green. Remove a cookie someone else set with the path and domain it was set
with (read them in that package's source), and test under a session path other than `/`, where the two differ: the
removing `Set-Cookie` carries `Path=/` and `Max-Age=0` (laravel-rust 0.3.0, laravel-rust-localization 0.5.3).

**A middleware that writes a cookie on every request overwrites the handler's.** Saving the language or signing out sets
or removes the cookie in the handler, and the middleware, which runs after it, puts the old value back. Let it write on
`GET` and `HEAD` only, or leave the cookie to the handler alone. Test the raw `Set-Cookie` of the `PATCH`.

**Don't write the browser's language into `locale` at registration.** It then counts as the person's own choice: the
pages stop following the browser, and nobody can tell it from a real choice. But mail sent outside a request (a job,
the console, a reminder) has no browser to ask. Laravel's idea for that is `preferredLocale()` on the recipient; here
it is a column of its own:
- `users.mail_locale`, nullable, `#[serde(skip)]`, holding the language the browser asked for at registration and at
  the last sign-in — **only if the app offers it**, else NULL. Read it with the `Detector`: `Detected { locale, source }`
  has `source: None` when nothing the browser asked for is offered and the default was used; store `None` then.
- Mails pick: chosen `locale` > `mail_locale` > the app's default (`User::mail_language(&supported)`; a method named
  like the column clashes with the `#[model]` column constant, so give it another name).
- Sign-in updates it only when it changed (one `UPDATE` on change, none otherwise). Existing accounts keep what they
  have; no backfill.
- Tests: registration with an `en` browser stores `locale` NULL and `mail_locale` `en`, the mail goes out in English;
  choosing `de` later sends German; a browser language the app doesn't offer (`fr`) gives NULL and the default.

**The request's language may choose a mail's language only when the mail is bound to that request's browser**
(checked on laravel-rust 0.3.0, laravel-rust-authentication 0.8.1). For an account without a chosen language it is
tempting to let every mail follow the current request. But a hook such as a package's `mail_locale` covers every mail,
also those someone else sets off: an administrator's reset, or a stranger typing another person's address into
"forgot password", whose browser would then pick the language of the owner's mail. Split it:
- A mail whose link or code works only in the browser that asked for it (a sign-in link bound to that browser) speaks
  to whoever asked: the chosen language, else the request's.
- Every other mail (a reset link, which works in any browser; "this address already has an account"; notices about
  the account) keeps the recipient's language, else the installation's.

In a package this is an additive trait method with a default (a patch in 0.x, a minor after 1.0):
`fn chosen_mail_locale(&self) -> Option<Locale> { Some(self.mail_locale()) }`, where `None` means "chose none". Only
the browser-bound mail reads `chosen_mail_locale().unwrap_or(asked)`. `asked` is the request's language as §6.1 reads
it: the scope's `current_locale()` first, else `laravel_rust_localization::negotiate(header, offered)` on
`Accept-Language` (RFC 4647 lookup with q-values, the header cut at 2048 characters) against exactly the offered
languages, never `starts_with("de")`, which ignores `q=0` and takes `dexter` for German. The mail goes out after the
response, so decide it in the handler (§6.1). The answer stays the same, and as fast, for a known and an unknown
address: measure both. Tests: an account without a language gets the sign-in link in the browser's language and the
reset link in the installation's.

### 6.2a A package's `lang/` holds for the whole app: name fields by label, never bare

**Symptom:** a package adds `"name": "Kürzel"` to its `lang/de.json` to translate the field in its own error message,
and the app's forms, which have a `name` too, now say "Kürzel". **Cause:** texts registered with `app.translations(..)`
are one table for the whole application, and the framework looks a field up by its name in words (`name`, `last name`).
**Rule:** a package gives each field a label of its own and translates that:

```rust
#[validate(required, max_length(63), label = "tenant slug")]
slug: String,
```
```json
{ "tenant slug": "Kürzel" }
```

**Test:** go through the package's required fields, demand a label and its translation for each, and send an empty form
in every language. Counter-proof: take one label out. (laravel-rust 0.5, laravel-rust-multi-tenant 0.6.)

### 6.2b English keys need English as the fallback locale

**Symptom:** with `APP_FALLBACK_LOCALE=de`, a person reading English gets German sentences, on Inertia pages too, and
nothing fails.
**Cause:** with the English text as the key, `lang/en.json` is almost empty by design. A text is looked up in the
current language, then in the fallback, and only then the key itself is taken; the German file answers first.
**Rule:** the fallback is the language of the keys, `en`, which is the default: leave the variable out of `.env`.
laravel-rust-localization 0.10 refuses to start an app that offers English with another fallback, and its message
names the variable; an app that doesn't offer English may still set one. Before deploying 0.10, check the server's
`.env`: a fallback other than `en` there stops every command, `migrate` included. Don't overwrite the value silently
in your own code: the `.env` would then hold a value that does nothing.

**Moving to English keys, field names stay keys.** The validator looks a field up by its name in words (`vat id`), not
by its English label (`VAT ID`). Keep the field name as the key and put the deviating English into `en.json`. Compare
every old key with the new result in every locale by script, and search the tests for checks of absence that still
use the old format (`laravel-rust-testing` §1).

### 6.3 A library "timeout" is rarely a total timeout

The framework ships no SMTP transport; apps add one (e.g. lettre) as a custom driver in `src/support/`. What we learnt:
- lettre's async `timeout` covers only `TcpStream::connect`; greeting, TLS, AUTH and DATA have none. Wrap the whole
  send in your own limit — and prove it with a server that accepts and stays silent.
- An outer `tokio::time::timeout` around a **pooled** connection returns a half-used connection to the pool; the next
  mail reads the late reply and every answer is shifted.
- Without a pool, lettre sends QUIT inside the same future: a hanging QUIT turns an accepted mail into a timeout, and
  the retry sends it twice.
- `spawn_blocking` can't be canceled: the job gives up, the thread keeps sending, the retry sends again. Socket
  timeouts bound each step, not the sum.
- Everything after the point of no return (SMTP "250 queued", commit, payment) must be bounded short and fit inside
  the **worker's** limit (laravel-rust-queue default 60 s), or success is reported as failure and repeated.

**Rule:** for work with a non-idempotent side effect, know what the library does on drop and after success, bound the
part whose failure justifies a retry, and test the server side: does the connection really end?

### 6.4 Mail layout and logs

Copied framework mail views (`resources/views/vendor/…`) must be diffed against each new framework version; the
default layout is English (`lang="en"`, footer) until you translate it. The `log` mailer writes recipients and bodies
into the log (`laravel-rust-security` §6).

### 6.5 A job past its timeout is dropped mid-step: its clean-up never runs

**Symptom:** a job that makes something in steps and removes it again when a step fails ("all of it or none of it")
leaves half of it behind, and the next try says it exists already.
**Cause:** the worker runs `handle` inside `tokio::time::timeout` (laravel-rust-queue `worker.rs`, 60 s unless the job
or `queue:work --timeout` says otherwise). At the limit it drops the future at whatever `.await` it waits on. No error
reaches `handle`, so the `match` that would undo never runs; child processes started with `kill_on_drop` die with it.
A killed process (deploy, OOM, `kill -9`) stops it the same way.
**Rule:**
- Run the steps and their undo in a task of their own (`laravel::task::spawn`, then await the handle). A caller that
  stops waiting no longer stops them halfway.
- Give such a job an explicit limit sized for the slowest real run, `#[job(tries = 1, timeout = 30.minutes())]`.
- A killed process still stops them. Keep the record in a state that says "half made", let a new try say so instead of
  "exists already", and offer a clean-up that removes only what it can prove is its own (an owner check), under the
  run's lock and deciding on what it read after taking it (`laravel-rust-security` §7.5).
- Test both: `laravel::task::timeout(1.seconds(), create(..))` with a slow step, after which the work still ends
  (made or undone); and `kill -9` of a test program mid-step, after which the clean-up removes the rest.

(laravel-rust 0.3.0.)

### 6.6 A delayed job that comes back to a "not yet" must put itself back

**Symptom:** a job dispatched with `.delay(..)` to act at a moment (end a meeting at its time) runs, finds the moment
not reached yet, returns `Ok(())`, and the thing never happens.
**Cause:** `.delay` takes a `Span`; computing it as `at.as_second() - now.as_second()` floors both sides, so with a
sub-second `at` (RFC 3339 input with a fraction, Postgres keeps microseconds) the job runs up to a second early. A
worker whose clock lags the web server does the same. A guard that only returns on "not due" loses the job for good.
**Rule:** round the wait up (`(millis + 999) / 1000` seconds), and when the job still runs early, put it back with the
rest: `async fn handle(self, attempt: &Attempt)` … `attempt.release(rest)` after the transaction. A release uses up one
of `tries`, so keep the rounding exact. Test it with `travel_to` a time with a fraction: the run before `at` is
`assert_released_after(..)`, the run after it acts. (laravel-rust 0.3.0.)

### 6.7 An outside service that keeps running is brought in line by one job, not by each action

**Symptom:** an action tells another service to start something that goes on by itself (a recording, a stream, a
container), and a second action is to stop it. A permission taken back while the start is still on its way leaves it
running: the stop found nothing to stop, and the start succeeded a moment later. A worker that dies between the request
and its answer, or a webhook that never arrives, leaves a row "starting" or "running" for ever.

**Cause:** the transaction and the service's call can't commit together, and each action sees only its own half.

**Rule:** actions write only what is *wanted* and dispatch one job per owner (`SyncRecording::of(id)`), in the same
transaction. The job compares what is wanted with what the service lists as running, and acts on the difference:

1. Read the open rows **before** asking the service for its list: a start in between must not look like one that ended.
2. Stop what nobody wants, then start what is missing. Write the row "starting" under the owner's lock, and call the
   service outside the transaction.
3. **Compare again after starting.** That second look catches what was taken back while the start was on its way.
4. Let the types ask for the permission: `start(track, consent: &Consented)`, where only the query that checked the
   consent can build a `Consented`.
5. Say what ends every open state without a webhook: the service doesn't list it any more → over; no answer within a
   time longer than the client's timeout → failed and asked for again; a last limit after the owner ended.
6. A scheduled sweep dispatches the same job for every owner with open rows. Webhooks only make it faster.
7. **Stopping waits for no other step.** A call that must come before a start (telling people that they are recorded)
   may hold up starting only. Written first in the job with a `?`, its failure kept a withdrawn recording running: stop
   first, go on stopping after one stop failed, then return the errors together (`stopped.and(shown)`).
   The same holds for the database: take the permission back in a transaction of its own before the clean-up that
   follows (leaving, handing over, deleting). In one transaction, a listener with `at_dispatch` that fails in the
   clean-up rolls the withdrawal back as well. And a service that is no longer set up to start still has to stop what
   runs: leave the job early only when no row is open.
8. **A lost answer isn't a refusal.** The service may have done the work, so every request keeps a row and a file name of
   its own; a retry adds a row. Reusing the row of the "failed" request forgets a file that may exist.
9. **Wanted means wanted by the current owner.** Compare each open row with the run it was asked for, not only with the
   permission: otherwise a quick stop and start keeps the old run's work alive under a new one.
10. An unreadable answer or a 404 to the list is an error. Taken for an empty list, it closes what still runs.
11. **A webhook can overtake your own write.** The app calls the service and stores the outcome afterwards; the webhook
    arrives in between and meets the old state, now and then and only against the real service. Test both orders for
    every call a webhook answers, before and after the app's own write, and let both decide by what is wanted, not by
    the stored state.
12. **Time a call from when you asked, not from when it returned.** "Stopped within a second" held in every test and
    failed against a busy service, whose own delay counted. Store the moment before the call and measure to it. **Take
    it back when the request came to nothing:** kept from a failed stop, it made a recording of thirty minutes count as
    "stopped within a second". Clear it when the work is wanted again, and set it anew when the service still runs after
    its time to answer. Test that the request succeeds slowly, that it fails and the work goes on, that it is withdrawn,
    and a second request soon after the first, or clearing the moment is never exercised.

Test the race with a fake whose start takes the permission back before it answers, and remove step 3 once to see that
test fail. Give the fake a switch per call (the notice fails, the answer gets lost after the work began, the list is
missing) and stop in each of these states. Checked on laravel-rust 0.4.0.

## 7. Container types and packages

- `Inject<T>` in a `pub` handler of a package pulls `T` into the public API ("type is more private than the item").
  Keep `T` internal and call `laravel::resolve::<T>().await?` in the handler; the provider always registers an
  instance (an empty default if needed).
- **An access decision the application must make is a required method, not a default.** When another package's
  trait decides it with a default that allows (api-tokens' `may_grant` is `Ok(true)` unless implemented), an
  application that forgets it opens everything, the administration included. Add a required method on your own
  trait, answered with an exhaustive `match` over the enum (`fn may_reach(&self, area: Self::Area, ..)`; mcp-access 0.10
  also passes a `Reach`, `Granting` or `Through(&token)`, so a token can be held to less), and check it in
  addition everywhere the decision falls: issuing, offering and every request. Test with a holder whose default allows
  everything: a token carrying the closed ability still reaches nothing, and counter-check each place.
- **Say what something is with an enum, not with two `Option`s.** Symptom: `request.token()` and `request.agent()` both
  return an `Option`, exactly one of them is `Some`, and every caller writes an arm for "neither" that ends in a runtime
  error nobody can reach. Rule: one method that returns what there is:

  ```rust
  pub enum CalledBy<'a> {
      Token(&'a ApiToken),
      Agent(&'a Agent),
  }

  // in the app
  match request.called_by() {
      CalledBy::Token(token) => token.can(Area::Admin.ability()),
      CalledBy::Agent(_) => false,
  }
  ```
  - Leave out `#[non_exhaustive]` when a new case must make every app decide, as with who may come in: without a
    wildcard arm the compiler asks each `match`. The doc comment says that this is on purpose, and a new variant is a
    breaking release.
  - Give it no method that answers "no" for one of its cases, whatever that case may do. `can()` on an agent looks like
    a check of its rights and is none.
  - Counter-proof: add a variant in a copy; every `match` that decides must stop compiling (mcp-access 0.14).
- **Two packages that keep the same value agree on its length.** Symptom: a write fails with "value too long", only for
  long names and not on SQLite. Cause: one package cuts the text at 256 characters, the other keeps it in a `string()`
  column of 255. Give the column the `length(n)` the text is cut to, and test on every database with `n + 1`
  characters outside ASCII; SQLite doesn't enforce the length and proves nothing.
- A package that needs the app's user type stores a generic fn pointer (`actor::<U>` loading
  `request.user::<U>()`) from a builder like `keep_for_self::<U>()`, so its routes and handlers stay non-generic.
- **An error's headers exist only after the response boundary.** `laravel::Error::into_response()` returns an empty
  response with the error as a `PendingError` extension; the boundary renders body and headers (`Retry-After`,
  `X-RateLimit-*`) later, and the header accessor isn't exported. To answer a `429` in a body of your own (a JSON-RPC
  error, an MCP tool result with the seconds to wait), `error.downcast_ref::<laravel::rate_limit::TooManyAttempts>()`
  and read `retry_after()` (round up to whole seconds, at least 1, as the framework does) and `limit()`, then set the
  headers yourself. A plain `abort(429)` carries no readable wait time: say "try again in a moment", don't invent one.
- **What the framework remembers hangs on the context, not on the connection.** Work for another database inside a
  request (`db::using_connection`, a tenant's work from a central request) read the central value of a feature flag,
  and the other way round: flag memos, `laravel::once`/`once_for` (route model binding included), the cache's memo
  store, permissions' memory of what someone holds (keyed by tables and user id, so equal ids collide) and
  `current_token` all live in the `Context`. Run such work in a fresh context that takes over only the database
  transaction; laravel-rust 0.3 has that only in `laravel_core::context::Internals::fresh()`, which its docs reserve for
  the framework's crates (a public `Context::fresh()` is a wish to the framework). A request that belongs to the tenant
  entirely keeps its own context, or pages with a session answer `500` (laravel-rust 0.3.0, laravel-rust-multi-tenant).
- **A step of a several-step removal checks whether it is still needed**, instead of following the status from before
  the first try. Deleting a tenant: `DROP DATABASE` succeeded, `DROP ROLE` failed; the second try dumped first and
  failed on the missing database, and "dump failed" left the tenant suspended without a database for good. Ask
  `database_exists` before each step, and test "step 2 of 3 failed" (force the dependency with a `GRANT`).

## 8. Console, scheduler, WebSockets

- Keep scheduled callbacks thin (call an action or dispatch a job) so they're testable without `schedule:run`.
- Declare every module in `lib.rs`/`mod.rs`: `#[job]`, `#[command]`, `#[listener]` are discovered only in compiled
  modules; a missing `mod` line silently disables them (`cargo shear` finds such files).
- The built-in WebSocket server (`<app> reverb:start`, checked on laravel-rust-reverb 0.1.5) is documented as "for
  local development", but its core (HMAC-signed API with constant-time compare, connection/message/channel limits,
  back-pressure, graceful SIGTERM) holds for a single server without scaling. Missing is operations: logs only with
  `--debug`, no metrics, unsafe defaults (origins `*`, no rate limit). Set origins, rate limit, max connections and
  sizes explicitly, run under a supervisor bound to 127.0.0.1 with TLS at the proxy, probe `/up` and `connections`.
  Split "dev only" in docs into core vs operations by reading the source before deciding.

- **A broadcast sent inline fails the request after its write committed** (checked on laravel-rust 0.3.0). With the
  `sync` queue connection a broadcast is delivered during the request. When Reverb can't be reached, the request
  answers 500 ("couldn't send the broadcast to Reverb", or "database transaction committed, but …" when it ran in a
  transaction), although the change is stored. A client that retries on 5xx then sends it twice unless the route is
  idempotent (a client key), and a page that writes on a timer, such as a presence heartbeat, turns a Reverb outage
  into an error every cycle without the user doing anything. Queue broadcasts outside local development
  (`QUEUE_CONNECTION` other than `sync`, a worker running), make writes a client may retry idempotent, and let
  periodic requests stay quiet after the first failure.

- **Since laravel-rust 0.4, a debug build can overflow its stack under `schedule:run` and in nested scopes of
  requests** (checked on 0.4.0, 2 MiB runtime worker or test thread). The cause is the framework,
  laravel/rust-framework#1278 (open): each task-local layer of `Context::scope` (and 0.4's new `RunWork`) puts a
  temporary the size of the scoped future on the stack when it polls, so every nested scope pays again. Under the
  scheduler (`Run::handle`, three `task_local` scopes, `catch_unwind`, `Invocation::attempt`) about 1.9 MB are gone
  before a listener or a scheduled command starts; commands were entered with 17–113 KiB left, and a daily prune
  command or a listener on `ScheduledTaskFailed` that writes and mails aborts with "has overflowed its stack". A scope
  nested in a request (a per-tenant connection, a language scope, the test's `app.scope` around the whole test body)
  pays the same: a request that queried in a nested scope needed 2112 KiB on 0.4.0 (1920 on 0.3), with the fix
  proposed in the issue (box the future once in `Context::scope`) 1600; an MCP call 2160 → 1696; scheduled commands
  1984 → 560. A plain route handler without nested scopes stays at ~360 KiB either way. A release build isn't affected.
  - **Until the release with the fix, use the workaround the issue names: `RUST_MIN_STACK` in cargo's `[env]`.** It
    reaches everything cargo starts: tests, `cargo run` (the debug server behind `npm run dev`; tokio sets no stack
    size of its own, so its workers take the value too) and CI jobs whose cargo reads the file (a cargo too old for the
    file's `include`, such as 1.85, doesn't). It never reaches a release, a binary started directly, or systemd. Say
    why it is there and when it goes:

    ```toml
    # .cargo/config.toml
    [env]
    # laravel/rust-framework#1278: in a debug build Context::scope copies the scoped future onto the stack, so
    # schedule:run and nested scopes overflow a 2 MiB thread. Remove with the laravel-rust release that fixes it.
    RUST_MIN_STACK = "8388608"
    ```

    Prove it arrived instead of assuming it: `/proc/<pid>/environ` holds it, and the thread stacks in
    `/proc/<pid>/maps` are 8 MiB plus a 4 KiB guard. `[env]` doesn't override a variable that is already set (no
    `force = true`), so `RUST_MIN_STACK=2097152 cargo test …` is the counter-proof without touching the file: the same
    tests overflow again.
  - **On laravel-rust 0.5 the workaround can go**, after a run with the default stack: the starter's tests pass with
    2 MiB. The margin in debug builds is small (nothing overflowed at 1920 KiB, four test programs did at 1792).
  - **Measure whether it is the framework before reshaping anything.** Prefer the framework fix to reshaping packages.
    Start with a plain app from the official starter and measure the same path (entering a scheduled task, a handler
    with session, auth and Inertia, a query in a transaction); then add your own parts one at a time and measure again.
    Reshape a package only for a part that adds clearly more than the framework's own layers. For reference, on 0.4.0
    the plain starter enters a trivial scheduled task at 1735 KiB (660 on 0.3, 435 with the fix) and a page handler
    at ~356 KiB.
  - **Each middleware layer costs about 31 KiB of debug stack** of framework wrapping alone (an empty middleware, the
    same on 0.3 and 0.4); 24 layers are ~1 MiB before the handler. Don't merge layers to save stack; count them when a
    path is tight.
  - **`Box::pin` at the call site doesn't shrink a big `match` future's own frame.** In a debug build every arm's
    awaited futures sit side by side in the poll frame (one tool dispatcher had a 373 KB frame). `Box::pin(self.on(..))`
    only shrinks the caller; `Box::pin(inner(..)).await` in each arm helped part-way (364 → 229 KB), since `Box::pin(x)`
    still builds `x` in that frame first. Make the future in a small function of its own per arm when it must shrink.
  - Find the owner of the stack by stopping gdb at the overflow (`handle SIGSEGV stop nopass`, run at the smallest
    passing size minus 16 KiB) and summing the `sp` differences per frame by its symbol (`info symbol $pc`), per
    middleware segment, and as a diff between two versions. `CARGO_PROFILE_DEV_DEBUG=0` doesn't change any frame size.
  - **Work of your own under the scheduler: the closure form stays good practice, not a required workaround.** Run it
    in a task of its own and let that task make the future: hand over a closure, box the future inside. It keeps a
    command's frames small with or without the framework fix.

    ```rust
    async fn in_own_task<T, Work>(work: impl FnOnce() -> Work + Send + 'static) -> laravel::Result<T>
    where
        T: Send + 'static,
        Work: Future<Output = laravel::Result<T>> + Send + 'static,
    {
        laravel::task::spawn(async move { Box::pin(work()).await }).await?
    }

    // in the command: let deleted = in_own_task(grant::prune).await?;
    ```
  - `laravel::task::spawn(future)` with a future the caller made is not the same: the caller's deep frame holds it first
    (a command's frame grew from 38 to 52 KB that way). Without `Box::pin` inside the task, the frames that hand the
    future to the runtime copy it on the deep stack (the helper's frame 8.7 KB instead of 0.3 KB). `Box::pin` around
    a future the caller already made doesn't help. How much `spawn(future)` costs grows with the future: with small
    prune futures (about 1 KB) it held the same margin as the closure, with bigger ones it overflowed. The closure
    form is right for both, so use it everywhere instead of judging each future's size.
  - Keep the command's own frame small: everything that awaits goes into the closure. A command whose debug frame is
    21 KB overflowed on entry.
  - To know a scheduled command's margin, run it with `schedule:run` at its due time in a debug build with the default
    stack (`RUST_MIN_STACK=2097152` overrides the `[env]` value) and compare with the work inline. A package's own
    small test app may not overflow inline (margins of 0–12 KiB seen); then the counter-proof is the margin, clearly
    smaller inline than in its own task (76 KiB, the scheduler's floor), and the measured frames before and after.
    Measure the margin by bisecting `RUST_MIN_STACK` in 4 KiB steps on the test binary (margin = 2 MiB − smallest
    passing size); a function's frame size is in its prologue (`disassemble` in gdb: `sub $…,%rsp`, for big frames the
    probe loop's `sub $…,%r11`); the stack left at a call is a gdb breakpoint on the command's `{closure#0}`, `$sp`
    against the thread's mapping.

### 8.1 Console commands (checked on laravel-rust 0.2.0 and 0.3.0, building a "create the first admin" command)

- **A command speaks the installation's language only inside a scope** (up to localization 0.8; from 0.9 on
  `lang::get!` needs none, §6.1). Without it `trans()` prints keys.
  Wrap the body once in a helper that runs it in `Scope::new(translator.clone(), translator.default_locale().clone())`
  (translator from `laravel::resolve::<Translator>()`), and test the command once per language with an app built
  `.with_envs([("APP_LOCALE", "en")])`.
- **Validation errors of an action arrive untranslated.** An input validated outside a request (`#[derive(Validate)]`
  plus `.validate().await?`) carries the framework's English default messages and keys. Translate the
  `InvalidInput` the same way the MCP tools do (one shared function, e.g. with `ValidationTranslator::with_templates`),
  print each message with `console.error` and end with exit code 1; let every other error through.
- **Exit codes are a `u8`, not `abort`.** `laravel::abort(1)` takes an HTTP status: the command still ends with 1,
  but prints a panic message "`1` isn't an HTTP status code" after your own. Return `laravel::Result<u8>` and
  `Ok(1)` on a refusal, `Ok(0)` on success. Test it: `.assert_exit_code(1)` plus
  `.assert_error_output_missing("panic")` — `assert_failed()` alone stays green with the panic.
- **`&Console` is not `Sync`.** An action that takes `&Console` makes the command's future non-`Send`, and the
  command doesn't compile. Take `&mut Console`. Because `Console` has no public constructor, an action parameter
  `_console: &mut Console` also proves at compile time "only a console command calls this" — a fitting guard for an
  operation that skips the browser's checks (the first super admin of a fresh server).
- **No terminal, no questions.** `console.ask(..).required(true)` fails without a terminal or with
  `--no-interaction` ("can't ask … without an interactive terminal", in English, from the framework). That is the
  right outcome for a command that would otherwise create something half-specified: ask for what is missing, and test
  that a run without a terminal creates nothing. In production `migrate` asks for confirmation and, without a
  terminal, prints "Command cancelled." with exit 0 — deploy scripts need `migrate --force`.
- **The audit actor: name the command yourself.** Call `act_as(&Actor::console("<command>"))` first in the command.
  laravel-rust-audit falls back to the framework's `host()`, but laravel-rust-console 0.2.0 sets it only for commands
  with `with_ticks`; for any other command the entry says just "console", without the name (a test matching
  `Actor::Console { .. }` hides it). Test the name:
  `matches!(&actor, Actor::Console { command: Some(c), .. } if c == "<command>")`.
- **A language scope of your own needs the offered languages too.** `Scope::new(translator, locale)` alone has no
  `supported()`, so code that stores a language only when the installation offers it (a `mail_locale` checked
  against `Scope::current()?.supported()`) silently stores nothing at the console. Add
  `.with_supported(laravel::resolve::<Detector>().await?.supported().to_vec())`.
- **The framework's `Passwords<U>` exists only inside a request** (a `FromRequestParts` extractor; its token key and
  HMAC are private, there is no `Password::createToken` counterpart). A console command can't make a reset token. A
  link made at the console needs a token of its own (random, stored only as SHA-256, single use in a transaction,
  bound to address and account, with an expiry); its redemption can still set the password through the framework's
  reset by minting and spending a reset token inside that request. Never take the password as a command argument: it
  lands in the shell history and the process list.
- **A package's commands speak the installation's language too.** A package has no `lang/` keys in the app, so
  write both texts side by side as its mails do and pick by `laravel_rust_localization::locale()` (outside a request
  the default locale, `APP_LOCALE`). Put numbers after a colon ("Sessions ended: 1") instead of building plurals.
  A command's doc comment is its description in `laravel list`: general notes belong in the module doc.
- **A page reached by one link for two purposes learns the purpose from the link.** The reset page opened by a first
  password link said "Choose a new password". The server never sees the fragment, so the link carries a display flag
  there (`first=1`) that changes only words; what the link may do stays with the token alone. Test that each
  sender sets it and that the plain reset link doesn't.

## 9. A form sent to an address without a route (checked on laravel-rust 0.3.0)

**Symptom:** after the move to 0.3, a form posted (or a PUT/PATCH/DELETE sent) to an address that doesn't exist gets
the framework's English 404 page, also for a visitor whose language is German. A page whose form points at an address
removed in a release shows that HTML in Inertia's modal.
**Cause:** since 0.3 the `fallback` route handles only GET and HEAD. Any other method without a matching route runs
none of the `web` group's middleware (no session, no Inertia), and its 404 is rendered at the outermost boundary,
after the global middleware, so outside the language scope `DetectLocale` sets (`t()` in a view there prints keys).
**What looks right and isn't:**
- `route.any("/{*path}", ..)` (the upgrade notes' suggestion) matches GET too, and the files in `public/` are served
  only when **no** route matches: every asset becomes a 404.
- `route.on([POST, PUT, PATCH, DELETE], "/{*path}", ..)` makes the path known, so a GET to an unknown address and to
  every `public/` file answers 405.
**Rule:** a global middleware, appended after `DetectLocale` so it runs inside the language scope, looks at the
answer to every request that is not GET/HEAD and doesn't expect JSON (`expects_json()`, which also counts an XHR with
`Accept: */*`; `wants_json()` doesn't). A 404 without a content type is one nothing has rendered yet: the address
without a route, or a bare `StatusCode::NOT_FOUND` from a handler (such as a package's `RequireFeature(..).otherwise(
StatusCode::NOT_FOUND)`), which may take the same page. A route's own error page comes rendered, with its content
type, and passes through untouched.

```rust
#[middleware]
pub async fn find_no_page_in_the_visitors_language(request: Request, next: Next) -> Response {
    let sent = !matches!(*request.method(), Method::GET | Method::HEAD) && !request.expects_json();
    let from_a_page = request.header("X-Inertia").is_some();
    let response = next.run(request).await;

    let nothing_rendered = response.status() == StatusCode::NOT_FOUND
        && !response.headers().contains_key("content-type");
    if !sent || !nothing_rendered {
        return response;
    }
    if from_a_page {
        // Only a referer of this application's own origin, else the start page: never away from the app.
        return Redirect::back().status(303).into_response();
    }

    (StatusCode::NOT_FOUND, view("errors.404", ())).into_response()
}
```

`Redirect::back()` always sets a `Location` (same-origin referer, else the session's previous URL, else `/`), so no
"missing location" branch is needed. The framework also takes `errors/404` for its own HTML 404s, so word that view
for every 404, not only the form. Tests: de and en (`<html lang>` and text), an Inertia visit with an own and a
foreign referer, a route's own 404 for Inertia stays the Error page, JSON keeps `{"message":"Not Found"}`, and a
`public/` file still loads.

**The same trap without a fallback route (checked on 0.3.0):** an answer given before the language middleware runs,
such as a tenant package's host check placed first (an unknown host's `404`, a suspended tenant's `503`), is rendered
at the outermost boundary as well. Wrapping `next.run` in the language scope from a middleware placed before it is
not enough, and a test that only proves the order (a header that middleware sets) passes while the page still shows
keys. Place a middleware first (`prepend` in `with_middleware`, which runs after the providers), open the visitor's
`Scope` there, and render the still unrendered `404`/`503` (no content type, not `expects_json()`) inside it, as
above. Check the text of the page, de and en. Two versions of laravel-rust-localization in one build (the app on one,
a package on another; `cargo tree -i laravel-rust-localization@<version>`) are two separate scopes: `t()` then prints
keys although the scope is open.

### 6.8 A job that "may run twice" writes its files under names only that run knows

**Symptom:** a job meant to be harmless when two copies run at once (dispatched per finished part, by a sweep and on a
withdrawal) ends with the row saying `stored` and naming a key, while the file on disk was encrypted with another key
or is gone. Every later run fails on reading it, and the sweep queues it again: failed jobs without end.
**Cause:** the lock (owner's row `FOR UPDATE` plus a state check) only wraps the database update. The slow file work
before it writes to a target derived from the row (and to a fixed `.partial` beside it). Two runs overwrite each other,
and the loser's "remove my file, someone else was first" removes the winner's.
**Rule:**
- Each attempt writes under a random name of its own (temporary file included); the name and the key go into the row
  together, in the locked transaction, after re-reading the state. The loser deletes only its own name.
- Or hold a lock per owner around the whole run (a cache lock in job middleware, `queues.md`).
- "Idempotent" is not "safe at once": a worker with `--concurrency` or a second worker runs copies side by side even
  when today's deployment runs one. A package must not assume one worker.
- Test it: `tokio::join!(app.job(job.clone()), app.job(job))` with inputs of a few MB, then read the result back.
  (laravel-rust 0.4.0.)

### 6.9 Queued jobs cross a release

- **A rollback can drop waiting jobs without a trace.** When the new release changes what a job's payload means, the old
  code may read the new value as "nothing to do" and return `Ok`: not run, not in `failed_jobs`. Before rolling back,
  check that none of these jobs wait, or let them drain. Prove it by queueing a job with the new build and running it
  with the old one.
- **A migration dispatches no job of a new kind.** Migrations run before the worker restarts, so the old worker takes
  the job and doesn't know it (laravel-rust 0.7.0).

## 10. Sessions: requests that overlap

The framework reads a session when a request starts and writes all of it back when it ends, unchanged too. A request
that overlaps a save, such as `POST /broadcasting/auth` right after the page loads, polling or a part loaded later,
puts the session back as it was: the toast is gone (35 of 900 saves in one app), and so are field errors or a token
shown once. It isn't consumed, so it is no flake and nothing to work around in a handler. Upstream closed the report as
not planned; PHP Laravel answers it with `Route::block()`, a lock per session.

`laravel-rust-session` replaces the `database` driver (the only one it handles), one line, no migration:

```rust
Application::configure()
    .with_providers(|providers| {
        providers.add(laravel_rust_session::SessionServiceProvider);
    })
```
- A request that changed nothing only keeps the session alive; changes of overlapping requests are merged per name at
  the top of the session, and `inertia.flash_data`/`inertia.errors` one level deeper.
- A message for the next page waits for a page: a background request without one doesn't use it up.
- An ended session stays ended, and signing out ends everything it held, also with the ID kept (`session.flush()`,
  `forget("_auth")`). A late answer after a new ID goes without the session and `XSRF-TOKEN` cookies.
- **Limits:** two changes of the same name still keep the later one (two refusals at once: one page loses its
  errors); names below one name count together (`cart.items`, `cart.coupon`); the replaced ID is remembered for a minute
  in the default cache only; a secret flashed for one page waits in the row, so set `SESSION_ENCRYPT=true`.
- No statement more than the framework's driver, unless two changes meet (two) or an unchanged session finds no row
  to renew (one).

**Testing it** (sessions in the database, `laravel-rust-testing` §6):
- **Force the order of two requests.** Both read the same tables on the way in, so one lock would hold both. Let the
  save wait for a row only it changes (`SELECT … FOR UPDATE` in a second connection), lock in `ACCESS EXCLUSIVE` a table
  the other request reads, start it, let the row go, and unlock the table once the save has answered. A late body
  doesn't hold `/broadcasting/auth`, which reads the body before the session: hold it at a table its channel callback
  reads, and check its status (still signed in = it had read the session). Broadcasting must be `reverb`: with `log` or
  `discard` it answers 403 before the callback. The same scene must lose the message on the framework's driver.
- **Nothing between the act and the check.** A session row put back proves nothing once the other browser sent a
  request: every answer gives it a new cookie. Keep it idle while its row is gone; control: put the row back without
  the change, and it must still be signed in. A late answer must really be the last: hold it until the reload is
  answered too. Test signing out beside another request in both orders, and look for any value, not only messages.

Checked with laravel-rust 0.7.0 and laravel-rust-session 0.2.0 on all four databases.

## Review checklist

- [ ] Reads like Laravel: domain names, short steps, framework forms, no single-use abstraction.
- [ ] `i64` ids everywhere, including new packages.
- [ ] Every operation in one action used by all callers; no second way left behind.
- [ ] A job that may run twice at once writes files only under per-attempt names, or holds a lock per owner for the whole run; proven with two copies joined in one test.
- [ ] No starter example code left running.
- [ ] Sessions in the database with `laravel-rust-session` where requests of one session overlap (§10); every write
      path retries a deadlock (§3.3).
- [ ] A late answer changes the row only while it still holds the value the job carried (§3.3); lists of models with
      `Encrypted` columns read only the columns they need (§3.9).
- [ ] Models reloaded or updated after query updates; write conditions in `WHERE`.
- [ ] Unique violations map to field errors; indexes in the migration; migrations safe on fresh and old schemas.
- [ ] Every foreign key someone filters on or cascades from has an index of its own or as the first column of
      another (`foreign_id` adds none).
- [ ] Data moved out of old tables: what can't move and every changed meaning counted in a log warning after the
      commit, special rows marked, sequences beyond every old id, a test with old data proving "not more, not less",
      and what holds only on Postgres said so.
- [ ] A renamed table: indexes renamed, the id sequence renamed on Postgres, the primary key left to the framework;
      a refusing migration names a way out, and a test follows that way on the old schema.
      A guard before dropping copied data checks the copy migration ran, not that each old row has a copy.
- [ ] No access decision rests on another trait's allowing default; a required method with an exhaustive `match`.
- [ ] What something is comes as an enum, not as two `Option`s; exhaustive where a new case needs a decision (§7).
- [ ] Texts declared in Rust and shown elsewhere have a type only `text!("…")` makes (§6.1).
- [ ] Rules across rows ("the last …") lock those rows `FOR UPDATE` in a fixed order before counting; a test records
      the lock with `db::listen` and goes red without it.
- [ ] A lock whose filter lives in another table (`has`, `doesnt_have_where`) is followed by a fresh read of those
      rows, and the decision rests on that read, not on the locking query's filter.
- [ ] A row lock whose row may be deleted meanwhile checks the result (`.first().or_abort(404)`); load tests
      mix deletes in.
- [ ] A read-then-write change also holds on SQLite: there it takes the write lock first with a write that changes
      nothing (`lock_for_update` does nothing there), proven with parallel changes on a real SQLite file.
- [ ] A public search that makes each word a condition caps the words and their length (say ten words of 100
      characters); measured: 40 000 words took 64 s per search on 10 000 rows.
- [ ] A count `FOR UPDATE` followed by an insert runs in `transaction_with_attempts`, not `db::transaction`: on
      MySQL/MariaDB the first two rows for one key deadlock on the gap; what fails after the last attempt is retryable.
- [ ] Every retried transaction's closure decides only on database reads under its lock, never on `feature::value`,
      `auth.user()`, session or cache; a test aborts it once with 40001 and finds all or nothing.
- [ ] Every decision (loosening or not, sudo needed, grant allowed, audit "before") rests on a read under the
      action's lock, never on a value the handler or a memo read earlier.
- [ ] MySQL/MariaDB: no plain read before the lock that a later "difference" depends on; deletes carry their
      condition; a `FOR SHARE` check reads a column outside every index.
- [ ] MySQL/MariaDB: every path locks a table's rows by primary key, never one over an index and one by key; what is
      left is run again, and the function's docs say that `at_dispatch` listeners run per attempt.
- [ ] The locked row becomes the model before `update!`; only what the caller changed comes from the request; the race
      test changes every column of the form and reads the audit entry (§3.3).
- [ ] No deploy step runs `feature:purge` without `--except-defined` (§5).
- [ ] After the lock, memoized permissions are forgotten before the second decision; switches are read only after a
      write that locks (§3.3).
- [ ] A clean-up in a transaction follows the lock order of the other writers, measured old against new on every driver.
- [ ] Counters, log entries and writes whose row count decides something stand in a transaction (0.5 repeats a single
      statement after a lost connection).
- [ ] A package translates field names by `label`, never by a bare name; work in a fresh context gets the language.
- [ ] A get-or-create that may run inside someone else's transaction (an MCP tool) locks one fixed, always present
      row first, before the app's callbacks; proven with parallel openings of different keys on MySQL/MariaDB and a
      test app whose permission check reads the database.
- [ ] A state that belongs to a key (a blocked address, a flag per email) is decided by the key's own row, inserted
      with `insert_or_ignore` (count the rows) or locked `FOR UPDATE` before removal, not by "read, then write" under
      a lock on another row; proven with two parents sharing the key, at once, on all four databases.
- [ ] Enum columns only where removing a variant ships a data migration; otherwise text plus a lenient accessor.
- [ ] Lists of any length passed to `is_in` by a public function: the 65 535-parameter limit named in `# Errors` or
      chunked, duplicates removed.
- [ ] Forms say unticked boxes and emptied lists via `transform`, on a change only what differs from the opened form,
      proven in Vitest (`laravel-rust-inertia` §3.3).
- [ ] No `serde(flatten)` on inputs; normalization in the action when not going through `Valid<T>`.
- [ ] Built-in format rules (`hex_color` and the like) matched to the column and the promised shape; the longest and
      shortest accepted form tested through every caller, none answers 500.
- [ ] Times from input bounded where they are validated; time arithmetic on stored input capped or `checked_add`.
- [ ] A rule that lets unknown shapes through as text sits next to the printable-text rule; NUL and bidi tested.
- [ ] Update inputs: left out = unchanged (`Option`/`Sometimes`), no `serde(default)` on bools, no `None` reinterpreted
      in the handler; logs show effective values.
- [ ] Modules: enum identity, typed `#[flag]` per module, `Params<Enum>` for 404, disabled modules answer 404.
- [ ] Texts rendered outside requests use the recipient's language and a tested path.
- [ ] Console commands: body in a language scope, validation errors translated, `Result<u8>` exit codes (no
      `abort(n)`), audit actor set, no secret as an argument, a test without a terminal.
- [ ] Texts that depend on a number are plural messages (CLDR forms), never two keys picked by `if count == 1`.
- [ ] The browser's language is never stored as the person's choice; mail without a choice uses `mail_locale`
      (offered languages only), then the default.
- [ ] Only a mail bound to the asking browser follows the request's language (the scope's `current_locale()`, else
      `Accept-Language` negotiated against the offered ones); decided before `task::background`, moved in as a value.
- [ ] Side effects in jobs bounded in total, nothing slow after the point of no return.
- [ ] Jobs that undo on failure: steps and undo in a task of their own, an explicit timeout, a half-made state that
      a new try names and a clean-up removes.
- [ ] A delayed job rounds its wait up and releases itself when it runs before its moment (§6.6).
- [ ] An outside service that keeps running: one job compares wanted with listed, again after starting; every open
      state has an end without a webhook; stopping waits for no other step; a lost answer keeps its row (§6.7).
- [ ] On 0.4 (0.5 runs without it): `RUST_MIN_STACK` in `.cargo/config.toml` `[env]` with a comment saying
      when it goes; stack depth measured against a plain starter app before a package is reshaped (§8).
- [ ] Work of your own under the scheduler (listener, scheduled callback, scheduled command) runs in a task of its
      own that makes and boxes the future itself (§8, good practice since 0.4).
- [ ] Since 0.3: a non-GET to an unknown address answers in the visitor's language (middleware, not a wildcard
      route), `public/` still served, Inertia visits go back, JSON keeps its 404.
