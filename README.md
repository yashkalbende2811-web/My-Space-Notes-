# MySpace Notes — Android app project

A personal notes app packaged in a native Android WebView shell. Notes are saved locally on the device; there is no account or cloud sync.

## Easiest APK build (cloud)

This project includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`.

1. On GitHub, create a **new private repository** (or use an existing repository).
2. Upload the contents of this folder to the repository's `main` branch.
3. Open the repository's **Actions** tab and select **Build MySpace Notes APK**.
4. If it has not run automatically, choose **Run workflow**.
5. When the run finishes, open it and download the **MySpace-Notes-APK** artifact. Extract it to get `app-debug.apk`.
6. Transfer `app-debug.apk` to the Android phone and tap it to install. Android may ask permission to install from that source.

## Build locally

Open this folder in Android Studio with Android SDK Platform 35 installed, then run **Build → Build Bundle(s) / APK(s) → Build APK(s)**. The APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Privacy note

Notes use local browser storage on the device. They are not synced or backed up to an account. The PIN is a convenience lock, not encryption; do not store highly sensitive information.
