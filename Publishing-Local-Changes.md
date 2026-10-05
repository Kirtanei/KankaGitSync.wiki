# Publishing Local Changes

`push` sends reviewed, committed `main` changes to Kanka. It is not a Git remote push.

```mermaid
sequenceDiagram
  participant C as git kanka push
  participant K as Kanka
  participant G as Git history
  C->>K: full fetch
  C->>G: require kanka/live integrated into main
  C->>C: validate and build plan
  C->>K: create or patch managed fields
  C->>K: full verification fetch
  C->>G: advance kanka/live and verification refs
```

Before `push`, commit your world files and run `git kanka plan`. New resources require `publish: true`. Every new entity starts private. A plan that changes visibility or publication requires:

```sh
git kanka push --approve-privacy
```

The tool sends only managed field patches. It preserves unknown remote fields, permissions, and unsupported related resources. It does not delete Kanka resources in v0.1.

Stop after any failed write. Read [Troubleshooting and Recovery](Troubleshooting-and-Recovery); do not retry a potentially interrupted creation blindly.
