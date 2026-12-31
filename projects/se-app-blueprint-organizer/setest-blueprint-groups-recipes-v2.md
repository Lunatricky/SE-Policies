# SETest Blueprint & Multi-Script Ideas

Design notes for extending SETest (or a companion tool) to handle multi-script groups, blueprint families/versions, metadata, and script setup recipes.

## 1. Multi-script groups

Scripts that work together (MotherShip + MissileGuidance + TargetControl, or any set that uses arguments/IGC) should be testable as a unit while remaining separate MDK projects.

### Group definition
A lightweight group manifest (in `settings.json`, a `groups.json`, or a folder of group files):

```json
{
  "code": "MSL",
  "name": "Missile System",
  "members": ["MS", "MG", "TC"],
  "notes": "MotherShip + MissileGuidance + TargetControl"
}
```

- Each member stays a normal project with its own `setest.json` and short `code`.
- UI shows both individual projects and groups.
- Group push deploys every member�s current script into the matching tagged programmable blocks in the blueprint.
- Watcher monitors all members of an open group and pushes the whole group on any change.
- Later test definitions (Check/Unit/History) can live at the group level.

### Blueprint naming
- Keep `TEST-<code>-<setup>` for single-script blueprints.
- Also support `TEST-<groupcode>-<setup>` (e.g. `TEST-MSL-Salvo`) for multi-script grids.
- A blueprint can contain multiple PBs with different `pbTag`s; the tool matches and deploys accordingly.

## 2. Blueprint metadata sidecar

Do not rely only on the blueprint folder name for identity, family, or tags. Put a small file inside the blueprint folder (next to `bp.sbc`).

### Suggested file: `setest.json` (or `se-meta.json`)
```json
{
  "family": "Missile-Salvo",
  "version": "2026-12-06-a",
  "canonical": true,
  "scripts": ["MS", "MG", "TC"],
  "tags": ["test", "missile", "igc"],
  "notes": "Verified ring hold + SilentGo",
  "created": "2026-12-06T22:30:00Z",
  "source": "TEST-MSL-Salvo"
}
```

- `family` groups versions of the same logical blueprint.
- `scripts` lists the project codes that belong in it.
- `canonical` / keep marks the version to retain.
- `tags` are free-form for filtering.
- Written on �Make test copy� or first push; ignored by the game.

### App operations on the sidecar
- Create automatically on copy/push (pre-filled from the selected group or codes).
- Edit in the UI (family, tags as chips, scripts as multi-select of open projects, canonical checkbox, notes).
- Bulk updates across a family (�add tag �verified��, �set this one canonical and clear the others�).
- Safe write-back: only the sidecar is rewritten; previous version backed up in the existing `_setest-backup` folder.
- Indexer reads the sidecar when present and falls back to name-based heuristics when it is missing.

## 3. Blueprint version / family management

Use the existing blueprint index plus the sidecar to manage older copies.

- Group blueprints into families (by sidecar `family`, or by stripping common suffixes from names when no sidecar exists).
- Show versions sorted by date/size with a clear canonical marker.
- Actions: �Keep newest�, �Keep selected�, �Delete older than��, �Show only kept�.
- All destructive actions go through the existing backup folder.
- Optional: auto-suggest cleanup when a family exceeds N copies or a certain age.

## 4. Script setup recipes (bare minimum / advanced)

Each script (or group) can ship a recipe that describes the minimum blocks, groups, and Custom Data needed for a working test, plus optional more advanced setups. The app reads the recipe and can apply it to a blueprint.

### Recipe location
- Next to the script�s `setest.json`, e.g. `setups/` folder or a `recipes.json`.
- Or a single `recipe.json` per project with named setups.

### Example recipe structure
```json
{
  "bare": {
    "description": "Minimum to launch and guide one missile",
    "blocks": [
      { "type": "ProgrammableBlock", "name": "PB [MS]", "tag": "[MS]" },
      { "type": "ProgrammableBlock", "name": "PB [MG]", "tag": "[MG]" },
      { "type": "Camera", "name": "Fire Control", "group": "Fire Control" }
    ],
    "groups": ["Fire Control", "Missile 1"],
    "customData": {
      "PB [MS]": "[MotherShip]\nHoldRadius=200\n..."
    },
    "notes": "Projector + welders assumed present on the grid"
  },
  "advanced": {
    "description": "Full salvo with TargetControl menu",
    "blocks": [ "... more blocks ..." ],
    "groups": ["..."],
    "customData": { "...": "..." }
  }
}
```

### What the app does with a recipe
- On �Make test copy� or a new �Apply setup� / �Check setup� action, offer the available recipes (bare / advanced / custom).
- Scan the blueprint�s grids for every required block, group, and tag listed in the recipe.
- **Warn clearly about anything missing** (e.g. �Missing: Camera in group �Fire Control��, �No PB tagged [MG]�, �Group �Missile 1� not found�). Distinguish required (bare) vs optional/recommended (advanced).
- Still allow the rest of the setup to be applied (Custom Data, tags, sidecar) even when blocks are missing, so the user can finish the grid in-game and re-check.
- Write the suggested Custom Data into the correct programmable blocks.
- Tag the PBs with the correct `pbTag`s.
- Write/update the blueprint sidecar with the family, scripts, and tags from the recipe.
- For groups, the recipe can span multiple scripts and describe the combined layout.
- Optional later: attempt to create missing blocks/groups where the blueprint format allows it.

### Practical limits
- The app cannot freely create arbitrary blocks inside an existing blueprint�s `bp.sbc` without careful XML work (or by starting from a template blueprint).
- First version focuses on **verification and warnings** for missing blocks/groups/tags, plus writing Custom Data, tags, and the sidecar.
- Later version can attempt deeper structural updates (adding blocks) if desired.

## 5. Suggested first implementation slice

1. Sidecar file (`setest.json` inside blueprint) with family, scripts, tags, canonical, notes.
2. Read/write/edit the sidecar in the UI.
3. Family view in the blueprint picker + �keep this / delete older�.
4. Group definition that lists member codes.
5. Group-aware push and watcher.
6. Recipe file per script/group + �Apply setup� / �Check setup� that warns about missing blocks, writes Custom Data, tags, and sidecar (structural block creation as a later step).

## 6. Open questions

- Prefer groups defined in a central `groups.json` or as optional fields inside each project�s `setest.json`?
- Should recipes live in the script repo (so they travel with the code) or in SETest�s own data?
- How aggressive should �Apply setup� be on the first version (metadata + Custom Data only, vs. attempting to add blocks)?
- Any other fields that should be in the blueprint sidecar from day one?

---

## 7. Locked redesign decisions (2026-12-07)

Earlier sections that assumed dedicated Test blueprints, `TEST-` naming, or a special Test folder are superseded by the following.

### Focus
Primary purpose is blueprint organization, script updates, projection cleaning, duplicate management, Workshop preparation, inventory, and statistics.  
Testing is a secondary, filtered view over the same blueprint library.

### Sidecar (`setest.json` inside each blueprint folder)
- Source of truth for family, tags, scripts, canonical flag, notes, version stamp.
- Travels with the folder on any move/copy.
- `source` stores the source blueprint's folder path relative to `local` (e.g. `Missiles/TEST-MSL-Salvo`), not just its name, so moving or nesting folders that leaves two blueprints with the same name does not break the reference. When the app moves or renames a blueprint folder, it updates any `source` paths that point at it.
- Tags are exact project codes (`MS`, `MSL`, `FS`, �).
- A blueprint may have multiple tags and therefore appears for several scripts/groups.
- User can add/remove tags freely in the UI.

### Testing model
Any blueprint that contains a matching exact project-code tag appears in the test picker for that script or group.  
No dedicated Test folder, no forced naming.

**Single backup policy:** every write action (Update scripts, Apply recipe, and any other action that edits a blueprint) takes a snapshot into the hidden `.history` folder before making changes. There is no separate test-backup policy.

When a tagged blueprint is selected the user chooses one of three separate actions:

- **Update scripts** � push the current local script builds into the matching programmable blocks (preserve Custom Data).
  - Optional: clear the script's own Custom Data sections (owned sections only) before writing.
  - Optional: full Custom Data wipe (explicit opt-in, backed up first).
  - Before writing, saves every existing Custom Data section the script owns (per the ownership list in its `setest.json`), then writes the new implementation.
  - Custom Data merge for owned keys: a key that did not exist before gets the INI default; a key that already exists keeps the player's value, even if it differs from the default. Only missing keys are filled.
  - Key order: owned keys keep the order they had in the previous version of the script's section when it exists; new keys are appended at the end. For human readability only, not a functional requirement.
  - Restores automatically if its post-push checks fail: the saved owned Custom Data sections are the restore source for Custom Data, alongside the blueprint backup for everything else. Backup restore lives only here, not in Verify / Static test.
- **Apply recipe** � write a setup from the script�s recipe; report missing blocks/groups.
  - **Minimal**: the minimum required items for the script to run.
  - **Full**: everything needed for all features to work.
  - **Named setups** (e.g. Docking): Minimal plus the extra optional items for one feature.
- **Test (static)** � pre-run smoke-test only:
  - Tagged PBs contain a script
  - Required groups exist
  - Missing blocks reported against the recipe
  - Optional INI validation: on a fresh script install, the INI's default values appear in Custom Data. If Custom Data already existed from a prior install, the player's existing values win and may differ from the defaults; those are not flagged as errors.  
  No game launch.

- **Runtime Test** � separate post-run / file-based action that preserves the current SETest validations:
  - Post-push stamp, script content, and tag checks (report only; never restores a backup)
  - Recipe-driven setup compliance (required blocks, groups, Custom Data sections)
  - Custom Data sections that belong to another script are flagged as problems for manual review; never auto-wiped or cleared (each script only clears its own owned sections)
  - Sidecar (`setest-bp.json`) updates and integrity (push history, tested flag, family, tags, scripts)
  - Recursive handling of projected grids
  - Round-trip integrity checks  
  Expectations come straight from the recipe's existing required and optional items; there is no separate `"runtime"` section.  
  Independent of the Update scripts action.  
  Unit/History tests remain placeholders.

### Folder organization
- App recursively indexes all nested folders under `%AppData%\SpaceEngineers\Blueprints\local\`.
- Arbitrary nesting depth is supported.
- User can create organizational folders and move / copy / delete blueprint folders into and across them.
- These are real directories on disk that the game already displays.

### Backups
- Single compressed archive store in a hidden `.history` folder next to `local`, i.e. `%AppData%\SpaceEngineers\Blueprints\.history`: beside `local`, outside the folder the game lists, so the game never shows it.
- The blueprint indexer skips `.history` and any leftover `_setest-backup` folders.
- Compression: call `7z.exe` if present, otherwise fall back to built-in Zip.
- Retention: the 1-2 most recent snapshots per family (not per blueprint).
- Snapshots are always stored compressed (7-Zip or Zip) so they stay small even for large blueprints such as the 127 MB Nau one.
- When deleting duplicates the user selects which blueprints to keep; a backup of the most recent is always retained so no grid is left with zero copies.
- No delete guards: canonical blueprints, blueprints named as another's `source`, and the last version of a family can all be deleted. The per-family snapshots in `.history` are the safety net, so at least one copy of the grid survives. Deleting counts as a write action, so it snapshots first.

### Duplicate detection
- Exact grid hash = duplicate. The hash ignores block names, ownership and position, so blueprints that differ only in those still count as exact duplicates.
- Near-duplicate: name similarity is the gate. Only blueprints with similar names are compared; among those, block counts within 10 % of each other = near-duplicate. If names are not similar, the check does not apply at all.
  - "Similar names": strip version suffixes from each blueprint name (V2-style versions, dates, "copy", and the game's underscore-number suffixes such as `_1`, `_2` and nested ones like `_1_1` that appear when pasting and re-saving). Two names are similar when what remains matches.

### Git branching
- `legacy-test-runner`: preserves the current master (the old test-runner app) as-is. Note master is no longer test-only; it already has groups, recipes and families.
- `bp-organizer`: all new SE Blueprint Organizer development happens here.
- Master is not overwritten.

### Still wanted from earlier design
- Recipes and missing-block warnings.
- Nested-projection cleaner + projector list/clear.
- Blueprint comparison.
- Script inventory.
- Workshop preparation and version stamping: thumbnails, version stamps and a ready-to-publish folder only. No upload through Steam; the user publishes from the game.
- Thumbnail tools and size/block-count statistics.
- Limited compressed history.


---

## 8. Verify split decision (2026-12-07)

Decided by the user on a call. Supersedes the "Runtime Test" / "Verify" wording above where they conflict.

- **Static test and runtime test are two separate test types.**
- **Static test**: read-only inspection of the blueprint files on disk (names, tags, structure) after a push. This is the file check the updated docs currently call Verify.
- **Runtime test** (name undecided): manual only. A person launches the game, loads the blueprint, runs the script, then the game files or a newly saved blueprint are checked. Not automated and not a gate on every push; it is an on-demand sanity check before publishing a blueprint.
- **The pre-push Static check already in the docs stays separate** from the new Static test; they are not merged.
- **Custom Data clearing moved to Update scripts** (confirmed by the user on the call): owned-section clearing and the optional full wipe write to files, so they are removed from the Verify / Static test list, which stays read-only.
- **No backup restore in Verify / Static test** (confirmed by the user on the call): it only reports problems; restoring a backup on failed checks stays with Update scripts.
- **No recipe "runtime" section** (confirmed by the user on the call): "recipe" for Verify / Static test means the required and optional items already defined in recipe.json.
- **Other scripts' Custom Data sections are flagged, never cleared** (confirmed by the user on the call): Verify / Static test reports them for manual review; each script only clears its own owned sections.
- **Recipe setups are Minimal, Full and named setups** (confirmed by the user on the call): replaces "bare or advanced"; named setups like Docking add optional items on top of Minimal.
- **INI validation checks defaults only on a fresh install** (confirmed by the user on the call): existing player values from a prior install take precedence and are never flagged.
- **Update scripts saves owned Custom Data sections before pushing** (proposed by the user on the call): that saved copy is the Custom Data restore source if the push's checks fail; complements the blueprint backup restore.
- **Push merges Custom Data by filling only missing owned keys** (the user's refinement on the call): missing keys get the INI default; existing player values are never overwritten.
- **Stable Custom Data key order** (requested by the user on the call): previous key order is preserved and new keys are appended, for readability only.
- **OPEN: the optional "clear the script's own Custom Data sections before writing" step** conflicts with the merge rule that keeps player values. Undecided: drop it, or keep it as an explicit reset-to-defaults toggle.
- **Every write snapshots to .history first** (confirmed by the user on the call): Update scripts, Apply recipe and any other blueprint edit; this is the single backup policy.
- **.history sits beside local, at Blueprints\.history** (confirmed by the user on the call): the game never lists it, and the indexer skips it and any leftover _setest-backup folders.
- **Snapshots are stored compressed** (confirmed on the call): 7-Zip or Zip, so even the 127 MB Nau blueprint stays small.
- **Snapshot retention is per family** (decided by the user on the call): keep the 1-2 most recent snapshots per family, not per blueprint.
- **Delete guards dropped** (decided by the user on the call): canonical, source and last-of-family blueprints are no longer protected; per-family snapshots keep at least one copy of the grid, and preserving the build's look is the goal, not specific settings.
- **Near-duplicate block count is within 10 %** (confirmed on the call): replaces the "+-90 %" wording; name similarity unchanged.
- **Exact-duplicate hash ignores names, ownership and position** (decided yes by the user on the call): copies that differ only in those count as exact duplicates.
- **"Similar names" defined** (confirmed by the user on the call, including the underscore-number suffixes): names match after stripping V2-style versions, dates, "copy", and `_1` / `_2` / `_1_1` suffixes.
- **Sidecar `source` stores a path** (decided by the user on the call): a folder path relative to `local` instead of just the name, so same-named blueprints in different folders stay unambiguous.
- **Workshop preparation does not upload** (decided by the user on the call): thumbnails, version stamps and a ready folder only; Steam upload rejected as too much.
- **Name similarity gates the near-duplicate check** (clarified by the user on the call): block count within 10 % is only a secondary filter among similarly named blueprints; unrelated names are never compared.
- **Branch names approved** (the user, on the call): `legacy-test-runner` keeps the current master; `bp-organizer` is for the SE Blueprint Organizer work.
- **Recipe file is optional** (decided by the user, 2026-12-07): if a script has a recipe.json (Minimal / Full / named setups) it is used; if not, that is fine and every step that needs it is skipped (recipe checks, Apply recipe, setup selection) without an error. Pushing scripts, INI defaults and the Static file checks still run.
- **Bulk Update scripts from the script view** (decided by the user, 2026-12-07): selecting a script (e.g. FlightSystems) lists every blueprint carrying its exact project code, with an Update all action. A checkbox per grid, all ticked by default, lets the user exclude any. Each grid is processed independently: its own .history snapshot, its own Custom Data merge, recipe steps skipped where it has no recipe.json, and a per-grid result summary.
- **Project manifest is named blueprint-organizer.json** (decided by the user, 2026-12-07): replaces setest.json; sbp.json rejected. The blueprint sidecar stays setest-bp.json.
- **v1 build choices approved** (by the user, 2026-12-07): the grid hash covers structure and paint only (block type, subtype, position, orientation, colour, skin, grid size, projections included) and ignores names, owners, ids, programs and Custom Data; moving a blueprint or editing its sidecar takes no snapshot; INI defaults come from the recipe, so grids without a recipe.json skip the INI check; foreign Custom Data is flagged only on the script's own PB.
- **Deferred until the user has tested v1**: choosing untagged PBs in the window, projection cleaner, blueprint comparison, thumbnails, and moving the legacy window off _setest-backup.
- The rest of the docs (TESTING.md, RECIPES.md, RECIPES.md section 8 (formerly GROK_SE_BUILD.md section 16)) still use the old Verify wording and will be updated in a later pass.
