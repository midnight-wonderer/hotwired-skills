# Turbo Streams & Real-Time Broadcasting

## 1. HTTP Turbo Streams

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

### `turbo_stream()` & Fluent Builders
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

### Blade Stream Views & `<x-turbo::stream>`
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

---

## 2. Real-Time Broadcasting (Laravel Echo)

Requires Laravel Echo (Reverb/Pusher) and the `<turbo-echo-stream-source>` custom element published by `turbo:install`.

### Listening in Blade & Channel Auth
```blade
{{-- Private channel (default) --}}
<x-turbo::stream-from :source="$post" />

{{-- Public channel --}}
<x-turbo::stream-from :source="$post" type="public" />
```
- Uses `@channel($source)` / `HasBroadcastChannel` (default FQCN convention `App.Models.Post.{id}`).
- Authorize private model channels in `routes/channels.php`:
  ```php
  Broadcast::channel(Post::class, function ($user, Post $post) {
      return $user->belongsToTeam($post->team);
  });
  ```

### The `Broadcasts` Trait on Eloquent Models
```php
use HotwiredLaravel\TurboLaravel\Models\Broadcasts;

class Comment extends Model
{
    use Broadcasts;

    // Option 1: Auto-broadcast CRUD (created/updated/deleted)
    protected $broadcasts = true; // or ['insertsBy' => 'prepend', 'stream' => 'comments']
    protected $broadcastsTo = 'post'; // relation name, array of relations, or broadcastsTo() method

    // Option 2: Auto-broadcast page refreshes instead of granular streams
    protected $broadcastsRefreshes = true;
    protected $broadcastsRefreshesTo = ['post']; // or broadcastsRefreshesTo() method
}
```
**Creation channel caveat:** Since clients can't subscribe to `comment.{id}` before a record exists, auto-created records broadcast to the plural model channel (e.g., `comments`) unless `stream` or `$broadcastsTo` / `broadcastsTo()` routes them to a parent/shared channel.

### Manual, Facade & Response Broadcasting
```php
// Model methods (all return PendingBroadcast)
$comment->broadcastAppendTo($post)->toOthers()->later();
$comment->broadcastReplace()->view('comments._card', ['comment' => $comment]);
$comment->broadcastRemoveTo($post);
$comment->broadcastRefreshTo($post); // echoes X-Turbo-Request-Id for self-refresh suppression

// Facade for non-model broadcasts
use HotwiredLaravel\TurboLaravel\Facades\TurboStream;
TurboStream::broadcastAppend(content: view('...'), target: 'notifications', channel: 'general');
TurboStream::broadcastRemove(target: 'notification_1', channel: 'general');
TurboStream::broadcastRefresh(channel: 'general');

// Chain from HTTP response builder
turbo_stream()->append('posts', view('posts._post', ['post' => $post]))->broadcastTo('general');

// Exclude current user globally or within a closure
use HotwiredLaravel\TurboLaravel\Facades\Turbo;
Turbo::broadcastToOthers();
Turbo::broadcastToOthers(fn () => /* ... */);
```
**Best practice:** Return HTTP Turbo Streams to the acting user for instant feedback and broadcast `->toOthers()->later()` over WebSockets so the actor doesn't wait on queue workers or receive duplicate DOM updates.
