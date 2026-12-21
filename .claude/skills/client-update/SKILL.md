---
name: client-update
description: Gnomesweeper's part of a WoW Forever client update. At an Interface bump (a new "## Interface:" for the TOCs), the full check of this addon - the names it uses, its art, the behaviour it measured, the TOCs and the tests' kit pin - and the PR. At a new build with the same Interface, only the check of a name the shared forever-api-dump diff removed or changed. Use when the owner says there is an Interface bump, or to work an issue that names an API change this addon uses. A new build alone is the forever-api-dump skill's, not this one's.
version: 2.0.0
allowed-tools: [Bash, Read, Edit, Write, Grep, Glob]
---

# A client update, for Gnomesweeper

**A new build is a diff. Only an Interface bump is a full re-check** (the owner's rule,
`C:\Projects\WoW\CLAUDE.md`, "Forever API reference and new client builds"). The dump, its conversion
and the diff are shared by every project: the `forever-api-dump` skill
(`C:\Projects\WoW\.claude\skills\forever-api-dump\SKILL.md`). It compares the Interface (the 4th value
of `GetBuildInfo()`) with the previous dump's, which says which part of this skill applies.

| The build | What to do here |
|---|---|
| Same Interface, no name we use in the diff | Nothing: no file changes, nothing is re-measured |
| Same Interface, a name we use was removed or changed | Section 1, for that name (it comes as an `[upstream]` issue) |
| A new Interface | Sections 1 and 2, even when the diff is empty |

Nothing in this repo records the build it was checked on: no constant, no login line, no build in
`GnomesweeperDB`. A finding that names the build it was measured on keeps it.

## 1. Check a changed name

- Grep `*.lua`, `Tools/GnomesweeperProbe/` and `tests/` for each removed or changed name.
  Gnomesweeper's surface is small: frames, buttons, textures, fonts, model scenes, sounds and music,
  `C_Texture`, `GetFileIDFromPath`, `C_ChatInfo`, the Settings panel.
- A removed or re-signatured function we call is a bug to fix, not a note: an issue and its own PR.
- `tests\kit.pin` moves only when checking the name needs that build's data (below, "The kit pin").

## 2. An Interface bump

Branch `interface-<number>` from `main`:

1. **The names:** section 1 for the whole diff, against the last dump of the previous Interface.
2. **The TOCs:** `## Interface:` in `Gnomesweeper.toc` and `Tools/GnomesweeperProbe/GnomesweeperProbe.toc`,
   and the number in `CLAUDE.md` and `AGENTS.md`.
3. **The kit pin** (below), with `GetBuildInfo` in `tests/wow_stubs.lua` and the build the three
   `tests/test_probe*.lua` files expect from it.
4. **The art and the measured behaviour, in game:** deploy with the probe
   (`pwsh Tools\deploy.ps1 -Probe`) and ask the owner for a `/reload`, then `/fp sweep assets` (a client
   update can drop or rename an icon or atlas) and `/fp sweep models` (the creature models), then a
   **second `/reload`**, which writes the results to disk. Its other commands are in
   `docs/FOREVER-PROBE.md`. Read the results from the saved file only after that reload. Take the probe
   out afterwards (`C:\Projects\WoW\References\Tools\Remove-Probe.ps1 -Name GnomesweeperProbe`).
5. `pwsh tests\run.ps1` green.

Commit, push and open the PR (`Closes #N`) **only when the owner asks**: the owner runs every review.

### The kit pin

WowTestKit's data for a build comes from the `forever-api-dump` skill (its step 4). Set `build=` in
`tests/kit.pin` to it, and `sha=` to a kit commit on `main` that has it. The events the stub accepts and
the widget methods `test_methods.lua` checks every call against are then the new build's, which is the
real answer to "did this build remove something we use". Copy the kit's three `bootstrap/` files with
it, and compare the two pins with `pwsh tests\kit.ps1 -Compare main` (WowTestKit's README, "Comparing two
pins"): each difference needs a reason in the PR.

Addon-agnostic findings about the new client go in
`C:\Projects\WoW\References\Docs\PORTING-TBC-TO-FOREVER.md`, not here.
