# Hotwire Native Integration

Hotwire Native mobile shells customize their WebView `User-Agent` to include `Hotwire Native`.

## 1. Detecting Hotwire Native Requests

- **In Blade:**
  ```blade
  @hotwirenative
      <link rel="stylesheet" href="/css/native.css">
  @endhotwirenative

  @unlesshotwirenative
      <nav>Web-only header</nav>
  @endunlesshotwirenative
  ```
- **In PHP:**
  ```php
  $request->wasFromHotwireNative(); // bool
  // or
  use HotwiredLaravel\TurboLaravel\Facades\Turbo;
  Turbo::isHotwireNativeVisit(); // bool
  ```

## 2. Native Navigation Signals (`recede`, `resume`, `refresh`)

Native shells push screens onto a mobile navigation stack. Standard form redirects can cause jarring double-pushes, so Hotwire Native intercepts three special signal URLs:
- `/recede_historical_location` — pop back to the previous native screen
- `/resume_historical_location` — stay on the current screen
- `/refresh_historical_location` — stay on and refresh the current screen

Use `InteractsWithHotwireNativeNavigation` in controllers to send those signals for Native clients while performing normal redirects for web users:

```php
use HotwiredLaravel\TurboLaravel\Http\Controllers\Concerns\InteractsWithHotwireNativeNavigation;

class TraysController extends Controller
{
    use InteractsWithHotwireNativeNavigation;

    public function store()
    {
        // ...
        return $this->recedeOrRedirectTo(route('trays.show', $tray))
            ->with('status', __('Tray created.'));
    }
}
```

Available controller methods:
- `recedeOrRedirectTo(string $url)` / `recedeOrRedirectBack(string $fallbackUrl, array $options = [])`
- `resumeOrRedirectTo(string $url)` / `resumeOrRedirectBack(string $fallbackUrl, array $options = [])`
- `refreshOrRedirectTo(string $url)` / `refreshOrRedirectBack(string $fallbackUrl, array $options = [])`

**Flash message behavior:** Because the native shell intercepts signal redirects and never loads the target page, `->with('status', '...')` is converted into query parameters on Native requests (e.g., `/recede_historical_location?status=Tray%20created.`) so the mobile client can display a native toast, while web requests flash to the session as usual.

To disable Hotwire Native signal routes, comment out `Features::hotwireNativeRoutes()` in `config/turbo-laravel.php`.
