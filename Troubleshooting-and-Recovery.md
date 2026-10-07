# Troubleshooting and Recovery

Start with the error message. It is intentionally sanitized and does not print token values or HTTP response bodies. For an installer update, download the replacement from GitHub Releases, compare its SHA-256 with the release manifest, and run `gh attestation verify` before installation; `git kanka update` prints the same manual-update instructions for installer deployments.

```mermaid
flowchart TD
  F[Operation fails] --> W{Was a Kanka write attempted?}
  W -- No --> R[Correct configuration, queue, Git, or network problem]
  W -- Yes --> D[Run git kanka doctor]
  D --> X[Fetch and inspect actual Kanka and Git state]
  X --> C{Outcome known?}
  C -- No --> A[Reconcile manually, then acknowledge recovery]
  C -- Yes --> P[Resolve or commit the reviewed state]
```

| Symptom | Safe response |
| --- | --- |
| Queue is empty | Use `fetch --full` only when a complete scan is needed. |
| Queue issue is malformed | Fix or close the issue only after confirming its origin. Do not bypass validation. |
| `pull` has conflicts | Inspect `git status`, resolve deliberately, then commit. Queue issues remain open. |
| Push is blocked | Integrate `kanka/live` into `main`; do not force publication. |
| Interrupted write | Fetch, inspect Kanka, inspect the ledger, and reconcile before `doctor --acknowledge-recovery`. |
| Access appears to remove content | Check the token’s campaign role and visibility before treating it as deletion. |

`doctor --acknowledge-recovery` records that you reviewed unknown outcomes. It does not replay a write, bypass an integration block, or prove that Kanka contains the intended data.
