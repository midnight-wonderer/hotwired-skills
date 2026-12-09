---
name: hotwire-user
description: Guide for building interactive web applications with Hotwire (Turbo and Stimulus). Use this skill whenever the user asks to implement, debug, or wire up Turbo Drive, Turbo Frames, Turbo Streams, Page Refreshes/morphing, Stimulus controllers (actions, targets, values, CSS classes, outlets), or HTML-over-the-wire UI features like modals, inline editing, real-time updates, and progressive enhancement—even if they do not explicitly mention "Hotwire."
---

# Hotwire User Guide (Turbo + Stimulus)

Build server-rendered web applications by sending HTML with **Turbo** and layering client behavior with **Stimulus**.

## Pick the Right Tool

Start with the simplest layer that solves the UI goal:

| Goal | Tool | How it works |
|---|---|---|
| Fast full-page navigation & form submits | **Turbo Drive** | Intercepts same-origin links/forms, swaps `<body>`, merges `<head>` |
| Re-render current page without losing scroll/DOM state | **Page Refreshes (Morphing)** | Diffs/morphs DOM instead of replacing `<body>` on same-URL refreshes |
| Scoped page region, inline edit, tab panel, modal, lazy section | **Turbo Frames** (`<turbo-frame>`) | Scopes navigation and form responses to one matching frame ID |
| Update multiple parts of the page from one request or push | **Turbo Streams** (`<turbo-stream>`) | Targets DOM IDs or CSS selectors via 8 actions (`append`, `replace`, etc.) |
| Client-side behavior, timers, widgets, custom UI state | **Stimulus** (`data-controller`) | Attaches JS behavior to HTML elements via `data-*` attributes |

Prefer Turbo Frames or Streams before writing custom `fetch` + DOM manipulation in Stimulus. Use Stimulus when behavior is purely client-side (dropdowns, copy buttons, debouncing, third-party widgets) or to coordinate Turbo events (like closing a modal after a successful form submit).

## Minimal Client Setup

```js
// Turbo (side-effect import if not calling Turbo.* APIs, or namespace import)
import * as Turbo from "@hotwired/turbo"

// Stimulus
import { Application } from "@hotwired/stimulus"
import ModalController from "./controllers/modal_controller"

window.Stimulus = Application.start()
Stimulus.register("modal", ModalController)
```

Or without a bundler via `<script type="module">` importing `@hotwired/turbo` and `@hotwired/stimulus` from a CDN.

## Task Router (Read Only What You Need)

- **Page navigation, form UX, confirmations, caching/previews, prefetching, or Morphing Page Refreshes** → Read [drive-and-forms.md](references/drive-and-forms.md)
- **Scoped regions (`<turbo-frame>`), lazy loading, breaking out, `<turbo-stream>` updates, SSE/WebSockets, or custom stream actions** → Read [frames-and-streams.md](references/frames-and-streams.md)
- **Server route/handler responses (`303`, `422`, `Accept: text/vnd.turbo-stream.html`, `Turbo-Frame` header, `Vary`, CSRF, flashes, broadcasts)** → Read [backend-contract.md](references/backend-contract.md)
- **Writing Stimulus controllers (naming, lifecycle, `data-action`, modifiers, `event.params`, targets, CSS classes)** → Read [stimulus-controllers.md](references/stimulus-controllers.md)
- **Passing backend data to Stimulus (`values`), cross-controller communication (`outlets`, `dispatch`), async `fetch`, and Turbo+Stimulus patterns** → Read [stimulus-state-and-comms.md](references/stimulus-state-and-comms.md)

## High-Impact Rules (Why Things Commonly Break)

1. **Non-GET Drive forms cannot return plain `200 OK` HTML.** A `POST`/`PUT`/`PATCH`/`DELETE` form outside a `<turbo-frame>` must return a `303 See Other` redirect, `422` (or `4xx`/`5xx`) with the re-rendered form, or `200` with `Content-Type: text/vnd.turbo-stream.html`. Returning `200 OK` HTML throws a Turbo error.
2. **Expect Stimulus `connect()` to run more than once.** Turbo Drive caches page snapshots and restores previews, and DOM moves/updates detach and reattach nodes. Store state in DOM attributes (`values` / `classes`), not JS instance fields, and tear down timers, listeners, and pending `fetch` requests in `disconnect()`.
3. **Morphing preserves existing nodes.** When using `turbo-refresh-method="morph"`, Stimulus `connect()` will not re-run on preserved elements, while `[name]ValueChanged` *does* fire if data attributes change. Add `data-turbo-permanent` (with a unique `id`) to skip morphing stateful widgets or inputs.
4. **Watch HTML casing in Stimulus.** Target names are **`camelCase`** in both JS and HTML (`data-search-target="errorMessage"`), whereas controller identifiers, values, classes, and action params are **`kebab-case`** in HTML (`data-search-max-items-value="10"`) and `camelCase` in JS (`this.maxItemsValue`).
5. **Mark transient UI `data-turbo-temporary`.** Flash banners or toasts inside `<body>` will otherwise be saved into Turbo's snapshot cache and replay on Back/preview visits.
