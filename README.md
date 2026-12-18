# AK College — Student Scholarship Portal & Priority Alert APK

Static GitHub Pages website for downloading `AK-College.apk` (currently **v2.1.0 / Build 4**, SHA-256 `97497051DA771D27719F24CB0B148B3ED5391DE16F9A8C3A85725754859C1C1F`) and serving `version.json` for automatic in-app updates.

Students sign in using their registered **Mobile Number + Date of Birth** to view **only their own** Samaj Kalyan scholarship applications, objection details, fix steps, bank verification status, and audit trail, while keeping the 24/7 Priority Alert Siren and startup auto-updater active.

## Publishing New App Updates

Whenever a new `AK-College.apk` is built with a higher `versionCode`:
1. Update `AK-College.apk` in this repository.
2. Update `version.json` (`versionCode`, `versionName`, `sha256`, `sizeBytes`, `releaseNotes`).
3. Update `index.html` with the matching version and SHA-256.
4. Commit/push to `main` on `https://github.com/revengerspro1/AK-College`.

Every installed phone running **AK College v1.1.0+** checks `https://revengerspro1.github.io/AK-College/version.json` first thing on startup (and every 4 hours in the background) and pulls the verified update automatically.
