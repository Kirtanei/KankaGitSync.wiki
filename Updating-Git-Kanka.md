# Updating Git Kanka

Use the installed tool to download the latest stable package from the private GitHub Releases page:

```sh
git kanka update
```

Run it from any directory. It does not read a world repository or contact Kanka.

## One-time machine setup

Set `KANKA_GITHUB_TOKEN` as a user or machine environment variable. It needs **Contents: Read** access to `Kirtanei/KankaGitSync`.

```powershell
setx KANKA_GITHUB_TOKEN "your-token"
```

Open a new terminal after `setx`. Keep the token out of command history, tracked files, screenshots, and diagnostics. The updater validates the release tag, expected package name, and package identity before invoking `dotnet tool update`.

If the installed version is current, the command exits successfully without changing the installation. A failed lookup, download, validation, or installer run leaves the existing version in place.
