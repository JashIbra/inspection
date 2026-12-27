# inspection — a panel of inspectors for a plan or a code review, for Claude Code

A Claude Code plugin with three skills. A change is checked by a panel of inspectors. Each inspector answers for one
side of quality, judges by rules taken from the project's own code, and ends with a stamp: approved, approved
with remarks, or refused. The change has passed when every inspector who was seated has approved it.

| Inspector of | Sits when |
|---|---|
| architecture | always |
| design | the project has a user interface and the change touches it |
| security | always |
| cross-platform | the project ships to more than one platform from shared code |
| migration and data | the project keeps data across releases and the change touches it |
| races | the change touches anything that can run at once or out of order |
| tests | the change alters behaviour |

A project gets only the inspectors that apply to it: a server without screens has no inspector of design.

## The three skills

| Skill | What it does |
|---|---|
| `/inspection-plan` | seats the inspectors on a plan, before any code is written |
| `/inspection-review` | seats the inspectors on the finished change of the current branch |
| `/inspection` | founds the inspection in a project, or studies the project again when asked |

You call the one you need by name; there is no mode to choose. Whichever of the first two is called first in
a project founds the inspection by itself and then holds its sitting, and the other one finds everything in
place: the project is studied once. `/inspection plan` and `/inspection review` still work and do the same
as the two skills.

The duties of the inspectors, the form of the stamp and the procedure lie in one place, the folder of the
skill `inspection`; the other two skills read them from there.

## How it works

1. **The founding, once per project.** The first call studies the code: how each side of the project is actually
   built, with counts of where each practice holds. Every practice is judged against sound practice and sorted:
   - *adopted* — the project's way, and sound: it becomes a rule;
   - *do not repeat* — harmful: new code does the stated alternative, old code is known debt;
   - *owner decides* — two ways compete, or the answer needs knowledge of the product.

   Setup writes into the project a charter, one rulebook per inspector and one agent per inspector.
2. **A sitting on a plan.** `/inspection-plan` seats the inspectors on a plan before any code is written.
3. **A sitting on a review.** `/inspection-review` seats them on the finished change of the current branch.

At a sitting the inspectors run in parallel and do not see each other's findings. Each returns a stamp that
names the commit or the plan it inspected, what it checked, what it found and what it could not check. A stamp
stops being valid when its subject changes. The session that runs the skill is the chair: it seats the
inspectors, checks every blocking finding against the code itself, and writes the record.

Inspectors only read. They never edit a file.

## What the inspectors judge by

- **The project's own rules**, taken from its code at the founding.
- **The duties of each inspector**, the same for every project.
- **The principles of clean code**, each given to one inspector, so that seven inspectors do not write one
  finding seven times. Where sound projects differ, the project's rulebook decides, not the book.
- **The like is compared with the like.** A new screen is set beside the screens that do the same job, and
  new logic beside the logic that already exists. The same action behaves the same way everywhere, and a
  difference needs a reason that someone wrote down.
- **Leave the place cleaner than it was found.** A quality problem in the logic a change alters, or one more
  copy of it, is fixed within the change. A quality problem in old code the change leaves alone does not
  block: the inspector names the place and writes a `TODO` note for it, and the session that holds the
  review puts the note there in a commit of its own, so that the next person who passes sees what to fix. A
  defect in behaviour is never left as a note: it goes to the owner as a question.

## What setup writes into the project

```
.claude/inspection/charter.md        the parts of the project, which inspectors sit and why
.claude/inspection/rules/<key>.md    the rulebook of one inspector
.claude/inspection/records/          the records of sittings
.claude/agents/inspector-<key>.md    the inspector as an agent
```

The rulebooks grow from real cases: a decision of the owner is written down with its date, and a defect that
no rule covered becomes a rule.

## Install

```
/plugin marketplace add JashIbra/inspection
/plugin install inspection@inspection-marketplace
```

Or copy the three folders under `plugins/inspection/skills/` into `~/.claude/skills/`, all three: the skills
`inspection-plan` and `inspection-review` read their files from the folder `inspection` beside them.

If the skills are useful to you, a star on [the repository](https://github.com/JashIbra/inspection) helps others find them.

## Cost

The founding reads the whole project with one agent per inspector and is the expensive step; run it on the most
capable model you have, because its rulebooks are applied at every later sitting. A sitting launches one agent
per seated inspector.

## License

See [LICENSE](LICENSE).
