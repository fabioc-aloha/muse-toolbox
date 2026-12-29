# Adopt only the GitHub Data API connector

Copy the prompt below and paste it to your Muse. This one is for
publishing to GitHub from inside Muse, where ordinary git push
cannot sign in. If you never publish code or files to GitHub, you
do not need it.

```text
I want to adopt one tool from Muse Toolbox: the GitHub via the
Data API connector pattern, from
https://github.com/fabioc-aloha/muse-toolbox

Please read connectors/github-data-api-push.md in that repo, plus
its AGENTS.md. Then:
1. Ask me the entry's configuration questions one at a time, in
   plain language. Never ask me to paste a token or key into chat;
   use my secure credential storage only.
2. Name the exact repos this may publish to. Publishing is never
   ambient: if a repo is not on my list, stop and ask.
3. Prove the pattern on one small, harmless file first, and verify
   it landed by reading the repo back.
4. Follow the entry's lessons: per-directory trees, repo-root
   relative paths, full hashes, and push scripts executed, never
   imported.
```
