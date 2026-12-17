# HuntBoard

A job application tracker: drag-and-drop kanban board, interview dates, follow-up reminders (phone notifications in the Android app), a job-description skill matcher, a weekly application goal, and funnel analytics (interview rate, best source, stalled applications). Data stays on your device; export/import as JSON or CSV.

Built as a single-file web app (`www/index.html`) and wrapped as an Android app with [Capacitor](https://capacitorjs.com).

## Find jobs
The **Find jobs** tab searches remote listings from Remotive and Arbeitnow and ranks them by match with your skills. "Save to board" adds a role; "Open posting & mark applied" opens the listing and tracks it as applied with a 5-day follow-up. It never submits applications for you. Listings link back to their source.

## Sync across devices
Data tab -> Sync. Uses a private Gist in your own GitHub account (classic token with only the `gist` scope). Paste the same token on each device. Edits and deletions merge by last change.

## Get the APK
1. Push this repo to GitHub (branch `main`).
2. Open the **Actions** tab, wait for **Build Android APK** to finish (about 5 minutes).
3. Download `HuntBoard.apk` from the **Releases** page (tag `latest`), or from the workflow run's Artifacts.
4. On your phone, open the APK and allow "install unknown apps" for your browser or file manager.

This is a debug-signed APK, fine for personal use. For Play Store release you need your own signing key.

## Run in a browser
Open `www/index.html`. No build step.

## Build locally
Needs Node 20+, JDK 21 and Android Studio or the Android SDK.
```
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
The APK lands in `android/app/build/outputs/apk/debug/`.
