# HTTP Turbo Streams

Branch on `$request->wantsTurboStream()` in controllers:
```php
public function store(Request $request)
{
    $post = Post::create($request->validated());

    if ($request->wantsTurboStream()) {
        return turbo_stream($post); // auto-detects action, target, and partial
    }

    return redirect()->route('posts.show', $post);
}
```

## `turbo_stream()` & Fluent Builders
- **Model auto-inference (`turbo_stream($model, $action?)`):**
  - Deleted / trashed → `remove`
  - Recently created → `append` (override via 2nd arg, e.g., `turbo_stream($post, 'prepend')`)
  - Updated → `replace` (override e.g., `'update'`)
- **Shorthand builders** (accept Eloquent model OR DOM ID string + optional content string / `view()` / `HtmlString`):
  ```php
  turbo_stream()->append('posts', view('posts._post', ['post' => $post]));
  turbo_stream()->prepend($post);
  turbo_stream()->before($post, view('alerts._banner')); // or string/HtmlString as 2nd arg
  turbo_stream()->after(dom_id($post), 'Inserted after');
  turbo_stream()->replace($post)->morph(); // adds method="morph" (works on replace & update)
  turbo_stream()->update('post_count', (string) Post::count())->morph();
  turbo_stream()->remove($post);
  turbo_stream()->refresh();
  ```
- **Target multiple elements (`targets` CSS selector):**
  `appendAll`, `prependAll`, `beforeAll`, `afterAll`, `replaceAll`, `updateAll`, `removeAll('.selector')`, or `->targets('.selector')`.
- **Return multiple streams in one response:**
  ```php
  return turbo_stream([
      turbo_stream()->append('posts', view('posts._post', ['post' => $post])),
      turbo_stream()->update('post_count', (string) Post::count()),
      turbo_stream()->remove('empty_state'),
  ]);
  ```
- **Macroable `PendingTurboStreamResponse`:** Define reusable stream helpers (e.g., `PendingTurboStreamResponse::macro('flash', ...)` in `AppServiceProvider::boot()`).

## Blade Stream Views & `<x-turbo::stream>`
```php
return turbo_stream_view('posts.turbo.created', ['post' => $post]);
```
```blade
{{-- resources/views/posts/turbo/created.blade.php --}}
<x-turbo::stream action="append" target="posts">
    @include('posts._post', ['post' => $post])
</x-turbo::stream>

<x-turbo::stream action="replace" :target="$post" method="morph">
    @include('posts._post', ['post' => $post])
</x-turbo::stream>

<x-turbo::stream action="remove" targets=".stale-banner" />
```
`<x-turbo::stream>` wraps non-empty slot content in `<template>` automatically (except `remove`) and accepts `target` (string, `Model`, or `[Model, 'prefix']`) or `targets` (CSS selector).
