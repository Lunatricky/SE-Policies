# Settings menu plan

Plan only. Do not implement from this file. Do not commit it.

`04-settings-menu.md` and `04.1-settings-key-edge.md` must not be run. The page flash was a second script. `de5c22f` broke the menu and is being reverted.

The next menu work is `06-settings-menu`. It runs after `05-tag-sections`. It replaces the Q/E pages. It does not patch `de5c22f`.

## Navigation

The Q/E page cycle does not scale. Nothing on screen says there is another page. Q already means Back inside the GPS menu and means "previous page" on the top level. Adding colors, dock blocks, and screens as pages 4, 5, and 6 makes a hidden loop.

Replace the cycle with one home list. Do not do that inside file 4.

| Key | Home | Inside a section |
|---|---|---|
| W / S | Previous / next row | Previous / next row |
| Space | Open the row | Toggle, start the command, or open the next list |
| A / D | Nothing | Change the value under the highlight |
| Q | Nothing | Back one level |
| Close row | Leave the menu | Back one level |

Q is only Back. It is never a page key. The occupied seat does not fly or roll while the menu is open, because the other cockpit is main and the occupied seat's thrust control is off. That is the existing `OcupiedController` and `PrepareController` pair. Do not lock gyros. `LockGyros` stays unused.

The script's flight seat is `gc.Controller`, and that is a remote, not the cockpit the player is sitting in. CNav and the other flight modes keep using that remote, including its thrusters and dampeners, while the menu is open. Do not call `PrepareController` on it. Do not mark the occupied cockpit as main. A reload that turns every seat's thrust back on must run the same pair again before the next key, or the player seat starts flying. `06-settings-menu/01-home-list.md` owns that re-lock.

## Home

One row each. Space opens it. Close is the last row.

| Row | What it is |
|---|---|
| Flight | The command list that is page 1 today. A chosen command still starts and closes the menu. |
| Toggles | The on/off list that is page 2 today. |
| Numbers | The values that are page 3 today. |
| Colors | Nested. Not a new Q/E page. |
| Dock blocks | Nested. Not a new Q/E page. |
| Screens | Nested. Not a new Q/E page. |
| Close | Leave. |

Fly to GPS stays a row inside Flight. It keeps opening the GPS menu that already exists. It does not get its own LCD and it does not become a home row. The GPS book is a list. A second screen would split the player's eyes, and the settings LCD is already the thing they navigate.

## Nested menus

These are the only nested screens. A nested screen is a full draw on the same settings surfaces. Q or its own Close row returns to the list that opened it. The flight paint still must not draw over it.

**Colors.** The ini section `Screen Colors` already has LCD background, LCD font, sprite menu, sprite background, and sprite font. `Available Colors` is the palette. A/D cycles that palette for the highlighted row. Do not invent a free red/green/blue editor. The toggle `Change Screen Colors` stays on the Toggles list. This screen only picks the colors.

**Dock blocks.** One list of the blocks already in that group, plus the blocks on this construct that can be added. Space adds or removes the highlight. The group name stays the ini value. This screen does not ask the player to type it.

Wait until the connector rules are in the game. Until then the only real group is Dock trigger gears. After that, the rows are:

- Dock trigger gears
- Dock trigger connectors
- Landing pad connectors

A block in both connector groups follows the pad-wins rule. Do not build this screen against `Dock Port` or `Mothership`. Those are the old path.

**Screens.** Walk every text surface on this construct. The settings list shows the block name and the surface number. The surface under the highlight draws one plain marker sprite, and the others do not. Space assigns the highlight to the slot named by the row the player opened: LCD 1, LCD 2, or LCD Settings. Those three slots are the rows of this screen. The programmable block surface that is always added to the settings list stays. Assigning a cockpit screen does not remove it.

## Not a menu

Do not add a screen for typing tag strings. The programmable block has no text entry. Group membership is the dock-blocks list. Surface assignment is the screens list. The spellings (`Ignore`, `Dock Trigger Tag`, `Ray Camera`, and the rest of `Names & Tags`) stay in custom data.

Do not add a status page. The flight LCDs already show that.

A ray-camera pick can later reuse the screens pattern. It is not one of these three.
