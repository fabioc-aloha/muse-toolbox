# Disk and Workspace Cleanup

## What it is

Tiered garbage collection for the Muse VM and workspace. Items are
grouped into tiers by risk, the owner approves tiers, the cleanup
executes, and disk and workspace sizes are verified after.

## Why it exists

VMs fill quietly: SDKs, toolchains, build caches, browser downloads,
and the leftovers of finished projects. In the reference environment
a December 2026 run took disk usage from 74 GB to 39 GB. An earlier
tiered workspace cleanup took the workspace from 14 GB to 9.7 GB,
verified after, with active project folders untouched.

## Configuration questions

1. What is always regenerable in this environment? (Reference:
   package caches, browser downloads, build outputs, node_modules.)
2. What needs a fresh download before it can be used again if
   removed, and is that cost acceptable? (Reference: Android SDK and
   firmware toolchains; removal is fine, but the cost is stated in
   the plan before approval.)
3. What is never touched? (Reference: active project sources, book
   and manuscript content, backup staging, anything the owner names.)

## Phases

1. **Inventory.** Measure disk and workspace. List the heavy areas
   with real sizes and what each item is.
2. **Tier.** Tier 1: regenerable junk. Tier 2: heavy, rarely used,
   re-downloadable. Tier 3: owner's call, named one by one.
3. **Approve, execute, verify.** Run only approved tiers. Measure
   again and report before and after figures from the machine, not
   from the plan.

## Acceptance checks

- Before and after sizes come from fresh measurements.
- Every removed path is confirmed gone; every protected path is
  confirmed present.
- Anything that will need a re-download is listed in the report, so
  the cost surfaces now, not mid-project later.

## Limits

- Deletion is permanent where the trash is emptied; the plan says
  which tier that applies to before approval.
- This ritual does not run on a schedule in the reference
  environment. It runs when the owner asks, or when a monitor shows
  the disk filling. Automating the inventory, never the deletion,
  is a reasonable adaptation.
