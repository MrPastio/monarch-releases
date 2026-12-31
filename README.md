# Monarch Releases

Windows installers and the signed update channel for Monarch, a free AI assistant that runs on your own computer.

Development stopped in October 2026. The last version is [0.3.0.101](https://github.com/MrPastio/monarch-releases/releases/tag/v0.3.0.101). You can still download it, but it gets no fixes.

*Установщики Monarch для Windows и подписанный канал обновлений. Разработка остановлена в октябре 2026 года, последняя версия 0.3.0.101.*

## Verify a download

The installer has no Authenticode certificate, so Windows SmartScreen may warn you. Compare its hash with `asset.sha256` in [`channels/stable/manifest.json`](channels/stable/manifest.json):

```powershell
Get-FileHash .\Monarch-Setup-0.3.0.101.exe -Algorithm SHA256
```

The manifest itself is signed with Ed25519. The signature is in `channels/stable/manifest.sig`.

## What is in this repository

- `channels/stable/`: the current manifest and its signature. Release workflows update both files in one commit, so do not edit them by hand.
- `contracts/`: JSON schemas for the manifest and the keyring.

The source code of Monarch is not public.
