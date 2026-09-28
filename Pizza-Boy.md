# Pizza Boy A / Pizza Boy C

**Pizza Boy A** is the Game Boy Advance emulator, **Pizza Boy C** the Game Boy / Game Boy Color one. They link the same way. **Save files:** `.sav` battery saves.

<p align="center">
<img src="images/guide-pizzaboy-a.png" alt="Link Pizza Boy A" width="440" />
<img src="images/guide-pizzaboy-c.png" alt="Link Pizza Boy C" width="440" />
</p>

## Steps

1. Save in game and close Pizza Boy completely.
2. In PKForge: **Y (Link) → Game Boy Advance → Pizza Boy A (GBA)**, or **Game Boy / Game Boy Color → Pizza Boy C (GB/GBC)**.
3. Press **Choose folder** and select the folder that contains the **battery saves (`.sav`)**, not the save states.

PKForge looks in `save` or `saves` subfolders automatically, so you can also pick their parent folder.

## When Android hides the folder

Depending on the Pizza Boy version and your Android version, its saves may sit in a folder the Android picker cannot open. In that case:

1. **Export** the battery save from Pizza Boy to a normal folder (for example `Download`).
2. Link that folder, or open the exported file with [Single save file](Single-Save-File).
3. After editing, **import** the edited file back into Pizza Boy.
4. Restart the game normally.

## After editing

Start the game from its battery save. Do not load a save state made before the edit.
