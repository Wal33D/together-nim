# Implement level select screen

**Area:** rendering

Add a level select screen accessible from the menu:
1. New GameState: `levelSelect`
2. Menu gets two options: "New Game" and "Level Select" (navigate with up/down arrows, select with Enter)
3. Level select shows a grid of level numbers (6 per row, 5 rows for 30 levels)
4. Each level cell shows:
   - Level number
   - Colored based on completion status (dim gray=locked, character color=completed, white=current)
   - Act header above each group of 6
5. Navigate with arrow keys, select with Enter, back with Escape
6. Locked levels (beyond highest completed + 1) can't be selected
7. Track `highestCompletedLevel` in Game object (persisted in a simple save file)

## Acceptance criteria
- Level select is navigable and functional
- Completed levels are visually distinct from locked ones
- Can jump to any unlocked level
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0030-level-select

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Cross-module feature touching game state, menu rendering, new grid-based level select screen with navigation/coloring logic, input handling, and save file persistence — likely needs 2 attempts due to integration across state management, rendering, and I/O systems.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0030-level-select/.scriptorium/logs/0030/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0030-level-select/.scriptorium/logs/0030/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The level select screen is implemented with:

- **`levelSelect` GameState** with grid-based cursor navigation
- **Menu updated** with "New Game" / "Level Select" options (up/down arrows to switch)
- **Level grid** showing 6 per row, grouped by act headers, with color coding: dim gray for locked, act theme color for completed, white for current/unlocked
- **Navigation**: arrow keys move cursor, Enter selects, Escape returns to menu; locked levels can't be selected
- **Save persistence**: `highestCompletedLevel` tracked in Game and saved to `together_save.json`
- **Full input support**: keyboard (together.nim), gamepad (B button returns from level select), and Silky UI overlay
- **13 new tests** covering menu options, level select state, cursor navigation, lock/unlock logic, and save persistence
```

### Agent Stdout Tail
```text
r selects, Escape returns to menu; locked levels can't be selected\n- **Save persistence**: `highestCompletedLevel` tracked in Game and saved to `together_save.json`\n- **Full input support**: keyboard (together.nim), gamepad (B button returns from level select), and Silky UI overlay\n- **13 new tests** covering menu options, level select state, cursor navigation, lock/unlock logic, and save persistence","stop_reason":"end_turn","session_id":"90b06e20-08b6-4571-90db-0a285fe33da0","total_cost_usd":3.0699627499999997,"usage":{"input_tokens":58,"cache_creation_input_tokens":93375,"cache_read_input_tokens":3978008,"output_tokens":19883,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":93375,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":58,"outputTokens":19883,"cacheReadInputTokens":3978008,"cacheCreationInputTokens":93375,"webSearchRequests":0,"costUSD":3.0699627499999997,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"07adb226-3a03-4c40-a9d6-b83c0a44601b"}
```

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Cross-module feature adding a new GameState, menu restructuring, grid-based level select with navigation/coloring, input handling across keyboard and gamepad, and save file persistence — touches 5+ modules but agent completed in 1 attempt, so ~8 min coding + 5 min overhead + buffer for test iterations.
