---
name: laravel-rust-inertia
description: Inertia v3 + React + Tailwind 4 + shadcn traps in Laravel for Rust apps that the starter's inertia-frontend skill doesn't cover — toasts via flash, success vs navigate, props shadowing shared props, shared props skipped for JSON and a root view that copes, prefetch and server side effects, props in browser history and encrypted history over plain HTTP, a proxy's 502 shown as a dialog, settings that jump back after Back, prefetched pages after a change, messages missed before a channel subscription, lists in hidden panels, text keys the type check knows, an offline copy kept by a service worker, useForm defaults and unsent checkboxes, edit forms that send only what changed, 409 redirects, records deleted while open, date fields, focus and focus rings, lazily loaded parts that fail, shadcn and Tailwind setup, vite-plus, and page-prop TypeScript generated with ts-rs. Use when building or reviewing pages, forms, toasts, shared props, layouts, lazy parts and error boundaries, service workers, typed page props, or the frontend build.
---

# Laravel Rust: Inertia frontend traps

Checked against **laravel-rust 0.3.0** (inertia-laravel-rust 0.1.2), Inertia 3.x, React 19, Tailwind 4, shadcn. Base:
the framework skill `inertia-frontend` and `<docs>/inertia.md`.

## 1. Toasts: every change answers with one

Product rule: every action that changes something answers with a toast (shadcn Sonner), in every supported language;
validation errors stay on the field in addition. A toast that goes missing now and then, though the change was saved,
is the framework's session write-back racing a background request: `laravel-rust-backend` §10.

### 1.1 Flash only where Inertia's middleware has run

**Symptom:** `inertia::flash` in middleware that runs before `HandleInertiaRequests`, in a CSRF (`TokenMismatch`) handler, or inside
`HandleInertiaRequests::share` → 500 "routes without Inertia's middleware".
**Rule:** flash in the handler (or middleware placed **after** `inertia::middleware(..)`). For redirects answered
before it (a CSRF refusal, early guards) the docs' way is `Redirect::with(..)` plus a shared prop (`status`, see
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

### 1.2 Mount the toaster once, toast on Inertia's `flash` event — not on every new `flash` object

`toast()` before `<Toaster>` is mounted is lost: render `<Toaster>` in a persistent root layout.
**Symptom:** on a page with deferred props a toast shows twice (three times with two deferred groups).
**Cause:** the deferred props come in a second request, and Inertia copies the page's flash into its response as a
**new object**. An effect keyed on `usePage().flash` fires again. Inertia's own `flash` event leaves deferred-prop
requests out (checked in `@inertiajs/core` 3.11: `isDeferredPropsRequest()`); history visits carry an empty flash.
**Rule:** show the first page's flash on mount, later ones from the `flash` event; the first page's event hands over
the same object and changes nothing.

```tsx
export default function FeedbackLayout({ children }: { children: ReactNode }) {
    const { flash } = usePage();
    const [arrived, setArrived] = useState(flash);
    const { t } = useTranslation();
    useEffect(() => router.on('flash', (event) => setArrived(event.detail.flash)), []); // returns the unsubscribe
    useEffect(() => {
        if (arrived.toast) toast[arrived.toast.type](t(arrived.toast.message, arrived.toast.replace));
    }, [arrived]);
    return (<>{children}<Toaster containerAriaLabel={t('app.notifications')} /></>);
}
```
The event fires after the new page is rendered, so the key is translated on the page it arrives on — "language saved"
already speaks the new language. Two saves in a row bring two objects, so the same message toasts twice, as it should.
Vitest: dispatch `inertia:flash` on `document`; assert one toast for first page + its event, one for a rerender with a
copied flash (deferred), two for two events; a counter-proof with the old `[flash]` effect goes red. In tests assert
the toast on the **followed** page (`laravel-rust-testing` §2.4).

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

### 1.4 A page that ends while people are on it: redirect them, and leave once

**Symptom:** a meeting ends, its room page goes to the meeting's page, and Inertia's error page appears instead.
**Cause:** the layout's partial reload (`router.reload({ only: [..] })`) asks the **current** address at the same
moment, and the room of an ended meeting answers `404`.
**Rule:**
- For its readers the page that is over redirects to the page that explains it. Inertia follows a `302` inside its
  request, a partial reload included. Whoever may not see it still gets `404`.
- The page leaves once: guard the visit with a ref and reload nothing after it. A second `router.visit` cancels the
  first, and the end brings several events (the end itself, the lost connection to the media server).

**Test:** request the old address with `x-inertia`, `x-inertia-partial-component`, `x-inertia-partial-data` and
`follow_redirects()` as a reader, and as a stranger (`404`). (laravel-rust 0.4.0.)

## 2. Shared props and client state

### 2.1 Redirect back to the same URL fires `success`, not `navigate`

Inertia 3 fires `navigate` only on first load, new visits and history; after a form redirect back to the same URL only
`success` (and `finish`). Code that keeps DOM state outside React from props (`<html class="dark">`, `lang`,
`data-theme`) listens to **both**:

```ts
router.on('navigate', (event) => apply(event.detail.page.props));
router.on('success', (event) => apply(event.detail.page.props));
```

**A setting read this way jumps back after "Back".** Symptom: someone saves dark mode and goes back; the page is right
until a part of it reloads or its address changes, then it is light again. Cause: the history brings a page back with
the props it had then, and a partial reload (`router.reload({ only })`, `usePoll`) or `router.push` carries those on.
Rule: `lang` and `dir` follow the page on screen, whose text is in its language. Settings of the user (appearance,
theme) come only from an answer that brought the whole page:

```ts
// shown: the page on screen; newest: the props the settings are read from
const partialVisits = new Map<string, string | undefined>();
router.on('start', ({ detail: { visit } }) => {
    if ([visit.only, visit.except, visit.reset].some((props) => props.length > 0)) {
        partialVisits.set(visit.id, shown?.component);
    }
});
router.on('success', ({ detail: { page, visitId } }) => {
    if (partialVisits.get(visitId) !== page.component) newest = page.props;
    show(page);
});
router.on('finish', ({ detail: { visit } }) => partialVisits.delete(visit.id));
```
- `navigate` brings nothing new, except on the first page.
- A partial visit can be answered with a whole page, such as the sign-in page once the session has ended. That is why
  the component on screen at its start is kept and compared.
- Don't tell a new answer by its objects (`props.auth !== shown.auth`): Inertia keeps the old object when the value is
  the same.

**Test:** dispatch `inertia:start` and `inertia:success` with `only` set and with it empty; only the second changes the
appearance. In the browser: save dark, go back, search in the list. Counter-proof: take the setting from every `success`
(laravel-rust 0.5, Inertia 3.11 and 3.12).

### 2.2 A page prop with a shared prop's name shadows it — also in the root view

A page's own `theme` (object) replaced the shared `theme` (string); the root view read `page.props.theme` and rendered
`data-theme="[object Object]"`. Since laravel-rust-wayfinder 0.3.3, `wayfinder:generate` and `--check` stop at a page
prop named like a field of the `SharedProps` struct or `errors`. Props a middleware shares next to that struct (the
localization package's) aren't checked: where the root view reads one, test it on every page that has own props
(`assert_see_html(r#"data-theme="…""#)`).

A package's page never names a prop like a shared prop of an application (`name`, `auth`, `locale`): its author can't
see the clash, and the generator stops only on the fields of the app's own shared props.

### 2.2a Shared props skipped for JSON requests: the root view must not need them

The Inertia middleware runs `share()` before every answer of the `web` stack, also when the handler answers JSON and
no page is rendered (laravel-rust-http 0.4.0). In a search that asks the server on every keystroke this cost 3 of 11
queries per request, so the app returns empty shared props when `request.wants_json()`. Inertia visits, prefetch and
partial reloads send `Accept: text/html, application/xhtml+xml` with `X-Inertia`, so `wants_json()` is false for them
and they keep the frame.
**Trap:** a request that wants JSON can still end on a page, a JSON request to a page route or a JSON `PUT` that is
redirected to one. The server then renders the root view without the shared props, and minijinja (`SemiStrict`)
answers 500, "undefined value (in app.html:2)", where `app.html` reads `page.props.locale` or
`page.props.auth.user.appearance` unguarded.
**Rule:** when shared props can be left out, make the root view robust: `lang`/`dir` from the template functions
`locale()`/`dir()` of laravel-rust-localization, `data-theme` only when `page.props.theme is defined`, `appearance` only
after `page.props.auth and page.props.auth.user`. Test both ways: JSON without the frame, and an Inertia visit with it.
`TestRequest::json()` also sends `Accept: application/json`, overwrites an `accept` set before it and keeps it on
`follow_redirects()`: a test that stands in for a form and then checks the frame calls `.json(..)` first, then sets
`X-Inertia: true` and `Accept: text/html, application/xhtml+xml`, as the browser does. Skip the frame only when
`request.wants_json()` and the request has no `X-Inertia` header: a client that sent both would otherwise get a page
without its frame. (laravel-rust 0.4.0.)

### 2.3 Prefetch and server side effects don't mix

`<Link prefetch>` loads on hover (`Purpose: prefetch`); a click within the cache time renders from cache and sends
**no** request. A side effect on GET (remember the last module) then misses real clicks; skipping prefetch requests
server-side (`request.prefetch()`) only fixes the false hit on hover. Links whose visit the server must register get
no `prefetch`; keep the `request.prefetch()` guard as well. Prove hover and click separately in the browser.

### 2.3a After a change every prefetched page is old

**Symptom:** saving "dark" switches the page at once, but a click in the menu shows the next page light until a reload.
Only when the pointer was on the link before; without that all looks right.
**Cause:** `<Link prefetch>` keeps the page for 30 s with its shared props. After a `POST` or `PUT` Inertia forgets only
the current address and the visit's `invalidateCacheTags`.
**Rule:** forget them all after every visit that isn't a `GET`:

```ts
router.on('finish', ({ detail: { visit } }) => {
    if (visit.method !== 'get') router.flushAll();
});
```
- An interrupted visit counts too: the server may have made the change before the click that interrupted it. So don't
  ask for `visit.completed`.
- Do it in this one place. `flushAll()` also drops prefetches still under way; called on the click of "Sign out", it
  misses the one that starts after the click.

With this and §5's layouts, signing out took 74 ms instead of 394.
**Test:** dispatch `inertia:finish` with `post`, with an interrupted `post` and with `get`; only the first two flush. In
the browser: point at the link, save, click. Counter-proof: without the listener the old page comes (Inertia 3.12).

### 2.4 Props stay in browser history

Inertia stores every page with its props in `history.state`; "Back" shows them without asking the server, also after
logout. `clear_history()` only works with `encrypt_history(true)` (global in `HandleInertiaRequests::configure` or per
render). One-time secrets (2FA secret, recovery codes) go into `inertia::flash`, which isn't kept in history. Check in
the browser: visit, navigate away, change state, go back, inspect `history.state.page.props`.

`encrypt_history(true)` (the starter sets it) needs a secure context: Inertia encrypts `history.state` with
`crypto.subtle`, which exists only over HTTPS or on `localhost`. Under plain HTTP on any other address (a container's
IP in an E2E run) the server answers right (`POST /login 302`, then `200`) while the page stays where it was with its
button disabled, and the console says "Encryption is not supported in this environment. SSL is required." Test such
an app over HTTPS or `localhost`, or start Chrome with `--unsafely-treat-insecure-origin-as-secure=http://<host>:<port>`;
when a visit hangs despite a `200`, read the console before suspecting login, cookies or CSRF (Inertia 3).

**Shared translations are readable too, for a guest as well.** From laravel-rust-localization 0.9 on every page carries
all of the app's `lang/`, by whole key (`translations['app.title']`, no longer `translations.app.title`). Keep what only
the server says in a folder of its own (`laravel-rust-security` §2.2a), and look a text up by
`translations[key] ?? key`.

**The English text is the key, and the type check knows them all.** `t('Theme saved.')` needs no English file; German
stands in `lang/de.json` under that text, and `lang/en.json` holds only what English words differently, such as a
field's name (`email` → "email address").
Take the key's type from the German file, and a misspelled or untranslated text fails `types:check`:

```ts
import type texts from '../../../lang/de.json';
type Key = keyof typeof texts;
```
Texts registered with `app.translations(..)` never reach the pages. Pass one that depends on the build as a prop.
Counter-proof: a typo in one `t('…')` turns `types:check` red (localization 0.9).
The fallback locale stays `en`, the language of the keys, or English readers see German (`laravel-rust-backend` §6.2b).

### 2.5 `props! { x }` shorthand only borrows

For a nested `Props` value write `x => x`; the shorthand borrows, and the nested value then lacks `Serialize`.

### 2.6 Breadcrumbs through the layout callback

Pass finished breadcrumb text through `Page.layout = (props) => ({ breadcrumbs: … })` instead of a generic on
`usePage`; layout props include the shared props, translations included.

An app that picks the frame by page name needs every new guest page of a package in its list of pages without the frame.
Otherwise the page asks for a signed-in person's props and breaks for a guest. After raising a package open each new
page signed out.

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

### 2.11 Behind a reverse proxy, a stopped app answers 502, not a network error

**Symptom:** the app runs behind Caddy (nginx alike) and is stopped or restarting. An Inertia `router.post` (signing
out, saving) shows Inertia's error dialog with an empty page instead of the app's "you need a connection" toast;
`onNetworkError` never fires. A service worker whose fallback sits only in `catch` around `fetch` passes the empty 502
to the browser ("This page isn't working").
**Cause:** the browser reaches the proxy, so nothing throws. The proxy answers 502 (or 504 on a timeout) without the
`X-Inertia` header; Inertia treats it as a non-Inertia response and calls `onHttpException`, then shows the dialog.
**Rule:** treat 502 and 504 like no connection, and only those: they are the gateway's answers (RFC 9110 15.6.3,
15.6.5). A 500 or 503 comes from the app as its own error page and must stay visible, or the "no connection" message
lies.

```tsx
const isProxyWithoutServer = (status: number) => status === 502 || status === 504;
router.post(url, {}, {
    onNetworkError: () => { toast.error(t('app.needs_connection')); return false; },
    onHttpException: (response) => {
        if (isProxyWithoutServer(response.status)) { toast.error(t('app.needs_connection')); return false; }
    },
});
```
In a service worker, the same check after `fetch` for navigations: 502/504 → the offline page (or the kept copy),
everything else passes through, and a 5xx is never stored as a copy. Side effects that must only follow a real success
(ending a push subscription on sign-out, forgetting local data) belong in `onSuccess`, not before the request.
Vitest: call `onHttpException` with 502 and 504 (expect `false` and the toast) and with 500 (expect `undefined`, no
toast). Prove it in a browser behind a real proxy with the app process stopped; the browser's offline switch doesn't
produce a 502 and doesn't reach the service worker's own fetches. Checked with Inertia 3.11 and Caddy 2.

### 2.12 A service worker that keeps an Inertia page for offline

What went wrong keeping one page (a chat) usable offline, checked with laravel-rust 0.3.0, Inertia 3.11 and Chromium,
with the app's server really stopped:

- **Every asset is cached, the page stays white: `Vary`.** The app sends `Vary: Accept-Language, Cookie` on built
  files too, and `cache.match(request)` honors it: the page's request carried other headers than the worker's own
  fetch that stored the file. Look up hashed build files with `match(request, { ignoreVary: true })`, also when
  checking "already stored?", and let the test cache honor `Vary`, or no test notices.
- **Lazily loaded parts are missing.** A fixed list of first files doesn't know the `React.lazy` chunks, and following
  the manifest's `dynamicImports` loads the whole app (`app.tsx` imports every page dynamically). The page tells the
  worker what it really loaded: a `PerformanceObserver({ type: 'resource', buffered: true })` from the start, filtered
  to `/build/assets/` (`getEntriesByType` stops at 250 entries).
- **Ask the worker of your own registration, once it is `activated`.** After a deploy, a change of language or a
  sign-in from a guest page in another language the page registers the worker under a new address
  (`/sw.js?lang=…&v=<build>`), and the new worker's `activate` clears the old caches. A request sent to the old one
  (`navigator.serviceWorker.ready`, `registration.active`) or on `controllerchange`, which fires at the *start* of the
  activation, is wiped right after. Take the worker of the page's own `register(address)` in the order
  `installing ?? waiting ?? active`, wait for `statechange` to `activated` (ask nobody on `redundant`), then
  `postMessage`. A unit test puts an active old and an installing new worker side by side and expects the message only
  at the new one, after `activated`; without it the mutant "active before installing" survived, and E2E found it.
- **The worker never fetches a page itself.** To the server it is a visit with the person's cookies, not a prefetch
  (`request.prefetch()` reads `Purpose`, `Sec-Purpose`, `X-Moz`, none set): it ran `remember(&MODULE)` and sent
  everyone into the chat after each deploy, and a page fetched by the worker lacks the lazy parts only the real page
  loads. `activate` only deletes, and only on a real change of build; until the next visit an offline page of its own
  answers (own CSS, de/en, `prefers-color-scheme`, no data, `503`). A background fetch that can't be avoided sends
  `Purpose: prefetch` (fetch may set it, `Sec-Purpose` not), with a feature test that the remembered state stays.
  Before adding any background fetch of a page (worker, preload, health check with a session) read the route's
  middleware and compare the database before and after it.
- **The copy's `page.url` replaces the address before your first effect.** Opened offline, `/chat/conversations/10`
  showed the list: Inertia's start (`router.init` → `page.set`) pushes the kept page's `url` into the history when it
  differs from `location`, before the page's first `useEffect`. Read the opened address from
  `performance.getEntriesByType('navigation')[0].name`, which keeps the loaded URL (after redirects), on the first
  effect only. Vitest can't see it, because `setup.ts` replaces the router; prove it in a real browser.
- **Proving it.** `Clear-Site-Data: "cache", "storage"` on sign-out removes the worker too, so every sign-in after a
  sign-out is a fresh browser whose first page loads before the worker: that is the case to test, not a warmed-up
  browser. The browser's offline switch doesn't reach the worker's own fetches: stop the app's server (behind a proxy:
  §2.11). Simulate a deploy with a new build (change CSS, `npm run build`; the Inertia version comes from the
  manifest), once on the kept page and once elsewhere.

### 2.13 Catch up after the first subscription, not only after a reconnect

**Symptom:** a message sent while someone opens the page is stored, but missing from the open page until a reload.
**Cause:** the server rendered the page before the message was saved, and the browser subscribed to the channel after it
was broadcast. A channel keeps nothing for later listeners.
**Rule:** catch up whenever the channel is subscribed, the first time and after every reconnect, and drop what is there
already by its id.
- Listen to the channel's `pusher:subscription_succeeded`, not to the connection's status: that says `connected` before
  the channel is subscribed again. If the channel is subscribed already when the page mounts, catch up at once.
- **Ask from the last item that came without a gap, not from the newest one shown.** The reader's own message arrives
  as the answer to their request while the socket is down; starting after it skips what others sent just before. Keep a
  mark (`completeUpTo`) that only the server's list and the subscribed channel move forward.
- An offline copy (§2.12) stores that mark too, not only its rows. It may move the mark forward only while the channel
  has been subscribed without a break: name each subscription, keep its name with the copy, and read and write the
  copy in one IndexedDB transaction, or two quick broadcasts lose one.
- A list that follows its newest entry must also follow when older ones slip in before it. An effect that depends only
  on the last id doesn't run then; let it depend on the mark as well.

**Test:** hold the subscription, send in between, and expect the message once, without a reload. Then cut the socket,
let someone else send, send one yourself, and reconnect: both are there, in order. Counter-proof: catch up from the
newest shown, and the other's message stays missing. Check the scroll position in a browser, happy-dom has no layout.
Without any catching up the message was missing from the server's props, never arrived, and was there after a reload; to
see it, send and open the page at the same moment, several times (1 of 7 tries). (laravel-rust 0.5.)

### 2.14 Your own action doesn't wait for its own broadcast

**Symptom:** a page that marks something as seen (missed calls) still shows the counter "1 missed" for two seconds,
though the database already says seen. **Cause:** the frame reloads the counter only when the broadcast comes back
through the queue; a socket that connects later than the queue delivers misses it, and the count stays wrong until the
next visit. **Rule:** update or hide what your own action changed in the page itself; broadcasts are for the other tabs
and devices. Here the page that clears the counter shows none. An E2E check that waits up to 15 s for the counter to
go stays green; look at the screenshot taken right after opening.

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
A browser check that sends `PUT`/`PATCH`/`DELETE` with `fetch` but without `X-Inertia` gets a `302` back, and
`fetch` follows it with the same method onto a `GET` route: `405`, though the change went through. Send the Inertia
headers, or `redirect: 'manual'` and assert the `302` and its `Location`. (laravel-rust 0.4.0, Inertia v3.)

### 3.3 An unticked box and an empty checkbox list send nothing — say it in the form

An HTML/Radix checkbox that isn't ticked is left out of `<Form>` data, and so is `roles[]` when nothing is ticked.
If the server reads "left out" as "unchanged" (it should, `laravel-rust-backend` §4.1), unticking then changes nothing;
if it reads it as "off/none", every JSON or MCP caller that leaves the field out loses rights silently. Fix it in the
form, not in the handler: `<Form transform>` says what is ticked.

**A new record sends everything. A change sends only what differs from what the form showed when it opened:** an
unticked box as `false`, an emptied list as `[]`, the rest not at all.
**Symptom** of sending every shown box on a change: one admin has a form open, another switches the account off, the
first saves a new name, and the account is on again. The form sent `is_active: true`, which nobody had ticked.

```tsx
// What the form showed when it opened: a refused save brings newer props, while the boxes keep their ticks.
const [opened] = useState(() => shown(user)); // { name, email, is_active, roles }

transform={(data) => {
    // An unticked box and an empty list send nothing, so the form says what is ticked.
    const now = { ...data, is_active: 'is_active' in data, roles: sorted(data.roles ?? []) };
    return user ? changed(now, opened) : now;
}}

const same = (a: unknown, b: unknown) => JSON.stringify(a) === JSON.stringify(b);
const changed = (now: Values, opened: Values) =>
    Object.fromEntries(Object.entries(now).filter(([field, value]) => !same(value, opened[field])));
```
Leave a box the form doesn't show out of both sides (hidden is not "off"). What counts as "opened" is §3.7.
**Test:** Vitest, spy on `router.put` and assert the whole object sent: ticked, unticked, emptied list, hidden box,
nothing changed (`{}`). Then the case above: `rerender` with `is_active: false`, rename, save, and expect only the name.
Counter-proofs, each red there: send every box; compare with the current props. In the browser switch the account off
in the database after the form has opened; after the save it is still off (laravel-rust 0.7.0).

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

### 3.5 A notice at the top of a form stays out of sight with `preserveScroll` — and a dialog takes the focus back down

**Symptom:** a form or a confirm dialog sends with `preserveScroll`; the server answers with an error that belongs to
no field (someone else changed the record: an optimistic-lock conflict). The page shows a notice at its top, but the
user stands at the save button far below, on a phone always, and sees nothing happen.
**Cause:** `preserveScroll` keeps the scroll position where the button was. When the request came from a Radix
dialog, closing it hands the focus back to the button that opened it (`onCloseAutoFocus`), which scrolls down again,
even after the notice has scrolled itself into view.
**Rule:** such a notice brings itself into view and takes the focus; a dialog that was confirmed doesn't return the
focus. A cancelled dialog still does.

```tsx
const notice = useRef<HTMLDivElement>(null);
useEffect(() => {
    if (message) {
        notice.current?.scrollIntoView({ block: 'center' });
        notice.current?.focus({ preventScroll: true });
    }
}, [message]);
// <Alert ref={notice} tabIndex={-1} …>

const confirmed = useRef(false);   // set in the dialog's submit
<DialogContent onCloseAutoFocus={(event) => { if (confirmed.current) event.preventDefault(); confirmed.current = false; }}>
```
Prove it in the browser at phone size (390×844): change the record's version in the database, then save at the bottom
and confirm in the dialog by keyboard. After the answer, `scrollY` is 0 (or the notice's top is inside the viewport)
and `document.activeElement` is the notice; Escape on the dialog still returns the focus to its button.

### 3.6 A box says one thing, and a disabled one isn't sent

**Symptom:** saving a form takes away something nobody unticked: a permission given directly, once a role grants it too.
**Cause:** the box was shown ticked and `disabled` because the value was inherited. A browser doesn't send a disabled
control, and the server replaces the whole list with what it gets (`sync_permissions`).
**Rule:** when a list is replaced as a whole, each box shows only what saving writes (the direct value) and stays
usable. Say what comes from elsewhere as text beside it, tied with `aria-describedby`, and name the box with
`aria-labelledby`, so the note isn't part of its name (the idea of spatie's direct and via-role permissions).

```tsx
<Checkbox id={id} name="permissions[]" value={name} defaultChecked={direct.includes(name)}
          aria-labelledby={`${id}-label`} aria-describedby={viaRole ? `${id}-via` : undefined} />
<Label id={`${id}-label`} htmlFor={id}>{label}</Label>
{viaRole && <p id={`${id}-via`} className="text-muted-foreground text-sm">{t('Also through a role')}</p>}
```
Test what the form sends (`new FormData(form).getAll('permissions[]')`), not whether the box is locked; the server
test of security §7.10 stays green when only the form is wrong (laravel-rust-permissions 0.13.1).

### 3.7 "Only what changed" needs the right thing to compare with

Four ways a form that sends only changes (§3.3) still writes back what somebody else changed (laravel-rust 0.7.0):

- **Not the current props.** A refused save brings the record as it is now, but an uncontrolled box keeps its old tick:
  compared with the new props it looks changed by hand. Keep the values the form opened with (`useState(() => …)`), and
  take a new value only into fields the person left alone, mounting those anew by `key`; say in a notice that the
  record changed meanwhile. The server compares under its lock (`laravel-rust-backend` §3.3).
- **What the field can hold, not what the record holds.** An `<input>` drops line breaks, an email input also trims, a
  `<textarea>` turns CRLF into LF. A value set over the API then always looks changed, and a save of another field
  overwrites it. Shape the opened value as the field does: `value.replace(/[\r\n]/g, '')` for an input,
  `value.replace(/\r\n?/g, '\n')` for a textarea. Test a value with `\r\n`, leave it alone, change another field: only
  that one is sent (happy-dom is no judge here, `laravel-rust-testing` §8).
- **Per record.** After "create" redirects to the edit page of the same component, Inertia can keep the component's
  state, and the new record is compared with the empty form. Give the form `key={action}`, or let `<Form>` keep its
  state only on a refusal: `options={{ preserveState: 'errors' }}`. After a save that stays on the page mount it anew
  too, or changing a value back is taken for "unchanged". Check create → redirect → edit once in a browser.
  Test: `rerender` from the empty record
  to the created one shows no notice, and saving sends `{}`.
- **A list with what was shown.** Two people each add a role: the second one's full list takes the first one's away.
  Send `roles` with `roles_seen` (the opened list), and let the server apply what was added and removed.

### 3.8 `useForm({ ...props })` doesn't follow the server

**Symptom:** switching "anyone may register" on makes the server switch "confirm the address" on too. It is stored, but
the page shows that switch off until a reload, and the next save may send it as off.
**Cause:** `useForm` takes its values once, when it mounts; after the save the page has new props and the form its old
data. **Rule:** when saving one value can change another, set the form from the answer:

```tsx
form.put(action, {
    // Inertia then takes these values as the new defaults, so the save button greys out.
    onSuccess: ({ props }) => form.setData((props as unknown as PageProps<'admin/Settings'>).methods),
});
```
**Test:** answer the save with props in which a second switch differs, and expect that switch to show it; counter-proof
without `setData`. In the browser read every switch after the save, not only the one clicked (Inertia 3.11).

## 4. Pagination

`paginate(n)` gives `current_page`, `last_page`, `previous_page_url`, `next_page_url`. A page past the last returns an
empty table — `laravel::abort_if(found.current_page() > found.last_page(), 404)?` yourself. The built-in `links` carry English HTML labels; for
translated apps build the page navigation from the URLs. Always paginate with a fixed `order_by` plus unique
tie-breaker.

## 5. Build and bundle

- **Everything under `resources/js/pages/` becomes a page chunk** — `*.test.tsx`, helpers, stories included.
  Keep tests in `resources/js/tests/`.
- Package pages come in through `laravel <pkg>:ui`, which writes them into `resources/js/pages/vendor/<pkg>` and
  their parts into `resources/js/vendor/<pkg>`. Check them in and don't edit them; Tailwind finds them without an
  `@source` line, and the app's `assert_ui_current` test turns red after `cargo update` until the command ran (see
  `laravel-rust-packages` §1).
- **Tailwind 4 scans everything not git-ignored**, test files included — a test titled "grow" adds `.grow` to the
  shipped CSS. Pin sources: `@import 'tailwindcss' source('.');` (or `source(none)` + `@source …`). Check by
  moving `tests/` away, building, and diffing the CSS.
- Pre-built JS shipped in a crate or repo needs a license file of the bundled packages: Vite 8/Rolldown drops
  `@license` comments when minifying.
- Keep pages small: heavy widgets (`input-otp`, croppers, calendars) in their own lazily loaded chunk; report bundle
  sizes from `npm run build` for each changed page — also for shared chunks (`filters-*.js`) every table page loads.
- **No `lazy()` with `<Suspense>` around a whole page.** A layout that loads its part this way (the packages' table
  around every package page and the sign-in page) shows an empty fallback while the chunk is missing, and React 19
  reveals the content no sooner than 300 ms after that, even when the chunk took 10. Signing out took about 480 ms
  instead of 180, though `inertia:navigate` had come 300 ms earlier. Load the layout together with the page and keep
  `lazy()` for parts inside one:

  ```tsx
  resolve: async (name) => {
      const [page, frame] = await Promise.all([pages[name](), layoutsOf(name)]);
      layouts.set(name, frame);
      return page.default;
  },
  layout: (name) => layouts.get(name),
  ```
  Test: render the layout from `layoutsOf` with a child and expect the child at once, without `await`; with `lazy()` it
  is missing.
- **`vite-plus` and the `vite` alias move together.** The starter pins `vite-plus` exactly and points `vite` (in
  `dependencies` and `overrides`) at `npm:@voidzero-dev/vite-plus-core@<version>`. Raising only `vite-plus`, as a
  grouped bot update does, stops `vp build` with "Expected @voidzero-dev/vite-plus-core@8.4.0, but found
  @voidzero-dev/vite-plus-core@8.3.8001". Read the core version with `npm view vite-plus@<new> dependencies.vite` and
  change all three places in one commit (checked with vite-plus 1.9.0 / core 8.4.0). A new Vite core may regroup
  chunks (8.4 merged the entry's 20 static imports into 2 files of the same size): compare the initial load — the
  entry plus everything it imports statically, from `manifest.json` — not the file count, and check that every page
  is still its own dynamically imported chunk.
- **After a change of the build tool, check the dev server in a browser.** That its ports answer 200 says little. Open
  a page, count the resources from port 5173, append a rule to `resources/css/app.css`, wait until the page shows it,
  and check that a marker set on `window` is still there: then it came without a reload. Restore the file (vite-plus
  1.12).

## 6. Components

### 6.1 Don't mount measuring libraries inside a running transform animation

react-easy-crop measured its container with `getBoundingClientRect` while shadcn's dialog animated `zoom-in-95`: all
sizes too small, never re-measured (ResizeObserver ignores transforms) → saved crop ≠ circle. Render croppers, charts
and virtual lists after `onAnimationEnd`. Radix mounts dialog content one render after opening and keeps it during the
close animation, so a callback ref isn't called again on reopen. Keep the element in state:

```tsx
const [content, setContent] = useState<HTMLDivElement | null>(null);
<DialogContent ref={setContent}>…</DialogContent>
useEffect(() => { if (!content) return; let canceled = false; /* wait for content.getAnimations() */ return () => { canceled = true; }; }, [file, content]);
```
Test three cases: first open, reopen during the close animation, close during the open animation.

### 6.2 shadcn specifics

- Use shadcn components and theme tokens only; no hand-rolled colors or radii, no page-level `max-w-*`.
- `FieldLabel` brings `w-fit` and its own selected-option marker; for radio rows in a list use plain `Label`, and use
  shadcn `RadioGroup` instead of building one.
- `shadcn apply <preset>` writes into `:root`/`.dark` of the main CSS and installs fonts via npm (fails on local
  workspace packages). Run it in a throwaway copy (package.json without local workspace packages, copy
  `vite.config.ts`), then move the blocks under `[data-theme='x']` / `.dark[data-theme='x']`; font variables into the
  theme, not `@theme inline`. `npx shadcn preset decode <code> --json` shows base color, font and radius.
- **A shadcn `Badge` never breaks** (`h-5 whitespace-nowrap overflow-hidden`): in a table on a phone it is cut off, or
  its whole text becomes the column's least width and the table grows past the screen. Give it
  `className="h-auto whitespace-normal"`, and `wrap-anywhere` only for text without a place to break (names,
  addresses), as it breaks ordinary words too. A column hidden on phones whose content matters is repeated under the
  row's name with `md:hidden` and the column's header as a small label. Measure it (testing §9.2).
- `npx shadcn add calendar` asks to overwrite `button.tsx`; answer no (`yes n | npx shadcn add …`) and check the
  diff — `--yes` does not answer that question.
- **A long dialog title runs under the close button.** The button lies over the top right corner, and the title doesn't
  know it. When `showCloseButton` is on, give `DialogContent` `**:data-[slot=dialog-title]:pr-8`, and `SheetContent` the
  same with `sheet-title`; titles take `leading-snug` instead of `leading-none`, or two lines touch. Check with a long
  name in the longest language on a phone.
- **A textarea widens its grid.** *Symptom:* on a phone one long address without spaces pushes every field of the form
  past the edge. *Cause:* shadcn's `Textarea` has `field-sizing-content`, and a grid without columns of its own sizes
  its column by the content. *Rule:* `grid grid-cols-1 … xl:grid-cols-2`, never `grid xl:grid-cols-2` alone. *Test:*
  testing §9.2; counter-proof without `grid-cols-1`.

### 6.3 Closing a panel with `inert` drops the focus onto `<body>`

A self-built panel (module switcher, flyout) that closes by setting `inert` on itself makes its focused element
unfocusable; the browser moves focus to `<body>` and keyboard users start over. Before closing on Escape, if focus is
inside, move it back: to where the keyboard shortcut took it from (remember `document.activeElement` when opening,
use it if still `isConnected`), else to the panel's trigger button. Radix components do this themselves — only
hand-built ones need it. Vitest: focus a field, open by shortcut, Escape → `document.activeElement` is the field; with
nothing focused → the trigger.

### 6.4 Focus indicators: check the merged classes, not the source line

WCAG 2.2 SC 1.4.11 wants 3:1 for a focus indicator against what is next to it, and SC 2.4.7 wants one at all.
shadcn's rhea style draws many focus rings half transparent (`ring-ring/50`, `ring-ring/30`): on a light page that
is about 1.5:1, below 3:1 whatever the token is. Three traps where the source looks fine and the screen doesn't
(checked with shadcn rhea, Tailwind 4, `tailwind-merge` 3):

- **A component inside another brings its own focus ring.** The calendar day is a `Button`; its
  `focus-visible:ring-ring/30` also applies on keyboard focus and is the ring you see, whatever the calendar sets
  with `group-data-[focused=true]/day:ring-ring`. Swapping the calendar's ring changed nothing on screen (measured
  1.54 before and after). Set the same variant the inner component uses (`focus-visible:ring-ring`), so `cn()`
  (tailwind-merge) drops the inner one.
- **`border-0` cancels a solid `border-ring`.** A translucent ring is fine next to a solid border in `--ring`, but
  only if the element has a border width. `border-0` or `border-none` (or tailwind-merge dropping the base `border`
  because a caller passed `border-0`) leaves `focus-visible:border-ring` without effect.
- **An `opacity-0` native control never shows its focus.** react-day-picker's month and year dropdowns are native
  `<select>`s laid invisibly over their label; their outline is invisible too. Draw it on the wrapper:
  `dropdown_root: 'relative … has-focus-visible:ring-[3px] has-focus-visible:ring-ring'`.

Test it where it is composed: a line scan of the sources (translucent `ring-ring/NN` without a solid `border-ring`
under the same variants and no `border-0`) catches the plain cases; for composed ones assert on
`cn(buttonVariants({ variant }))` for every variant and on the rendered element's `className` (calendar day, each
dropdown wrapper). In the browser, compare the same pixels with keyboard focus and without (`:focus-visible` must be
true); 0 changed pixels means no indicator. A field that already has a visible border may change less than 3:1 between
the two states; SC 1.4.11 compares the indicator with its surroundings, the before/after 3:1 is SC 2.4.13 (AAA).

### 6.5 A lazily loaded part whose chunk failed: "try again" must reload the page

**Symptom:** a part of a page loaded with `React.lazy(() => import(..))` (a feature's section, a heavy widget) fails
offline or after a deploy replaced its chunk; an error boundary shows a notice with "Try again". The button drops the
cached `lazy()` and renders anew — and the same `TypeError: Failed to fetch dynamically imported module` comes back at
once, with **no new request** for the chunk. Vitest stays green, because its mocked import is called again.
**Cause:** browsers keep the result of a module import, a failed one included, for the life of the document
(checked in Chromium, Firefox and WebKit). A new `import()` of the same URL never asks the server again. Inertia's
`router.reload()` doesn't help either: it fetches props by XHR, not the chunk.
**Rule:**
- Wrap such a part in an error boundary (a class component with `getDerivedStateFromError`), so the page stays and
  the part shows a translated notice instead of taking the page down.
- "Try again" calls `window.location.reload()`. Vitest: `vi.spyOn(window.location, 'reload')` and assert one call;
  counter-proof without it goes red.
- Prove it in real browsers, not only Vitest: make the server answer 404 for the chunk (move the built file away),
  load the page, put the file back, click; expect a new request with 200 and the part shown. A counter-proof with the
  old retry must keep the notice.
- Don't prove it with Playwright's `route.abort` in **WebKit**: WebKit keeps the aborted load across the reload and
  never asks again, while a real 404 from the server reloads fine. Chromium and Firefox behave the same both ways.
- agent-browser and other browsers with a warm cache serve the chunk from memory (`transferSize` 0) and route
  blocks never apply: test with a fresh profile.

### 6.6 `<audio controls>` is no grid item

Firefox gives the grid row of an `<audio controls>` 150 px, and `self-start` shrinks only the player. Put it into a
block element of its own (`<div><audio controls …/></div>`). In the browser check measure the height of the **row** (40
px instead of 150), not of the player, and do it in Firefox.

### 6.7 A list in a hidden panel has no height

**Symptom:** a chat panel opened later stands at its oldest message. **Cause:** the list was mounted while the panel was
hidden. Its height is 0, so setting `scrollTop` on mount or for a new message does nothing.
**Rule:** scroll again when the list is shown, with a `ResizeObserver`, unless the reader had scrolled up. Ignore scroll
events while `clientHeight` is 0: one still pending when the panel closes arrives with all three values at 0, and
`scrollHeight - scrollTop - clientHeight < 200` then says the reader is at the end.
**Test:** in a browser, open the panel late, not right after the page has loaded; then scroll up, close and open it: it
stays where it was. Counter-proofs: without the observer, and without the check of the height.

### 6.8 A phone's menu closes when a page opens

**Symptom:** on a phone the sidebar stays open over the new page after a tap on one of its links. **Cause:** shadcn's
`Sidebar` is a sheet on a phone, and a persistent layout keeps it mounted across visits, so nothing closes it.
**Rule:** close it once for the whole menu from Inertia's `before` event, not with an `onClick` per link; that also
covers links in a dropdown rendered outside the sidebar.

```tsx
const { setOpenMobile } = useSidebar();

useEffect(() => {
    const stopWatchingVisits = router.on('before', ({ detail: { visit } }) => {
        if (visit.method === 'get' && !visit.async) {
            setOpenMobile(false);
        }
    });
    // Back and forward show a page Inertia kept, without a visit.
    const stopWatchingHistory = router.on('navigate', ({ detail: { type } }) => {
        if (type === 'history') {
            setOpenMobile(false);
        }
    });

    return () => {
        stopWatchingVisits();
        stopWatchingHistory();
    };
}, [setOpenMobile]);
```

`before` also fires for prefetches, `router.reload()` and polls; all of them are `async`, so without `!visit.async` a
`<Link prefetch>` closes the menu before it is tapped. Signing out is a `POST` and leaves it alone. A search that
visits by `GET` closes a menu opened while it was still waiting to send. **Back and forward fire no `before`**, only
`navigate` with `type: 'history'`. Close on that type alone: a background visit fires `navigate` too and would shut the
menu under the finger. The same holds for a dialog in a persistent layout. Test with the real router
(`laravel-rust-testing` §8) and in a browser at 1170×2532, with the browser's back **and** forward; counter-proofs:
without the second listener, and closing on every `navigate` (Inertia 3.12).

## 7. Page-prop types generated from Rust (ts-rs)

Checked with **ts-rs 12.0.1** (feature `serde-compat`), laravel-rust 0.3.0 and laravel-rust-wayfinder 0.3.5. Applies to any generator built on ts-rs,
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

### 7.2 `Timestamp` and `Decimal`: `#[laravel_rust_wayfinder::typescript]` writes them

`laravel::time::Timestamp` (jiff 1) and `laravel::numeric::Decimal` have no `TS`; ts-rs's `jiff-impl` is for jiff 0.2,
so don't enable it. Both serialize as text. From **laravel-rust-wayfinder 0.3.1** on, a prop type of your own takes
`#[laravel_rust_wayfinder::typescript]` in place of `#[derive(TS)]`, and the attribute writes `#[ts(as = "String")]`
on every such field for you, inside `Option`, `Vec` and maps too:

```rust
#[laravel_rust_wayfinder::typescript]
#[derive(Serialize)]
struct ListedNote {
    title: String,
    updated_at: Timestamp,           // updated_at: string
    archived_at: Option<Timestamp>,  // archived_at: string | null
}
```
- The attribute knows the types **by name** and has the compiler confirm each one: an own type named `Timestamp` or
  `Decimal` is a compile error until you describe it with `#[ts(as = "..")]`.
- **An alias hides the name** (`type When = Timestamp`): the field stays ts-rs's and fails to compile as before. Name
  the type itself, or mark the field.
- A field that already says how it is written (`#[ts(as)]`, `#[ts(type)]`, `#[serde(with)]`,
  `#[serde(serialize_with)]`) is left alone: a timestamp sent as seconds stays yours to type.
- `laravel::str::Uuid` is `string` everywhere, with or without the attribute.
- Directly on a `#[derive(Page)]` struct a `Timestamp` field doesn't work (the page takes no `#[ts(..)]`): put it in
  such a type.
- Moving an app over changes nothing in `pages.ts` (checked in a real app: `wayfinder:generate` reported it unchanged).
  Fields with `#[ts(as)]` that are no timestamp (a stored locale, a list of lifetimes) keep theirs.

Before 0.3.1, or for a type that still derives `TS` by hand, keep `#[ts(as = ..)]`, never `#[ts(type = ..)]`:

```rust
#[derive(Serialize, TS)]
struct TwoFactor {
    #[ts(as = "Option<String>")]   // string | null — checked by the compiler
    since: Option<Timestamp>,
}
```
`#[ts(type = "string")]` on an `Option<Timestamp>` writes `string` — silently wrong, the JSON sends `null`.
`i64`/`u64` need `Config::with_large_int("number")`, or ts-rs writes `bigint` (wayfinder writes `number` itself).

### 7.3 Names the generator writes itself collide with yours

A generated file that also declares fixed helpers (a component → props map, `PageProps`, `SharedData`) clashes with
the app's own types of the same name, such as an app's own `Pages` type for pagination. `tsc` then reports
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

- [ ] Every changing action flashes a translated toast; asserted on the followed page; shown from the `flash` event, so deferred props don't repeat it.
- [ ] No `inertia::flash` before Inertia's middleware; raw flash key only as a documented deviation with one helper.
- [ ] A record deleted meanwhile leads Inertia requests back to its list with a toast; plain GET stays 404.
- [ ] A page that can end while open redirects its readers (partial reload too), and leaves only once.
- [ ] A page fed by a channel catches up on every `subscription_succeeded`, from the last item without a gap.
- [ ] DOM state from props updates on `navigate` **and** `success`; the user's settings only from an answer with the
      whole page, checked after "Back".
- [ ] Prefetched pages forgotten after every non-GET visit, interrupted ones included, in one place.
- [ ] No `lazy()` with `<Suspense>` around a whole page; layouts load with the page.
- [ ] Lists in panels that open later stand at the right place, checked in a browser.
- [ ] Text keys typed from `lang/de.json`; a typo fails `types:check`.
- [ ] No page prop shadows a shared prop the root view reads.
- [ ] Shared props skipped for `wants_json()`; the root view reads no shared prop unguarded; both ways tested.
- [ ] No `prefetch` on links whose visit has a server side effect.
- [ ] Pages with a stricter `Referrer-Policy` are left by full page loads only (plain links, 409 redirects).
- [ ] Behind a proxy, 502/504 count as no connection (Inertia `onHttpException`, service worker); the app's own 500/503 stay visible.
- [ ] No text only the server says in the shared `translations`; checked on a guest's page.
- [ ] Secrets not in `useForm` defaults, not in props that stay in history.
- [ ] A new record sends every shown box and list; a change only what differs from the values the form opened with
      (`false`, `[]`), hidden boxes not at all; an account switched off meanwhile stays off (§3.3, §3.7).
- [ ] The opened values are shaped like their fields (line breaks), and the form is keyed by the record (§3.7).
- [ ] A form whose save can change other values is set from the answer's props (§3.8).
- [ ] Grids with a textarea have `grid-cols-1`; dialog and sheet titles keep clear of the close button (§6.2).
- [ ] No box is `disabled` to show an inherited value; what comes from elsewhere is a note beside it (§3.6).
- [ ] A phone's menu closes on a link and on back and forward, not on background visits (§6.8).
- [ ] Badges in tables break (`h-auto whitespace-normal`); measured at phone width.
- [ ] No native date inputs; calendar months, weekdays and labels in the app's language; calendar lazily loaded.
- [ ] Hand-built panels give focus back on Escape.
- [ ] A notice that belongs to no field scrolls itself into view and takes the focus; a confirmed dialog doesn't take it back.
- [ ] Focus rings solid in --ring, or next to a solid border that has a width; composed components (Button in a calendar, `opacity-0` selects) checked with merged classes and by pixels.
- [ ] Lazily loaded parts sit in an error boundary; "try again" reloads the page; proven in real browsers with a server 404.
- [ ] Out-of-range pages 404; page navigation translated.
- [ ] No tests under `pages/`; Tailwind sources pinned; bundle sizes reported.
- [ ] `vite-plus` raised together with its `vite-plus-core` alias (dependency and override); initial load compared.
- [ ] Prop types with ts-rs: no serde attribute from the §7.1 table without its `#[ts(..)]` twin; own prop types with `#[laravel_rust_wayfinder::typescript]` (wayfinder ≥ 0.3.1) instead of a hand-written `#[ts(as = "String")]` per timestamp; no alias in front of `Timestamp`/`Decimal`.
- [ ] Generated prop types checked against real responses pasted as `satisfies` literals (§7.4), per permission level.
- [ ] An offline copy by service worker (§2.12): build files matched with `ignoreVary`, loaded files reported by
      `PerformanceObserver`, messages only to the own registration's `activated` worker, no page fetched by the
      worker, the opened address from the navigation entry; proven with the server stopped and after a new build.
- [ ] Encrypted history tested over HTTPS or `localhost` only.
- [ ] What the own action changed is updated in the page, not after its broadcast (§2.14); a phone's menu closes on
      a `GET` visit that isn't `async` (§6.8).
- [ ] Code readable for people: domain names, short steps, framework forms, comments only for the why.
