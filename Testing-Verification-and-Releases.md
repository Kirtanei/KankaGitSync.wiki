# Testing, Verification, and Releases

Run these checks from the tool source repository:

```sh
dotnet restore --locked-mode
dotnet format --no-restore --verify-no-changes
dotnet build -c Release --no-restore
dotnet test -c Release --no-build -p:CollectCoverage=true -p:CoverletOutputFormat=teamcity -p:Threshold=80 -p:ThresholdType=line -p:ThresholdStat=total
dotnet pack src/KankaGitSync -c Release --no-build -o artifacts/packages
```

Coverage remains console-only. Temporary packages and test repositories belong under ignored `artifacts/`.

## Release flow

1. Update `<Version>` in `src/KankaGitSync/KankaGitSync.csproj`.
2. Run the checks above and commit the release candidate.
3. Push `main`.
4. Create and push the matching immutable tag, such as `v0.1.6`.
5. GitHub Actions reruns formatting, build, tests, coverage, package creation, and tag/version validation.
6. The release workflow attaches the `.nupkg` to the private GitHub Release.

Do not rewrite a failed release tag. Correct the issue, increment the version, and create a new tag.

The latest local verification record belongs in the repository [verification document](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/verification.md). Passing fixture tests does not replace [live acceptance](Disposable-Campaign-Acceptance).
