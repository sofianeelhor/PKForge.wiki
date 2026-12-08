# Contributing

PKForge is a GPLv3 .NET MAUI app for Android. Code, ROM hack data and bug reports are welcome.

## Get the code

```bash
git clone --recurse-submodules https://github.com/sofianeelhor/PKForge.git
```

Two submodules come with it:

| Path | What |
|---|---|
| `external/PKHeX` | PKForge's fork of PKHeX.Core, [sofianeelhor/PKForge-PKHeX](https://github.com/sofianeelhor/PKForge-PKHeX). It only adds what PKHeX does not have: save formats and data for games PKHeX does not know (Luminescent Platinum, Compass), one `pkforge/*` branch per change. |
| `external/PKHeX-Plugins` | The Auto Legality Mod sources. `src/PKForge.AutoMod` builds them into the app against the pinned PKHeX.Core, so the two always match. |

## Build and test

You need the .NET 10 SDK with the MAUI Android workload, and the Android SDK.

```bash
dotnet test tests/PKForge.Engine.Tests
dotnet test tests/PKForge.Domain.Tests
dotnet build src/PKForge.App/PKForge.App.csproj -f net10.0-android
dotnet publish src/PKForge.App/PKForge.App.csproj -f net10.0-android -c Release -o dist/
```

- Warnings are errors. A raw `&` or `<` in a `///` comment breaks the build.
- Debug builds use Fast Deployment and do not run from a plain `adb install`. Test on a device with a Release build.
- `dotnet run --project tools/ChromePreview` renders every interface component to PNG, without a device.
- Tests that need real saves read them from `.local-testdata/` and are skipped when the file is missing. Save files are never committed.

## Architecture

<p align="center"><img src="images/diagram-architecture.png" alt="Project architecture" width="920" /></p>

| Project | Role |
|---|---|
| `PKForge.App` | The MAUI Android app: pages, view models, services, controller routing, the second screen. It never calls PKHeX directly. |
| `PKForge.Chrome` | The drawing kit the interface is built from. |
| `PKForge.Engine` | PKHeX adapters and format detection. `SaveEngine` opens bytes into an `ISaveEngineSession`. The ROM hack sessions are here too. |
| `PKForge.Infrastructure` | Android folder access, save discovery for each emulator, the Bank, restore points, the safe writer. |
| `PKForge.Domain` | Interfaces and records shared by every project. No PKHeX. |
| `PKForge.AutoMod` | Builds the Auto Legality Mod against the pinned PKHeX.Core. |
| `tools/` | Generators and previews: data tables, sprite packs, event archives, dex facts. |

## Rules of the codebase

1. Saves come first. Every write is validated, then a restore point is made, then the save is written, bulk operations included. An invalid result means no restore point and no write, and tests cover it.
2. The app works offline. Assets are bundled or cached.
3. The App uses the Engine and Infrastructure, which both build on Domain. Game-specific code goes in the Engine, not in the fork.
4. No secrets in the app. API keys such as the SteamGridDB key are gitignored and never go into an APK.
5. Save-format work says where it comes from: engine source, a real save used to check it, a pinned commit. Data tables record their source too.

## Pull requests

- Branch from `main` and keep one change per pull request. Small ones get read first.
- Open an issue before a big change, so we agree on it before you write it.
- Engine changes come with tests.
- Say how you checked the change: tests run, device, saves used.
- Commit subjects start with `feat:`, `fix:`, `docs:` or `release:`.

These are closed without review:

- pull requests that list Claude or another AI agent as an author or co-author (a `Co-Authored-By` trailer, a "Generated with" line);
- pull requests that no human read and tested before opening them;
- untested or low-effort pull requests (slop), whatever wrote them.

There is no rule against using AI tools. You are expected to understand every line you send, to have tested it, and to follow the rules on this page.

## Reporting bugs

[Open an issue](https://github.com/sofianeelhor/PKForge/issues/new/choose) and pick the form that fits: a bug, a save that is not found, a ROM hack, or an idea. For a bug, attach the zip from **Settings > Help and about > Share logs** and say exactly what you did.
