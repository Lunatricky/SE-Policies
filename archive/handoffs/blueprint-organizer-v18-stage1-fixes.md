# v18 Stage 1 fixes (for Grok Build)

Same rules as V18_HANDOFF.md: branch guided-cleanup, Organizer repo only, local commits, no push, no GUI, no publish. The real library is read-only. Leave the untracked files and the stash alone. Wording is "select"/"selected". Make one small commit per item, named "v18 D: …", "v18 E: …" and so on.

Before each commit, run the Release build, the unit tests and the selftest (-Exe src\SEBlueprintOrganizer\bin\Release\SEBlueprintOrganizer.exe), and report the counts. Baseline: 1227 unit tests, 248 selftest checks.

Stop after the last item and summarise: commits, counts, and the before/after numbers asked for below. Don't start Stage 2.

## D. Multi-family flag: tell names from modifier words (RootFamilies.FlagOthers)

The rule is applied the same way to the "also contains root" note and the "also in this family" rows. The trouble is that "that family has 3 or more members" is true for common modifier words (missile, railgun, rail, grav, ion, gau, thruster, cargo, krab), so the flag fires on about 458 real blueprints.

Keep both clauses, but count another root T for the flag only when one of these holds:
- T is the blueprint's own first word (after ignore words), or
- T's family has 3 or more members AND T is a root at least twice as often as it appears as a non-root word anywhere in the library.

Never count a prefix-tag word (GAU, UEA) or a never-root word. Apply the same test to the Also note and to AlsoRows.

Unit tests:
- Carminho Beluga is flagged under Beluga, and Calypso, Warthog, Builder and Pathfinder under Warthog.
- Warthog grav ion 5x5 rail GAU is not flagged for grav, ion, rail or gau.
- Beluga missile 2 is not flagged for missile.

Report how many real blueprints are flagged before and after. The prototype gives about 458 → 106.

## E. "Vanilla" is a default never-root word (RootRules.DefaultNever)

Add Vanilla to the never-root list, not to the ignore list, so it stays a variant word.

Unit tests:
- VANILLA Warthog H2 MkIII script GAU → family warthog, variant starting with "vanilla".
- VANILLA nuke → root nuke.
- Vanilla auto drill miner → no longer root "vanilla".

## F. Completeness counts the build's own grids, not docked ones (RootFamilies.Fill)

"Most complete" and the "newest is missing subgrids" flag use BpEntry.Grids, which also counts grids held by a connector, landing gear or merge block.

- Use the core grid count instead (the CoreGridIds count; fall back to Grids when CoreIdsV is older).
- The text says subgrids, so show the core count minus 1: "kept: most complete, 9 subgrids vs 1 in newest".
- Blocks stay the tie-break.

Unit test: a copy that only carries more docked ships is not the most complete one.

## G. Default lists are not pinned in settings.json (RootRules.SaveTo)

SaveTo always writes RootNeverWords and RootPrefixTags. That freezes today's defaults, so a later default such as Vanilla never reaches the player.

Write null when a list is the same as its default (case-insensitive, any order), the way FamilyRules.SaveTo does. An emptied list stays an empty list.

Unit tests: round trip default → null, edited → kept, emptied → empty.

## H. Same-build ID groups: separate families vs lone-blueprint join (RootPlan / AttachIds)

Today a shared core ID only adds an id note and a "Same build:" line. Handle cross-family shared core IDs like this:
- Same root: stays a round-1 sure case inside that family.
- Different roots, and BOTH roots have 2 or more blueprints (real families of their own, single-word or multi-word roots): keep them as separate families, do NOT suggest a merge, and add the note "built from the same hull as <name>".
- Different roots, and one side is a lone blueprint (its root has only 1 blueprint, no family of its own): add a RootMerge entry on RootPlan with Round = 2 (ambiguous: user decides "join?" or "leave it alone") and note "built from the same hull as <name>". Print it in bpo family plan as "Join? <lone> -> <family> (built from the same hull as <name>)".
- Don't change families automatically.

Unit tests:
- Two multi-member families sharing a core grid ID stay separate with the hull note and no merge suggestion.
- A lone blueprint sharing a core grid ID with a family gets a round-2 join suggestion.
- Real example to check in the read-only library scan: _SHS/Mantis III vs SHS Warthog (grid 93404852187331974, the Warthog's own 3,122-block main grid).

## I. Keep the host skip, and pin it with a test (CoreGrids.Apply)

No logic change.

Add unit tests from the real case:
- Several saves of one ship whose main grid has the same ID under the ship's own name are the same build.
- Dragon's Nest, a station that holds that ship on a connector, only "carries the same docked grid".

Note in a code comment that the skip applies only when a smaller grid's name matches the blueprint name better than the largest grid's name.

## J. Family naming from shared leading words (RootFamilies)

When all primary members of a family share leading words (after stripping ignore words, case-insensitive) that are longer than the root alone (at least 2 words), name the family from those shared leading words (using the casing of the shortest member) instead of the full shortest member name. Otherwise keep the shortest-member name.

Unit tests:
- Landing pad bed Beluga, Landing pad bed Beluga 2, Landing pad bed Exploration Skiff → family named "Landing pad bed" (not "Landing pad bed Beluga").
- Beluga and Bentus still use their shortest member name ("Beluga", "Bentus").

## Confirmed as-is (do NOT change)

- One-off variants each get a selected keeper (Beluga 15 of 27, Warthog 31 of 56). The user confirmed this is the intended result.