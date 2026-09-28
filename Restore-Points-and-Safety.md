# Restore points & write safety

PKForge writes directly into your emulator's save file. It is built so that a write either succeeds cleanly or does not happen, and so that every write can be undone.

## What happens on every write

<p align="center"><img src="images/diagram-write-safety.png" alt="What happens when PKForge writes" width="920" /></p>

1. If nothing actually changed, nothing is written.
2. The engine re-reads the new save and checks it is valid.
3. Saves that could be damaged are refused: unsupported ROM hacks and unknown layouts open read-only (see [ROM hacks](ROM-Hacks#unsupported-hacks)).
4. Only the slots you edited may differ from the original. Anything else changing stops the write.
5. A **restore point** of the current file is taken, then the file is written.

Every failure message ends the same way: *the original was not touched*.

The container your emulator uses is kept exactly as it was: RetroArch's compressed `.srm`, emulator padding at the end of GBA saves, DeSmuME footers on DS saves, GameCube `.gci` headers.

## Restore points

<p align="center"><img src="images/restore-points.png" alt="Restore points" width="720" /></p>

- Taken **automatically before every write**, including before a restore (*Safety copy: the state right before this restore*).
- Each one shows the game, the time, the generation and what the write was (*Deposit Graveler in the Bank*, *Generated – legal*…).
- PKForge keeps the **20 most recent restore points in total**, across all your saves. Older ones are removed as new ones are made.
- Stored in PKForge's private storage, so they are deleted if you uninstall the app.

Open them from **Settings → Restore points**, or inside a save from **Y (Save data) → Restore points**.

## Restoring

1. **Open the save you want to restore first.** A restore writes into the save that is currently open.
2. Open **Restore points** and pick an entry.
3. Confirm. The current state is saved as a new restore point before the restore, so you can undo the restore itself.

> [!WARNING]
> The list shows the restore points of **all** your games. Check the game name and time before restoring: pick one that belongs to the save you have open.

## Your part

- Save in game and **close the emulator** before editing.
- After editing, **start the game normally**. Never load a save state made before the edit: it contains the old save and will overwrite your changes the next time the game saves.
- Keep your own copies of saves you care about. Restore points are a safety net, not a backup plan.
