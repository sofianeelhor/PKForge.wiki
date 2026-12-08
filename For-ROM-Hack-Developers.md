# For ROM hack developers

How support for a ROM hack is added to PKForge, and what we need from its developers.

## Two routes

| Your hack's save | Support goes in | Examples |
|---|---|---|
| keeps an official layout (same blocks, same Pokémon format) with new data | the PKForge fork of PKHeX ([sofianeelhor/PKForge-PKHeX](https://github.com/sofianeelhor/PKForge-PKHeX)): a save type, a personal table, item and form data | Luminescent Platinum (Brilliant Diamond), Compass (Scarlet / Violet) |
| uses a custom layout (CFRU, expansion engines, moved sections, new box storage) | a hack session in `PKForge.Engine` that reads and writes the save itself | Unbound, Radical Red, GS Chronicles, Elite Redux, Soul Gold, Quetzal, Seaglass and the other expansion hacks |

Two families share an engine, so a new hack from one of them is mostly a profile and its data tables:

- CFRU hacks: `CfruEngineSession`.
- pokeemerald-expansion hacks: `ExpansionEngineSession`. A hack that keeps the standard expansion save already opens, with the standard tables.

## What we need

The first six are required:

1. **Base game and engine**, with the engine version or commit (FireRed + CFRU, pokeemerald-expansion, pokefirered, Brilliant Diamond, Scarlet / Violet…). This picks the route above and tells whether an existing engine can be reused.
2. **A value only your hack writes**: a sector signature, a file size or a marker block. PKForge recognises games from the save bytes, never the file name, and hack saves hold no readable title. Unbound (`0x01121999`) and GS Chronicles (`0x66290096`) have their own sector signature, Luminescent Platinum is recognised by its size and header, and Radical Red has no signature, so it needs structural checks that take longer to get right.
3. **The save layout**: the sector or section map, and where these are: party count and party, trainer name and IDs, money, security key, Pokédex seen and caught, every box and the box count (boxes outside the usual PC storage too), bag pockets with their offsets and capacities. A box in a sector we don't know about stays invisible.
4. **The checksum scheme**: the algorithm, the window checked in each section, footer fields, and any region written outside the checked sections. Every write recomputes the checksums, and a wrong window corrupts the save: with the vanilla windows, GS Chronicles would have lost four sections.
5. **The Pokémon format**: party and box sizes, encryption (plaintext or the official XOR), substructure order, bit packing (species width, shiny rule…) and the per-Pokémon checksum. Each Pokémon is decoded, edited and written back byte for byte with it.
6. **ID tables with English names**: species (form slots included), moves, items and abilities, as stored in the save. Source files or a generator are best: GS Chronicles' tables come from a script pinned to one commit of the hack's source, so they can be rebuilt exactly. The names are what the app shows, and matching them to official species gives your Pokémon their sprites, stats and a correct `.pk3` export.

For complete support:

- How species map to Pokédex bits, and your custom dex slots.
- Base stats, types, gender ratio, abilities (1 / 2 / hidden) and growth rate, at least for species that are not in the official games. Without them, new species get neutral placeholder stats.
- The base PP of every move, new ones included.
- The bag pocket of each item.
- Form names, their index order for each species, and form counts.
- Sprites and icons for new species and forms, under a license that allows redistribution. Without them, PKForge shows the official sprites.
- Any change to the character table. GBA hacks use the Gen 3 table by default.
- Sample saves: a fresh save, a mid-game save, and a late save with every box full (extra boxes too), a full bag, a filled Pokédex and custom forms, for each version you want supported. They become tests: PKForge must read them, edit them and read them back unchanged. They stay on the maintainer's machine and are never published.
- Whether IDs or the layout change between your releases, and which versions exist. Luminescent Platinum 1.1 and 1.3 have different save sizes, and Radical Red's tables are pinned to 4.1.
- Permission to redistribute the data and art, the license, and the name you want credited. Only what we may redistribute goes in. Contributors are thanked in the release notes and in [Credits](Credits).

Encounter tables and learnsets are not needed: hack saves get no legality verdict.

## How to send it

- Open a [ROM hack request](https://github.com/sofianeelhor/PKForge/issues/new/choose) on GitHub, or ask on [Discord](https://discord.gg/bMtzZmTDfu).
- Link your source repository if it is public, or attach the tables.
- Send sample saves privately (Discord DM), never in a public issue.

## What happens next

<p align="center"><img src="images/diagram-hack-onboarding.png" alt="Layout, detection, tables, validation, release" width="920" /></p>

Until support ships, a save PKForge takes for a hack it can't edit opens read-only (see [ROM hacks](ROM-Hacks#unsupported-hacks)).

## Writing the code yourself

Pull requests follow the rules in [Contributing](Contributing#pull-requests).

A new CFRU hack follows the GS Chronicles pattern:

1. Add `src/PKForge.Engine/<Hack>/Data/*` as embedded resources.
2. Implement `ICfruGameData` (names, national ID bridges, dex numbering, PP, pockets, base stats).
3. Add a `CfruEngineSession` subclass with a `CfruGameProfile` (name, tag, data provider, extra sector boxes, detection).
4. Add the detector in `SaveParser` and route it in `SaveEngine`.
5. Add the generation branch in `LegalizerService`, the game art, and tests with the sample saves.

A hack on an official layout is a change in the PKHeX fork instead (save type, detection in `SaveUtil`, personal table, item and form data), on its own `pkforge/*` branch, followed by a submodule bump in PKForge.

The build and test setup is in [Contributing](Contributing).
