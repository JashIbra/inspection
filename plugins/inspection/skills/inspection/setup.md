# Setup: founding the inspection in a project

Setup answers two questions for each inspector: how is this side of the project actually built, and is that
sound? What is sound becomes a rule. What is harmful becomes a rule against repeating it. What is neither goes
to the owner. The result is the charter, one rulebook per inspector, and the inspector agents.

The rulebooks written here are applied at every later sitting, so a mistake in them repeats every time. Spend
the care here: use the most capable model available for the survey and for the checking in step 4. When the
user asked to keep the cost down, their word wins, and the report says which model surveyed.

Setup is started in one of two ways: by the user, with the skill `inspection`; or by a sitting that found no
inspection in the project (see "The founding comes first" in `common.md`). The steps are the same. Where
they differ, the step says so.

**A re-survey.** In a project where the inspection is complete, setup runs again only because the user
asked for it in words. Keep every entry under "Owner's decisions" and every rule id, survey again, and show
the user what changed (rules added, retired, reworded). A rule that no longer holds is marked retired with
the date, never deleted or renumbered.

**Resuming an interrupted setup.** "The founding comes first" in `common.md` says when a setup is complete.
Anything less is a setup that was interrupted. Do not start over and do not call it done; finish it:

- no charter: do steps 1 and 2 again, which is cheap. A rulebook that already exists is kept as it is;
- a seated inspector without a rulebook: survey that inspector alone, steps 3 to 7;
- a rulebook without its agent: write the agent from the template;
- everything there except the closing line: write the line.

Say in one line what was found and what is being finished.

## 1. Map the project

Before any inspector is seated, find out and write down:

- **Parts.** The separately built or deployed pieces (a server, a client app, an admin panel, a library), the
  path of each, what it is for, its stack.
- **For each part:** whether it has a user interface, which platforms it ships to, whether it keeps data
  across releases, how it runs work concurrently.
- **Where rules are already written:** the project's instruction files for assistants (`CLAUDE.md`,
  `AGENTS.md`; a person's own files outside the repository are not the project's), project skills, READMEs,
  documents, linter and formatter configuration, guard and architecture tests, CI.
- **How a change is checked:** the base branch, and the commands that build, test and lint each part.
- **Sibling repositories** that hold the rest of the product, if any.
- **Other review procedures** the project already has (a review skill, a checklist, a bot), so that the
  charter can say how the inspection stands beside each: instead of it, before it, or feeding it.

Survey the code as it is checked out and never switch branches for it. Write the branch and the commit into
the charter; when that branch is not the base branch, say so there, because some cited code is not merged
yet. On such a branch, list the files changed since the merge base (`git diff --name-only <merge base>`)
and give the list to every surveyor: that code is the change about to be judged, and it is not evidence
for a rule.

A run that another session or a schedule started has nobody to ask. Wherever a step below says to ask or to
tell the user, such a run decides by the evidence, writes what it would have asked under "Open questions",
and puts it in the final report to whoever started it.

## 2. Seat the inspectors

For each part, go through the seven duties files and decide by the "In a project" line of each one's "Sits
when" whether that inspector applies. Only one question is answered here: does this side exist in the part
at all. Whether an inspector sits on a particular change is decided later, at each sitting, by the "At a
sitting" line. Tell the user the result in one line per inspector: seated for which parts, and the
evidence. Name the inspectors that were not seated and why. Ask the user only when the evidence contradicts
itself.

## 3. Survey

Launch one surveyor per seated inspector, all in one message so they run in parallel. If this session cannot
launch agents, do the surveys yourself, one inspector after another, each written down before the next
begins. Launch one per
inspector per part only where two parts differ in stack or in how they are built (a server and an app; an app
and an admin panel with another architecture); parts that share both get one surveyor. A surveyor is a
general agent that only reads; give it:

- the absolute path of its duties file, with the instruction to work through "Survey" and to weigh what it
  finds against "Yardstick";
- the map from step 1, including where rules are already written, so that it reads those first;
- the kind of each part it surveys (server, client, library), so that it skips the survey points written for
  a kind the project does not have;
- a file to write its report to, outside the repository (the session's scratch folder); it returns that path
  and five lines of summary, never the report itself;
- the report it must return (below).

Do not tell a surveyor what you expect it to find.

**The surveyor's report.** For each practice it observes:

- the practice, in one sentence;
- evidence: at least three places as `path:line`, each with the whole text of that line copied, not
  shortened, and a count, "holds in N of the M places looked at". A harmful practice may rest on one place;
- the places that break it;
- whether it is already written down, and where; whether a machine enforces it, and which test or lint rule;
- the assessment against the yardstick: **sound**; **harmful** (with what concretely goes wrong because of it);
  or **contested** (two ways are both in wide use: the counts of each);
- a suggested wording for the rule.

A report holds at most about twenty-five practices, the ones that decide most changes, each in a dozen lines
at most; the rest are named in one line each at the end.

And three lists: yardstick points on which the project has no practice at all; wrong behaviour met while
reading (a lost write, a crash on bad input), one line each, which the chair passes to the user in the
final report; and an overall assessment of this side of the project in three to five lines, with its
strongest points and its heaviest debts.

Where a duties file asks for a number of places or a sample and the project has fewer, the surveyor takes
all there are and says the total. Where it asks about something the project does not have in that form
(migrations in a project that keeps one file, layers in a single module), the surveyor says so in one line
and judges the nearest thing the project has.

A practice counts as the project's way when it holds in the clear majority of the places where it could apply.
The count is what separates a convention from a coincidence, so a report without counts is sent back.

Where old code and recent code go different ways, the surveyor gives both counts, the whole project and the
code of the last few months, and the recent way is taken as the project's way: it is where the team is
going. Where the project's own documents contradict each other, the surveyor reports the contradiction and
which document matches the code. A surveyor runs nothing that takes long or reaches outside the repository:
durations and failures come from saved results and history, and the report says which source was used.
A surveyor ends its report with what was unclear in its duties file; pass those lines to the user, who may
want to improve the skill.

## 4. Check what came back

A surveyor can misread code, and a wrong rule is worse than a missing one.

- First check every cite by a script: the file exists, and the quoted text is on that line. A cite that fails
  goes back to its surveyor.
- For every proposed rule, open at least two of the cited places yourself: read the line and enough around it
  to see that the code does what the practice says. For every practice judged harmful, open all the cited
  places, and follow the harm it claims step by step. Drop what does not hold.
- Where one inspector had two surveyors, their reports become one rulebook: a practice both report is one
  rule with the count of each part, a practice of one part is a rule scoped to that part, and a question both
  raise is one question.
- Where two surveyors report the same practice, give it to the inspector whose mandate it falls under.
- Where a surveyor restated a rule that is already written, replace the restatement with a reference.

## 5. Sort into groups

- **Adopted.** The project's way, and sound, or a matter of taste where consistency decides. It becomes a
  rule. A change that breaks it is refused. A rule the project already states in a document is not adopted a
  second time: it is one line under "Written elsewhere". A practice that only a test enforces, or only
  comments describe, is adopted, with the test named under "Enforced by". So the count of adopted rules is
  the count of rules that were not written before.
- **Do not repeat.** Harmful, whether widespread or found in one place that the next change could copy. The
  rule states what new code does instead. The existing places
  are listed as known debt: they are not fixed in passing during unrelated work, and they are not held against
  a change that leaves them alone. A change that copies or extends the habit is refused.
- **Owner decides.** Two ways compete; or the project departs from the yardstick and changing course would be
  costly; or the answer needs knowledge of the product. A practice that does harm whatever the owner
  answers goes under "Do not repeat"; one whose harm depends on the answer waits here.
- **No precedent yet.** The project has nothing on this point. The inspector applies its general duties, and
  the first good solution becomes the precedent.

Keep each rulebook to the rules an inspector needs in order to decide, usually ten to thirty. General practice
already stands in the duties file and is not copied into the rulebook; a rulebook holds what is particular to
this project.

## 6. Put the open questions to the owner

When a part has no architecture or no tests, the proposed shape or way of testing is the first question:
the rules for new code depend on the answer. Then the rest, all at once, each as a short choice: the two
ways, the count of each in the code, what each costs, and your recommendation. Write every answer into the
rulebook under "Owner's decisions" with the date. Questions left
unanswered stay under "Open questions"; what an inspector does with them meanwhile is said in the rulebook
template.

## 7. Write the files

From `templates/`:

- `.claude/inspection/rules/<key>.md` from `rulebook.md`, one per seated inspector;
- `.claude/agents/inspector-<key>.md` from `agent.md`, one per seated inspector;
- `.claude/inspection/charter.md` from `charter.md`, without its closing line.

When every file is written, and only then, add the closing line of the charter, "Setup finished on …". It
is what tells a later call that the founding is complete.

Write a rule as one sentence that can be checked against a change, then why it exists, then where the code
shows it. Give each rule an id with its inspector's prefix: `ARCH`, `DES`, `SEC`, `XP`, `DATA`, `RACE`,
`TEST`. One
series of numbers runs through "Adopted rules" and "Do not repeat" together; ids never change.

In the agent template, `{model}` is `inherit` by default, so that an inspector runs on the session's model.
`{effort_line}` is the line `effort: high` for the inspectors of security, of migration and data, and of
races, because their defects are the costliest to miss; for the others the line is removed. Use what the user
asks for instead when they name models or effort, and write the choice into the charter under "Models". A
wish to keep the cost of one run down sets the model of that run's agents, not the `{model}` of the files.

`{more_tools}` and `{mockup_step}` are removed, the second with its empty line, for every inspector but the
inspector of design, and for it too when the mockups are files of the repository, which it reads as any
file. When the design source is opened through a connector, a design tool this session reaches by tools of
its own:

- `{more_tools}` is a comma and the connector's tools that only read: the one that lists the frames of a
  file, the one that returns a frame as values, the one that shows a frame as a picture, and any call the
  connector asks for before a read. Take the names from this session's own list of tools, spelled as they
  are there. No tool that writes to the design file. The names can differ in another person's session,
  so a tracked agent file may need this line changed there: say so in the charter.
- `{mockup_step}` is point 4 of "Before you judge":

  ```
  4. The mockup, before you read what the subject says about it. Your duties file tells under "At a plan"
     what each case asks of you; this is how it is done here.
     - There is a link: open it yourself: {which tool lists the frames, which reads one frame, and in which
       order; the limit of calls, and what to do when a call is refused for the limit}. Pictures from the
       disk or from the brief are not used.
     - A screen has no link, or the design tool does not open: do not go on with what you have. Return the
       request in place of the stamp: {how a link to a frame is copied in this design tool, and how the
       tool is connected to a session}.
     - The brief says that the user has no link: judge by the pictures, and say so in the stamp.
  ```

Write into the charter, under "Design source", where the mockups live and by what a session opens them.
When the project keeps its mockups in a design tool and this session has nothing to open them with, tell
the user at once, with the way to connect it: until then the inspector of design asks for it at every
sitting.

Write the rulebooks and the charter in the language the project's own documents use.

The session that writes the agent files may not get the new agent types until it is started again; a sitting
held in the same session uses the fallback described in `sitting.md`.

Check whether git ignores `.claude/inspection/` and `.claude/agents/` in this repository and tell the user:
ignored files stay on this machine, tracked ones are shared with the team. Do not force-add an ignored path
and do not change the ignore rules; that choice is the owner's.

## 8. Try the rulebooks once

Hold a review sitting (see `sitting.md`) on the latest change merged into the base branch: the subject is
its merge commit against that commit's first parent, read at the merged state as "A review of something
that is not checked out" in `sitting.md` says. In each brief ask for one
more field after the stamp, "Rulebook trouble": the rules by which the inspector could not decide, and the
rules that fired on code it judges sound. The purpose is to
test the rulebooks, not that change: a rule by which an inspector could not decide is too vague and gets
reworded; a rule that fires on sound code is wrong and gets fixed or dropped. Tell the user that this was a
trial. Skip this step when the user asked to keep the cost down, when nobody is there to read its result, or
when
the base branch has no merged change yet, and say that it was skipped and why. Skip it too when a sitting
started this setup: the sitting that follows is the first trial of the rulebooks.

## 9. Report

Short, in the user's language:

- first, any grade "rework advised" or "rebuild advised" from the inspector of architecture or of tests:
  what is broken, what it keeps producing, and the way out that the inspector advises;
- the verdict on the project, one line per inspector: sound, sound with debts (the heaviest one named), or
  unsound in a named respect; for architecture, also the shape found in each part, or that none was found;
- how many rules were adopted, how many habits are marked "do not repeat", how many questions wait for the
  owner;
- where the files are, and whether git tracks them.

The detail is in the rulebooks. Fixing the debts is separate work, started only when the owner asks.

When a sitting started this setup, keep the report to those lines and go on to the sitting at once.
