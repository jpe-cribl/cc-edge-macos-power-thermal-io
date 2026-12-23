# VisiCore - The Mac Pack Extension (Power)

[![PR checks][badge-ci]][ci] [![Release][badge-release]][release-wf]
[![Latest release][badge-latest]][latest] [![License][badge-license]][license]

**Mac battery and thermal pressure telemetry for Cribl Edge.**

This extension adds two Sources to a Cribl Edge Node on macOS. Each runs one
standard macOS command, and both ship turned off. It works beside
[VisiCore - The Mac Pack][core].

Exec Sources run commands, so this extension ships on GitHub only.

## Who should use it

Use it to watch battery health on Mac laptops and thermal pressure on any
Mac.

## Before you install

- Run Cribl Edge on macOS. The minimum version is `minLogStreamVersion` in
  [package.json](package.json).
- Decide where the events go. The Pack has Sources and Routes, but no
  Destination. Its Routes send events on to your Fleet's own Routes, or to
  the global Routes on a single Edge Node. Events that match none of your
  Routes go to your default Destination.

## Install

1. On a single Edge Node, open **Processing > Packs**. In a Fleet, open
   **More > Packs**.
2. Select **Add Pack**, then **Import from File**. Upload the `.crbl` file
   from the [latest release][latest].
3. Commit and deploy.

Do not add this Pack as a Pipeline in the global Routes table. Its Sources
already send events through the Pack's own Routes.

## How to use

1. Open the Pack's **Sources** and turn on the ones you need.
2. Commit and deploy.
3. Open **Live Data** for each Source and check that events arrive.

| Source | Command | Every |
| --- | --- | --- |
| `vct_in_macos_battery` | `system_profiler -json SPPowerDataType` | 300 s |
| `vct_in_macos_thermal` | `pmset -g therm` | 60 s |

## What you get

| Pipeline | What it adds |
| --- | --- |
| `vct_macos_battery` | `battery_charge_percent`, `battery_charging`, `battery_cycle_count`, `battery_health_percent` and `battery_condition` |
| `vct_macos_thermal` | Only the fields in the next section. The readings stay in `_raw`. |

`battery_health_percent` is the Maximum Capacity in System Settings.
`battery_condition` is Apple's own verdict, such as `Good`.

## Routes and fields

Each Route and Pipeline is named `vct_` plus the `datatype` it handles. Every
Pipeline sets these fields:

- `sourcetype`: kept if the Source sets it, otherwise copied from `datatype`.
- `index`: the `vct_index_health` Pack variable, `os` by default.
- `metadata.version`: the OCSF version.
- `metadata.product`: `macOS` by `Apple`.
- `device.os`: `macOS`, with OCSF type ID 300.

Existing values are never overwritten, except `index`.

## Permissions

The commands need no extra macOS permissions.

## Known limitations

- Macs without a battery have no battery fields.
- Battery events include the battery's serial number in `_raw`.

## Upgrades

### From an older version

macmon and wired memory moved to the [GPU extension][gpu]. powermetrics was
removed, because macmon reports the same power rails in a much smaller event.

The Pack now has its own Sources, and the battery fields have new names. The
`anomaly` fields are gone: use `battery_condition`.

1. Turn off the Exec Sources that you created for the old version.
2. Install this version, and the GPU extension if you need it.
3. Turn on the new Sources, then commit and deploy.

## Release versions

| Version | Changes |
| --- | --- |
| 0.3.0 | Own Sources with plain commands. macmon and wired memory moved to GPU. powermetrics removed. OCSF. |
| 0.2.0 | Added battery and macmon. |
| 0.1.0 | First release. |

Full notes are on the [releases page][releases].

## Sample events

The Pack ships one sample file for each Pipeline. Each event is a capture
from its Source on a reference Mac, before any Pipeline. Only the host name,
serial number, dates, and the `__metadata` field were changed.

## Authors

- Jacob P Evans - <jevans@visicoretech.com>
- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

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

[core]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-io
[gpu]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io/releases
[repo]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-power-io
[releases]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-power-io/releases
[slack]: https://cribl-community.slack.com
[badge-ci]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-power-io/actions/workflows/pr-checks.yml/badge.svg?branch=main
[ci]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-power-io/actions/workflows/pr-checks.yml
[badge-release]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-power-io/actions/workflows/release.yml/badge.svg
[release-wf]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-power-io/actions/workflows/release.yml
[badge-latest]: https://img.shields.io/github/v/release/vct-cribl/vct-visicore-edge-the-mac-pack-power-io
[latest]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-power-io/releases/latest
[badge-license]: https://img.shields.io/github/license/vct-cribl/vct-visicore-edge-the-mac-pack-power-io
[license]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-power-io/blob/main/LICENSE
