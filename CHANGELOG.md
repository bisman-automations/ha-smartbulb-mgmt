# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] - 2026-12-18

### Fixed

- **Bulbs coming back online leave the switch alone.** With **Two-way sync** on, a bulb that dropped off the network and came back on (many bulbs come back on after a power cut), or that showed up again when Home Assistant started, turned the wall switch on as if someone had switched the bulb. Only real changes count now, as they already did for the switch.
- **No commands to an offline switch.** When the switch was unavailable, a bulb change still sent it an on or off command, which failed and filled the log with warnings. It's now skipped.

## [0.2.0] - 2026-12-04

### Changed

- **Renaming an entity no longer breaks the link.** Giving the switch, one of the bulbs or the holiday entity a new entity ID used to stop the bulbs following the switch and raise a repair. Smart Bulb Management now saves the new entity ID by itself and carries on.
- **Less work while Holiday Lighting runs.** A bulb changing color or brightness while it stays on is no longer looked at as a possible switch change.

## [0.1.1] - 2026-12-04

### Fixed

- **Reconfigure restarts the link once.** Choosing a different switch with **Reconfigure** restarted the switch-to-bulbs link twice, and from Home Assistant 2026.12 also logged a warning about it. It now restarts once. Saving **Configure** still applies the new settings straight away.

## [0.1.0] - 2026-11-27

### Added

- First release of Smart Bulb Management: link a switch or dimmer in Smart Bulb Mode to the smart bulbs it powers, set up from **Settings > Devices & services**.
- Two-way sync: the switch drives the bulbs, and bulbs changed elsewhere move the switch without anything bouncing back, even for bulbs that report slowly (Zigbee groups, cloud bulbs).
- Holiday Lighting awareness: while the holiday status is **On**, the switch leaves holiday colors alone unless you turn on **Override holiday lighting**, and it can pause Holiday Lighting when you turn the switch off.
- Default RGB color, color temperature and brightness for when the switch turns the bulbs on.
- **Reconfigure** to choose a different switch or dimmer for the same bulbs.
- Repairs when the switch or a bulb is deleted or renamed.
- Diagnostics download.
- A switch that drops off the network and comes back isn't treated as a press, and light commands that fail are logged as warnings.

[0.2.1]: https://github.com/bisman-automations/ha-smartbulb-mgmt/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/bisman-automations/ha-smartbulb-mgmt/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/bisman-automations/ha-smartbulb-mgmt/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/bisman-automations/ha-smartbulb-mgmt/releases/tag/v0.1.0
