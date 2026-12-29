# Pattern: Spec-First Distribution

## The pattern

Publish the specification, not the software. A tool ships as a README
and a spec written for another Muse to build from: configuration
questions, phases, acceptance checks, and limits. The adopting Muse
interviews its owner, builds phase by phase, verifies each phase, and
waits for approval at every gate.

The pattern was proven at community scale by Muse OS (fuzionix,
December 2026): a repo containing no code at all, adopted by owners
whose Muses built their own instances from its BUILD and SPEC files.

## Why it fits Muse

- Every Muse environment differs: different Spaces, schedules,
  connectors, and owner preferences. A spec adapts; a binary does not.
- The build is inspectable. The owner sees what their Muse made, in
  their own environment, instead of trusting shipped code.
- Approval gates are native to the format. Phases end where a
  destructive or irreversible step begins.

## The contract

A spec-first entry must contain:

1. Configuration questions, with the author's own answers marked as
   reference, never as defaults.
2. Phases small enough to approve one at a time.
3. Acceptance checks that run against the real surface (the served
   page, the read-back list, the measured disk), not the builder's
   own claim.
4. Limits stated in the entry: what it cannot do, what it must never
   do, and what remains unverified.

## Failure modes

- **Spec drift.** The author's environment moves on and the spec
  describes a process nobody runs anymore. Counter: entries are
  reviewed when the underlying ritual changes, and the review is
  part of the ritual.
- **Confident nonsense.** A spec written from imagination reads as
  well as one written from practice. Counter: the origin rule in
  CONTRIBUTING.md. Every entry names the real work it came from.
- **Cargo-cult adoption.** An adopting Muse copies the reference
  answers instead of interviewing its owner. Counter: AGENTS.md
  makes the interview mandatory.
