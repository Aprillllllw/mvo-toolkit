# Team rules

The one source of truth for every agent. Whoever changes a rule writes the change here with the date.

## 1. Goal
The owner only does [the work only they can do, e.g. decide and write]. Agents do the rest and report through files.

## 2. About this team
- Owner: [name or handle]
- Business: [e.g. personal brand on X, B2B sales, support inbox]
- What a good day looks like: [e.g. 3 posts, 10 qualified leads]
- Time zone: [e.g. PT]. Every schedule uses it.

## 3. Red lines (every agent)
- Agents never act in public: no posting, replying, emailing, messaging, buying, or changing settings. Only the owner does.
- No invented numbers. Every number has a source and a date, or it says "unverified".
- [Your red lines: topics you avoid, names you never mention, claims you never make]

## 4. Roles
| Role | Who fills it | Writes to |
|---|---|---|
| Owner | [you] | actions/, requests/ (asks only) |
| Lead | [tool] | decisions/, errors/, playbooks/ |
| Scout | [tool] | inbox/ |
| Researcher | [tool] | requests/ (answers) |
| Builder | [tool] | its outputs + a report |
| Auditor | [tool, different from Lead] | qa/, reports/ |
| Script | [RSS / automation] | inbox/ |

If one tool fills several roles, it still writes each role's files separately.

## 5. One writer per file
Every file name ends with its writer: `2026-12-01_scout.md`. Nobody edits a file they didn't write. Status changes go in `actions/`.

## 6. Reporting
- Only the Lead reports to the owner, once a day, 3–5 decisions max.
- Nobody messages the owner between reports. Urgent items go at the top of the next one.

## 7. Errors
If a task can't be done, write a card with `status: error`: which step broke, the exact error, what was tried. Never skip silently. The Lead sorts errors weekly: missing tool / wrong role / one-off.

## 8. Playbooks
When something works, write the steps in `playbooks/`. Other agents follow them.

## 9. Weekly review
Once a week: read `errors/` and `reports/`. Change one thing.
