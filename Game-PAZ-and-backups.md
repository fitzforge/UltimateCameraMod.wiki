# Game PAZ and backups

## What UCM looks for

A valid **Crimson Desert** install is detected when the folder contains:

`0010/0.paz`

That archive holds packed assets. The camera definition UCM edits is **`playercamerapreset.xml`** inside that pipeline, not a loose file in the game folder.

## Why `0.paz` matters

The live game reads camera data from the packed archive. UCM:

1. Finds the **camera entry** (path includes `playercamerapreset.xml`) and its **offset**, **compressed size**, and **uncompressed size**.
2. On first use, copies the **original encrypted bytes** into the app's **`backups/`** folder as `original_backup.bin`, with `backup_meta.txt` recording sizes (and optionally app version).
3. For **vanilla baseline** XML used to build mods, it reads from that backup (decode → decompress → XML).

If the game patches, the **live** PAZ can diverge from the backup. The app can refresh the backup from live `0.paz` when it detects install drift (see `RefreshVanillaBackupFromLivePaz` and related UX).

## Install constraints (important for contributors)

**`InstallRawXml`** (and the same pipeline for preset install):

- Strips comments from XML and writes UTF-8 with BOM as needed for consistency.
- Pads the XML so that, after **LZ4 compress** and **encode**, the final payload length matches the **existing entry's compressed size** exactly.

If lengths do not match, install throws rather than writing a broken archive.

## Export / patched PAZ

UCM can **copy** `0.paz` and replace only the camera entry payload with a size-matched encoded buffer (`ExportPatchedPaz`). Useful for sharing a drop-in archive for a **specific** game build fingerprint; it still depends on matching entry sizes for that build.

## Related code

- `CameraMod.FindCameraEntry`, `EnsureBackup`, `GetVanillaXml`, `InstallRawXml`, `ExportPatchedPaz`
- `GameDetector` – validates `0010/0.paz`
- `GameInstallBaselineTracker` – compares live vs backup / warns when reinstall or re-install is needed
