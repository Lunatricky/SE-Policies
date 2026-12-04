# Show panels as text when sprites do not arrive

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `13/01 Show panels as text when sprites do not arrive`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `13/01` prefix stays.

Do not add a plugin. Do not build a second layout.

## Required behavior

One bool in the existing toggles section, default off. The Toggles page gets one row for it. The argument `text` flips it from a toolbar button and does not require two cockpits. Echo `Text` or `Sprites` so the press is visible. The ini is saved either way. Off keeps the sprite draw this script already has.

While sprites are on, start the frame with one empty `MySprite` about every three seconds, not every tick. That is the only change to the sprite path.

On, every surface this script paints still collects the same lines. `WriteText` writes them as one left-aligned column, one row per line, from the top. A wide surface that used to put the flight screens side by side writes those rows one after another. Do not place columns. Do not build the sprite frame. Set the surface to text, and do not set it back to script on a later tick while the toggle stays on.

The text uses the LCD background and the LCD font. Sprite plate, bar, and sprite font colors are not used in this mode.

The selected-screen marker writes only `Press space to select this screen`, centered on that surface both across and down. No square. Use the const from that marker if it already exists. Do not add a second copy of the sentence. Every other surface stays left-aligned.

Turning the toggle off returns the next paint to sprites.

## Check

- With the toggle off, the menu and both flight screens stay sprites.
- Turn it on. Each row starts at the left. A wide screen lists the rows down the panel, not in side-by-side columns. They stay text on the next ticks.
- The highlighted screen shows the sentence in the middle, across and down, and no square. Another screen does not show it.
- Run `text` from a toolbar button. The panels switch without opening custom data. Echo shows which mode is on. Run it again and they switch back.
