# Backups & new device

Your game saves stay in your emulators' folders. Everything else (the Bank, the Item Bank, restore points, the Poképark, achievements, settings…) is in PKForge's private storage, and **Android deletes it if you uninstall the app**. There are two ways to keep a copy.

## Export all PKForge data

<p align="center"><img src="images/settings-safety-2.png" alt="Export and import in Editing and safety" width="720" /></p>

**Settings > Editing and safety > Export all PKForge data** makes one file, `pkforge-data-<date>.zip`, with:

- the Bank and the Item Bank;
- restore points;
- Poképark photos;
- item and Pokémon presets;
- the names and colors you gave your saves;
- received gifts, Pokémon History, the National Dex, achievements and the Pokéwalker;
- your own game art;
- your settings.

It does **not** contain your emulators' save files, your music files, or the permission to read your folders.

## Moving to another device

1. On the old device, **Export all PKForge data**, and copy the zip to the new one.
2. Copy your emulators' saves too.
3. On the new device, install PKForge, then **Settings > Editing and safety > Import PKForge data** and pick the zip.
4. Close and reopen PKForge.
5. Link your emulators again: Android does not let a permission move from one device to another. **Settings > Games and folders > Folders to link again** lists them.

An import adds to what is already there and skips exact duplicates, so it never empties your Bank. Your settings are replaced. A safety copy is made first.

## The PKForge folder

<p align="center"><img src="images/pkforge-folder.png" alt="Choosing the PKForge folder" width="720" /></p>

**Settings > Games and folders > PKForge folder** keeps a copy of your data in a folder you choose, synced both ways:

| Folder | What is inside |
|---|---|
| **Bank** | A folder per box, with your Pokémon as `.pk` files. Drop a `.pk` file in one to deposit it. |
| **Album** | Poképark photos |
| **Saves** | Your pinned restore points, as `.sav` files |
| **Items** | Your item presets |
| **Exports** | Where `.pk` exports and data archives go |

The rest of your data (Item Bank, achievements, Pokéwalker…) is kept there too.

- It syncs when PKForge starts, when you come back to it, a few seconds after a change, and with **Sync now**.
- The first sync deletes nothing.
- If the same Pokémon changed on both sides, the folder's version is kept next to it, marked *(conflict …)*.
- What was removed lately is kept for 30 days.
- **Stop syncing** keeps both copies.

Point a sync app (Syncthing, FolderSync, Google Drive…) at that folder to keep it on your PC or in the cloud.
