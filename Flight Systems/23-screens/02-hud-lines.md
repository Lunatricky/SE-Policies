# Pack the flight screens

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `23/02 Pack the flight screens`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `23/02` prefix stays.

Run this after `01-seed-colors.md`. Do not add the fuel bars or the bingo mark here. Hydrogen and batteries stay on their own lines until the next file.

## What is wrong

LCD 1 spends a line on ship type and another on empty mass. LCD 2 splits the altitude, the stops, and the three speeds across more lines than the screen can hold, and the speeds disappear during a landing or a GPS flight.

## Required behavior

LCD 1 shows the grid name, the state, one mass line, then hydrogen and batteries when those tanks exist. The mass line is the loaded mass, two spaces, `E`, and the empty mass. `t` means a metric tonne, which is the kilogram mass divided by 1000. Below 1000 t, round to the nearest tonne. Below 1,000,000 t, round to the nearest thousand and show `Kt`. At 1,000,000 t and above, round to the nearest million and show `Mt`. A ship of 5 t, an empty mass of 90,000 t, and a loaded mass of 11,000,000 t read `5 t`, `90 Kt`, and `11 Mt`.

LCD 2 keeps every value it has now, on fewer lines.

`G 842 m  Sea 12 km`

`Climb -3  StopY 40 m  4 s`

`StopZ 1.2 km  8 s`

`1.4 g  Grav 0.90`

`L 80  Lat -1  V -3`

Below 1000 m, show whole metres. From 1000 m up, show kilometres. Do not invent a second prefix at 1000 km. `L` is longitudinal, the ship's forward speed. `Lat` is lateral, the ship's right speed. `V` is the ship's up speed, not the climb rate. Climb stays the gravity vertical. All three are whole numbers. Sea level is the value already calculated and not drawn. In space, leave out the ground line, the climb line, and gravity.

The speed line stays up during a landing and during a GPS flight. The GPS time, or the time to impact, is an extra line while that flight is running. Stop Z remains the forward stop it is now. Do not present it as a stop in every direction.

## Check

- The obfuscated script is under 100,000 characters.
- LCD 1 shows one mass line with `E`, and no ship type.
- LCD 2 shows ground and sea on one line, and `L Lat V` on one line, including while landing.
- A height under 1000 m is in metres. A larger one is in kilometres.
