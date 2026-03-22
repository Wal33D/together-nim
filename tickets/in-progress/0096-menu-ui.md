---
id: "0096"
filename: "0096-menu-4-button-restructure.md"
title: "Replace single menu button with 4-button vertical menu + Continue save-awareness"
area: menu-ui
---

**Area:** menu-ui

## Goal

Replace the single "Begin Journey" button with a proper 4-button vertical menu: **New Game**, **Continue**, **Settings**, **Credits**. Add save-awareness so Continue is dimmed when no progress exists. Add a compact level progress row near Continue when save data is present.

## What exists

`src/systems/ui.nim` has `menuButtonScale` driving one button ("Begin Journey"). Settings is rendered as a small link at bottom-right. `triggerMenuEntrance()` fires one button tween at `buttonDelay`. `UiRenderer` has no `menuCursor` field.

## What to change

### `src/systems/ui.nim`

1. Add module-level state:
   ```nim
   var
     menuCursor: int = 0          # 0=New Game, 1=Continue, 2=Settings, 3=Credits
     menuBtnAlphas: array[4, float]
     hasSaveProgress: bool = false

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0096-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Primarily single-file UI change (ui.nim) replacing one button with a 4-button menu, adding cursor navigation state, and reading save data for Continue dimming — moderate logic complexity with existing tween infrastructure, but integration risk with immediate-mode rendering and animation timing may require minor iteration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0096-menu-ui/.scriptorium/logs/0096/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0096-menu-ui/.scriptorium/logs/0096/attempt-01.last_message.txt\n
### Agent Last Message
```text
nim`** — Added `hasSaveProgress()` and `savedContinueLevel()` procs to check for existing save data and compute the resume level.

**`src/game.nim`** — Added `continueGame()` proc that resumes from the furthest completed level. Removed the direct `startGame()` call from `handleKey` in menu state (now routed through UI's `activateFocusedAction`).

**`src/systems/ui.nim`** — Core changes:
- Added module-level state: `menuCursor`, `menuBtnAlphas[4]`, `menuHasSave`
- `triggerMenuEntrance()` now animates 4 buttons with staggered fade-in and checks save progress
- Added `cycleMenuCursor()` for Up/Down navigation
- Updated `activateFocusedAction()` to dispatch based on `menuCursor` (New Game / Continue / Settings / Credits)
- Replaced the single "Begin Journey" button with a 4-button vertical column below the hero panel, with dimming for Continue when no save exists and a progress indicator when save data is present
- Removed the old Settings link at bottom-right (now a proper menu button)

**`src/together.nim`** — Added Up/Down and W/S key bindings for `cycleMenuCursor`.

**`tests/test_game.nim`** — Updated 3 tests to use `startGame()` directly instead of `handleKey(KeyEnter)`.
```

### Agent Stdout Tail
```text
m`** — Added Up/Down and W/S key bindings for `cycleMenuCursor`.\n\n**`tests/test_game.nim`** — Updated 3 tests to use `startGame()` directly instead of `handleKey(KeyEnter)`.","stop_reason":"end_turn","session_id":"370347f0-377c-49e6-9202-c655825d989a","total_cost_usd":3.0458171500000004,"usage":{"input_tokens":73,"cache_creation_input_tokens":78051,"cache_read_input_tokens":3799570,"output_tokens":24263,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":78051,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":73,"outputTokens":24263,"cacheReadInputTokens":3799570,"cacheCreationInputTokens":78051,"webSearchRequests":0,"costUSD":2.994543750000001,"contextWindow":200000,"maxOutputTokens":64000},"claude-haiku-4-5-20251001":{"inputTokens":17,"outputTokens":639,"cacheReadInputTokens":58964,"cacheCreationInputTokens":33732,"webSearchRequests":0,"costUSD":0.051273400000000004,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"1e0adff3-7ea4-4f3a-8e71-fc9d0b02f4b1"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m16s
