# Save data editors

In a save, press **Y (Save data)**:

<p align="center"><img src="images/save-data-menu.png" alt="Save data menu" width="720" /></p>

Every change made here goes through the same safety path as everything else: a restore point first, then the write. Entries that do not apply to the open game are hidden.

## Trainer card

<p align="center"><img src="images/trainer-card.png" alt="Trainer card" width="720" /></p>

Name, TID, SID, money and gender. Read-only in [Hardcore mode](Legality#hardcore-mode).

## Bag & items

<p align="center"><img src="images/bag.png" alt="Bag" width="720" /></p>

Every pouch (**L / R** or the arrows switch pouch). **Left / Right** adjust a quantity, **A** types an exact count, **+ Add item** adds one. The game's own limits apply.

**Item presets** save the current bag as a preset and apply it to other saves of the same generation later: *Save current bag as preset*, then *My item presets* to apply, update, rename or delete. PKForge also includes ready-made presets.

In Sun / Moon / Ultra Sun / Ultra Moon the bag entry also opens **Poké Beans** (Poké Pelago). In Brilliant Diamond / Shining Pearl, **Grand Underground** edits the underground items.

## Pokédex

<p align="center"><img src="images/pokedex-editor.png" alt="Pokédex editor" width="720" /></p>

The Pokédex laid out like a PC box. **A** cycles a species between unseen, seen and caught, **Y** selects all the gaps, **L / R** turn pages, search at the top. Changes are staged and written when you leave with **B (Done)**.

## Trainer records · Fashion

**Trainer records** shows the game's record counters (read-only). **Fashion** unlocks the legal wardrobe; it is available for Sword and Shield.

## Byte manipulation

A hex editor over the whole save: 16 bytes per row with ASCII, **L / R** pages, **Y** jumps to an offset. Changed bytes are highlighted until written. It works on every save, ROM hacks included. For experts only.

## Event flags

<p align="center"><img src="images/event-flags.png" alt="Event flags" width="720" /></p>

Story and event flags with their labels, grouped in sections (**L / R**), searchable by label or number, with *Unlabeled* and *Changed* filters. Available for Gen 1, Gen 2, Gen 3–7, Let's Go and Brilliant Diamond / Shining Pearl.

## Wonder cards

<p align="center"><img src="images/wonder-cards-menu.png" alt="Wonder cards" width="720" /></p>

- **Event gallery**: browse and inject Mystery Gifts. See [Mystery Gift & events](Mystery-Gift-and-Events).
- **In-save inbox**: the gifts already in the save (read-only).
- **Key item events**: tickets and event items (below).
- **Save blocks**: Sword / Shield, Legends: Arceus and Scarlet / Violet store settings as blocks; flip on/off blocks and edit single values.

## World & events

<p align="center"><img src="images/world-events.png" alt="World & events" width="720" /></p>

Game-specific world editors. Only the ones for the open game appear.

| Editor | Games | What it does |
|---|---|---|
| **Clock repair** | Ruby, Sapphire, Emerald | Fixes the dead-battery clock problem so berries and time events work again. |
| **Roaming legendaries** | Gen 3 to X / Y | Where the roamer is, legal rerolls, shiny by seed search. |
| **Re-arm one-time encounters** | Gen 1, Crystal (GS Ball) | Bring back a static legendary or gift you already used. |
| **Entralink & Dream World** | Black, White, Black 2, White 2 | Entree Forest, Pass Powers, Funfest missions (B2W2). |
| **Apricorn Box · Pokéwalker** | HeartGold, SoulSilver | Fill or empty the Apricorn Box; set Pokéwalker steps and watts, lock or unlock courses (with what each course gives). |
| **Honey trees** | Diamond, Pearl, Platinum | Slather trees and choose their encounter. Shows the four trees where Munchlax can appear for your trainer ID. |
| **Key item events** | Ruby, Sapphire, Emerald, FireRed, LeafGreen, Diamond, Pearl, Platinum, HeartGold, SoulSilver, Black, White, Omega Ruby, Alpha Sapphire, Crystal | Eon / Aurora / Mystic Tickets, Old Sea Map, Member Card, Oak's Letter, Azure Flute, Secret Key, Enigma Stone, Liberty Pass, GS Ball. |

## Export modified save · Restore points · Close save

- **Export modified save** shares a copy of the save file.
- **Restore points** lists the backups. See [Restore points & safety](Restore-Points-and-Safety).
- **Close save** returns to Home.
