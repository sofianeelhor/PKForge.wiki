# Other emulators (John GBA, mGBA…)

PKForge recognizes a save **by its content**, not by which emulator wrote it. Every Game Boy, GBA, DS and GameCube entry uses the same scanner: the choice only changes the name and icon shown, and which subfolders are checked first.

So an emulator that is not in the list can still be used:

1. Find where it keeps its **battery saves** (in-game saves, not save states). Many emulators write a `.sav` next to the ROM by default, or in a save folder you can see in their settings.
2. Link that folder with the closest entry: **Linkboy** works well for GB / GBC / GBA folders because it also walks ROM folders, and **melonDS** for DS folders.
3. Or open the file directly with [Single save file](Single-Save-File).

Accepted file names: `.sav`, `.srm`, `.bin`, `.dat`, `.dsv`, `.bak`, `.main`, or no extension. The extra bytes some emulators add at the end of GBA saves are kept when PKForge writes.

Changing emulator? PKForge can also [convert a save](Saves-and-Museum#convert-for-another-emulator).

> [!NOTE]
> These emulators are not tested one by one. If yours is not found, [open a *save not found* issue](https://github.com/sofianeelhor/PKForge/issues/new/choose) with **Settings > Games and folders > Scan report**, so we can add it.
