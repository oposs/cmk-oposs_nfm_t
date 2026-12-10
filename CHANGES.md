# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### New

### Changed

### Fixed

## 2.3.1 - 2026-12-10

### Changed

- The plugin is now on the Checkmk Exchange (exchange.checkmk.com) as oposs-nfm-t, and every release reaches it on its own. Checkmk reviews each upload before the Exchange shows it.

## 2.3.0 - 2026-11-11
### New
- The special agent `agent_oposs_nfm_t` carries the release version as
  well (`__version__`), like the check plugin.

### Changed
- The package no longer ships the metric translation
  `graphing/translations.py`. It mapped the pre-1.0 metric `alarm_count`
  for services that no longer exist, so no graph changes.

### Fixed
- An alarm that NFM-T sent with severity `null` turned "NFM-T AGENT
  STATUS" CRIT with "FETCH_ERROR: Agent Error [DATA_ERROR]: Failed to
  process data", and no alarms or paths came through. Such an alarm now
  counts as OK in "NFM-T Fault Manager Alarms" and "NFM-T System Alarms".
- A connection path with alarm severity `null` made its "NFM-T Service"
  turn UNKNOWN with a crash report. It now counts as cleared and shows OK.
- A host named `test` got its NFM-T data from the files
  `/tmp/nfm_t_*.json` on the Checkmk server instead of from NFM-T. The
  special agent now always reads NFM-T, whatever the host is called.
- "NFM-T Fault Manager Alarms" and "NFM-T System Alarms" listed an alarm
  that NFM-T sent with a capitalised severity, such as "Critical", after
  all others. Alarms are now listed most severe first, whatever the case.
- When NFM-T returned no nodes, "NFM-T System Alarms" showed "No system
  alarms" although NFM-T had sent alarms. It now lists them, next to the
  CRIT "No nodes found" in "NFM-T AGENT STATUS".

## 2.2.0 - 2026-11-09
### New
- The package carries the release version in its check plugin (`__version__`).

### Changed
- The package installs only on Checkmk 2.4.0p1 or newer; it accepted
  Checkmk 2.3.0 before, although the README asks for 2.4.
- Licence is now GNU General Public License v2, matching the headers
  the source files carry. The `LICENSE` file previously held the MIT
  text, which contradicted them.

### Fixed
- The package still installed the old pre-1.0 check `nfm_t` and special
  agent `agent_nfm_t` next to the current ones; both fail to load on
  Checkmk 2.4. They are no longer part of the package.
- A Nokia alarm of severity "warning" turned "NFM-T Fault Manager Alarms"
  or "NFM-T System Alarms" UNKNOWN. It now counts as WARN, as the README
  says.
- When the NFM-T API failed, "NFM-T AGENT STATUS" did not show the
  reason, and the Check_MK service reported "Agent exited with code 2"
  instead. The special agent now exits normally after it reports the
  error, so "NFM-T AGENT STATUS" turns CRIT with the reason.

## 2.1.0 - 2026-06-10
### New
- **Configurable alarm severity mapping**: New "Fault-management alarm severity mapping"
  option in the OPOSS NFM-T special-agent rule lets you map each Nokia severity
  (critical / major / minor) to a Checkmk state. Defaults: `critical → CRIT`,
  `major → WARN`, `minor → OK`. Alarms mapped to OK are still listed in the service
  details but no longer affect the service state or alarm counts (silences noisy
  `minor` alarms). Applies to the node "Fault Manager Alarms" and "System Alarms"
  services only, not to the connection-path services.

### Changed
- Default severity mapping for fault-management alarms changed: `major` now maps to
  WARN (was CRIT) and `minor` now maps to OK (was WARN). Use the new severity-mapping
  option to restore the previous behaviour if needed.

### Fixed
- Alarms without an `neName` (e.g. NSP/adapter-level alarms) were silently dropped.
  They now fall back to the central "System Alarms" service (keyed by `neId`, or
  `NFM-T` if neither is present) so they are no longer lost.

## 2.0.0 - 2025-12-16
### New
- **Piggyback support**: Each NFM-T node now becomes a virtual host in Checkmk
- **Service monitoring**: Connection/path services from `/oms1350/data/otn/connection/path` are now monitored
  - Services appear on both endpoint nodes (a1NodeName and z1NodeName)
  - Service name uses stable ID: `NFM-T Service {id}`
  - Service details show guiLabel, effectiveRate, and port labels
  - Non-Up services shown as UNKNOWN (gray)
- **System Alarms service**: Alarms not assigned to any node (e.g., MNC-FM) are shown on the NFM-T host
- New check sections: `oposs_nfm_t_node` (node alarms), `oposs_nfm_t_service` (connection services)
- New metrics: `oposs_nfm_t_system_alarm_count`, `oposs_nfm_t_system_error_count`, `oposs_nfm_t_system_warning_count`

### Changed
- Agent output now uses piggyback format with `<<<<hostname>>>>` markers
- Main NFM-T host now only shows AGENT STATUS and System Alarms
- Node alarms moved to piggyback hosts under "NFM-T Fault Manager Alarms" service

## 1.0.8 - 2025-11-27
### Fixed
- nameing inconsistancy

## 1.0.7 - 2025-11-27
### Fixed
- nameing inconsistancy

## 1.0.6 - 2025-11-19
### Fixed
- Port field now uses Integer type for compatibility with Check MK 2.3 NetworkPort validator

## 1.0.5 - 2025-11-19
### Changed
- allow install on 2.3

## 1.0.4 - 2025-11-18
### Fixed
- make ssl cert validation config look nicer

## 1.0.3 - 2025-11-18

## 1.0.2 - 2025-11-18
### New
- add option to disable cert validation

### Fixed
- use host address not ip address

## 1.0.1 - 2025-11-18
### Fixed
- Password handling

## 1.0.0 - 2025-11-17
### New
- Added `graphing/translations.py` for seamless metric migration
- Added `__init__.py` package marker
- Added type-safe parameter validation via Pydantic

### Changed
- **BREAKING**: Complete migration to Checkmk 2.4+ architecture
- Migrated plugin structure to `cmk_addons/plugins/oposs_nfm_t/` (unified location)
- Upgraded check plugin from v1 API to v2 API (`cmk.agent_based.v2`)
- Upgraded ruleset from old WATO API to `cmk.rulesets.v1`
- Created new `server_side_calls` component with type-safe Pydantic models
- Changed section name from `nfm_t` to `oposs_nfm_t` for consistency
- Renamed metrics with proper prefixes (`oposs_nfm_t_*`) to prevent conflicts
- Added metric translations to preserve historical RRD data during renaming
- Special agent now in `libexec/agent_oposs_nfm_t` (executable, no .py extension)
- Removed all old plugin files from legacy locations

### Fixed
- Improved password handling with modern password store integration
- Better alignment with Checkmk 2.4 naming conventions


