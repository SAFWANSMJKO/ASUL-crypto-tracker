# AŞŪL Crypto Tracker — Flutter Android project

This is a Flutter Android shell around the supplied original AŞŪL web app. The original `index.html`, CSS, JavaScript, icons, font and artwork are kept in `assets/web/` unchanged, so its existing interface and CSS/SVG animations remain the source of truth. This is a WebView-based Flutter package, not a rewrite of every screen into native Flutter widgets.

## Build APK

1. Install Flutter stable (with Android SDK / Android Studio) and accept Android licenses.
2. From this directory run:

   ```sh
   flutter pub get
   flutter run
   flutter build apk --release
   ```

3. APK output: `build/app/outputs/flutter-apk/app-release.apk`.

## Important compatibility notes

- The supplied original app was an installable PWA, not an existing Flutter project. It includes a restrictive Content-Security-Policy, remote blockchain/price API calls, local browser storage, a service worker and browser notification logic.
- The original files are preserved byte-for-byte under `assets/web/`; this wrapper loads `index.html` as a Flutter asset. WebView behavior for `file://` origin, CORS, service workers, WebCrypto, notifications and biometric APIs can differ from Chrome. Test wallet/network/alert/lock flows on a real Android device before release.
- The wrapper does not silently claim native biometric or push-notification integration. Those need a dedicated native bridge and explicit testing if the original browser implementation does not work in WebView.
- Do not enter seed phrases or private keys. The original README says the app does not require them.
