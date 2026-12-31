# Draw the fuel bars

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `23/03 Draw the fuel bars`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `23/03` prefix stays.

Run this after `02-hud-boxes.md`. Do not add a Bingo mark, a triangle, or the word Bingo.

## What is wrong

Hydrogen and batteries are a percent and a time on the warning color. A colored word is unreadable when the font is close to that color, and the percent is hard to read while flying.

## Required behavior

The label and the time are one row. On a sprite screen that row is two boxes: the label on the left, the time on the right. The time does not move when the label changes. The row under it is only the bar, the full width, with no text on the rectangle.

A text screen cannot draw the boxes. Pad the label to three characters so `H2` lines up with `Bat`, then the time. The next line is eight characters, pipes for the filled part and spaces for the rest.

```text
H2   12m
||||
Bat  4h
||||||
```

The fill width is the percent. There is no warning color from full down to 25%. Orange from 25% to 10%. Red from 10% to 5%. At 5% and below, gray when the background is black, and black on any other background. While the tank is charging, the bar is blue at every level. The width is the amount. The blue is only the charging.

A missing tank omits both of its lines.

## Check

- The obfuscated script is under 100,000 characters.
- A sprite screen shows no warning color near full, an orange bar near 20%, a red bar near 8%, and a gray or black bar below 5%. The label and the time are outside the bar.
- While charging, the bar is blue at a high level and at a low level.
- A text screen shows the time on one line and the pipes on the next, and the two pipe lines start in the same column.
