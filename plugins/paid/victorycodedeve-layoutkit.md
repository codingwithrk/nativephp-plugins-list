---
name: "LayoutKit"
author: "Efekpogua Victory"
price: "$49"
version: "1.1.1"
license: "Proprietary"
source: "https://nativephp.com/plugins/victorycodedeve/layoutkit"
support: "mailto:support@viqecodes.com"
compatibility:
  nativephp: "^4.7"
  php: "^8.3"
  ios: "18.0+"
  android: "26+"
install:
  - "composer config repositories.nativephp-plugins composer https://plugins.nativephp.com"
  - "composer config http-basic.plugins.nativephp.com your@email.com your-license-key"
  - "php artisan vendor:publish --tag=nativephp-plugins-provider"
  - "composer require victorycodedeve/layoutkit"
  - "php artisan native:plugin:register victorycodedeve/layoutkit"
---

# LayoutKit

Native navigation presentation components for NativePHP Mobile. LayoutKit customizes the native bottom tab bar, while NativePHP keeps handling routing, tab selection, navigation stacks, and back behavior.

> **Price:** $49 one-time, or $35 with NativePHP Ultra.

## Features

- **11 tab bar presentations** for Android and iOS
- **Appearance customization** — style the native bottom tab bar
- **Selection animations** for tab changes
- **Responsive layout** support
- **Platform overrides** — tune Android and iOS separately
- **Configure from PHP or NativePHP Blade views**

## Installation

Premium plugins are installed from the NativePHP plugins repository and need your license credentials (found in your NativePHP Purchased Plugins dashboard).

```bash
composer config repositories.nativephp-plugins composer https://plugins.nativephp.com
composer config http-basic.plugins.nativephp.com your@email.com your-license-key
php artisan vendor:publish --tag=nativephp-plugins-provider
composer require victorycodedeve/layoutkit
php artisan native:plugin:register victorycodedeve/layoutkit
```

## Documentation

- [Getting started](https://viqecodes.com/plugins/layoutkit/docs/getting-started)
- [Tab styles](https://viqecodes.com/plugins/layoutkit/docs/tab-styles)
- [Reusable configurations and Blade](https://viqecodes.com/plugins/layoutkit/docs/reusable-configurations-and-blade)
- [Examples](https://viqecodes.com/plugins/layoutkit/docs/examples)
- [API reference](https://viqecodes.com/plugins/layoutkit/docs/api-reference)
