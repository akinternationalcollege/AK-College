# AK College — Student Scholarship Portal & Priority Alert APK

Static GitHub Pages website for downloading `AK-College.apk` (currently **v2.2.2 / Build 7**, SHA-256 `A5A6C654F5320AAB573832B3435940E13889DA8F15EDB9BEF8DE9AB30E4EA588`) and serving `version.json` for automatic in-app updates.

Students sign in using their registered **Mobile Number + Date of Birth** to view **only their own** Samaj Kalyan scholarship applications, objection details, fix steps, bank verification status, and audit trail, while keeping the 24/7 Priority Alert Siren and startup auto-updater active.

## Publishing New App Updates

Whenever a new `AK-College.apk` is built with a higher `versionCode`:
1. Update `AK-College.apk` in this repository.
2. Update `version.json` (`versionCode`, `versionName`, `sha256`, `sizeBytes`, `releaseNotes`).
3. Update `index.html` with the matching version and SHA-256.
4. Commit/push to `main` on `https://github.com/akinternationalcollege/AK-College`.

Every installed phone running **AK College v1.1.0+** checks `https://akinternationalcollege.github.io/AK-College/version.json` first thing on startup (and every 4 hours in the background) and pulls the verified update automatically.
