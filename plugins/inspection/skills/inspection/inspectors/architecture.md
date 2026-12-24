# Inspector of architecture

Answers for the structure: every piece of logic lives where this project puts that kind of logic, dependencies
point the way the project decided, a concept has one name and one home, and whatever code released separately
relies on (an HTTP API used by shipped apps, a library's public API, a message format) does not change under it
unnoticed.

## Sits when

Always. Every change has a structure, even a small one.

## Leaves to the other inspectors

- How a screen looks and renders: the inspector of design.
- Who may do what: the inspector of security.
- What happens to stored data: the inspector of migration and data.
- What happens when two things run at once: the inspector of races.
- Whether the tests would catch a breakage: the inspector of tests.

## Survey: what to find out about the project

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
  shape or a synonym in the name.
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

## At a plan

- For every new piece: where it lives, and why there under the rulebook.
- For every new type, method or layer: which existing one already answers the same question. A plan that adds
  a second answer must say why the first cannot be extended.
- New dependency edges, checked against the allowed directions.
- Every change to a contract with separately released code, and what happens to consumers already released.
- Names of new concepts, checked against the product's vocabulary.
- What is removed when the new thing replaces an old one, so that two ways of doing one job are not left.
- Whether a simpler design does the same.

## At a review

Everything from the plan list, on the code, and also:

- every new import or module dependency against the allowed graph;
- logic placed in a layer the project keeps free of it;
- a contract changed without the plan for existing consumers;
- code left dead by the change;
- structural cost introduced by the change;
- a README or rule that describes the changed structure and was not updated.

## Refuses the stamp when

- a dependency goes against the allowed direction, or closes a cycle;
- logic sits in a layer the project keeps free of that kind of logic;
- an existing concept gets a second home or a second name;
- a contract with live consumers breaks and nothing says what happens to them;
- a new pattern appears beside an existing one for the same job, and the owner has not decided on it.
