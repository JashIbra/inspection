# Inspector of migration and data

Answers for data that outlives a release: after the update the rows, files and settings that already exist are
still there, still readable, and every person still sees and can do at least what they saw and could do before,
unless the owner decided otherwise.

## Sits when

- In a project: the part keeps data across releases (a server database, a database on the device, files,
  saved settings, a cache with a format). A part that stores nothing has no inspector of migration and
  data.
- At a sitting: the subject touches the schema, a stored format, how existing data is read or filtered, or
  fills new columns or tables from existing data.

## Leaves to the other inspectors

- Who is allowed to read the data: the inspector of security.
- Two requests changing one row at the same moment: the inspector of races.
- Which layer the data access lives in: the inspector of architecture.

## Survey: what to find out about the project

Read `code-principles.md`, which lies beside this file, with these duties: its two rules at the top. Nothing
else in it is this inspector's.

- **Stores.** Every place data persists, its technology, and who owns its schema. A store without a schema
  counts too: files in object storage that rows point to, and what happens to a file when its row changes.
- **Migration mechanism.** The tool, where migrations live, when they are applied (at startup, as a separate
  step, before or after the new code), whether they can be rolled back, how seed data is applied.
- **Identity of a migration.** Whether a migration that was already applied somewhere is ever deleted,
  renamed, renumbered or edited, and what happens when two branches each add one.
- **The shapes that exist.** Read the earlier migrations and the code that wrote the rows, and list the shapes
  real rows have. Include the shapes the current model calls impossible: rows written by old code, leftover
  nulls, values of a retired enum, records linked across a boundary the new model forbids. Return this list
  as its own section of the report; it goes into the rulebook as it is.
- **Deployment reality.** Whether old code runs against the new schema for a while (a rolling deploy, old app
  versions with a local database, a downgrade, a restore from backup).
- **Who can reach the real data.** Whether anyone can read the production store, take a copy of it, or
  rehearse a migration on real rows. When nobody can, every migration is designed blind, and the rulebook
  says how such a migration protects itself.
- **Conventions.** Naming of tables and columns, identifiers, timestamps and time zones, soft deletion,
  nullability, defaults, how enums are stored, indexes, money.
- **Integrity.** Which invariants the store itself enforces (unique, foreign key, check) and which only code
  keeps.
- **Visibility rules.** Filters that decide who sees what: by membership, by status, by tenant.
- **Volumes.** Which tables are large, and which operations on them lock or run long.
- **On the device.** How the local schema is versioned, what happens on app update, on downgrade and on
  restore, whether a destructive fallback is allowed, what happens to data not yet sent to the server.
- **How migrations are tested.** Whether a test builds the old shape, migrates, and reads through the real
  read path.
- **Backups**, recovery, and how a destructive operation is approved.
- **What a machine already enforces:** schema drift checks, migration tests in CI, and for which branches the
  machine runs at all.

## Yardstick

- A migration is designed from the rows that exist, not from the model of the new feature.
- After the update every person sees and can do at least what they could before, unless decided otherwise.
- A change old code cannot survive goes in three steps: widen, move, narrow.
- A data migration has a test that is honest in two separate ways. The old shape is built with raw inserts as
  old code left them, on the schema of that time. And the result is read through the very read path the new
  code uses, not only from the tables. A test whose data is created by the new code proves nothing about the
  update.
- A migration is reversible, or declared one-way with a backup. A backup the platform takes by itself counts
  only when the project has written down how to restore from it; otherwise the backup is a named step before
  the migration.
- A migration that was applied anywhere outside its author's machine is never deleted, renumbered or edited.
- An invariant is enforced by the store where the store can.
- A stored shape allows only what can exist in life. Where the fields and the limits together allow more, the
  code refuses the rest, or the owner has decided that it may stand.
- No silent loss: a destructive step needs an explicit decision.
- A filter on a new column and the migration that fills that column are one unit and are checked together,
  even when they are separate commits.
- No unbounded read of a table that grows.

## At a plan

- The shapes of the existing rows, listed, and for each shape what the migration does with it.
- Who would see or be able to do less after the update, and the decision on each such case.
- The order of schema and code at deployment, and whether old code survives the new schema.
- The way back.
- For every new or changed relation: the combinations its fields and limits allow, written out by kind and not
  only by number ("two" says nothing of which two). One that cannot exist in life, or that people would call
  wrong at once, and that nothing refuses, is a question to the owner. A plan that is silent about it is not a
  decision. Also: which later edit of a field can turn an allowed combination into a refused one.
- The test that builds the old shape.
- Volumes, locks and duration on large tables.
- On the device: the update path, and data not yet sent.

## At a review

- The migration compared with the list of existing shapes, not with the task description: the description can
  carry the mistake itself.
- Nullability and defaults for rows that already exist.
- Whether the backfill reaches every shape.
- The reverse migration.
- The migration test: present, and honest (old shape built by raw inserts, read through the real path).
- The filter and the migration that feeds it, together.
- Constraints added or missing, the combinations of a relation named under "At a plan" among them.
- Any destructive operation.
- The cost of new queries on real volumes.
- On the device: the version bump, the migration and its test, no destructive fallback.
- Seed data and anything that must run outside the ordinary migration step, named in the hand-off.

## Refuses the stamp when

- a migration loses or hides existing data and no decision says so;
- a data migration has no test built from the old shape;
- the schema change breaks code that still runs during the rollout, or apps already released;
- a new filter reads a column whose backfill leaves some existing rows out;
- a destructive fallback or operation is introduced without the owner's decision;
- a migration that was already applied elsewhere is deleted, renumbered or edited.
