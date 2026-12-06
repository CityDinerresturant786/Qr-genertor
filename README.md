# UPI QR Generator Android app

This is a lightweight Android WebView wrapper around the UPI QR Generator page. The QR is generated in the app; there is no backend, account, Firebase, analytics, or payment verification. It does not process or confirm payments.

## Build an APK with GitHub (free)

1. Extract this ZIP.
2. Create a new GitHub repository (for example `upi-qr-generator-android`).
3. Upload the **contents** of this folder to the repository root (make sure `.github/workflows/build-apk.yml` is included).
4. Open the repository's **Actions** tab. If GitHub asks, enable Actions.
5. Select **Build Android APK** and press **Run workflow**, or push the files to `main` / `master` to trigger it automatically.
6. When the workflow finishes, open its run and download the **UPI-QR-Generator-APK** artifact. It contains `app-debug.apk`.
7. Install the APK on Android. You may need to allow installation from your browser or file manager.

## Notes

- This workflow creates an installable **debug APK**. It is suitable for personal testing and direct installation. A Play Store release requires a separately signed release build.
- The QR library is loaded from a public CDN, so an internet connection is needed the first time the QR feature loads.
- The app only creates UPI payment links and QR codes. It cannot detect or verify whether money was actually paid.
