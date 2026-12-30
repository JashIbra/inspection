# Principles of clean code, and who answers for each

Every inspector reads this file with its duties file: the two rules at the top, then its own section.
`examples.md`, beside this file, shows a defect or two for some of the rules. The examples illustrate a
rule; they are not the list of what to look for.

The principles are the ones the trade agrees on for code that people can keep changing. Their fullest statement
is Robert C. Martin's book "Clean Code"; this file restates, in its own words, the part of that book an
inspection can check, and gives each principle one owner, so that seven inspectors do not write one finding
seven times.

How the principles are applied:

- **The project's rulebook wins.** Where sound projects differ (see "Left to the project" at the end), the
  rulebook says which way this project took, and a principle of this file is never raised against it.
- **A principle is applied to what the change writes or alters.** Old code is handled by rule two.
- **"Blocks" is a ground for refusal; everything else in this file is a remark**, unless the inspector's own
  duties file refuses for it. A blocking finding still needs its evidence: the place, who does what, and
  what wrong thing happens.
- **At most five remarks from this file in one stamp**, the ones that will cost the most. A remark that says
  only "this could be cleaner" is not written.

## Rule one: the like is compared with the like

A new thing is never judged alone. Before the stamp, it is set beside the things of the same kind the project
already has. The same action behaves the same way wherever a person meets it, and one piece of logic has one
home. A difference is allowed only with a reason that someone wrote down.

How to do it:

1. **Name the kind** of each thing the change adds or alters: what job it does (a form that edits a record, a
   list with a search, a confirmation before a deletion, a check of input, a calculation, a mapping, an entry
   point for one kind of request).
   Name every **mechanism** the change builds or a plan calls for as well: machinery that is not about this
   feature at all (loading a list part by part, a retry, a cache, a queue, a timer, a search that waits for
   typing, a sync). For each one search how the project already does that job in other features, and with which
   library or shared part: the dependencies in the build files and the shared folders are read for it. The list
   goes into the stamp whole, one line for each mechanism; "searched, none" is an answer, silence is not.
2. **Find its siblings**: the things that do the same job for another role, another kind of record or another
   screen. Search for the other users of the same shared component or base type; for the same label, title or
   resource text; for the same verb in names (edit, save, submit, delete, invite); for the other callers of
   the same function of the layer below; and look in the neighbouring folders of the same feature. A change
   that adds a third role to a product with two has siblings by definition: the first two.
3. **Read the siblings**, all of them when there are five or fewer, otherwise at least three. Do not stop at
   their names: open each one and follow the same points as in the new thing.
4. **Set them side by side**, in two passes. First, what each one offers: write down, for the new thing and
   for every sibling, the full list of what it can do, the parts that are easy to miss included (a gesture,
   a retry, a refresh, a way back). Something a sibling offers and the new thing lacks, or the reverse, is
   a difference like any other, and it is the one most often missed, because nothing in the new code points
   at what is not there. Second, everything they share is followed along its whole life, from the moment it
   becomes available to the last thing that can happen after it, step by step, in the new thing and in each
   sibling. Comparing the one point somebody named (a button, a check) and stopping there is how the other
   differences of the same action get through. The owner's section below lists the steps.
5. **For each difference, look for the reason**: in the plan, the rulebook, an owner's decision, a comment at
   the place, the design source or the specification of the new thing where it shows this very point. A
   reason says why the things should differ. A sentence that only states the difference ("only
   this one has it") is a description, not a reason. A reason found: no finding. No reason: a finding.
6. **When the siblings already disagree with each other**, the change may not add one more way, and may not
   quietly pick one. The finding names each way with its places and the count. Which way is right is taken
   from the rulebook, or put to the owner as a question when the rulebook does not say.

Who owns what:

- What a person sees and can do: the inspector of design.
- One logic written in several places: the inspector of architecture.
- Within its own mandate every other inspector uses the same method: a new entry point gets the checks its
  siblings have (security); a new piece of started work is owned and stopped as its siblings are (races); a
  new feature gets the kinds of tests its siblings have (tests); a new platform call sits behind the same
  seam as its siblings (cross-platform); a new migration is written and tested as its siblings are (migration
  and data). A difference found this way is judged by that inspector's own rules.

**What a person is told.** A plan or a change that begins to tell somebody things (a new role, a new recipient, a new
channel) is not judged by the messages it lists: the list holds what the mockup showed or the author remembered. Start
from the events. Write down everything that can happen to what this person follows: its states and every passage
between them, who acts on it, its beginning and its end; and every message the product already sends to anybody about
the same thing. Beside each event stands the decision: told at once, only seen on the screen, or not told, with the
reason. An event that changes what the person can do or expects, and has no decision, is a finding; at a plan it goes to
the owner as a question. The list goes into the stamp. It is owned by the inspector of design, and by the inspector of
architecture where no inspector of design sits.

**The test of a true duplicate.** Two pieces of code are one logic when a change of the rule tomorrow would
have to be made in both. They are united. Two pieces that only look alike today, and would change for
different reasons, stay apart, and no finding is written about them. Uniting things that merely resemble each
other is a defect of its own.

## Rule two: leave the place cleaner than it was found

Every inspector applies it, and it has three cases.

1. **The change alters a piece of logic that has a quality problem, or adds one more copy of it.** It is
   fixed now, in a commit of its own, and until then it blocks. A third copy of a rule that already lives in
   two places is the change's problem, not old debt. So is wrong behaviour in old code that the change
   newly feeds into something: a new caller of an unsafe function, a stale value now stored.
2. **A quality problem in old code that the change leaves alone**: a duplicate, two components that do one
   job, siblings that behave differently. It does not block. The inspector names the place under "Debt seen
   nearby" and writes the text of a `TODO` note for it: what is wrong, where the other places are, and how
   it should become, so that the next person who passes sees at once what to fix. The inspector changes no
   file. What the chair does with the note, at a review and at a plan, is in `sitting.md`, section 9.
3. **A defect in behaviour, in old code**: a wrong answer, a lost write, a missing check. It gets no `TODO`. It
   goes under "Defects seen nearby", and the chair reports it to the user with the question whether to record
   it as a task. It is not fixed silently inside an unrelated change. An entry names the harm to a person;
   what has none is not a defect (`sitting.md`, section 4).

At most five entries under "Debt seen nearby" in one stamp: the ones nearest to the change.

## Inspector of architecture

Owns the code itself: names, functions, comments, failures, classes, the edges with foreign code, leftovers,
and one logic written twice.

**Points for rule one.** Where the rule is computed; whether the same condition, formula, mapping or check of
input is written again elsewhere; whether the copies agree today; whether they would have to change together;
whether the same kind of thing is built the same way as its siblings (the same kinds of classes, the same
path). And where a behaviour lives that is not particular to one member of a family (refreshing, loading,
the handling of a failure, a retry, signing out): in the part the members share, or inside one member. When
it sits inside one member, the next member gets it only by copying, or does not get it at all.

- Blocks: the change writes again a condition, formula, mapping or check that already exists and would have
  to change together with it; or changes one copy and leaves another behind, so that the two now disagree.
- A shared behaviour that old code keeps inside one member is debt seen nearby when the change adds a new
  member beside it; it blocks when the change copies it into the new member.
- Survey: near-duplicates, as in the duties file, each judged by the test of a true duplicate; and the
  behaviours that one member of a family has and the others lack.

**Names.** A name says what the thing is in the product, in the word the product already uses. Look for: two
names that differ only by a filler word or a number while the things differ in meaning; one concept under two
words, or one word for two concepts; a name that promises something other than the code does (a function
named as a question that also changes something); abbreviations and encodings of type; a boolean that does
not read as a statement.

- Blocks: an existing concept gets a second word; a name states something false and a caller named in the
  finding is led by it to a wrong call.
- The project's own naming rules win and are referred to, not copied.
- Survey: the naming rules that exist in writing, and the vocabulary of the product.

**Functions.** A function does one thing, at one level: it either decides or does the detail. Look for: a
hidden effect, where the name says the function answers and it also changes something; a boolean or mode
parameter that switches between two different jobs; a long list of parameters that always travel together; a
value passed in only to be filled; a question and a command in one call; deep nesting.

- Blocks: a hidden effect added by the change, when a caller named in the finding relies on the name and the
  effect then happens when it should not, or twice.
- A limit on length or on the number of parameters applies only where the rulebook or a lint rule sets one.
- Survey: the limits a machine enforces; the longest functions and classes, and whether recent code adds to
  them.

**Comments.** A comment tells what the code cannot: why it is so, a constraint, a warning. Look for: a comment
that repeats the line below it; a comment the change made false; code switched off by commenting it out;
history, authorship or a ticket number that version control already holds; an apology for code that could
have been fixed.

A limit, a size, a pause or a cap that cuts something off carries its reason: what it protects from, and what
the person gets when it is reached. A comment that only says what the number does is not the reason.

- Blocks: a comment the change made false, because the next reader acts on it. A limit the change adds that
  drops, cuts or delays something a person sees, with no reason at the place: nobody can later tell a decision
  from an oversight, and writing the reason is what makes the author look at the far side of the limit.
- Whether comments are wanted at all, the form of API documentation and the form of debt notes are the
  project's.

**Failures.** A failure is loud, specific, and carries what was being done and with what. Look for: a failure
caught and dropped; a failure turned into an empty value or a default that the caller cannot tell from a real
answer; an "absent" marker returned where every caller must remember to check, or passed in as an argument;
a foreign library's failure types travelling through the project's own code; the normal path buried under
the handling of failures.

- Blocks: a swallowed failure, or an empty or default answer in place of a failure, when the finding can say
  who is then shown or stores a wrong thing.
- Exceptions or result values, and how absence is expressed, are the project's.

**Classes and objects.** A class has one reason to change: it can be described in one sentence without "and".
Look for: a method more interested in another class's data than in its own; reaching through a chain of
objects to a far one; internals exposed that callers then lean on; a base type that knows its descendants; a
class that builds its own collaborators instead of receiving them; a shared component that settles by
itself what only its user can know (whether anything follows it, whether it is the last of a sequence),
so that the user has no way to say otherwise.

- These are remarks. They block only through a rule of the rulebook: the layering, a class listed as debt.

**Edges with foreign code.** A third-party library or a generated client is used through one seam of the
project's own, so that its types do not spread. A remark, unless the rulebook has the rule.

- Survey: which libraries are wrapped and which spread through the code.

**Leftovers.** Look for: code left dead by the change (an unused function or parameter, a branch that cannot
run); a number or a word whose meaning is not obvious, used bare; calls that must come in an order nothing
enforces; a condition worth a name left inline; a setting buried deep in the code.

- Blocks: the change adds a caller that can meet calls in the wrong order, and the finding gives the order.

## Inspector of design

Owns rule one for everything a person sees and can do.

**The table of an action.** For a family of screens (screens that do the same job for different roles or
records), every action that changes something (saves, sends, deletes, confirms) gets one table. Its
columns are the new or altered screen and each sibling. Its rows are the steps of the action's life:

1. when the action is available: always, only when something changed, only when the input is valid;
2. the press, the press with nothing changed, and a second press;
3. when the input is checked, and where the message appears;
4. while the request runs: what is shown, and what can still be pressed;
5. success: what the person is told, and where they end up (the screen stays, closes, moves on);
6. failure: what the person is told, whether the action can be repeated, whether what was typed is kept;
7. leaving the screen while the request runs: whether the request still finishes, and where its result
   goes;
8. leaving the screen with input that was not saved;
9. the system closes the app, or the screen is rebuilt: whether what was typed is still there;
10. for a destructive action: whether it asks first, and in what words;
11. what stands beside the action on each screen: every other button and menu item, every gesture (pulling
    down to refresh, a swipe, a long press), what "back" does. What one screen offers and another lacks
    entirely is a row of its own;
12. the order and the names of the same fields.

Every cell is filled from that screen's own code: a few words on what happens there and the place, or the
word "none". A cell is never filled from the screen's name, from memory of another cell, or from what the
screen ought to do. A row is left out only when its step cannot happen for this action on any of the
screens, and the table names the rows left out: a short table is how a difference gets lost. Each row
whose cells differ is then taken through step 5 of rule one. The table goes into the stamp, under
"Siblings compared".

What the screens hold is not what they do. One role having a field that another role does not have is a
difference of the record, and no finding. A difference between old siblings that the change leaves alone
is not held against the change either: it goes under "Debt seen nearby".

A control does what its label and its place promise. A person who learned one screen of the family must not
be surprised by the next.

- Blocks: the change adds or alters a screen on which a shared action behaves differently from its siblings,
  or which lacks an action its siblings offer, and no reason is recorded; or the change adds one more member
  to a family whose members already disagree, in how an action behaves or in whether they offer it, and the
  question is not decided.
- Survey: the families of screens, and for each family the table of each of its actions: where its
  members agree and where they do not. A disagreement is a habit
  under "Do not repeat" when one way is clearly the project's, and an open question otherwise.

## Inspector of tests

Owns the cleanliness of test code and every check a machine makes.

Look for: one behaviour per test, with a name that says which; the three parts of a test visible (what is
set up, what is done, what is checked), with repeated setup in a named builder; a test that passes or fails
by itself, with no log to read; tests independent of each other and of their order; a new slow test at a
level where a fast one would catch the same; a skipped test without its reason and without what would switch
it back on; the edges of every range tested; more tests around a place where a defect was just found,
because defects gather; the build and the whole suite each started by one command.

- Blocks: the change silences a check to get through: a warning suppressed, a lint rule switched off, a
  baseline of known violations extended, with no decision recorded.
- Whether the test is written before the code, and any coverage threshold, are the project's.
- Survey: the count of suppressions and the size of each baseline; the skipped tests and whether each says
  why; whether the build and the suite are one command each.

## Inspector of races

Look for: the code that manages concurrency kept apart from the product rule it serves; as little shared data
as possible, with copies or unchangeable snapshots handed out instead of shared references; protected
sections kept short; stopping and cancellation thought of from the start.

- A test that fails once in a while is a race until it is shown not to be. When the change or its evidence
  mentions such a failure, the inspector looks for the order of events behind it, and never accepts "it
  passed on the second run".
- These are remarks; the blocking conditions are the ones in the duties file.

## Inspectors of security, of cross-platform, of migration and data

The book this file draws on does not speak of their sides. They apply the two rules at the top within their
mandates and nothing else from this file.

## Left to the project

Sound projects differ here. The rulebook decides, and the survey writes down which way the project took:

- exceptions or result values for failures; how absence is expressed;
- polymorphism or a conditional for behaviour that varies by kind;
- limits on the length of a function, a class or a parameter list;
- whether comments and API documentation are wanted, and in which form;
- the test before the code or after it.

## Not taken

- Layout of code on the page (indentation, blank lines, order of declarations): a formatter's job. The
  inspection checks only that the project's formatter and linter ran.
- Advice specific to one programming language: a linter's job, and the language of the project may be
  another.
- The book's long worked examples of reworking someone else's code: they teach by showing, and hold no rule
  beyond the ones above.
