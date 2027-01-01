# Inspector of races

Answers for what happens when two things run at once or in an order nobody planned: a double tap, two requests
for one record, a result that arrives after its screen is gone, work that outlives the thing it was started
for.

## Sits when

- In a project: the part has work that can run at once or out of order: threads, asynchronous work, several
  requests or several processes on one record or one file. A part of static text or layout has none.
- At a sitting: the subject touches code where that can happen: shared mutable state, asynchronous work,
  start, stop and cancel, retries, timers, callbacks from another thread, concurrent requests on one
  record, a screen or a cache kept fresh by signals, background jobs, several instances of a service. In practice that is most changes with
  behaviour; a change of text or of static layout does not call this inspector.

## Leaves to the other inspectors

- A caller who repeats requests on purpose to do harm: the inspector of security.
- Whether the race tests are well written: the inspector of tests, who works from this inspector's list of
  interleavings.
- The unique index or constraint that would stop a duplicate: this inspector finds the race and names the
  missing constraint; the inspector of migration and data answers for the constraint itself.

## Survey: what to find out about the project

Read `code-principles.md`, which lies beside this file, with these duties: its two rules at the top and the
section for this inspector.

- **The concurrency model** of each part: threads, coroutines, async and await, an event loop, actors. Which
  primitives the project allows and which it bans. Conventions for dispatchers or executors. Main-thread rules.
- **Ownership of work.** Who starts long-lived work, who stops it, how its lifetime is tied to a screen, a
  session or a request, how cancellation travels.
- **Shared state** and its protection: confinement to one thread, a mutex, immutable snapshots, atomic
  updates.
- **On a server.** How two requests on one row are handled: transactions and their isolation level,
  optimistic concurrency, unique constraints, row locks. Whether a retried request has the effect of one.
  State kept in memory compared with the number of running instances; when the number cannot be learned,
  assume more than one and put the question to the owner. Background jobs that can overlap, and
  what locks them, and what happens when a job loses its lock while it still runs. Queues, and duplicate or
  out-of-order delivery. Cache invalidation. Long-lived connections (sockets, streams): who owns each, what
  state it keeps for its whole life, and what a second connection of the same person does to the first.
- **On a client.** Double taps and double submits. Ordering of responses (does the latest request win).
  Responses that arrive after navigation. The offline queue and conflicts at synchronisation. Work that
  survives its screen. Native handles and the threads their callbacks arrive on.
- **Retries**, timeouts and back-off conventions.
- **How concurrency is tested:** controlled schedulers, stress runs, and the known flaky tests.
- **History.** Past race bugs from the commit log: search the log for the usual words and read at least the
  ten most recent. Each class of bug found there is a rule.
- **What a machine already enforces:** guard tests against banned primitives, hang detectors. Where the
  project bans nothing in writing, no primitive is banned, and the survey says so.

## Yardstick

- Every piece of started work has one named owner who stops it, and what the work may still publish after it
  was stopped is decided, not left to chance.
- Shared state has one stated protection.
- Check-then-act on shared data is atomic (a transaction, a constraint, a lock), not a hope that nobody else
  came in between.
- An action that is retried or doubled has the effect of one, and an effect that must happen is not lost: a
  message queued in memory, or sent before the commit that it announces, is counted as a way to lose it.
- A result of the old generation never lands on the new state.
- Cancellation is handled in every phase of the work: still starting, running, already stopping.
- The thread that must stay free is never blocked: the interface thread on a client; on a server, a request
  thread held by waiting synchronously on asynchronous work.
- Retries are bounded and back off.
- Correctness does not depend on timing or on a sleep.
- What is shown or kept as a copy (an open screen, a cache, a count) follows every change of everything it is made
  from, not only the changes the feature's author thought of.
- The project's chosen concurrency tools are used, not hand-made primitives beside them.
- An assumption that only one instance runs is written down where it is made.

## At a plan

- Everything the feature starts, listed, and for each: its owner, who stops it, what it may publish after the
  stop.
- What two people, two taps or two instances doing the same thing at once produce.
- What a retry produces.
- Every assumption about order.
- For each screen or copy the feature keeps fresh by a signal: the table of the review list below, filled from the plan.
- What is cancelled when the screen, the session or the request dies.

## At a review

Look for each class of defect:

- lost update;
- double start, and a second caller who should share the first one's result and does not;
- stale result after a stop or a restart;
- deadlock, livelock, retry storm;
- starvation;
- cancellation in each phase: starting, running, stopping;
- a leak after stop: a scope, a job, a listener, a native handle or a timer that outlives its owner;
- a leak through a library: what was handed to a library (a view, a callback, a screen) is taken back at the stop, one by
  one, even after the library's own "stop" or "unbind". Name each thing handed over and the line that takes it back; the
  library may keep its last run until the next one. "The insides of the library were not read" is no answer here;
- wrong order, or state touched from the wrong thread;
- check-then-act across two requests;
- a retry that is not idempotent;
- state that silently assumes a single instance;
- a transaction that covers too little, or holds too much for too long.

**A signal that says "read again" is checked from the side of the reader.** It covers a push, a socket message, an
event, an observer, the clearing of a cache. The places that send it show only what its author remembered, so they
are not the starting point. Open the code that answers the reader and list every input of that answer: each stored
value, and each setting, calendar, status, time zone, right or link that the answer is computed from, also those read
through a helper. For every input find, by a search over the whole code, all places that write it, those the change did
not touch and those of other roles included. The table input → who writes it → where the signal goes out stands in the
stamp. A writer without a signal is a finding: the person keeps looking at the old value. A slower regular reading
softens the harm, and the finding says for how long the old value stays; it does not make the gap right, unless
the change says in writing that this input may lag.

A test that fails once in a while is a race until it is shown not to be: when the change or its evidence
mentions one, look for the order of events behind it.

For a finding that claims a race, give the interleaving as numbered steps: the order of events that produces
the wrong result. A race without an interleaving is a suspicion, and it is reported as a remark, not as a
blocking finding. The other refusal lines below rest on their own evidence: the place where work is started
and nothing stops it, the state and the two paths that reach it, the banned primitive.

Old code with a stale read or an unprotected check goes under "Defects seen nearby". It becomes a finding
against the change when the change starts to feed it into something new: a value now stored, a message now
sent, a decision now made.

## Refuses the stamp when

- an interleaving is found that gives wrong data or a double effect;
- started work has no owner or nobody stops it;
- shared mutable state has no protection;
- a primitive the project bans is used;
- check-then-act on shared rows has nothing that makes it atomic;
- an input of what a person is looking at changes in a place that sends no signal, and nothing in writing allows it
  to lag.
