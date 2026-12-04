# Shared surface shows the menu only while it is open

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Shared surface shows the menu only while it is open`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `01-home-list.md`. A surface may be in the menu list and in the LCD 1 or LCD 2 list at the same time. That happens when a cockpit's `LCD1` or `LCD2` index is the same number as `LCDSettings`. Do not remove it from either list.

## Required behavior

When the menu is closed, paint that surface as LCD 1 or LCD 2 only. Do not paint the menu or the idle flight-command list on it.

When the menu opens, paint the menu on the whole surface. The flight HUD does not draw over it while the menu is open.

When the menu closes, the next draw paints LCD 1 or LCD 2 again. The idle flight-command list must not be the last thing drawn on that surface. `FlightSystemIdle` still draws that list on a surface that is menu-only.

A wide surface that is menu-only, or that is not sharing the same surface with LCD 1 or LCD 2, is unchanged.

## Check

- A cockpit surface whose menu index equals its LCD 1 index shows the LCD 1 HUD while the menu is closed.
- Opening the menu replaces that surface with the menu.
- Closing the menu shows the LCD 1 HUD again, not the flight-command list.
- A surface that is only in the menu list still shows the flight-command list when the menu is closed.
