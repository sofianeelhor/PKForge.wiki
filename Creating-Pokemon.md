# Creating Pokémon

Press **+** on an empty slot:

<p align="center"><img src="images/add-sheet.png" alt="Add a Pokémon" width="720" /></p>

| Option | What it does |
|---|---|
| **Create a Pokémon** | The generate wizard (below). |
| **Paste a Showdown set** | Paste a set from Pokémon Showdown; PKForge builds a legal Pokémon from it. |
| **Import .pk file** | Import a Pokémon file (`.pk3`, `.pk8`, `.pb8`… any format PKHeX reads). |
| **From event database** | Pick a Mystery Gift from the offline database. See [Mystery Gift & events](Mystery-Gift-and-Events). |

## The generate wizard

**Step 1: who.** Pick the species. Search, filter by type and generation (**L / R**), and see the Pokédex entry on the second screen.

<p align="center"><img src="images/dual-generate-species.png" alt="Choosing the species" width="920" /></p>

**Step 2: how.** Everything is optional. Leave a field on *auto* and the legalizer chooses a value that keeps the Pokémon legal.

<p align="center"><img src="images/dual-generate-step2.png" alt="Step 2" width="920" /></p>
<p align="center"><img src="images/generate-options.png" alt="Level, nature, ability, ball and moves" width="720" /></p>

**Generate.** PKForge runs the Auto Legality Mod on the device (no internet needed) and places the result in the slot, owned by you:

<p align="center"><img src="images/dual-generate-result.png" alt="The generated Pokémon, legal" width="920" /></p>

> [!TIP]
> By default a generated Pokémon is owned by the open save's trainer. **Settings → Misc → Generated Pokémon obey trainer: OFF** lets Auto Legality use its own trainer data instead.

## More ways to fill boxes

From **X (Storage tools)**:

- **Import Showdown team**: paste a whole team; each set is previewed with its legality before you place it.
- **Generate Living Dex**: one of every species into empty slots.
- **Egg factory**: one egg of every species, or eggs of a species you pick.

<p align="center"><img src="images/egg-factory.png" alt="Egg factory" width="720" /></p>
