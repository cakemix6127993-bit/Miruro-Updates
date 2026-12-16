# Miruro Android updates

This public repository hosts the signed Miruro APKs and the JSON update feed consumed by the app's manual **Update** button.

- `miruro-update.json` is the HTTPS feed URL baked into the app; it currently advertises version 1.10 (Android version code 21).
- The feed points to `Miruro-1.10-tablet.apk` and includes its SHA-256 checksum.
- Future updates must retain the same package name and signing key, and increase Android's internal version code. Small fixes can keep the same displayed version name; reserve a new displayed version for substantial updates.

The signing keystore is intentionally not stored here.
