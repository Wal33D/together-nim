**Filename:** 0125-isolation-timer-loneliness-glow-pulse.md
**Area:** limbic-resonance
**Priority:** high

## Isolation timer and loneliness glow pulse

### What exists

Characters track `glowScale` and `glowAlpha`, which lerp toward dim
values when alone (`minDistToNearest > ProximityGlowRange`). There is no
temporal dimension: the glow looks the same whether a character has been
alone for 0.1 s or 10 s.

### What to do

**`src/entities/character.nim`**

Add one field to `Character`:

```nim
isolationTimer*: float   # seconds without any neighbour within 200 px; resets on contact

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0125-limbic-resonance

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Adds one field to Character and a simple timer increment/reset in the existing proximity update loop, plus a sine-pulse modulation in the renderer — all building on well-established patterns already in the codebase.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0125/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0125/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/entities/character.nim`**: Added `isolationTimer*: float` field, initialized to 0.0
- **`src/game.nim`**: In the proximity glow loop, the timer increments by `scaledDt` when `minDists[i] > ProximityFar` (200px) and resets to 0.0 when a neighbour is within range
- **`src/systems/renderer.nim`**: Added a loneliness pulse — a faster sine (1.5s period) whose amplitude grows at 0.008/s up to a cap of 0.08, layered on top of the existing 3s breathing pulse
- **`tests/test_game.nim`**: Two new tests verifying the timer increments when characters are far apart and resets when they come together
```

### Agent Stdout Tail
```text
minDists[i] > ProximityFar` (200px) and resets to 0.0 when a neighbour is within range\n- **`src/systems/renderer.nim`**: Added a loneliness pulse — a faster sine (1.5s period) whose amplitude grows at 0.008/s up to a cap of 0.08, layered on top of the existing 3s breathing pulse\n- **`tests/test_game.nim`**: Two new tests verifying the timer increments when characters are far apart and resets when they come together","stop_reason":"end_turn","session_id":"d781ee18-fdb4-4c65-9551-6acee199b40c","total_cost_usd":1.01533825,"usage":{"input_tokens":2033,"cache_creation_input_tokens":53137,"cache_read_input_tokens":985284,"output_tokens":7217,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":53137,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":2033,"outputTokens":7217,"cacheReadInputTokens":985284,"cacheCreationInputTokens":53137,"webSearchRequests":0,"costUSD":1.01533825,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"04b3e903-93e2-46bb-9666-0cf1b40305b1"}
```

## Review
**Review:** approved with warnings
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 42s

**Warnings:** Implementation is correct and complete. All ticket requirements are met: `isolationTimer` field added to `Character`, timer increments/resets in the proximity loop, loneliness pulse in the renderer grows with isolation duration (0.008/s, capped at 0.08) at a 1.5s period layered over the existing 3s pulse, and both required tests pass.

One issue: `together_save.json` was committed to the repo. This is a generated save file and should be added to `.gitignore` rather than tracked in source control. It may cause noise in git status for other developers and could diverge across machines.

**Review Reasoning:** Let me examine the diff carefully before submitting.

The implementation covers all ticket requirements:

- **`character.nim`**: `isolationTimer*: float` added and initialized to `0.0` ✓
- **`game.nim`**: Timer increments by `scaledDt` when `minDists[i] > ProximityFar` (200px), resets to `0.0` on contact ✓
- **`renderer.nim`**: Loneliness pulse with `lonelinessAmp = min(0.08, ch.isolationTimer * 0.008)` (grows at 0.008/s, capped at 0.08) and 1.5s period sine layered on existing 3s pulse ✓
- **`tests/test_game.nim`**: Two tests — timer increments when far, resets when close ✓

One issue: `together_save.json` was committed — this is a game save artifact from running the game during development and should not be in source control. It should be added to `.gitignore` instead.
Approved with a warning about `together_save.json` being committed — it's a generated save file that should be in `.gitignore`. The core implementation is correct and complete.
