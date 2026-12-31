# Stable channel

`manifest.json` describes the current release, `manifest.sig` is its Ed25519 signature. The release workflow replaces them together. Never put an unsigned manifest here: the updater checks the signature.
