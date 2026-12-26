---
name: "APK Updater"
author: "goldrak (HomeSide)"
price: "Free"
version: "1.0.0"
license: "MIT"
github: "https://github.com/HomeSideApp/nativephp-apk-updater"
support: "https://nativephp.com/plugins/homeside/nativephp-apk-updater"
compatibility:
  nativephp: "^4.6"
  php: "^8.2"
  android: "29+"
install:
  - "composer require homeside/nativephp-apk-updater"
  - "php artisan vendor:publish --tag=nativephp-plugins-provider"
  - "php artisan native:plugin:register homeside/nativephp-apk-updater"
---

# APK Updater

Self-hosted APK updater for NativePHP Mobile on Android — the app downloads its own APK, verifies the SHA-256 checksum, and hands the file to the system installer. No Play Store, no Bifrost, no third-party service. **Android only.**

> **User consent required:** Android still requires the user to allow installs from the app; silent install is not supported.
>
> **Install unknown apps:** Call `openInstallSettings()` to send users to the system screen if the permission is not yet granted.

## Features

- **Async download** — Android's DownloadManager keeps downloading in the background and shows its own notification
- **SHA-256 verification** — mismatched files are deleted before the installer sees them
- **Progress polling** — query download status and progress (0–100)
- **System installer** — temporary content URI read grant handed to the installer
- **`openInstallSettings()`** — deep-links to the "install unknown apps" system screen
- **Typed errors** — `checksum_mismatch`, `unknown_sources_disabled`, `no_installer` returned as data, not exceptions
- **JavaScript bridge** — Facade + JS exports for Inertia and Vue/React front ends
- **Testing** — Pest/NativePHP test helper macros
- **Single permission** — only `android.permission.REQUEST_INSTALL_PACKAGES`, declared in `nativephp.json`

## Installation

```bash
composer require homeside/nativephp-apk-updater
php artisan vendor:publish --tag=nativephp-plugins-provider
php artisan native:plugin:register homeside/nativephp-apk-updater
php artisan native:run
```
