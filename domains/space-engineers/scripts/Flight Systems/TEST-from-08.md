# Test from folder 8

Not a task file. Do not run this as a build.

Folder 8 is obsolete. Folder 12 replaced it, and `Back (Q)` was replaced by `Back (C)` in folder 10. Folder 14's hover over a grid was replaced by folder 16, which descends onto the grid. The screen square from `12/05` was replaced by the sentence in `15/02`. Do not retest those.

`23/02` is already wrong in the current build: the speed line says `F R U` instead of `L Lat V`.

## 09 — planet

- \[X\] LCD 1 shows no planet name and no radius.
- \[ \] A GPS on the far side of a planet, outside gravity, still goes to orbit.
- \[ \] A GPS on the ground ahead still cruises.

## 10 — menu keys and colors

- \[X\] Flight ends with `Back (C)`. `C` returns to the home list and leaves the menu open.
- \[X\] `E` from Flight opens Toggles. `Q` from Flight opens Screens.
- \[X\] `C` on the home list closes the menu. Thrust starts only after `C` is released.
- \[X\] `Q` on a Yes/No page does not change the page.
- \[X\] Custom data stores colors as `0,0,0`. There is no color-name list.
- \[X\] `A` and `D` change one channel by 15, and only the sample changes.
- \[X\] Confirm keeps the color. Cancel restores the old one.
- \[X\] `E` from LCD text opens the sprite plate page.

## 11 — GPS lines

- \[X\] Two `GPS:` lines between `GPS start` and `GPS end` survive a recompile.
- \[X\] A `GPS:` line above `GPS start` does not load.
- \[ \] Removing `GPS end` does not import and does not erase the lines.
- \[ \] Space on a point offers Fly, Delete, and Back. There is no Edit.
- \[ \] Create here writes `GPS:Mark:x:y:z:#FF75C9F1:` in whole meters, and a second create does nothing until the ship moves.
- \[ \] Delete removes only that line.
- \[ \] Fly goes to the point.

## 12 — menu fit

- \[ X\] `[FS_LCD_SETTINGS]` is not the menu. `[FS_menu]` is. `settings` does nothing. `menu` opens it.
- \[X \] `[FS_LCD1]` is not an LCD 1 screen.
- \[ \] Home and Flight keep their text size. A long name shrinks slightly and stays inside the bar.
- \[ \] Adding names does not shrink the rows already on screen.
- \[ \] A long list starts at the top. `S` and `W` reach every name. The title and `Back (C)` stay put.
- \[ \] A tall menu fills with names. A short cockpit shows fewer, still readable.
- \[ \] Scrolling the screen list does not flash LCD 1 or LCD 2.

## 13 — text panels

- \[ \] With the toggle off, the menu and both flight screens stay sprites.
- \[ \] `text` switches to text and back. Echo shows which mode is on.
- \[ \] In text mode the rows run down the panel, not in columns.
- \[ \] The highlighted screen shows the sentence in the middle, and no square. The next row clears it.

## 15 — custom data and toggles

- \[ \] An edited cruise speed and an edited tag survive a recompile, in the script's key order.
- \[ \] A section this script does not own survives, after this script's sections.
- \[ \] A missing key is added. A key that is already there is not reset to the default.
- \[ \] The highlighted screen shows a full background and the whole sentence. No square and no ellipsis.
- \[ \] Toggles scroll. The title and `Back (C)` stay. `A` and `D` flip the highlighted toggle.

## 16 — landing on a grid

- \[ \] Land over open ground reaches the ground and locks the gears.
- \[ \] Land toward a platform uses the distance to the platform and continues into the lock. It does not hover.
- \[ \] Suicide burn toward a platform does the same.

## 17 — dock trigger

- \[ \] A gear in the Dock trigger group is not on the menu list. Locking it enters dock mode while the toggle is already on.
- \[ \] A gear that is not in the group can be tagged from the menu, and locking it enters dock mode.
- \[ \] Removing that tag and locking the gear does not enter dock mode.
- \[ \] Taking a tagged gear out of the group and recompiling leaves the tag in place.

## 18 — saved command and warnings

- \[ \] Start Land and recompile. It is still Land, on the same step.
- \[ \] Reach Idle and recompile. It stays Idle, and the `Command` section is gone.
- \[ \] A `Gps` section with no coordinates does not fly. The warning is `Bad` and `X`. The command stays `Idle`.
- \[ \] Open Flight after a restored Land. Land is highlighted. Selecting it turns the flight off.
- \[ \] Set cruise speed to `abc` and recompile. Echo ends with `Bad` and that key, and the lines above do not jump. The menu has the same row.
- \[ \] Remove the key. Echo and the menu show `No` and the key. Fix it and both warnings disappear, with no blank line left behind.

## 19 — toggles

- \[ \] Set Dock Mode to true in custom data and recompile. The Toggles page shows it on, and opening the menu does not change the file.
- \[ \] Changing another toggle leaves Dock Mode true in the file.
- \[ \] Remove `GPS end` and recompile. The toggles still match the file.

## 20 — home connector

- \[ \] Picking a connector writes the home tag and clears it from the others. Picking it again removes the tag.
- \[ \] Create here with the tag on writes the connector position, in whole meters. With no tag, it writes the remote position.
- \[ \] Fly to GPS with no home tag still stops at `Distance to GPS` and aims the remote.
- \[ \] With the tag, the connector reaches the point, not the remote.
- \[ \] A home arrival with a gear and a connector in range locks the gear and connects. Dock mode stays off.
- \[ \] With no gear, the connector still connects. Out of connector range, the gear still locks and `Connect` is not called.
- \[ \] A normal Land connects nothing.

## 21 — text selection

- \[ \] In text mode the selected row is wrapped in `-`. The marks move with the highlight.
- \[ \] Flight, Numbers, Colors, and a long block list do the same.
- \[ \] Sprites have no `-`. The flight screens have no marks.

## 22 — descent

- \[ \] Suicide burn does not free-fall. Above the cushion it descends faster than Land.
- \[ \] Both reach about 2 m/s for roughly half the ship's height, then lock.
- \[ \] In thicker air an atmo ship may descend faster. An ion ship is commanded slower.
- \[ \] A suicide burn started high does not stop in the thin air and does not fall through the thick air.
- \[ \] A home approach still holds and connects. It does not use the suicide-burn gain.

## 23 — screens

- \[ \] Clear the color keys, set a screen to a green font and a dark red background, and recompile. Text and sprites use that pair, and the keys now hold it.
- \[ \] With the keys already set, the panel colors are ignored. A menu color change survives a recompile.
- \[ \] LCD 1 is the name, the state, and one mass line with `E`. No ship type. `5 t`, `90 Kt`, `11 Mt`.
- \[ \] LCD 2 shows ground and sea on one line, climb with the vertical stop, the forward stop, accel and gravity, and `L Lat V` even while landing.
- \[ \] Under 1000 m is metres. Above that is kilometres.
- \[ \] A sprite fuel bar is green near full, yellow near half, red near 5%. Charging uses the blue shades. The label and the time are outside the bar.
- \[ \] A text screen uses pipes, and `H2` lines up with `Bat`.
- \[ \] Bingo appears only on a GPS or home flight after the ship has left home and has cruised. It rises as you go farther and drops as you come back.
- \[ \] A climb does not move the sample. Orbit, and sitting at home, leave the mark blank, but the text line stays reserved.
- \[ \] Sprites draw the yellow triangle under the bar. Text draws `^ Bingo`.