# Samarpan

A private mantra japa, mala counter and meditation tracker. The app lives in `www/` and is wrapped for Android with Capacitor.

## Get the APK
Every push to `main` builds a debug APK on GitHub. Download `Samarpan.apk` from the **latest** release, or from the build's Artifacts under the Actions tab. On the phone, open it and allow installs from your browser or files app.

## Build locally
Needs Node 20, Java 17 and the Android SDK.

```
npm install
npx cap add android
npm run build:apk
```
The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

## Notes
- Data is saved on the phone (local storage) and is separate from the web version.
- Haptics use the native Android haptics plugin.
