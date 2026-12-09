# Turbo Drive, Forms, Caching & Page Refreshes

Use Turbo Drive for fast full-page navigation and form submissions, and Page Refreshes (morphing) when re-rendering the current page while keeping scroll position and client DOM state intact.

## 1. Link & Form Interception

Turbo Drive intercepts same-origin `<a>` clicks and `<form>` submissions automatically.

- **Disable on an element or subtree:** `data-turbo="false"` on `<a>`, `<form>`, submitter, or an ancestor. Re-enable a child subtree with `data-turbo="true"`.
- **Disable globally (opt-in mode):**
  ```js
  Turbo.session.drive = false // links/forms now require data-turbo="true"
  // Or for forms only: "on" (default) | "optin" | "off"
  Turbo.config.forms.mode = "optin"
  ```
- **Scope to a subpath:** `<meta name="turbo-root" content="/app">` in `<head>`. Links outside `/app` trigger full browser loads.
- **Force full reload for a specific target page:** Put `<meta name="turbo-visit-control" content="reload">` in that page's `<head>` (also breaks out of `<turbo-frame>`).
- **Automatic opt-outs:** Cross-origin URLs, `<a download>`, `target` other than `_self` (or `formtarget`), `method="dialog"`, `contenteditable` elements, modifier clicks, and static/binary file extensions listed in `Turbo.config.drive.unvisitableExtensions` (`.pdf`, `.zip`, `.png`, `.json`, `.csv`, etc. — note `data-turbo="true"` cannot override unvisitable extensions; add a trailing `/` if a path intentionally ends with a dot segment).

## 2. History & Visit Actions

- `data-turbo-action="advance"` (default): pushes a new history entry (`pushState`).
- `data-turbo-action="replace"`: replaces the current history entry (`replaceState`). Useful for filter/sort forms or redirecting back to the current screen.
- Navigating to the **same URL** automatically uses `replace` to avoid duplicate history entries.
- Programmatic navigation:
  ```js
  Turbo.visit("/projects/42", { action: "replace" })
  // Never pass action: "restore" manually (reserved for Back/Forward)
  ```

## 3. Non-GET Links, Confirmations & Form UX

### Non-GET Links & Confirm Dialogs
Prefer real `<form method="post">` elements for mutations (better accessibility and non-JS fallback). Where a link is unavoidable:
```html
<a href="/items/1" data-turbo-method="delete" data-turbo-confirm="Delete this item?">Delete</a>
```
**Caveat:** `data-turbo-confirm` only triggers on `<form>`, form submitters (`<button>` / `<input type="submit">`), or `<a>` tags that **also** have `data-turbo-method` (or `data-turbo-stream`). A plain GET `<a href="..." data-turbo-confirm="...">` is *not* intercepted for confirmation; add `data-turbo-method="get"` or use a form if a GET needs confirmation.

Custom async confirmation dialog (e.g., styled modal returning a `Promise` resolving to a boolean):
```js
Turbo.config.forms.confirm = (message, formElement, submitter) => {
  return showCustomConfirmModal(message)
}
```

### Submit Feedback & Programmatic Submission
- Turbo automatically sets `disabled` on the submitter (configurable via `Turbo.config.forms.submitter = "disabled" | "aria-disabled"`) and `aria-busy="true"` on `<form>` and `<html>` while submitting.
- Swap submit button text during submission:
  ```html
  <button type="submit" data-turbo-submits-with="Saving...">Save</button>
  ```
- To submit a form from JS (e.g., auto-submit on change) so Turbo intercepts it, call `form.requestSubmit()`, **never** `form.submit()`.

### Expected Form Responses (Summary)
- **Success:** Redirect with `303 See Other` (or return `text/vnd.turbo-stream.html`).
- **Validation error:** Return `422 Unprocessable Content` with re-rendered form HTML in the body; Turbo renders errors in-place without changing the URL.
- **Plain `200 OK` HTML on a non-GET Drive form** throws `Error("Form responses must redirect to another location")`. (GET forms and `<turbo-frame>` forms *can* return `200 OK` HTML.)

## 4. Caching, Previews, Permanent & Temporary Elements

Turbo keeps an LRU cache of 10 page snapshots (`cloneNode(true)`—DOM listeners and JS memory are stripped; `<input type="password">` values are cleared).
- **Back/Forward (`restore`)** loads from cache immediately if present.
- **Forward visits (`advance`/`replace`)** show the cached snapshot as a **preview** (`<html data-turbo-preview>`) while fetching the fresh page.

Manage what enters the cache:
- **Exclude transient elements (toasts, alerts, open dropdowns):** Add `data-turbo-temporary` so Turbo strips them before caching.
- **Clean up widgets before snapshot:** Listen for `turbo:before-cache` on `document`.
- **Keep stateful DOM nodes across visits (audio player, map, unsaved widget):**
  ```html
  <div id="audio-player" data-turbo-permanent>...</div>
  ```
  Must have a unique `id`. Turbo transfers the live DOM node (with listeners and JS state) into the new page if the matching `id` exists.
- **Per-page cache control in `<head>`:**
  - `<meta name="turbo-cache-control" content="no-preview">` — skips preview flash, keeps Back/Forward cache.
  - `<meta name="turbo-cache-control" content="no-cache">` — disables caching entirely (e.g., sensitive banking/checkout pages).
- **Clear cache in JS** (e.g., on sign-out): `Turbo.cache.clear()`.

## 5. Prefetching & Preloading

- **Hover prefetching** is enabled by default in Turbo 8 (triggers 100ms after `mouseenter`; cached for 10s, configurable via `<meta name="turbo-prefetch-cache-time" content="10000">`). Sends `X-Sec-Purpose: prefetch`.
  - Disable globally: `<meta name="turbo-prefetch" content="false">`.
  - Disable on a link/container: `data-turbo-prefetch="false"` (especially on expensive endpoints or actions with side effects, though non-GET/confirm links are skipped automatically).
  - Cancel dynamically: `event.preventDefault()` on `turbo:before-prefetch`.
- **Eager preloading** on page load: `<a href="/dashboard" data-turbo-preload>` (ignored for cross-origin, framed links, `data-turbo-stream`, or non-GET).

## 6. `<head>` Assets, `<script>` Tags, Progress Bar & View Transitions

- `data-turbo-track="reload"` on `<link>` / `<script>` in `<head>`: triggers a full page reload when the asset's outerHTML (e.g., fingerprinted URL) changes between visits (`nonce` is ignored in comparison).
- `data-turbo-track="dynamic"` on `<link>` / `<style>` in `<head>`: removes the tag when absent on the next page.
- `<script>` in `<head>` runs only when newly added; `<script>` in `<body>` re-evaluates on every visit unless marked `data-turbo-eval="false"`.
- **Progress bar:** `.turbo-progress-bar` appears after 500ms by default (`Turbo.config.drive.progressBarDelay = 200`, or hide via `.turbo-progress-bar { visibility: hidden; }`).
- **View Transitions:** Add `<meta name="view-transition" content="same-origin">` to `<head>` on both pages. Style directionally using `html[data-turbo-visit-direction="forward"]` / `"back"`.

## 7. Page Refreshes with Morphing (Turbo 8)

Instead of replacing `<body>`, Turbo can morph the current DOM to match the fresh HTML—preserving focus, open dialogs/details, CSS transitions, and Stimulus controller instances.

Add to `<head>`:
```html
<meta name="turbo-refresh-method" content="morph">
<meta name="turbo-refresh-scroll" content="preserve">
```

**When morphing runs:** On a **page refresh**—either a `replace` visit to the **same pathname** (e.g., form submit redirecting `303` back to the same page) or a `<turbo-stream action="refresh">` broadcast.

### Morphing Rules & Gotchas
- **Exclude elements from morphing:** Add `data-turbo-permanent` (with an `id`). Turbo skips the element, its attributes, and its children.
- **Lazy/external `<turbo-frame>` during a page refresh:** Add `refresh="morph"` and `src="/..."` to `<turbo-frame id="sidebar" src="/sidebar" refresh="morph">`. On page refresh, Turbo reloads that frame and morphs its children instead of overwriting it from the outer page (unless nested inside `[data-turbo-permanent]`). Calling `frame.reload()` also morphs when `refresh="morph"` is set.
- **Stimulus lifecycle:** Preserved elements do **not** trigger `disconnect()`/`connect()` during a morph, but `[name]ValueChanged` callbacks *do* run if `data-*-value` attributes changed.
- **Morph events:** `turbo:morph`, `turbo:before-frame-morph` (on `<turbo-frame>`), `turbo:before-morph-element` (cancelable to skip morphing a node), `turbo:before-morph-attribute` (cancelable to keep an attribute), and `turbo:morph-element`.

## 8. Key Drive Events

| Event | Target | Cancelable | Notes / `event.detail` |
|---|---|---|---|
| `turbo:click` | `<a>` | Yes | `{ url, originalEvent }`. Cancel to bypass Turbo. |
| `turbo:before-visit` | `documentElement` | Yes | `{ url }`. Not fired on `restore`. |
| `turbo:before-cache` | `documentElement` | No | Clean up transient DOM/state before snapshot. |
| `turbo:before-render` | `documentElement` | Yes | `{ newBody, isPreview, resume, render }`. |
| `turbo:load` | `documentElement` | No | `{ url, timing }`. Fires on initial load + every visit. |
| `turbo:submit-start` | `<form>` | No | `{ formSubmission }` (call `.stop()` to abort). |
| `turbo:submit-end` | `<form>` | No | `{ formSubmission, success, fetchResponse?, error? }`. |
| `turbo:before-fetch-request` | form / frame / `<a>` / doc | Yes | `{ fetchOptions, url, resume }`. Pause + inject headers (e.g. `Authorization`). |
