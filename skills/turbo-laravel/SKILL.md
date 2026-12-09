---
name: turbo-laravel
description: Guide for integrating Hotwire Turbo with Laravel using the hotwired-laravel/turbo-laravel package. Use this skill whenever working in a Laravel project with Turbo Laravel—including Blade components (<x-turbo::frame>, <x-turbo::stream>, <x-turbo::stream-from>, <x-turbo::refreshes-with>, cache/reload meta components), dom_id/dom_class helpers and @domid/@domclass/@channel/@hotwirenative directives, request macros (wantsTurboStream, wasFromTurboFrame, wasFromHotwireNative), turbo_stream() / turbo_stream_view(), or TurboMiddleware 422 validation redirects. Pair with the hotwire-user skill for client-side Turbo JS/events, Morphing semantics, and Stimulus controllers.
---

# Turbo Laravel

`hotwired-laravel/turbo-laravel` connects Laravel's server-side routing, and Blade views to Hotwire Turbo.

> **Client-side Turbo & Stimulus:** For Turbo Drive/Frame/Stream HTML semantics, JS events, Morphing rules, and Stimulus controllers (`data-controller`, `actions`, `targets`, `values`, `outlets`), also load the `hotwire-user` skill.

## Setup & Key Defaults

```bash
composer require hotwired-laravel/turbo-laravel

# optional, can be omitted in manual/customized setup
php artisan turbo:install
```

- `turbo:install` adds `@hotwired/turbo` (to `package.json` or `routes/importmap.php`) and publishes JS setup (including `<turbo-echo-stream-source>` in `resources/js/elements/`).
- `TurboMiddleware` is automatically prepended to the `web` middleware group (`automatically_register_middleware => true` in `config/turbo-laravel.php`).
- Model DOM helpers strip `App\Models\` and `App\` by default (`models_namespace` in `config/turbo-laravel.php`).
- Queueing broadcasts is enabled outside `testing` (`'queue' => env('APP_ENV', 'production') !== 'testing'`).

## Task Router (Read Only What You Need)

- **Blade components, `dom_id`/`dom_class`, Frames, request macros, `TurboMiddleware` 422 validation redirects, and partial conventions** → Read [blade-and-frames.md](references/blade-and-frames.md)
- **`turbo_stream()`, `turbo_stream_view()`, `<x-turbo::stream>`, `Broadcasts` trait, `<x-turbo::stream-from>`, and `TurboStream` facade** → Read [streams-and-broadcasting.md](references/streams-and-broadcasting.md)
- **Hotwire Native views (`@hotwirenative`) and navigation signals (`recede`/`resume`/`refresh`)** → Read [hotwire-native.md](references/hotwire-native.md)
- **PHPUnit / Pest feature tests (`InteractsWithTurbo`, `assertTurboStream`, `TurboStream::fake`)** → Read [testing.md](references/testing.md)

## High-Impact Package Rules

1. **Follow resource route naming for automatic `422` validation forms.** `TurboMiddleware` converts `302` redirects into `303` on Turbo requests and intercepts `ValidationException` redirects by mapping `.store` → `.create`, `.update` → `.edit`, and `.destroy` → `.delete` via an internal GET re-render with status `422`. Non-resource routes fall back to normal redirects unless you call `$exception->redirectTo(...)`.
2. **Model partials used by `turbo_stream($model)` or `Broadcasts` must be self-contained.** By default, Turbo Laravel resolves `App\Models\Comment` to `comments._comment` and passes only `$comment`. Keep extra locals optional/defaulted or specify a custom view.
3. **`<x-turbo::stream>` adds `<template>` automatically** (except for `remove` or empty slots). Don't wrap slot content in `<template>` yourself when using the Blade component.
4. **Broadcasts fire via `PendingBroadcast` / `afterCommit`.** Chaining methods like `->toOthers()->later()` modifies the pending object before dispatch on destruction; avoid breaking `PendingBroadcast` lifetime and remember `turbo-laravel.queue` switches to sync in `testing`.
5. **Prevent `url()->previous()` pollution from frames.** Lazy-loaded `<turbo-frame>` GET requests carry `Turbo-Frame` and can overwrite Laravel's previous-URL session state unless ignored.
