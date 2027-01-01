# FOCUS Android app

This is an Android Studio project wrapping the FOCUS study dashboard in an offline Android WebView.

## Build and install
1. Install Android Studio (with Android SDK 35).
2. Open this folder (`focus_android`) in Android Studio.
3. Allow Gradle sync to finish.
4. Connect an Android phone with USB debugging enabled, or create an emulator.
5. Press **Run** to install FOCUS.

To create an APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
The debug APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

## Included
- FOCUS dashboard and existing study tools from the supplied site
- Past-paper marks entry and percentage calculations
- Subject average bars and paper progress graph
- Offline page assets and browser local storage

Study data is stored on the device in the app's WebView storage. Uninstalling the app or clearing its data can remove that information, so export/backup important data from the app first.
