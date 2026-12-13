### Improvements

- ASF 7 now targets the stable 7.0.0.12 release. The V7 asset no longer targets 7.0.0.11. ASF 6.3.11.7 remains supported.
- The scheduled ASF bump workflow opens a pull request instead of pushing to `main`. Direct pushes used to fail once branch protection required reviews and passing checks. The workflow now creates a `bump-asf-<version>` branch and opens the PR from it. If an open PR already exists for that branch, the run stops. If the branch is left over from a closed PR, the workflow deletes it and opens a new PR.

### Upgrade notes

No rule syntax changes in this release. Existing configurations keep working unchanged. ASF 6 users keep using `TradeManagerPlus.zip`. ASF 7.0.0.12 users use `TradeManagerPlus-V7.zip` and need .NET 11.

The scheduled bump workflow needs the `ARCHIBOT_GITHUB_TOKEN` secret. A PR opened with the default `GITHUB_TOKEN` does not start its checks, so the workflow stops without changing the reference when that secret is missing.

### Compatibility

| ArchiSteamFarm | Plugin asset | Target framework |
| --- | --- | --- |
| ASF 6.3.11.7 | `TradeManagerPlus.zip` | `net10.0` |
| ASF 7.0.0.12 | `TradeManagerPlus-V7.zip` | `net11.0` |

Verified with 112 tests on both build targets.
