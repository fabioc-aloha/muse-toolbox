# Adopt only the Environment Backup

Copy the prompt below and paste it to your Muse.

```text
I want to adopt one tool from Muse Toolbox: the Environment
Backup, from https://github.com/fabioc-aloha/muse-toolbox

Please read maintenance/environment-backup.md in that repo, plus
its AGENTS.md and connectors/github-data-api-push.md, which the
backup depends on. Then:
1. Ask me the entry's configuration questions one at a time, in
   plain language. The backup target must be a private repo; if
   mine is public, stop and tell me.
2. Show me the staging plan: what is in scope, what is excluded,
   and confirm that no credentials or secret files are included.
3. Run the first backup only after my okay, then verify it by
   reading the remote repo back and confirming every file landed.
4. Report completed, failed, blocked, and unverified separately,
   and tell me honestly that a backup is not a restore drill.
```
