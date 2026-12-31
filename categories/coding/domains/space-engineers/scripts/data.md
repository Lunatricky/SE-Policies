# Persistent data

## 5. Input and state

- PB `argument` is always a `string`. Parse once at the edge.
- After parse, store an **enum** (command and/or phase).
- Player verbs and internal phases may share one enum for small scripts; do not let `Enum.Parse` accept a phase name as a command (`CHARGING` must not be a legal argument unless you intend that).
- Persistent player data:
  - Settings / tags: PB **Custom Data** + `MyIni`.
  - Lists that grow (GPS book): **Storage** or a tagged block — not INI on the PB if it will blow the custom-data cap.
- A tag this script writes onto its own blocks, and that only this script reads back, is a player setting. Put the line in the PB ini (`Names & Tags`, or that script's existing tag section) with the current text as the default. Do not hardcode it.
- A terminal group name that only this script matches is the same kind of setting. Put it in that ini section with the current name as the default. Do not hardcode it. Changing the group name does not need a hidden previous-name key: the name is not written onto the blocks. The next reload uses the new group, and a block that is no longer in it loses the tag this script owns.
- A tag or ini key that **another grid's script** must recognize is protocol. Leave it hardcoded and identical on every ship. A player rename would make the other ship miss it.
- Renaming a block tag must remove the old line. `ParseIni` rewrites custom data from the keys it knows, and an in-memory snapshot is wiped on recompile, so store the last spelling that was written as a key the menu does not show. On reload, if that previous line differs from the current one, strip only the previous line from the blocks that can carry it, then write the current line. Do not wipe the rest of the block's custom data. An empty current value removes the old line and writes nothing.
- Do not change INI **key strings** unless the task says so (ships in the world already have them).

---


## Custom Data INI (from the shared guidelines)

## 10. Programmable Block Custom Data INI

- Mark each script's Custom Data with a header section above its sections matching Flight Systems: `[<ScriptName>: <Me.EntityId> ]` (followed by a blank line and the script's own named INI sections).
- Never skip writing a script's own sections just because `Me.CustomData` is non-empty (e.g. another script previously ran on the PB).
- On recompile or reload: parse the existing INI, snapshot all sections and keys, read and preserve every player-changed value from this script's owned sections, delete this script's old header and owned sections, and rewrite a fresh INI from the current version with all keys organized in canonical order (so new keys from newer versions always appear and removed keys are cleaned up).
- Preserve all foreign sections (other scripts' Custom Data) verbatim. If another script left non-INI text and our owned sections are absent, preserve that text verbatim in `MyIni.EndContent` (after `---`). If our own INI has a syntax error, set `BadCustomData = true` and leave `Me.CustomData` untouched so the player can fix it.
- Organize Custom Data sections by logic/topic rather than dumping all settings into one catch-all section, with short comments on non-obvious keys. When a script has an in-game menu, organize its menu pages by logic/topic too, using the same topics in both Custom Data and the menu.


## Extra data rules

- ParseIni must not clear the last good copy until the new text has parsed. A failed parse keeps the last good copy and does not save. Echo "Bad custom data" while the text is bad.
- GPS waypoint book lives in Storage (or tagged block). Custom Data never holds GPS points after the first import.
- Do not rewrite a block's Custom Data that fails `MyIni.TryParse`. Skip the write; never replace text the player wrote with a fresh template.
