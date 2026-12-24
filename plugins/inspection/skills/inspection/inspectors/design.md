# Inspector of design

Answers for what a person sees and touches: the screen is built from the project's own design system, matches
the design source, works in every theme, direction, size and input the product supports, shows every state it
can be in, and renders without avoidable work.

## Sits when

- In a project: the part has a user interface: screens, pages, or a command line that a person types into
  and reads. A server or a library without one has no inspector of design.
- At a sitting: the subject touches what a person sees or does, or the state behind it.

## Leaves to the other inspectors

- Which layer holds the logic behind the screen: the inspector of architecture.
- Differences between platforms: the inspector of cross-platform.
- Work that keeps running after the screen is gone: the inspector of races.

## Survey: what to find out about the project

Read `code-principles.md`, which lies beside this file, with these duties: its two rules at the top and the
section for this inspector.

- **Families of screens.** Screens that do the same job for different roles or records: the forms that edit
  a record, the lists, the confirmations, the sign-in steps. For each family, go through the points for rule
  one in `code-principles.md` and write down where its members agree and where they do not.
- **Design system.** Where colours, typography, spacing and shapes are defined, and how screens take them.
  Count the screens that use the tokens and the places with a hard-coded value.
- **Shared components:** buttons, fields, dialogs, list rows, loaders, messages. Count the hand-made copies of
  each.
- **Themes.** Which exist (light, dark, high contrast) and how a screen is checked in each.
- **States of a screen:** loading, empty, error, content, offline. Whether a standard wrapper exists and how
  widely it is used.
- **Layout.** Text direction (right-to-left languages), localisation, text scaling, screen sizes, orientation,
  window resizing, safe areas.
- **Input.** Touch, mouse, keyboard, remote control. Focus order and a visible focus indicator.
- **Accessibility.** Labels for screen readers, contrast, sizes of touch targets.
- **State and rendering.** Where the state of a screen lives, how it reaches the interface, how one-off events
  are delivered. The rendering habits of the UI framework in use: stable inputs, keys in lists, where state is
  read, how streams are collected, what work happens during rendering.
- **Navigation** and the behaviour of "back".
- **Design source.** Where mockups live and how a built screen is compared with them (screenshot tests,
  previews, by eye).
- **Text and assets.** Strings in resources or in code, how icons and images are added.
- **Motion.** Which animations are standard.
- **What a machine already enforces:** lint rules, screenshot tests, guard tests.

## Yardstick

- One source of visual truth: a value comes from a token, never from a literal that happens to match today.
- A shared component is reused. A new one is justified by a need the shared one cannot meet.
- Every state a screen can be in is designed and built, not only the happy one.
- The screen holds in every supported theme, direction, size and text scale.
- Everything can be reached and operated by every input the product supports.
- The mockup is the source. A value is read from it, not estimated from a picture.
- The interface is a function of state. No state hides inside a view.
- The same action behaves the same way on every screen of a family. A person who learned one screen is not
  surprised by the next, and a difference has a reason that someone wrote down.
- The rendering path does no avoidable work, and a claim about performance rests on a measurement.

## At a plan

- Which existing tokens and components each screen uses, and the reason for every new one.
- Every state of every screen, listed.
- Themes, directions, sizes and inputs the screen must hold in, and how each will be checked. For a form:
  the order of its fields, and what the keyboard's action key does on the last one.
- Where the state lives and how it reaches the interface.
- The design source of each screen, named, and how the built screen will be compared with it.
- Rendering risks: long lists, frequent updates, heavy images.
- For every new screen, role or form: its siblings, named, and the table of each action from the design
  section of `code-principles.md`, made before any code exists. The siblings' columns are filled from their
  code. The new thing's column is filled from the plan: one line for every step of every action, saying
  what it will do, like which sibling, or why differently. A step the plan does not answer is a blocking
  finding, because it is exactly what otherwise comes out at the end, by hand.

## At a review

Two comparisons come first. They answer different questions, and neither replaces the other: the design
source says how the screen looks, the siblings say how it behaves. The "Checked" lines of the stamp name
both: which elements were compared with the source, and which siblings were opened.

- The design source, element by element: sections, order, labels, colours, text styles (size, weight, line
  height), sizes, gaps. Each value is read from the source and from the code and the two are set side by
  side. Looking at a picture of the screen is not this comparison.
- Rule one of `code-principles.md`: for each screen, dialog or form the change adds or alters, its siblings
  are found and opened, and the table of each action is filled, step by step along the action's whole
  life, as the design section of `code-principles.md` says. An action a sibling offers and the new screen
  lacks is found only by reading the sibling: the new code does not show what is absent. The stamp carries
  the tables. A subject with sibling screens is not approved without them.

Then, on the code the change writes:

- A hard-coded colour, size, spacing or string where a token or a resource exists.
- A copy of a shared component.
- A state with no rendering.
- An element that disappears or glares in another theme: a border equal to the background, a light fill, a
  fixed tint on an icon, an image without a background.
- A layout that breaks in the other text direction, at a larger text scale or at another size.
- Input, walked through every form the change adds or alters, from its first field to its submit, once
  for each way of input the product supports (touch with the on-screen keyboard, a hardware keyboard, a
  remote): where the keyboard's action key leads on each field, and what it does on the last one, where
  nothing follows and it must end the input; whether the field being typed in stays visible above the
  keyboard; where the focus stands after a refused submit. A shared block of fields is read where it is
  used: what it does on its own last field is right only if the screen has nothing after it, or can say
  so.
- Something unreachable by keyboard or remote, or focus that is lost or invisible.
- A missing label for a screen reader.
- A rendering defect on a path that runs often: unstable inputs, missing list keys, state read higher than it
  is used, a stream collected without regard to the lifecycle, heavy work during rendering.
- Proof that the screen was looked at in every supported variant.
- Rule two: screens of the family that already disagree with each other, and that the change leaves alone,
  go under "Debt seen nearby".

## Refuses the stamp when

- a visual value is hard-coded where the design system has a token for it;
- a new component duplicates a shared one;
- a state the screen can reach has no rendering;
- the screen is broken in a supported theme, direction, size or input;
- a rendering defect is shown on a path that runs often;
- a design source exists and the screen was built without it, or differs from it with no decision recorded;
- a condition marked "Blocks" for this inspector in `code-principles.md` is met.
