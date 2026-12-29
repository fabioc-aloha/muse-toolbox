# Spaces Launcher (Space spec)

## What it is

A Space that is a registry of all your other Spaces: name, area,
description where one exists, and sharing state, with instant
search and filters, refreshed weekly from the real catalog.

## Why it exists

A busy Muse grows Spaces the way it grows side chats. The
reference environment reached 80 Spaces with no single place to
see them all. The launcher is that place, grouped by area (work,
money, health, home, food, music, and so on) so a Space can be
found by what it is for, not by remembering its exact name.

## Configuration questions

1. What are your areas? (Reference: derive them from the Spaces
   themselves, about a dozen, named in the owner's words.)
2. Refresh cadence? (Reference: weekly, Monday morning.)
3. How should shared Spaces appear? (Reference: flagged as shared,
   with the sharer named. A shared Space the owner cannot open
   from the launcher says so, with a note about where its content
   now lives.)

## Phases

1. **Census.** Read the real Spaces catalog. Seed the registry
   from it: no invented Spaces, no invented descriptions.
   Descriptions appear only where the Space's own record has one.
2. **Build.** Search, area grouping, and All / Sidebar / Library /
   Shared filters, each verified live during the build audit.
3. **Schedule.** Weekly re-scan replaces the registry on success
   only.

## Acceptance checks

- Registry count matches the catalog count, plus the launcher
  itself if it has a catalog record.
- Search and each filter are exercised during the audit, not
  assumed.
- Placement caveat, learned the hard way: the catalog payload may
  not carry whether a Space sits in the sidebar or the library.
  If it does not, the launcher must say so plainly and let the
  owner record placement themselves, saved per Space. Never fake
  placement data.

## Limits

- The launcher indexes Spaces; it does not edit their contents.
- A refresh that fails leaves the old registry in place, stamped
  with its original date.
