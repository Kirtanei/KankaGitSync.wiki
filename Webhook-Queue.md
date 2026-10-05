# Webhook Queue

The queue makes ordinary fetches fast. Kanka sends a notification to a relay, and the relay records a GitHub Issue in the world repository. Git Kanka reads only open issues carrying the `kanka-webhook` label.

The issue body must begin with this machine-readable marker and contain one event and one Kanka URL on separate lines:

```text
<!-- kanka-webhook-queue:v1 -->
event=edited
url=https://app.kanka.io/...
```

Supported events are `created`, `edited`, and `deleted`. The tool validates the marker, event, HTTPS URL, Kanka host, endpoint, and numeric record identity before reading Kanka. A malformed issue stops the operation without changing Kanka or Git.

Configure the relay outside this repository. It must keep GitHub and relay credentials secret. The tool does not host a webhook receiver.

Use `git kanka fetch --full` when you need a complete scan, when the queue may have missed events, after changing adapter behavior, or during `plan`, `push`, `doctor`, and initial `import`. Queue issues are closed after a clean finalized pull, not after a conflict or failed close request.
