---
name: trend-research
description: Run a round of Roblox trend research. Sends several trend-scout agents out in parallel, one per angle, then merges their reports into one short, dated doc in docs/research/. Use when Ryan asks what's trending, what game to make next, or to refresh the research.
---

# Trend research

Roblox trends turn over fast, so research older than about 2 weeks is stale. Asking for this skill counts as Ryan's OK to write the report file. Nothing else gets changed.

## Steps

1. **Check the last report.** Open the newest file in `docs/research/` and note its date and its top openings, so the scouts can say what changed.
2. **Confirm the angles** if the request is unclear (for example, one genre only, or a quick check instead of a full round). The default angles are:
   - top and breakout games now (players, when they broke out, core loops)
   - rising genres and memes (YouTube, TikTok, Roblox charts)
   - money: what top games sell now, and Roblox's rules on selling to young players
   - discovery: what Roblox's charts and recommendations reward now
3. **Send the scouts in parallel:** one `trend-scout` agent per angle, all in one message. Give each one today's date, its angle, and the last report's key points to compare against.
4. **Merge** their reports into `docs/research/YYYY-MM-DD-roblox-trends.md` using the template below, at most about 2 pages. Keep every number with its source and date. Where scouts disagree, say so.
5. **Tell Ryan** the top 3 openings in a few lines in chat, with a link to the file. Suggest follow-ups, but add them to `TODO.md` only if Ryan agrees.

## Report template

```markdown
# Roblox trends: YYYY-MM-DD

## In short
Three to five lines: what's hot, what's rising, what to build next.

## What's hot now
Table: game, genre, players now and peak, broke out, core loop.

## Patterns worth copying
Mechanics and loops (never names or assets).

## Openings for a small team
Rising and not yet crowded, with how fast each is moving.

## Money
What sells, price points, and the rules for young players.

## Getting found
What Roblox's discovery rewards, and the launch checklist.

## Changed since the last report

## Sources
URL and date for each.
```
