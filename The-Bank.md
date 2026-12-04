# The Bank

The Bank is PKForge's own storage, outside every save: a place for your whole collection, like Pokémon HOME. Open it from the **Bank** tile on Home.

<p align="center"><img src="images/dual-bank.png" alt="The Bank, with the inspector on the second screen" width="920" /></p>

- Boxes of 30, and new boxes appear as you fill them.
- Pokémon keep their **original bytes**: a Gen 3 Pokémon in the Bank is still a Gen 3 Pokémon. Conversion only happens when you send one to a game of another generation. The same goes for Pokémon from [ROM hacks](ROM-Hacks).
- It works offline and lives in PKForge's private storage. To keep a copy in a folder you can see, set up the [PKForge folder](Backups-and-New-Device#the-pkforge-folder).
- The **Items** tab is the [Item Bank](Item-Bank).

## Putting Pokémon in

From any save, **+** on a Pokémon:

- **Send to Bank** moves it (it leaves the save);
- **Copy to Bank** leaves the original where it is.

Multi-select does the same for many Pokémon at once. See [The box view](The-Box-View#multi-select).

**+** on an empty Bank slot creates a Pokémon, pastes a Showdown set, imports a `.pk` file or scans a `.pk` QR.

## The Bank screen

| Button | What it does |
|---|---|
| **A** | Grab a Pokémon, and drop it |
| **Y** | Mark it |
| **X** | Actions |
| **L / R** | Previous / next box |
| **+** | Menu of the Pokémon |
| **−** | Turn the page on the second screen. With one screen: summary |
| **R3** | Its cry |

Under the Pokémon's card: **Boxes**, **Search**, **Living dex**, **Import** and **Export**.

### Boxes

<p align="center">
<img src="images/bank-boxes.png" alt="All boxes" width="440" />
<img src="images/bank-box-menu.png" alt="Box menu" width="440" />
</p>

Every box at once. **Y** picks one up to reorder it, **+** adds a box, and **X** opens its menu: rename, wallpaper, insert a box, delete, and:

- **Lock this box**: nothing moves in or out.
- **Group**: gather boxes under a name.

### Search

<p align="center"><img src="images/bank-search.png" alt="Bank search" width="720" /></p>

By name or nickname, with filters (shiny, generation, source game, type, legendary / mythical, eggs, level, gender, held item) and twelve sort keys. **A** jumps to the Pokémon, **+** marks all the results.

### Living dex

<p align="center"><img src="images/bank-living-dex.png" alt="Living dex" width="720" /></p>

All 1025 species across the Bank and your saves, normal and shiny, per generation and per game. **X** changes the scope, **Y** shows only what is missing, **A** says how to get a species, and **+** opens the [Dex Autopilot](Living-Dex-Autopilot).

**−** opens the **National Pokédex**: everything your games have seen and caught, even if the Pokémon is long gone.

<p align="center"><img src="images/national-dex.png" alt="National Pokédex" width="720" /></p>

## Menus

<p align="center">
<img src="images/bank-mon-menu.png" alt="Bank Pokémon menu" width="440" />
<img src="images/bank-actions.png" alt="Bank actions" width="440" />
</p>

**+** on a Pokémon: summary, compare, edit, evolve, send to the Poképark, set as widget partner, duplicate, send or copy to a game, move, export, release.

**X (Actions)** works on the marked Pokémon, or on the cursor when nothing is marked: move to another box or position, duplicate, send to the Poképark, export, send to a game, release, mark a range / a box / the whole Bank / by filter, sort, close the gaps, and lock, save, rename or delete the box.

## Taking Pokémon out

**+ > Send to game…** (moves it) or **Copy to game…** (keeps it in the Bank), then pick the game. PKForge shows a preview before anything is written. See [Moving Pokémon between games](Transfers).

## Export

<p align="center"><img src="images/bank-export.png" alt="Export" width="720" /></p>

- **Folder of .pk files**: every Pokémon as a file, readable by PKHeX and PKForge.
- **PKSM bank for the 3DS (.bnk)**: take your collection to PKSM. PKSM cannot hold Scarlet / Violet, Brilliant Diamond / Shining Pearl or Legends Pokémon, so those are left out.

## Import

<p align="center"><img src="images/bank-import.png" alt="Import" width="720" /></p>

- **PKSM bank, dumps zip or .pk files**: from a 3DS, copy `/3ds/PKSM/banks/` (or `/3ds/PKSM/dumps/`) off the SD card to your device, then pick the files. Let's Go Pokémon cannot come in this way yet.
- **Folder of .pk files**. Exact copies are skipped.

> [!IMPORTANT]
> The Bank is deleted if you uninstall PKForge. See [Backups & new device](Backups-and-New-Device).
