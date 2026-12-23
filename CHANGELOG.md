# Changelog

## 0.1.2 - 2026-12-23

### Added

- Press V to inspect your weapon (first one: Velm, whose chain swings along). Velm has three moves and plays one at random. Anything you do stops it at once. Rebind it in Controls, or set inspectEnabled to false in config/pumpkinsuite-companion.json.
- Your watch and bracelet show on your own arms in first person, in the metal you wear. Hold V with an empty hand to lift both wrists and look at them. Needs the server's resource pack.
- Optional key "Toss items to the other hand" (not set by default, set it in Controls): switches your main hand, and what you hold flies over to the other hand. With something in both hands, the two items cross in the air.
- A drawn bow now points where you aim.

## 0.1.1 - 2026-12-19

### Changed

- New look for the HUD: a deep red plate with a brass level tab. The tab lights up brass for a moment when you level up.
- The XP bar is thicker, with a brass frame, and its leading edge is dithered so you can see it move.
- The boss countdown bar is thicker too, with a brass frame and posts at both ends.
- Very high levels fit in the tab (level 1,000,000 shows as 1.0M).
- On Pumpkin Suite servers, the skill XP bar that used to sit at the top of the screen ("Mining 12  +60 XP") now lives inside the HUD plate. When you gain skill XP, a row slides open under your level: the skill and its level, a "+60 XP" that pops, and a small bar that fills up. It closes smoothly a few seconds after your last gain. Other boss bars (the Wither, the Ender Dragon, world bosses) look and sit as before, and so does everything on other servers. To get the old green bar back, set restyleMmoBar to false in config/pumpkinsuite-companion.json.
- Text colours were checked for readability on bright and dark backgrounds.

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