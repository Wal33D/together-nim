# Implement act title cards between level groups

**Area:** rendering

Display a cinematic title card when transitioning between acts:
1. New GameState: `actTitle`
2. Act definitions: Act 1 "Awakening" (1-6), Act 2 "Belonging" (7-12), Act 3 "Challenge" (13-18), Act 4 "Separation" (19-24), Act 5 "Transcendence" (25-30)
3. When starting the first level of a new act, show title card first:
   - Black background
   - "Act N" in small text at top
   - Act name in large text centered
   - Fade in over 1s, hold 2s, fade out over 1s
4. After title card, transition to the level normally
5. Each act has a theme color (match the character introduced in that act)

## Acceptance criteria
- Title card appears before each new act
- Smooth fade in/out transitions
- Act names and numbers are correct
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0029-act-title-cards

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file change adding a new GameState variant, act definition data, fade-in/out animation logic, and title card rendering — well-specified but touches state management, rendering, and level transition flow across 3-4 modules.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 2\n- Attempt Count: 2\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0029-act-title-cards/.scriptorium/logs/0029/attempt-02.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0029-act-title-cards/.scriptorium/logs/0029/attempt-02.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/game.nim`**: Added `actTitle` to `GameState`, `ActDef` type, five act definitions with theme colors, `actForLevel`/`isFirstLevelOfAct`/`actTitleAlpha` helpers, and timer-based transition logic (1s fade in, 2s hold, 1s fade out)
- **`src/systems/renderer.nim`**: `renderActTitle` draws a black screen with a theme-colored act indicator bar and name block, using fade alpha
- **`src/together.nim`**: `actTitle` state ignores keyboard input during the card
- **Tests**: 8 new tests for act title behavior, plus updated all existing tests in `test_game.nim`, `test_input.nim`, and `test_gamepad.nim` to account for the new state
```

### Agent Stdout Tail
```text
e out)\n- **`src/systems/renderer.nim`**: `renderActTitle` draws a black screen with a theme-colored act indicator bar and name block, using fade alpha\n- **`src/together.nim`**: `actTitle` state ignores keyboard input during the card\n- **Tests**: 8 new tests for act title behavior, plus updated all existing tests in `test_game.nim`, `test_input.nim`, and `test_gamepad.nim` to account for the new state","stop_reason":"end_turn","session_id":"eb808792-e8e2-4a2a-949b-56b4a9b3657e","total_cost_usd":2.1865195000000006,"usage":{"input_tokens":44,"cache_creation_input_tokens":70572,"cache_read_input_tokens":2571849,"output_tokens":18372,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":70572,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":44,"outputTokens":18372,"cacheReadInputTokens":2571849,"cacheCreationInputTokens":70572,"webSearchRequests":0,"costUSD":2.1865195000000006,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"8b808d24-d1d9-405b-bef4-e1bd03fadb0f"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 2m26s
