# Make the selected-screen text readable

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `15/02 Make the selected-screen text readable`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `15/02` prefix stays.

The square and the sentence are the same color, and the sentence is cut to `Press space to....`. This replaces that draw. Do not add a new text path.

## Required behavior

No square. One sprite covers the visible area in the sprite background color. The sentence is the sprite font color, centered across and down.

The whole sentence is visible. Use two lines when one line does not fit: `Press space to` and `select this screen`. Do not add an ellipsis. Do not shrink the text below a size that can be read on a cockpit screen.

Only the highlighted screen shows it. Moving the highlight clears the previous screen. The text-panel toggle is unchanged.

## Check

- The highlighted screen has a full background and both parts of the sentence. No square. No ellipsis.
- The words are readable on a white font with a dark background.
- The next row clears the previous screen.
