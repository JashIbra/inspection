# The inspection: what its skills share

Three skills use this folder: `inspection` (founds the inspection in a project, and studies the project again
when asked), `inspection-plan` (a sitting on a plan) and `inspection-review` (a sitting on a finished change).
They share one set of files, here, and one set of files in the project. Nothing is kept twice.

A change is checked by a panel of inspectors. Each inspector answers for one side of quality and for nothing
else, judges by rules taken from this project's own code, and ends with a stamp: approved, approved with
remarks, or refused. The change has passed the inspection when every inspector who was seated has approved it.

You, the session that loaded this skill, are the **chair**. The chair seats the inspectors, hands each the same
subject, checks what they bring back, and reports the verdict. The chair does not inspect in their place.

## The inspectors

| Key | Inspector of | A project has it when the part has |
|---|---|---|
| `architecture` | architecture | any code |
| `design` | design | a user interface |
| `security` | security | any code |
| `cross-platform` | cross-platform | more than one target built from shared code |
| `migration-and-data` | migration and data | data kept across releases |
| `races` | races | work that can run at once or out of order |
| `tests` | tests | behaviour |

A project gets only the inspectors that apply to it: a server with no screens has no inspector of design, an
app that stores nothing has no inspector of migration and data. Setup decides this from evidence. The table
is a summary: "Sits when" in each duties file decides, both whether a project has the inspector and whether
it sits on a particular subject.

One repository at a time. A product that lives in several repositories has a charter in each, and a change
that spans them gets a sitting in each.

## What lives where

In this skill, the same for every project:

- `inspectors/code-principles.md` — the principles of clean code, each with the one inspector who answers
  for it, and the two rules every inspector applies: compare the new with the like, and leave the place
  cleaner than it was found.
- `inspectors/examples.md` — one or two real defects for a rule, made general, so that the rule is easier
  to recognise in code. Not a list of what to look for.
- `inspectors/architecture-shapes.md` — the known shapes of architecture for a server, a web front end and
  an app, which the inspector of architecture recognises, proposes and grades by.
- `inspectors/paged-lists.md` — how to tell that a list needs to be loaded in parts, by number or by bookmark,
  and the ten events the inspector of architecture walks through for each such list.
- `inspectors/<key>.md` — the standing duties of each inspector: its mandate, what to find out about a
  project, the yardstick of sound practice, what to check at a plan and at a review, when it refuses the
  stamp.
- `common.md` — this file: what the three skills share.
- `setup.md` — how the inspection is founded in a project.
- `sitting.md` — how a sitting runs, the form of a stamp, the record.
- `lessons.md` — what to do when a defect that passed a sitting comes up later.
- `templates/` — the files setup writes.

All of these lie in the folder of this file.

In the project, written by setup:

- `.claude/inspection/charter.md` — the parts of the project, which inspectors sit for which part and why,
  where the written rules already live, how a change is built and tested.
- `.claude/inspection/rules/<key>.md` — the rulebook of one inspector: the project's practice turned into
  rules.
- `.claude/agents/inspector-<key>.md` — the inspector as an agent.
- `.claude/inspection/records/` — the records of sittings.
- `.claude/inspection/misses.md` — the defects the inspection missed, kept as cases to test the duties on.

Inspectors are given absolute paths to their files in the brief.

## The founding comes first

A sitting needs the project's files: the charter, and a rulebook and an agent for every inspector the charter
seats. A plan and a review use the same ones; neither has rulebooks of its own. Whichever skill is called
first in a project founds the inspection, and the other then finds everything in place.

The files are often ignored by git, and then a git worktree does not have them. In a worktree, look in the
main checkout (the first line of `git worktree list`) and use the files there; write there too.

Before a sitting, look at what the project has:

- **Everything**: the charter holds its line "Setup finished on …", and every inspector it seats has a
  rulebook and an agent. Go straight to the sitting. The project is never studied a second time on anyone's
  own initiative: a re-survey happens only when the user asks for it in words.
- **Nothing**: tell the user in one line that the inspection is not set up in this project yet and that the
  project is studied first, which takes long. Do not ask whether to do it. Follow `setup.md`, then hold the
  sitting you were called for. The questions that `setup.md` itself puts to the owner are still asked.
- **A part**: a setup was interrupted. It is not treated as done, and it is not started over: follow
  "Resuming an interrupted setup" in `setup.md`, then hold the sitting.

Plan mode lets no file be written, so nothing can be founded or finished there. In plan mode, with nothing
or only a part in place, tell the user in one line that the inspection has to be founded first, outside
plan mode, and stop.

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
   changes. Never tell the user a change "passed the inspection" on the strength of an older stamp; the one
   exception is the end of a review, "A review ends after two sittings" in `sitting.md`. Two things do not
   end a stamp: a commit that changes only comments, and the section "Inspection" that a
   sitting adds to a plan.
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
11. **Leave the place cleaner than it was found.** What the change alters or copies is fixed now and blocks
    until then; what it leaves alone is named and gets a note at the place; a defect in behaviour goes to
    the user as a question. Rule two of `inspectors/code-principles.md` is the full text.
12. **A miss is a lesson.** When a defect that passed a sitting comes up later, the session that learns of
    it follows `lessons.md` at once, unasked: why the inspector did not see it, which class of defect it is,
    and where the lesson is written so that the next inspector knows it beforehand.

13. **Both sides are read before the weight is set.** When the subject is one side of a product (the server of
    an app, the app of a server), a finding about what a person sends, sees or may do is checked in the code of
    the other side too, and the finding says in one line what that side does: can an ordinary person get there
    through the screens, or only somebody who sends requests by hand? The weight and the words to the user follow
    from the answer. A rule that stands only on the side of the screens is still a finding for the server when
    breaking it harms another person. Code of the other side that is not at hand is named under "Not covered".

Rules 10 and 11 are spelled out in `inspectors/code-principles.md`.
