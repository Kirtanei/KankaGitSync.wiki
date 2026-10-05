# Command Reference

Run `git kanka help` for the installed command surface. Commands run from a world repository or its subdirectories unless noted otherwise.

## Setup and local inspection

| Command | Effect and requirements |
| --- | --- |
| `init --campaign <positive-id>` | Creates `.kanka/config.yml`, users file, and ignore rules. Run once in an empty world repository. |
| `init-env` | Prompts for a Kanka token and writes an ignored root `.env`. It preserves existing contents. |
| `validate` | Validates local world files without contacting Kanka. Blocks unsafe publication. |
| `status` | Shows local and remote branch state and possible Kanka attribution. |
| `diff` | Shows `main..kanka/live` for managed world and Kanka metadata paths. |
| `publish <local-id>` | Marks an existing local resource for publication. |
| `delete <local-id>` | Records a tombstone for review. It does not delete anything in Kanka in v0.1. |

## Reading Kanka

| Command | Kanka effect | Git effect |
| --- | --- | --- |
| `import` | Full first read. Requires no existing world or `kanka/live`. | Creates `kanka/live`, then fast-forwards `main`. |
| `fetch` | Reads validated queued entities only. Empty queue makes no Kanka request. | Updates `kanka/live` only. |
| `fetch --full` | Reads the complete campaign. | Updates `kanka/live` only. |
| `pull` | Reads queued entities when present. | Merges clean remote changes into `main`; closes matching queue issues after the finalized merge. |

`fetch` and `pull` require `KANKA_GITHUB_TOKEN` to read the queue. A queued Kanka read also requires a Kanka token. `fetch --full` requires only the Kanka token.

## Planning and publication

| Command | Kanka effect | Safety boundary |
| --- | --- | --- |
| `plan` | Full read; no write. | Requires a clean `main`; shows planned mutations. |
| `push` | Full read, minimal managed writes, full verification read. | Rejects unintegrated remote work and dirty `main`. |
| `push --approve-privacy` | Same as `push`. | Explicitly acknowledges visibility/publication changes. |
| `doctor` | Full read and ledger recovery check. | Refuses unresolved outcomes unless acknowledged. |
| `doctor --acknowledge-recovery` | Full read. | Records that a human reviewed uncertain outcomes; it does not replay writes. |

## Tool maintenance

| Command | Effect |
| --- | --- |
| `update` | Runs from any directory. Reads the latest stable private GitHub Release using machine-level `KANKA_GITHUB_TOKEN`, validates the package, and updates the global tool. |

Invalid arguments fail closed. Do not place credentials in command arguments. For examples and workflow context, read [Daily Workflow](Daily-Workflow) and [Configuration and Credentials](Configuration-and-Credentials).
