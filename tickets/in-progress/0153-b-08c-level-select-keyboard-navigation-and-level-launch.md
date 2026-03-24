**Filename:** 0145-level-select-navigation.md

# B-08c · Level select keyboard navigation and level launch

**Area:** menu-ui
**Priority:** Medium
**Depends:** 0144

## Background

Tickets 0143 and 0144 create the `levelSelect` state and cell rendering. This ticket adds keyboard/mouse navigation across the 5×6 grid and the ability to launch a selected level.

`levelSelectRow` and `levelSelectCol` vars from ticket 0143 track the cursor position. The fade transition infrastructure is in `src/game.nim` (`startTransition`, `transitionAlpha`). `game.loadLevel(idx)` (or equivalent) starts a level.

## What to do

### 1. Handle arrow key navigation in `renderLevelSelect` or the input section

In `src/systems/ui.nim` `renderLevelSelect`, check `window.buttonDown` / `window.buttonPressed` for arrow keys:

```nim
# Navigation — only respond to fresh key presses.
if window.buttonPressed[KeyUp]:
  levelSelectRow = (levelSelectRow - 1 + 5) mod 5
if window.buttonPressed[KeyDown]:
  levelSelectRow = (levelSelectRow + 1) mod 5
if window.buttonPressed[KeyLeft]:
  levelSelectCol = (levelSelectCol - 1 + 6) mod 6
if window.buttonPressed[KeyRight]:
  levelSelectCol = (levelSelectCol + 1) mod 6

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0153-b-08c-level-select-keyboard-navigation-and-level-launch

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Arrow key navigation is simple modular arithmetic on existing cursor vars, level launch uses existing transition infrastructure, and locked-level rejection is a minor visual flash — all confined to two files with clear patterns to follow.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0153/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0153/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/game.nim`**: Added `levelSelectRow` and `levelSelectCol` fields to `Game` object, plus a `launchSelectedLevel` proc that converts grid position to level index and starts the level (with act title if it's the first level of an act).
- **`src/together.nim`**: Extended the `levelSelect` case in `handleKeyboardInput` with arrow key + WASD navigation (mod 5 rows, mod 6 cols), Enter/Space to launch, and appropriate menu sounds.
- **`src/systems/ui.nim`**: Added a white 2px border highlight around the cell matching the current cursor position in `renderLevelSelect`.
```

### Agent Stdout Tail
```text
 to level index and starts the level (with act title if it's the first level of an act).\n- **`src/together.nim`**: Extended the `levelSelect` case in `handleKeyboardInput` with arrow key + WASD navigation (mod 5 rows, mod 6 cols), Enter/Space to launch, and appropriate menu sounds.\n- **`src/systems/ui.nim`**: Added a white 2px border highlight around the cell matching the current cursor position in `renderLevelSelect`.","stop_reason":"end_turn","session_id":"8c60b677-e7f7-4505-9fd2-3a22e4c7ddf6","total_cost_usd":0.91879575,"usage":{"input_tokens":34,"cache_creation_input_tokens":34225,"cache_read_input_tokens":1020089,"output_tokens":7787,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":34225,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":34,"outputTokens":7787,"cacheReadInputTokens":1020089,"cacheCreationInputTokens":34225,"webSearchRequests":0,"costUSD":0.91879575,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"f92064a5-4e2e-4a74-b9cc-30aba64224ff"}
```
