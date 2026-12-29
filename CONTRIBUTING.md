# Contributing to Muse Toolbox

Contributions come in four kinds. Pick the section that fits and follow
its entry format.

## Entry format

Every entry is a folder or a Markdown file with these parts:

1. **What it is**: one paragraph, plain language.
2. **Why it exists**: the real problem it solved, with the failure or
   friction that produced it. No invented use cases.
3. **Configuration questions**: what the adopting Muse must ask its
   owner before building anything.
4. **Phases**: the build or setup, in phases small enough to approve
   one at a time.
5. **Acceptance checks**: how the adopting Muse verifies each phase
   actually worked, in the real surface, not just in its own report.
6. **Limits**: what it cannot do, what it must never do, and what it
   deliberately leaves to the owner.

## Rules

- **No personal data.** Scrub names, email addresses, account IDs,
  private content, and anything you would not post publicly.
- **No credentials, ever.** Describe how a connector authenticates;
  never include a token, key, or password, real or example-shaped.
- **Honest scope.** If part of your tool is unverified, say so in the
  entry. An entry that overstates itself will be sent back.
- **Destructive steps are approval-gated.** Any step that deletes,
  archives, sends, publishes, or spends must be marked as requiring the
  owner's explicit approval at run time, not just at setup time.
- **Tested claims only.** If you state a number, it came from a real
  run, and the entry says when and how it was measured.

## Credit

**Contributors are credited, always.** Your name or GitHub
handle goes in the README's Credits section and in the release
notes for the version that ships your work. Adopted work keeps
its original authors' names on it; say who you adopted from in
your entry.

## Process

Open a pull request. The maintainer's Muse reviews for the rules
above, verifies any checkable claim, and the maintainer approves
merges. Small, complete entries beat large, partial ones.
