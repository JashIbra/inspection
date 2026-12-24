---
name: inspection
description: A panel of inspectors that checks a plan or finished code, each answering for one side of quality — architecture, design, security, cross-platform, migration and data, races, tests — against rules taken from the project's own code, and each giving a stamp tied to exactly what was inspected. Three modes. `setup` studies the project once, judges its existing practice (sound, harmful, or for the owner to decide) and writes the project's charter, one rulebook per inspector and the inspector agents. `plan` seats the inspectors on a plan before any code is written. `review` seats them on the finished change. Use when the user types /inspection, asks to "run the inspection", "call the inspectors", «запусти инспекцию», «позови инспекторов», «проверь план инспекцией», wants a plan or a branch checked by all inspectors, or wants inspectors set up for a project.
argument-hint: "[setup | plan | review] [what to inspect]"
---

# Inspection

A change is checked by a panel of inspectors. Each inspector answers for one side of quality and for nothing
else, judges by rules taken from this project's own code, and ends with a stamp: approved, approved with
remarks, or refused. The change has passed the inspection when every inspector who was seated has approved it.

You, the session that loaded this skill, are the **chair**. The chair seats the inspectors, hands each the same
subject, checks what they bring back, and reports the verdict. The chair does not inspect in their place.

## The inspectors

| Key | Inspector of | Sits when |
|---|---|---|
| `architecture` | architecture | always |
| `design` | design | the part has a user interface and the change touches it |
| `security` | security | always, at every sitting |
| `cross-platform` | cross-platform | the part ships to more than one platform from shared code |
| `migration-and-data` | migration and data | the part keeps data across releases and the change touches it |
| `races` | races | the change touches anything that can run at once or out of order |
| `tests` | tests | the change alters behaviour |

A project gets only the inspectors that apply to it: a server with no screens has no inspector of design, an
app that stores nothing has no inspector of migration and data. Setup decides this from evidence.

## What lives where

In this skill, the same for every project:

- `inspectors/code-principles.md` — the principles of clean code, each with the one inspector who answers
  for it, and the two rules every inspector applies: compare the new with the like, and leave the place
  cleaner than it was found.
- `inspectors/architecture-shapes.md` — the known shapes of architecture for a server, a web front end and
  an app, which the inspector of architecture recognises, proposes and grades by.
- `inspectors/<key>.md` — the standing duties of each inspector: its mandate, what to find out about a project,
  the yardstick of sound practice, what to check at a plan and at a review, when it refuses the stamp.
- `setup.md` — how the inspection is founded in a project.
- `sitting.md` — how a sitting runs, the form of a stamp, the record.
- `templates/` — the files setup writes.

In the project, written by setup:

- `.claude/inspection/charter.md` — the parts of the project, which inspectors sit for which part and why,
  where the written rules already live, how a change is built and tested.
- `.claude/inspection/rules/<key>.md` — the rulebook of one inspector: the project's practice turned into rules.
- `.claude/agents/inspector-<key>.md` — the inspector as an agent.
- `.claude/inspection/records/` — the records of sittings.

The skill's own files are at `${CLAUDE_SKILL_DIR}`. If that is not replaced by a path, use the directory this
file was loaded from. Inspectors are given absolute paths to their duties file in the brief.

## Which mode

The request: `$ARGUMENTS`

- `setup` — read `setup.md` and follow it.
- `plan` — read `sitting.md` and hold a sitting on the plan.
- `review` — read `sitting.md` and hold a sitting on the finished change.
- No mode named — decide and say in one line which you chose: no charter in the project means setup is needed
  first; a plan under discussion or plan mode means `plan`; otherwise `review` of the current branch.

One repository at a time. A product that lives in several repositories has a charter in each, and a change
that spans them gets a sitting in each.

## What holds in every mode

1. **Evidence, not opinion.** A rule cites the places in the code it was taken from. A finding names the place
   and tells concretely what goes wrong: who does what, and what wrong thing happens. A finding that cannot be
   told that way is a remark at most.
2. **The project's own way wins in a matter of taste.** Where sound practice allows several ways, the one the
   project already uses is the rule. Consistency is the point of the inspection.
3. **A harmful habit is not a precedent.** What the survey judged harmful, in many places or in one, is
   written under "Do not repeat":
   new code does the stated alternative even though old code does otherwise. Old code that the change does not
   touch does not block the change; it is still named, by rule 11.
4. **One owner per question.** Each rule and each finding belongs to exactly one inspector. Something outside
   an inspector's mandate is passed on in one line, not judged.
5. **Inspectors read; they do not edit.** No inspector changes a file, the git state, or anything outside the
   repository.
6. **A stamp is tied to what was inspected**, a commit or the text of a plan, and stops being valid when that
   changes. Never tell the user a change "passed the inspection" on the strength of an older stamp.
7. **The owner decides disputes.** A decision is written into the rulebook with its date, so the same question
   is not raised at the next sitting.
8. **One source for each rule.** A rule the project already has in writing (its instruction files, a lint
   rule, a guard test) is referred to, not copied.
9. **Speak to the user briefly and in their language.** The verdict first, then each refusal in one line that
   says what breaks and for whom. Details go in the record.
10. **The like is compared with the like.** A new thing is set beside the things of the same kind the project
    already has before it is judged. The same action behaves the same way wherever a person meets it, and one
    piece of logic has one home; a difference needs a reason that someone wrote down. What a person sees is
    the inspector of design's; one logic written in several places is the inspector of architecture's.
11. **Leave the place cleaner than it was found.** A quality problem in logic that the change alters, or one
    more copy of it, is fixed now, in a commit of its own, and blocks until then. A quality problem in old
    code that the change leaves alone does not block: the inspector names it, and a note is left at the place
    for the next person. A defect in behaviour found in old code is reported to the user as a question, not
    left as a note. Only what must change together is united.

Rules 10 and 11 are spelled out in `inspectors/code-principles.md`.
