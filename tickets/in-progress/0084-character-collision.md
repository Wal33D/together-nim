---
id: "0081"
title: "Add stacking tutorial level (Bruno + Pip)"
filename: "0081-stacking-tutorial-level.md"
area: character-collision
---

**Area:** character-collision

## Goal

Add a new stacking tutorial level as `level31` in `src/systems/levels.nim`. The level must be impossible to complete unless Pip stands on Bruno's head to reach the high exit ledge.

## Context

The stacking mechanic (E-01 / E-02) is fully implemented and tested. No existing level in the 30-level campaign requires stacking as a mandatory mechanic. This ticket adds the first such level.

Physics reference (from `src/constants.nim` and `src/entities/character.nim`):
- Gravity: 800.0 px/s²
- Pip: jumpForce -380, double-jump ability → max height ~90px per jump, ~180px double-jump total
- Bruno: jumpForce -280, heavy gravity (×1.3) → max height ~38px
- Bruno's height: 40px — standing on Bruno, Pip's feet start 40px higher

**Key constraint:** A platform surface at y=260 (200px above ground at y=460) is:
- Unreachable by Pip double-jumping from ground: Pip's feet peak at y=280, which is below y=260 in screen coordinates (cannot land)
- Reachable by Pip double-jumping from Bruno's head: feet start at y=420, peak at y=240, can land on y=260 ✓
- Unreachable by Bruno alone: max rise ~38px

## What to add

### `level31` definition

Add the following `const level31*` before the `allLevels` line at the bottom of `src/systems/levels.nim`:

```nim
const level31* = Level(
  id: 31,
  name: "Shoulders",
  narration: "Bruno held steady. He knew they needed him exactly where he was.",
  characters: @["pip", "bruno"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 800.0, height: 20.0),  # ground
    Platform(x: 520.0, y: 260.0, width: 200.0, height: 20.0),  # high ledge — stacking target
  ],
  hazards: @[],
  exits: @[
    Exit(x: 600.0, y: 210.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 100.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[
    Button(x: 555.0, y: 250.0, width: 40.0, height: 10.0, doorId: 1, requiresHeavy: false),
  ],
  doors: @[
    Door(id: 1, x: 60.0, y: 380.0, width: 20.0, height: 80.0, isOpen: false),
  ],
  starChallenge: StarChallenge(timeTarget: 60.0, secretX: 660.0, secretY: 235.0),
  levelWidth: 800.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0084-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition of a level constant to levels.nim following an existing pattern, with the exact definition provided in the ticket — minimal logic complexity and no integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0084-character-collision/.scriptorium/logs/0084/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0084-character-collision/.scriptorium/logs/0084/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added `level31` ("Shoulders") to `src/systems/levels.nim:1134` and updated the `allLevels` array to 31 elements. The level requires Pip to stack on Bruno's head to reach the high ledge at y=260, with a button/door puzzle and Bruno's own ground-level exit.
```

### Agent Stdout Tail
```text
"3029097f-de3f-4fae-aa09-a9ad3569ee72"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":44677,"duration_api_ms":44336,"num_turns":11,"result":"Done. Added `level31` (\"Shoulders\") to `src/systems/levels.nim:1134` and updated the `allLevels` array to 31 elements. The level requires Pip to stack on Bruno's head to reach the high ledge at y=260, with a button/door puzzle and Bruno's own ground-level exit.","stop_reason":"end_turn","session_id":"715d14d7-e08a-42bf-bbdb-4c10d24de7e2","total_cost_usd":0.25800275,"usage":{"input_tokens":13,"cache_creation_input_tokens":16089,"cache_read_input_tokens":208313,"output_tokens":2129,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":16089,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":13,"outputTokens":2129,"cacheReadInputTokens":208313,"cacheCreationInputTokens":16089,"webSearchRequests":0,"costUSD":0.25800275,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"c2ff6983-4eb4-4879-a328-53f1bc4ab886"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 20s
