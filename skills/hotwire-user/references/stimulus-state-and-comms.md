# Stimulus State, Cross-Controller Communication & Turbo Integration

## 1. Passing Backend Data & Managing State (Values)

Use the Values API to pass server-rendered variables (URLs, IDs, flags, initial counts, JSON config) into Stimulus and persist UI state in the DOM across Turbo Drive snapshots.

```js
// slideshow_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = {
    index: { type: Number, default: 0 },
    url: String,
    autoplay: Boolean,
    tags: Array,
    options: Object
  }

  // Runs automatically on initial value/default AND whenever data-slideshow-index-value changes
  indexValueChanged(value, previousValue) {
    this.showSlide(value)
  }

  next() {
    this.indexValue++ // writes updated attribute back to DOM and triggers indexValueChanged
  }
}
```
```html
<div data-controller="slideshow"
     data-slideshow-index-value="2"
     data-slideshow-url-value="/slides/1"
     data-slideshow-autoplay-value="true">
</div>
```

### Value Rules & Gotchas
- **Attribute placement & casing:** Value attributes must live on the `data-controller` element itself, using **`kebab-case`** (`maxItems` → `data-list-max-items-value`).
- **Types & defaults:** Supports `Array`, `Boolean`, `Number`, `Object`, and `String`. Built-in defaults when omitted are `[]`, `false`, `0`, `{}`, `""`.
  - `Boolean` parsing: `"0"` and `"false"` (case-insensitive) are `false`; any other value (including `""` or `"true"`) is `true`.
  - Setting `this.[name]Value = undefined` removes the HTML attribute.
  - `this.has[Name]Value` is `true` if the attribute exists in HTML **or** a custom `default` is defined.
- **Shared reference caveat for custom defaults:** Writing `default: []` or `default: {}` shares that literal across accesses when the attribute is missing. Never mutate `this.tagsValue.push(...)` in place; clone or reassign `this.tagsValue = [...this.tagsValue, item]`.
- **`[name]ValueChanged(value, previousValue)` timing:** Runs **after `initialize()` and before `connect()`** on initial connection for every value present in HTML or having a non-`undefined` default (including built-in defaults like `0`, `false`, `""`, `[]`, `{}`), with `previousValue === undefined` on that initial call. Don't assume `connect()` setup or targets/outlets are already initialized inside `ValueChanged` unless guarded.

## 2. Cross-Controller Communication

Choose the lightest mechanism that fits:

### Option A: Custom Events (`this.dispatch`) — Preferred for Loose Coupling
```js
// clipboard_controller.js
copy() {
  const event = this.dispatch("copy", {
    detail: { content: this.sourceTarget.value }
  })
  // Default event name: "clipboard:copy" (bubbles: true, cancelable: true)
  if (event.defaultPrevented) return
}
```
Any ancestor or sibling listens with `data-action`:
```html
<!-- Ancestor or same element -->
<div data-controller="analytics" data-action="clipboard:copy->analytics#track">...</div>

<!-- Unrelated element elsewhere in the page -->
<div data-controller="toast" data-action="clipboard:copy@window->toast#show"></div>
```
- Options: `this.dispatch("name", { detail, target, prefix, bubbles, cancelable })`. Pass `prefix: false` to omit `controller:`.
- Receiving handler reads `event.detail` and can call `event.preventDefault()`.

### Option B: Outlets — Direct References Anywhere in the Document
Use Outlets when one controller needs to inspect or call methods on another controller anywhere in the DOM (e.g., a trigger button targeting a modal by DOM ID).

```js
// modal_trigger_controller.js
export default class extends Controller {
  static outlets = ["modal"] // must match the target controller's identifier!

  open() {
    if (this.hasModalOutlet) {
      this.modalOutlet.open()
    }
  }

  modalOutletConnected(outlet, element) { /* optional hook */ }
  modalOutletDisconnected(outlet, element) { /* optional hook */ }
}
```
```html
<button
  data-controller="modal-trigger"
  data-modal-trigger-modal-outlet="#remove_item_42"
  data-action="modal-trigger#open">Delete</button>

<dialog id="remove_item_42" data-controller="modal">...</dialog>
```

**Critical Outlet caveats:**
1. **Selector + controller identifier both required:** The outlet name in `static outlets` **must** equal the target's `data-controller` identifier, and the matched element must carry that identifier. A selector matching a plain element without that controller throws when accessing `this.[name]Outlet`.
2. **Singular getters throw when missing:** Check `this.has[Name]Outlet` before accessing `this.[name]Outlet` or `this.[name]OutletElement`. (`this.[name]Outlets` and `this.[name]OutletElements` safely return `[]`.)
3. **Namespaced outlets drop `--` in JS property names:**
   - HTML keeps `--`: `static outlets = ["admin--modal"]`, attribute `data-trigger-admin--modal-outlet="#dlg"`.
   - JS drops `--`: `this.adminModalOutlet`, `this.hasAdminModalOutlet`, `adminModalOutletConnected(outlet, element)`.
4. **Callback ordering:** `[name]OutletConnected` can fire *before* the outlet controller's own `connect()`.

**Escape hatch (when events/outlets don't fit):** `this.application.getControllerForElementAndIdentifier(element, "other")` looks up a connected controller instance directly (returns `null` if not connected).

## 3. Working with External Resources, Async Fetch & Progressive Enhancement

- **Abort in-flight requests and clear timers on `disconnect()`:**
  ```js
  export default class extends Controller {
    static values = { url: String, refreshInterval: Number }

    connect() {
      this.abortController = new AbortController()
      this.load()
      if (this.hasRefreshIntervalValue) {
        this.timer = setInterval(() => this.load(), this.refreshIntervalValue)
      }
    }

    disconnect() {
      this.abortController?.abort()
      if (this.timer) clearInterval(this.timer)
    }

    async load() {
      try {
        const res = await fetch(this.urlValue, { signal: this.abortController.signal })
        if (res.ok) this.element.innerHTML = await res.text()
      } catch (err) {
        if (err.name !== "AbortError") throw err
      }
    }
  }
  ```
- **Progressive enhancement:** Hide JS-only controls in CSS by default, then feature-detect in `connect()` and add a `static classes` class (e.g., `this.element.classList.add(this.supportedClass)`) so users without JS or unsupported APIs don't see broken buttons.

## 4. Coordinating Stimulus with Turbo

### Modal Form Pattern (Keep Open on `422` Validation Errors)
Listen to Turbo's form and visit events with `@window` or directly on the dialog/form:
```html
<dialog
  data-controller="modal"
  data-action="turbo:submit-end->modal#closeOnSuccess turbo:visit@window->modal#close">
  <turbo-frame id="modal_body"></turbo-frame>
</dialog>
```
```js
// modal_controller.js
export default class extends Controller {
  open() { this.element.showModal() }
  close() { if (this.element.open) this.element.close() }

  closeOnSuccess(event) {
    // Only close if the form succeeded (2xx/303); keep modal open on 422 errors!
    if (event.detail?.success) this.close()
  }
}
```

### Auto-Removing Toasts (Play Nice with Turbo Cache)
Pair CSS animations with `data-turbo-temporary`:
```html
<div class="toast" data-turbo-temporary data-controller="remover" data-action="animationend->remover#remove">
  Saved!
</div>
```

### Injecting Auth Headers on Turbo Requests
```js
document.addEventListener("turbo:before-fetch-request", (event) => {
  event.detail.fetchOptions.headers["Authorization"] = `Bearer ${getToken()}`
})
```
