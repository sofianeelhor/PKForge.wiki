# Troubleshooting

## My save is not found

1. Check you linked the right folder: [Linking your emulator](Linking-Your-Emulator#no-saves-found).
2. Make sure the game has been **saved in game** at least once. A save state alone is not a save.
3. **Settings > Games and folders > Rescan games**.
4. Look in **Settings > Games and folders > Hidden saves**: copies found in a backup folder go there, not on the shelf.
5. **Settings > Games and folders > Scan report** lists every file PKForge looked at and why it was accepted or rejected.
6. Still nothing? Copy that report and [open a *save not found* issue](https://github.com/sofianeelhor/PKForge/issues/new/choose).

## My edits do not show up in the game

The usual causes:

| Cause | Fix |
|---|---|
| The emulator was open while you edited | Close it completely before editing; it rewrites the save from memory when it closes. |
| A save state was loaded | Boot the game normally and load the in-game save. In RetroArch, turn off *Auto Load State*. |
| You edited an exported copy | Import the edited file back into the emulator (Pizza Boy, Dolphin exports). |
| The wrong save was linked | Several copies of a save can exist; check the path on the cartridge (**B > Edit game**). |

## "Save could not open"

The file is not a save PKForge can read, or it is damaged. PKForge keeps your previous save open. A whole GameCube memory card gives specific instructions: see [Dolphin](Dolphin#memory-cards-raw-gcp).

## "Write refused … the original was not touched"

A safety check stopped the write (see [write safety](Restore-Points-and-Safety#what-happens-on-every-write)). Nothing was changed. The message says which check failed. A typical case is a ROM hack save opened read-only.

## Something went wrong after a write

Open the save, then **Y (Save data) > Restore** and restore the entry from before the change. See [Restoring](Restore-Points-and-Safety#restoring).

## Sprites look basic or are missing

**Settings > Look and feel > Sprite packs** (about 600 MB). It has to be downloaded from the app: a zip you get yourself does nothing. The same screen tells you when files are missing.

## PKForge feels slow

- **Settings > Look and feel > Animations**: try *Reduced* or *Off*. The screen is redrawn much less.
- In the Poképark, try the other value of **+ (Options) > Drawing**.

## My games are gone after changing device

Android does not let an app take its folder permissions with it. Link your emulators again: **Settings > Games and folders > Folders to link again** lists them.

## A widget cannot be added

Some launchers refuse it from an app. See [Widgets](Widgets#adding-one).

## Second screen problems

Turn it off with **Settings > Look and feel > Second screen: OFF**. If PKForge opens on the lower screen, it moves itself to the main one.

## Sending logs

When something breaks, logs let us see what happened:

1. **Settings > Help and about > Share logs**.
2. PKForge builds one zip (`pkforge-logs-<date>.zip`) with recent activity, the last crash reports, your device model and Android version, and the last scan report. It contains no save files, but the scan report inside lists your save file names and trainer names.
3. [Open a bug report](https://github.com/sofianeelhor/PKForge/issues/new/choose) with it, or send it on [Discord](https://discord.gg/bMtzZmTDfu). Say exactly what you did: the more detailed it is, the faster it gets fixed.
