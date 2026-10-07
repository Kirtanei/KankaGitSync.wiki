# Installation

Git Kanka 1.0 supports Windows 10 22H2 or later with Git for Windows 2.44 or later on `PATH`. Choose the self-contained `win-x64` or `win-arm64` installer from [GitHub Releases](https://github.com/Kirtanei/KankaGitSync/releases). It does not require the .NET SDK and does not bundle Git.

## Verify and install

Installers are unsigned, so SmartScreen or enterprise policy can block them. Download only from Releases, compare the installer hash with the release checksum manifest, and verify provenance before executing:

```powershell
Get-FileHash .\KankaGitSync-<version>-win-<architecture>-Setup.exe -Algorithm SHA256
gh attestation verify .\KankaGitSync-<version>-win-<architecture>-Setup.exe --repo Kirtanei/KankaGitSync
```

An attestation proves GitHub Actions build provenance; it does not make an unsigned installer trusted by Windows. The per-user installer adds its application directory to `PATH` and opens the setup wizard. Open a new terminal before running `git kanka help`.

## Global-tool route

The public .NET global-tool route remains supported for users who need it. It requires the .NET 10 SDK and Git on `PATH`:

```sh
dotnet tool install --global KankaGitSync
git kanka help
```

For development from a checkout, build and pack to `artifacts/packages`, then install with `dotnet tool install --global --add-source ./artifacts/packages KankaGitSync`.

The tool does not contact Kanka during installation. Next: [Updating Git Kanka](Updating-Git-Kanka) or [First Campaign Import](First-Campaign-Import).
