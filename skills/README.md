# Skills

A catalogue of reusable skills: packaged instructions that teach a
Muse a repeatable workflow. Entries here describe the skill, when it
should fire, and what it needs. Full skill files are added per entry
as they are scrubbed for publication.

## Catalogue format

Each skill entry carries:

- **Name and one-line purpose**
- **Trigger**: the request shapes that should fire it
- **Needs**: tools, connectors, or files it assumes
- **Failure modes**: what it does when its assumptions break
- **Origin**: the real work it was distilled from

## Seeded entries (full text in preparation)

- **Anti-hallucination discipline**: verify before claiming: a
  confidence ladder from primary source down to unverified, applied
  at generation time. Distilled from repeated corrections in real
  research and publishing work.
- **GitHub Data API push**: the runbook form of
  [connectors/github-data-api-push.md](../connectors/github-data-api-push.md),
  packaged as a skill a Muse can follow step by step.
- **Corpus QA sweep**: checking every output of a shared template or
  renderer, not a sample, with machine-checkable invariants and
  triage of every flag.
- **Spec-first distribution**: authoring tools the way this repo
  publishes them; see [patterns/](../patterns/).

## Rules

- A skill that only its author can run is documentation, not a skill.
  Entries must name their assumptions.
- Skills never carry credentials, personal data, or another owner's
  measured numbers as defaults.
