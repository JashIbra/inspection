# Known shapes of architecture

The inspector of architecture reads this file with its duties file. It lists the shapes of structure that the
trade accepts for three kinds of part: a server, a web front end, a mobile or desktop app. A shape is named
here by what it keeps true, because that is what can be checked in code; the pattern's name is only a label.
A part of another kind (a command-line tool, a library, a script) is held to "What every shape keeps true"
and to the nearest server shape, which for a small tool is usually the transaction script.

How the list is used:

- **To recognise.** The survey names the shape the part is closest to and checks the part against that
  shape's own promises, never against the promises of another shape. A layered server is not marked down for
  not being built in slices.
- **To propose.** When the part has no shape at all, the survey proposes one from this list (see the duties
  file, "When the part has no architecture").
- **Not to convert.** Every shape here is sound. A part that keeps the promises of the shape it chose is
  accepted as it is, with its own extra rules.

The list is not closed. A part built in a sound shape that is not listed is described by what it keeps true
and judged by that.

## What every shape keeps true

Whatever the label, a structure is sound when all of these hold. These are the lines a part is graded by.

1. **One direction.** Code that holds the rules of the product does not depend on the code that delivers them
   (a web framework, a screen, a database driver). There are no cycles between parts.
2. **A known home for each kind of decision.** For a business rule, a check of input, a database query, a
   call to an outside service and a piece of screen state, a newcomer can say in which kind of file it goes,
   and three unrelated features agree.
3. **A rule can be tested without the delivery.** A business rule runs in a test without a server, a screen or
   a real outside service.
4. **Shapes are translated at the edge.** What travels on the wire, what is stored and what the rules work
   with may be one type in a small part, but a change of the wire or of the storage does not ripple through
   the rules.
5. **One source of truth for each piece of state.** Two copies of one fact are either the same object or have
   a stated owner and a stated way to catch up.
6. **Effects at the edge.** Reading the clock, the network, storage and the device is done in known places,
   not anywhere a function happens to need it.
7. **One place wires it together.** Which implementation stands behind which interface is decided in one
   place, not at each use.
8. **A feature can be removed.** Deleting one feature does not require editing unrelated features.

## Server

A part that answers requests and keeps data.

### Layered with the rules in the middle

Known as clean, onion or hexagonal architecture, or ports and adapters.

- Keeps true: the product's rules and its use cases sit in the middle and know nothing of the web framework
  or the database; those are adapters at the edge that implement interfaces the middle declares. A request
  goes entry point → use case → interface → adapter. The use case owns the transaction. Wire types and
  storage types are translated at the edge.
- Signs: projects or packages named for layers, with references pointing one way; interfaces declared beside
  the use cases and implemented in another project; entry points that hold no rule.
- Usual breaches: an entry point that queries the database itself; a use-case layer that imports the database
  library or a vendor's client; rules written inside the database adapter; a layer that only forwards calls.
- Fits: a product with real rules, several entry points (HTTP, sockets, jobs) and a long life.

### Vertical slices

- Keeps true: each feature owns its whole path, from its entry point to its queries, in one folder; a slice
  does not reach into another slice; what is shared is small and has no rules of a feature in it.
- Signs: folders named for features, each with its request, handler, validation and data access together.
- Usual breaches: a "shared" folder that grows into a second copy of every feature; one slice calling
  another's handler; the same rule written in two slices.
- Fits: many features that change independently, with little logic shared between them.

### Modular monolith

- Keeps true: the part is cut into modules by area of the product; each module shows a small public surface
  and hides the rest; a module owns its tables, and no other module reads or writes them directly.
- Signs: a public contract per module, checks in the build or in tests that forbid reaching inside, separate
  schemas or table prefixes.
- Usual breaches: a query that joins the tables of two modules; a module's inner type used by another; a
  cycle between modules.
- Fits: a large server that one team deploys as one unit and wants to keep divisible.

### Transaction script

- Keeps true: each entry point holds its own short procedure: check the input, read, write, answer. There are
  few shared rules, and those few are plain functions.
- Signs: thin handlers that talk to the database through one helper; almost no classes between them.
- Usual breaches: the same check copied into ten handlers; a handler grown to hundreds of lines; rules that
  need a test and cannot be reached without the web framework.
- Fits: a small service or an admin tool with little logic. It stops fitting when rules start to repeat
  between handlers, and the survey says so when it sees that.

## Web front end

A part that runs in a browser.

### Components with one-way data

- Keeps true: a component draws from the state it is given and reports events upward; it does not reach out
  for data or change state it does not own. State lives in the lowest place that all its readers share.
- Signs: components split into those that draw and those that fetch and decide; no network call inside a
  component that draws.
- Usual breaches: a component that fetches, decides and draws at once; the same data fetched separately by
  three components; state copied from the properties it was given and then kept in step by hand.

### Server state apart from interface state

- Keeps true: data that belongs to the server is held in one cache with stated rules for when it is fresh,
  refetched and dropped; state of the interface itself (an open dialog, a draft) is kept apart, near where it
  is used; a global store holds only what the whole app truly shares.
- Signs: one data layer through which every request goes; typed clients for the API; no request written
  directly in a component.
- Usual breaches: server data copied into a global store and edited there; two caches of one list; a global
  store used for the state of one form.

### Features over a shared base

Known as feature-based or feature-sliced structure.

- Keeps true: the code is cut by feature above a shared base (interface kit, API client, helpers); a feature
  may use the base and never another feature's inside; pages compose features; the base knows no feature.
- Signs: folders for pages, features and shared code, with an import rule checked by a linter.
- Usual breaches: a feature importing from another feature's folder; a "shared" component that knows one
  feature's data; a rule of the product written in a page.

## Mobile or desktop app

A part installed on a device, on one platform or several from shared code.

### Layers with one-way data on the screen

Known as MVVM or MVI on Android and in shared code, and as MVVM or a one-way architecture on Apple platforms.

- Keeps true: a screen draws one state object and sends events; a state holder (a view model, a component, a
  store) owns that state, outlives a redraw and a rotation, and knows nothing of the screen's widgets; below
  it a data layer answers through repositories. The interface layer never talks to the network or the
  database itself.
- Signs: one state type per screen; a state holder per screen; repositories behind interfaces; no network or
  database import in interface files.
- Usual breaches: rules of the product written in the drawing code; a screen holding state that is lost on
  rotation; a state holder that keeps a reference to a screen or a context; a state changed from several
  places with no single owner.

### The repository as the source of truth

- Keeps true: for each kind of data one repository decides where it comes from (memory, the local database,
  the network) and is the only way to it; where the app works offline, the local database is the truth and
  the network only brings it up to date; unsent changes are kept and sent in order.
- Signs: screens read flows from repositories; network types are turned into the app's own types inside the
  data layer.
- Usual breaches: a screen that calls the network client; two repositories for one kind of data; a network
  type reaching the screen; a write that is lost when the app closes before it is sent.

### A use-case layer between them

- Keeps true: a rule that several screens share, or that joins several repositories, is a small class of its
  own between the state holders and the data layer.
- Signs: classes named for one action each, with no interface code and no network code.
- Usual breaches: a use case for every repository method that only forwards the call; the same rule in two
  state holders because no use case holds it.
- Fits: when rules are really shared. In a small app the state holder may talk to the repository directly,
  and that is sound.

### Feature modules over core modules

- Keeps true: a feature is a module; features do not depend on each other; what they share lives in core
  modules; the app module wires them and owns navigation between them. Code for one platform sits at the
  edge, behind an interface that the shared code declares.
- Signs: a module per feature in the build files; navigation defined in the app module; platform folders
  that hold only implementations.
- Usual breaches: a feature module importing another feature; a core module that imports a feature; shared
  code that names a platform type; navigation scattered through features.
