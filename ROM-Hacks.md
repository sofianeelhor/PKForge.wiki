# ROM hacks

PKForge supports these hacks with their own Pokémon, moves and items:

| Hack | Versions | Bag | Pokédex |
|---|---|---|---|
| **Pokémon Unbound** | 2.1.x | Yes | No |
| **Radical Red** | 4.1 | Yes | Yes |
| **GS Chronicles** | | Yes | Yes |
| **Soul Gold** | up to 1.2.x | Yes | Yes |
| **Recharged Yellow** | 1.9, 1.9.7 | Yes | Yes |
| **Elite Redux** | one version, the others are read-only | Yes | No |
| **Origin HeartGold** | | Yes | No |
| **Quetzal** | Alpha 9 | No | No |
| **Emerald Exceeded** | | No | No |
| **Fire Red Extended** | 3.5.x | No | No |
| **Crystal Advance Redux** | | No | No |
| **Heart & Soul** | 2.0 | No | No |
| **Emerald Seaglass, Lazarus, Lucid, Emerald Enhanced, Perfect Emerald, Emerald Ex, Team Rocket Edition, Fire Emerald** | | No | No |
| **Black Pearl** | before 2.1 | No | No |
| **Other hacks on a standard pokeemerald-expansion** | | No | No |
| **Luminescent Platinum** | 1.x, 2.x | Yes | Yes |
| **Pokémon Compass** | | Yes | Yes |

Boxes, party and Pokémon editing work on all of them. *Bag* and *Pokédex* say whether PKForge can edit those too.

<p align="center"><img src="images/dual-unbound.png" alt="An Unbound save with the inspector" width="920" /></p>

The hack is recognized from the save itself, so link your emulator as usual. Luminescent Platinum and Compass run on the Switch: see [Eden](Eden).

## Moving Pokémon in and out

Pokémon from any supported hack can go to the [Bank](The-Bank) and back. They can also be [sent to official games](Transfers), and the other way around, when the Pokémon exists there. The preview shows what has to change first.

A Pokémon or a form that only exists in the hack can stay in the Bank, or go back to that hack.

## Differences from official games

- **No legality verdict**, except on Compass: legality data only exists for official games, so their Pokémon are neither marked legal nor illegal.
- **Fewer tools.** What the hack's save does not allow is not shown.
- **Not in the [Living Dex Autopilot](Living-Dex-Autopilot)**, which never touches ROM hack saves.

## Recognized, but not editable yet

PKForge knows these by name, but their save works in its own way:

- **Read-only:** R.O.W.E., and other versions of Heart & Soul.
- **Not opened yet:** Luminescent Platinum 3.0 (Re:Lumi), Black Pearl 2.1 and later.

## Unsupported hacks

Many hacks keep the official save format, and open as their base game. On GBA, when PKForge finds Pokémon, items or a save layout the base game cannot have, it warns you:

> **UNSUPPORTED ROM HACK** — This looks like a ROM hack PKForge doesn't support. Pokémon, moves or items may show wrong, and editing can damage the save.

You can then **Browse read-only** or **Edit at my own risk**. The choice is remembered for that save. Layouts that would certainly be corrupted are always read-only.

There is no such warning for hacks of other consoles: check your first edit in game, and restore the save if something is wrong.

## Asking for a hack

[Open a ROM hack request](https://github.com/sofianeelhor/PKForge/issues/new/choose), one hack per issue, with its **version** and a **zipped save**. The save is what helps the most: without one, a hack cannot be mapped.

Hacks with mostly made-up Pokémon (fakemon) are not planned.

You make a ROM hack? See [For ROM hack developers](For-ROM-Hack-Developers).
