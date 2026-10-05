# Limits and Unsupported Features

Git Kanka v0.1 is intentionally non-destructive. It has not completed live-campaign acceptance.

## Not sent to Kanka

- Deletions, even after `git kanka delete` records a tombstone.
- Permission changes.
- Binary assets and external-file contents.
- Unsupported entity modules and type-specific fields outside the managed schema.

## Preserved but not authored

Raw API snapshots under `.kanka/remote/` retain observed unsupported fields and related data. The tool does not treat their absence from `world/` as deletion intent.

## Operational limits

- Kanka reads are paginated rather than atomic snapshots.
- The API does not provide a documented conditional-write primitive. The tool rereads before writes and verifies afterward, but an edit can still race between those steps.
- Visibility depends on the token’s campaign role. Missing access can resemble missing content.
- Polling attribution is only a last-observed editor, not a complete authorship history.
- A webhook is a notification. Use full fetches to recover from missed notifications.

Use an editing pause during publication, a disposable campaign during acceptance, and Git review before every push. The complete technical record is in the [architecture document](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/architecture.md).
