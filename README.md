# MVO Toolkit: build a minimum viable AI organization

A small set of roles, one shared folder and a few rules that turn a pile of AI tools into a team that reports to you once a day. Then you spend your time on the work only you can do.

It's built around **jobs, not models**. Claude, ChatGPT, Grok, Gemini, a cron job: any of them can fill a role. If you only have one AI, one AI plays every role.

The worked example is my own **Content Hub**, the system I use every day to run my X account. The toolkit works for any business where you work with agents.

**Live demo (sample data):** [Open the Content Hub dashboard](https://claude.ai/artifact/2xZ5XocULpT8xxJvuXsWHi) · or open [`cases/content-hub/demo/dashboard.html`](cases/content-hub/demo/dashboard.html) in any browser. To run it on your own folder, see [the install steps](cases/content-hub/README.md#run-it-on-your-own-folder).

## The problem it solves

AI made ideas cheap. You used to research 5 topics a day. Now an agent hands you 100, pings you every hour, and you check on it all day to see if it finished.

You end up carrying AI output around instead of thinking.

An MVO flips it. Agents don't message you. They write to one shared folder. One Lead reads everything and gives you a short list of decisions each morning. You decide, then go do your part.

## How it fits together

```
Minimum Viable Organization        the method
        │
   MVO Toolkit                     what's in this repo
   ├─ blueprint/roles/             org blueprint + role skills
   ├─ memory/                      shared memory
   └─ governance/                  the rules
        │
   cases/content-hub/              my worked example
   your business                   sales, support, hiring...
```

## What you can take

| # | File | What it is |
|---|---|---|
| 1 | [`01_self_check.md`](01_self_check.md) | 30-second check: are you using AI, or working for it? |
| 2 | [`02_blueprint.md`](02_blueprint.md) + [`cases/content-hub/how_it_runs.md`](cases/content-hub/how_it_runs.md) | The single-report architecture, and a real 24-hour run |
| 3 | [`03_automate_or_not.md`](03_automate_or_not.md) | What to automate, and what a founder should never hand off |
| 4 | [`04_setup_checklist.md`](04_setup_checklist.md) + [`prompts/ai_chief_of_staff.md`](prompts/ai_chief_of_staff.md) | No-code setup checklist, and a paste-ready prompt for Claude or ChatGPT |
| + | [`cases/content-hub/grok-bots/`](cases/content-hub/grok-bots/) | Starter Grok Bot team for X growth: a Chief plus 9 single-job bots, paste-ready |
| + | [`cases/content-hub/x_metrics.md`](cases/content-hub/x_metrics.md) | The X metrics on the dashboard, and how each one is made from raw counts |
| + | [`cases/content-hub/demo/dashboard.html`](cases/content-hub/demo/dashboard.html) | The visual command center. Sample data in a browser, your own folder as a Claude desktop app |

## The roles

| Role | Job | Any tool that can… |
|---|---|---|
| **Owner** (you) | Decide. Do everything public. | (you) |
| **Lead** | Reads everything, checks it, sends you 3–5 decisions a day. The only one who reports to you. | read carefully and follow rules |
| **Scout** | Watches the outside world on a timer, flags what's worth acting on | search or browse in real time |
| **Researcher** | Answers your requests with sourced notes | read pages, transcripts, documents |
| **Builder** | Does repeatable production work from a written brief | follow a spec exactly |
| **Auditor** | Checks everyone's work against the rules. Reads only. | read files on a schedule |
| **Script** | Pulls fixed sources on a timer. No AI. | run on a schedule |

Full role cards: [`blueprint/roles/`](blueprint/roles/).

## Three rules that make it work

1. **One writer per file.** Every file has exactly one author. Nobody edits anyone else's file.
2. **Agents report to files, not to you.** No pings. The Lead is the single point of report.
3. **Agents never act in public.** No posting, replying, emailing or messaging. You do all of that yourself.

All the rules, and why each one exists: [`governance/`](governance/).

## Quick start (about 20 minutes)

1. Copy [`memory/folder/`](memory/folder/) into a folder your agents can reach (Obsidian, Google Drive, Notion, a Git repo).
2. Fill in [`governance/RULES.md`](governance/RULES.md): your business, what a good day looks like, your red lines.
3. Pick your level in [`04_setup_checklist.md`](04_setup_checklist.md). Start with Level 0 if you're unsure.
4. Paste [`prompts/ai_chief_of_staff.md`](prompts/ai_chief_of_staff.md) into Claude or ChatGPT. It becomes your Lead.
5. Run it for 7 days. Write down every time an agent gets something wrong in `errors/`. That list tells you what to fix next.

## FAQ

**Do I need Claude / Grok / three subscriptions?** No. Start with whatever you already pay for. See Level 0.

**I'm not a content creator. Does it still work?** Yes. The roles stay the same. Only what the Scout watches changes. See the table in [`02_blueprint.md`](02_blueprint.md).

**Can I change it, sell it, build on it?** Yes. MIT license.

Made by [@April_Wangtong](https://x.com/April_Wangtong). If you build your own version, tag me. I'd love to see it.
