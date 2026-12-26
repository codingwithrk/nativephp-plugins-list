---
name: "Persistent Store"
author: "JVDLUK"
price: "$29"
version: "1.0.0"
license: "Proprietary"
source: "https://nativephp.com/plugins/jvdluk/persistent-store"
support: "https://nativephp.com/plugins/jvdluk/persistent-store"
compatibility:
  nativephp: "^4.0"
  ios: "13.0+"
  android: "24+"
install:
  - "composer config repositories.nativephp-plugins composer https://plugins.nativephp.com"
  - "composer config http-basic.plugins.nativephp.com your@email.com your-license-key"
  - "php artisan vendor:publish --tag=nativephp-plugins-provider"
  - "composer require jvdluk/persistent-store"
  - "php artisan native:plugin:register jvdluk/persistent-store"
  - "php artisan native:install --force"
---

# Persistent Store

Small key-value storage that survives app deletion and moves to a new device — iCloud key-value storage on iOS, Google Block Store on Android — behind one PHP facade. Not a database.

> **iOS setup required:** Enable iCloud on the App ID in the Apple Developer portal and regenerate provisioning profiles before deploying.
>
> **Limits:** 64-character keys, 4096-byte values, 16 keys per app.

## Features

- **`put`, `get`, `all`, `forget`** — string values; arrays stored as JSON
- **Survives uninstall** — values persist across uninstall and reinstall
- **Cross-device sync** — values migrate to a new device (iCloud on iOS, Google encrypted backup on Android)
- **iPhone ↔ iPad live sync** — `ValuesChangedExternally` event fires when another device writes (iOS)
- **`status()`** — reports the backend and whether values leave the device
- **No permissions** — no runtime permission prompts
- **Testing** — Pest/FakeBridge test assertions included

## Installation

```bash
composer config repositories.nativephp-plugins composer https://plugins.nativephp.com
composer config http-basic.plugins.nativephp.com your@email.com your-license-key
php artisan vendor:publish --tag=nativephp-plugins-provider
composer require jvdluk/persistent-store
php artisan native:plugin:register jvdluk/persistent-store
php artisan native:install --force
php artisan native:run
```
