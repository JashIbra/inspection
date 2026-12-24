---
name: inspection
description: A panel of inspectors that checks a plan or finished code, each answering for one side of quality — architecture, design, security, cross-platform, migration and data, races, tests — against rules taken from the project's own code, and each giving a stamp tied to exactly what was inspected. This skill founds the inspection in a project: `setup` studies the project once, judges its existing practice (sound, harmful, or for the owner to decide) and writes the project's charter, one rulebook per inspector and the inspector agents; asked again, it studies the project anew and keeps the owner's decisions. The sittings have skills of their own, `inspection-plan` and `inspection-review`; `/inspection plan` and `/inspection review` still work and do the same. Use when the user types /inspection, asks to "run the inspection", "call the inspectors", «запусти инспекцию», «позови инспекторов», wants inspectors set up for a project, or wants the project studied again.
argument-hint: "[setup | plan | review] [what to inspect]"
---

# Inspection

Founds the inspection in a project, and holds a sitting when called the old way.

Everything the inspection needs lies in the folder of this skill, `${CLAUDE_SKILL_DIR}`. If that is not
replaced by a path, use the directory this file was loaded from. Read `common.md` there first: who the chair
is, the inspectors, what lives where, when the project is studied, and the rules that hold in every mode.

## Which mode

The request: `$ARGUMENTS`

- `setup` — read `setup.md` and follow it. In a project where the inspection is already complete this is a
  re-survey, done because the user asked for it.
- `plan` — the same as the skill `inspection-plan`: do what "The founding comes first" in `common.md` says,
  then read `sitting.md` and hold a sitting on the plan.
- `review` — the same as the skill `inspection-review`: the founding first, then `sitting.md` and a sitting
  on the finished change.
- No mode named — decide and say in one line which you chose: a project without a complete inspection gets
  setup; a plan under discussion or plan mode means `plan`; otherwise `review` of the current branch.
