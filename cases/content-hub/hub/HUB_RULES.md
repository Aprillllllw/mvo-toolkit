# Hub rules

The one source of truth for every agent. If anyone changes a rule, write it here with the date.

**Setup:** copy this file into the root of your hub folder and fill in every [bracket] with the owner, one question at a time. The dashboard reads sections 2 and 3 to write AI angles for your topics and readers. Left blank, it uses neutral wording.

## 1. Goal
The owner only picks ideas and writes. Agents handle everything else and report through files.

## 2. About this hub
- Owner: [your handle]
- Platforms: [X, YouTube, ...]
- Topics: [AI tools, growth, ...]
- Readers: [who you write for, and what they want]
- Voice: [how you sound, e.g. plain, hands-on, no hype]
- Daily target: [3 posts] (a guide, not a quota)
- Time zone: the local time zone shared by the writing agents and dashboard device.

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
type: news | idea pack | research request | decision card | error | qa | comment to join | reply needed | hook | benchmark hook | post | action | angle | target list | metric
line: personal brand | side project
platform: X | YouTube | TikTok | IG | Web
direction: [topic]
owner: [role]
status: new | error | ready | fixed | In progress | Worth chasing
created: YYYY-MM-DD HH:MM
sources: [url, url]
```
Multiple cards in one file are split by `---`.

## 7. Errors
If a task can't be done, write a card with `status: error`: which step broke, the exact error, what was tried. Never skip silently. The Editor sorts errors weekly into: missing tool / wrong role / one-off.

## 8. Playbooks
When something works, write the steps in `playbooks/`. Other agents follow them.

## 9. Folders the dashboard reads

All paths below are relative to the folder selected with **Folder** in the app, default `~/Content Hub`. The repository's `hub/` directory is a starter for that folder. The app never needs a separate vault or private account path. Writers use lowercase role IDs: `script`, `scout`, `researcher`, `editor`, `auditor`, `you`.

Cards use the header in section 6. Use plain scalar values, one `key: value` per line, and an inline comma-separated `sources: [https://example.com/source]`. Put `---` before and after each header, including when appending multiple cards to one file. This is a small card parser, not a general YAML parser. `created` is the local time on the machine writing the card, in `YYYY-MM-DD HH:MM` format with no time zone suffix. The dashboard calculates dates and the last 24 hours in the local time zone of the device opening it. Writing agents and the dashboard must use the same time zone. Legacy ` PT` suffixes are ignored. Names normally use `YYYY-MM-DD_role.md`; date prefixes matter for the dashboard's time windows.

| Folder or file | Writer | Type and fields | Dashboard behavior |
|---|---|---|---|
| `feed/` | Script, Scout, Researcher | `news` or `error`; `status: new`, `Worth chasing`, or `error`; body title and facts, optional `Avoid:` | Reads today and yesterday, then shows the last 24 hours. A note beginning `Worth chasing: CARD-ID` attaches to that news card. |
| `packs/` | Scout | `idea pack`; common header, topic and suggested post in body | Reads today's files. |
| `decisions/` | Editor | `decision card`; optional numeric `score`; facts, suggested angles and boundaries in body | Reads today and yesterday; unfinished decisions remain visible within that window. |
| `research/` | You requests; Researcher, Scout or Editor answers | `research request`; `owner` may be empty for auto-assign; `status: new`, `In progress`, or `ready` | Request `YYYY-MM-DD_topic-slug_you.md`, answer `YYYY-MM-DD_topic-slug_researcher.md` (or `_scout.md`, `_editor.md`). Slugs are lowercase, replace spaces with `-`, keep only `[a-z0-9-]`, and contain at most 40 characters. Empty slugs use `research`. Collision suffixes stay within that limit. Matching date and topic group deliveries with requests. Lists strip both `YYYYMMDD_` and `YYYY-MM-DD_` prefixes. |
| `posts/` | Scout | `post`; `date: YYYY-MM-DD`, `link`, optional `format` | Reads today's files and counts posts. Supported formats: `One-pager`, `Question`, `Opinion`, `News take`, `Long post`, `Video`, `Quote post`. |
| `actions/` | You, via dashboard | `action`; `target` card ID, `action`, `by: you`, `created`; optional `link`, `format`, `file`, `owner` | Appends to `YYYY-MM-DD_you.md`. Values: `Chase`, `Skip`, `Do it`, `Pass`, `Posted`, `Replied`, `Commented`, `Research`, `Seen`, `Add to list`, `Remove from list`. List actions target `target:@handle`. |
| `comments/` | Scout | `comment to join` or `reply needed`; `author`, `followers`, `postedAt`, `link`, `repliesAtScan`; optional `account`, `ratio`, `source` | Body uses `Post summary:`, `Angle:`, `Avoid:`. Join cards use target-list eligibility. Overview shows only posts from the last 24 hours and defaults to one visible card. Reply cards remain until an action handles them. |
| `hooks/` | Scout | `hook` or `benchmark hook`; `views`, `followers`, optional `ratio`, `link`, `account`, `format`, `pattern`, `hookTier` | Date-prefixed files from the last 7 days. Reach must be at least 20× followers; `hook` also needs 10,000 views. `hookTier`: `Hook candidate`, `Breakout post`, `Untiered`. Body fields: `Hook:`, `Pattern:`, `Why it worked:`, `Template for me:`. |
| `hooks/hook_library.md` | Editor | Plain Markdown; optional `## Pattern ranking` section | Optional pattern reference supplied to live angle generation. |
| `angles/` | You, via dashboard | `angle`; `target`, common header; numbered body entries with `Angle:`, `Hook:`, `Why:` | Appends live generated angles to `YYYY-MM-DD_you.md`. Latest matching target is used. Sample angles stay in memory only. Live generation failures never write fallback angles. |
| `targets/big_followers_editor.md` | Editor | `target list`; `myFollowers`, optional `threshold`; body rows `- @example Followers 12000` | Threshold is always `myFollowers × 3`. Without a positive follower snapshot, only listed accounts qualify. Example: `myFollowers: 1500, threshold: 4500`. The stored threshold does not override the calculation. |
| `targets/manual_list_editor.md` | Editor | `target list`; body sections `## Add` and `## Remove`, with `- @example` rows | Combined with append-only list actions. |
| `targets/new_followers_YYYY-MM-DD_editor.md` | Editor | `target list`; `bigNew`, `created`, body follower rows as above | Latest dated file produces a notice, dismissed with `Seen`. |
| `targets/benchmarks.md` | Editor | Plain Markdown containing benchmark handles such as `@example` | Adds benchmark accounts to the join-comment target list. |
| `metrics/YYYY-MM-DD_scout.md` | Scout | `metric`; numeric `followers`, `date` or `created`, `platform: X` | Daily follower snapshots for growth and reach multiples. |
| `metrics/x_analytics_editor.json` | Editor or export script | JSON schema below | Day and post metrics, charts and open rates. |
| `ledgers/ledger-weekly*.md`, `ledgers/ledger-8day*.md` | Researcher | Legacy plain Markdown exports | Optional compatibility inputs, relative to this same hub root. Current charts use metrics JSON and follower snapshots. |
| `qa/` | Auditor | `qa`; `status: new` or `fixed` | Reads today and yesterday; fixed cards do not count as open issues. |
| `fetch.log` | Script | Plain text, final line prefixed `YYYY-MM-DD HH:MM` | Latest fetch status and source freshness. |

`errors/`, `reports/`, and `playbooks/` are agent output folders retained by the starter. The dashboard does not currently read them directly; show a failure in `feed/` with `type: error` and `status: error` if it needs to appear on screen. `handoff/` is an optional coordination folder.

Supported hook patterns: `Numerical contrast`, `Sharing a failure`, `Counterintuitive`, `Question`, `List`, `Before and after`, `Story opening`, `Declaration`; other text is grouped as `Other`.

A comment card example:

```markdown
---
id: 20261211-1200-scout-01
type: comment to join
line: personal brand
platform: X
owner: scout
status: new
created: 2026-12-11 12:00
sources: [https://x.com/example/status/1]
author: example
followers: 12000
postedAt: 2026-12-11 11:55
link: https://x.com/example/status/1
repliesAtScan: 3
---
# A workflow discussion
Post summary: A creator compares two editing workflows.
Angle: Ask which step saves effort.
Avoid: Do not invent results.
```

The metrics JSON is one object. `days` is an object keyed by `YYYY-MM-DD`; `posts` is an array. Counts are numbers, not formatted strings. Omit unavailable values or use `null`; use zero only for a measured zero. Dates and timestamps must describe when the measurement or post occurred. Optional `source`, `fetched_at` and `note` record provenance.

```json
{
  "source": "Your X analytics export",
  "fetched_at": "2026-12-11T20:00:00Z",
  "note": "Measured snapshot",
  "days": {
    "2026-12-11": {
      "posts": 2, "replies": 4,
      "postImpressions": 1800, "postFollows": 12, "postProfileVisits": 90,
      "replyImpressions": 600, "replyFollows": 3, "replyProfileVisits": 25
    }
  },
  "posts": [{
    "id": "example-1", "link": "https://x.com/example/status/1",
    "postedAt": "2026-12-11T18:00:00Z", "date": "2026-12-11",
    "firstLine": "An example opening", "media": "text",
    "impressions": 1800, "likes": 30, "replies": 4, "reposts": 2,
    "bookmarks": 20, "shares": 2, "follows": 6, "profileVisits": 45,
    "detailExpands": 36
  }]
}
```

`detailExpands` is optional and enables hook open rates. `media` is a descriptive string, for example `text`, `image` or `video`. See [X metrics](../x_metrics.md) for windows, attribution, thresholds and missing-data behavior. The JSON contains measured analytics only; the app does not fetch X data.

On 2026-12-11 the public app adopted this English format. Browser mode generates fictional cards and metrics using the same schema in memory; refresh resets them. Installed apps use the selected folder only after full-access is granted and the owner confirms **Create**. Setup creates missing subfolders, an empty `targets/benchmarks.md` with one explanatory line, and one uniquely named welcome card, preserving existing files.
