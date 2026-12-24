# android/

Committed Android project for Calcone.

- applicationId / namespace: `app.calcone.calculator` (permanent Play package name)
- compileSdk / targetSdk: 36, minSdk: 21
- Release signing: `android/key.properties`, written by CI from the
  `CALCONE_KEYSTORE_*` GitHub Actions secrets. A release build without it
  fails instead of falling back to the debug key. Never commit
  `key.properties` or any `.jks` file.
- CI (`.github/workflows/build_apk.yml`) builds the signed AAB for Play
  plus a release APK for phone testing.
