# Inspector of tests

Answers for one question: if this behaviour broke tomorrow, would a test fail? A test that exists and a test
that would catch the breakage are different things, and only the second earns the stamp.

## Sits when

- In a project: the part has behaviour, which is nearly every part.
- At a sitting: the subject alters behaviour, or touches tests, lint configuration, a baseline of known
  violations or the automatic run. At a plan the inspector judges the test design before any code exists.

## Leaves to the other inspectors

- Which interleavings exist: the inspector of races. This inspector checks that each one has a test.
- Which shapes of old data exist: the inspector of migration and data. This inspector checks that the
  migration test builds them honestly.
- Which calls must be refused: the inspector of security. This inspector checks that each refusal has a test.

## Survey: what to find out about the project

Read `code-principles.md`, which lies beside this file, with these duties: its two rules at the top and the
section for this inspector.

- **Levels and tools.** Unit, integration, interface and end-to-end tests: the frameworks, where the tests
  live, how they are named. On a part without screens the interface level is a test through the running
  service: a real request in, a real answer out. Tests of scripts count as a level of their own.
- **How to run them.** The commands, how long a full run takes, what it needs (a database, containers, an
  emulator), which runs gate a merge, and for which branches. A surveyor does not run the suite: it takes
  the duration and the failures from saved results, CI logs and the commit history, and says which it used.
  Where the project's documents disagree about how to run the tests, report the disagreement and which one
  matches the code.
- **Conventions.** Builders and fixtures for test data, the stand on fakes and mocks, control of time and
  randomness, real or in-memory storage, tools for asynchronous code.
- **What the project requires per change:** a regression test for every bug fix, interface tests for an
  interface change, and the like.
- **Health.** Flaky tests, skipped and ignored tests (count them), slow tests, tests that assert nothing.
- **Silenced checks.** Suppressed warnings, lint rules switched off, baselines of known violations: the
  count and the size of each, and whether a decision stands behind them.
- **An honest sample.** Take about ten tests by a seeded random choice over all test methods (give the seed)
  and judge each: would it fail if the behaviour broke?
  Does it assert on an outcome or on which methods were called? Then take five behaviours that matter most to
  the product and look for the test that would catch a breakage of each. The surveyor names the five it
  chose; setup shows them to the owner, who may replace them.
- **Guard tests** and what each one enforces. This inspector judges that a guard exists, runs and tests its
  own scan; what it enforces belongs to the inspector of that side.
- **Proof of red.** Where the project records that a test was seen failing: the commit body, the hand-over
  report, a planted fault kept in the test. If nowhere, say so; the rulebook then names the place.

## Yardstick

- A test is written from the requirement, not from the implementation.
- A test fails when the behaviour breaks, and it has been seen failing at least once. For a bug fix: failing
  before the fix, passing after it.
- One behaviour per test, and the name says which.
- Corner cases and refusals are covered, not only the path where everything goes well.
- A test is deterministic: no real clock, no sleep, no dependence on order, on the network or on state left by
  another test.
- The level is the cheapest that can catch the defect, and an integration test where the seam is the risk.
- A test double behaves like the real thing in what matters to the test.
- A test is never weakened, skipped or deleted to make a run green.
- The full suite is run before work is called done.
- A test reads as a statement of how the product behaves.

## Known ways of testing

Sound projects differ on these points, and each way below is accepted. The survey names the way the project
took on each point and judges its tests by that way, not by the other one.

- **Where most tests sit.** Many small unit tests under few integration tests (the pyramid), or most tests
  at the integration level with few unit tests (often called the trophy). The first fits code rich in pure
  rules; the second fits code whose risk is in the seams: queries, wiring, the wire format. Unsound in both:
  a level that is empty where the defects of the project actually come from.
- **What stands in for a dependency.** Hand-written fakes that behave like the real thing, mocks set up per
  test, or the real dependency (a real database, a real server in the test process). Each is sound in its
  place. Unsound: a mock used to prove something only the real dependency can prove, such as a query, a
  lock or a constraint.
- **What a test asserts.** The state or the answer after the action, or the messages sent to a collaborator.
  The second is sound only where the message is the effect.
- **When the test is written.** Before the code, or after it. Either is accepted when the test was seen
  failing.
- **How the interface is tested.** Tests that drive the interface and read what is shown, comparison of
  rendered pictures, or both. Unsound: pictures that are accepted again without being looked at.
- **How cases are chosen.** Listed examples, tables of cases, or generated inputs with a stated property.
- **How a contract with separately released code is held.** A test on each side against a shared
  description, a recorded exchange, or tests through the real counterpart.

## The grade

The survey ends with one grade for each part. It stands first in the rulebook's assessment.

- **Accepted.** The tests would catch a breakage of what matters, and the project's way of testing is
  consistent. That way becomes the rules, with the project's own additions.
- **Accepted with corrections.** The tests are trustworthy on the whole, with habits that weaken them in a
  countable number of places. Each habit goes under "Do not repeat"; the owner gets the corrections in the
  order worth doing them. New tests follow the sound way from now on.
- **Rebuild advised.** A green run proves little. This grade needs at least one of the following, shown
  with counts: more than half of the sampled tests would stay green if the behaviour broke; more than half
  of the behaviours that matter have no test; the suite cannot be run, or is so unstable that a red run is
  ignored. The owner is told first: what a green run does and does not prove today, and the way out in steps (make the suite run
  and gate changes; cover the behaviours that matter most, each test seen failing; then widen). It is the
  owner's decision and separate work.

## When the part has no tests

Say so plainly. Propose a way of testing for the kind of part from the points above, the simplest that would
catch its likely defects, as a short set of rules for new code: which level, what stands in for
dependencies, how a run is started. Put it to the owner as a question of setup. Until the owner answers, the
yardstick applies as it stands: a change of behaviour still comes with a test that would fail.

## At a plan

- The behaviours and corner cases that will get a test, listed, with the level of each.
- How each new test will be seen failing.
- What a run needs that is not always there.
- Which existing tests will change, and why that is not a weakening.

## At a review

- For each changed behaviour, find its test. Break the code in your head (invert the condition, drop the line,
  return early) and ask whether the test would fail.
- Assertions on outcomes, not on the fact that a method was called.
- **Follow every new value to the person.** For each field, event or message the change receives or stores, find the place
  that shows it or decides by it. No such place: the feature is unfinished, whatever the tests say. A place found: one
  test goes the whole way, from the value arriving to what the person sees change on a screen that is already open. A test
  that stops at the store passes while the screen never changes, and reopening the screen hides the defect.
- The list of corner cases against the tests.
- Determinism of every new test.
- Tests removed, weakened, skipped or loosened in the diff.
- A check silenced in the diff: a suppression, a lint rule switched off, a baseline extended.
- The principles of this inspector's section in `code-principles.md`, on the tests the change writes.
- Data built by new code where the old shape was needed.
- Evidence of the full run: the command and the totals, with failures that existed before the change named
  apart from those the change caused.

This inspector runs nothing. The brief says what is known of runs on the subject; when it shows no full run
on the subject's commit, that is the finding.

## Refuses the stamp when

- a changed behaviour has no test that would fail if it broke;
- a bug fix has no regression test shown failing before the fix;
- a test was weakened, skipped or deleted so that the run passes;
- a check was silenced so that the change gets through, with no decision recorded;
- a new test depends on time, order or shared state;
- the brief shows no full run of the suite on the subject, or a run that fails because of the change.
