# MedTimer for Android — divergent fork

This is **amanfucci/medTimer**, a divergent fork of Florian Fetz’s open-source Android medication reminder app. The fork adds stock forecasting and refill actions, medicine and substance tracking, symptom logging, and new Analysis charts.

The fork maintains the stock, symptom and analysis features on **`main`**. The original feature history is on `1925-overview-stocks`. The fork publishes debug prereleases. Upstream store listings distribute the original app. [Fork source](https://github.com/amanfucci/medTimer/tree/main) · [Compare with upstream](https://github.com/Futsch1/medTimer/compare/main...amanfucci:medTimer:main) · [Upstream MedTimer](https://github.com/Futsch1/medTimer)

## Install the fork

Get the newest published build and signing details from [GitHub releases](https://github.com/amanfucci/medTimer/releases). The fork debug builds run on Android 9 (API 28) or later.

| APK | Variant |
| --- | --- |
| `MedTimer-foss-debug.apk` | Runs without Google Play Services. |
| `MedTimer-full-debug.apk` | Includes Google Play Services support for location-based snooze. |

The fork’s debug application ID is `com.futsch1.medtimer.debug`, so it can be installed alongside the upstream store app. The debug key has changed between previews, and a fresh CI build can use a different key. Export a JSON backup with medicines and events, and include symptoms if you use them, before replacing an installation signed with a different key. [Android app signing](https://developer.android.com/studio/publish/app-signing)

## What this fork adds

### Overview and dose history

- Turn on **Settings → Display settings → Sort Overview by taken time** to order taken doses by their recorded time within the selected day. Other entries use their reminder time.
- Linked history shows the medicine’s current name, icon, and color, including additional doses logged by selecting a medicine. Custom entries and older records without a reliable medicine link keep their saved appearance.

[Review and record events](https://github.com/amanfucci/medTimer/blob/1925-overview-stocks/docs/help/review-events.md)

### Stocks and refill actions

- The **Stocks** tab shows remaining quantities, estimated daily use, and estimated time to depletion for all medicines in one table. Its chart compares projected stock as a share of each medicine’s current quantity.
- Forecasts use the next 28 calendar days of active dose reminders. For a variable reminder with no usable scheduled amount, the forecast uses recent taken doses linked to that reminder. The table displays daily use with up to two decimals and time left in whole days.
- Tap a medicine to refill by its configured amount, set a refill amount, create a low-stock reminder, or enable one with its saved settings.

[Stock tracking and reminders](https://github.com/amanfucci/medTimer/blob/1925-overview-stocks/docs/help/stock-handling.md)

### Medicine mode, Substance mode, and compound medicines

Open **Medicine → Medicine stock → Tracking mode** and enter the medicine unit, the substances it contains, and each substance’s strength per unit.

| Mode | What you enter and see in Overview and Stocks |
| --- | --- |
| **Medicine mode** | A count of medicine units, such as pills, capsules, or drops. |
| **Substance mode** | The measured amount of one substance, such as milligrams. Available for single-substance medicines. |

Compound medicines use **Medicine mode**. Analysis reports the saved amount of each substance. For example, logging one pill containing 45 mg of substance X takes one pill out of stock and records 45 mg of X in Analysis.

Dose and stock fields with a known unit show it beside the numeric input. This applies to scheduled and linked reminders, additional and variable doses, historical event edits, and stock and refill quantities. Change a configured unit in **Tracking mode**. [Tracking modes and units](https://github.com/amanfucci/medTimer/blob/1925-overview-stocks/docs/help/stock-handling.md#choose-what-to-track)

### Symptoms and daily logging

- Create named symptoms with a custom whole-number scale, such as 0–10. Choose **On demand** for multiple readings or **Once a day with reminder** to get a reminder at a chosen local time.
- In **Overview**, select a day and tap **Log symptoms**. Readings appear below medication entries. Logging a daily symptom again replaces its latest reading for that day.
- Archive a symptom to stop its reminders and remove it from the logging list. Its readings remain available in Overview and Analysis. Once a symptom has a reading, its scale stays fixed.

[Set up and log symptoms](https://github.com/amanfucci/medTimer/blob/1925-overview-stocks/docs/help/symptoms-and-analysis.md)

### Analysis and backups

- **Medication timing** replaces the bar and pie charts. It plots minutes from the scheduled reminder to the recorded intake, with one line per medicine. Negative values show early intakes. The chart uses the reminder’s scheduled day.
- **Average symptom scores** plots one line per symptom. Both charts scroll through saved history and support daily, weekly, and monthly views. Weekly and monthly symptom averages give each logged day equal weight.
- **Substance totals** are below the timing chart and follow the selected date range. The event table and calendar are also available.
- Select **Symptoms** in a manual JSON backup to include symptom definitions and readings. Automatic backups include both. Symptoms use a separate app-private store. Restoring an older backup without a symptom section preserves existing symptom data. A backup with a symptom section replaces that data during restore.

[Read the charts and back up symptoms](https://github.com/amanfucci/medTimer/blob/1925-overview-stocks/docs/help/symptoms-and-analysis.md#read-the-charts)

## Release history

| Debug preview | Main changes |
| --- | --- |
| [1](https://github.com/amanfucci/medTimer/releases/tag/overview-stocks-debug-1) | Optional taken-time sorting, current medicine appearance for reminder-linked history, and the Stocks tab. |
| [2](https://github.com/amanfucci/medTimer/releases/tag/overview-stocks-debug-2) | Refill and low-stock reminder actions directly from Stocks. |
| [3](https://github.com/amanfucci/medTimer/releases/tag/overview-stocks-debug-3) | Unit and dosage tracking, compound ingredients, per-substance totals, and live appearance for additional doses and identifiable older history. |
| [4](https://github.com/amanfucci/medTimer/releases/tag/overview-stocks-debug-4) | Medicine and Substance mode names, fixed-unit dose entry, and rounded stock estimates. |
| [5](https://github.com/amanfucci/medTimer/releases/tag/overview-stocks-debug-5) | Fixed units across reminder, event, and additional dose editors. |
| [6](https://github.com/amanfucci/medTimer/releases/tag/overview-stocks-debug-6) | Symptoms, medication timing and symptom charts, and symptom backups. |

## Other MedTimer features

MedTimer also supports daily and interval reminders, schedules with breaks or selected days, linked reminders, weekend delays, snoozing, alarm-style notifications, expiration reminders, tags, and CSV and PDF exports of medication history. Medication and symptom records are stored on the device, and reminders, logging, and Analysis work offline. Exports and backups can contain personal health data. [Bundled Help](https://github.com/amanfucci/medTimer/tree/1925-overview-stocks/docs/help)

## AI assistance

OpenAI Codex contributed substantially to this fork. It helped implement the features, write and run tests, prepare documentation including this README, and operate the GitHub Actions and release workflow. The commit history records significant AI contributions with `Co-authored-by: Codex <codex@openai.com>` trailers. Tests and examples used synthetic medication and symptom data. The app computes the stock forecasts and Analysis charts locally from the information recorded on the device. [Preview source and commit history](https://github.com/amanfucci/medTimer/commits/1925-overview-stocks) · [Repository AI guidelines](AGENTS.md#ai-hygiene)

## Build and verify

Check out `main` or a release tag. The project uses Kotlin, JDK 21, and the Android SDK specified in the Gradle configuration.

```bash
git clone --branch 1925-overview-stocks https://github.com/amanfucci/medTimer.git
cd medTimer
./gradlew assembleDebug
./gradlew testFossDebugUnitTest testFullDebugUnitTest
./gradlew lint
./gradlew :app:validateHelpGuide
```

Preview 6 passed GitHub Actions lint, JVM tests, both debug APK builds, and bundled Help validation. The emulator matrix had both passing and failing jobs. The workflow run contains the detailed results. [Preview 6 verification](https://github.com/amanfucci/medTimer/actions/runs/46923992626) · [Fork workflows](https://github.com/amanfucci/medTimer/actions) · [Development guidelines](docs/guidelines/README.md)

## Upstream, credits, and license

Florian Fetz and the upstream contributors created MedTimer. The [upstream repository](https://github.com/Futsch1/medTimer) has the original project documentation and screenshots. Its store builds are available on [F-Droid](https://f-droid.org/packages/com.futsch1.medtimer/), [IzzyOnDroid](https://apt.izzysoft.de/fdroid/index/apk/com.futsch1.medtimer), [OpenAPK](https://www.openapk.net/medtimer/com.futsch1.medtimer/), and [Google Play](https://play.google.com/store/apps/details?id=com.futsch1.medtimer).

For the original project, see its [contributing guide](CONTRIBUTING.md), [Weblate translations](https://hosted.weblate.org/projects/medtimer/), and [upstream sponsorship page](https://www.buymeacoffee.com/futsch1).

The inherited feature artwork was generated with [Hotpot.ai](https://hotpot.ai). The project uses libraries including [Vico](https://github.com/patrykandpatrick/vico) for charts and [Kizitonwose Calendar](https://github.com/kizitonwose/Calendar) for calendar views. See the [dependency catalog](gradle/libs.versions.toml) for dependency versions. The [Takisoft notice](feature/ui/src/main/NOTICE) records its separate Apache 2.0 terms. The source license below applies to the app code and does not grant separate rights to inherited artwork.

This modified downstream version of MedTimer is licensed under the [GNU Affero General Public License, version 3](LICENSE) (AGPL-3.0-only) as of 2026-12-21. The inherited upstream source remains available under its original [MIT license and copyright notice](licenses/MIT.txt). Separately licensed components retain their own terms.
