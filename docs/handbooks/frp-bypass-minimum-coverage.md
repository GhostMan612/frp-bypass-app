# FRP Bypass — minimum handbook coverage (one short doc)

> Status: draft placement, minimal form. This is the whole placement: one
> short doc, not a full book run. No PDFs are placed with it; the Drive sets
> below are cited by name and md5 so a later reader can repeat the check.
>
> Gate: FR-1 resolved to **keep** on 8 Dec 2026 ("Place them all, we're
> keeping everything"). This PR is a **draft only**. The repo has no CI, so
> nothing in it can merge under the standing rule (merge only on CI verified
> green on the PR head + MERGEABLE/CLEAN; no CI exists here).
>
> Base: remote `master` `0fd0638` (5 commits, 30 Jun 2026). The local
> modernization (AGP 8.5.2, Gradle 8.7, JDK 17, compileSdk/targetSdk 34,
> minSdk 21) is **uncommitted in the local clone only** and is NOT on
> master. This doc is written against remote master and flags where the two
> differ.

## 1. Security — Android Security Hardening, Pack 3

Source: `03 - Manifest, IPC, Storage, R8 & Release Gates (Pack 3).pdf`,
md5 `ba394d4ed4e12b6f02dee709edd09f26`, from the Drive set
"Android Security Hardening Cheat Sheets (4-Pack)". Pack 3's pipeline:
Manifest Lock, Safe IPC & Files, R8 Shrink/Strip, CI Audit Gate.

Applied to this app (two activities, no services, no receivers, no
providers, no network, no database, no secrets — all verified against
remote master):

| Pack 3 rule | This app | Action |
|---|---|---|
| `android:exported` on every activity (API 31+) | Remote master has **no** `android:exported` on either activity. `MainActivity` is the launcher and needs `exported="true"` at targetSdk 34; `CrashHandler$CrashActiviy` is internal and needs `exported="false"`. | Already done in the uncommitted local modernization. Land with it; do not ship master as-is at targetSdk 34. |
| `allowBackup="false"` + `dataExtractionRules` (API 31+) | Not set on master (default is backup on). The app holds no DB or keys, so there is nothing sensitive to exclude — but the posture is undecided. | Set `allowBackup="false"` unless Glenn wants backup; add `dataExtractionRules` only if backup is ever re-enabled. |
| `usesCleartextTraffic="false"` | Not set. The app makes no network calls at all. | Belt-and-braces `false` the next time the manifest is touched. |
| R8 minify + strip `Log.d`/`Log.v` in release | Release has `minifyEnabled false`; `proguard-rules.pro` is the stock template with no log-strip rule. | Enable minify + the Pack 3 log-strip rule for release, or record why not. Undecided. |
| `PendingIntent.FLAG_IMMUTABLE`, explicit intents | No PendingIntents in the app. | N/A. |
| `FileProvider` with narrow roots | No file sharing in the app. | N/A. |
| `FLAG_SECURE` on PIN/vault screens | No PIN or vault screens. | N/A. |
| CI audit gate (`lintVitalRelease`, `apkanalyzer manifest print`, APK Sig v2/v3 scan) | No CI exists. | See §4 — the gate is specified, not placed. |

Packs 1, 2 and 4 of the same set do **not** apply: no secrets or Keystore
(Pack 1), no network/TLS/WebView (Pack 2), and the threat surface is the
two activities above, not a 13-row decoder (Pack 4).

## 2. Play policy note — Google Play Billing & Store Release Engineering

Source: `00 - Google Play Billing & Store Release Engineering Complete
10-Pack Masterbook v1.1 (15 Pages).pdf`, md5
`d34794bd22b5b9a924aee0bee58b8e4a`, from the Drive set "Google Play
Billing & Store Release Engineering (10-Pack Masterbook)".

Honest scope first: **this set contains no FRP-specific policy section
and no Device & Network Abuse pack. Do not cite it for that.** What it
contributes to this repo is the release-engineering half:

- Signing (Pack 6): no upload key exists anywhere. The signing route is
  undecided — 4096-bit RSA upload key + CI secret, Azure Trusted Signing,
  or SignPath (free for OSS; this repo is public). Nothing can ship to
  Play until Glenn decides.
- `versionCode` is 1 (Pack 6's derivation rule is unadopted). The first
  real release needs a real versionCode scheme first.
- Release gates (Pack 9) and tracks/rollouts (Pack 8) do not apply until a
  signed release exists.
- Any Play submission would need a hosted privacy policy URL, an accurate
  content rating, and a target audience declaration.
- Packs 1–5 (Billing Library, purchase flow, subscriptions, RTDN) are
  N/A: there is no billing surface in this app.

FR-1 itself: as an FRP-circumvention tool this app is **undistributable
on Play**. That is Glenn's recorded decision, not something the book
resolves — keeping the repo does not make it distributable. Distribution,
if any, is sideload-only and Glenn's call.

## 3. Testing & QA + Git & GitHub Actions CI-CD, minimal form

Sources: `00_Testing_QA_Master_Complete_10_Pack_Masterbook_v1.2.pdf`,
md5 `67d5233d15131df1e54061de19281eea`, from "Testing & QA Master Cheat
Sheets (4-Pack)"; `00 - Master Git & GitHub Actions CI-CD Handbook
(10-Pack Complete Edition v1.1).pdf`, md5
`9c15679d3dc4001dbda83037da31b947`, from "Git & GitHub Actions CI-CD
Cheat Sheets (4-Pack)".

- Tests: **zero tests exist in the repo** (verified). The only
  unit-testable surface is the two intent constructions in
  `MainActivity`, and no test framework is wired (no
  `testImplementation` dependencies). Minimal form: do not add a test
  suite for a two-button app until the build itself is verified. The
  first gate is the device smoke gate below.
- ADB smoke gate (QA Pack 3 §3.2) — the release gate for this app:
  install the debug APK on the Moto G, cold launch with
  `am start -W`, zero-crash logcat check. Device-only, laptop gate.
- CI starter (Git/CI-CD Pack 2 §2.2), minimal: `permissions:
  { contents: read }`, `concurrency: cancel-in-progress: true`,
  `retention-days: 7` on artifacts, single-OS matrix only — the GitHub
  Actions free tier is **2,000 minutes/month**. Workflow files are
  **not** in this PR: this VM's token lacks `workflow` scope, so
  `ci.yml` is a spec for Glenn's browser/laptop, not a placed file.
  Pin actions by full 40-character SHA, not tags (known-gaps rule —
  QA tag pins are superseded by SHA pins).
- Release (Git/CI-CD Pack 3): tag-triggered release +
  `SHA256SUMS.txt`. Needs the versionCode scheme from §2 first.

## 4. QA D15 pointer

Glenn's D15 (6 Dec 2026) governs over the QA book: **one JSON file per
run at `docs/qa/runs/<date>_<sha>.json`, status `pass | fail | flaky |
quarantined`**. The book v1.2's QA-M15 single accumulating file
(`docs/qa/device_results.json`) is **superseded — do not follow it**.
No runs exist yet; the first run (laptop gate / ADB smoke gate) must
land in the D15 shape.

## 5. Crash diagnostics — Android Offline Crash Diagnostics, ANR Triage & NDK Symbolication

Added 8 Dec 2026: this set landed on Drive 8 Dec ~16:23 CST (11 new
sets that day; this is the only one that fits this repo). Source:
`00_Android_Offline_Crash_Diagnostics_ANR_NDK_Complete_10_Pack_Masterbook.pdf`,
md5 `f0dc02775a67c50cefffa60ced0a872e`, from the Drive set "Android
Offline Crash Diagnostics, ANR Triage & NDK Symbolication (10-Pack
Masterbook)". Packs used below were downloaded and hash-verified
against Drive. Only the crash-diagnostics/ANR half applies — the NDK
symbolication half does not (no native code in this app).

The app's crash path, verified on master: `App` calls
`CrashHandler.init`, which sets the default uncaught-exception
handler. On a crash it writes the full log (device/app info + full
stack trace, no size cap) to `getExternalFilesDir(null)/crash/
crash_<time>.txt`, starts `CrashActiviy` with the log as an extra, and
kills the process. `CrashActiviy` shows the log and copies the full
log to the clipboard from its menu.

Verified deltas against the packs:

- **Pack 6 (Crash-Safe UncaughtExceptionHandler, md5
  `4bc8cfc24586d889743caffc34ca6cd4`) — always chain to the default
  handler.** The app does **not** chain on its success path: it starts
  its own crash activity and kills the process. It chains only if its
  own handling throws or the activity fails to start. Pack 6 warns
  that omitting the chain hangs the process as an ANR; this app avoids
  the hang by killing the process explicitly — but the OS default path
  never runs, so the crash is recorded only in the app's own file.
  Recorded as a design tension, not a blind fix: changing it removes
  the crash screen. Glenn's call.
- **Pack 6 — write <16 KB plain text to `filesDir/crashes/`,
  synchronously.** The app writes synchronously (good) but unbounded
  and to the external files dir, not `filesDir`. Two deltas: location
  and no size cap. A large allocation-prone write during OOM is
  exactly what Pack 6 warns against. Concrete fix (laptop gate): cap
  the written record and prefer `filesDir`.
- **Pack 7 (Privacy-Safe Redacted Diagnostic ZIP, md5
  `f14845214b1533f9af9120a11766298c`) — redact before export, export
  only on user tap.** The crash screen's copy-to-clipboard exports the
  FULL unredacted log. The tap part is satisfied (menu item); the
  redaction part is not. Concrete fix: scrub before copy, or replace
  copy with a redacted export (app version, API level, exit reasons,
  redacted logs; no tokens, serials, or file contents).
- **Pack 1 (ApplicationExitInfo API 30+, md5
  `1d9016d1982c463b0b9112ac86b7b377`) — future enhancement.** On next
  launch, read the OS-recorded exit reasons
  (`REASON_CRASH` / `REASON_ANR` / `REASON_LOW_MEMORY`) plus a trace
  snippet via `getHistoricalProcessExitReasons`. Needs an API 30+
  runtime guard; becomes natural with the modernization (targetSdk 34).
  Not a current gap.
- **Pack 8 (ADB Forensics, md5
  `bde15e771f495f74f205ff19cf020e44`) — device gate.** `adb shell
  dumpsys activity exit-info com.bypass.frp` right after an unexplained
  close; `adb shell dumpsys meminfo com.bypass.frp` for heap RSS. This
  is the crash half of the Moto G device gate.

N/A: Pack 04 NDK tombstones (no native code), Pack 09 release symbol
archival CI (no CI exists), Pack 10 gallery. Adjacent by name only:
Pack 02 ANR traces (the app does no main-thread work — low ANR risk),
Pack 03 R8 mapping archival (ties to the §1 R8 note), Pack 05
StrictMode debug guards.

## Sources

| Drive set | PDF used | md5 |
|---|---|---|
| Android Security Hardening Cheat Sheets (4-Pack) | 03 - Manifest, IPC, Storage, R8 & Release Gates (Pack 3).pdf | `ba394d4ed4e12b6f02dee709edd09f26` |
| Google Play Billing & Store Release Engineering (10-Pack Masterbook) | 00 - Google Play Billing & Store Release Engineering Complete 10-Pack Masterbook v1.1 (15 Pages).pdf | `d34794bd22b5b9a924aee0bee58b8e4a` |
| Testing & QA Master Cheat Sheets (4-Pack) | 00_Testing_QA_Master_Complete_10_Pack_Masterbook_v1.2.pdf | `67d5233d15131df1e54061de19281eea` |
| Git & GitHub Actions CI-CD Cheat Sheets (4-Pack) | 00 - Master Git & GitHub Actions CI-CD Handbook (10-Pack Complete Edition v1.1).pdf | `9c15679d3dc4001dbda83037da31b947` |
| Android Offline Crash Diagnostics, ANR Triage & NDK Symbolication (10-Pack Masterbook) | 00_Android_Offline_Crash_Diagnostics_ANR_NDK_Complete_10_Pack_Masterbook.pdf | `f0dc02775a67c50cefffa60ced0a872e` |
| Android Offline Crash Diagnostics, ANR Triage & NDK Symbolication (10-Pack Masterbook) | 01_ApplicationExitInfo_API30_OOM_ANR.pdf | `1d9016d1982c463b0b9112ac86b7b377` |
| Android Offline Crash Diagnostics, ANR Triage & NDK Symbolication (10-Pack Masterbook) | 06_Crash_Safe_UncaughtExceptionHandler.pdf | `4bc8cfc24586d889743caffc34ca6cd4` |
| Android Offline Crash Diagnostics, ANR Triage & NDK Symbolication (10-Pack Masterbook) | 07_Privacy_Safe_Redacted_Diagnostic_ZIP.pdf | `f14845214b1533f9af9120a11766298c` |
| Android Offline Crash Diagnostics, ANR Triage & NDK Symbolication (10-Pack Masterbook) | 08_ADB_Forensics_meminfo_exit_info.pdf | `bde15e771f495f74f205ff19cf020e44` |

No other Drive set belongs here. Jetpack Compose (no Compose), Kotlin &
Android (Java only, zero Kotlin), Android Gradle KTS/NDK/16 KB (Groovy
build, no NDK, no native libs), Flutter Play Billing, Media/FFmpeg,
SQL/SQLite, Geo/MapLibre, Godot, Firebase/WSL2/Call-Dad sets, and the
other 10 sets from the 8 Dec Drive drop (Accessibility — the two
buttons carry their own `android:text`, so TalkBack already labels
them; Oboe audio, KMP, ML Kit/CameraX, Game Audio, Music Theory,
Voiceover, Three.js, WELSA/BTFA) were checked and do not fit this
stack.
