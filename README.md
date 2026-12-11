# LoopFollow (rustytek fork)

LoopFollow is an open-source iOS/iPadOS app for parents, caregivers, and other followers of people using do-it-yourself diabetes systems. It combines glucose and insulin-system information from Nightscout and/or Dexcom Share into one monitoring app. The upstream project is maintained at [loopandlearn/LoopFollow](https://github.com/loopandlearn/LoopFollow); user documentation is at [Loop and Learn: LoopFollow](https://www.loopandlearn.org/loop-follow/).

![Example of the LoopFollow main screen](img/loopfollow-main-screen.png)

## Repository status

This is the `rustytek` fork. During this documentation audit:

- The checked-out branch is `Main` and the app version is `7.0.0` (`v7.0.0`).
- No unique local source customizations were found: `HEAD` is an ancestor of the locally available `upstream/main` ref.
- The fork is stale relative to upstream: the locally available `upstream/main` ref was 114 commits newer and already contained upstream version `8.0.0`.
- The branch name here is uppercase `Main`; upstream documentation and automation often refer to lowercase `main` and `dev`.

Treat this repository as an outdated upstream snapshot unless and until it is deliberately synchronized. Do not assume features described in current upstream documentation exist in this v7.0.0 checkout.

## Capabilities

Implemented in this checkout:

- Glucose display from Dexcom Share, Nightscout, or a merged/fallback combination of both.
- Nightscout REST polling and an optional Nightscout Socket.IO websocket for faster updates.
- A main glucose chart with configurable graph elements, including treatments, basal, predictions, a small chart, and an optional previous-day overlay.
- Status rows for values such as IOB, COB, basal, override, pump and battery state, sensor/pump/insulin ages, recommended bolus, target, ISF, carb ratio, TDD, and Nightscout database size.
- Statistics views, including time-in-range style statistics, Ambulatory Glucose Profile (AGP), Glucose Risk Index (GRI), glucose variability metrics, and selectable date ranges.
- A treatment history view with filtering and incremental loading.
- Configurable alarms for temporary alerts, low/high glucose, fast rise/drop, missed readings, not-looping state, missed bolus, future carbs, sensor/pump change, pump insulin/battery, phone battery level/drop, recommended bolus, override/temp-target start and end, build expiration, and Nightscout database size.
- Alarm snoozer UI, local notifications, optional spoken glucose values, and a home-screen quick action for toggling spoken BG.
- Optional Live Activity support through the included widget extension.
- Optional calendar and contact-image integrations that expose selected glucose/status values outside the app when enabled by the user.
- Optional remote-control interfaces:
  - Loop remote control over APNS for meals/carbs, boluses, and overrides.
  - Trio Remote Control for boluses, meals, temporary targets, and overrides.
- Multiple background-refresh strategies, including silent-audio operation and Bluetooth heartbeat detection for supported RileyLink, Dexcom, and Omnipod DASH devices.
- Onboarding, units selection, settings import/export, tab customization, graph/display customization, logs, and a telemetry consent/preview flow.
- Browser-build/TestFlight automation inherited from upstream; see [fastlane/testflight.md](fastlane/testflight.md).

## Limitations and risks

- **Medical/software safety:** this is DIY open-source software, not a regulated medical device and not medical advice. Data can be stale, missing, misinterpreted, or wrong. Remote commands can affect insulin delivery and are safety-critical. Use of the app is at the user's own risk; review upstream documentation and the appropriate healthcare/caregiving procedures outside this repository.
- **Outdated fork:** this checkout is upstream v7.0.0, not current upstream. In particular, the Apple Watch app present in newer upstream history is not present here.
- **Dependent on external data:** most monitoring requires a reachable Nightscout instance and/or valid Dexcom Share credentials. Nightscout content depends on what the followed Loop/Trio/uploader actually publishes.
- **Background operation is best-effort:** iOS can suspend or kill the app. Silent audio, Bluetooth heartbeats, background refresh, Live Activities, and notifications are environment-dependent and are not guaranteed delivery mechanisms.
- **Remote control is optional and narrow:** it is available only for supported detected Loop/Trio configurations and requires correctly provisioned APNS/shared-secret credentials and guardrails.
- **Credential handling:** app settings and credentials are stored through `UserDefaults`-backed storage rather than a Keychain abstraction. Nightscout tokens are sent as URL query parameters. Use HTTPS and least-privilege/read-only tokens where possible.
- **Logs can be sensitive:** logs are written under the app's Documents `Logs` directory, file sharing is enabled, and redaction is only partial. Review logs before sharing them; they may reveal server/host or operational details even when token-shaped secrets are masked.
- **Telemetry:** after explicit consent, the app sends periodic usage diagnostics to a maintainer-operated endpoint. The payload includes app/device/version, an Apple identifier-for-vendor, feature flags, and settings, so it should not be interpreted as strictly anonymous. The in-app privacy text says glucose data, credentials, time zone, and logs are not sent. The exact payload is viewable in the app.
- **Platform support is not fully verified:** the main target is configured for iPhone/iPad with an iOS 18.0 deployment target. Some Mac Catalyst conditional code exists, but Mac support is not established as a supported or tested target in this checkout.
- **Tests are limited:** the `Tests` target uses Swift Testing and covers selected alarm/display logic only. The shared scheme also contains a stale reference to a non-existent `LoopFollowTests` testable, so test execution needs attention before being treated as reliable verification.
- **Known stale-code risk:** some v7.0.0 Nightscout device-status parsing uses forced casts; later upstream history includes fixes for crashes caused by explicit-null Nightscout fields. Treat malformed or partial upstream data as a crash risk until this fork is updated.

## Setup and usage

### Build locally with Xcode

Requirements:

- macOS with an Xcode version that includes an iOS 18 SDK. Upstream CI currently selects Xcode 26.2.
- An Apple account/development team suitable for signing when building for a device. Browser builds require a paid Apple Developer account; simulator builds generally do not.
- Network access for Swift Package Manager dependencies. The CocoaPods-generated `Pods` workspace files are present in the repository; `Podfile` and `Podfile.lock` document the Dexcom Share dependency if regeneration is needed.

Basic local workflow:

```bash
open LoopFollow.xcworkspace
```

Open the workspace, not just `LoopFollow.xcodeproj`. Select the `LoopFollow` scheme and a simulator or device in Xcode.

Signing is not preconfigured in tracked files. The app targets reference `$(LF_DEVELOPMENT_TEAM)`, while `Config.xcconfig` optionally includes a gitignored `LoopFollowConfigOverride.xcconfig`. Configure signing in Xcode or through a local override without committing personal team credentials.

`LoopFollowDisplayNameConfig.xcconfig` controls:

- `display_name` — the visible app name.
- `app_suffix` — the suffix used to distinguish bundle/app-group identifiers for multiple instances.

Upstream's multi-looper design supports up to three parallel app instances through the separate `LoopFollow`, `LoopFollow_Second`, and `LoopFollow_Third` repositories. This fork contains only the primary repository.

### Browser build/TestFlight

The repository contains upstream's GitHub Actions/Fastlane browser-build pipeline. Read [fastlane/testflight.md](fastlane/testflight.md) before using it. It requires GitHub secrets, Apple App Store Connect credentials, a private Match-Secrets repository, and careful branch/upstream configuration. Because this fork uses uppercase `Main` and is stale, do not assume the inherited scheduled sync/build workflow is valid here without checking it first.

### First run

On first launch the app presents onboarding for units, data-source selection, Nightscout/Dexcom connection, alarms, notifications, and telemetry consent. A configured Nightscout URL/token and/or Dexcom Share account is required before meaningful glucose data appears.

## Development notes

- This repository is a fork snapshot. For upstream contribution, start from the current upstream repository and its `dev` branch rather than this stale `Main` checkout.
- Upstream asks that pull requests be focused on a single concern and that commit subjects use imperative mood completing "If applied, this commit will...". Do not manually bump app versions; upstream maintainers own release versioning.
- `release.sh` is upstream maintainer release tooling. It assumes lowercase `main`/`dev`, sibling `LoopFollow_Second` and `LoopFollow_Third` checkouts, network access, interactive confirmation, and destructive synchronization of sibling working trees. Do not run it as routine development tooling in this fork.
- The shared `LoopFollow` scheme contains the app, the `Tests` target, and a stale non-existent `LoopFollowTests` reference. Tests exist under `Tests/`, especially `Tests/AlarmConditions/`, but they were not executed for this documentation pass.
- CI includes a SwiftFormat lint workflow. A read-only local lint invocation is:

```bash
swift run -c release --package-path BuildTools swiftformat . \
  --lint \
  --header "LoopFollow\n{file}" \
  --exclude Pods,Generated,R.generated.swift,fastlane/swift,Dependencies,dexcom-share-client-swift
```

The Xcode build phase invokes SwiftFormat without `--lint`, so building can rewrite source formatting in place. Use a clean working tree when building or investigating diffs.

## Support and upstream information

- Upstream documentation: [Loop and Learn: LoopFollow](https://www.loopandlearn.org/loop-follow/)
- Upstream repository: [loopandlearn/LoopFollow](https://github.com/loopandlearn/LoopFollow)
- Upstream issues: [LoopFollow issues](https://github.com/loopandlearn/LoopFollow/issues)
- Upstream community support is described on the Loop and Learn site.

This repository is licensed under the GNU Affero General Public License v3; see [LICENSE](LICENSE).
