# Mark the fuel to get home

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `23/04 Mark the fuel to get home`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `23/04` prefix stays.

Run this after `03-fuel-bars.md`.

## What is wrong

Nothing on the fuel bar says whether the ship can still reach home.

## Required behavior

Show Bingo only when a home point is set, the ship has left that point, and the running flight is fly to GPS or fly home. Any other flight leaves the mark blank.

The quantity is the cruise burn, times the current distance to that home point divided by cruise speed, plus the reserve that must still be in the tank on arrival. The reserve is the minimum fuel already set. On a planet the distance is the arc, not a line through the ground.

Sample the cruise burn while the ship is actually cruising and that tank is draining. Do not sample a climb or a landing burn, and do not use the live rate from the current tick. Until a sample exists, draw no mark. Hydrogen and batteries are separate. A tank that does not drain in cruise gets no mark.

The mark climbs as the ship gets farther from home and drops as it gets closer. It does not care how far the ship has already traveled.

On a sprite screen, draw a yellow triangle under the bar, pointing up at that level. It stays in the empty bottom of the row from the previous file, so the row does not grow. No text goes on the bar. The triangle is drawn only while Bingo is showing.

On a text screen, keep a line under each gauge that exists, even while it is blank, so the rows do not jump. When Bingo is showing, that line is `^ Bingo`, and the `^` is in the same column as the level on the eight-character bar. There is no `B` in the bar.

```text
H2  ||||||||  40m
       ^ Bingo
Bat ||||||    12m
         ^ Bingo
```

The first mark is inside the fuel. The second is past it, so the return costs more than what is left. A missing tank still omits its gauge and its line.

## Check

- The obfuscated script is under 100,000 characters.
- Cruise away from home on a GPS flight. The mark appears and moves toward full as the distance grows. Fly back toward home and it drops.
- A climb does not move the sample. With no cruise sample, the mark stays blank and the text line is still reserved.
- Orbit, or a ship sitting at home, does not show the mark.
- A sprite screen draws the yellow triangle under the bar. A text screen draws `^ Bingo` under the pipes.
