# A sitting

A sitting puts one subject before the inspectors and ends with a stamp from each. There are two kinds: on a
plan, before any code is written, and on a review, when the change is finished.

A sitting needs the project's charter, rulebooks and agents: "The founding comes first" in `common.md` says
what to do before anything else. Briefs always carry absolute paths, so an inspector reads the right files
wherever it runs, a git worktree included.

The charter, the rulebooks and the agents are often ignored by git, and then a git worktree does not have
them. In a worktree without a charter, look in the main checkout (the first line of `git worktree list`)
and use the files there. Briefs always carry absolute paths, so an inspector reads the right files wherever
it runs.

## 1. Fix the subject

Every inspector must look at exactly the same thing.

- **Plan.** The text of the plan: a plan file, the plan of plan mode, or, when the plan exists only as
  conversation, write it down as text first. The subject is that text.
- **Review.** The finished change: everything on the current branch since it left the base branch named in the
  charter. Take the commit of `HEAD` and the merge base. If there are uncommitted changes, they are part of
  the subject and every stamp of this sitting is provisional until they are committed; say so in the report.

## 2. Seat the inspectors

Read the charter. Seat the inspector of security always. Seat each other inspector when the charter has it for
the part the subject touches, and its "Sits when" holds for this subject. When in doubt, seat. For every
inspector the project has that you leave out, write one line why; that line goes in the record, so that an
absent stamp is a stated decision and not a silence.

## 3. Brief them

Launch all seated inspectors in one message, so that they run in parallel and none sees another's findings.
Use the agent `inspector-<key>`. If that agent type is not available in this session, launch a general agent
and put the body of `.claude/agents/inspector-<key>.md` at the top of its brief.

Each brief holds:

- the kind of sitting: plan or review;
- the subject: the path or the full text of the plan; or the base branch, the merge base, the commit of
  `HEAD`, the command that shows the change, and whether uncommitted changes are included;
- absolute paths to the charter, to the inspector's rulebook, to its duties file in this skill, and to
  `inspectors/code-principles.md`;
- the form of the stamp (below).

Do not put your own opinion of the subject in a brief. An inspector who is handed a conclusion tends to return
it confirmed.

## 4. The stamp

Each inspector returns exactly this and nothing else:

```
STAMP
Inspector: <key>
Sitting: plan | review
Subject: <commit of HEAD, base and merge base, "+ uncommitted" if so; or the plan's path or title>
Verdict: APPROVED | APPROVED WITH REMARKS | REFUSED
Checked:
  <three to six lines: what was looked at and how; which rules were applied, which places were opened>
Blocking findings:
  1. <where: path:line, or the step of the plan>
     Rule: <id from the rulebook, or the line of the duties file>
     What goes wrong: <who does what, and what wrong thing happens>
     Instead: <what to do>
Remarks:
  1. <same form, shorter>
Debt seen nearby:
  1. <where: path:line>
     Note to leave: TODO: <what is wrong>. Also in: <the other places>. Should become: <one line>.
Defects seen nearby:
  1. <where: path:line> — <who does what, and what wrong thing happens>
For another inspector:
  <one line each: something seen outside this mandate, and whose it is>
Not covered:
  <what could not be checked, and why>
```

- **REFUSED** when there is at least one blocking finding. A finding is blocking when the subject breaks an
  adopted rule, copies or extends a habit listed under "Do not repeat", or meets a condition under "Refuses
  the stamp when" in the duties file.
- **Debt seen nearby** holds quality problems in old code that the subject leaves alone: a duplicate, two
  things that do one job, siblings that behave differently. It never blocks. The inspector gives the place
  and the text of the note, ready to be put there; it does not put it. At most five entries, the ones
  nearest to the subject. Old code that the subject alters, or copies once more, is not debt nearby: it is a
  blocking finding.
- **Defects seen nearby** holds wrong behaviour found in old code while reading: a wrong answer, a lost
  write, a missing check. It never blocks either, and it is never left as a note in the code.
- **APPROVED WITH REMARKS** when nothing blocks but something is worth saying: an open question of the
  rulebook, a point with no precedent yet, a suspicion that could not be shown.
- "Not covered" is filled in honestly. A stamp that claims more than was checked is worth less than no stamp.

At a plan, a blocking finding is also something the plan must say and does not: a plan that touches stored
data and does not say what happens to the rows that exist is refused for the omission.

## 5. Check what came back

- Open the place of every blocking finding and follow its "What goes wrong" yourself. If it does not hold,
  drop it, and keep the reason in the record. Then that inspector's verdict is recounted from what remains.
- Where two inspectors report one defect, keep it with the one whose mandate it falls under, by the borders
  written in the charter. If an adopted rule of either makes it blocking, it blocks.
- Pass each "For another inspector" line to that inspector if it was seated and has not reported the same.
  If it was not seated, seat it now for that point.
- Open the place of every entry under "Debt seen nearby" and "Defects seen nearby" as well, and merge the
  entries that several inspectors gave for one place.

## 6. Verdict of the sitting

- **Passed**: every seated inspector approved.
- **Passed with remarks**: every seated inspector approved, some with remarks.
- **Not passed**: at least one stamp is refused.

## 7. The record

- **Review.** Write the record from `templates/record.md` to `.claude/inspection/records/<branch>.md`, with
  slashes in the branch name replaced by dashes. A later sitting on the same branch is added at the top of
  the same file. The record is what makes a stamp checkable later: who stamped, which commit, what was
  checked, what was found, what was dropped and why.
- **Plan.** Add a section "Inspection" to the plan itself, with the stamps in short form: inspector, verdict,
  and the findings. In plan mode no other file can be written, and the plan is where its reader will look.

## 8. Report to the user

In the user's language and short. The verdict of the sitting first. Then one line per refused stamp: which
inspector, and what breaks and for whom, in plain words. Then the count of remarks. Then each defect seen
nearby, in one line, with the question whether to record it as a task. Then the count of debts seen nearby.
Then where the record is. Do not paste the stamps.

## 9. After the verdict

A sitting changes nothing. What happens next:

- **Plan.** Work the required changes into the plan and mark what changed. A revised plan goes back only to
  the inspectors who refused it. Every entry under "Debt seen nearby" becomes an item of the plan with a
  choice written beside it: fix it within this work, or leave it and put the note there.
- **Review.** Fix the blocking findings when the user asked for fixes or the project's own rules say that the
  session fixes review findings; otherwise list them and stop. A finding you believe is wrong goes to the
  owner with both sides of the argument; it is not dropped quietly.
- **Debt seen nearby.** The session that holds the review puts the inspector's note at each place, as a
  `TODO` comment in the comment form of that file. First it searches the place for a note that already says
  the same, and leaves that one as it is. All notes of one sitting go in one commit of their own, which
  changes nothing but comments. Where the project's written rules forbid such comments, the place is added
  instead to the "Seen in" list of the matching habit under "Do not repeat" in the rulebook, or that habit
  is proposed to the owner.
- **Defects seen nearby.** Nothing is changed. The user decides whether each becomes a task.

**The next sitting on the same branch.** A stamp belongs to its commit. After new commits, seat again every
inspector who refused, and every inspector whose side of the project the new commits touch; judge that from
the change between the stamped commit and `HEAD`. For the others, carry the stamp over and mark it in the
record: "carried from `<commit>`: nothing in its mandate changed since". When unsure whether a mandate was
touched, seat the inspector. A commit that only adds the notes of "Debt seen nearby" touches no mandate.

## 10. What the sitting teaches the rulebooks

The rulebooks are meant to grow from real cases:

- The owner overrules a finding: write the decision into that inspector's rulebook under "Owner's decisions"
  with the date, so that it is not raised again.
- A real defect was found that no rule covers and that could well recur: propose a rule to the owner in one
  line, and add it when they agree.
- An inspector could not decide by a rule: the rule is too vague. Reword it.
- A point with no precedent was solved well in this change: with the owner's agreement it becomes the
  precedent, and a rule.
