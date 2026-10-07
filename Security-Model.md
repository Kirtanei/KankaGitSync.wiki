# Security Model

Git Kanka treats campaign content, credentials, remote JSON, YAML, Git paths, and pagination URLs as untrusted input.

| Boundary | Control |
| --- | --- |
| Kanka tokens | Read from environment or ignored root `.env`; removed from Git subprocess environments; never logged. |
| GitHub tokens | Used only for GitHub API requests; never written to configuration or diagnostics. |
| HTTP | HTTPS and expected hosts; redirects disabled for Kanka; bounded timeouts, pagination, and rate-limit handling. |
| Queue issues | Label, marker, event, URL, endpoint, and numeric ID validation before Kanka or Git changes. |
| Files | Managed paths must remain in the selected repository; symbolic links and submodules are rejected. |
| Git | No shell execution; explicit argument lists; temporary index for generated branch commits; compare-and-swap ref updates. |
| Publication | Full fetch before push; integration block; explicit privacy acknowledgement; minimal field patches; post-write verification. |
| Recovery | Durable intentions record uncertain writes; no blind automatic replay. |
| Installer supply chain | Versioned installers have a SHA-256 manifest and GitHub provenance attestations; they remain unsigned and can be blocked by Windows policy. |

Known boundary: Kanka does not provide a documented conditional-write API. The tool rereads before each write and verifies after it, but a human edit can still race in the interval. Coordinate an editing pause before publication.

Read the repository [security review](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/security-review.md) for the audited implementation details.
