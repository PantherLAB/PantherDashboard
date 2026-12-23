# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**Panther Dashboard for DQMH** is a LabVIEW (G language) tool, distributed as a VIPM package, that improves the developer experience for projects built on the DQMH (Delacor Queued Message Handler) framework. It lets a LabVIEW developer explore a DQMH project's modules/events visually, drag-and-drop DQMH API code, run DQMH scripting tools (add/rename/duplicate modules and events, add helper loops, validate modules, etc.), edit project/library/VI documentation, and call Antidoc to generate project documentation.

Almost every source file is a binary LabVIEW artifact (`.vi`, `.lvclass`, `.lvlib`, `.ctl`, `.lvproj`) — there is no conventional build/lint/test CLI in this repo. All development happens inside the LabVIEW IDE.

## LabVIEW version — strict, no exceptions

This project targets **LabVIEW 2020 (20.0)**, pinned by `src/LabVIEW/.lvversion` (`20.0`) and `LVVersion="20008000"` in `src/LabVIEW/Panther Dashboard for DQMH.lvproj`. **Never generate, edit, save, or mass-compile any VI/class/library/control against a different LabVIEW version.** If a `labview-mcp` agent reports multiple LabVIEW installations (`lvai_list_labview_installations`) or offers a version choice, always select 2020 (20.0) — never 2019, 2021, 2022, 2023, 2024, 2025, or any other version, even if it's the only one installed or the one currently running. If LabVIEW 2020 is not available in the environment, stop and ask the user rather than falling back to a different version — a VI saved from a newer LabVIEW cannot be reopened in 2020 and will corrupt this source tree.

## Working with LabVIEW code here

- Do not attempt to hand-edit `.vi`/`.lvclass`/`.lvlib`/`.ctl` files as text — they are binary. Use the `labview-mcp` plugin's agents for any change to LabVIEW code:
  - new VI → `labview-vi-generator`; editing an existing VI → `labview-vi-editor`
  - new class/interface/library → `labview-class-generator`
  - DQMH module/event scripting → `labview-dqmh-module`
  - unit tests → `labview-caraya-unit-test` (default framework; LUnit/VI Tester only if explicitly requested)
  - documentation → `labview-doc-generator`
- Only open/close the `.lvproj` and swap subVIs from the orchestrating session, not from parallel agents (a project close saves LabVIEW's in-memory copy over the `.lvproj` on disk).
- `src/LabVIEW/Panther Dashboard for DQMH.lvproj` is the main project; `src/LabVIEW/Test Project/To Test PDash.lvproj` is a sample DQMH project (with a Singleton and a Cloneable module) used to manually exercise Panther Dashboard itself.
- `src/LabVIEW/README.txt`: to test the DQMH scripting plugins (`src/LabVIEW/DQMH Scripting Plugins/`), copy that folder into `%LOCALAPPDATA%\...\LabVIEW Data` (the DQMH Framework's default plugin discovery location) — edits made in place in this repo aren't picked up by DQMH until copied there.

## Packaging / release

- The distributable VIPM package is defined by `src/VIPM/Panther Dashboard.vipb` (+ `.vipc` for dependency config), built from source folder `src/LabVIEW`. It declares external dependencies on `delacor_lib_qmh` (DQMH), `delacor_lib_delacor_qmh_event_scripter`, `wovalab_lib_antidoc`, `jki_lib_state_machine`, `ni_tree_map`, and the `oglib_*` / `pantherlab_lib_panther_constants_and_errors` packages.
- `Library_Version` in the `.vipb` is the package version; it tracks git tags (e.g. `9.4.9.80`). Release flow follows git-flow: `develop` → `release/*` → merge/tag into `main`, with `hotfix/*` for emergency fixes — see git log for the pattern (`Merge tag 'X.Y.Z.N' into develop`, `Merge branch 'release/...'`, `Package Built`).
- `Panther Dashboard for DQMH.vi` is the package's Tools-menu entry point (installed under the project's `PantherLAB` Tools menu item).
- `src/VI Analyzer/` holds the VI Analyzer config (`.viancfg`) used for static analysis of the LabVIEW code.
- `Test Project`, `Utilities`, and the `.lvproj` itself are excluded from the built package (see `<Exclusions>` in the `.vipb`).

## Documentation site

- `docs/` is a Jekyll site (remote theme `pages-themes/hacker`) deployed to GitHub Pages by `.github/workflows/jekyll-gh-pages.yml` on every push to `main` or `develop`. `docs/Readme.md` is the full user-facing feature/usage guide (glyphs, buttons, scripting tools, config UI); the root `README.md` is the shorter package-listing-style readme. Keep both in sync when documenting new user-facing features — update `docs/Readme.md` for depth, and the root `README.md` only for headline feature bullets.
- `docs/assets/` holds the UI screenshots and icons referenced by both readmes (via raw.githubusercontent.com links, since they also render on the VIPM package page).

## Architecture

Core code lives under `src/LabVIEW/Panther Dashboard/`:

- **`Panther Dashboard/Panther Dashboard.lvlib`** — the main application library: the dashboard UI (`Main.vi`), DQMH module scanning/rendering (tree view, status glyphs for Singleton/Cloneable/HSE modules, running/idle/broken state), the DQMH scripting tool launchers (Add/Rename/Duplicate Module, Add Event, Add Helper Loop, Validate Module, HSE-Ify, etc.), constant/error VI creation, and Antidoc integration.
- **`Panther Dashboard/Class/`** — the OOP data model behind the scan, as LabVIEW classes:
  - `Project.lvclass` — represents the scanned LabVIEW project: holds refs, builds/reads the tree, converts module paths between absolute/relative, reads/writes the `PantherScan.<target>.bin` cache file.
  - `Library.lvclass` — represents a DQMH module (a `.lvlib`): public API VIs, HSE detection, dependency/open-state tracking.
  - `VI.lvclass`, `LabVIEWItem.lvclass` — lower-level wrappers around a VI/generic project item (name, path, tag, description).
  - The DQMH module tree Panther Dashboard displays is built by scanning a project through these classes and caching the result to a `PantherScan.<target>.bin` file next to the `.lvproj` (one file per build target). That cache historically stored **absolute** paths (a known pain point for multi-developer repos needing an identical clone path — see `docs/Readme.md` "Team Collaboration and Source Control" and recent commits moving the cache toward relative paths); be aware of this when touching `Project.lvclass`'s path-conversion or scan-persistence VIs.
- **`ContextHelp/ContextHelp.lvlib`** — a DQMH module in its own right (Init/Start/Stop Module, broadcast/request events) that powers the "DQMH Context Help" panel for viewing/editing project, library, and VI descriptions in place.
- **`DQMH Scripting Plugins/`** — one folder per DQMH Framework scripting plugin Panther Dashboard contributes (Add/Rename/Duplicate Module, Create/Rename/Duplicate/Remove/Convert Event, Add Helper Loop, Create Module Template, Create RT Tester, New Unit Test). `PantherDashboard Scripting Hooks/Panther Dasboard Scripting Hooks.lvlib` is the glue these plugins use to call back into a running Panther Dashboard instance (check it's running, add/remove/refresh a module, highlight an item, update status) so the dashboard stays in sync when DQMH's own UI is used directly.
- **`Controls/`** — shared custom controls/type defs (toolbar icons as `.ctl` boolean/picture controls, the module/event enums, listbox типы) reused across the dashboard and plugin UIs; organized into subfolders (`Event`, `Module`, `Antidoc`, `Help`, `Other`) in the `.lvproj` even though the files sit flat in `src/LabVIEW/Controls/`.
- **`Utilities/`** — standalone dev-only helper VIs (not shipped in the package), e.g. finding VIs not referenced by the project, clearing mutation history.

Data flow in short: a user picks a LabVIEW project/target in the dashboard → `Project.lvclass` scans it for DQMH modules (optionally including dependencies) → results are cached to `PantherScan.<target>.bin` and rendered as a tree with status glyphs → selecting a module/event wires up the DQMH scripting plugins and Context Help against that specific module via the Scripting Hooks library.
