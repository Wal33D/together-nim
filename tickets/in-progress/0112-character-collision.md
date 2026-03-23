---
id: "0112"
title: "Add stacking tutorial level (level 33, Bruno + Pip)"
filename: "0112-stacking-tutorial-level.md"
status: ready
area: character-collision
---

**Area:** character-collision

## Goal

Add `level33` to `src/systems/levels.nim` — a simple two-character level that teaches the stacking mechanic. Bruno serves as a platform for Pip to reach a ledge that is unreachable solo.

## Background

E-01 (character–character AABB collision) and E-02 (stacking/riding) are fully implemented and tested. Level 32 ("Towers") already demonstrates a triple-stack (Bruno + Luca + Pip). Level 33 should serve as the introductory stacking lesson using only two characters: Bruno and Pip.

## Requirements

- `characters: @["bruno", "pip"]`
- Ground platform spans the full width at y=460.
- One high ledge at **y=255** (surface), width ≥ 150px, placed in the right half of the level.
  - Pip's double-jump from ground reaches a maximum of ~280px above ground (feet), which is ~180px of vertical clearance. The ledge at 205px clearance (460−255) is just beyond solo reach.
  - From atop Bruno (40px tall), Pip's feet start 40px higher (y=420), giving ~220px clearance — enough to reach the ledge. ✓
- Bruno's exit at ground level (right side, under the ledge).
- Pip's exit on the high ledge.
- Narration: `"Bruno held steady. He knew they needed him exactly where he was."`
- `starChallenge`: `timeTarget: 60.0`. Place `secretX`/`secretY` at a reachable but non-obvious spot on or near the high ledge.
- `levelWidth: 800.0`, `levelHeight: 500.0`
- Add `level33` to the `allLevels` constant and update the array size from `32` to `33`.

## Suggested layout

```nim
const level33* = Level(
  id: 33,
  name: "Shoulders",
  narration: "Bruno held steady. He knew they needed him exactly where he was.",
  characters: @["bruno", "pip"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 800.0, height: 20.0),   # ground
    Platform(x: 480.0, y: 255.0, width: 200.0, height: 20.0),   # high ledge
  ],
  hazards: @[],
  exits: @[
    Exit(x: 590.0, y: 205.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 650.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[],
  doors: @[],
  movingPlatforms: @[],
  starChallenge: StarChallenge(timeTarget: 60.0, secretX: 510.0, secretY: 230.0),
  levelWidth: 800.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0112-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition of a level constant to levels.nim following an existing well-established pattern, with a suggested layout provided verbatim — only requires appending the definition and updating the allLevels array size and contents.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0112-character-collision/.scriptorium/logs/0112/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0112-character-collision/.scriptorium/logs/0112/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added level 33 ("Shoulders") to `src/systems/levels.nim` with:
- Bruno + Pip as characters
- Full-width ground platform and a high ledge at y=255
- Pip's exit on the ledge, Bruno's exit at ground level
- Star challenge (60s target, secret at 510,230)
- `allLevels` array updated from size 32 to 33
```

### Agent Stdout Tail
```text
e":"result","subtype":"success","is_error":false,"duration_ms":57921,"duration_api_ms":57326,"num_turns":15,"result":"Done. Added level 33 (\"Shoulders\") to `src/systems/levels.nim` with:\n- Bruno + Pip as characters\n- Full-width ground platform and a high ledge at y=255\n- Pip's exit on the ledge, Bruno's exit at ground level\n- Star challenge (60s target, secret at 510,230)\n- `allLevels` array updated from size 32 to 33","stop_reason":"end_turn","session_id":"39dc93dd-346f-4085-b84b-eb316eba966b","total_cost_usd":0.2993035,"usage":{"input_tokens":15,"cache_creation_input_tokens":16554,"cache_read_input_tokens":254482,"output_tokens":2741,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":16554,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":15,"outputTokens":2741,"cacheReadInputTokens":254482,"cacheCreationInputTokens":16554,"webSearchRequests":0,"costUSD":0.2993035,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"9b5a42b9-7a5c-4a74-ae4d-436b359fbf89"}
```

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 8
- reasoning: Single-file addition of a level constant to levels.nim with a near-verbatim suggested layout provided, plus a trivial array size bump — minimal logic, no integration risk, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0112/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0112/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added level 33 ("Shoulders") to `src/systems/levels.nim` with Bruno + Pip, a ground platform, high ledge at y=255, character exits, and a 60s star challenge. The `allLevels` array is updated from size 32 to 33.
```

### Agent Stdout Tail
```text
-a7bd-897667252ade","uuid":"256e39b9-1021-43ce-b005-cc6f5d22ef04"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":41726,"duration_api_ms":41322,"num_turns":12,"result":"Done. Added level 33 (\"Shoulders\") to `src/systems/levels.nim` with Bruno + Pip, a ground platform, high ledge at y=255, character exits, and a 60s star challenge. The `allLevels` array is updated from size 32 to 33.","stop_reason":"end_turn","session_id":"5ba37f90-ae6b-4855-a7bd-897667252ade","total_cost_usd":0.25594300000000003,"usage":{"input_tokens":13,"cache_creation_input_tokens":15916,"cache_read_input_tokens":208556,"output_tokens":2085,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":15916,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":13,"outputTokens":2085,"cacheReadInputTokens":208556,"cacheCreationInputTokens":15916,"webSearchRequests":0,"costUSD":0.25594300000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"72875704-9e17-400e-8c16-db89bdf96cd9"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 57s

**Review Reasoning:** Reviewing the diff against the ticket requirements:

- **characters**: `@["bruno", "pip"]` ✓
- **Ground platform**: `x: 0.0, y: 460.0, width: 800.0` — full width at y=460 ✓
- **High ledge**: `x: 480.0, y: 255.0, width: 200.0` — right half, ≥150px wide, at y=255 ✓
- **Pip's exit**: `y: 205.0, height: 50.0` — sits on the ledge surface at y=255 ✓
- **Bruno's exit**: `y: 410.0, height: 50.0` — ground level, right side, under the ledge ✓
- **Narration**: matches exactly ✓
- **Star challenge**: `timeTarget: 60.0, secretX: 510.0, secretY: 230.0` — on the ledge ✓
- **Dimensions**: `levelWidth: 800.0, levelHeight: 500.0` ✓
- **allLevels**: updated from `array[32]` to `array[33]` with `level33` appended ✓

The `movingPlatforms` field is omitted vs the suggested layout, but in Nim seq fields default to `@[]`, so this is functionally identical. The implementation is a clean, minimal match to the ticket spec.
Approved. The diff exactly implements the ticket requirements.
