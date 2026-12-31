# Grok build — LCD sprite outline + layout

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is scope only.

**Branch:** TBD (cut from current `dock-land` or `master` tip once confirmed).  
On first edit: `git branch --show-current`. If it is not the expected branch, stop and ask.

Work only under `Flight Systems/`. Do not change flight laws, INI key strings, or other repos.

---

## Bug: sprite box outline shows LCD background

On both `dock-land` and `master`, the colored bars on the LCDs have an outline that is the LCD’s own background color, not the INI sprite color.

### Cause

`LCDInfo/Sprites.cs` `MakeRectSprite` sets `Alignment = TextAlignment.LEFT` on a texture sprite. For `SpriteType.TEXTURE`, LEFT treats `Position` as the **top-left** corner.

The draw code positions:

- Full-screen fill at `(0, 0)` with size `2 * textureSize` (`SpriteMenuColor`).
- Each bar at `(barX, centerY)` with size `(barW, barH)` (`BackgroundColors[i]` from INI).

Because the pivot is top-left, the full-screen fill does not cover the viewport cleanly, and the bars are vertically offset. The padding gaps around the bars therefore show the surface’s `ScriptBackgroundColor` (set in `GridContext.PaintCockpitOrLcd` from `LcdBackgroundColor`).

The bars themselves still receive the INI color, so the visible “outline” is the LCD background peeking through.

### Fix

1. Change `MakeRectSprite` to `Alignment = TextAlignment.CENTER`.
2. Adjust call sites so `Position` is the actual center of the rectangle:
   - Full-screen fill: center of the texture (`textureSize * 0.5f`), size large enough to cover the whole surface.
   - Bars: X = `barX + barW * 0.5f` (keep the existing `centerY`).
3. Do not change the color sources (`SpriteMenuColor`, `SpriteBackgroundColor`, `LcdBackgroundColor`).

After the fix, the gaps around the bars should be `SpriteMenuColor` (or whatever the full-screen fill uses), not the LCD’s ScriptBackgroundColor.

---

## Wide LCD padding

`Pad()` in `Sprites.cs` uses `min(surfaceSize.X, surfaceSize.Y) * 0.01`, clamped 2–6. On a wide short panel (wide sloped inset LCD) the min is the height, so horizontal padding stays small relative to width and the text sits near the edges.

### Fix (minimal)

Scale horizontal padding by aspect ratio or by column width so wide panels get more side margin. Options:

- Bias `textPad` higher when `surfaceSize.X > surfaceSize.Y * 1.5`.
- Or raise the upper clamp and compute pad from column width instead of the smaller surface dimension.

Keep the current bar layout. This is a padding tweak only.

---

## Layout alternatives (discussion, not yet decided)

Current design is a flat list of colored bars, packed into columns when the panel is wide enough (`CountColumns` / `FillShown`). It does not group by meaning or prioritize by mode.

Possible directions, in increasing effort:

1. **Mode-aware row order (recommended first).** When building the HUD stacks in `Lcd1Display` / `Lcd2Display`, put the rows that matter for the current `MainState` first (AGL + descent for Land, distance + ETA for GPS, etc.). Drop or truncate low-priority rows (grid name, ship type) when the surface is short. Wide panels still get columns; small cockpits get the important half. Minimal change, no new drawing path.

2. **Section headers.** Insert a header row (different color or smaller text) between groups: “Status”, “Flight”, “Resources”, “Target”. On a wide panel the existing column packing can put sections side-by-side. On a tall narrow panel they stack. Still one drawing path.

3. **Fixed priority slots.** Reserve the top 2–3 rows for “must show” (state + key number for the mode). Everything else fills the rest and can be omitted if it does not fit. Guarantees the important bits are visible on every surface, including small cockpit screens.

4. **True cards later.** If more than bars is wanted (icons, progress bars, two-column key/value inside a section), split the draw into a layout pass that computes section rects, then draw header + rows inside each. Only after 1–3 feel insufficient.

### Suggested order

- First: rect alignment fix + wider-pad tweak (this file’s bug section).
- Then: mode-aware ordering + drop low-priority on short surfaces.
- Section headers and priority slots only if the ordered rows still feel messy on mixed panel sizes.

---

## Do not

- Change flight laws, INI key strings, or paint logic outside the sprite draw path.
- Merge paint and sprite paths.
- Rewrite the column packing unless a later layout task says so.
- Touch other sibling folders.
