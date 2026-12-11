# Example: how I fill the roles

This is one setup, not the setup. Your tools will be different. The roles stay the same.

| Role | What I use | Why this tool |
|---|---|---|
| Owner | Me | Picks, writes, posts. By hand, every time. |
| Lead (Editor) | Claude | Reads carefully, follows long rule files, good at fact checks |
| Scout | Grok (scheduled tasks) | Best real-time view of X |
| Researcher | A second research agent | Watches short-video platforms, reads transcripts and ad libraries |
| Builder | Codex | Builds the dashboard from written work orders. A fresh reviewer agent checks its work, never Codex itself |
| Auditor | A scheduled Codex task | Checks everyone's cards every few hours. It's a different model from the Editor, which writes most cards. It never reviews the dashboard code it built: a fresh reviewer agent does that |
| Script | A small Python script on a timer | Official blogs and release pages, every 30 minutes, no AI |
| Dashboard | A Claude artifact installed as a desktop app | Reads the folder directly, refreshes every minute |
| Folder | A notes vault synced to a cloud drive | Every agent can reach it |

## What I learned the hard way

- **Sync tools hate two writers.** Before the one-writer rule, two agents edited the same file and the sync tool made conflict copies. One writer per file fixed it.
- **Scheduled agents need the computer awake.** When my laptop slept, the Scout went quiet. The dashboard now shows how long since each role last wrote, so silence is visible.
- **Agents will push for more ideas.** I capped the Editor at 5 decision cards a day. Fewer, better choices beat a long list.
- **The Auditor should be a different model.** The same model reviewing its own work misses the same things twice.
- **Agents never post.** Every post, reply and DM on my account is typed by me.
