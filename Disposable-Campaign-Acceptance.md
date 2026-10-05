# Disposable Campaign Acceptance

Run these checks in a disposable campaign before production use. Record the tool version, Kanka role, campaign capabilities, API shapes, and results.

1. Create representative entities: character, location, organisation, tag, private content, player-editable content, properties, posts, relations, references, raw HTML, and unsupported metadata.
2. Initialize and import. Confirm `main` and `kanka/live` match. Validate and plan; require zero mutations.
3. Make a player Kanka edit. Fetch it, inspect the resulting Git data, and confirm `push` is blocked until integration.
4. Repeat with a GM edit made directly in Kanka.
5. Commit a local prose change, plan it, push it, fetch again, and require a zero-write plan.
6. Repeat publication checks for tags, a property, a post, and a relation. Inspect privacy directly in Kanka.
7. Create two published local entities with references to each other. Confirm mappings, references, and a zero-write second plan.
8. Remove a local file and record a tombstone. Confirm no Kanka deletion is attempted.
9. Test non-overlapping structured local/remote edits and competing prose edits. Confirm the first merges and the second conflicts.
10. Interrupt a write in a disposable campaign. Reconcile actual state before acknowledging recovery.
11. Inspect Git history, logs, and files for token leakage without printing token values.

Any failure involving preservation, privacy, or zero-change verification blocks production use. See the full [acceptance record](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/acceptance.md).
