# Inspection charter — {project}

Surveyed on {date} at commit `{commit}`. Ask the owner for a new survey when the structure of the project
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

## Borders between inspectors

One question has one owner. Where two mandates meet in this project:

- {the question} — {the inspector who owns it}; {the neighbouring question} — {its owner}.

## Where rules are already written

- `{path}` — {what it covers.}

## How a change is checked

- Base branch: `{branch}`
- Build: `{command}`
- Tests: `{command}` — {what the run needs, how long it takes}
- Lint: `{command}`
- Automatic run: {which checks a machine runs by itself, and for which branches}

## Design source

{Where the mockups live, and by what a session opens one: the connector and its tools that read, files of
the repository, or "nothing a session can open". Remove the section when the project has no inspector of
design.}

## Other review procedures

- {the procedure} — {how the inspection stands beside it: instead of it, before it, or feeding it.}

## Sibling repositories

- `{path or address}` — {what part of the product it holds; whether the inspection is set up there.}

## Models

{Which model and effort each inspector agent runs at, and why, if they differ from the session's.}

## Where these files live

{Whether git ignores `.claude/inspection/` and `.claude/agents/` here, so whether the files stay on this
machine or are shared with the team. The rulebook of security names exact weak places.}

## Lessons for the skill

{General lessons from defects the inspection missed in this project, kept here until the skill itself carries
them. Every inspector reads them. Remove the section while there are none.}

## Setup

Setup finished on {date}. This line is written last; a charter without it belongs to a setup that was
interrupted.
