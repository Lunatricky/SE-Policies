# Grok build — Flight Systems LCD sprite columns

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is **scope** only.

**Branch: `multiSpritesWideLcd`** on `Lunatricky/FlightSystems`.  
Create it from **`MenusBackup`** if it does not exist yet (that is the tree in use). Do **not** use `spritesize` or an older `Menus` tip.

On first edit: `git branch --show-current`. If it is not `multiSpritesWideLcd`, stop and ask. Do not silently switch.

---

Copy below the line into the agent with the policy file.

---

You are on **GitHub `Lunatricky/FlightSystems`, branch `multiSpritesWideLcd`**.

Work only under `Flight Systems/`. Do not change flight laws, INI key strings, `RenameSubgrids`, or other repos.

## Goal

Each `IMyTextSurface` chooses **1–3 columns from its own size and text width**. A wide flight-seat panel can show multiple HUD stacks side by side. A square panel stays one column. Text must not draw into the next column.

## Current code (MenusBackup lineage)

- `LCDInfo/Sprites.cs` — `DrawTo(surfaces, col = 1)`, `DrawInfoPanel(panel, col)`, `BuildSprites`.
- Already has visible origin `(TextureSize - SurfaceSize) / 2`, `FitWidth` / `MeasureStringInPixels`, per-line scale. Keep those.
- `col` only shrinks `colW = surfaceSize.X / col`. The loop still lays **every line in one column** (`rowPitch = surfaceSize.Y / texts.Count`). Passing `col: 3` does not create three stacks.
- HUD stacks are separate builders:
  - `LCDInfo/Lcd1Display.cs` → `gc.Lcds1` (name, state, mass, H2, bat)
  - `LCDInfo/Lcd2Display.cs` → `gc.Lcds2` (AGL, climb, stops, velocities / ETA / TTI)
  - Settings / GPS menus → `gc.LcdsSettings` via `SettingsScreens` / `GpsMenu` (third stack **only when settings is showing**)

## Layout rules

1. **Per surface.** Compute `cols` inside the draw for **that** panel. A tag list can mix a seat and a square LCD.

2. **Stacks, not wrap.** Columns are whole HUD blocks, not `i % cols` over one flat list.
   - Stack 0 = LCD1 content.
   - Stack 1 = LCD2 content.
   - Stack 2 = settings/GPS menu only if that UI is actually on screen. If settings is closed, max `cols` is 2. Do not invent filler.

3. **Visible rect.** Keep the existing origin. Place columns inside `origin + SurfaceSize`.

4. **Scale from height first**, then fit width with the existing `FitWidth` / `Measure` helpers. One base scale per surface.

5. **Columns from width + longest line.**
   ```
   needW  = measured width of longest line in any visible stack (use Measure) + pad
   cols   = 1
   if (visible.X >= 2 * needW) cols = 2
   if (visible.X >= 3 * needW && settingsStackVisible) cols = 3
   cols   = min(cols, stackCount)
   ```
   Prefer `MeasureStringInPixels` over a raw char estimate. Fall back to `DebugCharWidth` only if measure returns ~0.

6. **No overflow.** If a line still will not fit the column after `FitWidth`, drop a column rather than drawing into the next cell. Truncate with `..` only if even one column cannot fit.

7. **Row height** is per stack: `(visible.Y - margins) / linesInThisStack`, not `/ totalLines` of a merged list.

## What to change

- `LCDInfo/Sprites.cs` — support drawing **multiple stacks** on one panel (separate text/color lists or a small stack type). Auto `cols` from that panel’s size. Keep C# 6, transparent-LCD path, and measure helpers.
- `Lcd1Display` / `Lcd2Display` (and the Program tick that calls them) — a wide surface in `Lcds1` **or** `Lcds2` may show both stacks when `cols >= 2`. Same fuel/AGL color rules.
- Settings draw stays on `LcdsSettings` unless that surface is the same object as an HUD LCD and `cols >= 3`. Do not force the menu onto every wide HUD.
- No new INI key required. Optional `LCD columns = auto` is fine; default auto.

## Do not

- Newspaper-wrap “Mass” into column 2 and “H2” into column 3.
- Use `enum.ToString()` on sprite text; keep `EnumLabels` where this tree already uses it.
- Touch `PhysicsContext`, climb pitch, command parse, or `RenameSubgrids`.
- Reformat unrelated files.
- Target `spritesize` or merge unrelated branches.

## Done when

- Square-ish panel tagged LCD1: one column, LCD1 stack (unless it is truly wide enough for two).
- Wide short cockpit surface: LCD1 | LCD2 when `2 * needW` fits; third column only if settings is up and width allows.
- Long state/GPS line does not paint over the next column.
- MDK compiles. No LINQ on the LCD pass.
