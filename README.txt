NEXA ANDROID APP - FREE BUILD SETUP

This is an Android WebView wrapper for https://nexaa.duckdns.org/.
It does not copy or modify your Oracle-hosted website. The app loads the live site.

PACKAGE: com.nexaa.app
APP NAME: Nexa
MINIMUM ANDROID: 6.0 (API 23)

BUILD WITHOUT INSTALLING ANDROID STUDIO ON YOUR PC (GitHub Actions):
1. Create a NEW GitHub repository (public is simplest for free Actions usage).
2. Upload all files/folders from this ZIP to the repository's main branch.
3. Open the repository's Actions tab.
4. Select "Build Nexa APK" and click "Run workflow" if it did not start automatically.
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run, scroll to Artifacts, and download "Nexa-debug-apk".
7. Extract the downloaded ZIP. The APK inside is app-debug.apk.
8. Transfer it to your Android phone and install it. Android may ask you to allow installs from that browser/file manager.

NOTES:
- This debug APK is for direct testing/installing, not Play Store publication.
- A Play Store release needs a signed release AAB and a Google Play developer account; Google charges a one-time registration fee.
- The build environment used for this chat does not have the Android SDK installed, so this ZIP contains the complete build project and an automated free build workflow, not a precompiled APK.
- The app requires the website to be reachable over HTTPS. If the DuckDNS hostname or Oracle server is down, the app cannot load the site.
