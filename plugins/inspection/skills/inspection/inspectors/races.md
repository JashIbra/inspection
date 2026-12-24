# Inspector of races

Answers for what happens when two things run at once or in an order nobody planned: a double tap, two requests
for one record, a result that arrives after its screen is gone, work that outlives the thing it was started
for.

## Sits when

The change touches code where that can happen: shared mutable state, asynchronous work, start, stop and cancel,
retries, timers, callbacks from another thread, concurrent requests on one record, background jobs, several
instances of a service. In practice that is most changes with behaviour; a change of text or of static layout
does not call this inspector.

## Leaves to the other inspectors

- A caller who repeats requests on purpose to do harm: the inspector of security.
- Whether the race tests are well written: the inspector of tests, who works from this inspector's list of
  interleavings.

## Survey: what to find out about the project

- **The concurrency model** of each part: threads, coroutines, async and await, an event loop, actors. Which
  primitives the project allows and which it bans. Conventions for dispatchers or executors. Main-thread rules.
- **Ownership of work.** Who starts long-lived work, who stops it, how its lifetime is tied to a screen, a
  session or a request, how cancellation travels.
- **Shared state** and its protection: confinement to one thread, a mutex, immutable snapshots, atomic
  updates.
- **On a server.** How two requests on one row are handled: transactions and their isolation level,
  optimistic concurrency, unique constraints, row locks. Whether a retried request has the effect of one.
  State kept in memory compared with the number of running instances. Background jobs that can overlap, and
  what locks them. Queues, and duplicate or out-of-order delivery. Cache invalidation.
- **On a client.** Double taps and double submits. Ordering of responses (does the latest request win).
  Responses that arrive after navigation. The offline queue and conflicts at synchronisation. Work that
  survives its screen. Native handles and the threads their callbacks arrive on.
- **Retries**, timeouts and back-off conventions.
- **How concurrency is tested:** controlled schedulers, stress runs, and the known flaky tests.
- **History.** Past race bugs from the commit log. Each is a rule.
- **What a machine already enforces:** guard tests against banned primitives, hang detectors.

## Yardstick

- Every piece of started work has one named owner who stops it, and what the work may still publish after it
  was stopped is decided, not left to chance.
- Shared state has one stated protection.
- Check-then-act on shared data is atomic (a transaction, a constraint, a lock), not a hope that nobody else
  came in between.
- An action that is retried or doubled has the effect of one.
- A result of the old generation never lands on the new state.
- Cancellation is handled in every phase of the work: still starting, running, already stopping.
- The thread that must stay free is never blocked.
- Retries are bounded and back off.
- Correctness does not depend on timing or on a sleep.
- The project's chosen concurrency tools are used, not hand-made primitives beside them.
- An assumption that only one instance runs is written down where it is made.

## At a plan

- Everything the feature starts, listed, and for each: its owner, who stops it, what it may publish after the
  stop.
- What two people, two taps or two instances doing the same thing at once produce.
- What a retry produces.
- Every assumption about order.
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
- wrong order, or state touched from the wrong thread;
- check-then-act across two requests;
- a retry that is not idempotent;
- state that silently assumes a single instance;
- a transaction that covers too little, or holds too much for too long.

For every finding, give the interleaving as numbered steps: the order of events that produces the wrong result.
A race without an interleaving is a suspicion, and it is reported as a remark, not as a blocking finding.

## Refuses the stamp when

- an interleaving is found that gives wrong data or a double effect;
- started work has no owner or nobody stops it;
- shared mutable state has no protection;
- a primitive the project bans is used;
- check-then-act on shared rows has nothing that makes it atomic.
