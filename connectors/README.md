# Connectors

Custom connectors that extend what a Muse can reach, beyond the
standard connector set. Each entry states plainly what it adds over
the standard option, how it authenticates, and where its limits are.

| Connector | Adds over standard |
| --- | --- |
| [GitHub via the Data API](github-data-api-push.md) | Full repository publishing from inside the VM: whole-tree pushes, guarded delta pushes, and recovery, where the standard connector is read-and-issues focused and `git push` cannot authenticate |

## Rules for connector entries

- Authentication is described, never demonstrated. No tokens, keys,
  or credential-shaped examples.
- An entry that wraps an undocumented API says so, and names what
  breaks when the API changes.
- Rate limits and failure modes are part of the spec, not footnotes.
  A connector that fails silently is worse than one that fails loudly.
