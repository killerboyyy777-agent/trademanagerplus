### Improvements

- **ASF 7 now targets the stable 7.0.0.11 release.** The V7 asset targets the stable ASF 7 release instead of the earlier 7.0.0.9 release candidate. ASF 6.3.11.7 remains supported.
- The scheduled bump workflow now points at the 7.0.0.11 reference branch.

### Upgrade notes

No rule syntax changes in this release. Existing configurations keep working unchanged. ASF 6 users keep using `TradeManagerPlus.zip`. ASF 7.0.0.11 users use `TradeManagerPlus-V7.zip` and need .NET 11.

### Compatibility

| ArchiSteamFarm | Plugin asset | Target framework |
| --- | --- | --- |
| ASF 6.3.11.7 | `TradeManagerPlus.zip` | `net10.0` |
| ASF 7.0.0.11 | `TradeManagerPlus-V7.zip` | `net11.0` |

Verified with 112 tests on both build targets.
