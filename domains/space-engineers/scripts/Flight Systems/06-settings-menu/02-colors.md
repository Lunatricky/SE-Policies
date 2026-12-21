# Add a screen colors menu

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Add a screen colors menu`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `01-home-list.md`.

## Required behavior

Add a Colors row to the home list, above Close. Space opens one nested screen on the same settings surfaces. Q or the Close row on that screen returns to the home list. Q does not change pages.

The rows are the five keys already in `Screen Colors`:

- LCD Background Color
- LCD Font Color
- Sprite Menu Color
- Sprite Background Color
- Sprite Font Color
- Close

A and D cycle the highlighted color through `Available Colors`. Do not add a red, green, and blue editor. W and S move the highlight and wrap onto Close.

The toggle `Change Screen Colors` stays on the Toggles list. This screen only picks the colors. Writing a color uses the existing ini update. The menu stays open.

## Check

- Home shows Colors above Close.
- A and D on Sprite Font Color change it to the next and previous name in `Available Colors`. The programmable block custom data shows that name.
- Q and Space on Close return to the home list. The menu does not close.
