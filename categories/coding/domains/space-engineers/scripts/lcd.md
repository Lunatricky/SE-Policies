# LCD, sprites, and Echo

## 6. LCD / sprites

- Use `panel.SurfaceSize` for layout, `panel.TextureSize` for sprite coordinates. Origin of the visible script area is typically `(TextureSize - SurfaceSize) / 2`.
- Column count is **per surface**, not one value for a whole tag list (seat vs square panel).
- Columns are whole HUD **stacks**, not wrapping a flat line list across the screen.
- Fit columns with a conservative DEBUG width: `~20 * scale * longestChars`. If it does not fit, drop a column; do not paint over the next cell.
- Cap scale by line height so rows do not overlap on short cockpit panels.
- No `enum.ToString()` on sprite text.
- Leaving any screen that reads cockpit keys keeps the player's cockpit off the main seat until every key that was down has been released. The handoff is the same one the menu uses. Do not return control on the press that closes the screen.

---


## Extra LCD rules

- MP LCD sprite blank/blue: known server-side sprite streaming desync. Fix is a periodic empty `MySprite()` at the start of the draw frame in `Sprites.DrawTo`.
- Leaving any screen that reads cockpit keys keeps the shared menu seat hold until the menu seat has no move or roll input (`Shared/SeatHold.cs`; see [`settled.md`](settled.md)).
- Call `Echo(_lastText)` on every `Main()` tick, even when status text and LCDs are only rebuilt periodically or on change. Reuse the cached string. Skipping `Echo()` on a tick clears the PB's DetailedInfo.
- Sprite rules: a `TEXT` sprite's `RotationOrScale` is a font scale (about 28.8 px of line height per 1.0). Sprite coordinates are on the texture; the visible area starts at `(TextureSize - SurfaceSize) / 2`. Use `MeasureStringInPixels` to fit text. Wrap the visible area in `CLIP_RECT`.

## Consistent LCDs and menus across scripts

- **Keep LCDs and menus consistent across all Space Engineers scripts.** The reference is the AMS LCD and menu style (AMSW/AMSM). New LCD panels reuse its established sprite layout and drawing approach. For menus, see [`menu.md`](menu.md#consistent-menus-across-scripts).
- **Current reference in Grid Systems:** `AMSM/Features/Display.cs` (`partial class Program`: `DrawInfoSprites`, `DrawCard`, `DrawLine`, `Viewport`). `AMSW/Features/Display.cs` currently writes Echo output only and is not a sprite reference.
- **Order:** improving AMSW's LCD and menu is planned first. The improved AMS style then becomes the reference. Alignment rollouts to other scripts wait until that improvement lands; update the reference paths here and in `menu.md` when it does.
- **Shared drawing and menu code:** use it where it makes sense (for example linked files in Grid Systems `Shared/`), while keeping each deployed script under 100,000 characters. AMS and Flight Systems deployed output changes only on purpose.
- **Applies to** current and future phases, including Combat Drone, Dock Control and Dock Pilot when they draw anything, and to existing scripts when they are next touched for LCD or menu work.
