---
id: "0159"
title: "Pip double-jump expanding ring effect"
filename: "0159-pip-double-jump-ring.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

On Pip's mid-air double jump, add an expanding ring particle at her feet and a brief white body flash — layered on top of the existing `emitDoubleJump()` burst (C-03, complete).

**What to do:**

### 1. `emitDoubleJumpRing` proc (`src/systems/particles.nim`)

Create `emitDoubleJumpRing(x, y: float, size: float, color: Color)` using the existing ring particle type (same path as `emitSwitchRing`):
- Ring starts at `size` (Pip's body width ≈ 24px)
- Expands to `3 * size` over lifetime
- Lifetime: 0.25s
- Alpha fades from 0.6 to 0 over lifetime
- Color: Pip's character color (from `src/constants.nim`)

### 2. Pip body flash (`src/systems/renderer.nim`)

Add a `pipFlashTimer: float` field (or a general `charFlashTimer: array[NumChars, float]`) to the renderer or game state. When a double-jump fires for Pip:
- Set `pipFlashTimer = 0.15` (total flash duration)
- In the renderer, when drawing Pip and `pipFlashTimer > 0.05`, draw Pip's body at full white (alpha 1.0 white overlay)
- When `pipFlashTimer <= 0.05`, lerp back to normal color over the remaining 0.05s
- Decrement `pipFlashTimer` by dt each frame; clamp to 0

### 3. Wire the trigger (`src/game.nim`)

At the site where Pip's double-jump activates, call both `emitDoubleJump()` (already exists) and `emitDoubleJumpRing(x, y, PipBodyWidth, pipColor)`.
Also set `pipFlashTimer` to trigger the body flash.

**Coding notes:**
- Do not hardcode Pip's color — reference `src/constants.nim`.
- Constants (ring start/end scale, lifetime, flash duration) use PascalCase.

**Files:** `src/systems/particles.nim`, `src/systems/renderer.nim`, `src/game.nim`

**Testing:** Play as Pip, double-jump mid-air. Verify: expanding pink ring at feet + particle burst (from C-03) + brief white body flash. No ring or flash on ground jump.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0169-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change but all follow established patterns (ring particle reuses emitSwitchRing, flash is a simple timer/lerp, wiring adds calls at existing trigger site), one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0169/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0169/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 3 files:

- **`src/systems/particles.nim`**: Added `scaleRange` and `startAlpha` fields to `RingParticle`. Created `emitDoubleJumpRing` that spawns a ring expanding from `size` to `3×size` over 0.25s with alpha fading from 0.6→0.
- **`src/game.nim`**: Added `charFlashTimers: array[6, float]` to `Game`. At the double-jump trigger site, calls `emitDoubleJumpRing` and sets the flash timer to 0.15s. Flash timers decrement each frame.
- **`src/systems/renderer.nim`**: Updated ring rendering to use per-ring `scaleRange`/`startAlpha`. Added white body flash overlay: full white when timer > 0.05s, lerps to transparent over the final 0.05s.
```

### Agent Stdout Tail
```text
**`src/game.nim`**: Added `charFlashTimers: array[6, float]` to `Game`. At the double-jump trigger site, calls `emitDoubleJumpRing` and sets the flash timer to 0.15s. Flash timers decrement each frame.\n- **`src/systems/renderer.nim`**: Updated ring rendering to use per-ring `scaleRange`/`startAlpha`. Added white body flash overlay: full white when timer > 0.05s, lerps to transparent over the final 0.05s.","stop_reason":"end_turn","session_id":"a6620c15-188b-4482-bbb4-28dcfc60eab1","total_cost_usd":1.0755510000000001,"usage":{"input_tokens":31,"cache_creation_input_tokens":45694,"cache_read_input_tokens":1137267,"output_tokens":8847,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":45694,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":31,"outputTokens":8847,"cacheReadInputTokens":1137267,"cacheCreationInputTokens":45694,"webSearchRequests":0,"costUSD":1.0755510000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"74e75ef7-79af-4ab7-8910-0b6b2354bfa4"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m5s

**Review Reasoning:** Let me review the diff carefully against the ticket requirements.
`CHAR_WIDTH = 24` — matches the ticket's "Pip's body width ≈ 24px" ✓

**Review summary:**

**`particles.nim`** — `emitDoubleJumpRing` is correctly implemented:
- `baseW/baseH: size`, expands to `3×size` via `scaleRange: 2.0` (since `scale = 1.0 + 2.0 * progress = 3.0` at end) ✓
- Lifetime `DoubleJumpRingLife = 0.25` ✓
- Alpha from 0.6→0 via `startAlpha: 0.6` ✓
- `emitSwitchRing` backward compat preserved with `scaleRange: 1.0, startAlpha: 1.0` giving identical old behavior ✓

**`game.nim`** — trigger site wiring is correct:
- `charFlashTimers: array[6, float]` added ✓
- `CharFlashDuration = 0.15` (PascalCase) ✓
- Both `emitDoubleJump()` and `emitDoubleJumpRing()` called at double-jump activation ✓
- `float(CHAR_WIDTH)` references `constants.nim` constant (= 24) ✓
- Flash timers decrement by `scaledDt`, clamped to 0 ✓

**`renderer.nim`** — flash logic is correct:
- `CharFlashFadeThreshold = 0.05` (PascalCase) ✓
- Full white when `flashTimer > 0.05`, lerp back when `<= 0.05` ✓
- Handles both rotated and non-rotated drawing paths ✓
- Blend mode set/restored correctly ✓
Approved. All three ticket requirements are correctly implemented, constants follow PascalCase conventions, Pip's color is sourced from `CHAR_COLORS` via `constants.nim`, and the `emitSwitchRing` backward compatibility is maintained.

## Merge Queue Failure
- Summary: Add expanding ring particle and white body flash on Pip's double-jump. New emitDoubleJumpRing proc creates a ring expanding from body width to 3x over 0.25s with alpha fading from 0.6→0. Per-character charFlashTimers array drives a white overlay (full white for 0.1s, lerp back over 0.05s). Both effects fire alongside the existing emitDoubleJump burst at the double-jump trigger site in game.nim. Extended RingParticle with scaleRange and startAlpha fields to support both switch ring and double-jump ring rendering.\n
### Merge Output
```text
Auto-merging src/game.nim
CONFLICT (content): Merge conflict in src/game.nim
Auto-merging src/systems/particles.nim
Auto-merging src/systems/renderer.nim
Automatic merge failed; fix conflicts and then commit the result.
```

## Metrics
- wall_time_seconds: 893
- coding_wall_seconds: 227
- test_wall_seconds: 0
- attempt_count: 1
- outcome: reopened
- failure_reason: merge_conflict
- model: claude-opus-4-6
- stdout_bytes: 481031

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted medium, actual was hard with 1 attempt(s) in 14m53s.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change following established patterns (ring particle reuses emitSwitchRing, flash is timer/lerp), but extending RingParticle with new fields requires backward-compat care and game.nim is a high-contention file with merge conflict risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0169/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0169/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Three files changed:

- **`src/systems/particles.nim`**: Extended `RingParticle` with `scaleRange` and `startAlpha` fields. Added `emitDoubleJumpRing` proc (ring expands from `size` to `3×size` over 0.25s, alpha 0.6→0). `emitSwitchRing` preserved with `scaleRange: 1.0, startAlpha: 1.0`.
- **`src/game.nim`**: Added `charFlashTimers: array[6, float]` to `Game`. `emitJumpParticles` now calls `emitDoubleJumpRing` and sets flash timer on Pip's double-jump. Flash timers decrement by `scaledDt` each frame.
- **`src/systems/renderer.nim`**: Ring rendering uses per-ring `scaleRange`/`startAlpha`. Added white body flash overlay after character draw: full white when timer > 0.05s, lerps to transparent over final 0.05s.
```

### Agent Stdout Tail
```text
Added `charFlashTimers: array[6, float]` to `Game`. `emitJumpParticles` now calls `emitDoubleJumpRing` and sets flash timer on Pip's double-jump. Flash timers decrement by `scaledDt` each frame.\n- **`src/systems/renderer.nim`**: Ring rendering uses per-ring `scaleRange`/`startAlpha`. Added white body flash overlay after character draw: full white when timer > 0.05s, lerps to transparent over final 0.05s.","stop_reason":"end_turn","session_id":"6abe25fd-ce05-4839-9a6c-0a8ea2aa460c","total_cost_usd":1.1836530000000003,"usage":{"input_tokens":36,"cache_creation_input_tokens":45626,"cache_read_input_tokens":1362721,"output_tokens":8678,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":45626,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":36,"outputTokens":8678,"cacheReadInputTokens":1362721,"cacheCreationInputTokens":45626,"webSearchRequests":0,"costUSD":1.1836530000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"f8915b3c-f5ca-4a84-9a44-eb3873f262a0"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m2s

**Review Reasoning:** Reviewing the diff against the ticket requirements:

**`particles.nim`**
- `scaleRange: 2.0` → `scale = 1.0 + 2.0 * progress = 3.0` at end → ring expands to `3 * size` ✓
- `DoubleJumpRingLife = 0.25` ✓
- `startAlpha: 0.6`, fades to 0 ✓
- `emitSwitchRing` backward compat: `scaleRange: 1.0, startAlpha: 1.0` → identical old behavior ✓
- `DoubleJumpRingLife` in PascalCase ✓

**`game.nim`**
- `charFlashTimers: array[6, float]` added ✓
- `CharFlashDuration = 0.15` in PascalCase ✓
- Both `emitDoubleJump()` and `emitDoubleJumpRing()` called at double-jump site ✓
- `float(CHAR_WIDTH)` references `constants.nim` (≈24px) — no hardcoding ✓
- Flash timers decrement by `scaledDt`, clamped to 0 ✓
- Double-jump condition `c.ability == doubleJump` means only Pip triggers this in practice ✓

**`renderer.nim`**
- `CharFlashFadeThreshold = 0.05` in PascalCase ✓
- `flashTimer > 0.05` → `flashAlpha = 1.0` (full white overlay) ✓
- `flashTimer <= 0.05` → `flashAlpha = flashTimer / 0.05` (lerp from 1.0→0.0 over 0.05s) ✓
- Both rotated and non-rotated draw paths handled ✓
- Blend mode set/restored correctly ✓
- Ring rendering updated: `scale = 1.0 + scaleRange * progress` and `alpha *= startAlpha` ✓
Approved. All three ticket requirements are correctly implemented, constants follow PascalCase, Pip's color is sourced from `CHAR_COLORS` via `constants.nim`, `emitSwitchRing` backward compatibility is maintained, and the merge conflict was resolved cleanly.

## Merge Queue Success
- Summary: Add expanding ring particle and white body flash on Pip's double-jump. New emitDoubleJumpRing proc creates a ring expanding from body width to 3x over 0.25s with alpha fading from 0.6→0. Per-character charFlashTimers array drives a white overlay (full white for 0.1s, lerp back over 0.05s). Extended RingParticle with scaleRange and startAlpha fields for backward-compatible rendering of both switch ring and double-jump ring.\n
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
- wall_time_seconds: 491
- coding_wall_seconds: 196
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 505937

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 8m11s.
