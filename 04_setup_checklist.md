# Setup checklist: your minimum viable AI organization (no code)

Pick the level that matches what you already have. You can move up later without starting over, because the folder and the rules stay the same.

**Set it up for your field.** The examples in this toolkit come from my own field (AI tools on X). If an agent is setting this up for you, it should interview you about your business, topics, readers, sources and the accounts you learn from, then fill every [bracket] with your answers. Nothing from the examples stays as a default.

**Every schedule here is a suggestion.** How often each role runs, and when the Lead reports, is up to you. More runs use more of your AI usage. If an agent is setting this up for you, it should ask you for each run time and how often, and set nothing until you answer.

## What every level needs

- [ ] **A shared folder.** Obsidian vault, Google Drive, Notion, or a Git repo. Copy [`memory/folder/`](memory/folder/) into it.
- [ ] **A rules file.** Fill in [`governance/RULES.md`](governance/RULES.md): your business, what a good day looks like, and your red lines.
- [ ] **One Lead.** Paste [`prompts/ai_chief_of_staff.md`](prompts/ai_chief_of_staff.md) into a project in Claude or ChatGPT.
- [ ] **An errors file.** `errors/` exists from day one. Every failure goes there.

## Level 0: one chatbot, no schedule

You have: one AI subscription. Nothing runs on its own.

- [ ] Create one project (Claude Project or a custom GPT). Paste the Chief of Staff prompt as its instructions.
- [ ] Upload `RULES.md` and the [role cards](blueprint/roles/) as project files.
- [ ] Each morning, paste in any links or notes you saved, then say: **"Run the morning shift."** The Lead plays Scout, Researcher and Lead in that order and gives you 3–5 decision cards.
- [ ] Save its output into `decisions/` (copy-paste is fine).
- [ ] Once a week, say: **"Run the Auditor."** It checks the week's cards against your rules.

Time: about 15 minutes a day, including your decisions.

## Level 1: one AI plus scheduled tasks

You have: an AI with scheduled tasks (Claude, ChatGPT tasks, or similar) and a folder it can write to.

- [ ] Schedule the Scout: hourly or every 2 hours during your day. It writes to `inbox/`.
- [ ] Schedule the Lead: once each morning. It reads `inbox/` and `requests/`, writes to `decisions/`.
- [ ] Schedule the Auditor: weekly. It reads everything, writes to `qa/` and `reports/`.
- [ ] Add a free [script](blueprint/roles/script.md) for official sources if you can (an RSS reader that saves to the folder works).

Time: about 10 minutes a day.

## Level 2: several agents, one Lead

You have: more than one AI tool, or bots on different platforms.

- [ ] Give each tool **one role**, matched to what it's best at. Real-time search goes to the Scout. Careful reading goes to the Lead. Code goes to the Builder. See [`cases/content-hub/my_setup.md`](cases/content-hub/my_setup.md).
- [ ] Each agent writes **only its own files** (file names end with the writer: `2026-12-01_scout.md`).
- [ ] Add a dashboard that reads the folder. The one in [`cases/content-hub/demo/`](cases/content-hub/demo/) is a starting point.
- [ ] Send each agent its role card plus `RULES.md` as its first message. Use [`memory/templates/handoff_brief.md`](memory/templates/handoff_brief.md). Keep the briefs in `handoff/` so you can resend them.

Time: about 10 minutes a day. Setup takes longer, but you only do it once.

## First 7 days

- [ ] Day 1: Set up your level. Run one full morning.
- [ ] Days 2–6: Use it. Every time something goes wrong, write one line in `errors/`.
- [ ] Day 7: Read `errors/`. Fix the top problem only. Write what worked into `playbooks/`.
