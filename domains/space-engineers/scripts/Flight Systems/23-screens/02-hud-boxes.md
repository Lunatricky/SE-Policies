# Pack the flight screens into boxes

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `23/02 Pack the flight screens into boxes`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `23/02` prefix stays.

Run this after `01-seed-colors.md`. Do not change the fuel rows yet, and do not add Bingo.

One display line is one `string.Format` or one interpolation. Do not add a helper that only appends one number. `Append` and `Math.Round` do not minify.

## What is wrong

LCD 1 spends a line on ship type and another on empty mass. LCD 2 splits values that belong together, and a shared line lets the right-hand value slide when the left-hand text changes length. The three speeds disappear during a landing or a GPS flight.

## Required behavior

On a sprite screen, a packed row is two or three boxes. The split is a fraction of the row width. It does not depend on the length of the text. Leave a gap so the boxes do not touch. The menu stays one box per row.

On a text screen, pad the left field of each packed line to a fixed width so the right field starts on the same character. The sprite font is `DEBUG`, which is monospace. A proportional font will still drift.

LCD 1 shows the grid name, the state, then one mass row. The left box is the loaded mass. The right box is `E` and the empty mass. `t` is a metric tonne, the kilogram mass divided by 1000. Below 1000 t, round to the nearest tonne. Below 1,000,000 t, round to the nearest thousand and show `Kt`. At 1,000,000 t and above, round to the nearest million and show `Mt`. There is no ship type.

LCD 2 keeps every value it has now.

- Ground and sea, in two boxes. Below 1000 m, show whole metres. From 1000 m up, show kilometres. Do not add a second prefix at 1000 km. Sea level is the value already calculated.
- Climb and the vertical stop, in two boxes.
- The forward stop. It stays the ship's forward stop. Do not present it as a stop in every direction.
- Accel and gravity, in two boxes.
- `L`, `Lat`, and `V`, in three equal boxes, as whole numbers. `L` is longitudinal, the ship's forward speed. `Lat` is lateral, the ship's right speed. `V` is the ship's up speed, not the climb rate.

In space, leave out the ground row, the climb row, and gravity. The speed row stays up during a landing and during a GPS flight. The GPS time, or the time to impact, is its own line while that flight is running.

## Check

- The obfuscated script is under 100,000 characters.
- LCD 1 shows one mass row with `E`, and no ship type. A short mass does not push `E` to a new place on a sprite screen.
- LCD 2 shows ground and sea in two boxes, and `L Lat V` in three, including while landing.
- A height under 1000 m is in metres. A larger one is in kilometres.
