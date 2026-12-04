# Botslab 360 for Home Assistant

[![Validate](https://github.com/placix/home-assistant-botslab360/actions/workflows/validate.yml/badge.svg)](https://github.com/placix/home-assistant-botslab360/actions/workflows/validate.yml)
[![HACS](https://img.shields.io/badge/HACS-Integration-41BDF5.svg)](https://www.hacs.xyz/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![AI Assisted Codex](https://img.shields.io/badge/AI%20Assisted-Codex-blue?logo=openai&logoColor=white)

Botslab 360 is an unofficial Home Assistant custom integration for Botslab / 360
robot vacuums. It uses the external
[`botslab360`](https://github.com/placix/python-botslab360) Python package for
communication with Botslab services and devices.

The integration is under active development. Real-device testing includes the
room-capable 360Robot S9-P and the 360 S6 without room segmentation. The S6
occupancy-grid camera has also been verified on real hardware. Other models
may behave differently.

## Features

- native email and password authentication for Botslab / CloudSmart and
  360Robot accounts;
- captcha continuation when required by the selected account service;
- robot discovery, including a narrow DHCP match for the 360 CleanRobot X9 /
  S9-P network signature;
- vacuum controls for start, pause, resume, return to dock, and locate;
- battery, cleaned area, cleaning duration, error, fan-mode, and wiping-assembly
  information;
- room-cleaning buttons and temporary multi-room cleaning jobs;
- per-room suction, pass-count, and water-level controls;
- continued support for existing legacy Q/T config entries.

Everyday entities are enabled by default. Technical diagnostics are registered
but disabled by default so they can be enabled selectively. See the
[entity inventory](docs/entities.md) for the complete matrix and
unknown-value behavior.

## Installation

### HACS (recommended)

1. Open **HACS** in Home Assistant.
2. Search for **Botslab 360**.
3. Open **Botslab 360** and download the integration.
4. Restart Home Assistant.
5. Under **Settings → Devices & services**, select **Add integration**, search
   for **Botslab 360**, and add it.

### HACS custom repository (fallback)

If Botslab 360 does not appear in HACS search, add it manually:

1. In HACS, open the three-dot menu and select **Custom repositories**.
2. Add `https://github.com/placix/home-assistant-botslab360` as an
   **Integration** repository.
3. Find **Botslab 360** in HACS and download the integration.
4. Restart Home Assistant.
5. Add **Botslab 360** under **Settings → Devices & services**.

### Manual

Copy `custom_components/botslab360` into the `custom_components` directory in
your Home Assistant configuration, restart Home Assistant, then add the
integration from **Settings → Devices & services**.

## Requirements and setup

Home Assistant **2026.9.0 or newer** is required. Room entities use the child
device registry APIs introduced in that release. The minimum version is
declared in `hacs.json` so HACS can check compatibility before installation.

The robot must belong to either a Botslab / CloudSmart account or an original
360Robot account. These services use different account systems, so select the
account type that owns the robot; the integration never falls back between
them automatically.

Enter the account email address and password in the config flow. If the account
service requests verification, enter the captcha code displayed by Home
Assistant. Existing entries that use legacy Q/T credentials remain supported.

When Home Assistant detects the narrowly matched 360 CleanRobot X9 DHCP
signature, setup still requires explicit confirmation and account sign-in. The
integration compares the discovered MAC address with the robots returned by the
authenticated account. An exact unique match associates the address with that
robot. If verification is unavailable or inconclusive, setup continues without
guessing and retries later. The robot's current IP address is not stored.

## Rooms and controls

The integration discovers rooms through `python-botslab360` and creates a
native Home Assistant button for each room. Pressing it cleans exactly that
room using its selected suction, pass count, and water level. Room entities are
grouped on a child device below their vacuum and remain stable when room names
change.

The physical robot device also provides one temporary job-selection switch per
active room plus buttons to start or clear the selection. Starting the job
sends all selected room IDs in a single multi-room request and applies each
room's current settings. The robot determines the navigation order. Selections
are runtime-only, reset on integration reload or restart, and exclude ignored
rooms.

The `botslab360.clean_rooms` action remains available for automations that need
to select one or more room IDs or apply supported per-run settings.

Cleaning mode is not currently exposed. The vendor app presents cleaning plans
per room, but no verified room-profile field or public API currently represents
that setting. The integration therefore does not reinterpret `SweepArea.mode`
or expose the robot-wide mop-only switch as a cleaning plan.

### Dashboard example

All exposed entities are standard Home Assistant entities and can be arranged
freely in Lovelace with native cards. For example, a compact section can combine
temporary multi-room cleaning jobs with one room's controls:

```yaml
type: grid
cards:
  - type: tile
    entity: switch.my_robot_job_kitchen
    name: Kitchen
    tap_action:
      action: toggle
  - type: tile
    entity: switch.my_robot_job_bathroom
    name: Bathroom
    tap_action:
      action: toggle
  - type: button
    entity: button.my_robot_start_selected_rooms
    name: Start cleaning
    show_state: false
    tap_action:
      action: perform-action
      perform_action: button.press
      target:
        entity_id: button.my_robot_start_selected_rooms
  - type: button
    entity: button.my_robot_clear_room_selection
    name: Clear selection
    show_state: false
    tap_action:
      action: perform-action
      perform_action: button.press
      target:
        entity_id: button.my_robot_clear_room_selection
  - type: button
    entity: button.my_robot_kitchen_clean
    name: Kitchen - Clean now
    show_state: false
    tap_action:
      action: perform-action
      perform_action: button.press
      target:
        entity_id: button.my_robot_kitchen_clean
  - type: tile
    entity: select.my_robot_kitchen_suction
    name: Suction
    features:
      - type: select-options
  - type: tile
    entity: select.my_robot_kitchen_passes
    name: Pass count
    features:
      - type: select-options
  - type: tile
    entity: select.my_robot_kitchen_water
    name: Water level
    features:
      - type: select-options
```

**Replace every example entity ID with the actual ID from your installation.**
These IDs are illustrative, not guaranteed generated names. Omit unsupported
entities, such as water-level controls on models that do not expose them.
See the [complete Sections dashboard example](docs/dashboard-example.md) for
robot status and four generic rooms. Room buttons clean their room immediately;
job-selection switches are only needed for the central Start cleaning button.

## Authentication and security

Email addresses, passwords, captcha codes, and legacy Q/T session credentials
are sensitive. Do not share, publish, commit, or log them.

The integration stores a generated device identity in the Home Assistant config
entry and reuses it during reauthentication. Native email/password entries also
cache reusable Q/T credentials so a restart can establish a fresh Smart Home
session without repeating the interactive login. SID and push-key session
values are not persisted. If the cache is rejected, the integration retries
once with the stored native credentials and refreshes the cache after a
successful authentication.

## Architecture and compatibility

All device and protocol communication is delegated to the separately released
[`python-botslab360`](https://github.com/placix/python-botslab360) library. The
integration pins the library version declared in the manifest and exposes it
through Home Assistant-native entities, actions, config flows, and diagnostics.

The vendor `SweepArea.mode` field is deliberately not exposed as a cleaning
mode: Android app analysis identifies it as a nullable carpet-related value,
not a verified room sweep/mop selector.

## Known limitations

- The 360Robot S9-P room-capable path has been verified. On the 360 S6,
  zero-room setup, start/pause/return-to-dock controls, and the occupancy-grid
  camera have been verified; room cleaning is unavailable in this no-room
  configuration.
- Per-room cleaning-plan mode is not exposed until its vendor representation is
  verified.
- Robots whose map provides an occupancy grid (for example the 360 S6) get a
  **Map** camera that shows the grid with the dock and the robot position (see
  `docs/grid-map.md`). The polygon room-map camera remains disabled. Xiaomi
  Vacuum Map Card support and additional map features are deferred.
- Network discovery never guesses a robot association when MAC verification is
  unavailable or ambiguous.

## Status recovery diagnostics

The integration allows the library up to 125 seconds per robot status
request. The library can retry selected transient network, registration and
HTTP failures within that budget, with at most three status attempts total.
A valid Retry-After cooldown from HTTP 429 or 503 also applies to later
status polls on the same client. During the cooldown those polls return
an error without starting a network request.
The regular polling interval remains 60 seconds after a refresh finishes.
Robots are polled in sequence, so a slow request can delay updates for other
robots on the same entry.

To investigate communication failures, enable the dedicated coordinator
diagnostics and the library retry messages in Home Assistant:

```yaml
logger:
  logs:
    custom_components.botslab360.diagnostics: debug
    botslab360.client: debug
    botslab360.protocol: debug
```

Keep DEBUG overrides off for the parent integration logger and the coordinator
logger to avoid Home Assistant's full coordinator tracebacks. The library logs
retry decisions, recovery, and push cleanup. At entry setup the integration
logs the installed library version. The coordinator logs final failures.

## Development

```bash
python -m pip install -r requirements_test.txt
ruff check .
ruff format --check .
python -m pytest -q -p no:cacheprovider
```

Special thanks to [DrLabel](https://github.com/DrLabel) for contributing the
occupancy-grid map camera through
[PR #6](https://github.com/placix/home-assistant-botslab360/pull/6) and for
repeated real-device testing on a 360 S6.

Special thanks to [TA2k](https://github.com/TA2k) and the
[ioBroker.botslab360](https://github.com/TA2k/ioBroker.botslab360) project for
protocol research and implementation references. This is an independent
project; TA2k is not one of its maintainers. The integration icon is derived
from that MIT-licensed project's icon; see [ATTRIBUTION.md](ATTRIBUTION.md).

This project is licensed under the [MIT License](LICENSE).

## AI-Assisted Development

This project is developed with the assistance of OpenAI Codex. AI tools support
code development, refactoring, testing, and documentation.

AI-generated contributions are reviewed and validated before being incorporated
into the project.
