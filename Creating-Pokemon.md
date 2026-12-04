# Creating Pokémon

Press **A** or **+** on an empty slot:

<p align="center"><img src="images/add-sheet.png" alt="Add a Pokémon" width="720" /></p>

| Option | What it does |
|---|---|
| **Create a Pokémon** | The generate wizard (below). |
| **Paste a Showdown set** | Paste a set from Pokémon Showdown; PKForge builds a legal Pokémon from it. |
| **Import .pk file** | Import a Pokémon file (`.pk3`, `.pk8`, `.pb8`… any format PKHeX reads). |
| **From event database** | Pick a Mystery Gift from the offline database. See [Mystery Gift & events](Mystery-Gift-and-Events). |

## The generate wizard

**Step 1: who.** Pick the species. Search, jump to a generation with **L / R**, filter by type with **X** and by category, power or theme with **+**. The Pokédex entry is on the second screen.

<p align="center"><img src="images/dual-generate-species.png" alt="Choosing the species" width="920" /></p>

**Step 2: how.** Level, shiny, nature, ability, ball, IVs, ribbons and the four moves. Everything is optional: *auto* picks what is legal.

<p align="center">
<img src="images/generate-step2.png" alt="Everything on auto" width="440" />
<img src="images/generate-options.png" alt="A shiny Jolly Infernape at level 65" width="440" />
</p>

**Generate.** PKForge runs the Auto Legality Mod on the device (no internet needed) and places the result in the slot, owned by you:

<p align="center"><img src="images/dual-generate-result.png" alt="The generated Pokémon, legal" width="920" /></p>

> [!TIP]
> Three choices in **Settings > Editing and safety** apply to every Pokémon you create: **Generated Pokémon obey trainer** (owned by the open save's trainer, or by Auto Legality's own), **Generated Pokémon get ribbons**, and **Generated IVs** (perfect, random, or the legal minimum).

## More ways to fill boxes

From **X (Storage tools)**:

- **Import Showdown team**: paste a whole team; each set is previewed with its legality before you place it.
- **Random team**: random Pokémon in the party or in empty slots. You choose how many, their levels, and whether duplicates are allowed.
- **Egg factory**: one egg of every evolution line, or eggs of a species you pick.
- **Generate Living Dex**: one legal Pokémon of each species. It **replaces everything in your boxes**, so use it on a save you made for that.

<p align="center"><img src="images/egg-factory.png" alt="Egg factory" width="720" /></p>

To build a living dex from the Pokémon you already have, use the [Dex Autopilot](Living-Dex-Autopilot) instead.
