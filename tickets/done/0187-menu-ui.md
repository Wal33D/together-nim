---
id: "0187"
title: "Landing squash ease-out-elastic recovery via tween"
filename: "0187-landing-squash-elastic-recovery.md"
area: menu-ui
---

**Area:** menu-ui

## Context

`triggerLanding()` in `src/entities/character.nim` sets squash values correctly (proportional to fall velocity), but recovery uses simple exponential decay (`8.0 * dt`). The spec requires an `easeOutElastic` tween over 0.15 s for the landing recovery to feel punchy and alive.

## Task

In `src/entities/character.nim`:

1. Add a small `TweenPool` field to `Character` (4 slots is enough):
   ```nim
   squashPool*: TweenPool

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0187-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in character.nim replacing exponential decay with an existing TweenPool/easeOutElastic infrastructure — all building blocks (TweenPool, easeOutElastic, squash fields) are already implemented, just needs wiring.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0187/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0187/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The change replaces the simple exponential decay (`8.0 * dt`) in landing squash recovery with an `easeOutElastic` tween over 0.15s:

- **3 new fields** on `Character`: `squashRecoveryT` (tween progress), `squashXOrigin`/`squashYOrigin` (start values)
- **`triggerLanding`**: stores origin squash values and activates the tween (`squashRecoveryT = 0.0`)
- **`updateAnimation`**: when tween is active, computes eased recovery via `easeOutElastic`; falls back to exponential decay for non-landing recovery (jumps, celebrations)

Used inline tween state instead of `TweenPool` because `Character` is a value type and Nim closures can't safely capture `var` parameters across frames.
```

### Agent Stdout Tail
```text
: stores origin squash values and activates the tween (`squashRecoveryT = 0.0`)\n- **`updateAnimation`**: when tween is active, computes eased recovery via `easeOutElastic`; falls back to exponential decay for non-landing recovery (jumps, celebrations)\n\nUsed inline tween state instead of `TweenPool` because `Character` is a value type and Nim closures can't safely capture `var` parameters across frames.","stop_reason":"end_turn","session_id":"dc61e9a3-af18-4a08-b29a-293bc391e138","total_cost_usd":0.8638607499999998,"usage":{"input_tokens":24,"cache_creation_input_tokens":35161,"cache_read_input_tokens":711569,"output_tokens":11528,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":35161,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":24,"outputTokens":11528,"cacheReadInputTokens":711569,"cacheCreationInputTokens":35161,"webSearchRequests":0,"costUSD":0.8638607499999998,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"e0961742-c9f1-4f8a-94f9-c78f829c972d"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m4s

**Review Reasoning:** I'll review the diff against the ticket requirements before calling `submit_review`.
## Review

**Core requirement**: `easeOutElastic` over 0.15s for landing recovery — **correctly implemented**.

**Spec deviation**: The ticket specifies a `squashPool*: TweenPool` field, but the agent used inline tween state (`squashRecoveryT`, `squashXOrigin`, `squashYOrigin`) instead. The agent's reasoning is valid — `Character` is a Nim value type, and `TweenPool` relies on closures that can't safely capture `var` parameters across frames. The inline approach is simpler and better suited to the architecture.

**Implementation correctness**:
- `squashRecoveryT = -1.0` = inactive; `>= 0.0` = active — correct sentinel
- Advances by `dt / 0.15` — correct 0.15s duration
- Interpolation `origin + (1.0 - origin) * easeOutElastic(t)` — correct; elastic overshoot is intentional and desirable for punchiness
- Snaps to `(1.0, 1.0)` and deactivates at `t >= 1.0` — clean termination
- Non-landing squash (jumps, celebrations) retains exponential decay — correct fallback
- `newCharacter` initializes `squashRecoveryT = -1.0`, origins `= 1.0` — correct
- `../systems/animation` import added for `easeOutElastic` — correct
**Approved.** The implementation correctly delivers the elastic landing recovery using inline tween state instead of `TweenPool`. The deviation from the spec is technically justified by Nim's value-type semantics — closures in `TweenPool` can't safely capture `var Character` across frames. The result is simpler, equally correct, and produces the punchy spring-back feel the ticket requires.

## Merge Queue Success
- Summary: Replace exponential decay landing squash recovery with easeOutElastic tween over 0.15s in character.nim. Adds inline tween state fields (squashRecoveryT, squashXOrigin, squashYOrigin) to Character and uses easeOutElastic from the animation module for punchy spring-back recovery. Non-landing squash recovery (jumps, celebrations) retains exponential decay.\n
### Quality Check Output
```text
rip fullscreen false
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
  [OK] defaultSave has highestCompletedLevel of -1
  [OK] saveHighestLevel persists level
  [OK] saveHighestLevel only increases
  [OK] migration from old save without highestCompletedLevel
  [OK] saveLevelProgress persists deaths and play time
  [OK] saveLevelProgress updates highest level only when higher
  [OK] writeSave creates directory if missing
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
- wall_time_seconds: 388
- coding_wall_seconds: 283
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 248552

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: accurate
- brief_summary: Predicted easy, actual was easy with 1 attempt(s) in 6m28s.
