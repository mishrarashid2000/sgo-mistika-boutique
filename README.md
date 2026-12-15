<h1 align="center">Sgo Mistika Boutique - Color Grading and Finishing for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-e11d48?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Sgo Mistika Boutique - color grading suite, HDR mastering, timeline conform, node compositing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Sgo Mistika Boutique on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Launch the Installer</h2>

<p align="center">
  <a href="https://mishrarashid2000.github.io/sgo-mistika-boutique/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-clip HDR metadata overrides in the Render > Mastering dialog, including MaxCLL and MaxFALL fields for P3D65 and Rec.2020 output.
* Fixed a conform mismatch when relinking AAF files that reference spanned MXF media across multiple reels.
* Improved timeline scrub response on 4K DPX sequences by caching decoded frames in the playhead window.
* Removed the legacy LUT browser path, so LUTs now load exclusively from the Color > LUT Library panel.
* Updated the bundled OpenEXR library to 3.2.4, which resolves read errors on half-float files saved by third-party DCC tools.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | HDR metadata overrides, AAF relink fix, EXR library update |
| 2026.2 | 2026-01-22 | Node graph undo history, conform report export, GPU memory tuning |
| 2026.1 | 2025-12-09 | Timeline conform rewrite, ACES 1.3 config, HDR scope overlay |
| 2025.4.2 | 2025-11-14 | Crash fix on DPX export, LUT import path repair |
| 2025.4.1 | 2025-10-28 | Rec.2100 PQ output, grade match tool, cache cleanup |

## Core features

* Build grades with a node graph that supports branching, parallel mixers, and per-node keyframe animation.
* Master HDR deliverables in PQ and HLG, with configurable peak luminance and metadata pass-through.
* Conform editorial timelines from AAF, EDL, and XML, with automatic relink against source media folders.
* Work in ACES, Rec.709, Rec.2020, and DCI-P3 color spaces with per-project color management settings.
* Monitor signal levels with scopes for waveform, vectorscope, histogram, and HDR luminance overlay.
* Render to DPX, EXR, ProRes, and DNxHR with per-format bit depth and chroma sampling controls.
* Track and stabilize shots with point tracking that feeds directly into node transforms.

## Migration from previous versions

Version 2026.x changes how project color settings are stored. Color management configuration moved from the project file into a separate `colormanagement.json` alongside the project, and the legacy LUT browser path is no longer read. Projects saved in 2025.4 or earlier open in read-only mode until you confirm a conversion, and grade match data from the old Match panel is not carried forward.

Before upgrading, export your existing grades as stills or LUTs and copy your LUT folder out of the old application data directory. After installing, open the Project Settings dialog and use Import Color Config to load `colormanagement.json` from a backup, then re-point the LUT Library to your copied folder. Keep the previous 2025.4 install until your active projects have been converted and verified.

## FAQ

### Can I open a 2025.4 project directly in 2026.x?

Yes, but it opens read-only first. You confirm a conversion in the Project Settings dialog, which writes the new `colormanagement.json` file. Keep the original project file until the conversion is verified, since the process does not overwrite the old color settings in place.
​
### Where do LUTs live now that the browser path was removed?

LUTs load only through the Color > LUT Library panel. Point the library at a folder on disk, and the panel indexes it on open. Files in the old application data LUT directory are not picked up automatically and need to be moved into your chosen folder.
​
### Does HDR mastering output still carry per-clip metadata?

Yes. The Render > Mastering dialog exposes MaxCLL and MaxFALL per clip, and those values are written into the output stream for P3D65 and Rec.2020 targets. Leave the fields blank to fall back to the timeline-level values set in Project Settings.

### How do I roll back if the conversion causes problems?

Uninstall 2026.x, reinstall the 2025.4 build, and open the original project file, which was left untouched. Grades exported as stills or LUTs before the upgrade can be reimported into the older version if you need to recover work done after conversion.

## Notes

Sgo Mistika Boutique is a product of SGO. All trademarks, product names, and company names mentioned are the property of their respective owners. Release dates and version numbers in these notes reflect the current Windows build and may differ for other platforms or distribution channels.

<!-- m:d7f65f3344 -->

