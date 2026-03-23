---
id: "0122"
title: "Fix proximity lean: saturate at 20 px per spec"
filename: "0122-proximity-lean-saturation.md"
area: emotional-expression
priority: medium
status: open
---

**Area:** emotional-expression

## Context

The spec for F-03 states:
> Lean: 1–2 px toward nearest character, max 2 px at 20 px, 0 px at 80 px+

The current formula in `src/game.nim` (proximity lean block) is:

```nim
let targetLean = 2.0 * (1.0 - closestDist / ProximityNear)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0122-emotional-expression

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 5
- reasoning: Single-line clamp fix in src/game.nim to saturate the proximity lean formula at 20px distance — just adding a max(0, ...) or adjusting the denominator from ProximityNear to 20.0, no multi-file changes or integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0122/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0122/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The fix clamps `closestDist` to a minimum of 20.0 before the lean calculation on `src/game.nim:831-832`, so `targetLean` saturates at the full 2 px once characters are within 20 px — matching the F-03 spec.
```

### Agent Stdout Tail
```text
4e9c-8974-45648a191305","uuid":"296b1dab-e00e-4a91-86ff-610e0c1bd471"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":53012,"duration_api_ms":51256,"num_turns":11,"result":"Done. The fix clamps `closestDist` to a minimum of 20.0 before the lean calculation on `src/game.nim:831-832`, so `targetLean` saturates at the full 2 px once characters are within 20 px — matching the F-03 spec.","stop_reason":"end_turn","session_id":"5df4dd4a-5712-4e9c-8974-45648a191305","total_cost_usd":0.23947924999999998,"usage":{"input_tokens":13,"cache_creation_input_tokens":14847,"cache_read_input_tokens":199691,"output_tokens":1871,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":14847,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":13,"outputTokens":1871,"cacheReadInputTokens":199691,"cacheCreationInputTokens":14847,"webSearchRequests":0,"costUSD":0.23947924999999998,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"15a413fe-eea9-4445-91ad-a2e66798521d"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m3s

**Review Feedback:** The fix saturates the lean correctly but at the wrong value. With `ProximityNear = 80.0`, the formula `2.0 * (1.0 - clampedDist / ProximityNear)` at `clampedDist = 20` evaluates to `2.0 * 0.75 = 1.5 px`, not the spec-required **2 px**.

The denominator still anchors maximum lean at dist=0 (where the original formula returned 2 px). To match "max 2 px at 20 px, 0 px at 80 px+", the interpolation range must be [20, 80] → [2, 0]:

```nim
let clampedDist = max(20.0, closestDist)
let targetLean = 2.0 * (ProximityNear - clampedDist) / (ProximityNear - 20.0)
```

Verification:
- dist ≤ 20 → `2.0 * 60/60 = 2.0 px` ✓  
- dist = 80 → `2.0 * 0/60 = 0.0 px` ✓  
- dist = 50 → `2.0 * 30/60 = 1.0 px` ✓ (linear mid-range)

The `clampedDist = max(20.0, closestDist)` line is correct and should be kept; only the second line needs updating.

**Review Reasoning:** `ProximityNear = 80.0`. Now let me verify the math on the fix.

With the implemented fix:
```nim
let clampedDist = max(20.0, closestDist)
let targetLean = 2.0 * (1.0 - clampedDist / ProximityNear)
```

At `closestDist ≤ 20`: `targetLean = 2.0 * (1.0 - 20.0/80.0) = 2.0 * 0.75 = **1.5 px**`

But the spec requires **2 px at 20 px**. The fix saturates — but at the wrong value (1.5 px, not 2 px). The denominator still uses `ProximityNear` (80), which anchors max lean at dist=0, not dist=20.

The correct formula needs to remap the [20, 80] range to [2, 0]:
```nim
let clampedDist = max(20.0, closestDist)
let targetLean = 2.0 * (ProximityNear - clampedDist) / (ProximityNear - 20.0)
```

Verification:
- dist ≤ 20 → `2.0 * (80-20)/60 = 2.0 px` ✓
- dist = 80 → `2.0 * 0/60 = 0 px` ✓
**Review: Request Changes**

The saturation approach is right (clamping `closestDist` to 20.0) but the formula produces 1.5 px at the saturation point instead of the spec-required 2 px. This happens because the denominator `ProximityNear` (80) anchors the maximum lean at dist=0, not dist=20.

The fix needs to change the second line to remap the [20, 80] distance range to [2, 0] lean:

```nim
let clampedDist = max(20.0, closestDist)
let targetLean = 2.0 * (ProximityNear - clampedDist) / (ProximityNear - 20.0)
```

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 5
- reasoning: Single-line formula fix in src/game.nim — changing the denominator from ProximityNear to (ProximityNear - 20.0) and using (ProximityNear - clampedDist) in the numerator, no multi-file changes or integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0122/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0122/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The fix on `src/game.nim:831-832` clamps `closestDist` to 20.0 and uses `2.0 * (ProximityNear - clampedDist) / (ProximityNear - 20.0)` to correctly interpolate the [20, 80] distance range to [2, 0] px lean, matching the F-03 spec.
```

### Agent Stdout Tail
```text
6","uuid":"25fa5dd0-7912-4c41-adc4-4e17cea83cca"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":60201,"duration_api_ms":59983,"num_turns":9,"result":"Done. The fix on `src/game.nim:831-832` clamps `closestDist` to 20.0 and uses `2.0 * (ProximityNear - clampedDist) / (ProximityNear - 20.0)` to correctly interpolate the [20, 80] distance range to [2, 0] px lean, matching the F-03 spec.","stop_reason":"end_turn","session_id":"1682989a-7279-4c28-940e-bc2ac4f5b036","total_cost_usd":0.21131300000000003,"usage":{"input_tokens":11,"cache_creation_input_tokens":14818,"cache_read_input_tokens":161591,"output_tokens":1514,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":14818,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":11,"outputTokens":1514,"cacheReadInputTokens":161591,"cacheCreationInputTokens":14818,"webSearchRequests":0,"costUSD":0.21131300000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"eaf3b075-3061-4298-bfbd-1c3ad8f13008"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 18s

**Review Reasoning:** The math checks out:

- dist ≤ 20: `2.0 * (80-20)/(80-20) = 2.0 px` ✓
- dist = 80: `2.0 * (80-80)/(80-20) = 0.0 px` ✓
- dist = 50: `2.0 * (80-50)/(80-20) = 1.0 px` ✓

The formula correctly remaps [20, 80] → [2, 0] per spec.
Approved. The second attempt correctly implements the F-03 spec by remapping the distance range [20, 80] to lean [2, 0] px.

## Merge Queue Success
- Summary: Fix proximity lean formula to saturate at 2 px at 20 px distance per F-03 spec. Clamps closestDist to 20.0 and remaps the [20, 80] range to [2, 0] lean so the interpolation is correct (previous formula yielded only 1.5 px at dist=20).\n
### Quality Check Output
```text
Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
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
  [OK] migration from old save without windowPreset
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
- wall_time_seconds: 1492
- coding_wall_seconds: 61
- test_wall_seconds: 20
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 76444

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: underestimated
- brief_summary: Predicted trivial, actual was medium with 1 attempt(s) in 24m52s.
