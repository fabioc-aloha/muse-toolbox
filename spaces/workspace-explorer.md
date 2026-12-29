# Workspace Explorer (Space spec)

## What it is

A read-only Space that browses a measured snapshot of your real
workspace: largest top-level areas, storage by file type, largest
files, and an exportable cleanup shortlist. Nothing can be deleted
or moved from the page.

## Why it exists

Cleanup decisions need evidence, and "the workspace is big" is not
evidence. In the reference environment the first snapshot (about
53 GB) showed the shape of the problem at a glance: projects 15 GB,
Spaces data 5.7 GB, virtual environments 3.7 GB, and images the
largest file type at 9.1 GB.

## Configuration questions

1. Refresh cadence? (Reference: weekly. A full scan of a large
   workspace takes minutes, not seconds; daily is waste.)
2. How deep should the largest-files scan go, and how will the
   page label that scope? (Reference: full scan preferred; any
   depth limit is printed on the page next to the list.)
3. What goes on the cleanup shortlist export? (Reference: the
   snapshot itself, as a plain list the owner can act on in chat.)

## Phases

1. **Measure.** Size the top-level areas, total storage by file
   type, and scan for the largest files. Stamp everything with
   the capture time.
2. **Build.** Seed the Space with the snapshot: totals and stamp
   up top, areas and types with share bars, the largest-files
   list with its scope label, search over the snapshot.
3. **Schedule.** Weekly re-measurement, replacing the snapshot
   only on success.

## Acceptance checks

- Spot figures are re-measured independently and match.
- The largest-files list is checked against a full scan before
  shipping, not a quick partial one.
- Search narrows the page live during the audit, with honest
  empty states.

## Limits and lessons

- **Apparent size is not disk usage.** Sparse files can appear to
  be gigabytes while occupying almost no disk. Rank largest files
  by disk blocks used, or label the list as apparent size.
- **A depth-limited scan gets the ranking wrong.** In the
  reference build, a depth-3 scan missed a 232 MB cache file that
  outranked a 112 MB binary the quick scan had listed fifth.
- **Recent-files lists fill with system noise** (database write
  ahead logs, caches) unless filtered to files a human would
  recognise. Either filter, or label the section honestly as
  raw.
- Read-only means read-only: deletion happens in chat, through
  the tiered cleanup, with the owner's approval.
