# X metrics: what the dashboard shows, and how each number is made

X analytics gives you raw counts: views, likes, saves, follows. Most of the numbers on my dashboard aren't on X at all. They come from putting two of those counts side by side. This page lists every one, so you (or your agent) can rebuild them from your own data.

All examples below use made-up numbers.

## The raw data you need

The dashboard reads three tables.

**Table 1: Daily table (one row per day).** Keep posts and replies apart.

| Field | Where it comes from |
|---|---|
| Views from posts, views from replies | X analytics |
| Follows from posts, follows from replies | X analytics |
| Profile visits from posts, from replies | X analytics |

**Table 2: Post table (one row per original post).**

| Field | Where it comes from |
|---|---|
| Date, link, first line | Your post |
| Views, likes, replies, reposts, saves (bookmarks), shares | X analytics, post list |
| Follows, profile visits | X analytics, post detail |
| Detail expands (times people opened the post's details) | X analytics, post detail |

**Table 3: Follower snapshots (one number per day).** Your total followers, written down at the same time each day.

## Where the numbers come from (read this before you build)

Your numbers live in two places, and most agents can only reach one of them.

**Public numbers.** Views, likes, replies, reposts, saves and your follower count are shown on X to anyone. Grok can usually read them, and so can most agents that search X.

**Account-only numbers.** Follows from a post, profile visits and detail expands only exist inside your own X analytics, behind your login. Grok can't see them.

What that means for the dashboard:

| Works with public numbers only | Needs account-only numbers |
|---|---|
| Total followers, 7-day views, median views | Follows per 10K views |
| Saves, save rate, save-to-like ratio | Profile to follow rate |
| 20x breakout rate, post quadrants (without dot size) | Growth attribution matrix (the black bars) |
| | Hook open rate |

So if your team runs on Grok alone, you'll get the reach and quality half of the dashboard. The conversion half (the part that showed me which days actually brought followers) needs data from your signed-in analytics.

How I handle it: my own analytics feed these fields into the tables. I've left that part out of this kit, because it depends on your login and on X pages that change without notice. It's worth setting up in a way that fits your own account and X's rules. Places to start: the export options in your X analytics, or X's official API (check which of these fields it actually gives you for your own posts).

Whichever route you pick, keep the three tables above. Then every metric on this page works the same way it does for me.

Which table feeds what: 7-day views, follows per 10K views and profile to follow rate use the daily table (posts and replies together). Median views, saves and save-to-like use the post table. Total followers and the 20x breakout rate need the snapshots.

## Top row: 8 numbers (last 7 days unless noted)

| Metric | How it's made | What it tells you |
|---|---|---|
| **Total followers** | Latest daily snapshot, plus the change over the past 7 days | Are you growing at all |
| **7-day views** | Sum of post views + reply views. Also shows the original share: post views ÷ all views | How much reach you got, and how much came from your own posts vs replies |
| **Median views per post** | The middle value of your original posts' views. Also shows your best post | What a normal post does. The median ignores one viral post, so it's honest |
| **7-day saves** | Sum of saves on original posts. Also shows save rate: saves ÷ post views | Whether people want to keep what you wrote |
| **Follows per 10K views** | Follows ÷ views × 10,000, replies included. Compared with the previous full calendar month (shown only if every day of it has data) | **The main one.** Views you can't turn into followers don't build an account |
| **Save-to-like ratio** | Saves ÷ likes. The line to beat is 1.0 | Above 1.0 means people find it useful, not just nice |
| **20× breakout rate** | Share of posts from the past 14 days whose views reached 20 times your follower count on the day you posted | How often you reach far beyond your own followers. Shows blank if any post in the window lacks views. If there's no snapshot from before a post, the latest one is used |
| **Profile to follow rate** | Follows ÷ profile visits | Whether your profile (bio, pinned post, recent posts) closes the deal |

## Chart 1: growth attribution matrix (past 16 days)

One column per day. Gray shows the day's views. Black shows the follows those posts brought in. Both use a square-root scale, so quiet days still show up.

Two days get marked:
- **Peak conversion day:** the day with the most follows per 10K views. To count, a day needs at least 100 views and at least a quarter of your median daily views. Otherwise one tiny day with 2 follows would win.
- **Warning day:** your biggest-views day, if its follows per 10K views fell below half the 16-day median of daily follows per 10K views. That's the "huge reach, almost no followers" day.

Why it matters: in a made-up example, Day A gets 50,000 views and 8 follows. Day B gets 12,000 views and 90 follows. X shows you Day A as your best day. This chart shows you Day B is the one to copy.

## Chart 2: post quality quadrants (past 14 days)

Each dot is one post.
- Across: reach multiple = views ÷ your followers on the day you posted (log scale). The line is at 20×.
- Up: save-to-like ratio. The line is at 1.0.
- Dot size: follows from that post.

| Quadrant | Means | Do this |
|---|---|---|
| Far reach + high saves | Spread and useful | Make more like it |
| Low reach + high saves | Useful, didn't spread | Rewrite the hook, post again |
| Far reach + low saves | Spread, but shallow | Fine for reach. Don't expect followers |
| Low reach + low saves | Neither | Drop the format |

## Hook open rate

Detail expands ÷ views, for posts with at least 500 views. A post at 1.5 times the median open rate of all qualifying posts or higher is marked as a hook that worked. Use this to build your own hook library from your own data, not someone else's.

## Things to keep honest

- **Per-post follows are only what X counts.** People who see a post, visit later and then follow aren't in it. Your real follower change is often larger. Show both, and don't add them together.
- **Day totals are not post totals.** A day's numbers include every post and reply from that day. Say "that day", not "that post".
- **Snapshot dates matter.** Views keep growing for days. Write down when you read a number.
- **Few posts, weak medians.** With fewer than about 10 posts in a window, treat every median as a hint, not a result.
