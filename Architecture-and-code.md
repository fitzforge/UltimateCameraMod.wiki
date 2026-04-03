# Architecture and code

## Repositories and projects

- **`src/UltimateCameraMod/`** – Shared library: camera rules, PAZ/XML install pipeline, services used by both legacy UI and V3.
- **`src/UltimateCameraMod.V3/`** – WPF v3 application (preset manager, Quick controls, Fine Tune, install UX).

V3 references the shared project; most "game math" and file I/O stay in the library.

## `CameraRules.cs` (rule engine)

This file builds a **modification set**: a structured set of XML attribute changes (section path + attribute + value) that `CameraMod` applies on top of vanilla `playercamerapreset.xml`.

The file header documents **layering order** for `BuildModifications`. In short:

1. **Shared base** – Normalises baselines (e.g. FoV and zoom distances) so transitions between movement states stay coherent.
2. **Smoothing (Steadycam)** – When enabled: blend times, velocity damping, `MaxZoomDistance` on lock-on / finisher sections so vanilla ceilings do not clamp custom distances.
3. **Lock-on distances** – Aligns lock-on zoom levels with the style's on-foot distances (fixes vanilla lock-on zoom snapping).
4. **Style layer** – Heroic, Panoramic, Close-Up, low variants, Survival, or custom sliders.
5. **Optional layers** – Centred camera ("Bane"), combat lock-on pullback, mount height matching.

If you change behaviour for contributors, **update the comment block at the top of `CameraRules.cs`** so it stays the source of truth.

## `CameraMod.cs` (PAZ and XML)

Responsibilities include:

- Locating the **`playercamerapreset.xml`** entry inside the game's archives (via PAMT / PAZ layout).
- **Backup** of the original encrypted payload to `backups/original_backup.bin` (and metadata).
- **Decode path**: backup → decrypt → LZ4 decompress → XML string (for vanilla baseline and previews).
- **Install path**: XML → pad/match compressed size → LZ4 compress → encrypt → write back into the PAZ entry at the same offset/size.

Encoding must **match the live entry's compressed size**; otherwise the archive would be corrupted. See [[Game-PAZ-and-backups]].

## V3 UI (`MainWindow` and related)

The v3 window orchestrates:

- Game folder detection (`0010/0.paz`).
- Preset lists (built-in styles, user presets, community, imports).
- Session XML for preview/install and Fine Tune.
- Background tasks (e.g. GitHub version check, fetching official preset definitions from `ucm_presets/` on the repo).

For preset loading flow, see [[Presets-and-catalog]].
