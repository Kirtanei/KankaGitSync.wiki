# Installation

Install Git Kanka as a .NET global tool. You need Git and the .NET 10 SDK on `PATH`.

## Install a checked-out build

Use this when developing the tool or before a GitHub Release exists.

```sh
dotnet restore --locked-mode
dotnet build -c Release --no-restore
dotnet test -c Release --no-build -p:CollectCoverage=true -p:CoverletOutputFormat=teamcity -p:Threshold=80 -p:ThresholdType=line -p:ThresholdStat=total
dotnet pack src/KankaGitSync -c Release --no-build -o artifacts/packages
dotnet tool install --global --add-source ./artifacts/packages KankaGitSync
git kanka help
```

Git invokes the installed `git-kanka` tool when you type `git kanka`. Use `git kanka help`, not `git kanka --help`; Git reserves the latter form for manual pages.

## Prerequisites

- Git with access to your world repository.
- .NET 10 SDK for local builds and installation.
- A Kanka personal API token for Kanka reads and writes.
- A GitHub token only when using the webhook queue or self-update.

The tool does not contact Kanka during installation. Do not install it inside the world repository unless that repository is deliberately also the tool source.

Next: [Updating Git Kanka](Updating-Git-Kanka) or [First Campaign Import](First-Campaign-Import).
