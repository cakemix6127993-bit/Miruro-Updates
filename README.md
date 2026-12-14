# Miruro Android updates

This public repository hosts the signed Miruro APK and the JSON update feed consumed by the app's manual **Update** button.

- `miruro-update.json` is the feed URL baked into the app.
- The feed points to `Miruro-1.6-updater.apk` and includes its SHA-256 checksum.
- Future builds must retain the same package name and signing key, increase the version code, upload the new APK, then update the feed.

The signing keystore is intentionally not stored here.