---
id: "0181"
title: "Menu ambient particle field"
filename: "0181-menu-ambient-particles.md"
area: menu-ui
---

**Area:** menu-ui

## Context

The menu spec requires ~15 slow-drifting ambient particles across the full screen: warm colors (soft gold, pale pink, light teal), low alpha (0.2–0.4), upward drift (10–20 px/s), and a gentle sine wave on the X axis. These create warmth without distraction.

## Task

In `src/systems/particles.nim`, add an `emitMenuAmbient(particles: var seq[Particle], screenW, screenH: float)` proc:

1. If fewer than 15 menu-ambient particles are alive, emit one new particle:
   - Spawn at random X across full screen width, Y at bottom + small random offset.
   - Velocity: `vy = -(10 + rand(10))` (upward), `vx = 0` (sine-driven separately).
   - Color: randomly choose soft gold `rgba(255, 215, 100, ...)`, pale pink `rgba(255, 180, 180, ...)`, or light teal `rgba(150, 230, 220, ...)` at alpha 0.2–0.4.
   - Life: 4–6 s.
   - Tag particles as `ambient` type so they are not cleared by level transitions.
2. In the ambient particle update, add a sine-wave X oscillation: `x += sin(lifetime_elapsed * 1.5 + phase) * 15 * dt`.
3. Emit these from the menu update loop in `src/game.nim` (or `src/systems/ui.nim` `renderMenu()` — whichever already owns the `menuAtmosphere` update).
4. Render them as small soft circles (radius 2–3) using the Boxy layer in `renderMenu()`, behind UI but above the bouncing characters background.

## Acceptance

- Menu shows ~15 slowly rising colored particles.
- They gently oscillate on X as they rise.
- Alpha is very low — warmth hint only, not distracting.
- Particles respawn continuously; no sudden disappearance.

**Files:** `src/systems/particles.nim`, `src/game.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0181-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Straightforward particle emission proc with well-specified parameters, building on existing particle infrastructure and menuAtmosphere hook in game.nim; two files touched with simple math (sine wave, random color selection), one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0181/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0181/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across 3 files:

- **`src/systems/particles.nim`**: Added `ambient`, `phase`, and `baseAlpha` fields to `Particle`. Added `emitMenuAmbient` proc that maintains ~15 particles with warm colors (gold/pink/teal), alpha 0.2-0.4, upward drift 10-20 px/s, life 4-6s. Added sine-wave X oscillation (`sin(elapsed * 1.5 + phase) * 15 * dt`) in `update` for ambient particles, with gravity/friction skipped.
- **`src/game.nim`**: Added `emitMenuAmbient` and `particles.update` calls in the menu state update loop.
- **`src/systems/renderer.nim`**: Added ambient particle rendering in `renderMenu` with proper alpha using `baseAlpha * lifeRatio`, positioned above background characters but behind UI.
```

### Agent Stdout Tail
```text
ation (`sin(elapsed * 1.5 + phase) * 15 * dt`) in `update` for ambient particles, with gravity/friction skipped.\n- **`src/game.nim`**: Added `emitMenuAmbient` and `particles.update` calls in the menu state update loop.\n- **`src/systems/renderer.nim`**: Added ambient particle rendering in `renderMenu` with proper alpha using `baseAlpha * lifeRatio`, positioned above background characters but behind UI.","stop_reason":"end_turn","session_id":"76f40891-fbb3-4f1e-a99d-df62859af531","total_cost_usd":1.4878467499999999,"usage":{"input_tokens":32,"cache_creation_input_tokens":54823,"cache_read_input_tokens":1368736,"output_tokens":18427,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":54823,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":32,"outputTokens":18427,"cacheReadInputTokens":1368736,"cacheCreationInputTokens":54823,"webSearchRequests":0,"costUSD":1.4878467499999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"49217c59-9c0a-4584-9ae7-8c7192f9584f"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 2m12s

**Review Reasoning:** Let me read the relevant source files to verify the implementation against the requirements.
The blend mode concern I had is actually resolved — `BlendMode_Blend` is set at line 66 before all the alpha-composite rendering (including the ambient particle loop at lines 79-88), so particles will render correctly with alpha.

Let me do one final check on the `Particle` struct to confirm `fadeTime` exists:
`fadeTime` exists at line 17. All fields are properly accounted for.

**Review summary:**

- ✅ `ambient`, `phase`, `baseAlpha` fields added to `Particle` struct
- ✅ `emitMenuAmbient` emits one particle per call, capped at 15 alive
- ✅ Spawn position: `rand(screenW)` x, `screenH + randRange(0, 10)` y
- ✅ Velocity: `vy = -(10 + rand(10))`, `vx = 0`
- ✅ Colors match spec exactly: gold `(255,215,100)`, pink `(255,180,180)`, teal `(150,230,220)`
- ✅ `baseAlpha: 0.2 + rand(0.2)` → range `[0.2, 0.4)`
- ✅ Life `4.0 + rand(2.0)` → `[4, 6)` seconds
- ✅ `gravityScale: 0.0` — gravity/friction skipped for ambient particles
- ✅ Sine-wave oscillation: `x += sin(elapsed * 1.5 + phase) * 15.0 * dt`
- ✅ Emitted and updated in `menu` state in `game.nim`
- ✅ Rendered in `renderMenu` within the existing `BlendMode_Blend` block (line 66 sets it, line 90 resets it), positioned after background chars but before blend mode reset
- ✅ Fade-out via `lifeRatio` (alpha → 0 as particle dies, no sudden disappearance)
Approved. The implementation is clean and correctly satisfies all ticket requirements.

## Merge Queue Success
- Summary: Added emitMenuAmbient proc to particles.nim maintaining ~15 slow-rising ambient particles with warm colors (soft gold, pale pink, light teal), low alpha (0.2-0.4), upward drift (10-20 px/s), and sine-wave X oscillation. Particles are tagged as ambient with custom baseAlpha for proper rendering. Emit/update called from menu state in game.nim, rendered in renderer.nim's renderMenu after background characters.\n
### Quality Check Output
```text
trigger for non-Pip character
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
- wall_time_seconds: 591
- coding_wall_seconds: 365
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 459326

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: accurate
- brief_summary: Predicted easy, actual was easy with 1 attempt(s) in 9m51s.
