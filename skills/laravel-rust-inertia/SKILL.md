---
name: laravel-rust-inertia
description: Inertia v3 + React + Tailwind 4 + shadcn traps in Laravel for Rust apps that the starter's inertia-frontend skill doesn't cover — toasts via flash and middleware order, success vs navigate events, page props shadowing shared props, prefetch and server side effects, useForm keeping secrets as defaults, props in browser history, 409 with X-Inertia-Redirect, the pages/ glob bundling tests, props! shorthand, pagination, breadcrumbs, Radix dialogs and measuring libraries, shadcn presets, Tailwind source(). Use when building or reviewing pages, forms, toasts, shared props, layouts, or frontend build setup.
---

# Laravel Rust: Inertia frontend traps

Checked against **laravel-rust 0.1.5**, Inertia 3.x, React 19, Tailwind 4, shadcn. Base: the framework skill
`inertia-frontend` and `<docs>/inertia.md`. Sources: AI Brain memories (#id).

## 1. Toasts: every change answers with one

Product rule: every action that changes something answers with a toast (shadcn Sonner), in every supported language;
validation errors stay on the field in addition.

### 1.1 Flash only where Inertia's middleware has run (#6285, #6431, #6436)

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

### 1.2 Mount the toaster once, react to `flash` (#6285)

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

## 2. Shared props and client state

### 2.1 Redirect back to the same URL fires `success`, not `navigate` (#6274)

Inertia 3 fires `navigate` only on first load, new visits and history; after a form redirect back to the same URL only
`success` (and `finish`). Code that keeps DOM state outside React from props (`<html class="dark">`, `lang`,
`data-theme`) listens to **both**:

```ts
router.on('navigate', (event) => apply(event.detail.page.props));
router.on('success', (event) => apply(event.detail.page.props));
```

### 2.2 A page prop with a shared prop's name shadows it — also in the root view (#6274)

A page's own `theme` (object) replaced the shared `theme` (string); the root view read `page.props.theme` and rendered
`data-theme="[object Object]"`. Shared props the root view reads are reserved names; test them on every page that has
own props (`assert_see_html(r#"data-theme="…""#)`).

### 2.3 Prefetch and server side effects don't mix (#6279)

`<Link prefetch>` loads on hover (`Purpose: prefetch`); a click within the cache time renders from cache and sends
**no** request. A side effect on GET (remember the last module) then misses real clicks; skipping prefetch requests
server-side (`request.prefetch()`) only fixes the false hit on hover. Links whose visit the server must register get
no `prefetch`; keep the `request.prefetch()` guard as well. Prove hover and click separately in the browser.

### 2.4 Props stay in browser history (#6411)

Inertia stores every page with its props in `history.state`; "Back" shows them without asking the server, also after
logout. `clear_history()` only works with `encrypt_history(true)` (global in `HandleInertiaRequests::configure` or per
render). One-time secrets (2FA secret, recovery codes) go into `inertia::flash`, which isn't kept in history. Check in
the browser: visit, navigate away, change state, go back, inspect `history.state.page.props`.

### 2.5 `props! { x }` shorthand only borrows (#6436)

For a nested `Props` value write `x => x`; the shorthand borrows, and the nested value then lacks `Serialize`.

### 2.6 Breadcrumbs through the layout callback (#6436)

Pass finished breadcrumb text through `Page.layout = (props) => ({ breadcrumbs: … })` instead of a generic on
`usePage`; layout props include the shared props, translations included.

### 2.7 Per-request values: compute once

Shared props run on every request, guests included. Cache per-request values with `#[laravel::once]`. Don't call
`feature::all()` there: it writes every flag's default on the first (anonymous) request
(`laravel-rust-performance` §2.1).

## 3. Forms

### 3.1 After success, `useForm` takes the sent data as new defaults — secrets included (#6338)

With a `current_password` field the Save button stays active after saving (`isDirty`), and the password stays in
memory as a default. Don't keep secrets in `useForm` state: send them via `transform`, or after success call
`form.setDefaults({ ...form.data, current_password: '' })`. Check after every save that the button greys out again.

### 3.2 Redirects with a `#fragment` come back as 409 (#6420)

`redirect!(profile::edit).with_fragment("two-factor")` answers an Inertia request with **409** and
`x-inertia-redirect: …/profile#two-factor` (XHR loses fragments). That's a redirect, not a version conflict — read
the response headers before calling a 409 an error. Manual Inertia requests need `X-Inertia-Version` from the page's
`"version"`.

## 4. Pagination (#6436)

`paginate(n)` gives `current_page`, `last_page`, `previous_page_url`, `next_page_url`. A page past the last returns an
empty table — `laravel::abort_if(found.current_page() > found.last_page(), 404)?` yourself. The built-in `links` carry English HTML labels; for
translated apps build the page navigation from the URLs. Always paginate with a fixed `order_by` plus unique
tie-breaker.

## 5. Build and bundle

- **Everything under `resources/js/pages/` becomes a page chunk** — `*.test.tsx`, helpers, stories included (#6369).
  Keep tests in `resources/js/tests/`.
- Package pages are found by Inertia only under the app's `pages/`; re-export them with one-line files, and add an
  `@source` line for the package to `app.css` (see `laravel-rust-packages`).
- **Tailwind 4 scans everything not git-ignored**, test files included — a test titled "grow" adds `.grow` to the
  shipped CSS (#6458). Pin sources: `@import 'tailwindcss' source('.');` (or `source(none)` + `@source …`). Check by
  moving `tests/` away, building, and diffing the CSS.
- Pre-built JS shipped in a crate or repo needs a licence file of the bundled packages: Vite 8/Rolldown drops
  `@license` comments when minifying (#6448).
- Keep pages small: heavy widgets (`input-otp`, croppers) in their own lazily loaded chunk; report bundle sizes from
  `npm run build` for each changed page.

## 6. Components

### 6.1 Don't mount measuring libraries inside a running transform animation (#6291, #6308)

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
  shadcn `RadioGroup` instead of building one (#6436).
- `shadcn apply <preset>` writes into `:root`/`.dark` of the main CSS and installs fonts via npm (fails on local
  workspace packages). Run it in a throwaway copy (package.json without local workspace packages, copy
  `vite.config.ts`), then move the blocks under `[data-theme='x']` / `.dark[data-theme='x']`; font variables into the
  theme, not `@theme inline`. `npx shadcn preset decode <code> --json` shows base colour, font and radius (#6274).

## Review checklist

- [ ] Every changing action flashes a translated toast; asserted on the followed page.
- [ ] No `inertia::flash` before Inertia's middleware; raw flash key only as a documented deviation with one helper.
- [ ] DOM state from props updates on `navigate` **and** `success`.
- [ ] No page prop shadows a shared prop the root view reads.
- [ ] No `prefetch` on links whose visit has a server side effect.
- [ ] Secrets not in `useForm` defaults, not in props that stay in history.
- [ ] Out-of-range pages 404; page navigation translated.
- [ ] No tests under `pages/`; Tailwind sources pinned; bundle sizes reported.
