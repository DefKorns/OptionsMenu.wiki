# RetroArch

Shown when RetroArch is installed. Works with RetroArch Neo and with the `_km` RetroArch Xtreme (Ozone).

## Settings

| Entry | What it does |
| --- | --- |
| Restore Default Settings | Puts back the default RetroArch config. Your game/core overrides and remaps are kept |
| Restore Default Settings (All) | Same, **and** deletes every game/core override and remap |

## Backups

| Entry | Where |
| --- | --- |
| Backup Settings to NAND | `/etc/ra_backup/` |
| Backup Settings to USB | `USB:/data/ra_backup/` |
| Restore Settings from NAND | Restores from `/etc/ra_backup/` |
| Restore Settings from USB | Restores from `USB:/data/ra_backup/` |
| Delete all settings backups | Removes both |

Good to do before trying new cores or settings: if something goes wrong, restore and you're back where you were.

## BIOS files

| Entry | What it does |
| --- | --- |
| Transfer BIOS file(s) | Copies the BIOS files on the console to `USB:/data/ra_bios`, and the ones in that folder to the console |
| Delete BIOS file(s) from NAND | Removes the BIOS files from the console's internal memory, e.g. once they're on your USB/SD drive |

## Clean-up

| Entry | What it does |
| --- | --- |
| Delete game and core overrides | Removes only the overrides |
| Delete remap files | Removes only the remaps |

## Load screens

**Toggle RA and Canoe load screens** turns the RetroArch and Canoe loading screens on or off. Shown when your RetroArch build has them.

The USB entries only show up with a USB/SD drive connected.
