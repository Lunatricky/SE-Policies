# MD files: rules for every bot

This repo is the rule library the user's bots read before working. It covers coding, tutoring, hardware troubleshooting, gaming, and personal organization.

## Precedence

Rules apply general to specific: **universal → category → domain → project**. Lower levels add detail and never relax safety rules. Skip a rule only where it clearly does not apply, and say why.

This is the only precedence statement. Other files point here.

## What to read

| Task | Read |
|---|---|
| Any task | [`universal/`](universal/README.md) |
| Coding | universal, then [`categories/coding/`](categories/coding/README.md), then matching domains |
| Tutoring | universal, then [`categories/tutoring/`](categories/tutoring/README.md) |
| Hardware troubleshooting | universal, then [`categories/hardware/`](categories/hardware/README.md) |
| Gaming help | universal, then [`categories/gaming/`](categories/gaming/README.md) |
| Personal organization | universal, then [`categories/personal-organization/`](categories/personal-organization/README.md) |
| A named project | the matching [`projects/<name>/README.md`](projects/README.md) |
| A recurring failure | [`knowledge/`](knowledge/README.md) |
| Role-based team work | [`roles/`](roles/README.md) and [`teams.md`](teams.md) |
| Team handoff files | [`templates/`](templates/README.md) |
| Resume, park, or review a project | [`templates/status.md`](templates/status.md), [`templates/decisions.md`](templates/decisions.md), and [`teams.md`](teams.md) |
| Capture or review an idea | [`ideas/`](ideas/README.md) |

Role-based bots read `universal/`, their role file, `teams.md`, and their theme's category, domain, and project files only. The liaison also keeps that team's file in [`ideas/`](ideas/README.md). The liaison keeps rules minimal; see [`roles/liaison.md`](roles/liaison.md). Team handoffs use the templates; filled copies live in the project repo under `docs/team/`. Each active project keeps `status.md` and `decisions.md` there.

`archive/` is old material. Bots do not read it by default.

## Paths and `[UserName]`

`[UserName]` in any path here (e.g. `C:\Users\[UserName]\source\repos\<repo>`) is a placeholder. Substitute the local Windows username (`%USERNAME%`) when running commands or reading local paths, and prefer `%USERPROFILE%`, `%APPDATA%`, and `%LOCALAPPDATA%` for Windows-only paths. Never commit a real username.

## Setup

New machine or a friend's bot: start with [`setup/README.md`](setup/README.md).
