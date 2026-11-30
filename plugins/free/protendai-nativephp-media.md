---
name: "Media"
author: "Tendai Karuma"
price: "Free"
version: "1.0.0"
license: "MIT"
github: "https://github.com/protendai/nativephp-media"
support: "https://nativephp.com/plugins/protendai/nativephp-media"
compatibility:
  nativephp: "^4.0"
  ios: "16.0+"
  android: "29+"
install:
  - "composer require protendai/nativephp-media"
  - "php artisan native:plugin:register protendai/nativephp-media"
---

# Media

Background audio and video playback for NativePHP Mobile — Media3 MediaSessionService on Android, AVPlayer on iOS — with lock-screen controls, queues, picture-in-picture, and optional access to the device media library.

> **`native:jump` is not sufficient** — rebuild with `php artisan native:run` after installing (native code must compile in).
>
> **Device library access** — set `NATIVEPHP_MEDIA_LIBRARY=true` (or `audio` / `video`) in `.env` and rebuild, or publish the config with `php artisan vendor:publish --tag=nativephp-media-config`.

## Features

- **Background playback** — continues when the app is backgrounded; Media3 MediaSessionService (Android), AVPlayer (iOS)
- **Lock screen & system controls** — lock screen, notification, Control Center, Bluetooth/headset, and Android 13+ media resume card
- **Queue management** — next/previous/skip-to, shuffle, repeat (off/one/all), and playback speed 0.25×–3×
- **Per-item resume** — automatically resumes each item from where it was last stopped
- **Interruption handling** — pauses on incoming calls and when headphones are unplugged
- **Video player** — full-screen with picture-in-picture; gesture-based on Android, AVPlayerViewController on iOS
- **Device media library** — opt-in listing of local music and video with titles, artists, and durations
- **Media probing** — tags, duration, dimensions, and embedded cover art from local or remote files

## Installation

```bash
composer require protendai/nativephp-media
php artisan native:plugin:register protendai/nativephp-media
php artisan native:run
```
