# A sitting

A sitting puts one subject before the inspectors and ends with a stamp from each. There are two kinds: on a
plan, before any code is written, and on a review, when the change is finished.

A sitting needs the project's charter, rulebooks and agents: "The founding comes first" in `common.md` says
what to do before anything else. Briefs always carry absolute paths, so an inspector reads the right files
wherever it runs, a git worktree included.

A run that another session or a schedule started has nobody to ask. Wherever a step says to ask or to tell
the user, such a run decides by the evidence, marks every choice that was the user's to make as "proposed",
and puts the questions in its final report.

## 1. Fix the subject

Every inspector must look at exactly the same thing.

- **Plan.** The text of the plan: a plan file, the plan of plan mode, or, when the plan exists only as
  conversation, write it down as text first. The subject is that text.
- **Review.** The finished change: everything on the current branch since it left the base branch named in
  the charter. Take the commit of `HEAD` and the merge base; the change is `git diff <merge base> <HEAD>`.
  Uncommitted changes that belong to the change are part of the subject, and every stamp of this sitting is
  then provisional until they are committed; say so in the verdict and in the report. An uncommitted file
  that has nothing to do with the change is left out and named in the report. The inspection's own files
  are never part of the subject.
- **A review of something that is not checked out**: another branch, a range of commits, an older change.
  The subject is that range, and the files on disk are not it. Say so in each brief and tell the
  inspectors to read the code as it stood at the head of the range (`git show <commit>:<path>`,
  `git grep <pattern> <commit>`). The record is named after the branch, or after the range.

**The plan goes to a review too.** What was promised and not built is in no diff, so an inspector who is given only the
diff cannot see it. For a review the chair gathers everything that says what the work had to do: the plan in its latest
text, the brief the work was built by, and what the user decided or changed after the plan was written. It looks where the
project keeps its plans and in the conversation. When the plan was changed on the way, the latest word counts, and the
brief says what replaced what. When nothing is found, the chair asks the user where the plan is; "there was no plan" goes
into the brief and the record as an answer, never as the chair's guess.

## 2. Seat the inspectors

Read the charter. Seat the inspector of security always. Seat each other inspector when the charter has it
for the part the subject touches and the "At a sitting" line of its "Sits when" holds for this subject. When
in doubt, seat. A removal is a change like any other, also one the user decided: what the removed code did is
now left to somebody else, and the inspector of architecture checks to whom. A subject outside every part the
charter names gets the inspectors of architecture and of security, and the report tells the user that the
charter does not cover it. For every inspector the project has that you leave out, write one line why; that
line goes in the record, so that an absent stamp is a stated decision and not a silence.

**The mockups come before the seats.** When the subject has screens, gather the link to the mockup of each
one from the plan, the task and the user's words. For a screen that has none, ask the user before anybody
is seated: the link to its frame, or the word that the screen has no mockup, or that a mockup exists only
as pictures and there is no link. The answer goes into the brief of the inspector of design as it was
given. An inspector that is left to find out for itself judges by what lies on the disk.

## 3. Brief them

Launch all seated inspectors in one message, so that they run in parallel and none sees another's findings.

Use the agent `inspector-<key>` when it is this project's: its definition is the file
`.claude/agents/inspector-<key>.md` of this repository. A session can offer agents of the same name that
belong to another project, or none yet. Then launch a general agent whose brief begins with the order to
read that file, by its absolute path, and to work as it says, on the model and the effort the file names
where the launcher allows it. If this session cannot launch agents at all, take each inspector's seat in
turn yourself: read its agent file, its rulebook and its duties, write its stamp before you open the next
one's files, and say in the report that one reader held every seat.

Every brief begins with the order to read the agent file anew from the disk, by its absolute path, and to go by it where it
differs from what the inspector was started with: a session that was open before the file was improved still starts the old
one. In a linked worktree the agent files, the charter and the rulebooks are taken from the main checkout when git ignores
them, since a worktree holds only the copy made with it.

The inspector of design opens the mockup itself, so it needs the tools the charter names under "Design
source". An agent file written or changed during this session may take effect only in a new one: before
the launch, see that the agent this session offers really lists those tools. If it does not, launch a general
agent with the order to read the agent file, as above. If this session cannot reach the design source at
all, say so to the user before the sitting starts, with the way to connect it.

Each brief holds:

- the kind of sitting: plan or review;
- the subject: the path or the full text of the plan; or the base branch, the merge base, the commit of
  `HEAD`, the command that shows the change, and whether uncommitted changes are included;
- at a review, what the work had to do (section 1): the paths of the plan and of the brief the work was built by, the
  user's later decisions in words, or "there was no plan", as the user said. Every inspector gets them; the inspector of
  architecture ticks them;
- what is known of builds and test runs on the subject: from the commit messages, from the automatic run,
  or from a run the chair made itself; or "none known". Inspectors run nothing, so this is their only
  evidence of a run;
- absolute paths to the charter, to the inspector's rulebook, to its duties file in this skill, and to
  `inspectors/code-principles.md`;
- for the inspector of design: every link to a mockup of a screen the subject touches, each beside the
  screen it belongs to; "no mockup" for a screen that has none; and, only when the user has said so, "the
  user has no link" with the pictures to judge by. The chair hands over the links and does not retell the
  mockup;
- when the product has another side in another repository (the app of a server, the server of an app): the
  absolute path to its code on the branch of the same work, or on the branch it is released from, and the order
  to go by rule 13 of `common.md`; "not at hand" when it is not on this machine;
- the form of the stamp with the rules under it: section 4 of this file, pasted or given by its path.

**What counts as the user's decision.** Before the briefs go out, the chair finds the user's own words behind every
rule of the subject that is marked as decided by them, and lists those rules in the brief with the words. A heading
"decided by the user" proves nothing: a session writes its own choices, and habits copied from the present code,
under it too. Whatever has no words behind it is a choice like any other; the brief says so for the rest of the
subject as a whole, the inspectors judge it, and the chair asks the user about it. An inspector takes nothing as
exempt that the brief does not list.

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
Siblings compared:
  <the things of the same kind that were opened, one line each. The inspector of design gives here the
   table of each action: rows are the steps of the action, columns the screens, each cell a few words and
   the place in the code, or "none". "No siblings" when the subject has none>
Mechanisms:
  <the inspector of architecture only: every mechanism of the subject (code-principles.md, rule one, step 1), one
   line each: how the subject does it | how the project does it, with places and the library or shared part |
   same, different with the written reason, or a finding. "searched, none" where the project has no other>
Promises:
  <the inspector of architecture at a review only: every promise of the plan about what the product does, one line for each
   place it names (each program, each platform, each role): the promise in a few words | path:line that keeps it, or
   "not built", or "built differently: ...". "There was no plan" when the brief says so>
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
  1. <where: path:line> — <who does what, and what harm comes of it to whom>
For another inspector:
  <one line each: something seen outside this mandate, and whose it is>
Taken on trust:
  <every fact or decision of others that a conclusion rests on and that was assumed, not seen. "Nothing", or no stamp:
   the request goes in its place>
Not covered:
  <what was not looked at, and why; no conclusion is drawn about it>
```

**The whole picture comes before the stamp.** Every inspector reads what the work had to do, then the code, and then asks
itself whether it has everything its verdict rests on. What is missing it looks for itself first. What it cannot find, and
without which the verdict could be wrong, it asks for: it returns the request below in place of the stamp, everything in
one request, and does not go on. It neither guesses nor approves with a hole. The sign is a gap
it fills from its own head ("probably meant so"): a fact or a decision of others is seen or asked for, however small it
looks. Judging what was seen is its own work and is never asked about. What was not looked at, and nothing is concluded
about, is a line under "Not covered". The inspector of design asks in this way for the link to the frame
of every screen that has none, and for the design tool when it does not open (its duties file, "At a plan").

```
REQUEST
Inspector: <key>
Sitting: plan | review
Missing:
  1. <what: a file, a decision, the link to the frame of a screen, a fact about stored data>
     Looked for: <where, and what was found: nothing, a picture, a link that did not open and what the tool answered>
     Why the verdict needs it: <what could be judged wrongly without it>
     How to give it: <who has it, or how to get it: copy the link to the frame in the design tool>
```

**REFUSED** when there is at least one blocking finding. At the second sitting of a review fewer things block:
section 9, "A review ends after two sittings". Otherwise a finding is blocking when the subject breaks an
adopted rule, copies or extends a habit listed under "Do not repeat", or meets a line under "Refuses the
stamp when" in the duties file. Three borders decide the cases that are argued most:

- A refusal line of the duties file holds even where the rulebook keeps the matter as an open question or
  has no precedent for it: a question being open is no licence to add one more way. An open question or a
  missing precedent that no refusal line covers is a remark.
- An exception recorded in the rulebook covers the places that stood when it was recorded. A subject that
  adds one more case to it extends it, and that blocks, unless the rulebook says the exception is open.
- Old code that the subject alters, copies once more, or newly feeds into something (a new caller of an
  unsafe function, a stale value now stored) is the subject, and is judged by these same rules.

A blocking finding rests on something that can happen with the code as it stands: a person's action, a
request, a value the code can really receive. A finding whose trigger is a case that does not exist yet (a
third kind nobody has added, an answer the other side cannot send) is a remark. A wrong or stale comment
never blocks.

At a plan nothing is built yet. A refusal line that speaks of what was written, built or run holds there as
what the plan must promise: a plan that touches stored data and does not say what happens to the rows that
exist, or that changes behaviour and names no test for it, is refused for the omission.

**APPROVED WITH REMARKS** when nothing blocks but something is worth saying: an open question of the
rulebook, a point with no precedent yet, a suspicion that could not be shown.

**Remarks** ask for something in this subject. A point whose answer is "nothing in this change" is left
out, and so is a practice the rulebook already accepts. Wording of comments and documents, and leftovers
of the edit (an unused import, a type made wider for nothing), are gathered into one remark at most. What
only a run or a person could confirm goes under "Not covered", unless a refusal line names it.

**An offer** is a remark that starts with "Offer:": nothing is broken, but the person's way could be shorter or clearer.
It says what the person does now, what they would do then, and what it costs. The chair has a small one that breaks no
decision and moves nothing else on the screen done, and tells the user in one line. A larger one, or one that changes a
rule or departs from the mockup, goes to the user as a question.

**Debt seen nearby** holds quality problems in old code that the subject leaves alone: a duplicate, two
things that do one job, siblings that behave differently. It never blocks. Nearby means the files the
subject touches and the siblings opened for rule one; a place reached only by a search of the whole
repository is not nearby, and a wrong word in a comment or a document is not debt. The inspector gives the
place and the text of the note, ready to be put there; it does not put it. At most five entries, the ones
nearest to the subject.

**Defects seen nearby** holds wrong behaviour found in old code while reading: a wrong answer, a lost
write, a missing check. It never blocks either, and it is never left as a note in the code. Each entry goes
to the user as a question, so it says who does what and what harm comes of it to which person. "The server
does not check X" with no harm named is not a defect: before writing it, ask what the value is for and
whether a person may rightly give a different one. What a person states about themselves so that they can
be answered (a name to be called by, an address for the reply) is theirs to state. That it could be
somebody else's is true of every such field, and it is no defect while the server gives nothing and changes
nothing on the strength of it. A missing check through which a person reads or changes what belongs to
somebody else has its harm and is listed with it. Only a defect whose trigger the inspector has shown in
the code is listed; one that hangs on something not verified (what another system sends, a state nobody was
seen to reach) is one line under "Not covered".

**Not covered** is filled in honestly. A stamp that claims more than was checked is worth less than no
stamp.

## 5. Check what came back

- Open the place of every blocking finding and follow its "What goes wrong" yourself. If what it says of the
  code does not hold, drop it and keep the reason in the record; that inspector's verdict is then recounted
  from what remains. A finding whose facts hold but whose rule you think wrong is not yours to drop: it
  goes to the owner with both sides of the argument. When the owner overrules it, the verdict is recounted
  in the same way, and the record shows both.
- A stamp given on the wrong subject, another commit or another text, is not checked: seat that inspector
  again and record the first stamp as dropped.
- A stamp of the inspector of design that approves a subject with sibling screens and carries no table of
  the actions goes back to that inspector for the table.
- A stamp of the inspector of architecture without the list "Mechanisms", or with a mechanism of the subject left
  out of it, goes back to that inspector for the list. The chair reads the change for mechanisms itself.
- A stamp of the inspector of architecture at a review without the list "Promises", or with a promise or a place of the
  plan left out of it, goes back to that inspector for the list. The chair compares the list with the plan itself, line
  by line; a sitting without this list has no verdict.
- The stamp of the inspector of design accounts for every frame of the brief, the frames of loading, empty and
  failed states included: opened, or not opened and why. A frame that is in neither list sends the stamp back,
  and so does an approval while a frame of a changed screen was left unopened.
- A stamp of the inspector of design on a subject with mockups that names no frame by its id under
  "Checked" was given on words about the mockup: it goes back to that inspector with the links. So does a
  stamp that judged a frame by a picture while a link was given, or while the brief did not say that the
  user has no link.
- A request in place of a stamp holds the sitting: it has no verdict until the request is answered. The chair first looks
  for the answer itself in the plan, the conversation and the code, and gives it with its source; what only the user knows
  is passed to the user as it stands. The chair never answers with a guess and never tells the inspector to go on without
  it. Then the inspector is seated again with the answer in the brief. "There is no link to a frame" is an answer too: the
  words go into the brief, with the pictures the user points to, and the inspector judges by the pictures. In a run with
  nobody to ask, the request goes into the report, and the sitting ends without that stamp and without the verdict
  "passed".
- A request goes back only when the answer lies in the places the brief named, or when it asks the chair to judge what the
  inspector has seen itself.
- A stamp with a line under "Taken on trust", or without that field, goes back and counts as no stamp.
- An approval that names under "Not covered" something its verdict rests on goes back: the inspector finds it or asks.
- Where two inspectors report one defect, keep it with the one whose mandate it falls under, by the borders
  written in the charter. If an adopted rule of either makes it blocking, it blocks.
- Pass each "For another inspector" line to that inspector if it was seated and has not reported the same.
  If it was not seated, seat it now for that point.
- Open the place of every entry under "Debt seen nearby" and "Defects seen nearby" as well, and merge the
  entries that several inspectors gave for one place. A defect goes to the user only with its harm: who
  does what, and what a person loses by it. Where the entry names none and the place shows none, drop it
  and keep the reason in the record.

## 6. Verdict of the sitting

- **Passed**: every seated inspector approved.
- **Passed with remarks**: every seated inspector approved, some with remarks.
- **Not passed**: at least one stamp is refused.

A sitting with provisional stamps says "provisional" beside its verdict.

## 7. The record

- **Review.** Write the record from `templates/record.md` to `.claude/inspection/records/<branch>.md`, with
  slashes in the branch name replaced by dashes. A later sitting on the same branch is added at the top of
  the same file. The record is what makes a stamp checkable later: who stamped, which commit, what was
  checked, what was found, what was dropped and why.
- **Plan.** Add a section "Inspection" to the plan itself: for each inspector its verdict and its blocking
  findings; what the chair dropped and why; the rounds, if the plan was revised; the choices marked as
  proposed. In plan mode no other file can be written, and the plan is where its reader will look.

## 8. Report to the user

In the language the user writes in, or the language of the project's documents when the user wrote nothing,
and short. The verdict of the sitting first. Then one line per refused stamp: which inspector, and what
breaks and for whom, in plain words. Then the count of remarks. Then each defect seen nearby, in one line,
with the question whether to record it as a task. Then the count of debts seen nearby. Then where the
record is. Do not paste the stamps.

## 9. After the verdict

The sitting itself changes no code. What happens next:

- **Plan.** Work the changes that the blocking findings require into the plan and mark what changed. The
  revised plan goes back to the inspectors who refused it and to every inspector whose side the revision
  touches; the other stamps are carried and marked so. At most two revisions in one run; after that the
  plan is reported as it stands. A change that needs a choice about the product is the user's: ask, or in a
  run with nobody to ask, write it as proposed. Every entry under "Debt seen nearby" becomes an item of the
  plan with a choice written beside it: fix it within this work, or leave it and put the note there.
- **Review.** Fix the blocking findings when the user asked for fixes or the project's own rules say that the
  session fixes review findings; otherwise list them and stop.
- **Debt seen nearby.** The session that holds the review puts the inspector's note at each place, as a
  `TODO` comment in the comment form of that file. First it searches the place for a note that already says
  the same, and leaves that one as it is. All notes of one sitting go in one commit of their own, which
  changes nothing but comments; the record names that commit. A run that may not change files lists the
  notes in the record as not placed. Where the project's written rules forbid such comments, the place is
  added instead to the "Seen in" list of the matching habit under "Do not repeat" in the rulebook; when no
  habit matches, the habit is proposed to the owner.
- **Defects seen nearby.** Nothing is changed. The user decides whether each becomes a task.

**The next sitting on the same branch.** A stamp belongs to its commit. After new commits, seat again every
inspector who refused, and every inspector whose side of the project the new commits touch; judge that from
the change between the stamped commit and `HEAD`. For the others, carry the stamp over and mark it in the
record: "carried from `<commit>`: nothing in its mandate changed since". When unsure whether a mandate was
touched, seat the inspector. The stamp of security is never carried. The one exception, for every inspector:
a commit that changes only comments, such as the notes of "Debt seen nearby", touches no mandate and ends
no stamp.

**A review ends after two sittings.** A careful reader can always find one more thing, so without a limit the
fixing never ends.

- The first sitting reads the whole change, and everything it has to say is said there.
- The second reads the fixes: whether each blocking finding is gone, and what the commits since the stamp
  brought. The brief gives the inspector its own first stamp and says that this is the second sitting. Here
  a finding blocks only when a blocking finding of the first sitting is still there, or when a person is
  harmed: wrong or lost data, something of theirs shown to somebody else, a crash, an action that does not
  work, a screen that differs from its mockup so that a person sees it. Anything else that is new, a broken
  rule of the code or a missing test included, is a remark.
- There is no third sitting. What the second one blocks is fixed, and the chair opens each place, sees that
  the harm is gone and writes it into the record with the commit: the verdict is then "passed, last fixes
  confirmed by the chair". A fix that does not hold goes back to be fixed, not to the inspectors.
- The remarks of the second sitting are handed to the user as one list. They start no further round.

The count starts again when the branch gets new work that is not a fix, or when the user asks for one more
sitting in words. A merge of the base branch does not start it again.

## 10. What the sitting teaches the rulebooks

The rulebooks are meant to grow from real cases. A defect that a sitting let through and that came up later
is handled by `lessons.md`. The rest:

- The owner overrules a finding: write the decision into that inspector's rulebook under "Owner's decisions"
  with the date, so that it is not raised again.
- A real defect was found that no rule covers and that could well recur: propose a rule to the owner in one
  line, and add it when they agree.
- An inspector could not decide by a rule: the rule is too vague. Reword it.
- A fact in a rulebook turned out wrong: correct it, with the date, and say so in the report.
- A point with no precedent was solved well in this change: with the owner's agreement it becomes the
  precedent, and a rule.
