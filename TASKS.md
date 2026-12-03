# Tasks and open questions

Priorities are proposed for the next preview iteration. The completed features and evidence are in [STATE.md](STATE.md).

| Priority | Task | Acceptance criteria |
| --- | --- | --- |
| P0 before a further preview | Diagnose the five instrumented failures from [run 46923992626](https://github.com/amanfucci/medTimer/actions/runs/46923992626). Start with coverage and one failing shard, then compare the four shard-0 results. The cause is unknown. | Record the failing cases or attributable infrastructure error with links to reports or job logs. Reproduce relevant app failures with a focused device test. Verify the fix or infrastructure recovery in a new run at a named commit and record all job conclusions. |
| P1 | Complete or retrieve evidence of on-device preview verification for symptoms and Overview. | With synthetic data, exercise on-demand and daily logging, reminder delivery, same-day replacement, archival, and live Overview appearance after medicine edits. Verify signed medication timing, chart scrolling, day/week/month grouping, and access to substance totals on phone and tablet. Record device/API, exact commit, and what passed. |
| P1 | Verify upgrade and backup on an installed build. Automated backup tests exist. Completed device-level evidence was unavailable at handoff. | With synthetic records, open a pre-tracking database using the Room 26→27 migration. Restore a legacy backup into a profile with existing symptoms, then restore a new combined backup on a clean profile. Compare stock, historical events, composition, symptom definitions and scores, and the reminder schedule. An older backup without symptoms preserves local symptoms. A supplied symptom section replaces local symptom history. |
| P2 when publishing is authorized | Establish signer continuity and verify release assets. | Confirm artifact commit, both flavors, app ID, stored digests, and signer fingerprints. If the signer differs from the previous release, verify backup/restore on a clean install and include that upgrade path in release notes. |
| P2 when tracking updates are requested | Verify which external issue or PR can be updated. | Check repository capabilities, permissions for upstream #1925, and the existence and accessibility of any fork PR before writing. Record the actual URL and result. |

## Unresolved questions

- What causes the device-test failures? The shard pattern suggests a common case or setup path, but the available job metadata does not establish a cause.
- What is the intended future relationship between `main`, the preview branch, and upstream? Both branches carry documentation, and the feature changes remain on the preview branch. An integration or upstream submission decision is still open.
- Is the current APK signing setup suitable for installs over the prior preview? Compare fingerprints from the specific signed APKs before declaring compatibility.
