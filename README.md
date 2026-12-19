# Unreal Engine Project Manager (UEMBox)

A local, green-mode Unreal Engine project manager built with Python 3.13 + PyQt6.
It scans your disks for `.uproject` files and gives you a fast, sortable library
with thumbnails, sizes, engine versions and one-click launch.

## Features

- Multi-path scanning, each path with its own traversal depth
- Filter by version / name / path; sort by time / size / name / version (last choice remembered)
- Card grid and detailed list views; full project path on hover
- Pin projects, custom aliases and custom cover images
- Right-click: open project / open folder / pin / rename / custom cover / recalculate size
- Opens projects via the `UnrealEditor.exe` registered in Windows registry
- Empty projects (no Content/Plugins/Source folder) are marked in orange
- Program icon; bottom-right project count; a "Log" button shows the run log window

## Performance & privacy

- `lastscan.json` snapshot: the previous full scan is rendered instantly on startup,
  then refreshed silently in the background
- `cache.json` stores directory sizes (7-day staleness, 64-bit safe for projects > 2 GB);
  scanned directories are only ever read, never written
- Thumbnails cached in memory; list rendering is batched so the UI never freezes
- `config.json` is auto-created and can be deleted at any time to reset settings
- All personal data (scan paths, cache, snapshot, covers) is git-ignored and never committed

## Getting started

1. Double-click `install.bat` once (creates the bundled `Engine` Python environment and installs PyQt6).
2. Double-click `run.bat` to launch. Run it directly from source — no build step needed.
3. Add your scan paths with the "+ Add" button, set a depth, then click "Scan".

## Binaries

Ready-to-run Windows builds are published on the
[Releases page](https://github.com/315766916/Unreal-Engine-Project-Management-Tool/releases).
Download the zip, extract it and run `虚幻项目管理器.exe`. The runtime is bundled.
