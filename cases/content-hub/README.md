# Case: Content Hub

The MVO toolkit, applied to running a personal brand on X. This is the setup I use every day.

In this case the Lead is called the **Editor**, and shared memory is called **the hub**.

## What's here

| File | What it is |
|---|---|
| [`how_it_runs.md`](how_it_runs.md) | Two speeds (breaking news and daily decisions) and a real 24-hour run |
| [`my_setup.md`](my_setup.md) | Which tool fills which role, and what I learned the hard way |
| [`hub/`](hub/) | The hub folder and its rules, ready to copy |
| [`decision_card.md`](decision_card.md) | The daily decision card, with angles and first lines |
| [`research_request.md`](research_request.md) | How I ask for research, and what comes back |
| [`demo/`](demo/) | The dashboard, running on sample data |
| [`grok-bots/`](grok-bots/) | A starter Grok Bot team: the Chief plus 9 single-job bots, paste-ready |
| [`x_metrics.md`](x_metrics.md) | Every X metric on the dashboard, and how it's made |

## The roles in this case

| MVO role | Here it's… | Does |
|---|---|---|
| Owner | Me | Picks topics, writes every post, posts by hand |
| Lead | Editor | 3–5 decision cards each morning, with angles and first lines |
| Scout | Scout | Watches X hourly, flags what's worth chasing, sends idea packs when I'm short of posts |
| Researcher | Researcher | Answers my research requests, watches short-video platforms |
| Builder | Builder | Built the dashboard from written work orders |
| Auditor | Auditor | Checks every card against the rules, writes a weekly report |
| Script | Script | Pulls official AI blogs and release pages every 30 minutes |

## The dashboard

The demo is the same dashboard I use, with sample data in place of my own. Clicks work but aren't saved.

- Open `demo/dashboard.html` in any browser. The "get angles" button shows sample angles.
- Open the live version on Claude (link in the main README) and the button writes fresh angles with Claude.

It's a view-only demo. It can't read your own folder as it is: a page opened in a browser can't read local files, and the code expects the card fields used in my hub (some in Chinese). To wire it to real data, swap the `demoFs` object for real file access and map the fields. Treat it as a design starting point, not a finished app.
