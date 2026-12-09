# Turbo Frames & Turbo Streams

Use **Turbo Frames** when an interaction belongs to one self-contained region (inline editing, tabbed panels, lazy widgets, modals). Use **Turbo Streams** when one action needs to update multiple regions on the page or push real-time changes over SSE/WebSockets.

---

## Part 1: Turbo Frames (`<turbo-frame>`)

A `<turbo-frame>` scopes link clicks and form submissions inside it so only the element with the matching `id` in the server response replaces the frame's content.

```html
<turbo-frame id="message_1">
  <p>Hello world</p>
  <a href="/messages/1/edit">Edit</a>
</turbo-frame>
```
When the server responds to `/messages/1/edit` (even with a full HTML page), Turbo extracts `<turbo-frame id="message_1">...</turbo-frame>` and swaps it in.

### Core Frame Patterns
- **Lazy loading:**
  ```html
  <turbo-frame id="notifications" src="/notifications" loading="lazy">
    <p>Loading...</p>
  </turbo-frame>
  ```
  - `loading="lazy"` waits until the frame enters the viewport (`IntersectionObserver`). Default is `"eager"`.
  - **Important:** Do **not** include `src="..."` on the `<turbo-frame>` returned by `/notifications` unless you intentionally want it to trigger another fetch.
- **Breaking out of a frame (navigate whole page):**
  - Default for everything inside the frame: `<turbo-frame id="nav" target="_top">`
  - Per link, form, or submit button: `<a href="/login" data-turbo-frame="_top">Sign in</a>`
  - From the server response `<head>`: `<meta name="turbo-visit-control" content="reload">` forces a full browser reload (useful for expired sessions redirecting to login).
- **Targeting another frame (from inside or outside):**
  ```html
  <a href="/messages/1" data-turbo-frame="detail_pane">View</a>
  <form action="/search" data-turbo-frame="results">...</form>
  <button type="submit" formaction="/preview" data-turbo-frame="preview_pane">Preview</button>
  ```
- **Promoting frame navigation to URL history:**
  Add `data-turbo-action="advance"` (or `"replace"`) on `<turbo-frame>`, `<a>`, `<form>`, or submitter. Updates the browser URL, pushes/replaces history, and updates `frame.src`.
- **Morphing a frame on reload/refresh:**
  `<turbo-frame id="stats" src="/stats" refresh="morph">` morphs children instead of replacing them on `frame.reload()` or Turbo 8 page refreshes.
- **Other attributes & state:**
  - `disabled`: prevents frame loading/navigation.
  - `autoscroll` (with optional `data-autoscroll-block="start|center|end|nearest"` and `data-autoscroll-behavior="auto|smooth"`): scrolls frame into view after load.
  - `recurse="other_frame_id"`: if the response lacks the target frame, follows `other_frame_id`'s `src` recursively to find it.
  - Auto-managed attributes while loading: `busy` and `aria-busy="true"` (use CSS `turbo-frame[busy] { opacity: 0.6; }`); `complete` once loaded.
- **JS API:** `frame.reload()` returns a `Promise`; `frame.loaded` is a `Promise` for the current navigation.

### Handling Missing Frames (`turbo:frame-missing`)
If the response lacks `<turbo-frame id="...">`, Turbo writes `"Content missing"` into the frame and throws `TurboFrameMissingError`. Intercept it to follow redirects or show an error:
```js
document.addEventListener("turbo:frame-missing", (event) => {
  const { response, visit } = event.detail
  event.preventDefault()
  visit(response.url) // or visit(response) to render the full response
})
```

### Returning a Turbo Stream from a Frame
If a form (or a GET link/form with `data-turbo-stream`) inside a frame receives `Content-Type: text/vnd.turbo-stream.html`, Turbo intercepts the response and executes the `<turbo-stream>` actions across the page—no matching `<turbo-frame>` is required in the response.

---

## Part 2: Turbo Streams (`<turbo-stream>`)

Turbo Streams deliver DOM mutations as HTML `<turbo-stream>` elements wrapping a `<template>`.

```html
<turbo-stream action="append" target="messages">
  <template>
    <div id="message_42">New message</div>
  </template>
</turbo-stream>
```

### The 8 Built-in Actions

| Action | Payload `<template>`? | Behavior |
|---|---|---|
| `append` | Yes | Appends template children to target(s). |
| `prepend` | Yes | Prepends template children to target(s). |
| `before` | Yes | Inserts template children immediately before target(s). |
| `after` | Yes | Inserts template children immediately after target(s). |
| `replace` | Yes | Replaces target element (`replaceWith`, or morphs if `method="morph"`). |
| `update` | Yes | Replaces innerHTML of target (or morphs children if `method="morph"`). Keeps listeners on the container element itself. |
| `remove` | No | Removes target element(s). |
| `refresh` | No | Triggers a page refresh (`method="morph"\|"replace"`, `scroll="preserve"\|"reset"`, `request-id="..."`). |

**Key stream behaviors:**
- **Single vs. multiple targets:** Use `target="dom_id"` (matches `getElementById`) OR `targets=".css-selector"` (matches `querySelectorAll`), never both.
- **Automatic ID deduplication:** `append`, `prepend`, `before`, and `after` automatically remove any existing direct child (for `append`/`prepend`) or sibling (for `before`/`after`) sharing the same `id` as a top-level element in `<template>` before inserting.
- **Focus & permanent preservation:** Preserves `document.activeElement` (by `id`), focuses the first `[autofocus]` element if focus isn't elsewhere, and respects `data-turbo-permanent` elements inside `<template>`.
- **Inline `<turbo-stream>` tags:** Inserting `<turbo-stream>` elements anywhere in normal HTML or frame responses executes them immediately and removes them from the DOM.

### Triggering Stream Responses over HTTP
- **Non-GET `<form>` submissions** automatically include `Accept: text/vnd.turbo-stream.html, text/html, application/xhtml+xml`.
- **GET forms and `<a>` links** only request streams if annotated with `data-turbo-stream`:
  ```html
  <a href="/messages/more?page=2" data-turbo-stream>Load more</a>
  ```
- Multiple `<turbo-stream>` elements can be concatenated in one `text/vnd.turbo-stream.html` response to update a list, counter, empty state, and flash banner together.

### Real-Time Streams (SSE, WebSockets, Custom Sources)
1. **Built-in `<turbo-stream-source>` element:**
   - Uses `WebSocket` when `src` starts with `ws:`/`wss:`, otherwise `EventSource` (SSE).
   - **Mount inside `<body>`, not `<head>`**, so Turbo Drive swaps connect and disconnect subscriptions as the user navigates:
     ```html
     <body>
       <turbo-stream-source src="/events/room/42"></turbo-stream-source>
       ...
     </body>
     ```
2. **Custom transport (e.g., ActionCable, Laravel Echo/Pusher, custom WS):**
   Register a source object that dispatches `MessageEvent`s (or call `Turbo.renderStreamMessage(html)` directly):
   ```js
   import * as Turbo from "@hotwired/turbo"

   // Option A: Custom stream source
   const source = new EventTarget()
   Turbo.connectStreamSource(source)
   socket.on("turbo-stream", (html) => {
     source.dispatchEvent(new MessageEvent("message", { data: html }))
   })
   // Later: Turbo.disconnectStreamSource(source)

   // Option B: Direct rendering
   Turbo.renderStreamMessage(htmlString)
   ```
3. **Self-refresh suppression:** Turbo sends `X-Turbo-Request-Id: <uuid>` on every fetch request. When broadcasting `<turbo-stream action="refresh" request-id="...">` with that same ID, the originating tab skips the redundant refresh while other tabs refresh (debounced at 150ms).

### Custom Stream Actions
Extend `Turbo.StreamActions` to run custom client behavior from a stream message (no `<template>` or `target` required unless your action uses them):
```js
import * as Turbo from "@hotwired/turbo"

Turbo.StreamActions.consoleLog = function () {
  // `this` is the <turbo-stream> element
  // Helpers: this.targetElements, this.templateContent, this.getAttribute(...)
  console.log(this.getAttribute("message"))
}
```
```html
<turbo-stream action="consoleLog" message="Saved!"></turbo-stream>
```
Or intercept individual streams via `turbo:before-stream-render` on `document` (cancelable, or override `event.detail.render = async (streamElement) => { ... }`).
