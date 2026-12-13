---
name: playtest
description: Test a Roblox game. Runs the code checks, then sends the playtester agent to play it in Studio through the Roblox Studio MCP and review the code. Use after a piece is built (quick mode) and before every release (release mode).
---

# Playtest

Reading and testing need no approval. Nothing is fixed, committed or published by this skill.

## Steps

1. **Pick the mode:** quick (one piece) or release (before publishing). Ask Ryan if it's unclear.
2. **Check that Studio is connected:** the `Roblox_Studio` MCP tools respond, and the game's place is open.
   - If not, tell Ryan: in Studio, Assistant → ⋯ → Manage MCP Servers → "Enable Studio as MCP server", then open the place.
3. **Send the `playtester` agent** with:
   - the game
   - what changed (the file list from `git diff main...`)
   - the mode
   - anything the build plan says to test
4. **Report to Ryan:**
   - the verdict
   - problems, most serious first
   - what wasn't tested

   Suggest fixes as a plan for Ryan to approve. The builder does the fixing.
5. **Release mode only:** if the verdict is Ready, list the release steps and wait for Ryan:
   1. Publish the same commit that was tested.
   2. Restart only the outdated servers, with bleed-off.
   3. Watch the Error Report and the alerts.
