---
name: "Parallax"
author: "MatseVH"
price: "Free"
version: "1.0.0"
license: "MIT"
github: "https://github.com/Matse2005/nativephp-parallax"
support: "https://nativephp.com/plugins/shortdramadb/nativephp-parallax"
compatibility:
  nativephp: "^4.0"
  ios: "17.0+"
  android: "26+"
install:
  - "composer require shortdramadb/nativephp-parallax"
  - "php artisan native:plugin:register shortdramadb/nativephp-parallax"
---

# Parallax

A native `<native:parallax>` container whose children scroll slower than the page — position is read natively each frame with no PHP scroll events. Ideal for hero images on detail pages.

> **Jump preview** — the renderer compiles into app builds, so the parallax element is invisible in the Jump preview app.

## Features

- **`speed` attribute** (default `0.5`) — fraction of scroll the children follow; `1` scrolls with the page, `0` stands still
- **`stretch` attribute** (default `true`, iOS only) — pulling down past the top stretches the children upward
- **Clip at bottom** — children slide out from under the container's bottom edge
- **No PHP scroll events** — position is polled natively each frame
- **Overlay tip** — fades and overlays go beside the container in a `stack`, not inside it, so they scroll at full speed

## Usage

```blade
<native:scroll-view class="w-full flex-1">
    <native:parallax speed="0.5" class="w-full h-[520px]">
        <native:image :src="$poster" fit="cover" class="w-full h-full" />
    </native:parallax>
</native:scroll-view>
```

## Installation

```bash
composer require shortdramadb/nativephp-parallax
php artisan native:plugin:register shortdramadb/nativephp-parallax
php artisan native:run
```
