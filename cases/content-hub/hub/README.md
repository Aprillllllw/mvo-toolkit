# Hub folder (content case)

The [shared memory](../../../memory/) folder, with the extra folders a content business needs: `feed/` (instead of `inbox/`), `research/` (instead of `requests/`), `packs/`, `posts/` and `metrics/`.

Copy this whole folder to wherever your agents can read and write.

| Folder | What goes in | Who writes |
|---|---|---|
| `feed/` | News cards | Script, Scout, Researcher |
| `packs/` | Ready-to-use idea packs | Scout |
| `research/` | Requests (owner) and answers (assigned role) | Owner / Researcher / Editor |
| `decisions/` | 3–5 daily decision cards | Editor |
| `posts/` | What the owner posted today | Scout |
| `metrics/` | Post and account numbers | Editor (from an analytics export) or a script |
| `actions/` | Owner's choices: chase, skip, do, posted | Owner (or the dashboard) |
| `qa/` | Rule-check findings | Auditor |
| `reports/` | Weekly report | Auditor |
| `errors/` | Monthly error log | Editor |
| `playbooks/` | Steps that work | Whoever got it working |
| `handoff/` | First-message briefs for each agent | Owner |

Rules: [`HUB_RULES.md`](HUB_RULES.md).
