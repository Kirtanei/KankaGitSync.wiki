# Command Reference

Run `git kanka help` for the installed command surface. Commands run from a world repository or its subdirectories unless noted otherwise.

## Setup and inspection

| Command | Effect |
| --- | --- |
| `init --campaign <positive-id>` | Creates initial configuration and ignore rules in an empty world repository. |
| `init-env` | Prompts for a Kanka token and writes an ignored root `.env`. |
| `validate` | Validates local world files without contacting Kanka. |
| `status` / `diff` | Shows local and remote branch state. |
| `publish <local-id>` | Marks an existing local resource for publication. |
| `delete <local-id>` | Records a tombstone; it deletes remotely only with `push --allow-delete`. |

## Synchronization

| Command | Effect |
| --- | --- |
| `import` | First full read; creates `kanka/live` and fast-forwards `main`. |
| `fetch [--full]` | Reads queued or full campaign state into `kanka/live`. |
| `pull` | Merges reviewed remote changes into `main`. |
| `plan` | Reads current campaign state and prints planned mutations without writing. |
| `push [--approve-privacy] [--allow-delete]` | Fetches, guards, applies minimal managed writes, and verifies. |
| `doctor [--acknowledge-recovery]` | Fetches and handles unresolved write outcomes conservatively. |

## Tool maintenance

| Command | Effect |
| --- | --- |
| `update` | Global tools download and validate the latest stable package. Installer deployments print manual download, checksum, and attestation-verification instructions. |

Use a campaign administrator token with visibility of all managed resources. Coordinate an editing pause during publication because Kanka has no documented conditional-write primitive.
