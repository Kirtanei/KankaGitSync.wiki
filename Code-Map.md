# Code Map

The application is a .NET CLI, not a reusable public SDK. These source files define the operational boundaries.

| Area | Responsibility | Source |
| --- | --- | --- |
| Commands | Parses CLI arguments, locks the repository, selects queue/full-fetch paths, and formats safe errors. | [CommandLine](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/CommandLine.cs) |
| Git | Runs Git without a shell, protects managed paths, writes `kanka/live` commits, and checks ancestry. | [GitRepository](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/GitRepository.cs) |
| Sync orchestration | Fetches snapshots, plans writes, blocks unsafe publication, and verifies results. | [SyncService](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/SyncService.cs) |
| Kanka translation | Maps Kanka entities and related resources to world files and stable mappings. | [KankaAdapter](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/KankaAdapter.cs) |
| Kanka transport | Applies HTTPS, pagination, rate-limit, redirect, and credential controls. | [KankaClient](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/KankaClient.cs) |
| Queue | Pages and validates GitHub Issues, then closes merged entries. | [GitHubIssuesClient](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/GitHubIssues.cs) |
| Publication | Computes managed changes and applies guarded writes with a durable ledger. | [Planner](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/Planner.cs), [PushExecutor](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/PushExecutor.cs), [OperationLedger](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/OperationLedger.cs) |
| Files and codecs | Parses/writes world YAML and Markdown; validates local references and schemas. | [WorldFiles](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/WorldFiles.cs), [YamlCodec](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/YamlCodec.cs), [ContentCodec](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/ContentCodec.cs) |
| Updating | Validates and installs the latest GitHub Release package. | [ToolUpdater](https://github.com/Kirtanei/KankaGitSync/blob/main/src/KankaGitSync/ToolUpdater.cs) |

Tests use simulated Kanka responses and temporary real Git repositories under `tests/KankaGitSync.Tests/`. The test groups mirror adapters, codecs, HTTP handling, synchronization, command/Git behavior, credentials, and tool updates.
