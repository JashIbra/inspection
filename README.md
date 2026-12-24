# inspection — a panel of inspectors for a plan or a code review, for Claude Code

A Claude Code plugin and skill. A change is checked by a panel of inspectors. Each inspector answers for one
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

## How it works

1. **Setup, once per project.** `/inspection setup` studies the code: how each side of the project is actually
   built, with counts of where each practice holds. Every practice is judged against sound practice and sorted:
   - *adopted* — the project's way, and sound: it becomes a rule;
   - *do not repeat* — widespread but harmful: new code does the stated alternative, old code is known debt;
   - *owner decides* — two ways compete, or the answer needs knowledge of the product.

   Setup writes into the project a charter, one rulebook per inspector and one agent per inspector.
2. **A sitting on a plan.** `/inspection plan` seats the inspectors on a plan before any code is written.
3. **A sitting on a review.** `/inspection review` seats them on the finished change of the current branch.

At a sitting the inspectors run in parallel and do not see each other's findings. Each returns a stamp that
names the commit or the plan it inspected, what it checked, what it found and what it could not check. A stamp
stops being valid when its subject changes. The session that runs the skill is the chair: it seats the
inspectors, checks every blocking finding against the code itself, and writes the record.

Inspectors only read. They never edit a file.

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

Or copy `plugins/inspection/skills/inspection/` into `~/.claude/skills/`.

## Cost

Setup reads the whole project with one agent per inspector and is the expensive step; run it on the most
capable model you have, because its rulebooks are applied at every later sitting. A sitting launches one agent
per seated inspector.

## License

See [LICENSE](LICENSE).
