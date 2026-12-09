# Blade Components, Helpers, Frames & Validation Middleware

## 1. DOM IDs & CSS Classes

Helpers are namespaced under `HotwiredLaravel\TurboLaravel\` and registered globally for convenience.

| Helper / Directive | Output Example (`Comment` #123) | Unsaved Model (`id === null`) |
|---|---|---|
| `dom_id($comment)` / `@domid($comment)` | `comment_123` | `create_comment` |
| `dom_id($comment, 'edit')` / `@domid($comment, 'edit')` | `edit_comment_123` | `edit_create_comment` |
| `dom_class($comment)` / `@domclass($comment)` | `comment` | `comment` |
| `dom_class($comment, 'reactions')` | `reactions_comment` | `reactions_comment` |

Add custom namespaces to `config/turbo-laravel.php` under `models_namespace` if models live outside `App\Models\` or `App\`.

## 2. `<head>` & Page-Control Blade Components

Place these in your layout `<head>` (or per-view head stack):

- `<x-turbo::refreshes-with method="morph" scroll="preserve" />` (renders both `<meta>` tags; or individually via `<x-turbo::refresh-method method="morph" />` and `<x-turbo::refresh-scroll scroll="preserve" />`)
- `<x-turbo::exempts-page-from-cache />` (`turbo-cache-control: no-cache`)
- `<x-turbo::exempts-page-from-preview />` (`turbo-cache-control: no-preview`)
- `<x-turbo::page-requires-reload />` (`turbo-visit-control: reload` — also breaks out of frames)
- `<x-turbo::page-view-transition />` (`view-transition: same-origin`)

## 3. `<x-turbo::frame>` Component

Accepts `:id` as a string, an Eloquent `Model`, or a `[Model, 'prefix']` tuple, and forwards all `<turbo-frame>` attributes (`src`, `loading`, `target`, `refresh`, `data-turbo-action`, etc.):

```blade
<x-turbo::frame :id="$post">
    <h3>{{ $post->title }}</h3>
    <a href="{{ route('posts.edit', $post) }}">Edit</a>
</x-turbo::frame>

{{-- Prefixed ID + lazy load --}}
<x-turbo::frame
    :id="[$post, 'comments']"
    :src="route('posts.comments.index', $post)"
    loading="lazy"
>
    <p>Loading comments...</p>
</x-turbo::frame>
```

## 4. Request & Response Macros

```php
// Checks Accept header for text/vnd.turbo-stream.html
$request->wantsTurboStream(); // bool

// Checks Turbo-Frame request header (any frame, or a specific frame ID)
$request->wasFromTurboFrame(); // bool
$request->wasFromTurboFrame(dom_id($post, 'create_comment')); // bool

// Checks User-Agent for "Hotwire Native"
$request->wasFromHotwireNative(); // bool

// Response macros (equivalent to turbo_stream() / turbo_stream_view())
return response()->turboStream($post);
return response()->turboStreamView('posts.turbo.created', ['post' => $post]);
```

## 5. `TurboMiddleware` & Validation Error (`422`) Handling

`TurboMiddleware` (prepended to `web` by default) performs two key jobs:
1. **Rewrites redirects to `303 See Other`** on Turbo / Hotwire Native requests so non-GET form redirects work properly with `fetch`.
2. **Handles `ValidationException` redirects without losing frame/modal forms:** Instead of redirecting "back", it makes an internal `GET` sub-request to re-render the form (forwarding route params, query string, and flashed errors/`old()` cookies) and returns that HTML with status **`422`**.

### Route Guessing & Overrides
- Resource convention mapping: `*.store` → `*.create`, `*.update` → `*.edit`, `*.destroy` → `*.delete`.
- If the guessed route doesn't exist, normal redirect-back behavior runs.
- **Manual override** for custom routes:
  ```php
  try {
      $request->validate(['name' => 'required']);
  } catch (\Illuminate\Validation\ValidationException $exception) {
      throw $exception->redirectTo(route('custom.form'));
  }
  ```
- **Opt out specific URIs** in `config/turbo-laravel.php`:
  ```php
  'redirect_guessing_exceptions' => ['/some-page'],
  ```

## 6. Partial Path Conventions

By default, `turbo_stream($model)` and `Broadcasts` look up `{plural}._{singular}` (e.g., `comments._comment`) and pass `['comment' => $comment]`. Customize in `AppServiceProvider::boot()`:
```php
use HotwiredLaravel\TurboLaravel\Facades\Turbo;

Turbo::usePartialsSubfolderPattern(); // {plural}.partials.{singular}
// Or custom pattern / Closure:
Turbo::resolvePartialsPathUsing('{plural}.partials.{singular}');
```
