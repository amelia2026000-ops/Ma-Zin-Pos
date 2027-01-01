MA ZIN POS - ANDROID PROJECT (v1.6)

This is an Android Studio project wrapper for the Ma Zin POS v1.6 web app.
It is NOT a compiled APK yet. Android SDK/Gradle build tools are required to create the APK.

BUILD APK:
1. Install Android Studio on a computer.
2. Extract this ZIP.
3. Open the extracted 'ma-zin-android' folder in Android Studio (Open, not Import).
4. Allow Gradle sync and install the Android SDK platform requested by the project (API 35).
5. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
6. When the build finishes, click 'locate'. The debug APK is usually:
   app/build/outputs/apk/debug/app-debug.apk
7. Copy app-debug.apk to your Android phone and install it. If prompted, allow installing unknown apps for the file manager/browser you used.

OFFLINE:
The POS HTML/CSS/JS files are bundled inside the Android app, so the app screen itself does not need a web server or internet connection. Product records/images are stored locally in the app WebView storage on that phone. They do not sync to other devices.

IMPORTANT:
- Keep the same app installed when testing updates if you want to preserve its local data; uninstalling may erase app data.
- This project uses a debug build for testing. For public distribution, create a signed release APK in Android Studio and keep the signing key safe.
- Test sales, product image upload, currency switching, stock alerts and backup/export on the target phone before relying on it for real transactions.
