---
name: inspection-plan
description: Seats the project's inspectors on a plan before any code is written — architecture, design, security, cross-platform, migration and data, races, tests — each judging the plan by rules taken from the project's own code and giving a stamp tied to the text of the plan. No mode to choose. If the inspection has not been founded in the project yet, it studies the project first and then holds the sitting. Use when the user types /inspection-plan, asks to check a plan with the inspectors, «проверь план инспекцией», «инспекторы на план», or wants a plan inspected before work starts.
argument-hint: "[the plan: a path, or nothing for the plan under discussion]"
---

# Inspection of a plan

Holds a sitting of the inspection on a plan, before any code is written.

The subject: `$ARGUMENTS`. When nothing is named, the subject is the plan under discussion, or the plan of
plan mode.

This skill keeps no files of its own. Everything it needs is shared with the skills `inspection` and
`inspection-review`, and lies in one place, the folder of the skill `inspection` beside this one:
`${CLAUDE_SKILL_DIR}/../inspection`. Resolve that to an absolute path. If `${CLAUDE_SKILL_DIR}` is not replaced
by a path, start from the directory this file was loaded from. If the folder `inspection` is not there, the
skills were installed incompletely: say so, name the missing folder, and stop.

Read these files from the disk now, at every sitting, also when an earlier copy stands in this conversation: they are
improved between sittings, and the earlier copy may be old.

1. Read `common.md` in that folder: who the chair is, the inspectors, what lives where, and the rules that
   hold at every sitting.
2. Do what its section "The founding comes first" says. In a project where the inspection is complete this
   is one look at the files, and nothing is studied again.
3. Read `sitting.md` in that folder and hold the sitting. The kind of sitting is **plan**; there is no
   mode to choose.
