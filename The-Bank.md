# The Bank

The Bank is PKForge's own storage, outside every save: a place for your whole collection, like Pokémon HOME. Open it from the **Bank** tile on Home.

<p align="center"><img src="images/dual-bank.png" alt="The Bank, with the inspector on the second screen" width="920" /></p>

- Boxes of 30, and new boxes appear as you fill them.
- Pokémon keep their **original bytes**: a Gen 3 Pokémon in the Bank is still a Gen 3 Pokémon. Conversion only happens when you send one to a game of another generation.
- It works offline and lives in PKForge's private storage.

## Putting Pokémon in

From any save, **+** on a Pokémon:

- **Send to Bank** moves it (it leaves the save);
- **Copy to Bank** leaves the original where it is.

Multi-select does the same for many Pokémon at once. See [The box view](The-Box-View#multi-select).

## The Bank screen

Top strip: page arrows and the box counter, then **Boxes**, **Export**, **Import**, **Search** and **Living dex**. Footer: **A** grab, **Y** mark, **X** actions, **L / R** box, **+** menu.

| | |
|---|---|
| <img src="images/bank-boxes.png" alt="All boxes" /> | **Boxes** shows every box at once. Carry a box with **Y** to reorder, **X** for rename, wallpaper, insert and delete. |
| <img src="images/bank-search.png" alt="Bank search" /> | **Search** by name or nickname, with filters (shiny, generation, source game, type, legendary / mythical, eggs, level, gender, held item) and twelve sort keys. **+** turns the results into marks. |
| <img src="images/bank-living-dex.png" alt="Living dex" /> | **Living dex** tracks all 1025 species across the Bank and your saves, normal and shiny, per generation, per game, with forms. |

**+** on a Pokémon: summary, edit, evolve, send to Poképark, duplicate, send or copy to a game, move, export, release.

<p align="center">
<img src="images/bank-mon-menu.png" alt="Bank Pokémon menu" width="440" />
<img src="images/bank-actions.png" alt="Bank actions" width="440" />
</p>

**X (Actions)** works on the marked Pokémon, or on the cursor when nothing is marked: move to another box or position, duplicate, export, send to a game, release, mark by range / box / filter, sort, compact the Bank, rename, wallpaper or delete a box.

## Taking Pokémon out

**+ → Send to game…** (moves it) or **Copy to game…** (keeps it in the Bank), then pick the game. PKForge shows a preview before anything is written. See [Moving Pokémon between games](Transfers).

## Export

<p align="center"><img src="images/bank-export.png" alt="Export" width="720" /></p>

- **Folder of .pk files**: every Pokémon as a file, readable by PKHeX and PKForge. Use this for backups.
- **PKSM bank for the 3DS (.bnk)**: take your collection to PKSM. PKSM cannot hold Scarlet / Violet, Brilliant Diamond / Shining Pearl or Legends Pokémon, so those are left out.

## Import

<p align="center"><img src="images/bank-import.png" alt="Import" width="720" /></p>

- **PKSM bank, dumps zip or .pk files**: from a 3DS, copy `/3ds/PKSM/banks/` (or `/3ds/PKSM/dumps/`) off the SD card to your device, then pick the files.
- **Folder of .pk files**.
- **Scan a .pk QR** (from **+** on an empty Bank slot) imports a Pokémon shown as a QR code by another PKForge.

> [!IMPORTANT]
> The Bank is deleted if you uninstall PKForge. Export it to a folder of `.pk` files first.
