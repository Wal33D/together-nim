---
id: "0113"
title: "Add moving stack level (level 34, Bruno + Luca + Pip cross a chasm)"
filename: "0113-moving-stack-level.md"
status: ready
area: character-collision
**Depends:** 0112
---

**Area:** character-collision
**Depends:** 0112

## Goal

Add `level34` to `src/systems/levels.nim` — a three-character level where Bruno, Luca, and Pip must ride a moving platform across a wide chasm and then disassemble to reach exits at different heights.

## Background

The stacking mechanic is fully implemented (E-01, E-02). Level 33 introduces 2-character stacking. Level 34 extends this with a moving platform crossing, requiring coordinated traversal and ordered disassembly on the far side.

## Requirements

- `characters: @["pip", "luca", "bruno"]`
- A wide chasm (≥ 300px, too wide for any character to jump) splits the level.
- A moving platform ping-pongs across the chasm (horizontal travel, `pingPong: true`). Speed ~70–90.
- Far side has platforms at multiple heights so each character can reach their exit using their natural ability:
  - Bruno (heavy, slow jump): exits at ground level.
  - Luca (float, jump force −320): exits at a mid-height platform reachable with one jump from a near ledge.
  - Pip (doubleJump, jump force −380): exits at a high platform reachable with a double-jump from the mid platform or from Luca's head.
- Narration: `"They didn't always need the same things. But right now, they needed each other."`
- `starChallenge`: reasonable time target (~80s). Place the secret collectible somewhere on the high platform.
- `levelWidth: 1000.0`, `levelHeight: 500.0`
- Add `level34` to the `allLevels` constant and update the array size from `33` to `34`.

## Suggested layout

```nim
const level34* = Level(
  id: 34,
  name: "Carried",
  narration: "They didn't always need the same things. But right now, they needed each other.",
  characters: @["pip", "luca", "bruno"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 200.0, height: 20.0),   # left ground
    Platform(x: 600.0, y: 460.0, width: 400.0, height: 20.0),   # right ground
    Platform(x: 640.0, y: 350.0, width: 160.0, height: 20.0),   # mid ledge (Luca exit)
    Platform(x: 680.0, y: 220.0, width: 130.0, height: 20.0),   # high ledge (Pip exit)
  ],
  hazards: @[
    Hazard(x: 200.0, y: 470.0, width: 400.0, height: 10.0),     # chasm spikes
  ],
  exits: @[
    Exit(x: 710.0, y: 170.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 660.0, y: 300.0, width: 40.0, height: 50.0, characterId: "luca"),
    Exit(x: 880.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[],
  doors: @[],
  movingPlatforms: @[
    MovingPlatform(waypoints: @[(x: 220.0, y: 460.0), (x: 560.0, y: 460.0)],
                   width: 110.0, height: 20.0, speed: 80.0,
                   pingPong: true, forward: true,
                   x: 220.0, y: 460.0, prevX: 220.0, prevY: 460.0),
  ],
  starChallenge: StarChallenge(timeTarget: 80.0, secretX: 700.0, secretY: 195.0),
  levelWidth: 1000.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0113-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition to levels.nim following an existing pattern with a complete suggested layout provided; no new logic or cross-module changes required, just defining a level constant and updating the allLevels array.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0113/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0113/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added level 34 "Carried" to `src/systems/levels.nim` with:
- 3 characters: pip, luca, bruno
- Wide chasm with spikes and a ping-pong moving platform (speed 80)
- Far side platforms at 3 heights for each character's exit
- Star challenge at 80s with secret on the high platform
- Updated `allLevels` array size from 33 to 34
```

### Agent Stdout Tail
```text
ss","is_error":false,"duration_ms":56162,"duration_api_ms":55756,"num_turns":12,"result":"Done. Added level 34 \"Carried\" to `src/systems/levels.nim` with:\n- 3 characters: pip, luca, bruno\n- Wide chasm with spikes and a ping-pong moving platform (speed 80)\n- Far side platforms at 3 heights for each character's exit\n- Star challenge at 80s with secret on the high platform\n- Updated `allLevels` array size from 33 to 34","stop_reason":"end_turn","session_id":"77feaead-e39d-4156-8890-23203d96dc85","total_cost_usd":0.30554725,"usage":{"input_tokens":14,"cache_creation_input_tokens":18909,"cache_read_input_tokens":247942,"output_tokens":2533,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":18909,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":14,"outputTokens":2533,"cacheReadInputTokens":247942,"cacheCreationInputTokens":18909,"webSearchRequests":0,"costUSD":0.30554725,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"5c6f1325-bb21-4d50-b7ae-b3718843ddca"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 48s

**Review Reasoning:** Reviewing the diff against ticket requirements:

- **Characters**: `@["pip", "luca", "bruno"]` ✓
- **Chasm width**: Left ground ends at x=200, right ground starts at x=600 → 400px gap (≥ 300px required) ✓
- **Moving platform**: `pingPong: true`, `speed: 80.0` (within 70–90 spec), waypoints (220, 460)→(560, 460) ✓
- **Platform reachability**: Platform at leftmost position (x=220) is only 20px from left ground edge — easily jumpable. At rightmost (x=560, width=110), right edge reaches x=670, overlapping the right ground at x=600 ✓
- **Exit heights**:
  - Bruno: x=880, y=410 — sits on right ground (y=460) ✓
  - Luca: x=660, y=300 — sits on mid ledge (y=350) ✓
  - Pip: x=710, y=170 — sits on high ledge (y=220) ✓
- **Narration**: Exact match ✓
- **Star challenge**: `timeTarget: 80.0`, secret at (700, 195) on the high platform area ✓
- **Level dimensions**: 1000×500 ✓
- **`allLevels`**: Updated from `array[33, Level]` to `array[34, Level]`, `level34` appended ✓
Approved. The implementation is a faithful copy of the ticket's suggested layout — all requirements met, array size correctly updated.
