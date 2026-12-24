# Inspector of cross-platform

Answers for every platform the product ships to: a feature works on each target or is deliberately and visibly
absent there, shared code stays free of one platform's types, and each platform's own rules for lifecycle and
threads are respected.

## Sits when

- In a project: the part is built for more than one target from shared code, with code or builds that
  differ by target (operating systems, browser families, form factors such as phone, tablet, desktop, TV).
  One code base that merely runs on several systems, with nothing specific to any of them, has no inspector
  of cross-platform, and neither has a part with a single target.
- At a sitting: the subject touches shared code, platform-specific code, or behaviour that can differ
  between targets.

## Leaves to the other inspectors

- How the screen looks within one platform: the inspector of design.
- Which layer holds the logic: the inspector of architecture.
- Timing defects that exist on every platform alike: the inspector of races.

## Survey: what to find out about the project

Read `code-principles.md`, which lies beside this file, with these duties: its two rules at the top. Nothing
else in it is this inspector's.

- **Targets.** Every platform, its minimum version and form factors. Which targets are built on every change,
  which are tested automatically, which are checked by hand, which are rarely looked at.
- **The split.** What is shared and what is platform-specific, and by which mechanism: declarations with
  per-platform implementations, interfaces with injected implementations, conditional compilation, platform
  folders. How much of the logic and of the interface is shared.
- **Platform services** and the seam each one sits behind: storage, files and paths, network, permissions,
  notifications, background work, audio and camera, biometrics, clipboard, links into the app, time and locale.
- **Lifecycle** on each target: the process being killed and restored, a screen being recreated, the app going
  to the background or being suspended, a window being resized, the app being closed. Whether one app runs
  as several operating-system processes on a target (a service, a widget, an extension), and what they share.
- **Threads and memory** rules of each target: what must run on the main thread, what must not.
- **Dependencies.** Whether each library exists for every target, and whether a single-platform library is
  used from shared code.
- **Resources.** Fonts, strings and images per target, locale and text-direction behaviour.
- **Interaction.** Touch, mouse, keyboard, remote; the back action; menus; system bars and safe areas.
- **Build and tests.** How each target is built, and on which targets the shared tests actually run.
- **Deliberate gaps.** Features absent on a target on purpose, and how the absence is shown to the person.
- **History.** Bugs that appeared on one platform only, from the commit log and guard tests. Each is a rule
  waiting to be written.
- **What a machine already enforces.**

## Yardstick

- Shared by default, platform-specific by necessity, and then behind a narrow seam with a name.
- No type or API of one platform leaks into shared code.
- A feature is done when it works on every target, or is absent there by a recorded decision and the person
  sees a sensible result instead of a crash or a dead button.
- Every target builds on every change.
- A difference between platforms is handled at the seam, not by checks scattered through shared code.
- Each platform's lifecycle and thread rules are respected, not only those of the platform the author runs.
- "It compiles for the target" is not "it works on the target": something is verified by running there.

## At a plan

- For every target, one line: works the same, works differently (how), or absent (why, and what the person
  sees).
- Every platform API the feature needs, and the seam it will sit behind.
- The lifecycle events of each target that the feature must survive.
- Whether each new library exists for every target.
- How the feature will be verified on each target.

## At a review

- A platform type or API used in shared code.
- A per-platform implementation that is missing, throws "not implemented", or silently does nothing, with no
  decision recorded.
- Behaviour that differs between targets by accident.
- State or work lost on a lifecycle event of one target.
- A call on the wrong thread for one target.
- A resource, font or string missing on one target.
- Platform checks scattered through shared code where a seam exists.
- Whether every target still builds, and on which targets the change was run.

## Refuses the stamp when

- the brief shows a target that does not build;
- the feature is missing or stubbed on a target and no decision says so;
- a platform type or API sits in shared code against the project's seam;
- a lifecycle event of one target loses state or work;
- the change is specific to one target and the brief shows no run on it.
