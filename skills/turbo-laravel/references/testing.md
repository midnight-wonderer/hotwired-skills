# Testing Turbo Laravel (PHPUnit & Pest)

Add the `InteractsWithTurbo` trait to your test class (or base `TestCase`):
```php
use HotwiredLaravel\TurboLaravel\Testing\InteractsWithTurbo;

class PostTest extends TestCase
{
    use InteractsWithTurbo;
}
```
`config/turbo-laravel.php` automatically sets `'queue' => false` when `APP_ENV === 'testing'` so broadcasts run synchronously during tests.

## 1. Simulating Turbo, Frame & Native Requests

```php
// Sets Accept: text/vnd.turbo-stream.html, ...
$this->turbo()->post(route('posts.store'), ['title' => 'Test'])->assertTurboStream();
$this->turbo()->put(route('posts.update', $post), ['title' => 'Updated']);
$this->turbo()->delete(route('posts.destroy', $post));

// Sets Turbo-Frame header
$this->fromTurboFrame(dom_id($post))
    ->get(route('posts.edit', $post))
    ->assertSee('<turbo-frame id="' . dom_id($post) . '">', false);

// Sets Hotwire Native User-Agent
$this->hotwireNative()
    ->post(route('comments.store'), ['content' => 'Hello'])
    ->assertRedirectRecede(['status' => __('Comment created.')]);
```

## 2. Asserting Turbo Stream Responses

```php
// Basic checks
$response->assertTurboStream();
$response->assertNotTurboStream();

// Detailed inspection via AssertableTurboStream
$this->turbo()->post(route('posts.store'), ['title' => 'Test'])
    ->assertTurboStream(fn ($streams) => $streams
        ->has(2)
        ->hasTurboStream(fn ($s) => $s
            ->where('target', 'posts')
            ->where('action', 'append')
            ->see('Test')
        )
        ->hasTurboStream(fn ($s) => $s
            ->where('target', 'post_count')
            ->where('action', 'update')
        )
    );
```

## 3. Asserting Hotwire Native Redirects

```php
$response->assertRedirectRecede(['status' => __('Comment created.')]);
$response->assertRedirectResume(['status' => __('Settings updated.')]);
$response->assertRedirectRefresh(['status' => __('Post created.')]);
```

## 4. Faking & Asserting Broadcasts

```php
use HotwiredLaravel\TurboLaravel\Facades\TurboStream;

TurboStream::fake();

$post = Post::create(['title' => 'Test']);

TurboStream::assertBroadcasted(fn ($broadcast) =>
    $broadcast->target === 'posts' && $broadcast->action === 'append'
);
TurboStream::assertBroadcastedTimes(fn ($broadcast) => $broadcast->action === 'append', times: 1);
TurboStream::assertNothingWasBroadcasted();
```
