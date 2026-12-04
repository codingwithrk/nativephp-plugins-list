---
name: "Background Remover"
author: "PARqore"
price: "$99"
version: "1.0.0"
license: "Proprietary"
source: "https://nativephp.com/plugins/parqore/background-remover"
support: "https://nativephp.com/plugins/parqore/background-remover"
compatibility:
  nativephp: "^4.6.1"
  php: "^8.2"
  ios: "17.0+"
  android: "26+"
install:
  - "composer config repositories.nativephp-plugins composer https://plugins.nativephp.com"
  - "composer config http-basic.plugins.nativephp.com your@email.com your-license-key"
  - "php artisan vendor:publish --tag=nativephp-plugins-provider"
  - "composer require parqore/background-remover"
  - "php artisan native:plugin:register parqore/background-remover"
---

# Background Remover

On-device background removal for NativePHP Mobile — cuts a subject (person, pet, product) from a photo using Apple Vision on iOS and Google ML Kit on Android, returning a transparent PNG or solid-colour fill. Photos never leave the device; no server, API key, or per-image fee.

## Features

- **Subject and person modes** — Vision on iOS 17+ and ML Kit Subject Segmentation on Android; Vision person segmentation on iOS and ML Kit Selfie Segmentation on Android
- **Transparent PNG or solid fill** — optional background colour replacement
- **Optional mask output** — black-and-white mask and crop to subject's bounding box
- **Fully native** — no web view, no app permissions required
- **Non-blocking API** — `remove()` returns a job ID; results arrive as `BackgroundRemoved` / `BackgroundRemovalFailed` events
- **Input handling** — photos decoded at configurable `max_image_dimension` (default 4096 px) with EXIF orientation applied
- **`support()` check** — queries readiness for subject mode, person mode, and model-downloading status
- **Testing** — `BackgroundRemover::fake()` for app tests
- **Cleanup** — `purgeTemporaryFiles()`
- **Android model download** — Google Play services downloads the subject model on first use

## Installation

```bash
composer config repositories.nativephp-plugins composer https://plugins.nativephp.com
composer config http-basic.plugins.nativephp.com your@email.com your-license-key
php artisan vendor:publish --tag=nativephp-plugins-provider
composer require parqore/background-remover
php artisan native:plugin:register parqore/background-remover
php artisan native:run
```
