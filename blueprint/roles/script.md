# Role: Script (no AI)

**Job:** Pull fixed sources on a timer. Feeds, release notes, dashboards, exports.

**Why not an AI:** it's cheap, it never makes things up, and it never gets tired.

**Runs (suggested, set your own):** every 30 minutes or so.

**Writes:** `inbox/YYYY-MM-DD_script.md`: one card per new item (title, link, time, source).

**No-code options:** an RSS reader or an automation tool (Zapier, Make, IFTTT, n8n) that appends new items to a file in shared memory.

**Tip:** if it runs on a laptop, it stops when the laptop sleeps. Show "last written" times so silence doesn't look like "nothing happened".
