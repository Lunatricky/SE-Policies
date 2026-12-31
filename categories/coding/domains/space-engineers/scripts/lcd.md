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
