# Shared memory

Your agents don't share a brain. They share a folder. That folder is the team's memory: what came in, what was decided, what broke, and what works.

Copy [`folder/`](folder/) to wherever every agent can read and write: an Obsidian vault, Google Drive, Notion, a Git repo.

| Folder | What goes in | Who writes |
|---|---|---|
| `inbox/` | Incoming signals | Scout, Script |
| `requests/` | Owner's requests, and the answers | Owner asks, assigned role answers |
| `decisions/` | 3–5 decision cards a day | Lead |
| `actions/` | Owner's choices: yes, no, done | Owner |
| `qa/` | Rule-check findings | Auditor |
| `reports/` | Weekly report | Auditor |
| `errors/` | Monthly error log | Lead |
| `playbooks/` | Steps that work | Whoever got it working |
| `handoff/` | First-message brief for each agent, and work orders | Owner or Lead |

Add folders your business needs. The content case adds `posts/`, `metrics/` and `packs/`. See [`cases/content-hub/hub/`](../cases/content-hub/hub/).

## The card

Every entry is a small text block with a header, so every agent (and a dashboard) can read it. One file can hold many cards, split by `---`.

```yaml
id: 20261201-0930-scout-01     # date-time-writer-number
type: signal | request | decision | action | qa | error
owner: [role]
status: new | error            # later status goes in actions/, never edited here
created: 2026-12-01 09:30
sources: [url, url]
```

## Templates

- [`templates/handoff_brief.md`](templates/handoff_brief.md): first message to a new agent
- [`templates/error_log.md`](templates/error_log.md): the monthly error log
- [`templates/playbook.md`](templates/playbook.md): write down what works
