# Spaces

Specs for Muse Spaces that make the environment visible. All three
were adapted in December 2026 from the one part of the community
Muse OS project (fuzionix) that survives contact with a real
workspace: not the desktop costume, the honest instruments.

| Space | Refresh | What it shows |
| --- | --- | --- |
| [VM Monitor](vm-monitor.md) | Daily | Real measurements of the Muse VM: uptime, load, memory, disk, workspace size |
| [Spaces Launcher](spaces-launcher.md) | Weekly | A searchable registry of every Space, grouped by area, with owner-recorded placement |
| [Workspace Explorer](workspace-explorer.md) | Weekly | A read-only snapshot browser over the real workspace: largest areas, storage by type, largest files |

## Shared principles

- **Real data or "not available".** Every figure comes from a
  measurement the Muse actually ran, labelled with its source and
  capture time. Nothing is estimated silently.
- **Snapshots, not live feeds.** A Space displays the last measured
  snapshot. Refresh is a scheduled re-measurement, and if a refresh
  fails, the old snapshot stays on display with its original stamp.
- **Read-only.** None of these Spaces can delete, move, or change
  anything. Cleanup decisions happen in chat, with the owner.
