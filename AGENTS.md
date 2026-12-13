# Roblox games: notes for AI assistants

**`docs/` is local only** (research and game plans). The GitHub repo is public: never put secrets, research or game ideas into a committed file.

## How to work with Ryan

These rules apply to every chat in this folder.

1. **Plan first.** Before creating, changing or deleting anything (files, commits, settings, publishing to Roblox, spending Robux or money), show Ryan a concise plan of what will be done and where. Then stop.
   - Exception: `TODO.md` and `DONE.md` may be updated without asking.
   - `AGENTS.md` itself: always show Ryan the exact change and get an OK first.
2. **Build only after Ryan approves.** Approval covers that plan only, not the next piece of work. Reading files, researching and answering questions need no approval.
3. **Always ask when unsure.** Ask before acting whenever a request could mean more than one thing, or anything in Ryan's message is unclear (a typo, a short reply, or an answer that could fit more than one question).
   - Messages are short and typed quickly, so check, for example, whether something should be done now or only written down as a to-do.
   - Ask short questions with concrete options.
   - For a feature: before building, say what it will and won't include, and ask about every unclear part. If a new question comes up mid-build, stop and ask.
4. **Keep explanations plain and concise.** Ryan is learning professional practice along the way. For every action (commands, checks, file changes), say in a line what it does and why.
5. **Show what players will see.** For any screen or popup, list every state (loading, empty, success, each error, confirmations) with the exact wording, in a table, before building it.
6. **Commits.** Leave finished work uncommitted so it shows in VS Code's Source Control. Split it into small sections, and for each one, list its files and explain what each is for and what changed.
   - When Ryan says "make the commits", make small commits in Ryan's style, covering only the changes shown at that moment:
     - lowercase, past tense, one line, no body
     - no AI attribution
     - for example "added coin shop"
   - Work goes on a branch, never straight on `main`.
   - **Ryan always pushes and opens the pull requests. Never push.** Pull request text is casual, in Ryan's voice, with proper grammar and capitals.
7. **Installs and downloads** that take more than about a minute: give Ryan the command to run.
8. **Before saying something is done,** run the checks that exist (see "Checks") and say plainly what passed and what failed.

## To-do check

`TODO.md` holds active tasks only. `DONE.md` is the dated log of finished tasks, newest first. Both are on GitHub (public), so keep secrets, research and game ideas out of them.

- At the start of every chat, and before acting on any request, scan the repo for changes Ryan made by hand (`git status`, `git log`, and the changed files). Never assume the repo is as the assistant left it.
- At the start of every chat, and each time a piece of work is finished, compare `TODO.md` against the real state of the repo.
- Move every finished item from `TODO.md` to the top of `DONE.md`, with the date it was finished.
- If it isn't clear whether an item is finished (for example a decision rather than a file), ask Ryan instead of moving it.
- New tasks Ryan mentions go into `TODO.md`. Don't add tasks Ryan didn't ask for; suggest them and let Ryan decide.

## What this repo is

The base for finding Roblox trends and building games on them, fast, with a team of AI agents. Players are mostly kids and teens who jump to a new game as soon as a new trend appears, so:

- **Research decides what to build.** Refresh it often: trend research older than about 2 weeks is stale.
- **Speed decides whether it works.** Aim for about 10 days from spotting a trend to launch, then update weekly.
- **Each game reuses `shared/` code** (saving, shop, purchases, analytics, invites), so the next one starts faster.
- **The goal:** games that attract players and make money, built the way professional Roblox studios work, with tools worth putting on a resume.

## Where things are

- **GitHub:** https://github.com/RyanLi213/roblox-yoloryan213 (public), branch `main`. Feature work goes on its own branch (for example `feature/coin-shop`) and into `main` through a pull request.
- `games/<name>/`: one folder per game, each its own Rojo project. Created with the first game.
- `shared/`: code shared across games, pulled into each game's project file with `$path`. Created with the first game.
- `docs/research/`: dated trend reports (`YYYY-MM-DD-topic.md`). Latest: `2026-12-13-roblox-trends.md`. Local only.
- `docs/games/<name>/pitch.md`: each game's 1-page plan. Local only.
- `.claude/agents/`: the agent team. `.claude/skills/`: repeatable workflows. Both on GitHub.
- `.mcp.json`: connects Claude Code to Roblox Studio. On GitHub; it holds no secrets.

## The agent team

The main chat is the director. It talks to Ryan, makes the plans, hands work to agents and checks what comes back. Agents start with no memory of the chat, so give each one everything it needs in its prompt: the game, the files and the approved plan.

| Agent | Job | Writes to |
| --- | --- | --- |
| `trend-scout` | Researches one angle of what's trending. Several run in parallel | Nothing (reports back) |
| `game-designer` | Turns a trend into a 1-page pitch | `docs/games/<name>/pitch.md` |
| `luau-builder` | Builds one approved piece of a game | `games/<name>/`, `shared/` |
| `playtester` | Tests in Studio through MCP and reviews the code. Reports, never fixes | Nothing (reports back) |

The usual order:

1. `/trend-research`: scouts in parallel, merged into one dated report.
2. `/game-pitch`: designers in parallel, one pitch per idea. Ryan picks one.
3. A build plan for each piece, including the table of screen states. Ryan approves it, then `luau-builder` builds it.
4. `/playtest`: a quick check after each piece, and the full release check before publishing.
5. Ryan publishes, or approves the publish.

Run agents in parallel when their work doesn't overlap: several scouts, or builders on separate systems in separate git worktrees.

## Roblox Studio MCP

- **What it is:** Studio's built-in MCP server (since March 2026), connected through `.mcp.json` as `Roblox_Studio`.
- **Turning it on:** in Studio, Assistant → ⋯ → Manage MCP Servers → "Enable Studio as MCP server". Claude Code asks once to allow it.
- **What it can do:**
  - read, edit and search scripts
  - run Luau (`execute_luau`) and search or inspect the game tree
  - start and stop play tests, read console output, take screenshots, simulate input
  - generate meshes and materials, insert assets
  - open and save places, and call Open Cloud
- **Limits:**
  - one place per Studio window
  - `save_place` never publishes
  - Roblox's playtest agent can report "Pass" when the game failed, so always read the console yourself
- **Needs Ryan's OK:** publishing, inserting Toolbox assets, and any Open Cloud call that writes. Keep Studio's Open Cloud access on Safe or Balanced.

## Rules for every game

These come from `docs/research/2026-12-13-roblox-trends.md`. Check them again whenever the research is refreshed.

**Design**
- **Fun within 60 seconds:** Roblox counts players who leave in the first minute against the game.
- **A reason to come back tomorrow, and co-op with friends:** after the first click, Roblox's ranking weighs play days most, and co-op counts too.
- **Clear, honest presentation:** a short, clear title, 3 to 5 custom thumbnails, and a gameplay video.
- **Copy mechanics only.** Never copy names, thumbnails, art, UI, code or characters. Look-alike games get demoted and taken down by DMCA notices.
- **No feeds that reward watching videos.** They're banned from Kids and Select.

**Money**
- **What to sell:** developer products (consumables), passes (permanent perks), private servers, a time-limited starter pack, and a season pass once the game lasts.
- **Pricing:** use Managed Pricing, not hard-coded prices. Turn on free trials for passes, and check `GetPassOwnershipAsync().Owned` before granting anything permanent.
- **No pressure tactics:** no fake scarcity, honest titles, no "free Robux", and no gambling or Robux prizes.
- **Paid random items** (including keys, spins and luck boosts):
  - Show the odds as percentages adding up to 100%, before purchase.
  - No outcome may be empty.
  - Check `PolicyService` (`ArePaidRandomItemsRestricted`, `IsPaidItemTradingAllowed`), and give restricted players a direct-buy path.
- **Rewarded video ads** are for players 13+ only.

**Kids and safety**
- **Reaching players under 16** (Kids 5 to 8, Select 9 to 15) needs all of these:
  - a Minimal or Mild rating (Moderate is allowed for Select)
  - Ryan's account ID-verified, with 2-step verification
  - Plus/Premium held for 2+ months, or a refundable 1,000-Robux fee per game
  - 100 engaged plays from age-checked players within 60 days
- **Content questionnaire:** fill it in, and redo it whenever the content changes.
- **Player text:** filter everything players write through `TextService` on the server, and show nothing if filtering fails. All chat goes through `TextChatService`. No links to outside sites.

## Tech stack (planned; set up with the first game)

- **Language:** Luau, with `--!strict` everywhere.
- **Code tools:**
  - Rokit for tool versions.
  - Rojo 7.7, partially managed: code in git, maps and art in Studio.
  - Wally for packages, StyLua to format, Selene to lint, and luau-lsp for types in VS Code.
  - Lune for scripts.
  - Jest Roblox for tests, run through Open Cloud Luau Execution.
- **Libraries (proposed):**
  - ProfileStore for player data, Trove for cleanup.
  - Blink or Zap for networking.
  - React-lua or Vide, with Charm, for UI and state.
  - jecs only for games with hundreds of entities.
  - Not these, because they're archived or unmaintained: Knit, Matter, DataStore2, TestEZ, ByteNet, Mantle.
- **Roblox services:** Configs (feature flags and experiments), analytics events, the Error Report with alerts, and Ads Manager.
- **Environments:**
  - Separate DEV, STABLE and PROD games (universes), because data stores belong to one game.
  - Publish from CI with a user-owned Open Cloud key kept in GitHub secrets.
  - Only Ryan releases to PROD.
- **CI (GitHub Actions):** every pull request runs StyLua, Selene, luau-lsp, `rojo build` and the tests.
- **AI:** Claude Code with the agents, skills and Studio MCP above.

## Checks

None yet. With the code tools, the checks will be `stylua --check`, `selene`, `luau-lsp analyze`, `rojo build` and the Jest Roblox tests. Their recipe becomes a skill once they exist.

## Decisions still open

Nothing below is decided. Don't assume an answer; ask Ryan.

- **Which game is first:** run `/game-pitch` after reading the research.
- **Networking library** (Blink or Zap) **and UI library** (React-lua or Vide): decide with the first game.
- **How to reach players under 16:** Plus/Premium (a 2-month wait) or the 1,000-Robux fee per game.
- **The ad budget** for launches.

## Conventions

- Don't add a `Co-Authored-By` line, or any AI attribution, to commits or pull requests.
- Never commit secrets. Open Cloud API keys go in `.env` (gitignored) and in GitHub secrets.
- Keep Ryan's name, email, school and project names out of web searches and requests to outside services.
