# Contributing

## Branches

- **`main`** – Historically aligned with the version under Nexus review (e.g. v2.5 source).
- **`v3-dev`** – Active development for **v3** (WPF UI, preset manager, Steadycam work, GitHub-hosted official presets).

Confirm on the repo README which branch matches the latest public release.

## Building V3 (Windows)

From the repository root:

```powershell
dotnet build "src/UltimateCameraMod.V3/UltimateCameraMod.V3.csproj" -c Release
```

Output executable:

`src/UltimateCameraMod.V3/bin/Release/net6.0-windows/UltimateCameraMod.V3.exe`

Close a running copy of the app before rebuilding so the exe is not locked.

## Where to start reading

1. **`src/UltimateCameraMod/Models/CameraRules.cs`** – All modification rules; read the **file header** first.
2. **`src/UltimateCameraMod/Services/CameraMod.cs`** – Backup, read vanilla XML, install, PAZ export.
3. **`src/UltimateCameraMod.V3/MainWindow.xaml.cs`** – UI state, presets, install orchestration (large file).

## Change hygiene

- Prefer minimal diffs scoped to the behaviour you are changing.
- If you change rule layering or preset semantics, update this wiki and/or the comment block in `CameraRules.cs`.
- Test with a **verified** game install after XML or PAZ changes; corrupted `0.paz` is not recoverable without a game verify.

## Issues and discussion

Use **GitHub Issues** for bugs and scoped feature requests. Link save folders / log snippets **without** posting full copyrighted game files.
