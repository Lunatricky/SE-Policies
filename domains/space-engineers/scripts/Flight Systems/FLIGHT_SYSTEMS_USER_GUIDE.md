# Flight Systems — User Guide

Based on branch **`dock-land`** of `Lunatricky/FlightSystems`.  
This is what the script can do today and how to use it.

---

## What it is

Flight Systems is a Space Engineers programmable-block script that flies the ship for you. It uses the grid’s thrusters, gyros, and a reference remote control (or cockpit) to:

- Hold a cruise speed
- Climb to orbit
- Circumnavigate a planet at a set altitude
- Fly to a GPS waypoint and land
- Auto-land (vertical or suicide burn)
- Glide to the surface
- Dock (batteries, tanks, thrusters, antennas)

It also draws status on LCDs / cockpit screens and has an in-cockpit settings menu.

---

## Setup

### Required blocks

- One **programmable block** with the script.
- One **reference controller** (remote control or cockpit). Tag its name or Custom Data with the controller tag (default `[FS_reference]`).
- Thrusters and gyros on the same construct.

### Optional tags (name or Custom Data)

| Tag | Default | Purpose |
|---|---|---|
| Controller | `[FS_reference]` | The ship’s main remote / cockpit |
| LCD 1 | `[FS_LCD1]` | Status HUD (name, state, mass, fuel, battery) |
| LCD 2 | `[FS_LCD2]` | Flight HUD (AGL, speeds, ETA, stops) |
| LCD Settings | `[FS_LCD_SETTINGS]` | Settings / GPS menu |
| Cockpit | `[FS_COCKPIT]` | Cockpit surfaces used for sprites |
| Ignore | `[FS_ignore]` | Blocks the script should skip |
| Override Blocks | `[FS_override]` | Extra blocks to enable/disable with the ship |
| Ray Camera | `[FS_RAY]` | Camera used for forward terrain ray |
| Backup battery | `[FS_backup]` | (Turn the feature off with the `Backup Battery=false` toggle.) Battery kept in auto / recharge as needed; turned off while docked by gear only (no connected connector) so it stays as a reserve, and turned back on when undocked or connected |
| Dock Port | `[FS_dock]` | Connector used when this ship is a mothership |
| Dock Group | `Flight Systems` | Group name for dock-related blocks |

Put the tag in the block’s **Custom Name** or **Custom Data**.

### LCD surfaces

- Tag panels with `[FS_LCD1]`, `[FS_LCD2]`, or `[FS_LCD_SETTINGS]`.
- Cockpit screens can be included with the cockpit tag; the script paints all surfaces on tagged providers.
- **Choosing screens in the menu** (Screens page): pick LCD 1, LCD 2 or Menu, then a surface. A text panel gets the matching LCD tag. A cockpit gets the cockpit tag (`[FS_COCKPIT]`) and the surface index in its Custom Data. The name is written only when the tag is missing, and the menu stays open and keeps drawing on your seat. While you browse, the selected surface shows "Press space to select this screen". When you move on, go Back, pick, or close the menu, that surface gets its previous content back (or an empty frame if it was a script surface).
- Colors come from the **Screen Colors** section of the PB Custom Data (or the settings menu).

---

## Running commands

Send text to the programmable block (toolbar, chat, or Run).

| Command | What it does |
|---|---|
| `cruise` | Toggle cruise control at the cruise speed |
| `cruise 150` | Cruise at 150 m/s (overrides INI for this run) |
| `orbit` | Climb to orbit (space ships) |
| `cnav` | Circumnavigate at the safe altitude |
| `glide` | Glide toward the surface |
| `land` | Vertical auto-land |
| `sburn` | Suicide-burn landing |
| `gps GPS:name:x:y:z:` | Fly to that GPS |
| `abort` | Stop the current flight mode |
| `idle` | Same idea — return to idle |
| `reload` | Rebuild the grid context (blocks, thrusters, LCDs) |
| `dock` | Dock / undock toggle (see Dock mode below): connects and locks the tagged dock blocks, or undocks and releases them |
| `dock confirm` | Confirm a dock or low power/fuel undock warning |
| `dock cancel` | Cancel the warning |
| `settings` | Open / close the settings menu (needs a cockpit or already docked) |

Most flight commands toggle. Sending the same command again while that mode is on aborts it.

---

## Flight modes

### Cruise

Holds forward speed at the cruise value (or the number you passed).  
Uses the cruise PID. Stops if you leave the gravity well when that option is active.

### Orbit

Climbs until out of gravity, then aborts.  
Not offered on pure atmospheric ships.

### Circumnavigate (CNav)

Flies level at the **Cnav Altitude** (safe altitude).  
If you are below that altitude it climbs first.  
Needs gravity; aborts in space.

### Glide

Cruises while descending. If altitude gets too low it switches to Land.

### Fly to GPS

1. Align to gravity (or to the target in space).
2. Aim the nose at the GPS on the horizon.
3. Cruise toward it. Climbs if altitude is below safe or the forward ray sees terrain.
4. When close (Distance to GPS + stop distance) it hands off to **Land** if there is gravity.

You can also pick a saved GPS from the settings menu (see below).

### Vertical land (Land)

Phases: Align → Drop → Cushion → Lock gear.  
Needs gravity.  
When the gear locks and **Dock Mode** is allowed, it can enter dock mode automatically (dock-land behavior).

### Suicide burn (SBurn)

Same phase idea as Land, but timed for a high-speed burn.  
Does **not** enter dock mode when the gear locks.

### Low fuel

If **Low Fuel Auto Land** is on and fuel is below Minimum Fuel:

- In strong gravity → Land
- In weak gravity → Orbit

---

## Dock mode

Dock mode turns thrusters / gyros / antennas off (or limited), stockpiles tanks, and charges batteries when a connector is connected.

### Automatic

If **Dock Mode** is enabled in settings and a connector is safely connected (two consecutive safe checks), the script enters dock mode.  
A magnetic plate near the ground is treated as a tug, not a dock.

### Manual (`dock` toggles)

**Not in dock mode:**

1. Run `dock`. The script connects every dock trigger connector that is Connectable and locks every tagged dock gear that is ready to lock (the Dock trigger group, or the trigger tag line).  
2. If something connected or locked, dock mode starts after a few ticks, once the connector status is real. Connected connector: batteries charge. Gear lock only: the backup battery is turned off as a reserve.  
3. If nothing could connect or lock, the old behavior applies. A warning screen appears on the LCDs. With more than one cockpit, use **W/S** to highlight Confirm / Cancel and **Space**, or run `dock confirm`. **Q**, **C** or `dock cancel` aborts. Triple-`dock` within a short window also enters immediately.  
4. A dock entered this way is not latched. If you disconnect by hand, the normal auto-detect leaves dock mode.

**In dock mode:**

1. Run `dock`. If main battery power or hydrogen is below **Minimum accepted fuel** (the same Params value Low Fuel Auto Land uses, 20 % by default; the backup battery is not counted), the LCDs show UNDOCK WARNING with "Low power", "Low fuel" or "Low power and fuel". Run `dock confirm` to undock anyway, or `dock cancel`. With more than one cockpit, the warning takes the seat keys like the dock warning: **W/S** and **Space** choose Confirm / Cancel, and **Q** or **C** cancels.  
2. The undock routine runs first: thrusters, gyros and dampeners on, tanks off stockpile, main batteries Auto, backup battery on and Recharge.  
3. On the next tick the script disconnects the tagged dock connectors and unlocks the tagged dock gears. Untagged blocks are never released. Dock gears are unlocked with Autolock off so they do not grab again, and Autolock is turned back on once the gears are clear of the ground.

Leaving dock sets a short suppress so it does not immediately re-enter from the same connector.

### Mothership

Turn **Mothership** on and set **Dock Port** to a connector tag.  
The script warns if mothership is on but no dock port is assigned.

---

## Settings menu

Open with `settings` (needs a cockpit or the ship already docked).  
The menu appears on screens tagged `[FS_LCD_SETTINGS]`.
While you sit in a cockpit and use the menu, the programmable block's large screen shows the same menu and updates as you move through it. When the menu closes, that screen goes back to its normal content.

### Controls (while in a cockpit)

| Key | Action |
|---|---|
| W / S | Move selection |
| A / D | Toggle the selected option (page 2) or change a number (page 3) |
| Q / E | Previous / next page |
| Space | Activate the selected row (start a mode, open GPS, close) |
| C | Leave the current page: back one level, or close the menu from the home list. C always exits any menu or input page. |

### Pages

1. **Flight Systems** — start / stop Cruise, Orbit, CNav, Land, Glide, SBurn, or open Fly to GPS.
2. **Toggles** — Flight Systems on/off, Analog Throttle, Low Fuel Auto Land, Dock Mode, Mothership, Dock Port, Control Antennas, Rename Subgrids, Change Screen Colors, Keep LCD Transparency.
3. **Params** — Max Speed, Cruise Speed, Cnav Altitude, Distance to GPS, Minimum Fuel.

Close by selecting the top row and pressing Space, or by running `settings` again.

---

## GPS menu

From page 1 of settings, select **Fly to GPS** and press Space.

You can:

- Browse saved waypoints
- Fly to the selected one
- Add the current position
- Edit tags (type, planet, region, ore, station, faction)
- Delete

Waypoints are stored in the programmable block’s **Storage** (not Custom Data), so a long list does not bloat the INI.

Name format is built from the tags (type, planet, region, etc.). Copies get “ 2”, “ 3”, …

---

## INI (Custom Data)

The script rewrites the PB Custom Data as an INI. Main sections:

### Toggles

- Flight Systems
- Analog Throtle
- Low Fuel Auto Land
- Dock Mode
- Mothership
- Control Antennas
- Rename Subgrids
- Change Screen Colors
- Keep LCD Transparency
- Backup Battery (default true). When false there is no backup battery: nothing is picked or renamed, every battery is a main, and the backup routines are skipped. With no backup, docking on a connector does not force the main batteries to Recharge.

### Names & Tags

Grid Name, Dock Group, Controller, Override Blocks, Ignore, LCD 1 / 2 / Settings, Cockpit, Ray Camera, Backup battery, Dock Port.

### Params

Max Speed, Cruise Speed, Cnav Altitude, Distance to GPS, Minimum Fuel.

### Screen Colors

LCD Background Color, LCD Font Color, Sprite Menu Color, Sprite Background Color, Sprite Font Color.  
Available color names are listed in the INI.

Edit values in the terminal or through the settings menu. Do not put the GPS list in Custom Data.

---

## LCD displays

- **LCD 1** — grid name (if not a default “Grid” name), ship type, current state, mass, hydrogen, battery.
- **LCD 2** — altitude, climb rate, stop distances, velocities, ETA / time-to-impact when relevant.
- **Settings LCD** — the menu above, or the idle flight list when settings is closed.
- **PB second screen** — the programmable block's second surface (the keyboard) shows only the H2 and battery bars, the same as on LCD 1. If the PB is tagged for LCD 1, LCD 2 or the menu, it shows that instead.
- Wide panels can show more than one stack side by side. Small cockpit screens get the same content scaled down.

Colors follow the Screen Colors section. Transparent LCDs (name contains “transparent” and the toggle is on) skip the solid menu fill.

---

## Other behaviors

- **Analog Throttle** — while idle, W/S on the occupied controller nudges forward thrust override. Brakes are killed when forward thrust is positive.
- **Control Antennas** — turns all but one antenna off.
- **Rename Subgrids** — renames connected grids when you give the main grid a non-default name.
- **Change Screen Colors** — applies the LCD / sprite colors to surfaces on reload.
- **Forward ray** — optional camera tagged `[FS_RAY]` is used during climb / GPS to detect terrain ahead and boost climb.
- **Ship type** — detected from thrusters (Atmo / Space / Interplanetary). Some rows (Orbit) are hidden on atmo ships.

---

## Quick start

1. Tag a remote control `[FS_reference]`.
2. Tag at least one LCD `[FS_LCD1]` and one `[FS_LCD_SETTINGS]`.
3. Compile the script. It writes the INI into the PB Custom Data.
4. Sit in a cockpit and run `settings` to set cruise speed, safe altitude, and toggles.
5. Run `cruise`, `cnav`, `land`, or open Fly to GPS from the menu.

---

## Notes

- All flight modes turn dampeners on.
- Abort / the same command again stops the mode and resets thrusters / gyros.
- GPS arrival in gravity always hands off to Land (dock-land can then enter dock if enabled).
- The script is built for MDK minify; enum names are not shown on LCDs — labels are mapped in code.
