# Ma Zin POS – MVP

A browser-based POS prototype for Windows, Android and iPhone browsers.

## Run on Windows 10
1. Extract the ZIP file.
2. Open the `smart-pos-mvp` folder.
3. Double-click `index.html` to open it in Chrome or Edge.

## Current prototype features
- Sales cart and checkout
- Product inventory and category filters
- Category illustrations in the sales catalog
- Thai baht (฿) currency display
- Low-stock alerts when quantity is below 2
- Sales history and CSV product export
- Browser local storage and basic offline caching when served/installed appropriately

This is a prototype, not yet a production-ready multi-device synchronized system or native Windows/Android/iOS app. Back up browser data before clearing browser storage.


## Android phone install (PWA)
1. Host this folder on an HTTPS website (or run it from a local development server).
2. Open the website in Chrome on Android.
3. Use Chrome menu > Install app (or Add to Home screen).
4. The Ma Zin POS icon is included in `icons/`.

Note: this package is an installable PWA, not a compiled Android APK. A real APK needs an Android build environment (Android SDK/Gradle or Android Studio) and signing before distribution.


## Ma Zin POS v1.6 household-goods icon and offline cache
- App icon now shows household goods only (no phone/headphones).
- Service worker precaches the app shell and icon assets for offline use after the first successful load/install.
- First-time installation still requires the app to be served from HTTPS (or a local development server). This ZIP is not a compiled APK.
