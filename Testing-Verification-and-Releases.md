# Testing, Verification, and Releases

Run from the source repository:

```sh
dotnet restore --locked-mode
dotnet format --no-restore --verify-no-changes
dotnet build -c Release --no-restore
dotnet test -c Release --no-build -p:CollectCoverage=true -p:CoverletOutputFormat=teamcity -p:Threshold=80 -p:ThresholdType=line -p:ThresholdStat=total
```

Coverage remains console-only. Temporary output belongs under ignored `artifacts/`.

## 1.0 release flow

1. Commit the intended version and create `v1.0.0-rc.1` from the final candidate commit.
2. The tag-triggered Windows workflow reruns all quality gates, packages the global tool, builds self-contained x64 and Arm64 installers, emits one SHA-256 manifest, creates provenance attestations, and attaches the assets and verification instructions to the release.
3. Verify downloaded RC assets with `Get-FileHash` and `gh attestation verify`; perform the disposable-campaign and clean-VM gates below.
4. Create `v1.0.0` only after every certification row passes; rerun the workflow and both smoke matrices for that final tag.

Never rewrite a failed release tag. Correct the issue, increment the version, and tag a new candidate. The complete release checklist is [release certification](https://github.com/Kirtanei/KankaGitSync/blob/main/docs/release-certification.md).
