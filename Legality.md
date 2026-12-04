# Legality

PKForge runs PKHeX's legality checker on every Pokémon, on the device.

## Reading the verdict

The summary and the inspector show **✓ Legal** or the problem. The **Legal** page of the summary lists every check. For an illegal Pokémon, **+ > Explain legality** opens a report with the failing checks first and a **Fix all safe** button.

The **Moves** page also tells you, move by move, whether it is legal and where it is learned.

## Fixing

| Where | Action |
|---|---|
| Editor panel | **Legalize**: finds the closest real, legal version of this Pokémon. |
| **+** on an illegal Pokémon | **Legalize this one**, **Legalize all illegal**. |
| Multi-select > Actions | **Legalize selection**, for everything that is marked. |
| **X > Legality check** | Checks the whole save, lists what is illegal and can repair it. |

*Suggest* buttons (moves, met data, ball, relearn moves) always show a **preview first** with the resulting verdict; you choose **Apply**.

Legalizing can change the PID, the nature or the IVs. A restore point is taken first.

ROM hacks have no legality data, except Pokémon Compass, so no verdict is shown for them (see [ROM hacks](ROM-Hacks)).

## HaX mode

**Settings > Editing and safety > HaX mode.** Off by default. With HaX on, pickers offer every option (any ability, any move, species beyond the game's range) instead of only legal ones. Pokémon edited this way show as illegal and may not be accepted by the game or by online services.

## Hardcore mode

**Settings > Editing and safety > Hardcore mode.** For challenge runs and RetroAchievements players. In Hardcore:

- **Allowed:** browsing, organising, moving Pokémon, sending them between games and to or from the Bank (as moves, not copies), restore points, exports.
- **Blocked:** editing, creating and duplicating Pokémon, injecting events, and changing the bag, the trainer, the Pokédex or the world. Those menu entries are hidden or read-only.
- The [Dex Autopilot](Living-Dex-Autopilot) is off too, because it evolves Pokémon on the way.
- The status line reads *Hardcore mode: editing is off*.
- Restoring a restore point warns you when it would bring back a Pokémon you have since moved away (duplication).

Hardcore wins over HaX when both are on.
