# Architecture Overview

Git Kanka is a command-line bridge between a Git world repository and a Kanka campaign. It uses Git branches for reconciliation rather than maintaining a second version-control system.

## System context

```mermaid
C4Context
title Git Kanka system context
Person(gm, "GM or contributor", "Edits a world repository and Kanka")
Person(player, "Player", "Edits campaign content in Kanka")
System(cli, "Git Kanka CLI", "Reads, plans, and synchronizes managed campaign data")
System_Ext(kanka, "Kanka", "Campaign editing surface and API")
System_Ext(github, "GitHub", "World repository, queue issues, and release assets")
System_Ext(relay, "Webhook relay", "Receives Kanka notifications and creates queue issues")
Rel(gm, cli, "Runs Git Kanka")
Rel(gm, github, "Reviews Git history")
Rel(player, kanka, "Edits campaign")
Rel(cli, kanka, "Reads and writes managed fields over HTTPS")
Rel(kanka, relay, "Sends webhook notifications")
Rel(relay, github, "Creates queue issues")
Rel(cli, github, "Reads/closes queue issues and downloads releases")
```

The relay is external configuration. Git Kanka does not host an inbound webhook server.

## Containers

```mermaid
C4Container
title Git Kanka containers
Person(user, "User")
System_Boundary(tool, "Git Kanka") {
  Container(cli, "CLI command layer", ".NET", "Parses commands and enforces workflow")
  Container(sync, "Sync service", ".NET", "Fetches, plans, pushes, verifies")
  Container(adapter, "Kanka adapter/client", ".NET", "Maps records and performs guarded HTTP")
  Container(queue, "GitHub queue client", ".NET", "Validates issues and closes merged entries")
  Container(git, "Git repository adapter", ".NET/Git", "Reads branches and writes generated commits")
}
System_Ext(kanka, "Kanka API")
System_Ext(github, "GitHub API")
System_Ext(world, "World repository")
Rel(user, cli, "Runs commands")
Rel(cli, sync, "Orchestrates operations")
Rel(cli, queue, "Consumes queue")
Rel(sync, adapter, "Reads and writes managed data")
Rel(sync, git, "Updates kanka/live")
Rel(git, world, "Uses Git plumbing")
Rel(adapter, kanka, "HTTPS")
Rel(queue, github, "HTTPS")
```

## Component map

```mermaid
C4Component
title Git Kanka CLI components
Container_Boundary(app, "KankaGitSync") {
  Component(command, "CommandLine", "C#", "Dispatches commands")
  Component(sync, "SyncService", "C#", "Fetch, plan, push, verify")
  Component(git, "GitRepository", "C#", "Safe Git process and refs")
  Component(adapter, "KankaAdapter", "C#", "World/API mapping")
  Component(client, "KankaClient", "C#", "Rate-limited API requests")
  Component(queue, "GitHubIssuesClient", "C#", "Webhook queue")
  Component(planner, "Planner", "C#", "Managed mutations")
  Component(push, "PushExecutor", "C#", "Guarded API writes")
  Component(ledger, "OperationLedger", "C#", "Write recovery")
  Component(updater, "ToolUpdater", "C#", "Release package update")
}
Rel(command, sync, "Uses")
Rel(command, git, "Uses")
Rel(command, queue, "Uses")
Rel(command, updater, "Uses")
Rel(sync, adapter, "Uses")
Rel(sync, planner, "Uses")
Rel(sync, push, "Uses")
Rel(sync, ledger, "Uses")
Rel(adapter, client, "Uses")
Rel(push, client, "Uses")
```

The component names above describe implemented code. Explicit tombstone deletion requires `--allow-delete`. Permission management, binary synchronization, and an inbound webhook server remain deferred. Kanka writes need an editing pause because the API has no documented conditional-write primitive.
