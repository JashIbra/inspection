# Rulebook of the inspector of {domain} — {project}

Surveyed on {date} at commit `{commit}`.

Applies to: {the parts this inspector sits for, and how far for each.}

## Assessment

{Three to five lines: is this side of the project sound; its strongest points; its heaviest debts.}

## Adopted rules

The project's way. A change that breaks one of these is refused.

### {ID}-1. {One sentence that can be checked against a change.}

- Why: {what this rule protects.}
- As in: `{path:line}`, `{path:line}` — holds in {N} of the {M} places looked at.
- Enforced by: {the test or lint rule, or "the inspection only".}
- Part: {only when the rule holds for one part and not the others.}
- Passed on: {only when a neighbouring inspector owns a part of this question: which part, and to whom.}

## Written elsewhere

Rules the project already has in writing. They apply as rules of this rulebook, and the source wins over any
summary here.

- `{path}` — {what it covers.}

## Do not repeat

Habits found in the existing code and judged harmful. New code does the stated alternative. The places listed
are known debt: they are not fixed in passing, and they are not held against a change that leaves them alone.
A change that copies or extends the habit is refused.

### {ID}-2. {What new code does instead.}

- The habit: {what the old code does, and what concretely goes wrong because of it.}
- Seen in: `{path:line}`, `{path:line}` — {N} places.
- Enforced by: {a test or lint rule that already stops new cases, or "the inspection only".}

## Skills to load

{Only when the project has skills that hold this side's detailed rules: their names. The inspector loads them
before judging. Remove the section otherwise.}

## Owner's decisions

- {date}: {the question, and what the owner decided.}

## Open questions

Not decided yet. Until the owner decides, an inspector raises these as remarks, unless a refusal line of its
duties file covers the case: an open question is no licence to add one more way.

- {The two ways, the count of each in the code, and the recommendation.}

## No precedent yet

Points on which the project has no practice. The general duties apply, their refusal lines included, and the
first good solution becomes the precedent.

- {The point.}

## Retired rules

- {ID}, retired on {date}: {why it no longer holds.}
