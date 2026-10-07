# Saved Games

Back up the saves on your USB/SD drive to another folder on the same drive, and get them back if a save gets corrupted or deleted. Only shown with a USB/SD drive connected.

| Entry | What it does |
| --- | --- |
| Backup Saved Games to USB | Copies your saves folder to `/media/data/saves_backup` |
| Restore Saved Games from USB | Copies the backup back into your saves folder |

**Backup** mirrors the saves folder: a save you deleted since the last backup is also removed from the backup. System folders (`FOLDER`, `hakchi`, `home-menu`, `mcp-state`) and system files are skipped.

**Restore** overwrites saves with the same name and leaves every other save alone.

> The backup is on the same drive as your saves. Copy `/media/data/saves_backup` to a PC from time to time to be safe from a dead drive too.
