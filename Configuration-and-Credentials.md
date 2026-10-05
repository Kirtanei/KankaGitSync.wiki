# Configuration and Credentials

World configuration lives under `.kanka/`. Credentials do not.

| Location or variable | Purpose |
| --- | --- |
| `.kanka/config.yml` | Campaign ID and request rate. Commit it. |
| `.kanka/users.yml` | Kanka user roles and names. Commit it. |
| `.kanka/ids.yml` | Stable local-to-Kanka mappings. Generated and committed. |
| `.env` | Ignored local Kanka token and, if used by the queue, GitHub token. |
| `KANKA_TOKEN` / `KANKA_API_TOKEN` | Kanka bearer credential. A nonblank environment value overrides `.env`; `KANKA_TOKEN` wins between the two names. |
| `KANKA_GITHUB_TOKEN` | GitHub Issues access for queue operations. For `update`, set it as a machine environment variable with Contents: Read. |

`git kanka init-env` creates or preserves the root `.env` file and verifies that Git ignores it. Values are literal single-line entries; the parser does not expand shell variables or execute text.

Never place a token in `config.yml`, a command argument, Git history, a screenshot, or a support log. Git subprocesses receive neither Kanka token name.
