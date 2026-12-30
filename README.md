# Tuar AI Releases

**Tuar AI** is a local-first AI assistant for Windows with agents and System Guardian.

- Website: https://tuarai.app
- Downloads: Official Windows installers (`Tuar-AI-Setup-<version>.exe`) and their `.sha256` checksum files are published on the [Releases](https://github.com/Tuar-AI/releases/releases) page once a public release is ready.

## Verifying a download

Every installer release includes a `.sha256` file. In PowerShell:

```powershell
Get-FileHash .\Tuar-AI-Setup-<version>.exe -Algorithm SHA256
```

Compare the output against the matching `.sha256` file. Tuar AI's built-in updater also verifies both the SHA-256 hash and an Ed25519 signature before installing any update.