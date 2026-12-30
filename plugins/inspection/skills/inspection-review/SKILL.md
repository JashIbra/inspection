---
name: inspection-review
description: Seats the project's inspectors on a finished change — architecture, design, security, cross-platform, migration and data, races, tests — each judging the change by rules taken from the project's own code and giving a stamp tied to the commit it inspected. No mode to choose. If the inspection has not been founded in the project yet, it studies the project first and then holds the sitting. Use when the user types /inspection-review, asks for a review by the inspectors, «инспекция ревью», «инспекторы на ревью», «проверь ветку инспекцией», or wants a branch checked by all inspectors before a merge.
argument-hint: "[what to inspect: nothing for the current branch, or a branch or a commit range]"
---

# Inspection of a finished change

Holds a sitting of the inspection on a finished change.

The subject: `$ARGUMENTS`. When nothing is named, the subject is everything on the current branch since it
left the base branch.

This skill keeps no files of its own. Everything it needs is shared with the skills `inspection` and
`inspection-plan`, and lies in one place, the folder of the skill `inspection` beside this one:
`${CLAUDE_SKILL_DIR}/../inspection`. Resolve that to an absolute path. If `${CLAUDE_SKILL_DIR}` is not replaced
by a path, start from the directory this file was loaded from. If the folder `inspection` is not there, the
skills were installed incompletely: say so, name the missing folder, and stop.

Read these files from the disk now, at every sitting, also when an earlier copy stands in this conversation: they are
improved between sittings, and the earlier copy may be old.

1. Read `common.md` in that folder: who the chair is, the inspectors, what lives where, and the rules that
   hold at every sitting.
2. Do what its section "The founding comes first" says. In a project where the inspection is complete this
   is one look at the files, and nothing is studied again.
3. Read `sitting.md` in that folder and hold the sitting. The kind of sitting is **review**; there is no
   mode to choose.
