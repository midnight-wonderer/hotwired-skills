# Stimulus Controllers: Lifecycle, Actions, Targets & CSS Classes

Stimulus attaches JavaScript controllers to HTML elements via `data-*` attributes without taking over HTML rendering.

## 1. Registration, Naming & Built-in Properties

- **Identifiers:** Use `kebab-case` in HTML (`date-picker`). If autoloading files, underscores/dashes become `-` and subdirectories `/` become `--`:
  - `clipboard_controller.js` → `clipboard`
  - `date_picker_controller.js` → `date-picker`
  - `users/list_item_controller.js` → `users--list-item`
- **Multiple controllers on one element:** Space-separated: `data-controller="clipboard analytics"`.
- **Manual registration:**
  ```js
  import { Application } from "@hotwired/stimulus"
  import SearchController from "./controllers/search_controller"

  window.Stimulus = Application.start()
  Stimulus.register("search", SearchController)
  ```
- **Conditional registration & debugging:**
  - `static get shouldLoad() { return "clipboard" in navigator }` — skips loading if `false`.
  - `static afterLoad(identifier, application) { ... }` — runs once on registration (useful for upgrading legacy markup).
  - `Stimulus.debug = true` enables console logs; `Stimulus.handleError = (error, message, detail) => { ... }` captures action/lifecycle errors (including rejected async promises).
- **Reserved instance properties (do not shadow):** `this.application`, `this.element`, `this.identifier`, `this.context`, `this.scope`, `this.targets`, `this.outlets`, `this.classes`, `this.data`.
- **Inheritance:** `static targets`, `static classes`, `static outlets`, and `static values` merge automatically from parent controller classes.
- **Scope rule:** A controller sees `this.element` and descendants, **excluding** descendants inside a nested controller with the **same identifier** (e.g., nested `list` inside `list`). A controller's root element *can* also be its own target.

## 2. Lifecycle & Turbo Drive Resilience

| Callback | When it runs |
|---|---|
| `initialize()` | Once when controller instance is first created (before actions/targets/values observers start). |
| `[name]ValueChanged(val, prev)` | After `initialize()` (before `connect()` for any initial value/default) and whenever its value attribute changes. |
| `[name]TargetConnected(el)` | When a matching target enters scope (on initial connect, runs **before** `connect()`). |
| `connect()` | Every time the element is in the document with `data-controller` (runs via `MutationObserver` microtask). |
| `disconnect()` | When removed from DOM, `data-controller` changes/is removed, or Turbo swaps `<body>`. |
| `[name]TargetDisconnected(el)` | When a matching target leaves scope (on disconnect, runs **after** `disconnect()`). |

**Critical resilience rules:**
- **Expect `connect()` to run multiple times** on the same instance (e.g., element moved in DOM, or Turbo Drive snapshot preview + fresh render).
- **Clean up in `disconnect()`:** Clear `setInterval` / `setTimeout`, abort pending `fetch` (`AbortController`), remove manually added event listeners, and destroy third-party widget instances.
- **Do not synchronously `this.dispatch(...)` inside `initialize()`** — actions on the same controller aren't bound until `connect()` starts. Dispatch in `connect()` instead.
- **Target callback pause:** Adding/removing targets of the *same* name inside `[name]TargetConnected`/`Disconnected` won't recursively re-trigger that callback.

## 3. Actions (`data-action`)

Syntax: `data-action="[event][.keyFilter][@target]->[identifier]#[method][:option]"`

```html
<button data-action="click->modal#open">Open</button>
<!-- Space-separated actions for the same event run left-to-right -->
<input data-action="focus->form#highlight input->form#validate">
```

### Default Event Shorthand (omit `event->`)
| Element | Default Event |
|---|---|
| `a`, `button`, `input[type="submit"]` | `click` |
| `form` | `submit` |
| `input` (other types), `textarea` | `input` |
| `select` | `change` |
| `details` | `toggle` |

Other elements (like `<div>`) must declare the event name explicitly.

### Global Targets, Options & Keyboard Filters
- **Global events:** Append `@window` or `@document` (`resize@window->gallery#layout`, `keydown.esc@document->modal#close`).
- **Event options:**
  - `:prevent` (`event.preventDefault()`), `:stop` (`event.stopPropagation()`), `:self` (only if `event.target === actionElement`)
  - Native listener options: `:capture`, `:once`, `:passive`, `:!passive`
  - Custom options: `application.registerActionOption("open", ({ value, event }) => ...)` (`:!open` sets `value: false`).
- **Keyboard filters:** `keydown.enter`, `keydown.esc`, `keydown.space`, `keydown.tab`, `keydown.up`/`down`/`left`/`right`, `keydown.home`/`end`/`page_up`/`page_down`, `keydown.[a-z]`, `keydown.[0-9]`, plus modifiers `alt`, `ctrl`, `meta`, `shift` (e.g., `keydown.ctrl+a->list#selectAll`).
  - **Nuance:** Modifiers are exact-match (unlisted modifiers must be unpressed), and key filters only fire on `KeyboardEvent` (Chrome autofill fires a plain `Event`).

### Action Parameters (`event.params`)
Pass per-action data on the **same element** as `data-action`:
```html
<button
  data-action="clipboard#copy"
  data-clipboard-text-param="Hello"
  data-clipboard-id-param='"676280779033907854"'>Copy</button>
```
```js
async copy({ params }) {
  // Destructure `params` synchronously BEFORE any `await`!
  const { text, id } = params
  await navigator.clipboard.writeText(text)
}
```
- `param-name` becomes `event.params.paramName` (`camelCase`).
- Values are parsed with `JSON.parse` (numbers, booleans, arrays, objects) and fall back to strings.
- **Two pitfalls:**
  1. **Always destructure `event.params` synchronously** at the top of the action method—Stimulus mutates `event.params` across action dispatches, so reading it after `await` gives wrong/stale params.
  2. **Wrap large numeric IDs in JSON quotes** (`'"676280779033907854"'`), otherwise `JSON.parse` turns them into lossy JS `Number`s.

## 4. Targets

```js
// search_controller.js
export default class extends Controller {
  static targets = ["input", "errorMessage"]

  submit() {
    if (this.hasErrorMessageTarget) {
      this.errorMessageTarget.textContent = ""
    }
  }
}
```
```html
<div data-controller="search">
  <input data-search-target="input">
  <p data-search-target="errorMessage"></p>
</div>
```
- **Casing trap:** Target names are **`camelCase` in both JS and HTML** (`data-search-target="errorMessage"`, NOT `error-message`).
- **Multiple targets on one element:** Space-separated (`data-search-target="input field"`).
- **Generated getters:**
  - `this.[name]Target` — first element in scope (**throws an Error if missing!**).
  - `this.[name]Targets` — array of all matching elements (`[]` if none).
  - `this.has[Name]Target` — boolean; check this before reading `this.[name]Target` for optional targets.

## 5. CSS Classes (Logical Styling Names)

Keep styling classes (like Tailwind utilities) in HTML rather than hardcoding them in JS:
```js
export default class extends Controller {
  static classes = ["loading", "noResults"]

  showLoading() {
    this.element.classList.add(...this.loadingClasses)
  }
}
```
```html
<div data-controller="search" data-search-loading-class="opacity-50 pointer-events-none"></div>
```
- **HTML attribute:** `data-[identifier]-[kebab-case-name]-class="class1 class2"` on the `data-controller` element.
- **Properties:** `this.[name]Class` (first class), `this.[name]Classes` (array of strings, best with `...spread` for multiple utility classes), `this.has[Name]Class` (boolean).
- Both `[name]Class` and `[name]Classes` **throw if the attribute is missing**—check `has[Name]Class` when optional.
