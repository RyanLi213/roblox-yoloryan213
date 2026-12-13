---
name: game-pitch
description: Turn the latest trend research into 1-page game pitches with game-designer agents running in parallel, then compare them so Ryan can pick the next game. Use when Ryan asks for game ideas, what to build next, or to plan a new game.
---

# Game pitch

Asking for this skill counts as Ryan's OK to write the pitch files in `docs/games/`. Nothing else gets changed.

## Steps

1. **Read the research.** Open the newest report in `docs/research/`. If it's older than about 2 weeks, tell Ryan and offer `/trend-research` first.
2. **Ask about anything unclear** before starting: how many pitches (3 by default), which trends to use, and any limits (for example, "simple to build" or "no combat").
3. **Send the designers in parallel:** one `game-designer` agent per idea, all in one message. Give each one its trend, the research file's path and Ryan's limits.
4. **Compare** the pitches in chat, in one table: name, trend, hook, build time, how it makes money, main risk. Recommend one and say why in two lines.
5. **Ryan picks.** Don't start building. The first build plan is a separate step that needs Ryan's OK.
