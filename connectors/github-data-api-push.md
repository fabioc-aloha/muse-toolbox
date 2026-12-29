# GitHub via the Data API

## What it is

A connector pattern for publishing to GitHub from inside a Muse VM.
The standard GitHub connector covers reading repositories, code,
issues, and pull requests. This pattern adds full publishing: creating
blobs, trees, and commits through the GitHub Git Data API and updating
branch refs, with verification after every push.

## Why it exists

Ordinary `git push` over HTTPS cannot authenticate from the reference
Muse VM: the egress proxy does not substitute the stored credential
for github.com, only for api.github.com. The Data API works, so all
publishing goes through it. This pattern was built and hardened over
months of real pushes, including a 2,300-file environment backup.

## What it adds

- **Full-tree push**: stage a workdir, upload blobs, build trees,
  commit, update the ref, verify every blob hash landed.
- **Delta push**: for small changesets in large repos: upload only
  changed blobs against a base tree. Includes a shrink guard (refuses
  a local file under 25% of the remote blob's size without an explicit
  override) and protection for repo-root config files.
- **Initial push**: seeding an empty repo: the first file goes
  through the Contents API, because blob creation refuses empty
  repos, then the normal flow takes over.
- **Recovery**: a trees-only finisher that completes a push whose
  blobs all landed but whose tree or commit step died, without
  re-uploading.

## Configuration questions

1. Which GitHub account and token? The token needs Contents
   read/write on target repos; repository creation and About edits
   additionally need Administration. The credential lives in the
   owner's secure storage; the connector never handles its value.
2. Which repos may it publish to? Name them. Publishing is never
   ambient.

## Lessons baked in

- Tree objects must be built per directory, bottom-up. A directory
  with no tree of its own orphans its subtrees silently.
- Paths in a delta push are repo-root-relative, and base trees are
  referenced by full hash. Prefixes and workdir-relative paths create
  stray files at the wrong level.
- Push scripts are executed, never imported. Importing re-runs the
  push and creates orphaned commits.
- The API rate budget is shared across all of a day's GitHub work.
  Large pushes belong in a quiet window.
- A 403 during a big push may be a secondary rate limit even when the
  rate-limit endpoint reports budget remaining.

## Limits

- Single blob uploads fail above roughly 41 MB raw. Split large
  files into chunks with reassembly notes, or exclude them.
- Very large tree payloads time out; build trees incrementally.
- This pattern publishes. It does not replace the standard connector
  for issues, pull requests, or code reading.
