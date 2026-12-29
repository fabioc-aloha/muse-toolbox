# VM Monitor (Space spec)

## What it is

A Space that shows real measurements of your Muse VM: uptime, load
averages, processor count and model, memory and swap, disk usage,
and workspace size, refreshed daily.

## Why it exists

The Muse OS reference build could not measure its host at all: its
system monitor had to report the host as unavailable. A Muse with
real VM access has no such excuse. In the reference environment the
first snapshot caught memory at 92 percent used, the kind of warning
that is invisible until something fails.

## Configuration questions

1. Refresh cadence? (Reference: daily, early morning, owner's
   timezone.)
2. Which disk and workspace paths matter? (Reference: the home
   volume and the workspace root.)
3. Should the snapshot include the largest workspace areas?
   (Reference: yes, top areas only; the deep scan belongs to the
   Workspace Explorer.)

## Phases

1. **Measure.** Run the real commands (uptime, load average,
   processor info, memory, disk, directory sizes) and capture the
   outputs with a timestamp.
2. **Build.** Create the Space seeded with that snapshot. Every
   figure is labelled with its source command and capture time.
3. **Schedule.** Add the daily refresh. The refresh replaces the
   snapshot only on success; on failure the old snapshot stays,
   with its original stamp, and the error is shown beside it.

## Acceptance checks

- An independent re-measurement matches the displayed figures.
- Figures the VM cannot provide say "not available". They are
  never estimated.
- The audit sandbox may not be able to run the refresh action end
  to end (agent tasks cannot always spawn there). If so, say so
  plainly: the first scheduled run is the real proof, and it is
  reported as unverified until then.

## Limits

- The monitor reports what the machine reports about itself, which
  may differ from the plan allocation in your subscription. Label
  figures as machine-reported.
- It watches; it does not fix. A full disk is a finding for the
  Disk and Workspace Cleanup, not for this Space.
