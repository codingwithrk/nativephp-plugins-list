---
name: "App Shortcuts"
author: "Wojt Janowski"
price: "Free"
version: "1.0.0"
license: "MIT"
github: "https://github.com/firstlightui/app-shortcuts"
support: "https://nativephp.com/plugins/firstlightui/app-shortcuts"
compatibility:
  nativephp: "^4.9"
  php: "^8.4"
  ios: "18.0+"
  android: "26+"
install:
  - "composer require firstlightui/app-shortcuts"
  - "php artisan native:plugin:register firstlightui/app-shortcuts"
  - "php artisan vendor:publish --tag=app-shortcuts-config"
---

# App Shortcuts

Open a screen or run a PHP action from Siri, Spotlight, the Shortcuts app, the app icon on iOS, and launcher shortcuts on Android — all configured from `config/app-shortcuts.php`.

> **Android voice (Gemini/AppFunctions)** is not yet supported.
>
> **Queued actions in classic runtime** run on the next launch, not immediately.

## Features

- **Shortcut definitions** — each shortcut opens a named route or runs an invokable PHP action class
- **iOS** — every shortcut works in Spotlight and the Shortcuts app and with the Action button; up to 10 answer Siri phrases; up to 4 appear in the app icon long-press menu
- **Android** — up to 4 long-press shortcuts, pinneable to the home screen
- **Background actions** — PHP runs without opening the app; reply is spoken by Siri or shown as an Android toast
- **Runtime shortcuts** — `AppShortcuts::push()`, `remove()`, and `clear()` for dynamic shortcuts (long-press menu only)
- **`ActionRan` event** — open screens can refresh after a background action runs
- **Middleware support** — route shortcuts pass through route middleware, e.g. `app-guard`'s `app-lock`
- **Lock requirement** — `requires_unlock` guards routes behind sign-in (default: on)

## Installation

```bash
composer require firstlightui/app-shortcuts
php artisan native:plugin:register firstlightui/app-shortcuts
php artisan vendor:publish --tag=app-shortcuts-config
php artisan native:run
```
