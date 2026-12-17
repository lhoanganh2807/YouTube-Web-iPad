# YouTube Web iPad

A lightweight native iPadOS wrapper for https://www.youtube.com/ using WKWebView.

## Features
- Persistent website data and Google sign-in cookies through the default WKWebsiteDataStore.
- JavaScript, DOM storage and HTML5 media playback.
- YouTube's own web player and native WebKit video fullscreen presentation.
- Landscape and portrait orientation support.
- Opens YouTube and Google sign-in flows inside the app; external non-web URL schemes are handed to iPadOS.

## Build
GitHub Actions builds an unsigned IPA on macOS. Download the `YouTube-Web-IPA` artifact from the workflow run and install it with TrollStore.

## Notes
This app uses the official YouTube website. It does not bypass YouTube restrictions, remove ads, or grant private system entitlements. WebKit and iPadOS still control protected media, DRM, autoplay, and available browser capabilities.
