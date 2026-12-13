# Floating Ghost Image - Debug APK

Download the latest debug APK (version 1.7): [app-debug.apk](https://github.com/maikoolfx/floating-ghost-image-apk/releases/download/v1.7-multi-image/app-debug.apk).

The v1.7 update lets you select up to 10 gallery images at once. The previous [v1.6 debug APK](https://github.com/maikoolfx/floating-ghost-image-apk/releases/download/v1.6-debug-overlay-picker/app-debug.apk) remains available as a backup.

This APK is debug-signed for testing and is not a Play Store or production release build. Android may ask you to allow installing apps from your browser.

## Build from source

1. Clone the [source repository](https://github.com/rvoidex7/floating-ghost-image).
2. Install JDK 17 or newer and Android SDK Platform 36.
3. From the repository root on Windows, run:

   ```powershell
   .\gradlew.bat :app:assembleDebug
   ```

4. The APK is created at `app\build\outputs\apk\debug\app-debug.apk`. To install it with ADB:

   ```powershell
   adb install -r app\build\outputs\apk\debug\app-debug.apk
   ```

Run unit tests and build with:

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug
```