**Filename:** 0142-fall-stretch-movement-lean.md

# B-09c · Fall stretch and movement lean

**Area:** menu-ui
**Priority:** High

## Background

`src/entities/character.nim` has `squashX`, `squashY` fields for squash/stretch but no `rotation` field. The spec requires: (1) vertical stretch while falling fast (proportional to `vy`), (2) a subtle movement lean (2–3° tilt in movement direction), (3) Cara wall-slide compress. These are all additive deformations layered on top of existing squash/stretch.

The renderer draws characters using `drawWidth()`/`drawHeight()` via `drawX()`/`drawY()` in `src/systems/render_backend.nim`. Rotation must be applied at the draw call site anchored to center-bottom (feet stay planted).

## What to do

### 1. Add `rotation` field to `Character` in `src/entities/character.nim`

```nim
rotation*: float    # visual tilt in degrees; positive = lean right. Anchored at center-bottom.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0150-b-09c-fall-stretch-and-movement-lean

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change adding a rotation field, velocity-proportional fall stretch, movement lean with overshoot, and wall-slide compress — moderate logic but all patterns (lerp, field addition, render transform) are well-defined in the spec with existing squash/stretch infrastructure to follow.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0150/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0150/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 3 files:

**`src/entities/character.nim`**
- Added `rotation` field (float, degrees, positive = lean right)
- Fall stretch: when `vy > 80`, squashX narrows by up to 0.15 and squashY stretches by up to 0.25, proportional to fall speed
- Movement lean: smooth lerp toward 2-3° tilt in movement direction (clamped), snaps back to 0 when stopped
- Cara wall-slide compress: squashX capped at 0.85, squashY at least 1.1, with 5° lean into the wall

**`src/systems/render_backend.nim`**
- Added `drawRotatedFilledRectBottom` — rotates around center-bottom anchor so feet stay planted

**`src/systems/renderer.nim`**
- Character body draw now uses bottom-anchored rotation when `|rotation| > 0.1°`, falling back to normal `drawFilledRect` otherwise
```

### Agent Stdout Tail
```text
ara wall-slide compress: squashX capped at 0.85, squashY at least 1.1, with 5° lean into the wall\n\n**`src/systems/render_backend.nim`**\n- Added `drawRotatedFilledRectBottom` — rotates around center-bottom anchor so feet stay planted\n\n**`src/systems/renderer.nim`**\n- Character body draw now uses bottom-anchored rotation when `|rotation| > 0.1°`, falling back to normal `drawFilledRect` otherwise","stop_reason":"end_turn","session_id":"f7eeb8d7-96ec-48c5-88e1-8845dc1c38c6","total_cost_usd":1.2993857500000001,"usage":{"input_tokens":41,"cache_creation_input_tokens":45701,"cache_read_input_tokens":1475549,"output_tokens":11031,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":45701,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":41,"outputTokens":11031,"cacheReadInputTokens":1475549,"cacheCreationInputTokens":45701,"webSearchRequests":0,"costUSD":1.2993857500000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"ab7e1826-0042-4776-94ba-67834e1d1245"}
```
