**Filename:** 0146-win-screen-layout.md

# B-10a · Win screen layout and character celebration

**Area:** menu-ui
**Priority:** High

## Background

`GameState` in `src/game.nim` has no `won` state. The existing `levelWin` state is the per-level modal ("Everyone made it through."). The spec calls for a separate `won` end-game celebration screen that appears after completing level 30 (the final level). It shows all 6 characters in a cozy group with glows, the "Together" title with all 6 character-color glows active, a stats summary, and a "Thank you for playing" message.

`game.currentLevel` is 0-based; level 30 is index 29. `game.nextLevel()` is called from the level-win modal. Stats would come from fields on `Game` — check what's tracked (deaths, time, levels completed).

## What to do

### 1. Add `won` to `GameState`

```nim
GameState* = enum
  menu, playing, paused, levelWin, credits, actTitle, settings, levelSelect, won

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0154-b-10a-win-screen-layout-and-character-celebration

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Adds a new game state enum, transition trigger from final level, and a multi-element win screen renderer across 3 files, but leverages existing tween/transition/rendering infrastructure heavily — moderate composition work with low integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0154/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0154/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's a summary of the changes across 4 files:

- **`src/game.nim`**: Added `won` to `GameState` enum, `wonTimer` field to `Game`, `FinalLevel` constant (index 29), `enterWon` proc, modified `nextLevel` to trigger `won` after level 30, added `handleKey` and `update` cases for `won` state.
- **`src/systems/ui.nim`**: Added `renderWonScreen` proc with 6-character cozy group (animated bouncing + color glows), "TOGETHER" title with all 6 character-color glow halos, stats summary (levels/stars/time), fade-in "Thank you for playing", and Continue button. Added `won` case to the main render dispatch.
- **`src/systems/renderer.nim`**: Added `won` case to the exhaustive `renderGame` case statement.
- **`src/systems/gamepad.nim`**: Added `won` case so gamepad A button advances to credits.
```

### Agent Stdout Tail
```text
cing + color glows), \"TOGETHER\" title with all 6 character-color glow halos, stats summary (levels/stars/time), fade-in \"Thank you for playing\", and Continue button. Added `won` case to the main render dispatch.\n- **`src/systems/renderer.nim`**: Added `won` case to the exhaustive `renderGame` case statement.\n- **`src/systems/gamepad.nim`**: Added `won` case so gamepad A button advances to credits.","stop_reason":"end_turn","session_id":"95e191a9-e727-475a-a399-44bf4d9679fe","total_cost_usd":2.2590294999999996,"usage":{"input_tokens":67,"cache_creation_input_tokens":63574,"cache_read_input_tokens":2940164,"output_tokens":15651,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":63574,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":67,"outputTokens":15651,"cacheReadInputTokens":2940164,"cacheCreationInputTokens":63574,"webSearchRequests":0,"costUSD":2.2590294999999996,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"537e3343-b5ff-450f-a279-feb3a3fcd55f"}
```
