# Kanka Git Sync

Kanka Git Sync records a Kanka campaign in a Git repository. Kanka remains available to players and the GM. Git records accepted history, reviews remote changes, and blocks unsafe publication.

> **Status:** v0.1 is not certified for a production campaign. Test it with a disposable campaign and complete the [acceptance checks](Disposable-Campaign-Acceptance) before relying on it.

> **AI transparency:** This project and its documentation are developed with AI assistance. Human review remains required for code, configuration, operational decisions, and campaign changes. Verify operational claims against the current release, `git kanka help`, and the linked source.

## Start here

1. [Install Git Kanka](Installation).
2. [Create a world repository and import a disposable campaign](First-Campaign-Import).
3. Follow the [daily workflow](Daily-Workflow).
4. Read [limits and unsupported features](Limits-and-Unsupported-Features) before using `push`.

## What the tool protects

- `main` is the accepted world history.
- `kanka/live` is the last Kanka state observed by the tool.
- A normal `fetch` or `pull` consumes the GitHub webhook queue. `fetch --full` reads the whole campaign.
- `push` fetches before writing and blocks when remote work has not been integrated.
- Deletion and permission changes are not sent to Kanka in v0.1.

## Find a task

| If you need to… | Read… |
| --- | --- |
| install or update the command | [Installation](Installation), [Updating Git Kanka](Updating-Git-Kanka) |
| learn the branches and queue | [Core Concepts](Core-Concepts), [Webhook Queue](Webhook-Queue) |
| bring Kanka edits into Git | [Remote Changes and Pull](Remote-Changes-and-Pull) |
| publish reviewed Git edits | [Publishing Local Changes](Publishing-Local-Changes) |
| fix an interrupted or conflicted operation | [Troubleshooting and Recovery](Troubleshooting-and-Recovery) |
| inspect implementation boundaries | [Architecture Overview](Architecture-Overview), [Code Map](Code-Map) |

Repository records: [ruleset](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/project-ruleset-v0.1.md), [security review](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/security-review.md), [verification](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/verification.md), and [acceptance procedure](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/acceptance.md).
