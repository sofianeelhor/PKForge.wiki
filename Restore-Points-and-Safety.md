# Restore points & write safety

PKForge writes directly into your emulator's save file. A write either completes or leaves the file unchanged, and each one can be undone from a restore point.

## What happens on every write

<p align="center"><img src="images/diagram-write-safety.png" alt="What happens when PKForge writes" width="920" /></p>

1. If nothing changed, nothing is written.
2. The engine re-reads the new save and checks it is valid.
3. Saves that could be damaged are refused: unsupported ROM hacks and unknown layouts open read-only (see [ROM hacks](ROM-Hacks#unsupported-hacks)).
4. Only the slots you edited may differ from the original. Anything else changing stops the write.
5. A **restore point** of the current file is taken, then the file is written.

When a check fails, the message says so and the original file is left as it was.

The container your emulator uses is kept as it was: RetroArch's compressed `.srm`, emulator padding at the end of GBA saves, DeSmuME footers on DS saves, GameCube `.gci` headers.

## Restore points

<p align="center"><img src="images/restore-points.png" alt="Restore points" width="720" /></p>

- Taken **before every write**, including before a restore.
- Each one says what the write was, when, and for which game.
- PKForge keeps the **20 most recent of each save file**. Older ones are removed as new ones are made.
- **Pin** one to keep it for good. Pinned ones do not count in the 20.
- They are in PKForge's private storage, so they are deleted if you uninstall the app. See [Backups & new device](Backups-and-New-Device).

Open them with **R** on Home, from **Settings > Editing and safety > Restore points**, or inside a save from **Y (Save data) > Restore**.

| Button | What it does |
|---|---|
| **A** | Restore |
| **Y** | Pin, or unpin |
| **L / R** | Filter: All, Pinned, Edits, Moves, New Pokémon, Releases, Transfers, Items, World, Restores, Snapshots |

You can also take one yourself at any time: **Snapshot** on the [Saves page](Saves-and-Museum#saves).

## Restoring

1. **Open the save you want to restore.**
2. Open **Restore points** and pick one. A point that belongs to another save is refused.
3. Confirm. A safety copy of the current state is made first, so you can undo the restore too.

## Before and after editing

- Save in game and **close the emulator** before editing.
- After editing, **start the game normally**. Never load a save state made before the edit: it contains the old save and will overwrite your changes the next time the game saves.
- Keep your own copies of saves you care about.
