# AGENTS.md — LoopFollow

This is the authoritative project and agent-instruction file for this repository. `CLAUDE.md` is only a compatibility pointer.

## Project overview

**LoopFollow** is an open-source iOS/iPadOS follower app for parents, caregivers, and other followers of people using do-it-yourself diabetes systems. It displays glucose and insulin-system state from Nightscout and/or Dexcom Share and optionally sends remote commands to supported Loop or Trio installations.

- Repository: https://github.com/rustytek/LoopFollow
- Upstream: https://github.com/loopandlearn/LoopFollow
- License: GNU Affero General Public License v3 (`LICENSE`)
- Language/frameworks: Swift 5, SwiftUI plus UIKit, Xcode workspace
- Current local branch: `Main` (uppercase)
- Upstream version at the v9 sync: `9.0.0`. Check `Config.xcconfig` for the current value.

### Fork/customization status

The fork's uppercase `Main` branch tracks lowercase `main` at `loopandlearn/LoopFollow`. The v9.0.0 merge brought in the Apple Watch app, complications, and LF Hub notification service. Fork-specific changes cover repository documentation and browser-build branch mapping.

## Repository layout

```text
LoopFollow.xcworkspace/       Workspace to open in Xcode
LoopFollow.xcodeproj/         App, Tests, and Live Activity extension project
LoopFollow/                   Main app source
  Application/                SwiftUI app entry, app delegate, tab shell
  ViewControllers/            Home/main view controller and hosting glue
  Controllers/                Data processing and Nightscout-facing controllers
  Task/                       Small scheduler and periodic data tasks
  Nightscout/                 Nightscout settings UI/view model
  Alarm/                      Alarm model, conditions, editors, manager, sounds
  BackgroundRefresh/          Silent-audio/BLE background refresh support
  Remote/                     Loop APNS and Trio Remote Control UI/services
  Stats/                      AGP, GRI, TIR, simple statistics, date-range logic
  Treatments/                 Treatment history UI
  Settings/                   Settings, onboarding-adjacent preferences, import/export
  Onboarding/                 First-run onboarding flow
  Storage/                    UserDefaults-backed observable storage and migration support
  LiveActivity/               Main-app Live Activity management
  Resources/                  Assets and alarm sounds
LoopFollowLAExtension/        Widget/Live Activity extension source
Shared/                       Models shared by app and extension
Tests/                        Swift Testing unit tests, mostly alarm/display logic
Pods/                         Checked-in CocoaPods-generated workspace/support files
BuildTools/                   SwiftPM package used to run SwiftFormat
Scripts/                      Build-phase scripts
fastlane/                     Fastlane/browser-build configuration and guide
.github/workflows/            Inherited upstream CI/browser-build workflows
Config.xcconfig               Version and optional local override includes
LoopFollowDisplayNameConfig.xcconfig  display_name and app_suffix configuration
release.sh                    Upstream maintainer release script; do not run casually
```

## Runtime architecture and data flow

1. `LoopFollow/Application/LoopFollowApp.swift` is the `@main` entry point. It waits for `StorageReadiness` before creating `MainTabView`.
2. `MainTabView` calls `MainViewController.bootstrap()`. The singleton `MainViewController` owns the long-lived data pipeline even when Home is not visible.
3. `Storage` (`LoopFollow/Storage/Storage.swift`) is a large collection of observable `StorageValue`/`SecureStorageValue` settings. Despite the `SecureStorageValue` name, both storage wrappers are backed by `UserDefaults`, not Keychain. Migration and Before-First-Unlock recovery logic is security/data-loss sensitive; do not change it casually.
4. `TaskScheduler` schedules periodic work for profile, device status, treatments, glucose fetch, age updates, calendar writes, alarms, telemetry, and database-size checks.
5. Glucose loading in `Controllers/Nightscout/BGData.swift` tries Dexcom Share when configured, falls back to or merges with Nightscout data, deduplicates readings, computes the next polling delay, updates chart state, statistics state, spoken BG, contacts, and Live Activity state.
6. Nightscout REST access is centralized in `Helpers/NightscoutUtils.swift`. It reads entries, treatments, profiles, device status, and database-size endpoints. Access tokens are appended as `token` URL query parameters. `NightscoutSocketManager` optionally uses Socket.IO for `dataUpdate` events and lengthens REST polling while authenticated.
7. Device status and treatment parsers populate `MainViewController` arrays for basal, bolus, SMB, carbs, overrides, temp targets, pump suspend/resume, sensor starts, notes, predictions, and battery/reservoir state. SwiftUI views observe those values through `Observable` and the chart/info models.
8. `AlarmManager` evaluates independent alarm-condition classes against `AlarmData` and drives local notifications/snooze state. Alarm implementations live under `LoopFollow/Alarm/AlarmCondition/`; corresponding editors live under `AlarmEditing/`.
9. Live Activity state is snapshot-based. Shared codable models in `Shared/` are used by the main app and `LoopFollowLAExtension` through an app group.
10. Remote control is conditional on the detected device type:
    - Loop: APNS meal/carb, bolus, and override commands under `Remote/LoopAPNS/`.
    - Trio: Trio Remote Control bolus, meal, temp-target, and override commands under `Remote/TRC/`.
    These are not passive monitoring features; they can affect insulin delivery.
11. Background refresh is best-effort. The default `silentTune` path keeps a very quiet looping audio file alive and uses background task restart logic; BLE modes use matching RileyLink, Dexcom, or Omnipod DASH devices as heartbeat signals. iOS may still suspend or terminate the app.
12. Logs are written to `Documents/Logs`, generally retaining today and yesterday. `LogRedactor` masks several token/key shapes, but redaction is partial.

## Build, test, run, and verification

### Inspect the workspace

This command was run successfully during the documentation audit; it resolved the SocketIO/Starscream Swift packages and listed the schemes:

```bash
xcodebuild -list -workspace LoopFollow.xcworkspace
```

Schemes reported: `LoopFollow`, `LoopFollowLAExtensionExtension`, `Pods-LoopFollow`, and `ShareClient`.

### Build/run locally

Use Xcode rather than a repo-specific build script:

```bash
open LoopFollow.xcworkspace
```

Open the **workspace**, select the `LoopFollow` scheme, choose a simulator or device, and build/run in Xcode. The iPhone/iPad app has a deployment target of iOS 18.0, the test target uses iOS 18.4, and the Watch app uses watchOS 10.0. Browser-build CI selects Xcode 27.

Signing is not committed. Targets reference `$(LF_DEVELOPMENT_TEAM)`, while `Config.xcconfig` optionally includes gitignored `LoopFollowConfigOverride.xcconfig` files. Configure signing locally without committing personal team IDs, certificates, or provisioning details.

Important build side effect: the Xcode `Swiftformat` build phase runs `Scripts/swiftformat.sh` **without** `--lint`, so a build can rewrite source formatting in place. Keep the working tree clean or account for this before building.

### Tests

- Tests use Swift Testing (`import Testing`) and live in `Tests/`.
- Meaningful coverage is concentrated in selected alarm conditions and info coloring; it is not comprehensive.
- The shared `LoopFollow.xcscheme` references both the real `Tests` target and a dangling/non-existent `LoopFollowTests` testable identifier. Treat command-line test execution as unverified until that scheme issue is resolved.
- No tests were run in this documentation pass.

### Lint

CI's read-only SwiftFormat invocation is:

```bash
swift run -c release --package-path BuildTools swiftformat . \
  --lint \
  --header "LoopFollow\n{file}" \
  --exclude Pods,Generated,R.generated.swift,fastlane/swift,Dependencies,dexcom-share-client-swift
```

### Browser-build/TestFlight pipeline

The `fastlane/` directory and `.github/workflows/` contain upstream's browser-build automation:

- validate secrets
- add identifiers
- create certificates
- build and upload to TestFlight
- scheduled upstream sync/build logic
- lint and release tagging helpers

The browser-build workflow syncs upstream `loopandlearn/LoopFollow:main` into this fork's uppercase `Main` default branch. It needs a valid `GH_PAT` with access to push updates and read the private Match-Secrets repository. TestFlight builds also need Apple App Store Connect credentials and signing assets. For builds upgraded from v7, follow the v8 and v9 signing steps in the [LoopFollow browser-build guide](https://loopfollowdocs.org/build/lf-browser-build/).

### Release script hazard

Do **not** run `release.sh` as routine tooling. It is interactive upstream-maintainer tooling that:

- assumes lowercase `main` and `dev` branches;
- expects sibling `LoopFollow_Second` and `LoopFollow_Third` checkouts;
- fetches/pulls/switches branches and pushes;
- uses `rsync -a --delete` to mirror files into sibling working trees;
- opens GitHub PRs with `gh`.

Running it in this fork can destroy unrelated sibling working-tree content and will not match the local branch layout.

## Project conventions and constraints for agents

- Preserve the fork-status distinction. Do not merge upstream, rename branches, retag releases, or claim local customization without explicit user direction.
- `.gitignore` currently contains `CLAUDE.md`, so the required pointer file is ignored by normal git status/add behavior even though it exists in the working tree. Central git handling must account for that deliberately.
- Do not commit, push, pull, rebase, reset, or alter git configuration unless the user explicitly instructs that git operation. Preserve pre-existing uncommitted changes.
- This is medical/diabetes software. Document and change software behavior only; never provide medical advice, dosing recommendations, or treatment interpretation.
- Treat remote bolus/meal/override/temp-target code, alarm logic, prediction parsing, and storage migrations as safety-critical. Do not make speculative “cleanup” changes there.
- Do not weaken or remove remote-command guardrails, confirmation flows, credential validation, alarm conditions, or notification behavior without explicit approval and strong tests.
- Do not remove the silent-audio/background-refresh implementation merely because it is unusual; it is intentional core behavior. Likewise, do not present it as reliable background execution.
- Do not commit credentials, private Nightscout URLs, API tokens, APNS keys, device tokens, certificates, provisioning profiles, Apple team details, or personal/medical data.
- Do not copy private user configuration into documentation or logs. Describe categories of secrets only.
- Avoid changing display units, glucose conversion, time-zone handling, or treatment parsing unless the task requires it; errors are user-visible and safety-relevant.
- Upstream contribution rules preserved in the README favor focused single-concern PRs and imperative commit subjects. Version numbers are maintainer-owned; do not bump them as a side effect.
- `LoopFollowDisplayNameConfig.xcconfig` is instance configuration. Do not personalize `display_name` or `app_suffix` in tracked files unless explicitly requested.

## Privacy, security, and external services

- **Nightscout:** user-supplied server URL and optional token. REST tokens are URL query parameters; the code accepts `http://` and `https://` input, so HTTPS is not enforced by validation. Prefer least-privilege/read-only tokens when write access is not needed.
- **Dexcom Share:** credentials are stored locally and used through the `ShareClient` CocoaPods dependency.
- **Remote command credentials:** APNS keys, shared secrets, team/key identifiers, QR-code content, and device tokens are highly sensitive. They are stored in app settings and must never be logged or documented in plaintext.
- **Storage:** most settings and credentials are persisted through `UserDefaults`. `SecureStorageValue` is not Keychain storage.
- **Logs:** token query values, PEM blocks, and JWT shapes are swept, but hostnames/endpoints and operational details may remain. Logs are in the app Documents directory and `UIFileSharingEnabled` is true. Warn users/agents to review logs before sharing.
- **Telemetry:** after explicit consent, the app sends periodic diagnostics to a maintainer-operated endpoint. Payloads include app/build version, platform/device model, OS version, an Apple identifier-for-vendor, which data sources/features are configured, and selected preferences. The in-app privacy text says glucose values, credentials, time zone, and logs are not sent. Do not bypass the consent gate or expand payload contents without explicit privacy review.
- **Version checks:** the app fetches upstream `Config.xcconfig` and `blacklisted-versions.json` from the public upstream GitHub repository, not from this fork.
- **Contacts/calendar:** optional user-enabled integrations write selected glucose/status information to contact images or calendar events. Treat those outputs as sensitive health-adjacent data.
- **GitHub Actions secrets:** browser-build documentation refers to secret names and operational categories only; never expose actual secret values.

## Implemented vs partial vs absent in this checkout

Implemented:

- Nightscout/Dexcom glucose monitoring, graphing, statistics, treatments, alarms, snoozer, spoken BG, Live Activity, contacts/calendar integrations, onboarding, import/export, background-refresh modes, and Loop/Trio remote-control paths described above.
- Apple Watch app and complications, and the notification service extension for LF Hub.

Partial or environment-dependent:

- Background updating and notification delivery depend on iOS, Bluetooth proximity, audio session behavior, network access, and upstream data freshness.
- Mac Catalyst conditionals exist, but Mac support is not a verified supported target here.
- The test suite is narrow and the scheme contains a stale testable reference.
- Browser builds depend on GitHub credentials, Apple signing, and TestFlight access.

Absent:

- Keychain-backed credential storage.
- A comprehensive test suite or standalone CLI verification command.

## Quick reference

| Task | Where |
|------|-------|
| Change app startup/tab shell | `LoopFollow/Application/` |
| Change data polling/parsing | `LoopFollow/Controllers/Nightscout/`, `LoopFollow/Task/` |
| Change Nightscout request construction | `LoopFollow/Helpers/NightscoutUtils.swift` |
| Change graph/home display | `LoopFollow/ViewControllers/`, `LoopFollow/Charts/`, `LoopFollow/InfoTable/` |
| Change alarm behavior | `LoopFollow/Alarm/`, tests in `Tests/AlarmConditions/` |
| Change remote commands | `LoopFollow/Remote/` — safety-critical |
| Change Live Activity | `LoopFollow/LiveActivity/`, `LoopFollowLAExtension/`, `Shared/` |
| Change settings persistence/migration | `LoopFollow/Storage/` — data-loss/BFU sensitive |
| Change build/signing automation | `fastlane/`, `.github/workflows/`, `Config.xcconfig` |
| Check formatting | `Scripts/swiftformat.sh`, `BuildTools/Package.swift` |
