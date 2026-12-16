# ZAYNMSNR Node Editor — Android Studio + Codemagic Project

## Build with Codemagic
1. Extract this ZIP.
2. Upload the complete `ZAYNMSNR-Node-Editor-Android` project to a GitHub repository.
3. Make sure `codemagic.yaml` is in the repository root, beside `settings.gradle`.
4. In Codemagic, add/connect that GitHub repository.
5. Select the `zaynmsnr-android` workflow from `codemagic.yaml`.
6. Start the build.
7. When the build succeeds, open the build's Artifacts section and download the APK.

The workflow uses `mac_mini_m2`, matching the macOS build instance selection used previously. If your Codemagic account does not offer that instance, choose an Android-capable instance available in your plan in Codemagic workflow settings.

## Build locally in Android Studio
1. Open this folder in Android Studio.
2. Wait for Gradle sync.
3. Use Build → Build Bundle(s) / APK(s) → Build APK(s).

## Included
- V5 offline editor in `app/src/main/assets/index.html`
- Android WebView launcher
- JavaScript and local storage enabled
- Android file picker for importing node images
- Codemagic workflow to build a debug APK

## Notes
- This project ZIP is source code; it is not itself an APK.
- The first build requires internet access to download Android Gradle Plugin and dependencies.
- The installed editor works offline.
- Debug APK is for testing and direct installation. A release APK/AAB should be signed before public distribution.
