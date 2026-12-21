# GPS Manager — allowed name parts

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `28/02 Allowed name parts`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `28/02` prefix stays.

Run this after `01-storage-manager.md`.

## What is wrong

The old tag system (type, planet, region, ore, faction, station) let the player build any combination. Many of those names were meaningless (`Ore:Base`, free-form garbage, faction on a rock). The plain-point simplification removed the tags entirely, so the player can only rename by editing Storage by hand.

## Required behavior

A GPS name is built from a small set of allowed parts. The player picks the parts from the menu; the script assembles the final name. Free text is limited to a short optional suffix.

Allowed parts (hard-coded lists, no free entry for these):

| Part | Values | When allowed |
|------|--------|--------------|
| Type | Base, Mine, Ore, Station, Ship, Wreck, Beacon, Landing, Custom | Always |
| Planet | EarthLike, Mars, Alien, Pertam, Triton, Moon, Europa, Space | Always (Space when gravity is 0) |
| Ore | Iron, Nickel, Cobalt, Silicon, Silver, Gold, Platinum, Uranium, Magnesium, Stone, Ice | Only when Type is Mine or Ore |
| Suffix | 1–12 characters, letters/numbers/space/hyphen only | Always, optional |

Rules that must be enforced before a name is accepted:

- Type is required.
- Ore is required when Type is Mine or Ore; forbidden otherwise.
- Planet is required.
- Suffix is optional. Strip leading/trailing spaces. Reject empty after strip if the player typed only spaces.
- The final name is `Type Planet` or `Type Planet Ore` or `Type Planet Ore Suffix` (spaces between parts). Duplicate names get ` 2`, ` 3`, etc.
- Reject any other combination. Do not store a name that fails the rules.

Store only the finished vanilla GPS line (name + position + color). Do not store the individual parts separately. On load, parse the name back into parts only for the edit menu; if a name does not match the pattern, show it as Custom and let the player rebuild it.

## Check

- Create a Mine on EarthLike with Iron. Name is `Mine EarthLike Iron`.
- Try to set Ore on a Base. The option is not offered.
- Try a suffix with punctuation. It is rejected.
- Two points with the same parts become `Mine EarthLike Iron` and `Mine EarthLike Iron 2`.
- A hand-edited name that does not match the pattern still loads and can be rebuilt from the menu.
