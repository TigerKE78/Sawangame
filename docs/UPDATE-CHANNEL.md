# SAWAN CITY update channel

## Repository

This repository is the source of truth for update metadata:

- `launcher-update.json`: launcher release metadata.
- `manifest.json`: live game/client file manifest (publish only after every file URL, byte size, and SHA-256 is verified).
- `manifest.example.json`: schema example only; never use it as the live manifest.

## Large game/client package

Store the 5–10 GB game/client archive in Google Drive. Keep only version metadata and per-file records in GitHub. For each downloadable file, publish an HTTPS URL, exact byte size, and SHA-256. Do not publish a live `manifest.json` with an empty `files` array: the launcher could otherwise treat an incomplete installation as current.

## Launcher release

Build and test the launcher package first, upload the ZIP to a GitHub Release, then update `launcher-update.json` with the actual release URL, exact ZIP size, and SHA-256. Increase `version` only after the asset is available.

## Safety

Never commit game binaries, credentials, access tokens, database files, or user settings. The updater must preserve `settings.json`, `server_config.json`, logs, cache, game data, and `ClientAddons`.
