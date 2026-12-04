# Contributing

PKForge is a GPLv3 .NET MAUI Android app. Contributions are welcome: code, data for ROM hacks, bug reports with logs.

## Get the code

```bash
git clone --recurse-submodules https://github.com/sofianeelhor/PKForge.git
```

Two submodules come with it:

| Path | What |
|---|---|
| `external/PKHeX` | PKForge's fork of PKHeX.Core, [sofianeelhor/PKForge-PKHeX](https://github.com/sofianeelhor/PKForge-PKHeX). It only carries what PKHeX cannot: save formats and data for games PKHeX does not know (Luminescent Platinum, Compass), one `pkforge/*` branch per change. |
| `external/PKHeX-Plugins` | The Auto Legality Mod sources, built directly into the app by `src/PKForge.AutoMod` against the pinned PKHeX.Core so the two can never drift. |

## Build and test

Requirements: the .NET 10 SDK with the MAUI Android workload, and the Android SDK.

```bash
dotnet test tests/PKForge.Engine.Tests
dotnet test tests/PKForge.Domain.Tests
dotnet build src/PKForge.App/PKForge.App.csproj -f net10.0-android
dotnet publish src/PKForge.App/PKForge.App.csproj -f net10.0-android -c Release -o dist/
```

- Warnings are errors everywhere. A raw `&` or `<` in a `///` comment breaks the build.
- Debug builds use Fast Deployment and do not run from a plain `adb install`; use a Release build for on-device testing.
- The interface components can be previewed off-device: `dotnet run --project tools/ChromePreview` renders every component to PNG.
- Tests that need real saves read them from `.local-testdata/` and are skipped when the file is absent. Save files are never committed.

## Architecture

<p align="center"><img src="images/diagram-architecture.png" alt="Project architecture" width="920" /></p>

| Project | Role |
|---|---|
| `PKForge.App` | The MAUI Android app: pages, view models, services, controller routing, the second screen. Never touches PKHeX directly. |
| `PKForge.Chrome` | The DS / PKSM-style drawing kit the UI is built from. |
| `PKForge.Engine` | PKHeX adapters and format detection. `SaveEngine` opens bytes into an `ISaveEngineSession`; ROM hack sessions live here too. |
| `PKForge.Infrastructure` | Android folder access, per-emulator save discovery, the Bank store, restore points, the safe writer. |
| `PKForge.Domain` | Interfaces and records shared by all projects. No PKHeX. |
| `PKForge.AutoMod` | Builds the Auto Legality Mod against the pinned PKHeX.Core. |
| `tools/` | Generators and previews: data tables, sprite packs, event archives, dex facts. |

## Rules the codebase keeps

1. **Data safety comes first.** Every write is validated, then backed up with a restore point, then written, bulk operations included. An invalid candidate means no backup and no write, and tests cover it.
2. **Offline first.** Assets are bundled or cached; the app works without a network.
3. **Layering.** The App uses the Engine and Infrastructure, which both build on Domain. Game-specific behaviour lives in the Engine, not in the fork.
4. **No secrets in the app.** API keys such as the SteamGridDB key are gitignored and must never end up in an APK.
5. **Evidence.** Save-format work cites its source (engine source, a real save used for validation, a pinned commit), and data tables record where they come from.

## Pull requests

- Branch from `main`.
- Open an issue before a big change, so we agree on it before you write it.
- Keep one change per pull request, with tests for engine changes. Small ones are read first.
- Commit subjects use a short prefix: `feat:`, `fix:`, `docs:`, `release:`.
- Describe how you verified the change: tests run, device tested, saves used.

## Reporting bugs

[Open an issue](https://github.com/sofianeelhor/PKForge/issues/new/choose) and pick the form that fits: a bug, a save that is not found, a ROM hack, or an idea. For a bug, attach the zip from **Settings > Help and about > Share logs** and say exactly what you did. The more detailed a report is, the faster it gets fixed.
