---
name: "Utsutsu"
author: "Houssem BEN ABDALLAH"
price: "$29"
version: "0.3.1"
license: "Proprietary"
source: "https://nativephp.com/plugins/alpine-ronin/nativephp-utsutsu"
support: "https://nativephp.com/plugins/alpine-ronin/nativephp-utsutsu"
compatibility:
  nativephp: "^4.0"
  php: "^8.3"
  ios: "18.2+"
  android: "26+"
install:
  - "composer config repositories.nativephp-plugins composer https://plugins.nativephp.com"
  - "composer config http-basic.plugins.nativephp.com your@email.com your-license-key"
  - "php artisan vendor:publish --tag=nativephp-plugins-provider"
  - "composer require alpine-ronin/nativephp-utsutsu"
  - "php artisan native:plugin:register alpine-ronin/nativephp-utsutsu"
---

# Utsutsu

Augmented reality for NativePHP Mobile — place sticky notes and 3D models in the real world, persist them between launches, and drive sessions from Laravel. ARKit + RealityKit on iOS; ARCore + SceneView on Android. Works offline with no cloud account required.

> **Android real-device testing** — ARCore on a physical Android device has not yet been verified by the author.

## Features

- **Quick Look** — show a 3D model with one call: AR Quick Look on iOS, Scene Viewer on Android
- **World-tracking sessions** — plane detection, coaching overlay, and tap-to-place
- **Note anchors** — coloured sticky notes sized in metres; sticky style on iOS
- **Model anchors** — `.usdz`/`.reality` on iOS, `.glb` on Android, from a local file or cached HTTPS URL
- **Live editing** — update anchors from PHP while a session is running
- **Persistence** — scene saved and restored on next launch, fully offline
- **Offscreen arrows** — arrows pointing to notes outside the viewport (iOS)
- **LiDAR scene reconstruction** — mesh reconstruction on LiDAR-equipped devices (iOS)
- **Customisable UI** — on-screen text; camera permission copy ships in English and French
- **Multiple entry points** — Laravel events, builder callbacks, and a JavaScript API for web view and Inertia front ends

## Installation

```bash
composer config repositories.nativephp-plugins composer https://plugins.nativephp.com
composer config http-basic.plugins.nativephp.com your@email.com your-license-key
php artisan vendor:publish --tag=nativephp-plugins-provider
composer require alpine-ronin/nativephp-utsutsu
php artisan native:plugin:register alpine-ronin/nativephp-utsutsu
php artisan native:run
```
