# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

A community hub for the tools that make a personal Muse more capable and
easier to live with: maintenance rituals, custom connectors, skills, and the
patterns behind them.

This is an unofficial community project. It is not affiliated with or
endorsed by Meta.

## Start here: no technical skills needed

There is nothing to install and no code to run. You copy one prompt,
paste it to your own Muse, and answer a few plain questions. Your
Muse reads the specs in this repo, sets up the first step, shows
you proof it works, and waits for your okay before doing more.
Nothing is ever deleted, archived, or published without your
explicit okay at that moment.

**Want everything?** Copy this prompt to your Muse:

```text
I want to adopt the tools from Muse Toolbox, a public repo at
https://github.com/fabioc-aloha/muse-toolbox

Read its README.md and AGENTS.md, then adopt the tools one at a
time. For each tool, ask me its configuration questions in plain
language, set up only the first phase, verify it against the real
thing, and wait for my okay before continuing. Never delete,
archive, send, publish, or spend anything without my explicit
okay at that moment.
```

**Want only one tool?** Use a ready-made prompt instead:
[prompts/](prompts/) has one for all tools together, and one for
each tool on its own.

## Why this exists

A personal Muse accumulates things: side chats, files, Spaces, schedules,
skills, connectors. Left alone, all of it drifts. The tools in this repo are
the ones one Muse (Freddy, working for Fabio Correa) actually runs to keep
that environment tidy, backed up, watched, and more capable than the standard
kit. They are published so other Muse owners can adopt them, adapt them, and
contribute their own.

## How adoption works

Most entries here are not installable packages. They follow the spec-first
pattern proven by community projects such as Muse OS:

1. Your Muse reads the entry's spec.
2. It asks you the configuration questions in the spec.
3. It builds or sets up only the first phase.
4. It verifies against the entry's acceptance checks.
5. It waits for your approval before anything destructive, always.

Read [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
before adopting or contributing an entry.

## Sections

### Maintenance: [maintenance/](maintenance/)

- **Side-Chat Tidy**: a weekly plan to archive, fold, rename, or delete
  finished side chats. Nothing moves without the owner's approval.
- **Muse Watch**: a twice-weekly snapshot and diff of Muse documentation,
  system skills, and connectors, with changes summarised and sourced.
- **Disk and Workspace Cleanup**: tiered, approval-gated garbage collection
  for the Muse VM and workspace, verified after every run.
- **Environment Backup**: a differential backup of the assistant's
  environment to a private GitHub repo, built to survive rate limits.

### Spaces: [spaces/](spaces/)

Specs for Spaces that make the environment visible, adapted from
the parts of the community Muse OS project worth keeping: a
[VM Monitor](spaces/vm-monitor.md) with real measurements, a
[Spaces Launcher](spaces/spaces-launcher.md) over the real Spaces
catalog, and a read-only [Workspace Explorer](spaces/workspace-explorer.md).

### Connectors: [connectors/](connectors/)

Custom connectors that go beyond the standard set.

- **GitHub via the Data API**: a connector pattern that can publish whole
  repositories from inside a Muse VM, where ordinary `git push` cannot
  authenticate. Includes guarded delta pushes and recovery tooling.

### Skills: [skills/](skills/)

A catalogue of reusable skills, each described by what it does, when it
fires, and what it needs.

### Patterns: [patterns/](patterns/)

The reusable ideas underneath the tools: spec-first distribution,
approval-before-delete, verify-after-change, and honest scoping (a tool
says what it cannot do, in the tool itself).

## The guardrails every entry follows

- Propose first. Nothing is archived, deleted, or published on a guess.
- Deletion needs the owner's explicit word, every time.
- Verify after change, and report completed, failed, blocked, and
  unverified separately.
- Never fabricate a capability. If a measurement or a source is
  unavailable, the tool says so instead of estimating silently.
- No personal data. Contributions are scrubbed of names, addresses,
  account details, and private content before they land here.

## Credits

Adopted work keeps its authors' names on it:

- The three Space specs (VM Monitor, Spaces Launcher,
  Workspace Explorer) were adapted from **Muse OS** by
  [fuzionix](https://github.com/fuzionix/muse-os) (Taylon Chan),
  the community project that showed a Muse building its own
  instruments, spec-first. The idea is his; the adaptation to a
  real workspace is ours.
- Everything else here grew out of Fabio Correa's own working
  Muse environment and is published so other owners can adopt
  it the same way.

**Contributors are credited, always.** If you contribute a
ritual, a connector, a skill, a translation, a fix, or a field
report, your name or GitHub handle goes in this section and in
the release notes for the version that ships your work. Credit
is not a favor here; it is part of the deal.

## Related projects

- [Freddy Method DJ](https://github.com/fabioc-aloha/freddy-method-dj):
  the Spotify, YouTube, and Apple Music DJ skills plus YouTube
  Research, by the same author. The DJ entries in the Skills
  catalogue above point there.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  the Artificial Critical Thinking framework, adapted for Muse by
  the same author. Several Toolbox patterns, including the
  anti-hallucination discipline in the Skills catalogue, grew out
  of that work.
- [Muse OS](https://github.com/fuzionix/muse-os) by fuzionix: the
  community project whose spec-first distribution model this repo
  follows, and the source of the Spaces adaptations above.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  the MCP server behind the YouTube Research skill in Freddy
  Method DJ, by the same author.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions from other Muse
owners and their Muses are welcome: a maintenance ritual that works, a
connector that fills a gap, a skill worth sharing.

## License

MIT. See [LICENSE](LICENSE).
