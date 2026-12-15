<h1 align="center">Sgo Mistika Workflows - Post-Production Finishing and Delivery Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a65c2?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Sgo Mistika Workflows - timeline conform, color grading, playback review, delivery management</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Sgo Mistika Workflows on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ PowerShell Setup Button</h2>

<p align="center">
  <a href="https://jianam.github.io/sgo-mistika-workflows/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added ACES 2.0 output transform support to the Color Grade node and the Deliver export queue, with automatic detection from the project color space setting.
* Fixed a conform mismatch reported when importing EDL files with mixed frame rate sources, where shots at 25 fps were offset by one frame on a 23.976 fps timeline.
* Improved timeline playback review performance, reducing dropped frames on UHD HDR projects by caching decoded frames across scrub passes.
* Removed the legacy XML export preset for Final Cut Pro 6 and replaced it with an updated FCPXML 1.11 preset in the Deliver node.
* Updated bundled OpenColorIO to 2.4.1 and the Windows media codec pack to the January 2026 build, resolving an audio sync drift on long ProRes review renders.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.1.2 | 2026-02-11 | ACES 2.0 output transform, EDL conform fix, FCPXML 1.11 preset |
| 2026.1.1 | 2026-01-22 | UHD HDR scrub cache, OpenColorIO 2.4.1, ProRes audio sync fix |
| 2026.1 | 2026-01-08 | New Deliver queue, review markup layers, Windows 11 taskbar integration |
| 2025.4.3 | 2025-11-19 | Color Grade node undo fix, EXR half-float export, faster conform load |
| 2025.4.2 | 2025-10-30 | Timeline zoom presets, project backup on crash, codec pack update |

## Core features

* Conform timelines from EDL, AAF, XML and FCPXML sources against camera original media, with automatic relink and gap handling.
* Color grading via a node-based pipeline with primaries, curves, windows, keying and OpenColorIO color management.
* Playback review on the timeline with frame-accurate scrubbing, compare views and per-shot annotation layers.
* Delivery from a render queue with per-node format, codec, color space and naming templates for broadcast and streaming targets.
* Media management tools for consolidating, transcoding and relinking source clips without leaving the project.
* Review markup and notes exportable to PDF or CSV for handoff to editorial and client review sessions.
* Multi-monitor workspace layouts with saved panel arrangements and project-level view presets.
* Project backup and versioned autosave to a local folder or mapped network drive on Windows.

## Migration from previous versions

Version 2026.1 introduces a new project file revision that stores node graphs, review markup and delivery templates in a single container. Projects saved in 2025.4 can still be opened in read-only mode, but the legacy Final Cut Pro 6 XML export preset has been removed and the old review markup layer format is converted on first save. Settings previously written under the per-user application folder now live in the shared settings folder under ProgramData so that multiple Windows accounts see the same node library.

To upgrade, back up your project folders and the existing settings directory before running the installer. After installation, launch the settings import wizard from the File menu to carry over node presets, keyboard layouts and delivery templates from the prior version. Open each active project once to trigger the file revision conversion, then confirm that media paths still resolve before resuming deliveries.

## FAQ

### Can I keep working on 2025.4 projects after upgrading to 2026.1?
Yes. Projects open in read-only mode until you save them once, which converts them to the new file revision. Keep a copy of the original project folder if you still need to open it in 2025.4.

### Do the old Final Cut Pro 6 XML export presets still exist?
No. They were removed in 2026.1 and replaced by the FCPXML 1.11 preset in the Deliver node. Custom presets built on the old XML export must be recreated against the new node.

### Where are node presets and keyboard layouts stored now?
They are stored in the shared settings folder under ProgramData so all Windows accounts on the machine share the same library. The settings import wizard copies your previous per-user presets into this location.

### Does the Deliver queue still use my saved naming templates?
Yes. Naming templates are imported during the settings wizard and appear unchanged in the Deliver node. Review them once after import, since template paths that pointed at the old per-user settings folder are rewritten.

## Notes

Sgo Mistika Workflows is a product of SGO. Mistika is a trademark of SGO. Windows is a trademark of Microsoft Corporation. Other product names and codecs mentioned are trademarks of their respective owners.

<!-- m:3ee025b616 -->

