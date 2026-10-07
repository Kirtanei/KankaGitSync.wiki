# Updating Git Kanka

Installer deployments upgrade manually. Download the matching current installer from [GitHub Releases](https://github.com/Kirtanei/KankaGitSync/releases/latest), compare its SHA-256 with the attached checksum manifest, verify provenance, then run it:

```powershell
Get-FileHash .\KankaGitSync-<version>-win-<architecture>-Setup.exe -Algorithm SHA256
gh attestation verify .\KankaGitSync-<version>-win-<architecture>-Setup.exe --repo Kirtanei/KankaGitSync
```

`git kanka update` detects installer deployments and prints these instructions without downloading or changing files. It remains the update path for public .NET global-tool installations:

```sh
git kanka update
```

Run it from any directory. The updater reads the latest stable GitHub Release, validates the release tag, expected package name, and package identity, then invokes `dotnet tool update`. It does not contact Kanka. A failed lookup, download, validation, or tool update leaves the existing global tool unchanged.
