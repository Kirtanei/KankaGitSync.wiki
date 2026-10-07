# Disposable Campaign Acceptance

Run this matrix with a disposable campaign, campaign administrator token, separate player account, and an editing pause during writes. Record sanitized Kanka/API observations, tool/Windows/Git versions, and pass/fail evidence.

1. Prove zero-write initial import, zero-change plan, and repeated fetch.
2. Exercise owner and player UI edits; both must reach `kanka/live` and block push until review.
3. Round-trip managed entities, tags, properties, posts, relations, privacy, cross-references, and circular references.
4. Prove unmanaged fields and permissions remain unchanged.
5. Prove non-overlapping merges, competing-edit conflicts, privacy conflicts, and explicit tombstone acknowledgement.
6. Use a forwarding HTTPS proxy that drops a successful update and create response; prove durable intent, refetch recovery, no blind replay, and manual reconciliation.

Any preservation, zero-change, recovery, or verification failure blocks the release. See the repository [release certification checklist](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/release-certification.md).
