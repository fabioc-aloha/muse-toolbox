# Environment Backup

## What it is

A weekly backup of the assistant's own environment: memory, skills,
connector docs, configuration, and workspace essentials: to a
private GitHub repository, using a differential push that survives
API rate limits.

## Why it exists

The assistant's environment is the product of months of accumulated
context. In the reference environment, an early full push of about
7,000 files died on a GitHub secondary rate limit. The differential
design that replaced it reads the remote tree first, skips blobs
whose content is already there, and uploads only what changed (first
differential run: 2,059 skipped, 572 uploaded, verified complete).

## Configuration questions

1. Which private repo is the backup target? It must exist and be
   private. Nothing in the backup is public-safe by default.
2. What is in scope? (Reference: memory, skills, connectors,
   configuration, goals, and curated workspace files.)
3. What is always excluded? (Reference: node_modules and other
   reinstallable trees, credentials and secret files, caches.)

## Phases

1. **Stage.** Build the backup tree, pruning excluded trees and
   archiving generated source bundles so file counts stay sane.
2. **Differential push.** Compare against the remote tree by content
   hash. Upload only new or changed blobs. Build trees per directory,
   bottom-up, then commit and update the ref.
3. **Verify.** Read the remote tree back and confirm every staged
   file is present with a matching hash.

## Acceptance checks

- The verification step reports zero missing files.
- A second run immediately after the first uploads near zero blobs.
- The repo stays private; the run fails loudly if it is not.

## Limits

- Publishing uses the Git Data API; ordinary git push cannot
  authenticate from a Muse VM. See
  [connectors/github-data-api-push.md](../connectors/github-data-api-push.md).
- Large single files have an API ceiling (about 41 MB raw per blob in
  practice). Split or exclude anything larger.
- A backup is not a restore drill. Test restoring into a scratch
  folder before trusting it.
