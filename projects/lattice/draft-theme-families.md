# DRAFT: Lattice Theme-Family Organizer

> **Status: DRAFT PROPOSAL — not implemented.**
> This document describes a proposed design for grouping and editing suggested and existing themes in Lattice. For current behavior, see [`logic.md`](logic.md).

- Target repo: `Lunatricky/lattice-starter` (`C:\Users\[UserName]\source\repos\lattice-starter`)
- Reference UX: Blueprint Organizer family suggestions (`FamilySuggest.cs`, `OrganizerFamilies.cs`, `UserFamilies.cs`)
- UI rules: [`../../categories/coding/domains/frontend/ui-design.md`](../../categories/coding/domains/frontend/ui-design.md)
- Mockup: [`theme-families-mockup.png`](theme-families-mockup.png)

---

## Problem
Today (`8b69eb2`), Lattice suggests themes one normalized key at a time (`SuggestedThemes.tsx` → **Create** / **Dismiss** / **Undo**), and `StoryFlow` only proposes pairwise merges *after* themes already exist. Meanwhile, `theme_update`, `theme_delete`, `theme_remove_occurrence`, and `theme_split` exist in the Rust/Tauri backend (`commands.rs`) but have no UI.

As a result, related suggestions that share a main name or meaning (such as `Christmas`, `Christmas 2019`, `Xmas`, and `Natal`) appear as separate suggestions that the user cannot merge, rename, or curate before creating—nor can the user rename or delete existing themes in the UI.

---

## 1. How families are guessed (and what is NOT guessed)

Borrowing Blueprint Organizer's conservative grouping model (`FamilySuggest.cs`), Lattice groups candidate seeds from `index.db` into **suggested families** without modifying `themes` until the user confirms.

### Grouping signals
1. **Shared main name (base stem)**:
   - Reuses `normalize.rs` (`normalize`: lowercase, strip Latin diacritics, drop punctuation, stop-words `the/a/an/of/de/da/do/das/dos`, and 4-digit years `19xx`/`20xx`).
   - Extends folding to strip common date/version suffixes when computing a family stem: ISO/compact dates (`YYYY-MM-DD`, `YYYYMMDD`), trailing version/copy tokens (`v2`, `final`, `(1)`, `copy`, `part 1`).
   - Example: `Christmas 2019`, `2021-12-25 Christmas`, and `Christmas_v2` all fold to stem `christmas`.
2. **Synonyms**:
   - Applies `normalize::builtin_pack` (`christmas`/`xmas`/`natal`, `vacation`/`ferias`/`holiday`, `birthday`/`aniversario`).
   - Also checks user-saved `synonyms` on existing themes in `state.db` so user-taught aliases group automatically on future scans.
3. **Plurals & minor spacing/connector variants**:
   - Reuses `propose.rs` rules: trailing `s`/`es` plurals (e.g., `holiday` / `holidays`) and connector/space-stripped near-duplicates (`lua mel` / `lua de mel`) when compact length ≥ 4.
4. **Cross-source grouping (folder + keyword + hierarchy)**:
   - Groups matching `folder`, `keyword`, and `hierarchy` seeds from `suggest.rs` into the same family card, keeping each member's source badge (`Folder`, `Keyword`, `Hierarchy`) and folder count visible instead of presenting separate duplicate suggestions.
5. **Direct-match / anti-chaining guard** (inspired by BPO's complete-linkage rule):
   - A candidate joins a family only if it matches the family's canonical stem or synonym set directly—never via transitive chaining across unrelated words.
6. **Proposed family name**:
   - Defaults to the matching existing theme's name (if one exists); otherwise the member with the highest folder count (ties broken by shortest clean display name).

### What is NOT guessed
- **No content/pixel/EXIF guessing**: grouping uses only indexed names, keywords, hierarchies, and saved synonyms—never image content or GPS coordinates.
- **No short or generic stems**: stems shorter than 4 characters after folding, pure numbers (`2021`), and noise names (`src`, `bin`, `temp`, `tmp`, `nodemodules`, `new folder`) are never grouped.
- **No silent auto-merges or auto-creation**: nothing enters `themes` until the user clicks **Create family** / **Add to existing** (matching BPO's `UserFamilies` rule).
- **No collapsing distinct multi-word topics**: `Christmas` and `Christmas Tree Farm` (or `Example City` and `Example City Work`) have different primary stems and are not auto-merged; the user can still merge them manually if desired.

---

## 2. The review flow

Follows [`../../categories/coding/domains/frontend/ui-design.md`](../../categories/coding/domains/frontend/ui-design.md) (calm minimal layout, immediate click feedback, keyboard-first, non-blocking toast with Undo, `SafeName` escaping on all OS/index strings).

### Entry & tabs
- Opened from the `N suggestions` chip in `ThemeStrip` or from `ThemeDrawer`.
- Top filter tabs with live counts: **Suggested families**, **My themes**, **Dismissed**, plus a search box and **+ New theme**.

### Reviewing a Suggested Family card
Each card shows:
- **Editable family name** (click or `F2` to rename before creating), **Dimension** selector (defaults to `unsorted`), and total folder count.
- **Member rows** (all names rendered via `SafeName`):
  - Checkbox (checked by default), display name, source badge (`Folder` / `Keyword` / `Hierarchy`), folder count, and match reason chip (`Main name`, `Year variant`, `Synonym`, `Plural`).
  - **Per-member target dropdown** (borrowed from BPO's `PossibleRow` selector):
    - `Include in <Family>` (default)
    - `Move to <Existing theme>…`
    - `Split into own theme` (creates a separate theme for this member)
    - `Keep separate` (removes from this family and records a persistent separation rule)
- **Card actions** (immediate disabled/busy state on click):
  - **Create family** (or **Add to existing: <Name>** when matched to an existing theme).
  - **Merge with…** (combines two suggested families into one card before creating).
  - **Dismiss** (hides the suggested family; reversible via Undo toast or the **Dismissed** tab).

### Managing Existing Themes (**My themes** tab)
Exposes the full CRUD already present in `app/src-tauri/src/commands.rs`:
- **Create**: manual name, dimension, color, optional synonyms (`theme_create`).
- **Rename / Edit** (`F2` or `…` → Edit): change name, color, dimension, and synonyms (`theme_update`, `theme_set_dimension`).
- **Merge** (`…` → Merge into…): combine any two existing themes (`theme_merge`, writes undo snapshot).
- **Split / Remove occurrence**: move selected folder occurrences into a new theme (`theme_split`) or remove an occurrence (`theme_remove_occurrence`).
- **Delete** (`Del` or `…` → Delete): delete theme (`theme_delete`) with Undo snapshot.

### Keyboard & feedback
- `F2` renames focused family/theme; `Del` dismisses suggestion or deletes theme (with undo); `Esc` closes topmost layer; shortcuts are disabled while typing in inputs.
- Every mutating action shows immediate button feedback and announces completion via an `aria-live="polite"` toast with a one-click **Undo**.

---

## 3. Existing themes vs. suggested themes

| Situation | Behavior |
|---|---|
| Suggested family matches an **existing theme** (by folded stem or saved synonym) | Card is labelled **Add to existing: `<Theme>`** instead of proposing a duplicate. Accepting attaches new occurrences and any new alternate names as synonyms, preserving the existing theme's `id`, color, dimension, pin state, and lane orders. |
| Suggested family has **no existing match** | Accepting creates one new theme with the user's chosen name and dimension, attaches all checked members' folder paths (up to `PATH_LIMIT`), and optionally records alternate member names (e.g., `Xmas`, `Natal`) as `synonyms`. |
| **Near-duplicate existing themes** (already created) | Existing `propose.rs` merge and `YYYYMMDD` date-split proposals continue to work via `theme_merge` / `theme_split_date` and can be surfaced in a compact banner at the top of **My themes** (or kept in Organize Story). |
| **Disk safety** | All operations touch `state.db` metadata only; `index.db` stays read-only and no user files or folders are renamed or moved on disk. |

---

## 4. Persistence of user decisions

Stored in `state.db` so dismissed, renamed, or separated items do not reappear on later index scans:
- **Seed dismissals** (extends existing `suggested_theme_dismissals`): dismissing a whole family or an individual member records `(kind, key)` so it is excluded from future suggestions.
- **"Keep separate" pair rules** (new table, e.g. `theme_family_separations(stem_a, stem_b, created_at)`, mirroring BPO's `KeepSeparate`): choosing **Keep separate** on a member records a pair rule between that member's stem and the family's canonical stem. Those two will never be grouped together again, while each remains eligible on its own.
- **User renames & saved synonyms**: stored in `themes` and `theme_synonyms`; subsequent suggestion runs fold against saved synonyms so future folders like `Xmas 2026` map to `Christmas` rather than spawning a duplicate suggestion.
- **Undo history**: every create, merge, split, rename, delete, or dismiss writes a reversible snapshot (extending `theme_undo_edit` and suggestion undo).
- **Restore**: the **Dismissed** tab lists dismissed seeds and "Keep separate" rules with one-click **Restore**.

---

## 5. Concrete example: `Christmas` / `Christmas 2019` / `Xmas` / `Natal`

Suppose `index.db` contains these repeated seeds across photo drives:
- Folder `Christmas` (6 folders)
- Folder `Christmas 2019` (5 folders)
- Keyword `Xmas` (4 folders)
- Folder `Natal` (4 folders)
- Folder `Christmas Tree Farm` (3 folders)

1. **Guessing**:
   - `Christmas` (stem `christmas`), `Christmas 2019` (year stripped → `christmas`), `Xmas` (builtin synonym → `christmas`), and `Natal` (builtin synonym → `christmas`) group into **one suggested family**: **`Christmas`** (19 folders total).
   - `Christmas Tree Farm` (stem `christmas tree farm`) does **not** auto-join because its multi-word stem differs; it remains a separate suggestion.
2. **User review**:
   - The user renames the suggested family from `Christmas` to **`Christmas & Natal`** (or keeps `Christmas`), sets Dimension to `Places & Events`, and leaves all 4 members checked.
   - If the user didn't want `Natal` inside `Christmas`, they switch `Natal`'s row dropdown to **`Keep separate`** (or **`Split into own theme`**).
   - The user clicks **Create family**.
3. **Result in `state.db`**:
   - One theme `Christmas` is created with the combined folder occurrences from all checked members.
   - `xmas` and `natal` are stored as synonyms on `Christmas`.
   - Next December, when the user adds `F:\Pictures\2026\Xmas 2026`, Lattice recognizes `xmas` as a synonym of `Christmas` and offers to attach it to the existing `Christmas` theme instead of suggesting a brand-new `Xmas` theme.

---

## 6. Open questions for the user

1. **Where should the organizer live?** Inside the expanded **Theme Drawer** (upgrading the current `SuggestedThemes` section), or as a dedicated full-height modal/tab?
2. **Auto-saving merged names as synonyms**: when creating a family from `Christmas` + `Xmas` + `Natal`, should alternate names be saved as synonyms automatically (recommended, with a visible note), or only when the user opts in?
3. **Year-bearing folders vs. Date-split**: should `Christmas 2019` / `Christmas 2021` default to grouping under one `Christmas` family (letting Lattice's Year lane separate the years), or should `YYYYMMDD`-prefixed folders still trigger separate Time + Place split proposals?
4. **Deleting an existing theme**: should `Del` / Delete act immediately with an **Undo** toast (no modal), or ask for confirmation when the theme is pinned or has custom lane orders?
5. **Custom global synonym packs**: is per-theme synonym editing enough, or should Settings also allow user-defined global synonym packs beyond the 3 built-in ones?

---

## 7. Decisions from review (2026-12-23)

These record the user's review of this draft. They are still proposals until the organizer is built.

### Theme chip actions
- Right-clicking a theme on the Themes bar opens a menu: Open, Rename, Pin or Unpin, Change dimension, Merge into…, Split folders…, Add to group, and Delete.

### Pinned themes
- Pinned themes on the Themes bar use a different outline. No pin icon.

### Theme groups
- Users can collect several different themes into a named, collapsible group, like a browser tab group. This is an extra layer of organization on top of the seven dimensions (source, people, places, time, work, unsorted, hidden).
- Still open: whether one theme can belong to more than one group.

### Themes bar layout
- The Themes bar becomes a grid of equal cells with centered names.
- Up to four themes form one 2×2 matrix. Beyond four, further themes form additional 2×2 matrices stacked in depth.
- Moving between layers animates the current 2×2 layer back and the next 2×2 layer forward, giving the impression of a 3D matrix.
- Long path-style names show the last folder name in the cell, with the full path on hover.

### Story mode
- The first step of theme creation explains what a theme is, using one simple example.

### Naming a theme
- Keep the name **Themes**. A **family** is a suggested set of alternate names that become one theme. A **group** is a user-made collection of several different themes.
- Suggested theme names use a dictionary of strong topic words (for example Christmas, vacation, birthday). When a strong word is present, it becomes the theme name.
- Parts that usually differ inside one theme are skipped when choosing the name, such as dates, years, "backup", and "fotos".
- If no strong word is present, the shared name left after skipping those parts is used.

### Opening a theme
- Opening a theme shows its folders immediately. The current extra step, where a lane shows only the folder count and the user must click that count to see the folders, is removed.

