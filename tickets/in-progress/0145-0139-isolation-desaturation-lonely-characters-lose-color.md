---
id: "0139"
title: "Isolation desaturation — lonely characters lose color"
filename: "0139-isolation-desaturation.md"
area: limbic-resonance
priority: medium
---

# 0139 · Isolation desaturation — lonely characters lose color

**Area:** limbic-resonance
**Priority:** medium

## Context

`isolationTimer` accumulates (in `src/game.nim`) whenever a character has no neighbour within `ProximityFar` (200px), and resets to 0 on contact. It is currently used only to modulate glow pulse amplitude in the renderer (`lonelinessAmp`). The "separation = loneliness" emotional goal calls for a stronger visual signal: a lonely character should visibly lose color — looking washed-out and grey — and bloom back to full color when they reconnect.

## What to do

**In `src/entities/character.nim`:**

Add a field `isolationSat*: float` (default `0.0` — fully saturated):
```nim
isolationSat*: float  # 0.0 = full colour, 1.0 = near-greyscale (loneliness)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0145-0139-isolation-desaturation-lonely-characters-lose-color

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file change (character entity, game loop, renderer) adding a new desaturation field driven by existing isolationTimer, with color manipulation via already-imported Chroma — moderate logic but well-defined integration points, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0145/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0145/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 3 files:

- **`src/entities/character.nim`**: Added `isolationSat*: float` field (0.0 = full color, 1.0 = near-greyscale), initialized to 0.0
- **`src/game.nim`**: After the existing `isolationTimer` logic, `isolationSat` ramps toward 1.0 over ~10s of isolation (proportional to timer), and decays quickly (4x/sec multiplier) when a neighbour is within range
- **`src/systems/renderer.nim`**: When `isolationSat > 0.001`, applies `chroma.desaturate` (up to 85% desaturation at full isolation) to the character's display color before any other color effects
```

### Agent Stdout Tail
```text
alized to 0.0\n- **`src/game.nim`**: After the existing `isolationTimer` logic, `isolationSat` ramps toward 1.0 over ~10s of isolation (proportional to timer), and decays quickly (4x/sec multiplier) when a neighbour is within range\n- **`src/systems/renderer.nim`**: When `isolationSat > 0.001`, applies `chroma.desaturate` (up to 85% desaturation at full isolation) to the character's display color before any other color effects","stop_reason":"end_turn","session_id":"387da330-938c-4896-ad36-b17b7b722835","total_cost_usd":0.761832,"usage":{"input_tokens":28,"cache_creation_input_tokens":35450,"cache_read_input_tokens":792609,"output_tokens":5753,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":35450,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":28,"outputTokens":5753,"cacheReadInputTokens":792609,"cacheCreationInputTokens":35450,"webSearchRequests":0,"costUSD":0.761832,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"67c914b6-0d3a-47d9-8270-e04c7de83455"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 46s

**Review Reasoning:** The diff is clean and complete. Let me verify the key requirements:

1. **`character.nim`** — `isolationSat*: float` added with exact comment from spec, initialized to `0.0` ✅
2. **`game.nim`** — `targetSat` ramps to 1.0 over ~10s (`isolationTimer * 0.1`), lerps smoothly toward it; on reconnect, multiplicative decay (`1.0 - 4.0 * scaledDt`) provides fast bloom-back ✅
3. **`renderer.nim`** — guarded by `> 0.001`, converts to chroma color, applies up to 85% desaturation, clamps output, applied before other color effects ✅

Code style is correct: `let` for immutable, complete-sentence comments, no unrelated changes.
Approved. The implementation is minimal, correct, and matches the ticket spec exactly across all three files.
