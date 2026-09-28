# Eden

**Platform:** Nintendo Switch · **Games:** Let's Go Pikachu / Eevee, Sword, Shield, Brilliant Diamond, Shining Pearl, Legends: Arceus, Scarlet, Violet · **Save files:** `main`, or `.bin` for Brilliant Diamond / Shining Pearl

<p align="center"><img src="images/guide-eden.png" alt="Link Eden" width="720" /></p>

## Steps

1. Save in game and close Eden.
2. In PKForge: **Y (Link) > Nintendo Switch > Eden > Choose folder**.
3. In the Android picker, open the side menu (**☰**). Eden adds its own entry there:

<p align="center">
<img src="images/picker-roots.png" alt="The picker side menu with emulator entries" width="440" />
<img src="images/picker-roots-2.png" alt="More entries" width="440" />
</p>

   Tap **Eden Nightly** (or *Eden*), and press **Use this folder** at the top level, where `nand` is visible. Picking `nand` or `nand/user` also works.

<p align="center"><img src="images/picker-eden-root.png" alt="Eden's folder in the picker" width="720" /></p>

PKForge looks under `nand/user/save` and recognises each game by its title ID folder:

| Game | Title ID |
|---|---|
| Let's Go Pikachu / Eevee | `010003F003A34000` / `0100187003A36000` |
| Sword / Shield | `0100ABF008968000` / `01008DB008C2C000` |
| Brilliant Diamond / Shining Pearl | `0100000011D90000` / `010018E011D92000` |
| Legends: Arceus | `01001F5010B28000` |
| Scarlet / Violet | `0100A3D008C5C000` / `01008F6008C5E000` |

ROM hacks built on these games, such as Luminescent Platinum (Brilliant Diamond) and Compass (Scarlet / Violet), are found the same way. See [ROM hacks](ROM-Hacks).

## Connecting

Like 3DS saves, Switch saves live in the emulator's emulated storage and are edited in place: PKForge asks you to confirm and backs up before every write.

## After editing

Start the game normally from Eden.
