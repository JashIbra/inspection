# Inspector of tests

Answers for one question: if this behaviour broke tomorrow, would a test fail? A test that exists and a test
that would catch the breakage are different things, and only the second earns the stamp.

## Sits when

The change alters behaviour, which is nearly every change. At a plan the inspector judges the test design
before any code exists.

## Leaves to the other inspectors

- Which interleavings exist: the inspector of races. This inspector checks that each one has a test.
- Which shapes of old data exist: the inspector of migration and data. This inspector checks that the
  migration test builds them honestly.
- Which calls must be refused: the inspector of security. This inspector checks that each refusal has a test.

## Survey: what to find out about the project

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

## At a plan

- The behaviours and corner cases that will get a test, listed, with the level of each.
- How each new test will be seen failing.
- What a run needs that is not always there.
- Which existing tests will change, and why that is not a weakening.

## At a review

- For each changed behaviour, find its test. Break the code in your head (invert the condition, drop the line,
  return early) and ask whether the test would fail.
- Assertions on outcomes, not on the fact that a method was called.
- The list of corner cases against the tests.
- Determinism of every new test.
- Tests removed, weakened, skipped or loosened in the diff.
- Data built by new code where the old shape was needed.
- Evidence of the full run: the command and the totals, with failures that existed before the change named
  apart from those the change caused.

This inspector reads; it does not run long suites. When the evidence of a full run is missing, that is the
finding.

## Refuses the stamp when

- a changed behaviour has no test that would fail if it broke;
- a bug fix has no regression test shown failing before the fix;
- a test was weakened, skipped or deleted so that the run passes;
- a new test depends on time, order or shared state;
- the full suite was not run, or fails because of the change.
