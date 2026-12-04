---
name: "NativeWatch"
author: "Matilde Enevoldsen"
price: "Free"
version: "0.2.3"
license: "MIT"
github: "https://github.com/zinxan/native.mobile"
support: "https://nativephp.com/plugins/zinxan/native-mobile"
compatibility:
  nativephp: "^4.0"
  php: "^8.4"
  laravel: "^11|^12|^13"
  ios: "17.0+"
  android: "26+"
install:
  - "composer require zinxan/native-mobile"
  - "php artisan vendor:publish --tag=nativephp-plugins-provider"
  - "php artisan native:plugin:register zinxan/native-mobile"
---

# NativeWatch

Error tracking for NativePHP iOS and Android apps — reports Laravel exceptions, native UI errors, and native crashes to the NativeWatch service with device context, breadcrumbs, and an on-device delivery queue. Reporting is denied by default until the user consents.

> **NativeWatch account required.** A free tier is available; paid tiers are at [native.watch/#pricing](https://native.watch/#pricing).
>
> **`.env` required:** Set `NATIVEWATCH_ENABLED`, `NATIVEWATCH_REQUIRE_CONSENT`, `NATIVEWATCH_KEY`, and `NATIVEWATCH_URL`.

## Features

- **Automatic exception reporting** — Laravel exceptions after user consent; opt-in native UI errors via `ReportsNativeUiErrors` trait
- **Manual capture** — `captureException()`, `captureMessage()`, and `addBreadcrumb()`
- **Native crash capture** — KSCrash on iOS (fatal Swift failures, MetricKit diagnostics); JVM exception handling on Android, plus ApplicationExitInfo for historical ANR/NDK reports on Android 11+
- **On-device outbox** — bounded queue with retry after failed delivery
- **Consent controls** — withdrawal clears pending reports; already-sent events are not recalled
- **dSYM symbolication** — `php artisan nativewatch:symbols` for CI dSYM upload
- **Release tracking** — `php artisan nativewatch:release` with `NATIVEWATCH_RELEASE_TOKEN` CI secret

## Installation

```bash
composer require zinxan/native-mobile
php artisan vendor:publish --tag=nativephp-plugins-provider
php artisan native:plugin:register zinxan/native-mobile
php artisan config:clear
php artisan native:run
```

Optionally publish config (sampling, scrubbing, activity):

```bash
php artisan vendor:publish --tag=nativewatch-config
```
