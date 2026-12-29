# When the inspection missed something

A defect that passed a sitting and came up later is a miss, whoever found it: the owner, a tester, another
session, the chair itself, or an inspector at a later sitting that read the same place before. The session
that learns of a miss takes it apart at once, without being asked and without waiting for the owner to notice
it, and tells the owner in one line afterwards what was missed and what was changed. A miss that is only fixed
will be missed again in the next change of the same kind.

## 1. Find out why it was not seen

Open the record of the sitting that passed the change, and the stamp of the inspector whose mandate the
defect falls under, by the borders written in the charter. Then name the cause. It is one of these, and it is
shown from the stamp and the files, not guessed:

- **The inspector was not seated.** The rule that decides who sits let it stay out.
- **No duty.** Nothing in its duties or its rulebook tells it to look at this.
- **A vague duty.** A line exists, and the inspector could satisfy it without finding the defect. The
  "Checked" lines of the stamp usually show how.
- **The place was not opened.** The duty is clear, and the stamp shows that the inspector did not read the
  place where the defect was: a sibling it did not open, a file the size of the change crowded out.
- **The rulebook is wrong.** The project's own rule calls the faulty way right, or lacks something particular
  to this project.
- **It was found and set aside.** The inspector named it, and the chair dropped it, or it came back as a
  remark and nobody acted on it.

## 2. State the lesson as a class of defect

The lesson is the kind of defect, not the case. Not "this button is active when nothing changed", but "the
same action behaves the same way for every role". The test of the wording: would it catch another defect of
the same kind, in another place, in another project? If it would catch only this one, it is still the case.

## 3. Put the lesson where it belongs

- **A general lesson**, one that any project could need, goes into the duties of the inspectors in the
  skill: `inspectors/<key>.md` or `inspectors/code-principles.md`. It names no project, no person and no
  fact of the project where it was learned.
- **Something particular to the project** goes into that project's rulebook: a rule, a habit under "Do not
  repeat", a member added to a family, each with its date. It is written at once and the owner is told,
  who may strike it. A rule proposed after an ordinary sitting waits for the owner's word; this one rests
  on a defect that already got through.

The duties must not grow with every lesson. First look for the line that should have caught the defect, and
sharpen it. A new line is added only when no existing line can carry the lesson, and the change then says
which lines were tried.

A rule stays general: a single case never becomes a rule. The case itself may become an example in
`inspectors/examples.md`, tied to its rule and written as that file says: short, general, naming nothing of
the project. A rule has one or two examples. A new miss that a rule already covers sharpens the rule or
replaces a weaker example; it does not add a third.

The skill's own repository is written by its maintainers: those for whom the skill's folder is a git
checkout they commit to. Someone who only installed the skill keeps a general lesson in the project's
charter, under "Lessons for the skill", where every inspector of that project reads it, and may offer it to
the maintainers.

## 4. Add the case to the set of known misses

Each project keeps `.claude/inspection/misses.md`. It lists:

- the misses: for each, the change (its commit and its base), what must be found, and by which inspector;
- a few clean changes: changes on which no blocking finding is right.

The set is how a change to the duties is proved. It refers to the project's own commits, so it lives in the
project and never in the skill's repository. No inspector is shown it, and no brief mentions it: an
inspector who knows what is expected proves nothing.

A case that became an example in the skill is weak proof from then on, because the inspector has read it.
Prove the rule on it before the example is written, and afterwards on other cases of the same rule that
the examples do not hold.

## 5. Prove the lesson

A lesson is accepted only when all three hold:

1. the inspector, seated again on the missed change with the new duties, finds the defect. Its brief gives
   the subject and nothing else: no word about what is expected;
2. the earlier cases of the set are still found. A new duty easily crowds out an older one, so the
   inspector is also seated with the duties as they were before the change: what only the old duties find
   is a loss, and becomes a case of the set;
3. the clean changes get no more empty findings than before.

If the inspector still does not find it, the duty is still badly written. Rewrite it and seat the inspector
again. One run proves little, because an inspector does not read the same way twice: a case found in one
run and missed in the next is a duty that is still too weak.

## 6. Tell the owner

In a few lines: what was missed, why the inspector did not see it, the class of defect, and where the lesson
was written.

## Three critics of the duties

A change to the duties is read by three critics before it is kept. They only read; the one who changes the
skill makes the corrections.

- **The catcher of misses** seats the inspectors on every case of the set, without hints, and counts what
  was not found.
- **The catcher of quibbles** reads the stamps of those sittings, the ones on the clean changes included,
  and counts the findings that are false, empty or not worth acting on.
- **The editor** reads the duties themselves for contradictions, repetitions and lines that can be read two
  ways.

After the corrections the first two go again. The change is kept by the three conditions of step 5.
