<h1 align="center">Houdini Engine - Procedural DCC Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-06b6d4?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Houdini Engine - Houdini Digital Assets, procedural plugin, geometry cooking, asset instancing, batch cooking</i></p>

<p align="center"><img src="./assets/cover.png" alt="Houdini Engine on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Install Wizard for Windows</h2>

<p align="center">
  <a href="https://rainsouthred08.github.io/houdini-engine/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a built-in cook log viewer under Window > Houdini Engine > Cook Monitor showing per-asset cook times and warning counts.
* Fixed parameter edits reverting to defaults after an undo in the Maya plugin when an HDA was instanced more than once.
* Improved headless batch cooking (hbatch) throughput by roughly 18 percent on scenes with many small instanced assets.
* Removed the legacy .hepref settings file; plugin preferences now live in the shared houdini_engine.json profile.
* Updated the bundled HAPI runtime to 20.5.410, which resolves geometry attribute loss on .bgeo.sc round-trips.

## Recent releases
​
| Version | Date | Highlights |
|---|---|---|
| 2026.2 | 2026-02-11 | Cook Monitor panel, undo fix, hbatch throughput |
| 2026.1 | 2026-01-14 | Shared JSON preferences, HAPI 20.5.410, warning badges |
| 2025.4.2 | 2025-11-19 | Instancer memory fix, 3ds Max undo stack, obj export |
| 2025.4.1 | 2025-10-08 | Null pointer crash fix, curve asset cooking, UI labels |
| 2025.4 | 2025-09-23 | Parameter presets, batch log export, faster startup |

## Core features

* Cook Houdini Digital Assets inside Maya, 3ds Max, Unreal, and Unity on Windows.
* Edit HDA parameters directly in the host application without launching Houdini.
* Instance imported assets with per-instance overrides for parameters and transforms.
* Run headless batch cooking through hbatch and hython for asset validation and geometry export.
* Transfer geometry as .bgeo.sc, .obj, or .fbx with per-asset attribute mapping.
* Reload an updated .hda file and re-cook without restarting the host application.
* Write cook warnings and errors to the host log through HAPI message callbacks.

## Migration from previous versions

Version 2026.2 drops the legacy .hepref per-user settings file in favour of the shared houdini_engine.json profile stored under %APPDATA%\HoudiniEngine. Existing per-asset parameter presets from 2025.4 are read once and converted on first launch, and the old 32-bit plugin binary is no longer installed. Asset paths pointing at pre-2025 .hda files remain supported, but instanced assets that used the removed legacy instancer node must be re-cooked from the current version of the asset.

Back up %APPDATA%\HoudiniEngine before upgrading, then run the 2026.2 installer over the existing installation. On first launch, use Settings > Houdini Engine > Import Legacy Preferences to convert an old .hepref file, verify the resulting houdini_engine.json, and re-cook any open assets to confirm parameter values survived the conversion.

## FAQ

### Does upgrading require reinstalling the host DCC application?

No. The installer updates the HAPI runtime and plugin binaries in place; Maya, 3ds Max, Unreal, and Unity only need a restart to pick up the new plugin build.

### Can the same HDA project be shared between a headless batch run and an interactive session?

Yes. hbatch, hython, and interactive host sessions all load the same .hda assets and JSON profile, so cooks and parameter values match across runs.

### Why does an instanced asset show a warning badge after a cook?

A badge means the HDA emitted a cook warning through HAPI. Open Window > Houdini Engine > Cook Monitor and select the asset to read the message text and the node that produced it.

### Where are plugin logs written when a cook fails in Maya or 3ds Max?
​
Cook messages go to the host application log, and a copy is written to %LOCALAPPDATA%\HoudiniEngine\logs\cook.log when verbose logging is enabled in the JSON profile.

## Notes

Houdini and Houdini Engine are trademarks of SideFX Software. This page describes the Windows plugin and is not an official SideFX publication. HDA assets and host application licences remain subject to their respective owners' terms.

<!-- m:0be275c4a5 -->

