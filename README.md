# roblox-yoloryan213

The base for researching Roblox trends and building games on them, fast, with a team of AI agents in Claude Code.

Roblox players jump to a new game whenever a new trend takes off. So this repo is set up to do two things over and over:

1. **Find trends.** Research agents check what's hot right now and write a short, dated report: player counts, rising genres, what top games sell, and what Roblox's discovery rewards.
2. **Build games on them.** A designer agent turns a trend into a 1-page game plan. A builder agent writes the code, and a playtester agent tests it in Roblox Studio and reviews it, following the practices professional Roblox studios use.

## The agent team

| Agent | What it does |
| --- | --- |
| `trend-scout` | Researches one angle of what's trending. Several run in parallel |
| `game-designer` | Turns a trend into a 1-page game plan |
| `luau-builder` | Builds one approved piece of a game in Luau |
| `playtester` | Tests in Studio and reviews the code for cheats, data loss, lag and Roblox's rules |

The main Claude Code chat directs them. They live in [.claude/agents](.claude/agents).

## Skills

| Skill | What it does |
| --- | --- |
| `/trend-research` | Sends trend scouts out in parallel and merges what they find into one report |
| `/game-pitch` | Turns the research into game plans to compare and pick from |
| `/playtest` | Runs the checks, then plays and reviews the game in Studio |

They live in [.claude/skills](.claude/skills).

## Connecting Roblox Studio

Claude Code talks to Roblox Studio through Studio's built-in MCP server. The connection is set up in [.mcp.json](.mcp.json), for Windows.

1. In Roblox Studio, open the Assistant, then click **⋯ → Manage MCP Servers → Enable Studio as MCP server**.
2. Open this folder in Claude Code, and allow `Roblox_Studio` when it asks.

## Layout

```
games/<name>/   one folder per game, each a Rojo project   (added with the first game)
shared/         code reused across games                   (added with the first game)
.claude/        agents and skills
.mcp.json       the Roblox Studio connection
```

Research reports, game plans and working notes stay on my computer, so they aren't in this repo.

## Tech

Luau, Rojo, Rokit, Wally, StyLua, Selene, luau-lsp and Jest Roblox (set up with the first game), plus Claude Code with subagents, skills and MCP.
