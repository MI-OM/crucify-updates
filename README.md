# Crucify signed rule updates

This public repository distributes signed Crucify rule-update packages only. The application source remains in the separate private repository `MI-OM/crucify`.

Each published GitHub Release must include these three assets:

- `release-key-rotation.json`
- `adult-content.signed-update.json`
- `gambling.signed-update.json`

The Android app downloads the assets anonymously from the latest release and verifies them against its embedded trust root before applying any update. Package contents are public. Never publish private signing keys, passphrases, or unrelated source files here.