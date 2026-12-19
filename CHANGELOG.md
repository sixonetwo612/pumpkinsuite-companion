# Changelog

## 0.1.0 - 2026-12-19

### Added

- Four hotkeys that open the server menus: /dev, /pet, /forge, /boss. Unbound by default; set them in Options > Controls > Key Binds > Pumpkin Suite. They just send the command, so they work on any server.
- Companion HUD (top-left, small dark plate): the next world boss and a countdown with a burning wick that burns down over the last 5 minutes; digits turn ember-red in the last 60 seconds and show 'now' when it spawns.
- Skill XP bar under it: level and XP into the level; a gold flash when you gain XP; the bar dims after a few seconds of no change.
- Press H to hide or show the HUD (remembered). It also hides with F1 and on the F3 debug screen.
- Off switch: set hudEnabled to false in config/pumpkinsuite-companion.json; then the mod sends nothing to the server and draws nothing.

### Requirements

- Minecraft 26.4 (Java Edition)
- Fabric Loader 0.20.1 or newer
- Fabric API 0.169.4+26.4
- Java 25 (the launcher brings it)

The HUD only shows data on a Pumpkin Suite server; on other servers it stays empty and the hotkeys still work.