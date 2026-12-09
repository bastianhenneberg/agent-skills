---
name: laravel-rust-inertia
description: Inertia v3 + React + Tailwind 4 + shadcn traps in Laravel for Rust apps that the starter's inertia-frontend skill doesn't cover — toasts via flash and middleware order, success vs navigate events, page props shadowing shared props, prefetch and server side effects, useForm keeping secrets as defaults, unticked boxes and empty lists that send nothing, props in browser history, 409 with X-Inertia-Redirect, a record deleted while its page is open, Referrer-Policy surviving Inertia visits, the pages/ glob bundling tests, props! shorthand, pagination, breadcrumbs, Radix dialogs and measuring libraries, date fields in the app's language, focus lost to inert, shadcn presets, Tailwind source(), vite-plus and its pinned Vite core, page-prop TypeScript generated with ts-rs (serde attributes it ignores, Timestamp, name collisions). Use when building or reviewing pages, forms, toasts, shared props, layouts, date filters, typed page props, or frontend build setup and updates.
---

# Laravel Rust: Inertia frontend traps

Checked against **laravel-rust 0.2.0** (inertia-laravel-rust 0.1.2), Inertia 3.x, React 19, Tailwind 4, shadcn. Base:
the framework skill `inertia-frontend` and `<docs>/inertia.md`.

## 1. Toasts: every change answers with one

Product rule: every action that changes something answers with a toast (shadcn Sonner), in every supported language;
validation errors stay on the field in addition.

### 1.1 Flash only where Inertia's middleware has run

**Symptom:** `inertia::flash` in middleware that runs before `HandleInertiaRequests`, in a 419 handler, or inside
`HandleInertiaRequests::share` → 500 "routes without Inertia's middleware".
**Rule:** flash in the handler (or middleware placed **after** `inertia::middleware(..)`). For redirects answered
before it (CSRF 419, early guards) the docs' way is `Redirect::with(..)` plus a shared prop (`status`, see
`inertia.md#expired-pages`).

```rust
// in a handler
Toast::success("app.profile.saved").flash()?;   // = inertia::flash("toast", toast)
Ok(redirect!(profile::edit))
```
The session key Inertia uses for flash (`"inertia.flash_data"`, `inertia::session::key::FLASH` of
`inertia-laravel-rust`) is **not** re-exported by `laravel`. Writing it directly works but is a deviation: a
framework update can rename it silently. If you need it (e.g. so the early-redirect toast is not a prop that "Back"
replays), keep it in one constant with a comment and one test helper, and have a test that fails when the key changes.

### 1.2 Mount the toaster once, react to `flash`

`toast()` before `<Toaster>` is mounted is lost, and `router.on('flash')` fires on first load before mount. Robust:
a persistent root layout that renders `<Toaster>` and shows `flash.toast` in an effect — each visit brings a new
`flash` object, "Back" brings none.

```tsx
export default function FeedbackLayout({ children }: { children: ReactNode }) {
    const { flash } = usePage();
    const { t } = useTranslation();
    useEffect(() => {
        if (flash.toast) toast[flash.toast.type](t(flash.toast.message, flash.toast.replace));
    }, [flash]);
    return (<>{children}<Toaster containerAriaLabel={t('app.notifications')} /></>);
}
```
Send a translation key, translate on the page it arrives on — then "language saved" already speaks the new language.
In tests assert the toast on the **followed** page (`laravel-rust-testing` §2.4).

### 1.3 A record deleted while its page is open: back to the list, not a 404

Someone deletes a role in another tab; saving or deleting on the open edit page hits route-model binding → 404 page,
a dead end. Answer it once, centrally, in `with_errors` — only for Inertia requests to that record's routes, so a
freshly opened link still gets its honest 404 (also for package routes the app doesn't own):

```rust
errors.respond(|response, _error, request| {
    if response.status() == 404
        && request.header("X-Inertia").is_some()
        && (request.route_is(roles::edit) || request.route_is(roles::update) || request.route_is(roles::destroy))
        && let Ok(list) = route!(roles::index)
    {
        return Toast::error("app.roles.gone").with(Redirect::to(list).status(303)).into_response();
    }
    response
});
```
`Toast::…with(redirect)` flashes without needing Inertia's middleware (the error path runs outside it, §1.1). Test:
delete the row, then GET edit / PUT / DELETE with `X-Inertia: true` → redirect to the list + toast; the same GET
without the header → 404. Counter-proof without the handler goes red.

## 2. Shared props and client state

### 2.1 Redirect back to the same URL fires `success`, not `navigate`

Inertia 3 fires `navigate` only on first load, new visits and history; after a form redirect back to the same URL only
`success` (and `finish`). Code that keeps DOM state outside React from props (`<html class="dark">`, `lang`,
`data-theme`) listens to **both**:

```ts
router.on('navigate', (event) => apply(event.detail.page.props));
router.on('success', (event) => apply(event.detail.page.props));
```

### 2.2 A page prop with a shared prop's name shadows it — also in the root view

A page's own `theme` (object) replaced the shared `theme` (string); the root view read `page.props.theme` and rendered
`data-theme="[object Object]"`. Shared props the root view reads are reserved names; test them on every page that has
own props (`assert_see_html(r#"data-theme="…""#)`).

### 2.3 Prefetch and server side effects don't mix

`<Link prefetch>` loads on hover (`Purpose: prefetch`); a click within the cache time renders from cache and sends
**no** request. A side effect on GET (remember the last module) then misses real clicks; skipping prefetch requests
server-side (`request.prefetch()`) only fixes the false hit on hover. Links whose visit the server must register get
no `prefetch`; keep the `request.prefetch()` guard as well. Prove hover and click separately in the browser.

### 2.4 Props stay in browser history

Inertia stores every page with its props in `history.state`; "Back" shows them without asking the server, also after
logout. `clear_history()` only works with `encrypt_history(true)` (global in `HandleInertiaRequests::configure` or per
render). One-time secrets (2FA secret, recovery codes) go into `inertia::flash`, which isn't kept in history. Check in
the browser: visit, navigate away, change state, go back, inspect `history.state.page.props`.

### 2.5 `props! { x }` shorthand only borrows

For a nested `Props` value write `x => x`; the shorthand borrows, and the nested value then lacks `Serialize`.

### 2.6 Breadcrumbs through the layout callback

Pass finished breadcrumb text through `Page.layout = (props) => ({ breadcrumbs: … })` instead of a generic on
`usePage`; layout props include the shared props, translations included.

### 2.7 Per-request values: compute once

Shared props run on every request, guests included. Cache per-request values with `#[laravel::once]`. Don't call
`feature::all()` there: it writes every flag's default on the first (anonymous) request
(`laravel-rust-performance` §2.1).

### 2.8 `<script data-page>` holds the first load only

Inertia v3 writes the page object into `<script data-page="app" type="application/json">` once. Later visits and
partial reloads change React's props, not that element. A script (E2E, a browser extension, a test) that reads ids
from it after a form added a record gets the old list; reload first, or read from the rendered page.

### 2.9 A hook that returns new functions restarts every effect that uses them

A `useTranslation()` that builds `{ t, when }` on each render gives each render a new `t`. An effect with `t` in its
dependencies then runs its cleanup and starts again on every render — every keystroke in a form. With a passkey
login that meant: the address field's waiting WebAuthn request aborted and new options were fetched per keystroke.
Return the functions from `useMemo` keyed on what they read (`[language, translations]`), and test it: type into a
field and assert the effect's request happened once. Don't drop the dependency to silence it; the lint is right.

### 2.10 A page's `Referrer-Policy` outlives it when you leave by an Inertia visit

**Symptom:** after leaving a page that sends `Referrer-Policy: no-referrer` (pages that read a token from the URL:
password reset, magic link, sign-up confirmation), every later `Redirect::back()` and every validation redirect lands
on the wrong page, also on unrelated pages of the app (saving a profile ends somewhere else). With a dev toolbar that
fetches JSON, Inertia even shows its "must receive a valid Inertia response" dialog.
**Cause:** a response header policy belongs to the **document**. An Inertia `<Link>` or `router.visit` stays in the
same document, so the browser keeps the first page's policy and sends no `Referer` for every request after it.
`back()` then falls back to the session's previous URL, which Inertia's XHR GETs don't update.
**Rule:** every way away from a page with a stricter referrer policy is a full page load:
- links: plain `<a href>`, not Inertia's `<Link>` (list every link of every state of the page, not just the obvious one);
- form success: a redirect Inertia must follow as a new document (`409` + `X-Inertia-Location`);
- a form that answers with a redirect to the page itself: `Redirect::to(page)`, not `back()`;
- 422 stays on the page, which is right, the policy belongs there.

Test it where the fix lives: a Vitest that clicks each link and asserts the click is not prevented and
`router.visit` is never called (a server test can't tell the two links apart: the server answers both the same), plus
an E2E that leaves by each link, submits a form on the next page and checks it lands where it should.

## 3. Forms

### 3.1 After success, `useForm` takes the sent data as new defaults — secrets included

With a `current_password` field the Save button stays active after saving (`isDirty`), and the password stays in
memory as a default. Don't keep secrets in `useForm` state: send them via `transform`, or after success call
`form.setDefaults({ ...form.data, current_password: '' })`. Check after every save that the button greys out again.

### 3.2 Redirects with a `#fragment` come back as 409

`redirect!(profile::edit).with_fragment("two-factor")` answers an Inertia request with **409** and
`x-inertia-redirect: …/profile#two-factor` (XHR loses fragments). That's a redirect, not a version conflict — read
the response headers before calling a 409 an error. Manual Inertia requests need `X-Inertia-Version` from the page's
`"version"`.

### 3.3 An unticked box and an empty checkbox list send nothing — say it in the form

An HTML/Radix checkbox that isn't ticked is left out of `<Form>` data, and so is `roles[]` when nothing is ticked.
If the server reads "left out" as "unchanged" (it should, `laravel-rust-backend` §4.1), unticking then changes nothing;
if it reads it as "off/none", every JSON or MCP caller that leaves the field out loses rights silently. Fix it in the
form, not in the handler — `<Form transform>` states what is shown:

```tsx
// An unticked box sends nothing, which the server reads as unchanged, so the form says what is ticked.
transform={(data) => ({
    ...data,
    is_active: 'is_active' in data,
    roles: data.roles ?? [],
    permissions: data.permissions ?? [],
    ...(super_admin ? { may_act_as_super_admin: 'may_act_as_super_admin' in data } : {}),
})}
```
Send a box only when the form shows it (a hidden box is not "off"). Vitest: spy on `router.put` and assert the sent
object for ticked, unticked, empty lists and the hidden box; a counter-proof without the transform must go red.

### 3.4 Date fields: never `<input type="date">` in a translated app

The native date field shows the **browser's** format (`mm/dd/yyyy` for an American browser), whatever language the
app chose; nothing on the page can change it. Use shadcn `Calendar` (react-day-picker, MIT) in a `Popover`, a
trigger `Button` that shows the day with `Intl.DateTimeFormat(language, { dateStyle: 'medium' })`, and a "clear"
button. Traps:
- Pass the locale (`react-day-picker/locale/de`, `…/en-US`): weekdays, first day of the week and the day buttons'
  aria-labels ("Donnerstag, 3. Dezember 2026") follow it.
- shadcn's generated `calendar.tsx` formats the month dropdown with `toLocaleString('default', …)` — the browser's
  language again ("Dec" in a German UI). Change it to `toLocaleString(props.locale?.code, …)`; test the selected
  month option per language.
- The query keeps `YYYY-MM-DD`. Parse it to a **local** date (`new Date(y, m - 1, d)`), never `new Date('2026-12-01')`
  (UTC midnight → the day before west of London), and format back with `getFullYear/getMonth/getDate`.
- react-day-picker + date-fns weigh ~23 kB gzip. Load the calendar with `lazy(() => import('./day-picker'))` inside
  the popover, or every table page pays for it (measured: +24 kB → +2 kB for the popover alone).

## 4. Pagination

`paginate(n)` gives `current_page`, `last_page`, `previous_page_url`, `next_page_url`. A page past the last returns an
empty table — `laravel::abort_if(found.current_page() > found.last_page(), 404)?` yourself. The built-in `links` carry English HTML labels; for
translated apps build the page navigation from the URLs. Always paginate with a fixed `order_by` plus unique
tie-breaker.

## 5. Build and bundle

- **Everything under `resources/js/pages/` becomes a page chunk** — `*.test.tsx`, helpers, stories included.
  Keep tests in `resources/js/tests/`.
- Package pages are found by Inertia only under the app's `pages/`; re-export them with one-line files, and add an
  `@source` line for the package to `app.css` (see `laravel-rust-packages`).
- **Tailwind 4 scans everything not git-ignored**, test files included — a test titled "grow" adds `.grow` to the
  shipped CSS. Pin sources: `@import 'tailwindcss' source('.');` (or `source(none)` + `@source …`). Check by
  moving `tests/` away, building, and diffing the CSS.
- Pre-built JS shipped in a crate or repo needs a licence file of the bundled packages: Vite 8/Rolldown drops
  `@license` comments when minifying.
- Keep pages small: heavy widgets (`input-otp`, croppers, calendars) in their own lazily loaded chunk; report bundle
  sizes from `npm run build` for each changed page — also for shared chunks (`filters-*.js`) every table page loads.
- **`vite-plus` and the `vite` alias move together.** The starter pins `vite-plus` exactly and points `vite` (in
  `dependencies` and `overrides`) at `npm:@voidzero-dev/vite-plus-core@<version>`. Raising only `vite-plus`, as a
  grouped bot update does, stops `vp build` with "Expected @voidzero-dev/vite-plus-core@8.4.0, but found
  @voidzero-dev/vite-plus-core@8.3.8001". Read the core version with `npm view vite-plus@<new> dependencies.vite` and
  change all three places in one commit (checked with vite-plus 1.9.0 / core 8.4.0). A new Vite core may regroup
  chunks (8.4 merged the entry's 20 static imports into 2 files of the same size): compare the initial load — the
  entry plus everything it imports statically, from `manifest.json` — not the file count, and check that every page
  is still its own dynamically imported chunk.

## 6. Components

### 6.1 Don't mount measuring libraries inside a running transform animation

react-easy-crop measured its container with `getBoundingClientRect` while shadcn's dialog animated `zoom-in-95`: all
sizes too small, never re-measured (ResizeObserver ignores transforms) → saved crop ≠ circle. Render croppers, charts
and virtual lists after `onAnimationEnd`. Radix mounts dialog content one render after opening and keeps it during the
close animation, so a callback ref isn't called again on reopen. Keep the element in state:

```tsx
const [content, setContent] = useState<HTMLDivElement | null>(null);
<DialogContent ref={setContent}>…</DialogContent>
useEffect(() => { if (!content) return; let cancelled = false; /* wait for content.getAnimations() */ return () => { cancelled = true; }; }, [file, content]);
```
Test three cases: first open, reopen during the close animation, close during the open animation.

### 6.2 shadcn specifics

- Use shadcn components and theme tokens only; no hand-rolled colours or radii, no page-level `max-w-*`.
- `FieldLabel` brings `w-fit` and its own selected-option marker; for radio rows in a list use plain `Label`, and use
  shadcn `RadioGroup` instead of building one.
- `shadcn apply <preset>` writes into `:root`/`.dark` of the main CSS and installs fonts via npm (fails on local
  workspace packages). Run it in a throwaway copy (package.json without local workspace packages, copy
  `vite.config.ts`), then move the blocks under `[data-theme='x']` / `.dark[data-theme='x']`; font variables into the
  theme, not `@theme inline`. `npx shadcn preset decode <code> --json` shows base colour, font and radius.
- `npx shadcn add calendar` asks to overwrite `button.tsx`; answer no (`yes n | npx shadcn add …`) and check the
  diff — `--yes` does not answer that question.

### 6.3 Closing a panel with `inert` drops the focus onto `<body>`

A self-built panel (module switcher, flyout) that closes by setting `inert` on itself makes its focused element
unfocusable; the browser moves focus to `<body>` and keyboard users start over. Before closing on Escape, if focus is
inside, move it back: to where the keyboard shortcut took it from (remember `document.activeElement` when opening,
use it if still `isConnected`), else to the panel's trigger button. Radix components do this themselves — only
hand-built ones need it. Vitest: focus a field, open by shortcut, Escape → `document.activeElement` is the field; with
nothing focused → the trigger.

## 7. Page-prop types generated from Rust (ts-rs)

Checked with **ts-rs 12.0** (feature `serde-compat`) and laravel-rust 0.2.0. Applies to any generator built on ts-rs,
such as typed page props from one struct per page.

### 7.1 ts-rs ignores some serde attributes — and the TypeScript is then silently wrong

**Symptom:** `tsc` is green, but the page reads a field the JSON never carries (or under another name/type). At most a
build note "ts-rs failed to parse this attribute. It will be ignored." appears — not an error, not even with
`-D warnings`. For some attributes there is no note at all.

| serde attribute | JSON | ts-rs writes | note? |
|---|---|---|---|
| `skip_serializing` | field missing | field present | no |
| `rename(serialize = "x")` | `x` | old name | no |
| `skip_serializing_if` without `default` | field missing | required field | no |
| `serialize_with` / `with` | the function's output | the field's type | yes |
| `into = "String"` (container) | text | the struct's fields | yes |

Followed correctly: `rename`, `rename_all`, `rename_all_fields`, `skip`, `flatten`, `tag`, `tag` + `content`,
`untagged`, `transparent`, externally tagged enums, maps (`{ [key in string]: V }`).
**Rule:** tell ts-rs the same thing: `#[ts(skip)]`, `#[ts(rename = "..")]`, `#[ts(as = "..")]`, and for
`skip_serializing_if` either `#[serde(default, skip_serializing_if = "..")]`, `#[ts(optional)]`, or
`#[ts(optional_fields)]` on the struct. Review every `serde(...)` on a prop type with this table.

### 7.2 `Timestamp` and `Decimal`: `#[ts(as = ..)]`, not `#[ts(type = ..)]`

`laravel::time::Timestamp` (jiff 1) and `laravel::numeric::Decimal` have no `TS`; ts-rs's `jiff-impl` is for jiff 0.2,
so don't enable it. Both serialize as text.

```rust
#[derive(Serialize, TS)]
struct TwoFactor {
    #[ts(as = "Option<String>")]   // string | null — checked by the compiler
    since: Option<Timestamp>,
}
```
`#[ts(type = "string")]` on an `Option<Timestamp>` writes `string` — silently wrong, the JSON sends `null`.
`i64`/`u64` need `Config::with_large_int("number")`, or ts-rs writes `bigint`.

### 7.3 Names the generator writes itself collide with yours

A generated file that also declares fixed helpers (a component → props map, `PageProps`, `SharedData`) clashes with
the app's own types of the same name — this app has `Pages` for pagination in every list. `tsc` then reports
`Duplicate identifier`. A generator must reserve its own names and stop before writing; when you review one, test it
against a real app, not only fixtures.

### 7.4 Check the generated types against real responses, not only fixtures

**Symptom:** `tsc` and `wayfinder:generate --check` are green, yet the TypeScript can still differ from what the server
sends (§7.1). The generator and the page code only check each other; the actual JSON is in neither.
**Rule:** when reviewing typed props, fetch real responses (`curl` with `X-Inertia: true`, one account per permission
level, because conditional props such as `#[page(omit_if_none)]` only show that way) and paste each one into a
throwaway `.ts` file as an **object literal**:

```ts
type Full<C extends keyof PagePropsByComponent> =
    PageProps<C> & SharedData & { errors: Record<string, string>; head?: unknown };
export const usersIndex = { /* the response's "props", pasted as JSON */ } satisfies Full<'users/Index'>;
```
`tsc --noEmit` then reports extra props (TS2353), missing ones and wrong types, nested ones too. Only a literal
triggers the excess-property check; `{...json}` or a variable hides extra fields. Prove the check bites: add a field,
drop one, change a type → one error each. For a refactor that must not change the output, also diff the responses
before and after with `jq -S 'del(.version)'`.

## Review checklist

- [ ] Every changing action flashes a translated toast; asserted on the followed page.
- [ ] No `inertia::flash` before Inertia's middleware; raw flash key only as a documented deviation with one helper.
- [ ] A record deleted meanwhile leads Inertia requests back to its list with a toast; plain GET stays 404.
- [ ] DOM state from props updates on `navigate` **and** `success`.
- [ ] No page prop shadows a shared prop the root view reads.
- [ ] No `prefetch` on links whose visit has a server side effect.
- [ ] Pages with a stricter `Referrer-Policy` are left by full page loads only (plain links, 409 redirects).
- [ ] Secrets not in `useForm` defaults, not in props that stay in history.
- [ ] Forms send every shown box and checkbox list explicitly (`false`, `[]`); hidden boxes not at all.
- [ ] No native date inputs; calendar months, weekdays and labels in the app's language; calendar lazily loaded.
- [ ] Hand-built panels give focus back on Escape.
- [ ] Out-of-range pages 404; page navigation translated.
- [ ] No tests under `pages/`; Tailwind sources pinned; bundle sizes reported.
- [ ] `vite-plus` raised together with its `vite-plus-core` alias (dependency and override); initial load compared.
- [ ] Prop types with ts-rs: no serde attribute from the §7.1 table without its `#[ts(..)]` twin; timestamps via `#[ts(as = ..)]`.
- [ ] Generated prop types checked against real responses pasted as `satisfies` literals (§7.4), per permission level.
- [ ] Code readable for people: domain names, short steps, framework forms, comments only for the why.
