# Daily Workflow

Use this loop for remote changes made in Kanka:

```sh
git kanka fetch
git kanka status
git kanka diff
git kanka pull
git log -1 --oneline
```

`fetch` consumes open queue issues and updates only `kanka/live`. If the queue is empty, it makes no Kanka request. `pull` consumes the same queue, fetches targeted records when needed, creates a clean merge commit, and closes the matched queue issues only after the merge completes.

Use this loop for local edits:

```sh
git kanka validate
git add world
git commit -m "Describe the new location"
git kanka plan
git kanka push
```

Do not publish from a dirty working tree. `plan` and `push` read the full campaign first. `push` refuses to write while `kanka/live` contains remote work that `main` does not include. Use a campaign administrator token with visibility of every managed resource and coordinate an editing pause while publishing: Kanka writes affect live data and has no documented conditional-write API.

If Kanka and Git changed the same prose or privacy setting, resolve the conflict deliberately. Read [Remote Changes and Pull](Remote-Changes-and-Pull) before forcing a manual Git resolution.
