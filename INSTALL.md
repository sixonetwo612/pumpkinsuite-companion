# Pumpkin Suite Companion 0.1.0: install

## What you need

- Minecraft 26.4 (Java Edition)
- Fabric Loader 0.20.1 or newer
- Fabric API 0.169.4+26.4
- Java 25 (the launcher brings it)
- The file `pumpkinsuite-companion-0.1.0.jar` from the download page

## Install with the official Minecraft Launcher

a) Install Fabric Loader for 26.4 with the Fabric installer from https://fabricmc.net/use/installer/ (choose Minecraft 26.4, loader 0.20.1 or newer).

b) Download Fabric API 0.169.4+26.4 from https://modrinth.com/mod/fabric-api (pick the 26.4 file).

c) Open the `.minecraft` folder (Windows: press Win+R, type `%appdata%\.minecraft`; macOS: `~/Library/Application Support/minecraft`; Linux: `~/.minecraft`), make a folder named `mods` if it is missing, and put both jars in it.

d) Start the launcher, pick the `fabric-loader-...-26.4` profile, Play.

## Install with Prism Launcher or MultiMC

Create an instance for 26.4, Edit > Version > Install Fabric, then Mods > Add file for both jars (or 'Download mods' and search Fabric API).

## Check that it works

Options > Controls > Key Binds shows a 'Pumpkin Suite' section with 4 keys and the HUD toggle; join the Pumpkin Suite server and the plate appears top-left once there is a boss timer or XP.

## Check the download

The page lists a SHA-256. Windows PowerShell: `Get-FileHash .\pumpkinsuite-companion-0.1.0.jar`; macOS/Linux: `shasum -a 256 pumpkinsuite-companion-0.1.0.jar`. The value must match.

## Settings

`config/pumpkinsuite-companion.json` keys `hudEnabled`, `hudVisible`, `showBossTimer`, `showXpBar`, all true by default (true/false).

## Problems

**Incompatible mods found / requires fabric-api** - Fabric API is missing or the wrong version.

**Outdated client / server** - You are not on 26.4.

**Game crashes on start** - Remove the mod and send the crash log from `.minecraft/crash-reports`.

## Remove it

Delete the jar from `mods`.

## License

MIT, see LICENSE inside the jar.