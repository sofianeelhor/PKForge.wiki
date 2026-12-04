# Moving Pokémon between games

PKForge moves Pokémon between any two supported games, **Gen 1 to Gen 9, in either direction**, [ROM hacks](ROM-Hacks#moving-pokémon-in-and-out) included, through the Bank or directly from a save (**+ > Send to another game…** / **Copy to another game…**).

<p align="center"><img src="images/send-to-game.png" alt="Choose the destination" width="720" /></p>

From the Bank, **+ > Send to game…** lists every save on your shelf; the one currently open is marked *connected*:

<p align="center"><img src="images/bank-send-pick.png" alt="Pick the destination game from the Bank" width="720" /></p>

## The preview

Nothing is written until you confirm. PKForge converts the Pokémon in memory first and shows what changes and whether the result is legal. When everything is fine, the preview is short:

<p align="center"><img src="images/transfer-ok.png" alt="A legal transfer" width="720" /></p>

When something has to change, it is listed:

<p align="center"><img src="images/dual-transfer-preview.png" alt="Transfer preview" width="920" /></p>

This example sends a Treecko from Black 2 *back* to Emerald, which no official route allows, so the preview explains each consequence: Emerald has no equivalent for its met location, Worry Seed did not exist yet and becomes Giga Drain, a new PID is generated because Gen 3 ties nature, gender and ability to it, and legality checkers will flag it even though the game loads it.

| Case | What you get |
|---|---|
| Forward transfer that official games allow | A clean, legal transfer. |
| Illegal result or a downgrade | Allowed, never silent: the warnings are listed and the button becomes **Send anyway**. |
| The species cannot exist in the target game | Refused, with the reason. |

The Pokémon lands in the first empty slot of the destination. When you send several, you can choose where they start. The destination save gets a restore point before the write, like every write. **Send** removes the Pokémon from where it came from only after the destination write succeeded.

## Pokémon History

An older game cannot hold everything a Pokémon has, like a Hidden Ability or ribbons. With **Settings > Editing and safety > Pokémon History** on (it is off by default), PKForge remembers what a Pokémon had before it left, and gives it back when it returns to a newer game. The levels, moves and EVs it gained in the meantime are kept. It works between games of Gen 3 and later.

## Tips

- Close the destination game's emulator before sending, like any edit.
- To move many at once, mark them, then **Move to another game…** in a save, or **X > Send to a game…** in the Bank.
- In [Hardcore mode](Legality#hardcore-mode) only moves are allowed, never copies.
