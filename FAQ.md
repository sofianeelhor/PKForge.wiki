# FAQ

**Is PKForge free?**
Yes. It is open source under the GPLv3 license.

**Is PKForge a better PKSM?**
No, and it does not try to be. PKSM runs on the 3DS; PKForge runs on Android. They solve the same kind of problem on different platforms. PKSM's codebase is excellent, and PKForge started as the PKSM I wished I had on my AYN Thor. Starting from scratch on Android simply left room for a few extra features that the 3DS makes harder. Its look is a tribute to PKSM, and PKSM's interface graphics are reused under PKSM's license with thanks (see [Credits](Credits)).

**Why not just use PKHeX?**
PKHeX is a desktop program. Getting it to run properly on an Android handheld is painful, and that pain is why PKForge exists: a touch- and gamepad-first app that reads your emulator folders directly. If you edit your saves on a PC, PKHeX is the right tool.

**So PKForge is "just a PKHeX fork"?**
PKForge uses PKHeX.Core, the engine inside PKHeX, and keeps a small fork of it for save formats PKHeX does not cover (Luminescent Platinum, Compass). Everything else (the app, the Bank, emulator linking, the ROM hack engines) is PKForge's own code. None of it would exist without PKHeX: we are deeply grateful to Kaphotics and to everyone who has contributed to PKHeX over the years.

**Can you add my favourite ROM hack?**
Ask with the [ROM hack form](https://github.com/sofianeelhor/PKForge/issues/new/choose): one hack per issue, with its version and a zipped save. Supporting a hack takes real work for each one (its save format, its data, tests with real saves), so not every hack can be covered. Priority goes to popular, actively played hacks, especially when their developers can share the details listed in [For ROM hack developers](For-ROM-Hack-Developers). A small FireRed edit that three people play is unlikely to make the cut, and hacks with mostly made-up Pokémon are not planned.

**Is PKForge on iPhone, PC or the 3DS?**
No, Android only.

**Do I need root?**
No. PKForge only reads folders you grant it through Android's own folder picker.

**Does it need internet?**
No. Editing, legalizing, the event database and the Bank all work offline. Only these use the network: update checks, the sprite packs, pictures of Pokémon you have not downloaded yet, the Community boxes, the Poképark's sprites, cries, item pictures and descriptions, and the Poképark's real weather if you turn it on.

**Can it damage my save?**
Every write goes through validation and is preceded by a restore point, and risky saves open read-only. Follow the one rule (save in game and close the emulator before editing, never load an old save state after) and keep your own copies of important saves. See [Restore points & safety](Restore-Points-and-Safety).

**Are generated Pokémon legal?**
Generated Pokémon come from PKHeX's Auto Legality Mod and are checked by PKHeX's legality checker on the device. The verdict is shown on every Pokémon. [HaX mode](Legality#hax-mode) is the exception: it lets you make anything.

**Can I use PKForge with save states?**
No. PKForge edits the in-game (battery) save. Save states are never read or written, and loading one made before an edit brings the old save back.

**Can I move Pokémon from Gen 3 to Gen 9? And back?**
Yes, both ways, with a preview of every change first. See [Moving Pokémon between games](Transfers).

**Where is my Bank stored? Can I back it up?**
In PKForge's private storage. Uninstalling PKForge deletes it, so keep a copy: export all your data, or let PKForge sync it to a folder. See [Backups & new device](Backups-and-New-Device).

**Does it work on phones, or only handhelds?**
Any 64-bit ARM Android device, in landscape, by touch or with a gamepad. On dual-screen handhelds, PKForge also uses the second screen.

**My emulator is not listed.**
It probably still works: see [Other emulators](Other-Emulators).

**My ROM hack is not supported.**
If it keeps the official save format, it opens as its base game. Otherwise PKForge warns you and opens it read-only. See [ROM hacks](ROM-Hacks).

**Can I back up my saves automatically, or to the cloud?**
PKForge takes a restore point before each write, and its [PKForge folder](Backups-and-New-Device#the-pkforge-folder) keeps your Bank and your pinned restore points where you want. For the cloud, point a sync app (Google Drive, OneDrive, Syncthing, FolderSync…) at that folder and at your emulator's save folder.

**How do I report a bug?**
[Open a bug report](https://github.com/sofianeelhor/PKForge/issues/new/choose) with the zip from **Settings > Help and about > Share logs** and exactly what you did. The more detailed it is, the faster it gets fixed. There is also [Discord](https://discord.gg/bMtzZmTDfu).
