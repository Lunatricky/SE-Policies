# Seed screen colors from the panel

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `23/01 Seed screen colors from the panel`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `23/01` prefix stays.

This replaces the reverted folder 23. Do not add Bingo.

## What is wrong

A missing key in `Screen Colors` becomes black or white, and that pair is written back on the same pass. The color the player already set on the panel is never read.

## Required behavior

When the LCD background, LCD font, sprite background, or sprite font key is missing, do not write the black and white defaults for the missing ones.

Before the first time a tagged surface is painted, read `FontColor` and `BackgroundColor` from the first menu surface. If there is no menu surface, use the first LCD 1 surface. Copy that pair to the LCD colors and to the sprite font and sprite background. The menu plate uses the same background. Then write the keys.

If those keys already exist, do not read the panel. Never read a surface after this script has painted it. A later change in the menu still saves as it does now.

## Check

- The obfuscated script is under 100,000 characters.
- Clear the screen color keys, set a cockpit screen to a green font and a dark red background, and recompile. The text and the sprite menu use that pair, and the keys now hold it.
- Set the keys to a different pair and recompile. The panel colors are ignored.
- Changing a color in the menu still saves, and a second recompile keeps it.
