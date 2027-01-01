# Infrastructure ideas

Liaison: Coms. Capture only. Nothing here is a project until the user picks it. Format: [`../templates/idea.md`](../templates/idea.md).

## Open

- MD files viewer app: browse policies, teams, project status, decisions and ideas in one app instead of reading files; could later read from rulebook (parked), which already has a web UI.
  Why it excited the user: one place to see this library instead of opening files one by one.
  Also: a log view of the decisions bots made on their own (from each project's decision log), with a page showing the most recent ones so the user can keep tabs when they want to.

- 2026-12-24, Grok Bot chat and [`projects/README.md`](../projects/README.md): move the project-specific docs that still live in this library (for example Flight Systems tasks, Blueprint Organizer docs, Lattice drafts) into each project's own repo, and leave pointers behind.
  Why it excited the user: the user agreed to this cleanup before any rulebook import, so each project keeps its own docs next to its code.

- 2026-12-24, Grok Bot chat: a small local model on Union that runs at night and turns changed human-written rule text into the shorter bot summaries, without GPU passthrough to a VM.
  Why it excited the user: summaries would stay up to date automatically and privately. It was tied to rulebook, which is parked.

- 2026-12-30, liaison chat: put connection and traffic limits, temporary IP blocks and a manual block/unblock command into the relay programs that already forward traffic to the Minecraft and Space Engineers servers, instead of adding a proxy.
  Why it excited the user: the user asked for protection against suspicious connections and floods. The user chose to wait until there is a domain, so this stays an idea for now.
