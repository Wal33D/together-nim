**Filename:** 0143-level-select-state-layout.md

# B-08a · Level select state and act-grouped layout

**Area:** menu-ui
**Priority:** Medium

## Background

`GameState` in `src/game.nim` currently has: `menu, playing, paused, levelWin, credits, actTitle, settings`. There is no `levelSelect` state. The main menu has no "Level Select" button. The spec calls for a level select screen showing 5 act rows, each with 6 level cells.

`Acts` in `src/game.nim` defines 5 acts with `startLevel`/`endLevel` (1-based) and `themeColor`. `allLevels` in `src/systems/levels.nim` has 35 levels (0-based indices 0–34, though levels 31–34 are bonus). The main game uses levels 0–29 (30 levels across 5 acts of 6 levels each).

## What to do

### 1. Add `levelSelect` to `GameState`

In `src/game.nim`:

```nim
GameState* = enum
  menu, playing, paused, levelWin, credits, actTitle, settings, levelSelect

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0151-b-08a-level-select-state-and-act-grouped-layout

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change adding a new game state and rendering a structured 5×6 grid layout in immediate-mode UI; moderate boilerplate but straightforward logic with no save integration or complex navigation (those are in B-08b/c).

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0151/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0151/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/game.nim`**: Added `levelSelect` to `GameState` enum; added Escape handling in `handleKey` to return to menu.
- **`src/systems/ui.nim`**: Expanded menu from 4 to 5 buttons (added "Level Select" at index 2, shifted Settings/Credits). Added `renderLevelSelect` proc rendering a 5-act × 6-level grid with act-colored cells, level numbers, and completion indicators.
- **`src/systems/renderer.nim`**: Added `levelSelect` branch to `renderGame` (renders menu background).
- **`src/together.nim`**: Added `levelSelect` case to keyboard input handler (Escape returns to menu).
```

### Agent Stdout Tail
```text
ons (added \"Level Select\" at index 2, shifted Settings/Credits). Added `renderLevelSelect` proc rendering a 5-act × 6-level grid with act-colored cells, level numbers, and completion indicators.\n- **`src/systems/renderer.nim`**: Added `levelSelect` branch to `renderGame` (renders menu background).\n- **`src/together.nim`**: Added `levelSelect` case to keyboard input handler (Escape returns to menu).","stop_reason":"end_turn","session_id":"0b315335-0770-4a32-9fd2-7072da2c3eca","total_cost_usd":2.1985730000000006,"usage":{"input_tokens":66,"cache_creation_input_tokens":58566,"cache_read_input_tokens":2916911,"output_tokens":14950,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":58566,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":66,"outputTokens":14950,"cacheReadInputTokens":2916911,"cacheCreationInputTokens":58566,"webSearchRequests":0,"costUSD":2.1985730000000006,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"55096b38-efdd-4e5b-8e3c-aa5526f64e6c"}
```
