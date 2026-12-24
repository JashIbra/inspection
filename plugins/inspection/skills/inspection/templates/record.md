# Inspection record — {branch}

## Sitting of {date}: review at `{commit}`

- Subject: `{merge base}`..`{commit}` against `{base branch}`{, with uncommitted changes: stamps provisional}
- Verdict: {Passed / Passed with remarks / Not passed}{, provisional}
- Runs known: {what was known of builds and test runs on the subject, or "none known"}

| Inspector | Verdict | Stamped at | Blocking | Remarks |
|---|---|---|---|---|
| {domain} | {APPROVED / APPROVED WITH REMARKS / REFUSED} | `{commit}` | {count} | {count} |
| {domain} | APPROVED, carried from `{commit}`: nothing in its mandate changed since | `{commit}` | 0 | 0 |

Not seated:

- {domain}: {why.}

### Blocking findings

1. **{Inspector}** — `{path:line}` — rule {id}
   - What goes wrong: {who does what, and what wrong thing happens.}
   - Instead: {what to do.}
   - Decision: {fixed in `{commit}` / rejected by the owner on {date}: {reason} / waiting for the owner}

### Remarks

1. **{Inspector}** — `{path:line}` — {the remark.}

### Debt seen nearby

1. **{Inspector}** — `{path:line}` — {what is wrong; the other places; how it should become.} Note left in
   `{commit}` / added to rule {id} of the rulebook / not placed: {why}.

### Defects seen nearby

1. **{Inspector}** — `{path:line}` — {who does what, and what wrong thing happens.} {Recorded as a task /
   declined by the owner on {date} / waiting for the owner.}

### Dropped by the chair

- **{Inspector}** — `{path:line}` — {the finding, and why it did not hold when checked; or: overruled by the
  owner on {date}, verdict recounted from {REFUSED} to {…}; or: stamp given on the wrong subject.}

### What each inspector checked

- **{Inspector}**: {the "Checked" lines of its stamp.} Not covered: {…}
