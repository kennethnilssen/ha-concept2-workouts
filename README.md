<p align="center">
  <img src="custom_components/concept2_workouts/brand/icon.png" width="96" height="96" alt="Concept2 Workouts icon">
</p>

# Concept2 Workouts — Home Assistant Integration

Connects your [Concept2 Logbook](https://log.concept2.com) account to [Home Assistant](https://www.home-assistant.io)
over the official Concept2 API, and exposes your workout results as sensors and an
automation event. Read-only — it never writes anything back to your Concept2 account.

To install it, search for **Concept2 Workouts** in Marketplace (HACS) and paste a personal access
token from your Concept2 profile. See [Installation](#installation).

[![Test](https://github.com/kennethnilssen/ha-concept2-workouts/actions/workflows/test.yml/badge.svg)](https://github.com/kennethnilssen/ha-concept2-workouts/actions/workflows/test.yml)
[![Lint](https://github.com/kennethnilssen/ha-concept2-workouts/actions/workflows/lint.yml/badge.svg)](https://github.com/kennethnilssen/ha-concept2-workouts/actions/workflows/lint.yml)
[![Hassfest](https://github.com/kennethnilssen/ha-concept2-workouts/actions/workflows/hassfest.yml/badge.svg)](https://github.com/kennethnilssen/ha-concept2-workouts/actions/workflows/hassfest.yml)
[![HACS validation](https://github.com/kennethnilssen/ha-concept2-workouts/actions/workflows/hacs.yml/badge.svg)](https://github.com/kennethnilssen/ha-concept2-workouts/actions/workflows/hacs.yml)

> [!NOTE]
> **AI-written.** [Claude Code](https://claude.com/claude-code) wrote this
> integration, and a person reviewed every change.
> The tests cover 100% of the lines, and CI is green.
> The author tested the main functions on one real Home Assistant instance and
> one real Concept2 account.
> No other people have tested it yet.
> [Open an issue](../../issues) if something stops working. The test details are in
> [concept2-ha-integration-design.md](concept2-ha-integration-design.md).

## What it does

- **Polls** the Concept2 API every 15 minutes and creates sensors for your results.
  You can change the interval to 10 minutes or more. See [Options](#options).
- **Fires** the event `concept2_new_result` for each new result. Use it as a trigger
  in an automation, for example for a notification or a light scene.
- **Syncs** the history of all your results once during setup, if you choose this.
  The lifetime totals are then correct from the first day.

The integration sends a `GET` request on a timer. Concept2 does not push data.
A new result therefore appears after at most 15 minutes. To get it at once, press
the **Sync now** button.

## Sensors

**Last workout:** distance, time, average pace, average heart rate, stroke rate,
calories, drag factor, date.

**Totals:** meters today, this week, this month, this season and lifetime.
Workouts this week and this month. Calories this month. Workout streak.

**Status:** the binary sensor "Workout done today".

**Challenges:** the current challenge and the upcoming challenge. These use public
Concept2 data and need no token. If Concept2 has no active challenge, "Current
challenge" shows "unknown". This is correct and is not an error.

**Diagnostic:** the sensor "Last synced" and the button "Sync now".
The button requests one sync and does not reload the integration.

The picture shows the device page of the integration in Home Assistant, with the sensors and the diagnostic entities.

<img src="docs/screenshots/device-page-concept2-logbook-400w.png" width="400" alt="Home Assistant device page for Concept2 Logbook. A box with the title Service info, a Sensors list with values such as Meters lifetime 95 944 m and Last workout distance 2 000 m, a Diagnostic box with Last synced and Sync now, and a Related box.">

## Options

To change the polling interval, go to **Settings → Devices & Services → Concept2
Workouts → Configure**. The minimum is 10 minutes. The limit protects the Concept2 API.

## Dashboard

[`docs/example-dashboard.yaml`](docs/example-dashboard.yaml) is an example dashboard.
It shows totals, habit, the last workout, challenges and the sync controls.
It uses only standard Home Assistant cards and needs Home Assistant 2025.1 or later.
It does not copy the live display of the PM5, because the data is not live.

1. In a dashboard, select **⋮ → Edit Dashboard → ⋮ → Raw configuration editor**.
2. Paste the file as a new item in `views:` and select **Save**.

Expected result: the dashboard shows the sensors with real values.

The picture shows the example dashboard in Home Assistant.

<img src="docs/screenshots/dashboard-concept2-workouts.png" width="400" alt="Home Assistant dashboard in dark mode with the title Concept2 Workouts. Sections named Totals, Habit, Last workout, Challenges and Sync. Totals has tiles for today, this week, this month, this season and lifetime meters. Last workout shows 5 008 m in 28:16.2 at 2:49.3 per 500 m, with heart rate, stroke rate, calories and drag factor.">

## What it does not do

- **It does not show live data.** It reads results after they reach Concept2 Logbook.
  It does not connect to the PM5 over Bluetooth. For live data, use a PM5 integration
  for Bluetooth.
- **It does not write to your account.** The integration contains no code that
  creates, changes or deletes data at Concept2.

## Requirements

- A Concept2 Logbook account.
- A personal access token. Create it at **log.concept2.com → Profile → Edit Profile
  → Applications → Concept2 Logbook API**. The token stays valid until you revoke it
  on the same page. You do not register an app and you do not need a client secret.
- Marketplace (Home Assistant 2026.11 and later) or [HACS](https://hacs.xyz) (earlier
  versions), or the manual installation below.

## Installation

1. In Home Assistant, open **Marketplace**. Before Home Assistant 2026.11 it is called
   **HACS**.
2. Search for **Concept2 Workouts** and select **Download**.

   If the search does not find it, wait a few hours and search again. The list of
   repositories updates in the background. As a fallback, add it as a custom
   repository: select **Add from link** (in HACS: **⋮ → Custom repositories**),
   enter `https://github.com/kennethnilssen/ha-concept2-workouts`, select the category
   **Integration**, and search again.
3. Restart Home Assistant.
4. Select the button below, or go to **Settings → Devices & Services → Add Integration**
   and select **Concept2 Workouts**.

   [![Open your Home Assistant instance and start setting up the integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=concept2_workouts)

   The button works only after step 3, because the integration must be installed first.
   It works with the manual installation too and does not need Marketplace or HACS.
5. Paste your personal access token and continue.
6. Choose whether to sync the full history of your results now.
   If you choose yes, the first setup is slower and the lifetime totals are correct at
   once. If you choose no, the totals start from today.

Expected result: the device **Concept2 Logbook** appears with its sensors.

### Upgrade from version 1

Version 2.0.0 has a new domain, `concept2_workouts`. Home Assistant cannot move the
configuration from the old domain. Set up the integration again.

1. Go to **Settings → Devices & Services → Concept2 Logbook** and delete the entry.
2. In Marketplace (HACS), uninstall the old version of the integration.
3. Restart Home Assistant.
4. Do the steps in [Installation](#installation). Choose to sync the full history.

Expected result: the sensors have the same default entity IDs as before, for example
`sensor.concept2_logbook_meters_lifetime`. If you changed an entity ID, change it again.
The event name `concept2_new_result` is the same.

### Manual installation

1. Copy `custom_components/concept2_workouts` to the `custom_components/` folder in
   your Home Assistant configuration.
2. Restart Home Assistant.
3. Continue from step 6 above.

### Revoke access

1. Revoke the token at **log.concept2.com → Profile → Edit Profile → Applications**.
2. Wait for the next poll, or press **Sync now**.

Expected result: Home Assistant asks you for a new token. Paste a new token to
continue.

## Troubleshooting

| Problem | Cause | Action |
| --- | --- | --- |
| Marketplace does not show a new version | Marketplace keeps old data for the repository | In **Marketplace → Browse**, select **⋮ → Refresh information** on the Concept2 Workouts row. In HACS: **⋮ → Redownload**. |
| Home Assistant asks for a new token | The token is revoked or invalid | Create a new token and paste it. |
| "Current challenge" is "unknown" | Concept2 has no active challenge | None. |
| A new result does not appear | The next poll is not yet done | Press **Sync now**. |

## Known limits

- A result that you delete at Concept2 stays in Home Assistant for up to 24 hours.
  Concept2 does not send a list of deleted results.
- The integration treats the date of a result as the local time zone of Home Assistant.
  The Concept2 API does not give a reliable time zone.

## Security

- The integration uses a personal access token that you create and can revoke.
- The integration sends only `GET` requests and requests no write scope.
- The integration does not store or log the token outside the Home Assistant config entry.
- **Limit:** the integration cannot read or restrict the scope of your token.
  Concept2 sets the scope when you create the token.

See [SECURITY.md](SECURITY.md) for the threat model and the OWASP mapping.

## Why this exists

I row at home on a Concept2 rowing machine, and I run my home on Home Assistant.
My training results lived in one place and my home lived in another.

This integration connects the two. In my home, a button in the training room starts a
scene and speaks the distance of my previous result.

I built it as a personal, read-only project, and I share it as it is. Claude Code wrote
the code. I set the rules, reviewed every change and tested it on my own account.
The full story is in [docs/STORY.md](docs/STORY.md).

## Attribution

Built with [Claude Code](https://claude.com/claude-code), human-reviewed,
security-focused. See [CLAUDE.md](CLAUDE.md) for the working agreement and
[concept2-ha-integration-design.md](concept2-ha-integration-design.md) for the design.
See [CHANGELOG.md](CHANGELOG.md) for the changes and
[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for the setup and the release process.
Read [docs/STORY.md](docs/STORY.md) for the story of the project.

## Not affiliated

This project is not affiliated with or endorsed by Concept2 or by Nabu Casa (Home Assistant).
The icon is a generic drawing and does not copy a logo of either.

## License

MIT — see [LICENSE](LICENSE).
