# AK College — APK Download & Auto-Update Website

Static GitHub Pages website for downloading `AK-College.apk` and serving `version.json` for automatic in-app updates.

## Publishing New App Updates

Whenever a new `AK-College.apk` is built with a higher `versionCode`:
1. Update `AK-College.apk` in this repository.
2. Update `version.json` (`versionCode`, `versionName`, `sha256`, `sizeBytes`, `releaseNotes`).
3. Update `index.html` with the matching version and SHA-256.
4. Commit/push to `main` on `https://github.com/revengerspro1/AK-College`.

Every installed phone running **AK College v1.1.0+** checks `https://revengerspro1.github.io/AK-College/version.json` first thing on startup (and every 4 hours in the background) and pulls the verified update automatically.
