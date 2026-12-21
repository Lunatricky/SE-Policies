# Cap the row count and keep the old text scale

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `12/02 Cap the row count and keep the old text scale`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `12/02` prefix stays.

The branch was reset past an attempt that locked the scale. Do not build on that attempt. The scale on this branch is the one to keep.

## Required behavior

A line still shrinks a little, the way `FitWidth` does, so a slightly longer string sits inside its bar. It must not shrink so far that it cannot be read. The floor that lets a full list of blocks become tiny is too low. Stop at a scale you can read on a cockpit screen.

The row pitch uses that same scale. It does not shrink because the page was given more lines. A short page does not grow giant bars. Extra lines beyond what fits at that pitch are not drawn. The next file scrolls them into view. This file does not move the selection.

## Check

- Home and Flight use the text size this branch has now. The words sit inside the bars.
- A long block name gets slightly smaller and still fits the bar. It does not spill out, and it does not become a speck.
- Adding more names to a list does not shrink the rows that are already on screen.
