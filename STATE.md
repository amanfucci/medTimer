# Repository state

Snapshot verified on 2026-12-03. For the live tip, run `git rev-parse HEAD` locally and compare with `git ls-remote --heads origin`. The identifiers below describe the baselines immediately before this handoff was added.

| Fork branch | Baseline commit | App code at baseline |
| --- | --- | --- |
| [`main`](https://github.com/amanfucci/medTimer/tree/main) | `a26137f18228209260ea8aa2982b0ded08559990` | Default branch. Shared upstream-derived app base `3b4147fe84c18177377110fb317a7f34ed536554`, Room 26. The fork README links to the feature branch for preview code. |
| [`1925-overview-stocks`](https://github.com/amanfucci/medTimer/tree/1925-overview-stocks) | `606869bce9affa4e4a69d3fb00612a3d5ba86f6a` | Divergent preview app code, Room 27. Preview 6 app source is `acb502b128f7e865dfa796e1a744ea7be162cf35`. The baseline commit updates the README. |

These were the fork’s only remote branches at verification. The fork’s upstream is [Futsch1/medTimer](https://github.com/Futsch1/medTimer). [Upstream issue #1925](https://github.com/Futsch1/medTimer/issues/1925) was open. GitHub’s repository API reported Issues and Pull Requests disabled for the fork. Earlier work referenced fork PR #1 and an upstream comment attempt returned HTTP 403. Current PR availability and the ability to comment upstream remain unverified.

## Implemented on the preview branch

| Area | Verified implementation and code anchor |
| --- | --- |
| Overview | Optional taken-time sorting and live medicine name, icon, and color for history that can be associated with an existing medicine. Unresolved history falls back to saved appearance. Calendar retains saved appearance. `7461797`, `ac0cec7`, `0da41c2` |
| Stocks | Cross-medicine quantity, estimated daily use, days remaining and a linear projection chart. Tapping a medicine exposes refill and low-stock reminder actions. Daily use is displayed to at most two decimal places and time remaining as whole days. `7461797`, `c8fedd6`, `c2aaeef` |
| Tracking | Medicine and Substance modes, per-unit strengths, compounds in Medicine mode, saved per-substance dose amounts for Analysis, and fixed configured units across dose and stock editors. `0da41c2`, `c2aaeef`, `a97b6f3` |
| Symptoms | Dedicated management and Overview logging, on-demand and daily reminder modes, archival, and symptom history in backups. `dfef046`, `d49a56f`, `acb502b` |
| Analysis | Scrollable average symptom scores and medication timing series with day, week, and month grouping. Timing replaced the bar and pie charts. Substance totals, calendar, and event table remain available. `dfef046`, `d49a56f` |

See [preview source history](https://github.com/amanfucci/medTimer/commits/1925-overview-stocks) and [bundled Help](https://github.com/amanfucci/medTimer/tree/1925-overview-stocks/docs/help). The README on both branches documents the divergence, previews, and substantial Codex assistance.

## Release and verification

- [Debug preview 6](https://github.com/amanfucci/medTimer/releases/tag/overview-stocks-debug-6) is a prerelease. Its tag resolves to `acb502b128f7e865dfa796e1a744ea7be162cf35` and GitHub lists `MedTimer-foss-debug.apk` and `MedTimer-full-debug.apk` as assets.
- [GitHub Actions run 46923992626](https://github.com/amanfucci/medTimer/actions/runs/46923992626) is for that exact commit. Both APK builds and bundled Help validation passed in `compile-test`. Lint and unit-test jobs passed. The overall run failed. The coverage instrumented job and all four compatibility shard-0 jobs failed. All four shard-1 jobs passed on the API 28/36 phone/tablet matrix.
- The coverage job and one sampled shard-0 job show a failed `Run device tests` step in the API. The specific failing cases and root cause were not verified during handoff. Treat a shared failure across shard-0 jobs as a diagnostic lead.
- Prior development notes record 438 targeted JVM tests passing locally, both local debug flavors assembling, Android test source compiling, and FOSS app lint passing. These local runs were not repeated during the handoff. Compilation does not establish emulator execution.
- The [preview release notes](https://github.com/amanfucci/medTimer/releases/tag/overview-stocks-debug-6) document a signer change from preview 5 to 6. Preserve backups before any required uninstall. Recheck signers for future previews.

See [TASKS.md](TASKS.md) for remaining verification.
