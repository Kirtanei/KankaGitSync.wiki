# Core Concepts

Git Kanka keeps two histories visible instead of choosing one editing surface.

| Term | Meaning |
| --- | --- |
| `main` | Accepted world history. Local changes become publish candidates only after commit. |
| `kanka/live` | Generated branch holding the last Kanka state observed by the tool. Do not edit it. |
| fetch | Reads Kanka state into `kanka/live`; it does not change `main`. |
| pull | Merges `kanka/live` into `main` when Git and semantic checks permit it. |
| plan | Computes prospective Git-to-Kanka writes without sending them. |
| push | Fetches, blocks unintegrated remote work, applies minimal writes, then verifies Kanka again. |

```mermaid
flowchart LR
  K[Kanka edit] --> L[kanka/live]
  L --> R[Review and merge]
  R --> M[main]
  M --> P[Plan and push]
  P --> K
```

The tool never treats an absent local file as permission to delete a Kanka resource. Deletion execution and permission management are disabled in v0.1.

Normal `fetch` and `pull` use queued webhook notifications. `fetch --full`, `import`, `plan`, `push`, and `doctor` perform complete campaign reads. Webhooks are notifications, not a replacement for reading Kanka state.
