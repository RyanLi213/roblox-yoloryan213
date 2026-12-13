# To do

Active tasks only. Finished tasks move to `DONE.md`.

- [ ] Push `feature/agent-framework` and open its pull request. It can only
  merge once the "Lint, types and tests" check passes (next task)
- [ ] Add a GitHub Actions job named exactly "Lint, types and tests", so pull
  requests can merge. CI comes in stages (discussed 2026-12-13):
  1. Now: format, lint, types and `rojo build` (until there's Luau code, check
     the agent and skill files and `.mcp.json`)
  2. When there's code worth protecting (purchases, saving): Jest Roblox tests
     in a private test game, through Open Cloud
  3. When a game has players: merge publishes to DEV, a tag publishes to
     STABLE, Ryan approves PROD
- [ ] Pick the first game from the trend research
  (`docs/research/2026-12-13-roblox-trends.md`), with `/game-pitch`
- [ ] Set up the code tools with the first game: Rokit, Rojo, Wally, Selene,
  StyLua and Luau LSP, plus the `games/<name>/` and `shared/` folders
