# FAQ

**Is PKForge free?**
Yes. It is open source under the GPLv3 license.

**Do I need root?**
No. PKForge only reads folders you grant it through Android's own folder picker.

**Does it need internet?**
No. Editing, legalizing, the event database and the Bank all work offline. Only update checks, the optional sprite pack and the Community boxes use the network.

**Can it damage my save?**
Every write goes through validation and is preceded by a restore point, and risky saves open read-only. Follow the one rule (save in game and close the emulator before editing, never load an old save state after) and keep your own copies of important saves. See [Restore points & safety](Restore-Points-and-Safety).

**Are generated Pokémon legal?**
Generated Pokémon come from PKHeX's Auto Legality Mod and are checked by PKHeX's legality checker on the device. The verdict is shown on every Pokémon. [HaX mode](Legality#hax-mode) is the exception: it lets you make anything.

**Can I use PKForge with save states?**
No. PKForge edits the in-game (battery) save. Save states are never read or written, and loading one made before an edit brings the old save back.

**Can I move Pokémon from Gen 3 to Gen 9? And back?**
Yes, both ways, with a preview of every change first. See [Moving Pokémon between games](Transfers).

**Where is my Bank stored? Can I back it up?**
In PKForge's private storage. Back it up with **Bank > Export > Folder of .pk files**. Uninstalling PKForge deletes the Bank.

**Does it work on phones, or only handhelds?**
Any 64-bit ARM Android device. Dual-screen handhelds get the companion screen as a bonus.

**My emulator is not listed.**
It probably still works: see [Other emulators](Other-Emulators).

**My ROM hack is not supported.**
It opens read-only with a warning unless it keeps the official save format. Hack developers can help us add it: see [For ROM hack developers](For-ROM-Hack-Developers).

**Can I back up my saves automatically, or to the cloud?**
Not yet. In the meantime, a sync app (Google Drive, OneDrive, Syncthing, FolderSync…) can keep your emulator's save folder backed up; PKForge works on the same folder.

**How do I report a bug?**
**Settings > Misc > Share logs**, then post the zip on [Discord](https://discord.gg/bMtzZmTDfu) with what you were doing.
