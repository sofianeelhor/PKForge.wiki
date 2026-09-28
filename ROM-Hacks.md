# ROM hacks

PKForge supports these ROM hacks with their own data (species, moves, items, forms), so they display and edit correctly:

| Hack | Base | Emulator | Notes |
|---|---|---|---|
| **Pokémon Unbound** (v2.1.x) | FireRed + CFRU | RetroArch, Linkboy, Pizza Boy A | 25 boxes, the full Unbound species / move / item tables. |
| **Radical Red** (v4.1) | FireRed + CFRU | RetroArch, Linkboy, Pizza Boy A | 22 boxes, the bag editor, Radical Red's species and items. |
| **GS Chronicles** | FireRed + CFRU | RetroArch, Linkboy, Pizza Boy A | 25 boxes, GS Chronicles' own Pokédex slots. Tables used with the author's permission. |
| **Luminescent Platinum** | Brilliant Diamond | Eden | v1.1 and v1.3 saves, custom forms and form icons. |
| **Pokémon Compass** | Scarlet / Violet | Eden | Compass's own settings editor. |

<p align="center"><img src="images/dual-unbound.png" alt="An Unbound save with the inspector" width="920" /></p>

## How they are recognised

Nothing to rename or configure: the hack is detected from the save itself (Unbound and GS Chronicles by their save signature, Radical Red by its section layout, Luminescent Platinum by its size and header, Compass by a marker in the save). Link the emulator folder as usual.

## Differences from official games

- **No legality verdict** on Unbound, Radical Red, GS Chronicles and Luminescent Platinum: legality data only exists for official games, so their Pokémon are neither marked legal nor illegal.
- **No batch tools** on the GBA hacks (Battle prep, Batch editor, Random team…).
- **Not in the Living Dex Autopilot**, which never touches ROM hack saves.
- Pokémon can be exported and imported as `.pk3` files on the GBA hacks.

## Unsupported hacks

Many hacks keep the official save format, and those open as their base game. Others (for example hacks built on pokeemerald-expansion) change the format without saying so. When PKForge sees species it cannot place in the base game, it warns you:

> **UNSUPPORTED ROM HACK** — This looks like a ROM hack. PKForge detected it but its engine is not built for this game: Pokémon, moves or items may show wrong and editing can damage the save. Continue at your own risk.

You can then **Browse read-only** (nothing can be written) or **Edit at my own risk**. The choice is remembered for that save. Layouts that would certainly be corrupted are always read-only.

Want your hack supported? See [For ROM hack developers](For-ROM-Hack-Developers).
