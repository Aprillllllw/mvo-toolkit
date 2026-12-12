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

`demo/dashboard.html` is the dashboard I use every day. One file, two modes.

- **In a browser or on the live link:** it runs on sample data. Clicks work but aren't saved.
- **As a Claude desktop app:** it reads and writes your own hub folder.

### Run it on your own folder

1. Open the Claude desktop app and ask it to publish `demo/dashboard.html` as an artifact. It has to be your own copy. Claude only grants file access to artifacts you own.
   - **For the agent doing the publish:** declare two capabilities when you publish: `capabilities: {desktop: {}, sample: {}}`. `desktop` lets it install as an app and use your folder. `sample` is used by the dashboard's AI features. Keep the file as it is. Its manifest already asks for `full-access`. Without `desktop`, the install option won't show up.
2. Open your artifact in the Claude desktop app and install it as a desktop app.
3. Open the app. Pick a folder (the default is `~/Content Hub`) and click **Use this folder**.
4. Allow full access when Claude asks.
5. Check the list of folders it will add, then click **Create**. It never overwrites existing files.

Then point your agents at that folder. They write cards in the formats in [Hub rules](hub/HUB_RULES.md). The dashboard picks them up.

The interface is English only. To add your language, see [Add a language](ADD_A_LANGUAGE.md).
