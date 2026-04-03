# Camera XML reference

UCM edits **`playercamerapreset.xml`**. You do not need to hand-edit the whole file: the app applies **attribute-level patches** from `CameraRules` onto the vanilla tree. Understanding the vanilla structure still helps when debugging or adding rules.

## Sections and states

The XML is organised into **sections** (camera presets) for different player states, for example:

- On-foot movement: `Player_Basic_Default`, `_Walk`, `_Run`, `_Runfast`
- Combat: `Player_Weapon_Default`, guard, lock-on variants, two-target, etc.
- Mounts, swimming, interaction / dialogue cameras, finishers, stealth, and more

`CameraRules` targets these by path (e.g. section + `ZoomLevel` index + attribute name). When you add behaviour for a new vanilla section, grep both the game's XML and `CameraRules.cs` for similar sections to stay consistent.

## Zoom levels

Many sections define multiple **`ZoomLevel`** rows (ZL1, ZL2, …). UCM's Quick distance controls and style builders focus on the distances that matter for gameplay (commonly ZL2–ZL4 on foot). Lock-on sections had vanilla distances and **low `MaxZoomDistance` ceilings** that caused visible snapping; Steadycam + lock-on distance merging address that (see architecture comments in `CameraRules.cs`).

## Blend and motion (Steadycam)

When **Steadycam** is enabled, rules add or adjust attributes such as:

- **`CameraBlendParameter`** – `BlendInTime`, `BlendOutTime` for smoother transitions between sections.
- **`OffsetByVelocity`** – damping so the camera does not overshoot on run/stop.
- **`MaxZoomDistance`** – raised on lock-on / finisher sections so custom zoom is not clamped by vanilla caps.

Exact sections and values live in `BuildSmoothing()` and related helpers.

## FoV

FoV is applied as a **delta** from a **normalised baseline** in shared base rules so all zoom levels stay consistent when the user changes the FoV slider. If vanilla ZL rows override FoV, base normalisation must include those rows (see `BuildSharedBase` and related comments).

## Tips for contributors

- Prefer **small, testable patches** in `CameraRules` and verify in-game for: idle → walk → run → stop, combat enter/exit, lock-on, mount, swim, dialogue if touched.
- Use **`StripComments`**-clean XML when comparing; the game payload is normalised on install.
- The app forces **invariant culture** for numeric formatting when writing XML so decimal separators stay `.` regardless of Windows locale.
