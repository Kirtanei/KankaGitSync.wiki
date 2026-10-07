# Limits and Unsupported Features

Git Kanka 1.0 certifies a narrow synchronization core: managed entity fields, tags, properties, posts, relations, and explicitly acknowledged tombstone deletion. Certification requires the release gates in [Testing, Verification, and Releases](Testing-Verification-and-Releases).

## Not write-managed

- Permissions.
- Binary assets and external-file contents.
- Detailed type/module fields outside the managed schema.
- Unknown modules and fields.

Raw API snapshots under `.kanka/remote/` preserve observed unsupported fields. Absence from `world/` is never deletion intent.

## Operational limits

- A campaign administrator token must be able to see every managed resource. Visibility depends on the token role; missing access can resemble missing content.
- Kanka writes affect live data. Kanka provides no documented conditional-write primitive, so coordinate an editing pause for each publication.
- Fetches are paginated rather than atomic snapshots; polling attribution is only a last-observed editor.
- Webhooks are notifications, not a source of truth. Use full fetches to recover from missed notifications.
- Deletes require a committed tombstone and `git kanka push --allow-delete`.

Read the [architecture record](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/architecture.md) for the technical limits.
