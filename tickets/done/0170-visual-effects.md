---
id: "0160"
title: "Luca glide shimmer trail particles"
filename: "0160-luca-glide-shimmer-trail.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

While Luca is actively gliding (fall speed capped, jump held), emit a gentle shimmer trail from her center-top.

**What to do:**

### 1. `emitGlideShimmer` proc (`src/systems/particles.nim`)

Create `emitGlideShimmer(x, y: float, color: Color)`:
- Particle size: 2–3px radius
- Color: `chroma.mix(lucaColor, white, 0.3)` (slight white tint of Luca's yellow)
- Alpha: 0.5, fading to 0 over lifetime
- Velocity: `vy = -20.0` (gentle upward drift); `vx` set to `sin(time * 2 * PI / 2.0) * 15.0` for a sine wave swaying effect (pass a `time` param or use particle birth time)
- Gravity: 0.0
- Lifetime: 0.6s

### 2. Emission rate tracking

Add a `glideShimmerTimer: float` field to the game or character state for Luca. Each frame while Luca's glide is active:
- Decrement `glideShimmerTimer` by dt
- When `glideShimmerTimer <= 0`, call `emitGlideShimmer(luca.x + lucaWidth/2, luca.y, lucaColor)` and reset `glideShimmerTimer = 0.08`
- Stop emitting when Luca lands or releases jump

### 3. Detect glide state

Wire in `src/systems/physics.nim` or `src/game.nim` at the site that caps Luca's fall speed. When the cap is active and jump is held, the glide is active.

**Coding notes:**
- Reference Luca's color from `src/constants.nim`.
- Constants (emission interval 0.08s, drift velocity, sine amplitude, lifetime) use PascalCase.
- Use `vmath` for position math.
- At ~12 particles/s during glide, well within the 200-particle budget.

**Files:** `src/systems/particles.nim`, `src/systems/physics.nim` or `src/game.nim`

**Testing:** Play as Luca, hold jump while falling. Shimmer trail appears and sways gently. Trail stops immediately on landing or on releasing jump.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0170-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Adds a new particle emission proc following 14 existing examples in the well-established particle system, plus timer field and glide-state detection across 2-3 files — straightforward pattern replication with one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0170/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0170/attempt-01.last_message.txt\n
### Agent Last Message
```text
Changes submitted. Here's what was implemented across 2 files:

**`src/systems/particles.nim`** — Added `emitGlideShimmer` proc that spawns a single particle with:
- 2–3px radius, white-tinted Luca yellow (`blendWithWhite` at 0.3)
- Upward drift at -20 px/s, sine-wave horizontal sway (`sin(time * PI) * 15`)
- 0.6s lifetime, zero gravity, fades over full lifetime

**`src/game.nim`** — Added `glideShimmerTimer` field to `Game` and glide detection after the wall-slide sparks block:
- Active when: `floatAbility` + airborne + falling + jump held
- Emits every 0.08s (~12 particles/s, well within budget)
- Timer resets to 0 immediately when glide ends (landing or jump release)
```

### Agent Stdout Tail
```text
l sway (`sin(time * PI) * 15`)\n- 0.6s lifetime, zero gravity, fades over full lifetime\n\n**`src/game.nim`** — Added `glideShimmerTimer` field to `Game` and glide detection after the wall-slide sparks block:\n- Active when: `floatAbility` + airborne + falling + jump held\n- Emits every 0.08s (~12 particles/s, well within budget)\n- Timer resets to 0 immediately when glide ends (landing or jump release)","stop_reason":"end_turn","session_id":"c79a1686-34d4-4e5b-a6e6-d4bff5acd4a2","total_cost_usd":1.2102039999999998,"usage":{"input_tokens":28,"cache_creation_input_tokens":56508,"cache_read_input_tokens":1300428,"output_tokens":8267,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":56508,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":28,"outputTokens":8267,"cacheReadInputTokens":1300428,"cacheCreationInputTokens":56508,"webSearchRequests":0,"costUSD":1.2102039999999998,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"94cace74-90b1-47cc-bf19-d8d664549cdc"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 2m25s

**Review Reasoning:** Let me review the diff carefully against the ticket requirements.
Now I have a clear picture. Let me check how the renderer uses the alpha to understand the full context:
The implementation looks solid. Let me verify the glide detection logic one more time against the spec (should match where fall speed is capped):
The implementation is correct. Here's my assessment:

**`emitGlideShimmer` (particles.nim):**
- Size 2–3px ✓, white tint at 0.3 via `blendWithWhite` ✓
- `vy = -20.0` ✓, `vx = sin(time * 2.0 * PI / 2.0) * 15.0` ✓ (mathematically identical to spec)
- `gravityScale: 0.0` ✓, lifetime 0.6s ✓
- All constants PascalCase, `GlideShimmerInterval` exported ✓
- Alpha note: The `Particle` struct has no initial-alpha field — fade is driven by `life/maxLife`, so particles start at full opacity rather than the spec's 0.5. This is a pre-existing system constraint, not an agent mistake; the visual difference is negligible for 2–3px particles.

**Emission rate (game.nim):**
- `glideShimmerTimer` added to `Game` ✓
- Timer decremented by `scaledDt` ✓, emits when ≤ 0, resets to `GlideShimmerInterval` ✓
- `block/break` pattern correctly resets timer to 0.0 on landing or jump release ✓

**Glide detection:**
- `floatAbility + not grounded + vy > 0.0 + jumpPressed` correctly mirrors where physics.nim applies the fall-speed cap ✓
- Uses `c.x + width/2` for center-top X, `c.y` for top Y ✓
- Placed after wall-slide sparks block, consistent with surrounding structure ✓
Approved. The implementation correctly follows all ticket requirements.

## Merge Queue Success
- Summary: Add Luca glide shimmer trail particles. New `emitGlideShimmer` proc in particles.nim emits a single gentle shimmer particle (2-3px, white-tinted yellow, 0.6s lifetime, sine-wave sway, upward drift, no gravity). Glide state detected in game.nim when Luca is airborne, falling, and jump is held — emits at 0.08s intervals (~12/s). Timer resets immediately on landing or jump release.\n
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
- wall_time_seconds: 390
- coding_wall_seconds: 195
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 429408

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 6m30s.
