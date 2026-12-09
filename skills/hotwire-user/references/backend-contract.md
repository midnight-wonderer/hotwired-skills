# Backend HTTP & HTML Contract (Backend-Agnostic)

Turbo relies on standard HTTP semantics and headers rather than client-side JSON APIs. Any backend (Node, Python, Go, PHP, Ruby, etc.) works seamlessly when its endpoints follow these contracts.

## 1. Content Negotiation (`Accept` Header)

- On non-GET `<form>` submissions (and on `GET` forms or `<a>` links with `data-turbo-stream`), Turbo prepends `text/vnd.turbo-stream.html` to the `Accept` header.
- **How handlers should respond:**
  - If the request accepts `text/vnd.turbo-stream.html` and you want partial updates without navigation: return `200 OK` with `Content-Type: text/vnd.turbo-stream.html` and one or more `<turbo-stream>` elements.
  - Otherwise (plain browser request, or when a full navigation/redirect is intended): return a standard `303 See Other` redirect.
  - Keep a redirect override option (e.g., form/query param) if a form is reused in both a modal/stream flow and a dedicated page where redirecting after save makes more sense.

## 2. Redirects & Validation Status Codes (Critical)

| Outcome | Required Status | Body / Target | Why |
|---|---|---|---|
| Non-GET form success (HTML flow) | **`303 See Other`** | `Location: /target` | `302` can preserve the POST/PATCH/DELETE method on fetch redirects; `200 OK` HTML throws a Turbo Drive error on non-GET forms. |
| Validation failure (4xx) | **`422 Unprocessable Content`** | Re-rendered HTML containing the `<form>` and field errors | Traditional `302` redirect "back" breaks forms inside modals/frames (which vanish on GET). Turbo renders `422` bodies in-place without changing the URL. |
| Server/auth error | `4xx` / `5xx` | Error page or login redirect | `5xx` renders via Turbo's error renderer and clears snapshot cache. |

**Note on `422` inside `<turbo-frame>`:** Return the `<turbo-frame id="...">` containing the form and errors with status `422`. Turbo updates only that frame while leaving any outer modal open.

## 3. Handling the `Turbo-Frame` Header

Turbo sends `Turbo-Frame: <frame_id>` on every request initiated inside or targeting a `<turbo-frame>`.

- **Scoped fragments:** You may return just the matching `<turbo-frame id="...">...</turbo-frame>` fragment (faster) or a full HTML layout containing that frame (still works; Turbo extracts the matching ID).
- **Dynamic frame IDs:** Reusable partials (like a confirmation delete view or shared modal) can read the incoming `Turbo-Frame` header and echo it as `<turbo-frame id="<header-value>">` so the same endpoint works inside any caller's frame.
- **Do NOT overwrite "previous URL" session state:** Lazy-loaded frames fire `GET` requests that carry `Turbo-Frame`. Exclude requests with `Turbo-Frame` from any server-side "last visited page / redirect back" tracker.
- **HTTP Caching (`Vary`):** If an endpoint returns different HTML depending on `Turbo-Frame` or `Accept` (e.g., fragment vs full page, or stream vs redirect) behind a CDN or reverse proxy, **always** send:
  ```http
  Vary: Turbo-Frame, Accept
  ```
  Otherwise proxies can serve a bare fragment or stream to a full-page browser request.

## 4. Multiple `<turbo-stream>` Elements & DOM IDs

A single `text/vnd.turbo-stream.html` response can concatenate multiple `<turbo-stream>` blocks:
```html
<turbo-stream action="append" target="comments">
  <template><li id="comment_99">Great post!</li></template>
</turbo-stream>

<turbo-stream action="update" target="comments_count">
  <template>14</template>
</turbo-stream>

<turbo-stream action="remove" target="comments_empty_state"></turbo-stream>

<turbo-stream action="append" target="notifications">
  <template><div class="toast" data-turbo-temporary>Comment added.</div></template>
</turbo-stream>
```
**DOM ID convention:** Give persisted entities predictable IDs (`comment_99`, `article_42`) and use a distinct prefix for unsaved/create containers (`create_comment` or `new_comment_form`) so new-record forms never collide with persisted records.

## 5. Flash Messages & Transient Notifications

- **After `303` redirect:** Standard session flash works normally—just mark the rendered alert container with `data-turbo-temporary` so Turbo Drive does not cache it and replay it on Back/preview visits.
- **In `text/vnd.turbo-stream.html` responses:** No redirect happens, so session flashes stay stuck until the next page load. Instead, append/update a notification `<turbo-stream>` directly in the stream response (still with `data-turbo-temporary`).

## 6. CSRF Protection

- Include `<meta name="csrf-token" content="...">` (and optionally `<meta name="csrf-param" content="...">` if cookie-based) in `<head>`. Turbo automatically reads it and sends `X-CSRF-Token` on non-GET `fetch` submissions.
- Keep standard hidden CSRF `<input>` fields inside `<form>` elements too, so forms with `data-turbo="false"` or progressive-enhancement fallbacks still work without JS.

## 7. Real-Time Broadcasting & `X-Turbo-Request-Id`

- **Echo `X-Turbo-Request-Id` on refresh broadcasts:** Turbo sends `X-Turbo-Request-Id: <uuid>` on requests. When broadcasting `<turbo-stream action="refresh" request-id="<uuid>">` to connected clients, echoing that ID prevents the originating browser tab from needlessly refreshing itself.
- **Avoid double updates for the actor:** Return the HTTP `<turbo-stream>` directly to the submitting user for immediate UI feedback, and broadcast WebSocket/SSE updates only to *other* subscribers (or use `request-id` suppression on `refresh` broadcasts).
- **DB transaction timing:** Trigger async/queued stream broadcasts **after** the database transaction commits, so background workers don't render stale or uncommitted state.
- **Creation broadcasts:** Clients can't subscribe to `item_99` before item 99 exists—broadcast `append`/`prepend` streams for newly created records on a parent or collection channel (e.g., `board_5` or `items`).
