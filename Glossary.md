# Glossary

| Term | Meaning |
| --- | --- |
| Adapter | Code that translates between Kanka API records and portable world files. |
| Campaign | A Kanka world identified by a numeric campaign ID. |
| Generated branch | `kanka/live`, written by the tool and not edited by people. |
| Integration | Bringing accepted remote Kanka work from `kanka/live` into `main`. |
| Ledger | Local write-ahead record used to detect uncertain Kanka write outcomes. |
| Local ID | Stable human-readable world identifier such as `prince-maximilian`. |
| Mapping | Stored relationship between a local ID and Kanka numeric entity and child IDs. |
| Queue issue | A labelled GitHub Issue that records a validated Kanka webhook notification. |
| Remote change | A Kanka edit that has not yet been accepted into `main`. |
| Synchronization echo | A Kanka result matching a write the tool already recorded and verified. |
| Tombstone | A reviewed local deletion marker. It does not execute a Kanka deletion in v0.1. |
