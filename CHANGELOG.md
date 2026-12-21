# Changelog

Release history for this pack. Newest first.

## v0.3.0

- The Pack has its own Sources, `vct_in_macos_battery` and
  `vct_in_macos_thermal`. Each runs one plain macOS command.
- Pipelines are `vct_macos_battery` and `vct_macos_thermal`.
- macmon and wired memory moved to the GPU extension.
- powermetrics removed: its events were too large for Cribl Edge to keep whole,
  and macmon in the GPU extension reports the same power rails.
- OCSF 1.10.0 `metadata` and `device.os` fields on every event.
- The index comes from the `vct_index_health` Pack variable, default `os`.
- Battery fields come from `system_profiler` and match System Settings. The
  `anomaly` fields are replaced by Apple's own `battery_condition`.
- Real sample events for each Pipeline, and the Apache 2.0 license.

## v0.2.0

- `macos_battery` pipeline: index `os`, sourcetype `macos:power:battery`, a
  `battery_health_percent` field and an anomaly flag below 80 percent health.
- `macos_macmon` pipeline: index `mac_perf`, sourcetype `macos:perf:macmon`,
  flattened temperature, memory and GPU fields, and 13 gauge metrics.
- Exec command text for thermal, battery and macmon in `default/exec/`, with
  routes by exec input id, fixtures and sample events.

## v0.1.0

- Initial pack: `macos_powermetrics`, `macos_wired_memory`, and `macos_thermal`
  pipelines, each with a constant `index` and `sourcetype`.
- Exec command text for powermetrics and wired memory in `default/exec/`.
- Routes matching each exec input by `__inputId`.
- Fixtures per pipeline and sample events for the Cribl UI.
