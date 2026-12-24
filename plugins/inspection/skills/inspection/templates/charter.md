# Inspection charter — {project}

Surveyed on {date} at commit `{commit}`. Run the inspection's setup again when the structure of the project
changes: a new part, a new platform, a new store, a new way of running concurrent work.

## Parts

| Part | Path | What it is | Stack | Interface | Platforms | Keeps data | Concurrent work |
|---|---|---|---|---|---|---|---|
| {name} | `{path}` | {purpose} | {stack} | {yes / no} | {targets} | {stores, or "no"} | {model} |

## Inspectors

| Inspector | Sits for | Evidence | Rulebook | Assessment |
|---|---|---|---|---|
| {domain} | {parts} | {why it applies} | `rules/{key}.md` | {sound / sound with debts: … / unsound in …} |

Not seated in this project:

- {domain}: {why it does not apply.}

## Where rules are already written

- `{path}` — {what it covers.}

## How a change is checked

- Base branch: `{branch}`
- Build: `{command}`
- Tests: `{command}` — {what the run needs, how long it takes}
- Lint: `{command}`

## Sibling repositories

- `{path or address}` — {what part of the product it holds; whether the inspection is set up there.}

## Models

{Which model and effort each inspector agent runs at, and why, if they differ from the session's.}
