# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Fixed

- Plain string labels for the select options (selects, climate modes and presets),
  so Discovery lists the devices (the Gladys core refused the whole publication
  because of `{ en }` or missing labels). A select option that is empty, padded
  with spaces or repeated is left out instead of being published.

## [0.1.2] - 2026-10-15

### Fixed

- Pressing the same remote button twice now reaches Gladys twice: button
  presses were sent like measurements, and an unchanged value was skipped.

## [0.1.1] - 2026-10-15

### Added

- Connection to the user's MQTT broker (mqtt, mqtts, ws, wss; user name and
  password; TLS verification can be turned off for a self-signed broker).
- Home Assistant MQTT discovery: entity and device-based announcements,
  abbreviated keys, `~` base topic, removal by empty payload.
- Devices for `sensor`, `binary_sensor`, `switch`, `light` (default, json and
  template schemas), `cover`, `lock`, `climate`, `fan`, `siren`, `select`,
  `text`, `number`, `button`, `scene`, `event` and `device_automation`.
- The templates of the announcements, interpreted by a safe Jinja subset.
- The availability of the devices on their transport badge.
- The "MQTT device trigger" scene trigger for remotes and device events.
- "Test the connection" and "Ask the devices to announce themselves" buttons.
- Zigbee2MQTT devices left out by default, to avoid duplicates with the Gladys
  Zigbee2MQTT integration.
- Sensor readings throttled to a configurable interval, all states within the
  Gladys rate limit.

[Unreleased]: https://github.com/LM1LC3N7/gladys-mqtt-discovery/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-mqtt-discovery/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-mqtt-discovery/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-mqtt-discovery/releases/tag/v0.1.1
