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

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m42s

**Review Feedback:** The render infrastructure is solid (drawRotatedFilledRectBottom, center-bottom anchor, consistent application across dying/respawning/normal states), but there are several parameter deviations and one missing feature:

**1. Fall stretch threshold: 80.0 should be 200.0**
`if not c.grounded and c.vy > 80.0` — spec says "when falling faster than 200 px/s." With gravity at 980 px/s², characters hit 80 px/s in ~0.08s of freefall, so even tiny hops trigger the effect. Change the threshold and range base to 200.0:
```nim
if not c.grounded and c.vy > 200.0:
    let fallT = clamp((c.vy - 200.0) / (MAX_FALL_SPEED - 200.0), 0.0, 1.0)
```

**2. Fall stretch deformation values are too extreme**
Spec requires max 0.9× width (−0.10) and 1.15× height (+0.15) at terminal velocity. Implementation uses −0.15 and +0.25, which are 50–67% more aggressive. Fix:
```nim
c.squashX -= 0.10 * fallT
c.squashY += 0.15 * fallT
```

**3. Missing direction reversal overshoot on movement lean**
The spec explicitly requires: "On direction reversal, briefly overshoot to −1° then settle (0.1s)." Currently the lean just smoothly lerps in both directions with no overshoot. Detect sign change in targetRotation vs current rotation and set a brief target beyond zero in the opposite direction before settling.

**4. Cara wall-slide compress values are too extreme**
Spec: 0.9× width, 1.05× height. Implementation: 0.85/1.1 — again more aggressive. Fix:
```nim
c.squashX = min(c.squashX, 0.90)
c.squashY = max(c.squashY, 1.05)
```

**5. Missing wall offset for Cara wall-slide**
Spec says "offset 1–2px into wall." There's no visual position nudge toward the wall during wall-slide. Add a `drawOffsetX` or similar field (or inline it in the renderer) to shift the character 1–2px in `wallTouchDir` during wall-slide.

**Review Reasoning:** Let me review the diff carefully against the spec requirements.
Good. `MAX_FALL_SPEED = 600.0` confirms the threshold discrepancy. Now I have enough to give a verdict.

**Review findings:**

**Fall stretch threshold — wrong (80 vs 200 px/s):**
The spec says "when falling faster than 200 px/s." The implementation uses 80.0. With gravity at 980 px/s², characters reach 80 px/s in under 0.1 seconds of freefall — meaning even a tiny hop triggers the stretch. This changes the visual feel significantly.

**Fall stretch deformation magnitudes — too extreme:**
- Spec: max 0.9× width (−0.10), 1.15× height (+0.15)
- Implementation: max 0.85× width (−0.15), 1.25× height (+0.25) — 50–67% more extreme

**Movement lean — missing direction reversal overshoot:**
Spec explicitly requires: "On direction reversal, briefly overshoot to −1° then settle (0.1s)." Not implemented at all — the lerp just smoothly tracks target in both directions.

**Cara wall-slide compress values — too extreme:**
- Spec: 0.9× width, 1.05× height
- Implementation: 0.85× width (capped), 1.1× height (floored)

**Missing wall offset:**
Spec says "offset 1–2px into wall." Not implemented.

The render infrastructure (`drawRotatedFilledRectBottom`, center-bottom anchor, consistent application across all character states) is correctly implemented. The structural work is sound. But the parameter values deviate meaningfully from spec in three separate places, and the direction reversal overshoot — explicitly called out in the spec — is missing.
Review submitted as **request_changes**. The render architecture (rotation field, `drawRotatedFilledRectBottom`, center-bottom anchor) is correct and should be kept — only the parameter values and the missing overshoot/wall-offset need fixing.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Five review fixes across already-modified files: three are simple parameter tweaks, but the direction-reversal overshoot requires new state-tracking logic and the wall offset needs a small renderer addition — all scoped to known code, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0150/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0150/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across 3 files:

- **`src/entities/character.nim`** — Added `rotation`, `prevLeanSign`, `leanOvershootTimer`, `wallSlideOffsetX` fields. In `updateAnimation`: fall stretch at vy > 200 (−0.10/+0.15), movement lean 2–3° with direction-reversal overshoot (−1° for 0.1s), Cara wall-slide compress (0.90×/1.05×, 5° lean, 1.5px wall offset).
- **`src/systems/render_backend.nim`** — Added `drawRotatedFilledRectBottom` that rotates around center-bottom anchor.
- **`src/systems/renderer.nim`** — Character body draw uses bottom-anchored rotation when |rotation| > 0.1°; wall-slide offset applied to position.
```

### Agent Stdout Tail
```text
lean 2–3° with direction-reversal overshoot (−1° for 0.1s), Cara wall-slide compress (0.90×/1.05×, 5° lean, 1.5px wall offset).\n- **`src/systems/render_backend.nim`** — Added `drawRotatedFilledRectBottom` that rotates around center-bottom anchor.\n- **`src/systems/renderer.nim`** — Character body draw uses bottom-anchored rotation when |rotation| > 0.1°; wall-slide offset applied to position.","stop_reason":"end_turn","session_id":"1969a760-fea7-48c7-a4e3-f8cb227dae56","total_cost_usd":0.8777342500000002,"usage":{"input_tokens":30,"cache_creation_input_tokens":32277,"cache_read_input_tokens":962056,"output_tokens":7793,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":32277,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":30,"outputTokens":7793,"cacheReadInputTokens":962056,"cacheCreationInputTokens":32277,"webSearchRequests":0,"costUSD":0.8777342500000002,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"7a78ca41-9d0e-4756-b0db-db6b590c4d64"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m17s

**Review Reasoning:** Reviewing the diff against all five previous review items and the ticket spec:

**Fall stretch:** Threshold correctly set to 200.0, deformation values −0.10/+0.15 with proper `fallT = clamp((vy - 200) / (MAX_FALL_SPEED - 200), 0, 1)` — gives exactly 0.90× width and 1.15× height at terminal velocity. ✓

**Movement lean:** 2-3° range via `sign * (2.0 + 1.0 * leanT)` where leanT scales with |vx|/180. ✓

**Direction reversal overshoot:** Sign change detection triggers `leanOvershootTimer = 0.1`, and during overshoot targets `overshootSign * 1.0` (−1° in the opposite direction) before lerping to the new target. ✓

**Cara wall-slide compress:** Values corrected to `min(squashX, 0.90)` / `max(squashY, 1.05)`, 5° lean into wall, 1.5px offset (within spec's 1-2px range). ✓

**Wall offset in renderer:** `ch.wallSlideOffsetX` correctly added to `dx` calculation. ✓

**Render infrastructure:** `drawRotatedFilledRectBottom` anchors at `(cx = x + w/2, cy = y + h)` — feet stay planted. Applied consistently across dying/respawning/normal states with a 0.1° threshold to skip the transform when unnecessary. ✓

**Conventions:** Import block style with `std/math` added correctly. Doc comment inside proc. ✓

All five review issues from the previous round are addressed with correct values. The implementation matches the spec.
Approved. All five previous review issues are resolved: fall stretch threshold (200 px/s), deformation magnitudes (−0.10/+0.15), direction-reversal overshoot (−1° for 0.1s), Cara wall-slide compress values (0.90×/1.05×), and wall offset (1.5px). The render infrastructure is correct throughout.

## Merge Queue Success
- Summary: Fall stretch (vy > 200 threshold, -0.10/+0.15 deformation), movement lean (2-3° with direction-reversal overshoot to -1°), Cara wall-slide compress (0.9x/1.05x with 5° lean and 1.5px wall offset). All review feedback from attempt 1 incorporated: corrected thresholds, deformation values, added overshoot logic, and wall offset.\n
### Quality Check Output
```text
platform uses sinusoidal ease
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns expected defaults
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip all fields
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] saveVsync persists vsync preference
  [OK] saveWindowPreset persists window preset
  [OK] saveMasterVolume persists volume preference
  [OK] saveMasterVolume clamps above 1.0
  [OK] saveMasterVolume clamps below 0.0
  [OK] migration from old save without windowPreset
  [OK] migration from old save without masterVolume
  [OK] migration preserves preset 0 when fullscreen is true
  [OK] loadSave handles corrupted file gracefully
--- tests/test_screen_effects.nim ---

[Suite] screenEffects
  [OK] initScreenEffects starts with no flash and vignette on
  [OK] triggerFlash activates the flash overlay
  [OK] flash alpha decays over time
  [OK] flash deactivates after duration expires
  [OK] flash uses the specified color
  [OK] flash alpha at midpoint
  [OK] triggerShake delegates to camera
  [OK] triggerShake produces offsets after camera update
  [OK] vignette is active by default
  [OK] vignette can be toggled off
--- tests/test_scripted_moments.nim ---

[Suite] scripted moments
  [OK] level 7: button press triggers celebration bounce
  [OK] level 7: moment does not re-trigger
  [OK] level 7: airborne characters do not bounce
  [OK] level 13: all at exit triggers special narration
  [OK] level 13: does not trigger if not all at exit
  [OK] level 19: Pip near others triggers reunion narration
  [OK] level 19: Pip far from others does not trigger
  [OK] level 30: all at exit triggers finale
  [OK] startGame clears triggered moments
  [OK] loadLevel resets finale state

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 307
- coding_wall_seconds: 190
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 291478

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 5m7s.
