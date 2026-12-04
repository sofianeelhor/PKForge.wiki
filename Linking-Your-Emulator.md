# Linking your emulator

PKForge does not run inside your emulator and does not need root. It reads the **folder your emulator already saves into**, after you give it access once through Android's folder picker.

<p align="center"><img src="images/diagram-linking.png" alt="How linking works" width="920" /></p>

A linked folder is called a *storage unit*. It stays linked across restarts, and every Pokémon save found inside it appears on the Home shelf. Backup copies go to **Settings > Games and folders > Hidden saves** instead.

## The steps

**1.** On Home press **Y (Link)**, or open **Settings > Games and folders > Link an emulator**. Choose the platform:

<p align="center"><img src="images/link-platforms.png" alt="Choose a platform" width="720" /></p>

**2.** Choose your emulator. Each platform lists the emulators PKForge knows:

<p align="center"><img src="images/link-gba-emulators.png" alt="Game Boy Advance emulators" width="720" /></p>

Game Boy / Game Boy Color, Nintendo DS and Nintendo 3DS:

<p align="center">
<img src="images/link-gb-emulators.png" alt="GB / GBC emulators" width="290" />
<img src="images/link-ds-emulators.png" alt="DS emulators" width="290" />
<img src="images/link-3ds-emulators.png" alt="3DS emulators" width="290" />
</p>

**3.** Read the short guidance, then press **Choose folder**:

<p align="center"><img src="images/guide-retroarch.png" alt="Link RetroArch guidance" width="720" /></p>

**4.** In the Android picker (see [Choosing the right folder](Choosing-the-Right-Folder) if you are unsure where to look), open the emulator's save folder and press **Use this folder**, then **Allow**:

<p align="center"><img src="images/picker-retroarch.png" alt="Android folder picker" width="720" /></p>
<p align="center"><img src="images/picker-allow.png" alt="Allow access" width="720" /></p>

**5.** PKForge scans the folder and tells you what it found:

<p align="center"><img src="images/linked-retroarch.png" alt="RetroArch linked, 6 saves found" width="720" /></p>

Your games are now on the Home shelf.

## Which emulators, which folder

| Platform | Emulator | Pick this folder | Save files | Page |
|---|---|---|---|---|
| GB / GBC | RetroArch | `RetroArch/saves` (or the whole RetroArch folder) | `.srm` | [RetroArch](RetroArch) |
| GB / GBC | Pizza Boy C | the folder holding its `.sav` battery saves | `.sav` | [Pizza Boy](Pizza-Boy) |
| GB / GBC, GBA | Linkboy | its saves folder | battery saves | [Linkboy](Linkboy) |
| GB / GBC | My OldBoy! | `MyOldBoy` or `MyOldBoy/save` | `.sav` | [My Boy! / My OldBoy!](My-Boy) |
| GBA | RetroArch | `RetroArch/saves` | `.srm` | [RetroArch](RetroArch) |
| GBA | Pizza Boy A | the folder holding its `.sav` battery saves | `.sav` | [Pizza Boy](Pizza-Boy) |
| GBA | My Boy! | `MyBoy` or `MyBoy/save` | `.sav` | [My Boy! / My OldBoy!](My-Boy) |
| GB / GBC, GBA, DS | PokeDaisy | the save folder chosen in its setup | `.sav`, `.srm` | [PokeDaisy](PokeDaisy) |
| GB / GBC, GBA, DS | Afterplay | no folder: the save you exported from it | one file | [Afterplay](Afterplay) |
| DS | melonDS | next to your ROMs, or melonDS's save folder | `.sav` | [melonDS](melonDS) |
| DS | DraStic | `DraStic/backup` | `.dsv` | [DraStic](DraStic) |
| DS | RetroArch | `RetroArch/saves` | `.srm` | [RetroArch](RetroArch) |
| GameCube | Dolphin | the `GC` folder, a region folder, or `Card A` / `Card B` | `.gci` | [Dolphin](Dolphin) |
| 3DS | Azahar / Lime3DS | the user folder you chose in its setup (the one containing `sdmc`) | `main` | [Azahar / Lime3DS](Azahar-and-Lime3DS) |
| 3DS | Citra MMJ | `citra-emu` (through the *Citra MMJ* entry in the picker) | `main` | [Citra MMJ](Citra-MMJ) |
| Switch | Eden | its files root (the folder containing the emulated storage) | `main`, `*.bin` | [Eden](Eden) |

Not in the list? See [Other emulators](Other-Emulators) and [Single save file](Single-Save-File).

## How PKForge finds your saves

- **The game is detected from the file's content**, not its name or extension. Renaming a file never changes which game PKForge thinks it is.
- File names only act as a quick first filter. For the GB, GBA and DS emulators, files ending in `.sav .srm .bin .dat .gci .dsv .bak .main`, or with no extension, are read. Dolphin looks for `.gci`, and the 3DS and Switch emulators for their own files. Empty files and files larger than 32 MB are skipped.
- Folders that never hold battery saves are skipped to keep scans fast: `states`, `cheats`, `config`, `cores`, `shaders`, `screenshots`, `thumbnails`, `system`, `playlists` and similar. RetroArch's `roms` folder is skipped too.
- **Save states are never read.** PKForge edits the battery save (the in-game save), which is what the game loads when it boots normally.
- A scan runs once each time PKForge starts. After adding new saves, use **Settings > Games and folders > Rescan games**.

## "No saves found"

<p align="center"><img src="images/settings-linked-storage.png" alt="Linked storage" width="720" /></p>

If a link finds nothing, the folder still stays linked and PKForge tells you where to point instead. The usual causes:

1. **Wrong folder.** See [Choosing the right folder](Choosing-the-Right-Folder).
2. **Wrong level of folder.** Pick the folder that *contains* the saves (or its parent), not a file and not an unrelated folder.
3. **The emulator keeps saves elsewhere.** Many emulators have a "save folder" setting. Check it and link that folder.
4. **The file is not a Pokémon save.** Files that look like saves but do not read as one are counted as *rejected* in the scan report.
5. **Android hides the folder.** Some emulators keep saves in `Android/data/...`, which newer Android versions do not show in the picker. Export the save from the emulator and use [Single save file](Single-Save-File).

**Settings > Games and folders > Scan report** shows what was scanned, accepted and rejected, and why. If you are still stuck, copy it and [open a *save not found* issue](https://github.com/sofianeelhor/PKForge/issues/new/choose).

<p align="center"><img src="images/scan-report.png" alt="The scan report" width="720" /></p>

To remove a link: **Settings > Games and folders > Manage linked storage > Unlink**. Your files stay on the device.

## Emulated consoles (3DS, Switch)

<p align="center"><img src="images/emulated-storage-confirm.png" alt="Emulated console storage confirmation" width="720" /></p>

Saves inside Azahar, Citra MMJ or Eden live in the emulator's emulated SD card or NAND and are edited in place. PKForge asks you to confirm before connecting and backs the file up before every write. Close the emulator first.
