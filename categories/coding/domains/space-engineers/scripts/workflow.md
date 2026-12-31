# Script workflow, task files, and deploy

The common git rules are in [`../common-rules.md`](../common-rules.md) and [`../../../git.md`](../../../git.md). The task prompt wins on scope; these files win on how. If they conflict, stop and ask.

## 8. Git / agent hygiene (scripts)

The common git rules (work on the named branch, no master, the cheap branch check, small diffs, no sibling repos or deploy copies) are in `MD files/categories/coding/domains/space-engineers/common-rules.md` section 1. Script additions:

- The commit subject starts with the group number and the file number, then the title. A task in `08-menu-lists/03-fixed-row-size.md` is `08/03 Cap the row count and keep the old text scale`. A correction is `06/02.1 Confirm or cancel color changes`. The words after the number in the filename stay out of the subject. A task line that says the subject is the title, not the filename, still gets this prefix.
- Do not mix a folder split with a flight-law or fire-timing change.
- Do not edit `$(APPDATA)/.../script.cs` deploy copies unless that is the compile output.
- If a move breaks compile, put the type back on the existing `partial` rather than inventing a new public API.
- After obfuscation-sensitive changes (parse, LCD labels), say so in the commit message.

---


## 10. File the task MDs when the group is done

A group is the chain of task MDs for one feature (the dock files, the climb files). The files in this `scripts/` folder are rules, not task MDs.

All of a script's task MDs live in `projects/<project>/`. `<project>` is the script those tasks named: `flight-systems`, `railgun-gau`, `grid-systems`. Not the branch name.

Inside that folder, one subfolder per group, numbered in the order the groups were worked. The last numbered folder is the live queue. Finished groups stay there so they are not run again. Do not keep a second queue in `md/` or beside this policy.

- Create a folder if it is missing. Do not leave task files in a flat list next to this policy.
- Move a finished group. Do not keep a second copy.
- Do not move the script rule files out of `categories/coding/domains/space-engineers/scripts/`. The next session still reads them from there.
- A Hermes prompt that already ran sits in the project folder, not inside a numbered group.
- Do not rename a task file while filing it. The group folder carries the order.
- Before creating a group folder, list `projects/<project>/tasks/` (or the project's task folder). The new folder's number is one higher than the highest `NN-` folder already there. Do not pick it from memory, from the last file inside the current group, or from a task number such as `04-settings-menu.md`. A file number and a folder number are different sequences. If that folder number already exists, use the next free one. Two group folders never share a number.
- A correction to a task that already ran is a new file in that same group, numbered `N.1`, and it runs before `N+1`. Do not put that correction into the next feature file. `N.1` contains only the missed change.

---


## 11. One group per run

The user names the group folder. Run every task file in that folder, in name order, one commit each. Do not start the next numbered folder in the same run.

A miss found in play becomes an `N.1` file. It is not fixed by redoing the folder. If the user says the run is unusable, revert every commit from that run, not one commit in the middle.

---


## 12. Deployed script backup

Build one minified script when the group folder is finished. Do not build after each task file. The check that the obfuscated script is under 100,000 characters goes in the last task file of that folder only. Earlier files in the folder do not ask for it.

When that build writes the minified script into the game script folder (`$(APPDATA)/SpaceEngineers/IngameScripts/local/<script name>/`):

- Save the new script as `script.cs`. The game loads that file.
- Save the same script again as `<group folder>_<last task file>.cs` in that folder. Drop `.md` from the task file. The last file in `22-descent-speed/` is `22-descent-speed_02-project-thrust.cs`.
- Leave every other named script in that folder. A later build must not delete or overwrite another folder's file.
- Rebuilding the same folder may replace only that folder's named file.
- Do not use `script.backup.cs`. One shared backup name is replaced on the next build.
- A plain compile that does not write `script.cs` leaves the named scripts alone.
- Do not commit `script.cs` or the named copies.
- **Newline strip (Flight Systems, AMSW, AMSM).** MDK2 full minify wraps the deployed script at about 175 characters, and each inserted line break counts toward the 100,000 character limit. MDK2 has no setting to turn that wrapping off. Flight Systems therefore runs `strip-deploy-newlines.ps1` from a csproj target (`StripDeployedNewlines`, `AfterTargets="MdkPack"`, Release only) right after the MDK deploy.
  - It edits only the deployed `script.cs`. A line break is removed only when it is outside every string, char, verbatim and interpolated literal and outside comments, and it is not needed as a separator. It stays when the characters on both sides are identifier characters (letter, digit, `_` or non-ASCII), because removing it would join two tokens.
  - If the scan does not end in normal code, the script stops with an error and leaves `script.cs` unchanged.
  - Check the size after this step. After a change to the strip script, compare the token stream before and after, or compile both in a scratch project with the SE API DLLs, and load the script in game once.

---


## 13. Do not build what we just threw away

Most reverts were a new mode, a new store, or a new screen built before the last test was allowed to fail. A task that only adds behavior on top of a behavior the user has not accepted yet stops and asks.

- If the user says to treat a case like one that already exists, change that path. Do not add a mode. Hovering over a grid, and a second GPS book, were both this mistake.
- A new point, tag, or color uses the store that already exists. Do not invent a parallel custom-data format. Dock flags and colors both had to be redone for this.
- Keys, and the exact custom-data line, are decided before the screen that uses them. `Back (Q)` was built and then replaced by `Back (C)`.
- A display that does not change where the ship goes needs a character estimate and an explicit yes before it is a task. Bingo and the planet name were removed for this.
- The third bug on a command that overlaps another command is a reason to merge or delete, not a new file. Glide and Suicide burn grew this way.
- One task file, then the user flies that file. A folder run overnight is how the menu passed 100k and had to be reverted.
- When a new request contradicts a test that already passed, say so in the task and name the test that is allowed to change. Do not satisfy only the latest sentence.


Task briefs now live under `projects/<project>/`. Do not keep a second queue beside this policy.
