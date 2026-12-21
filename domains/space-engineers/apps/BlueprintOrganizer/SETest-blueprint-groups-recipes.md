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
- Group push deploys every member’s current script into the matching tagged programmable blocks in the blueprint.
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
- Written on “Make test copy” or first push; ignored by the game.

### App operations on the sidecar
- Create automatically on copy/push (pre-filled from the selected group or codes).
- Edit in the UI (family, tags as chips, scripts as multi-select of open projects, canonical checkbox, notes).
- Bulk updates across a family (“add tag ‘verified’”, “set this one canonical and clear the others”).
- Safe write-back: only the sidecar is rewritten; previous version backed up in the existing `_setest-backup` folder.
- Indexer reads the sidecar when present and falls back to name-based heuristics when it is missing.

## 3. Blueprint version / family management

Use the existing blueprint index plus the sidecar to manage older copies.

- Group blueprints into families (by sidecar `family`, or by stripping common suffixes from names when no sidecar exists).
- Show versions sorted by date/size with a clear canonical marker.
- Actions: “Keep newest”, “Keep selected”, “Delete older than…”, “Show only kept”.
- All destructive actions go through the existing backup folder.
- Optional: auto-suggest cleanup when a family exceeds N copies or a certain age.

## 4. Script setup recipes (bare minimum / advanced)

Each script (or group) can ship a recipe that describes the minimum blocks, groups, and Custom Data needed for a working test, plus optional more advanced setups. The app reads the recipe and can apply it to a blueprint.

### Recipe location
- Next to the script’s `setest.json`, e.g. `setups/` folder or a `recipes.json`.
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
- On “Make test copy” or a new “Apply setup” / “Check setup” action, offer the available recipes (bare / advanced / custom).
- Scan the blueprint’s grids for every required block, group, and tag listed in the recipe.
- **Warn clearly about anything missing** (e.g. “Missing: Camera in group ‘Fire Control’”, “No PB tagged [MG]”, “Group ‘Missile 1’ not found”). Distinguish required (bare) vs optional/recommended (advanced).
- Still allow the rest of the setup to be applied (Custom Data, tags, sidecar) even when blocks are missing, so the user can finish the grid in-game and re-check.
- Write the suggested Custom Data into the correct programmable blocks.
- Tag the PBs with the correct `pbTag`s.
- Write/update the blueprint sidecar with the family, scripts, and tags from the recipe.
- For groups, the recipe can span multiple scripts and describe the combined layout.
- Optional later: attempt to create missing blocks/groups where the blueprint format allows it.

### Practical limits
- The app cannot freely create arbitrary blocks inside an existing blueprint’s `bp.sbc` without careful XML work (or by starting from a template blueprint).
- First version focuses on **verification and warnings** for missing blocks/groups/tags, plus writing Custom Data, tags, and the sidecar.
- Later version can attempt deeper structural updates (adding blocks) if desired.

## 5. Suggested first implementation slice

1. Sidecar file (`setest.json` inside blueprint) with family, scripts, tags, canonical, notes.
2. Read/write/edit the sidecar in the UI.
3. Family view in the blueprint picker + “keep this / delete older”.
4. Group definition that lists member codes.
5. Group-aware push and watcher.
6. Recipe file per script/group + “Apply setup” / “Check setup” that warns about missing blocks, writes Custom Data, tags, and sidecar (structural block creation as a later step).

## 6. Open questions

- Prefer groups defined in a central `groups.json` or as optional fields inside each project’s `setest.json`?
- Should recipes live in the script repo (so they travel with the code) or in SETest’s own data?
- How aggressive should “Apply setup” be on the first version (metadata + Custom Data only, vs. attempting to add blocks)?
- Any other fields that should be in the blueprint sidecar from day one?
