# VisiCore - The Mac Pack Extension (Power)

[![PR checks][badge-ci]][ci] [![Release][badge-release]][release-wf]
[![Latest release][badge-latest]][latest] [![License][badge-license]][license]

**Mac battery and thermal pressure telemetry for Cribl Edge.**

This extension adds two Pipelines to a Cribl Edge Node on macOS. They shape
battery and thermal samples from two Exec Sources that you create. It works
beside [VisiCore - The Mac Pack][core].

Exec Sources run commands, so this extension ships on GitHub only. It is
not in the Cribl Packs Dispensary.

## Who should use it

Use it to watch battery health on Mac laptops and thermal pressure on any
Mac.

## Before you install

- Cribl Edge 4.16 or later on macOS.
- Permission to create Exec Sources on the Edge Node.

## Install

1. Download the latest `.crbl` file from the [releases page][latest].
2. In Cribl Edge, open **Processing → Packs**, select **Add Pack**, then
   **Import from file**, and choose the file.
3. Commit and deploy.

## How to use

1. Create an Exec Source for each command below, with the Source ID in the
   table. Paste the command from the file in `default/exec/`.
2. On each Source, add a field named `datatype` with the value in the table.
3. Send the Sources to this Pack with QuickConnect or a Route.
4. Commit, deploy, and check the events in a live capture.

| Source ID | Command file | `datatype` | Suggested interval |
| --- | --- | --- | --- |
| `vct_in_macos_battery` | `macos-battery.cmd` | `macos_battery` | 300 seconds |
| `vct_in_macos_thermal` | `macos-thermal.cmd` | `macos_thermal` | 60 seconds |

## What you get

| Pipeline | What it adds |
| --- | --- |
| `vct_macos_battery` | Charge, power source, cycle count, capacity and health |
| `vct_macos_thermal` | The output of `pmset -g therm` |

The battery Pipeline adds `battery_health_percent`. Below 80 percent it also
adds `anomaly` and `anomaly_reason`.

## Routes and fields

Each Route matches one `datatype` and sends events to the Pipeline with the
same name. Every Pipeline sets these fields:

- `sourcetype`: kept if the Source sets it, otherwise copied from `datatype`.
- `index`: the `vct_index_health` Pack variable, `os` by default.
- `metadata.version`: `1.10.0`, the OCSF version.
- `metadata.product`: `macOS` by `Apple`.
- `device.os`: `macOS`, with OCSF type ID 300.

Existing values are never overwritten, except `index`.

## Permissions

The commands read `pmset` and `ioreg` and need no extra macOS permissions.

## Known limitations

- Macs without a battery report zeros in the battery fields.
- macOS 27 does not report the battery temperature, so `temperature` is 0.
- `battery_health_percent` can differ a little from System Settings.

## Upgrades

### From v0.2.0

macmon and wired memory moved to the [GPU extension][gpu]. powermetrics was
removed, because macmon reports the same power rails in a much smaller event.

1. Install the GPU extension and move your macmon and wired memory Exec
   Sources to it.
2. Turn off any powermetrics Exec Source.
3. Install this version over the old one, then commit and deploy.

## Release versions

| Version | Changes |
| --- | --- |
| 0.3.0 | macmon and wired memory moved to GPU. powermetrics removed. OCSF. |
| 0.2.0 | Added battery and macmon. |
| 0.1.0 | First release. |

Full notes are in the [changelog][changelog].

## Sample events

The Pack ships one sample file for each Pipeline. Each event is a capture
from its Source on a reference Mac, before any Pipeline. Only the host name,
dates, and the `__metadata` field were changed.

## Author

VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Support

### Community Built

This pack is provided as a community contribution by VisiCore Tech and is
supported on a best-effort basis. It does not carry an official support
commitment from Cribl.

## Contributing to the Pack

To report an issue, request an enhancement, or contribute, please open an
issue or pull request in the [GitHub repository][repo], or connect with
**VisiCore Tech** on [Cribl Community Slack][slack] or at
<CriblPacks@VisiCoreTech.com>.

## License

This pack is licensed under the [Apache License 2.0][license].

[core]: https://github.com/jpe-cribl/cc-edge-the-mac-pack-io
[gpu]: https://github.com/vct-cribl/cc-edge-the-mac-pack-gpu-io/releases
[repo]: https://github.com/jpe-cribl/cc-edge-macos-power-thermal-io
[changelog]: https://github.com/jpe-cribl/cc-edge-macos-power-thermal-io/blob/main/CHANGELOG.md
[slack]: https://cribl-community.slack.com
[badge-ci]: https://github.com/jpe-cribl/cc-edge-macos-power-thermal-io/actions/workflows/ci-gate.yml/badge.svg?branch=main
[ci]: https://github.com/jpe-cribl/cc-edge-macos-power-thermal-io/actions/workflows/ci-gate.yml
[badge-release]: https://github.com/jpe-cribl/cc-edge-macos-power-thermal-io/actions/workflows/release.yml/badge.svg
[release-wf]: https://github.com/jpe-cribl/cc-edge-macos-power-thermal-io/actions/workflows/release.yml
[badge-latest]: https://img.shields.io/github/v/release/jpe-cribl/cc-edge-macos-power-thermal-io
[latest]: https://github.com/jpe-cribl/cc-edge-macos-power-thermal-io/releases/latest
[badge-license]: https://img.shields.io/github/license/jpe-cribl/cc-edge-macos-power-thermal-io
[license]: https://github.com/jpe-cribl/cc-edge-macos-power-thermal-io/blob/main/LICENSE
