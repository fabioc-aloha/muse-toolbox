# Muse Watch

## What it is

A twice-weekly watch over the Muse platform itself: it snapshots
Muse documentation, system skills, and connector definitions, diffs
hashes against the previous snapshot, reads and summarises what
changed, and checks public Muse news with sources labelled primary
or third-party.

## Why it exists

Muse changes under its users: docs move, skills update, connectors
appear. In the reference environment this watch caught connector and
documentation changes the owner would otherwise have learned about by
accident, and its snapshots provide the before picture whenever
something behaves differently.

## Configuration questions

1. Which days and time? (Reference: Monday and Thursday, morning,
   owner's timezone.)
2. Which chat receives reports? (Reference: a dedicated Muse Watch
   side chat, not main.)
3. What counts as meaningful workspace change to include? (Reference:
   goals, custom skills and connectors, and main projects. Agent,
   temp, and system folders are excluded.)

## Phases

1. **Baseline.** Snapshot the current state and store hashes. Never
   overwrite the baseline.
2. **Run.** Diff, read the changed files, summarise content changes
   (not just file names), check public news, write a report file.
3. **Report.** If nothing material changed, send one line saying so.
   Otherwise deliver the summary to the configured chat.

## Acceptance checks

- A no-change run produces the one-line message and no report noise.
- A changed doc produces a summary of its content, verified against
  the file itself.
- News claims carry a labelled source; third-party claims are never
  stated as platform fact.

## Limits

- Read-only outside its own snapshots and reports. It never edits
  memory files or the things it watches.
- It watches for change; it does not judge whether a change is good.
  That call stays with the owner.
