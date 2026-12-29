# Changelog

All notable changes to this project are in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- The integration is in the HACS default store (hacs/default#16904). The README,
  the design document and the story say so.
- The README installation uses the names in Home Assistant Marketplace (2026.11 and
  later), with the HACS names for earlier versions.
- Installation step 2 no longer tells you to add a custom repository. The integration
  is in the catalog. A troubleshooting row covers an old list of repositories.

## [2.0.1] - 2026-12-29

### Security

- Diagnostics now redact `user_id`. The Concept2 API returns the account id in every
  result, so a diagnostics file attached to a public issue showed it. Found in the
  review of the HACS default store submission (hacs/default#16904).
- The event `concept2_new_result` no longer contains `user_id`. Home Assistant stores
  event data in the recorder and shows it in automation traces, which people also
  attach to issues. Found in our own audit after the review. All other result fields
  are the same.

### Changed

- The README installation starts with a search in HACS. Adding a custom repository is
  now the fallback.
- `manifest.json` links (`documentation`, `issue_tracker`) use the new repository name.

- The GitHub repository is now `kennethnilssen/ha-concept2-workouts`. The HACS default
  store does not accept repository names that contain "HACS". GitHub redirects the old
  address.
- The tests pin `habluetooth` to 9.0.0. Version 10 removed a function that the Home Assistant
  test plugin uses, so every test failed.
- `docs/example-dashboard.yaml` is now a sections view with short tile names, so no name
  is cut off. It adds the habit, last workout and sync sections, and a new screenshot.

## [2.0.0] - 2026-12-20

### Changed

- **Breaking:** the domain is now `concept2_workouts`, and the name is
  "Concept2 Workouts". A different integration in the HACS default store uses the domain
  `concept2_logbook`. One Home Assistant instance cannot have both.
- Set up the integration again after the update. See "Upgrade from version 1" in the
  [README](README.md#upgrade-from-version-1).
- The device name, the default entity IDs and the event `concept2_new_result` are the same.

## [1.0.3] - 2026-11-15

### Changed

- New icon for the integration, in the HACS and Home Assistant lists.
- Remove three unused constants and stale comments. The behavior is unchanged.

## [1.0.2] - 2026-07-12

### Changed

- No code change. A test with a real revoked token confirmed the reauthentication.
  Home Assistant asks for a new token, and the integration continues after you paste it.

## [1.0.1] - 2026-07-12

### Added

- `docs/example-dashboard.yaml`: an example dashboard that uses only standard Home
  Assistant cards. It renders with real data on a live instance.

## [1.0.0] - 2026-07-12

First stable release. The code is the same as in `0.2.5-alpha`. The main functions work
on one real Home Assistant instance and one real Concept2 account: setup with a token,
the sync of the full history, the sensors, the challenges, the event
`concept2_new_result` and the diagnostics export.

## Before 1.0.0 (alpha)

The alpha releases `0.2.0` to `0.2.5` added the functions below and fixed these errors.

### Added

- Setup with a personal access token, and reauthentication if you revoke the token.
- Sensors for the last workout, the totals, the streak, the current challenge and the
  upcoming challenge. The binary sensor "Workout done today".
- The event `concept2_new_result`. It does not fire during the first sync or for a
  changed result.
- The sensor "Last synced" and the button "Sync now".
- An options flow for the polling interval (10 minutes or more).
- A diagnostics export that redacts the token and personal data.

### Fixed

- The event `concept2_new_result` did not fire for the first new result after a
  reload or a restart of Home Assistant.
- The setup stopped with the "Network error" message for `/api/challenges/current`.
  Concept2 sends this response with the wrong content type (`text/html`) and sends `{}`
  when no challenge exists. The integration now accepts both.
- A network error message did not show the cause. It now shows it, without the token.
- HACS could not install an update without a tagged release. Each version is now tagged.
