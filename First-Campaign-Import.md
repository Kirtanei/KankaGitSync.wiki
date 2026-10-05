# First Campaign Import

Use a separate Git repository for each world. Start with a disposable Kanka campaign. A production import is not yet certified.

```sh
mkdir my-world
cd my-world
git init -b main
git kanka init --campaign 123
git add .gitignore .kanka
git commit -m "Configure Kanka synchronization"
git kanka init-env
```

`init-env` prompts for a Kanka token without echoing it. It writes `KANKA_API_TOKEN` to the ignored `.env` file in the world repository root. The token should belong to a campaign administrator who can read all managed content.

```sh
git kanka import
git kanka validate
git kanka plan
```

`import` creates `kanka/live`, fast-forwards `main` to the observed Kanka state, and refuses to run again after a world exists. The first `plan` must show zero writes. If it does not, stop and inspect the imported data before using `push`.
