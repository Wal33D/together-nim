---
id: "0082"
title: "Add triple-stack level (Bruno + Luca + Pip)"
filename: "0082-triple-stack-level.md"
area: character-collision
---

**Area:** character-collision

**Depends:** 0081

## Goal

Add a triple-stack level as `level32` in `src/systems/levels.nim`. The level requires Bruno (base) + Luca (middle) + Pip (top) stacked to reach the highest exit. Exits are at three different heights, forcing the team to disassemble in a specific order.

## Context

Stacking mechanics are fully implemented. Ticket 0081 adds the two-character stacking tutorial as `level31`. This ticket extends the mechanic to a three-character stack.

Physics reference:
- Bruno height: 40px, jump height ~38px
- Luca height: 28px, jump height ~160px (float gravity = 320 px/s², jumpForce -320)
- Pip height: 24px, jump height ~180px double-jump total

**Stack geometry from ground (y=460):**
- Bruno's top: y=460−40=420
- Luca on Bruno, Luca's top: y=420−28=392
- Pip on Luca, Pip's feet: y=392 → double-jump peak: y=392−180=212

**Reachability of a platform at y=220:**
- Pip alone from ground: feet peak at y=280 → CANNOT reach y=220 ✗
- Pip on Bruno only: feet start at y=420, peak at y=240 → CANNOT reach y=220 ✗
- Pip on Luca only: Luca height 28px, feet start at y=432, peak at y=252 → CANNOT reach y=220 ✗
- Pip on Bruno+Luca (triple stack): feet at y=392, peak at y=212 → CAN reach y=220 ✓

**Luca's independent reach:** With float gravity, Luca jumps ~160px → from ground, feet reach y=300. Luca can independently reach a platform at y=330 (130px rise, within his 160px capability).

## What to add

### `level32` definition

Add after `level31` and before the `allLevels` line:

```nim
const level32* = Level(
  id: 32,
  name: "Towers",
  narration: "Pip had never been this high. She could see everything from up here.",
  characters: @["pip", "luca", "bruno"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 900.0, height: 20.0),  # ground
    Platform(x: 580.0, y: 330.0, width: 150.0, height: 20.0),  # mid ledge — Luca's exit
    Platform(x: 600.0, y: 220.0, width: 120.0, height: 20.0),  # top ledge — Pip's exit (triple stack only)
  ],
  hazards: @[],
  exits: @[
    Exit(x: 620.0, y: 170.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 640.0, y: 280.0, width: 40.0, height: 50.0, characterId: "luca"),
    Exit(x: 100.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[
    Button(x: 610.0, y: 210.0, width: 40.0, height: 10.0, doorId: 1, requiresHeavy: false),
  ],
  doors: @[
    Door(id: 1, x: 60.0, y: 380.0, width: 20.0, height: 80.0, isOpen: false),
  ],
  starChallenge: StarChallenge(timeTarget: 75.0, secretX: 670.0, secretY: 195.0),
  levelWidth: 900.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0085-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition of a level definition constant in levels.nim following an established pattern from ticket 0081, with no logic changes or cross-module integration required.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0085-character-collision/.scriptorium/logs/0085/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0085-character-collision/.scriptorium/logs/0085/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added `level32` ("Towers") to `src/systems/levels.nim` with:
- 3 characters: pip, luca, bruno
- 3 platforms (ground, mid ledge at y=330, top ledge at y=220)
- 3 exits at different heights requiring ordered disassembly
- Button/door puzzle (button on top ledge opens door for Bruno's ground exit)
- Star challenge (75s target, secret collectible at 670,195)
- Updated `allLevels` array from 31 to 32 elements
```

### Agent Stdout Tail
```text
sult":"Done. Added `level32` (\"Towers\") to `src/systems/levels.nim` with:\n- 3 characters: pip, luca, bruno\n- 3 platforms (ground, mid ledge at y=330, top ledge at y=220)\n- 3 exits at different heights requiring ordered disassembly\n- Button/door puzzle (button on top ledge opens door for Bruno's ground exit)\n- Star challenge (75s target, secret collectible at 670,195)\n- Updated `allLevels` array from 31 to 32 elements","stop_reason":"end_turn","session_id":"0f361e5f-83d3-46cf-92f9-73c7412d25f8","total_cost_usd":0.2250845,"usage":{"input_tokens":11,"cache_creation_input_tokens":15258,"cache_read_input_tokens":159634,"output_tokens":1994,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":15258,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":11,"outputTokens":1994,"cacheReadInputTokens":159634,"cacheCreationInputTokens":15258,"webSearchRequests":0,"costUSD":0.2250845,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"44d14f8a-e99d-46be-a4ae-d625959d7fab"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 24s
