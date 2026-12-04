# Save data editors

In a save, press **Y (Save data)**:

<p align="center"><img src="images/save-data-menu.png" alt="Save data" width="720" /></p>

Every change made here goes through the same safety path as everything else: a restore point first, then the write. What the open game does not have is not shown, so this menu changes from one game to the next.

## Trainer

### Trainer card

<p align="center"><img src="images/trainer-card.png" alt="Trainer card" width="720" /></p>

Name, trainer, ID, secret ID, money, play time, badges, and what the game has on top (Battle Points, Game Corner coins, League Points…). Read-only in [Hardcore mode](Legality#hardcore-mode).

### Pokédex

<p align="center"><img src="images/pokedex-editor.png" alt="Pokédex editor" width="720" /></p>

**A** cycles a species between unseen, seen and caught. **L / R** changes generation, **Y** filters, and **X** has the actions for many at once. **How to get this one** says where a species can be caught. Changes are written when you leave with **B (Done)**.

### Others

| Tile | Games | What it does |
|---|---|---|
| **Hall of Fame** | Gen 1, 3, 6, 7 | See, add or remove Champion teams. |
| **Records** | Depends on the game | The game's own counters. Read-only. |
| **Fashion** | X / Y, Sword / Shield | Unlocks every outfit the save can legally own. |
| **Training** | Gen 6 | Super Training: bags, regimens and best times. |
| **Plaza** | Gen 7 | Festival Plaza: coins, rank, rewards and facilities. |
| **Compass** | Pokémon Compass | Exp share, level cap and more. |

## Items

### Bag

<p align="center"><img src="images/bag.png" alt="Bag" width="720" /></p>

**Left / Right** changes pouch, **Y** adds an item and **A** opens the item under the cursor: its count, **Fill to the max**, **Remove**, or **To the Item Bank** to take it to another game (see [Item Bank](Item-Bank)). The game's own limits apply.

**X (Presets)** saves the bag as a preset you can apply to another save of the same generation. PKForge also has ready-made ones.

### Others

| Tile | Games | What it does |
|---|---|---|
| **Poké Beans** | Gen 7 | For Poké Pelago. |
| **Poffins** | Diamond / Pearl / Platinum, Brilliant Diamond / Shining Pearl | Flavors and smoothness; fill or empty the case. |
| **Pokéblocks** | Ruby / Sapphire / Emerald, Omega Ruby / Alpha Sapphire | Each kind with its count; fill or empty the case. |
| **Underground** | Diamond / Pearl / Platinum | Goods, traps, treasures, spheres and records. |
| **Underground** (Grand) | Brilliant Diamond / Shining Pearl | Spheres, statues and more. |

## World

### Encounters

<p align="center"><img src="images/world-events.png" alt="World and events of HeartGold" width="720" /></p>

| Editor | Games | What it does |
|---|---|---|
| **Clock repair** | Ruby, Sapphire, Emerald | Fixes the dead battery problem, so berries and time events work again. |
| **Roaming legendaries** | Gen 3, Gen 4, Black / White, X / Y | Species, IVs, PID and shininess of the ones roaming now. |
| **Re-arm one-time encounters** | Gen 1, Crystal (GS Ball) | Brings back a legendary or a gift you already used. |
| **Entralink & Dream World** | Black, White, Black 2, White 2 | Entree Forest, Pass Powers, Black City and White Forest, Funfest missions. |
| **Apricorn Box** | HeartGold, SoulSilver | Apricorns for Kurt's balls. |

### Others

| Tile | Games | What it does |
|---|---|---|
| **Honey** | Diamond / Pearl / Platinum | What is in each tree, and the four Munchlax trees of your trainer. |
| **Pokéwalker** | HeartGold / SoulSilver | Steps, watts, courses and the Pokémon on a stroll. To walk for real, see [Pokéwalker](Pokewalker). |
| **Pal Park** | Gen 4 | The six Pokémon from a GBA game, and the once-a-day lock. |
| **Raids** | Sword / Shield, Scarlet / Violet | Max Raid dens and Tera raids: activate, clear, catch 7-stars again. |
| **Cells** | Gen 7 | Zygarde Cells: collect them all or put them back. |
| **Flags** | All, except Colosseum and XD | Story and event switches, with their labels. |
| **Gift gallery** | Gen 4 to 9 | Receive a Mystery Gift. See [Mystery Gift & events](Mystery-Gift-and-Events). |
| **Stored gifts** | Gen 4 to 7, Let's Go | The gifts in the save: add one from the gallery or a file, delete one, or receive it again. |
| **Tickets** | See [Tickets](Mystery-Gift-and-Events#tickets) | Eon Ticket, Old Sea Map, Member Card and the like. |
| **e-Reader** | Ruby / Sapphire / Emerald, FireRed / LeafGreen | Its berry and its Battle trainer. |

<p align="center"><img src="images/palpark.png" alt="Pal Park" width="720" /></p>

> [!WARNING]
> Turning story flags on or off can block your adventure. Change one thing at a time, and check in game.

<p align="center"><img src="images/event-flags.png" alt="Story flags" width="720" /></p>

## File

- **Restore**: the restore points. See [Restore points & safety](Restore-Points-and-Safety).
- **Export**: shares a copy of the save file.
- **Close**: back to Home.

## Advanced

- **Bytes**: a hex editor over the whole save, ROM hacks included. It is written when you close it. For experts only.
- **Blocks**: Sword / Shield, Legends: Arceus and Scarlet / Violet store most of their data as blocks. Changes the simple ones, like on/off switches.
