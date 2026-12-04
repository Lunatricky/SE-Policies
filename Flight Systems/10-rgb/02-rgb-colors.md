# Store screen colors as RGB

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `10/02 Store screen colors as RGB`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `10/02` prefix stays.

Run this after `01-sibling-nav.md`.

## Required behavior

Delete the color-name dictionary, the `All` string, and the `Available Colors` section. Do not parse names such as `Black`. A value that is not three numbers uses that color's default.

The five `Screen Colors` keys stay. Each value is `R,G,B` with integers from 0 to 255. Defaults are the colors used today: LCD background `0,0,0`, LCD text `255,255,255`, sprite plate `255,255,255`, sprite bar `0,0,0`, sprite text `255,255,255`.

The Colors list has one row per color, then Confirm, Cancel, and Back. Space on a color opens one shared page. That page has R, G, and B. A and D change the highlighted channel by 15, clamped to 0 and 255.

Q and E on that page move to the other four colors. C returns to the Colors list. The draft stays while you are still in Colors.

The page chrome keeps the colors from when Colors was opened, so a bad draft cannot hide the rows. One sample bar uses the draft and its pair: text on its background, the plate behind the sample, the bar behind the sprite text.

Confirm on the Colors list applies all five drafts. Cancel discards them. C from the Colors list, or Q or E from that list to another section, also discards an unconfirmed draft.

Keep the row highlight. Move the lighten-or-darken helper out of the deleted dictionary.

## Check

- Custom data stores `0,0,0` style values. The color-name list is gone.
- A and D change one channel by 15. The sample bar changes. The other rows do not.
- Confirm keeps the color after the menu closes. Cancel puts the old one back.
- E from LCD text opens the sprite plate page without leaving Colors.
