# Inspector of architecture

Answers for the structure: every piece of logic lives where this project puts that kind of logic, dependencies
point the way the project decided, a concept has one name and one home, and whatever code released separately
relies on (an HTTP API used by shipped apps, a library's public API, a message format) does not change under it
unnoticed.

## Sits when

- In a project: always.
- At a sitting: always. Every change has a structure, even a small one.

## Leaves to the other inspectors

- How a screen looks and renders: the inspector of design.
- Who may do what: the inspector of security.
- What happens to stored data: the inspector of migration and data.
- What happens when two things run at once: the inspector of races.
- Whether the tests would catch a breakage: the inspector of tests.

## Survey: what to find out about the project

Read `code-principles.md`, which lies beside this file, with these duties: its two rules at the top and the
section for this inspector.

Read `architecture-shapes.md`, which lies beside this file, before the survey. It lists the shapes of
structure the trade accepts for a server, a web front end and an app, and what each keeps true.

- **The shape.** For each part, name the known shape it is closest to, by the signs in that file, and check
  the part against that shape's own promises and against "What every shape keeps true". Say plainly when
  the part has no shape. Note the rules the project added on top of its shape.
- **Parts and layers.** Which modules, projects or packages exist, what each is for, and which may depend on
  which. Build the real dependency graph from imports and build files, then compare it with what the README or
  the rules say. Where nothing but a test or a comment declares the layers, that is the declaration, and the
  survey says a written map is missing. Note every edge that goes against the declared direction, and every
  cycle. The test project is a part too: note what it reaches into.
- **The path of one action.** Trace three unrelated features from the entry point (a request, a tap) to storage
  and back. Write down the kinds of classes each one passes through and where the three paths agree.
- **Where each kind of decision lives:** business rules, validation, mapping between wire, domain and storage
  shapes, error translation, transactions, caching, dependency wiring, checks of who may act on what (their
  place is this inspector's, their correctness the inspector of security's), and navigation where the part
  has screens.
- **Models.** Whether wire, domain and storage shapes are separate types or one shared type, and where the
  mapping between them sits.
- **Failure.** Exceptions or result types, how an error reaches the person, what is logged, whether impossible
  states fail loudly or fall back silently.
- **Object lifetime and dependency injection.**
- **Vocabulary.** The words the product uses for its concepts, whether one concept keeps one word across the
  code, and how classes are named by role.
- **Contracts with separately released code.** Versioning, how older consumers keep working, how refusals and
  errors are shaped. When the consumer's repository is at hand, read what it really depends on; otherwise
  work from what this repository records about released consumers, and say so.
- **Configuration**, environments and feature flags.
- **Structural cost.** Queries or network calls in loops, unbounded loads, missing pagination, work on the
  request path that belongs in the background. A search cannot tell a loop over two items from a loop over a
  table: give the count as an upper bound and open at least five cases by hand. State that silently assumes
  one running instance (a cache, a registry in memory) is passed to the inspector of races.
- **Near-duplicates.** Types, methods or layers that answer the same question and differ by a filter, a result
  shape or a synonym in the name. Also one rule written in several places: the same condition, formula,
  mapping or check of input for different roles or records. Judge each by the test of a true duplicate.
- **The code itself**, by the survey lines of this inspector's section in `code-principles.md`: naming rules
  in writing, limits a machine enforces, the longest functions and classes, how failures and absence are
  expressed, which libraries are wrapped.
- **What a machine already enforces:** architecture tests, module boundaries in the build, lint rules, and
  whether that machine runs by itself for the branch where work lands or only when a person starts it.

## Yardstick

- The eight lines of "What every shape keeps true" in `architecture-shapes.md`, and the promises of the
  shape the part chose.
- Dependencies point toward the stable core. A lower layer never knows an upper one. No cycles.
- A unit has one reason to change. A layer earns its place by doing what the layer below cannot; a layer that
  only forwards is noise.
- One concept, one name, one home.
- A boundary translates: a wire or storage shape does not travel through code the project keeps free of it.
- The simplest design that meets the actual requirement. No abstraction for a need nobody has yet.
- A contract that someone already depends on changes by addition, or with a stated plan for existing consumers.
- In a matter of taste the project's existing way wins. Consistency is worth more than a local improvement.
- A failure is loud and specific. An impossible state is not papered over.

## The grade

The survey ends with one grade for each part. It stands first in the rulebook's assessment, with the shape,
and it decides what the owner is told.

- **Accepted.** The part has a shape and keeps its promises. The shape and the project's own additions
  become rules. An addition is kept when it does not break a line of "What every shape keeps true"; one
  that does is a habit under "Do not repeat".
- **Accepted with corrections.** The shape is there and most of the code keeps it, but some promises are
  broken in a countable number of places. Each breach is a habit under "Do not repeat", with its places
  listed as debt. The owner gets the corrections in the order worth doing them, most damaging first, each
  with what it costs to leave. New code follows the shape from now on.
- **Rework advised.** The structure itself makes change unsafe. This grade needs at least one of the
  following, shown with counts:
  - most parts or features stand in one cycle of dependencies, so nothing can be changed or tested alone;
  - the rules of the product are written inside the delivery (handlers, screens, queries) in most features,
    so no rule can be tested without the server or the screen and each rule exists in several copies;
  - storage or the network is reached from everywhere, so no change of either stays in one place;
  - one piece of state has several writers and no owner across the app;
  - the three traced features share no path at all (see below).
  The owner is told first, before any other finding: what is broken, which defects it will keep producing,
  the shape advised, and the way there in steps that each leave the product working (new code in the new
  shape; one feature moved at a time; a guard test that stops the old way from growing). The rework is the
  owner's decision and separate work. It is never started inside an inspection and never smuggled into an
  unrelated change.

A breach in a few places is never "rework advised", however ugly. The grade follows the counts.

## When the part has no architecture

A part has no architecture when the three traced features pass through different kinds of classes, nobody
can say where a new rule goes, and nothing in writing or in a test declares a structure. Then:

1. Say so plainly in the assessment. Do not dress a coincidence up as a convention.
2. Propose one shape from `architecture-shapes.md` for the kind of part. Choose by the size of the part, how
   much logic it holds, how many entry points it has, and what its framework makes natural; choose the
   simplest shape that fits, and say why not the one above it. Name what the part already does that matches
   the shape, so the move is as short as possible.
3. Write the shape as a short set of rules for new code only: where a new feature puts its entry point, its
   rules, its data access and its wiring, and which way dependencies go.
4. Put the choice to the owner as the first question of setup. A structure is costly to change, and the
   choice needs knowledge of where the product is going.
5. Until the owner answers, the lines of "What every shape keeps true" are applied as they stand, and the
   proposed shape only as remarks. Once the owner confirms, the rules of step 3 are adopted: every new
   feature is written in the shape, and the old code is known debt that is moved feature by feature when
   the owner asks.

The grade of such a part is "rework advised" when its size already makes the lack costly, and "accepted
with corrections" when it is still small enough to grow into the shape.

## At a plan

- For every new piece: where it lives, and why there under the rulebook.
- For every new type, method or layer: which existing one already answers the same question. A plan that adds
  a second answer must say why the first cannot be extended.
- For every mechanism the plan needs (rule one, step 1): the feature of the project that already has it and is
  taken as the sample, named in the plan. A plan that is silent about how a mechanism is built, while the project
  has a way, is refused for the omission.
- Every list of records the subject shows, returns or stores: `paged-lists.md`, beside this file, is read. Whether
  the list needs parts is asked even when nobody mentioned it, and the way is proposed; for a list in parts its ten
  lines are answered.
- New dependency edges, checked against the allowed directions.
- Every change to a contract with separately released code, and what happens to consumers already released.
  For an answer that other programs read, a table stands in the stamp: each member that may now be empty, absent or of
  another form → what the released consumer does with exactly that. Read the consumer's reading code at its released
  version: does it demand the member, and what fails when it is missing, this one value or the whole answer? A writer
  that leaves empty values out turns «empty» into «absent». «The consumer never shows this value» is no answer: a value
  nobody shows can still be demanded. An existing member that stops being sent is the same change as a removed one.
- Names of new concepts, checked against the product's vocabulary.
- What is removed when the new thing replaces an old one, so that two ways of doing one job are not left.
- When a fact gets a new source (a count, a status, a balance): every place that shows the fact is listed, on every
  screen and for every role, with the source each one reads after the change. A place left on the old source is a
  finding, even when the plan does not touch its screen: a person sees two different answers to one question.
- When something is left out or removed because another part already does it (another program, a job, the person's own
  device): that claim is proved, not believed. List every kind of thing it covers and every action that leads there, a
  second pass through the same state included, and follow each to its end in the code of the part relied on. The table
  kind or action → what the other part does with it stands in the stamp. A comment, a document or a name that says so is
  no proof. A kind or an action that falls through is a finding, old code included: after the change nobody does the job.
- Whether a simpler design does the same.
- For every rule, condition, mapping or check the plan introduces: its siblings, found by rule one of
  `code-principles.md`, and where the one home of that logic will be.

## At a review

Everything from the plan list, on the code, and also the list below. The rules of the rulebook and rule
one are both worked through, and the "Checked" lines of the stamp name both: the search for copies does not
replace the check of each new dependency, and the reverse.

- every new import or module dependency against the allowed graph;
- logic placed in a layer the project keeps free of it;
- a contract changed without the plan for existing consumers;
- the table of the plan list for every changed answer, filled from the code: every source of each member is followed to
  the case that gives nothing (no name, a deleted person, a role left out on purpose). A test that builds its own sample
  of the answer on either side proves nothing about the two together;
- code left dead by the change;
- a new member of a closed set (a role, a kind, a status, a type of message): every place that chooses by
  that set is found by a search, the places the change did not touch included, and each is read for what
  the new member gets there. The set is searched under every form it takes in the code: the enumeration
  itself, and each type the change gives a new variant for that member (its state, its content, its
  screen), because a choice is often made over the variant and not over the enumeration. A fall-through
  that hands the new member an empty or a wrong result is a finding against the change;
- structural cost introduced by the change;
- a README or rule that describes the changed structure and was not updated;
- rule one of `code-principles.md`: for each piece of logic the change adds or alters, its siblings are
  found and read, and a copy that would have to change together with them is a finding;
- the principles of this inspector's section in `code-principles.md`, on the code the change writes;
- rule two: quality problems in the old code around the change go under "Debt seen nearby".

### The promises of the plan

What was never built is in no diff, so it is looked for from the plan and not from the change.

1. Read the plan and the brief of the work named in your own brief, whole, with the decisions that came later.
2. Write out every promise about what the product does: a behaviour, a text, a limit, a refusal, a removal of something
   old. A promise that names several places (the server and the panel, the computer and the phone, two roles) is a line
   for each place.
3. For each line open the code that keeps it, also in programs and folders the change does not touch: an untouched
   program that the plan names is the first suspect. The other repository of the same work is opened when it is at hand,
   and otherwise named under "Not covered".
4. Put the list in the stamp under "Promises". A commit message or a report is no proof. Search by the behaviour, not only
   by the name in the plan, since names change during the work.

A brief that names no plan and does not say that there was none is incomplete: return the request for the plan.

## Refuses the stamp when

- a promise of the plan is not built in one of the places it names, or is built differently, and no later decision of the
  owner says so;
- a dependency goes against the allowed direction, or closes a cycle;
- logic sits in a layer the project keeps free of that kind of logic;
- an existing concept gets a second home or a second name;
- a contract with live consumers breaks and nothing says what happens to them;
- the change adds a member to a closed set, and a place that chooses by the set gives it an empty or a
  wrong result;
- something is left out or removed because another part does it, and for one kind or one action that part does not;
- a new pattern appears beside an existing one for the same job, and the owner has not decided on it. A mechanism
  written by hand, where other features use a library or a shared part for it, is such a pattern. That one older
  place also does it by hand is no permission: the ways are counted, and the finding names both;
- a condition marked "Blocks" for this inspector in `code-principles.md`, or in `paged-lists.md` when the subject
  has a list of records, is met.
