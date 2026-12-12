# Architecture: the single-report hub

## The idea in one picture

```mermaid
flowchart LR
    S[Script<br/>official sources] --> F[(Shared folder<br/>feed / packs / research<br/>posts / metrics / qa)]
    SC[Scout<br/>live discussion] --> F
    R[Researcher<br/>videos, articles] --> F
    A[Auditor<br/>checks + weekly report] -. reads .-> F
    A --> F
    F --> E[Editor<br/>reads everything]
    E --> D[3–5 decision cards]
    D --> Y((You))
    Y -->|clicks: chase / skip / posted| F
```

Nobody talks to you except the Editor. Everyone else writes to the shared folder. The dashboard is just a window onto that folder.

## Why files, not chat

- **You can see everything in one place.** Open the folder or the dashboard and you know what every agent did.
- **Agents can be swapped.** A new tool only needs to read and write the same files.
- **Nothing is lost when a chat ends.** Files stay. Chat history doesn't.
- **Failures become visible.** An agent that can't finish writes an error card. You find it in the morning, not by accident a week later.

## Two speeds

| Lane | Window | Flow |
|---|---|---|
| **Fast lane: breaking news** | 2–4 hours | Script and Scout write news cards → Scout marks "worth chasing" and adds 2–3 angles → you click "chase", pick an angle, write → Editor fact-checks after |
| **Slow lane: decisions** | 1–3 days | Scout, Researcher and your comments section feed ideas → Editor checks and adds angles → you decide → you write → numbers come back 3 days later |

## A real 24-hour run

Times are an example. Use your own time zone. These are my run times and counts, not defaults. Pick yours based on what you need and how much AI usage your plan gives you. Fewer runs is fine. If an agent sets this up for you, it should ask you before it schedules anything.

| Time | Who | What lands in the folder |
|---|---|---|
| Every 30 min | Script | Official blog and release-page updates → `feed/` |
| Every hour | Scout | Live discussion on your main platform, "worth chasing" flags with angles → `feed/` |
| Every 2 h, daytime | Researcher | Second-platform trends (short video, IG, etc.) → `feed/` |
| Every 2 h, daytime | Scout | If you've posted less than your daily target: 3 ready-to-use idea packs → `packs/` |
| Every 3 h | Auditor | Rule checks on everyone's cards → `qa/` |
| 07:30 | Editor | Reads it all, writes 3–5 decision cards → `decisions/`. Handles one research request. |
| Morning, 10 min | **You** | Open the dashboard. Decide. Click. Go write. |
| Whenever you post | **You** | Click "posted". It's logged in `actions/`. |
| Night | Scout / script | Pulls your post numbers → `metrics/` |
| Monday | Auditor + Editor | Weekly report → `reports/`. Errors sorted → `errors/` |

## The card format

Every card is a small text block with a header. One file can hold many cards, split by `---`.

```yaml
id: 20261126-1430-scout-f03   # date-time-writer-number
type: news | idea pack | research request | decision card | error
line: personal brand | side project
platform: X | YouTube | TikTok | IG | Web
direction: AI | growth | careers | ...
owner: scout | researcher | editor
status: new | error            # later status goes in actions/, never edited here
created: 2026-11-26 14:30
sources: [url1, url2]
```

Status changes (seen, chase, skip, doing, posted) never edit the original card. They go in `actions/`, written by whoever made the choice. That keeps the one-writer rule intact.

## What breaks first (so you can plan for it)

- **Agents that need your computer awake.** Scheduled tasks on a laptop stop when it sleeps. Put the important ones somewhere always on, or accept gaps.
- **Two writers on one file.** Sync tools (OneDrive, Dropbox, iCloud) create conflict copies. One writer per file, always.
- **Unsourced numbers.** Agents will invent numbers if you let them. Require a source and date on every figure.
