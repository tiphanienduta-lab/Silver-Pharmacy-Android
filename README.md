# Silver Pharmacy Android app

This project packages the original Silver Pharmacy `index.html` as a local Android WebView app.

## Offline behaviour
- The HTML, CSS and JavaScript are bundled inside the APK.
- The app opens from the bundled file, not from the Netlify website.
- WebView DOM storage is enabled and the app uses a stable HTTPS asset origin so `localStorage` can persist between launches.
- Medicine photos entered as remote URLs need internet; stock management itself does not.

## Build the APK
Open this folder in Android Studio (JDK 17, Android SDK Platform 35), wait for Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**. The debug APK is generated at:

`app/build/outputs/apk/debug/app-debug.apk`

Alternatively, push this project to a GitHub repository and run the **Build Silver Pharmacy APK** workflow under Actions. Download the `Silver-Pharmacy-debug-apk` artifact.

## Install and share
Install the debug APK on your Samsung phone. Android may ask you to allow installation from the app used to open the APK. Only install APKs you built or trust. Share the APK file with colleagues through WhatsApp.

## Data and backups
Inventory data is stored locally on each phone. It is not automatically synced between phones. Export a backup from one phone and import it on another if you need to copy the stock list. Keep backups private because they contain shop inventory and prices.

## Important
This is a debug build configuration for testing and direct sharing. For public distribution or long-term updates, create a signed release APK and keep its signing key safe.
