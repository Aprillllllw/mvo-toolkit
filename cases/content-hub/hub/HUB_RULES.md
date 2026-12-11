# Hub rules

The one source of truth for every agent. If anyone changes a rule, write it here with the date.

## 1. Goal
The owner only picks ideas and writes. Agents handle everything else and report through files.

## 2. About this hub
- Owner: [your handle]
- Platforms: [X, YouTube, ...]
- Topics: [AI tools, growth, ...]
- Daily target: [3 posts] (a guide, not a quota)
- Time zone: [e.g. PT]. All schedules use it.

## 3. Red lines (every agent)
- Agents never post, reply, like, follow or DM. Only the owner acts in public.
- No invented numbers. Every number has a source and a date, or it says "unverified".
- [your red lines: topics you avoid, names you never mention, claims you never make]

## 4. Roles
| Role | Who fills it | Writes to |
|---|---|---|
| Owner | [you] | actions/, research/ (requests) |
| Editor | [tool] | decisions/, errors/, playbooks/ |
| Scout | [tool] | feed/, packs/, posts/ |
| Researcher | [tool] | research/ (answers), feed/ |
| Builder | [tool] | its outputs + a report |
| Auditor | [tool] | qa/, reports/ |
| Script | [RSS / automation] | feed/ |

## 5. One writer per file
Every file name ends with its writer: `2026-12-01_scout.md`. Nobody edits a file they didn't write. Status changes go in `actions/`.

## 6. Card header
```yaml
id: YYYYMMDD-HHMM-writer-nn
type: news | idea pack | research request | decision card | error | qa
line: personal brand | side project
platform: X | YouTube | TikTok | IG | Web
direction: [topic]
owner: [role]
status: new | error
created: YYYY-MM-DD HH:MM
sources: [url, url]
```
Multiple cards in one file are split by `---`.

## 7. Errors
If a task can't be done, write a card with `status: error`: which step broke, the exact error, what was tried. Never skip silently. The Editor sorts errors weekly into: missing tool / wrong role / one-off.

## 8. Playbooks
When something works, write the steps in `playbooks/`. Other agents follow them.
