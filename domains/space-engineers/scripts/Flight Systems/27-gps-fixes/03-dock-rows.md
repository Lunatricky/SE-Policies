# Open the dock row that is drawn

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/03 Open the dock row that is drawn`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/03` prefix stays.

Run this after `02-bad-custom-data.md`.

## What is wrong

The dock page draws Home connector on row 3 and Landing pad connectors on row 4. The click still opens the pad list for row 3 and the home connector for row 4.

## Required behavior

The row that says Home connector opens the home connector. The row that says Landing pad connectors opens the pad list. Do not swap the labels. Gears stay row 1. Trigger connectors stay row 2. Back stays last.

## Check

- Select Home connector. The list is connectors, and choosing one sets the home tag.
- Select Landing pad connectors. The list is the pad connectors, not the home connector.
