# Remote Changes and Pull

Run `git kanka pull` to consume queue entries, update `kanka/live` for the affected entities, and merge clean remote work into `main`.

```mermaid
sequenceDiagram
  participant K as Kanka
  participant W as Webhook relay
  participant G as GitHub Issues
  participant C as git kanka pull
  participant R as World repository
  K->>W: created, edited, or deleted entry
  W->>G: labelled queue issue
  C->>G: read and validate open queue
  C->>K: fetch affected entity when queued
  C->>R: commit generated kanka/live state
  C->>R: merge into main
  C->>G: close issues after clean merge
```

An empty queue does not require Kanka credentials. `pull` can still merge an already-fetched `kanka/live` branch. A conflict leaves Git’s normal conflict state intact and leaves queue issues open.

The tool can merge independent YAML-field edits. Competing prose edits, privacy changes, and delete/edit conflicts require a human decision. Do not edit `kanka/live` directly. Use ordinary Git conflict resolution, commit the chosen result, and run `git kanka plan` before any later publication.
