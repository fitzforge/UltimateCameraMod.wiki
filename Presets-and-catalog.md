# Presets and catalog

## `.ucmpreset` format

Presets are JSON files (extension **`.ucmpreset`**) with a header-friendly layout: metadata (`name`, `author`, `description`, `url`, …) should appear **before** the large `session_xml` string so the UI can read the first ~4 KB for list display without parsing megabytes of XML.

Typical fields:

- **`kind`** – `default`, `style`, `user`, `community`, etc.
- **`locked`** – whether the UI treats the preset as read-only.
- **`style_id`** – internal style key (e.g. `cinematic`, `western`) for rebuilding from rules when needed.
- **`settings`** – Quick panel values: distance, height, right_offset, fov, combat_pullback, steadycam, etc.
- **`session_xml`** – Full camera XML for the session (result of applying rules to **that user's** vanilla baseline).

Because `session_xml` is derived from **your** game's vanilla file, official style definitions shipped from GitHub intentionally may ship **without** `session_xml`; the app downloads the definition, then **bakes** `session_xml` locally after the game folder is known.

## Official UCM styles (`ucm_presets/`)

On the **`v3-dev`** branch, the folder **`ucm_presets/`** in the main repo contains:

- **`catalog.json`** – List of official presets, files, and revision (`ucm_preset_rev`).
- One **`.ucmpreset` per style** – Metadata + `settings` + `style_id` (no baked XML in repo).

V3 fetches the catalog on launch (background) and refreshes local files when the revision changes. After download, **`GenerateBuiltInPresets`** merges in `session_xml` using `CameraRules.BuildModifications` and the local vanilla XML.

**Bumping presets:** Increase `ucm_preset_rev` in both `catalog.json` and the preset file when you change defaults so clients redownload.

## Community presets

Community presets use a separate GitHub repo and **`catalog.json`** format consumed by the in-app community browser (see `CommunityBrowserDialog` in V3). Those presets are full JSON with `session_xml` after download.

## User presets

User-created presets live under **`my_presets/`** next to the executable (not in git). Built-in **Vanilla** default is still generated locally from the real game backup because it must be true vanilla XML for that install.
