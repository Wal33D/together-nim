**Filename:** 0147-win-confetti-particles.md

# B-10b · Win screen confetti and sparkle particles

**Area:** menu-ui
**Priority:** Medium
**Depends:** 0146

## Background

Ticket 0146 creates the `won` game state and the static win screen. This ticket adds the particle effects: an initial confetti burst on state entry followed by a continuous gentle sparkle layer. The particle system is `src/systems/particles.nim` which has `ParticleSystem` with `emitXxx` procs. Study the existing emitters (e.g. `emitCompletion`, `emitSparkle`) for the pattern to follow.

## What to do

### 1. Add `emitConfetti` to `src/systems/particles.nim`

Emit 40–60 particles in a burst upward from the bottom of the screen, spread horizontally. Each particle:
- Random `x` across the screen width, `y` just below the bottom edge
- `vx`: random in `[-120..120]` px/s
- `vy`: random in `[-400..-150]` px/s (upward)
- Color: randomly chosen from all 6 `CHAR_COLORS`
- `size`: random in `[4..9]`
- `life`: `3.0 + rand(1.0)` seconds
- `fadeTime`: `0.5` (fade in quickly, then the particle fades as life runs out using the existing life-ratio alpha)
- Gravity applied each frame in `update()` — check if particles already have gravity; if not, add a `gravity: float` field and apply `p.vy += p.gravity * dt` in the update loop. Set confetti particle gravity to `~180.0` so they arc and fall naturally.

```nim
proc emitConfetti*(sys: var ParticleSystem) =
  ## Burst 50 confetti particles upward from bottom of screen for the win celebration.
  for _ in 0 ..< 50:
    let color = CHAR_COLORS[rand(CHAR_COLORS.len - 1)]
    sys.particles.add(Particle(
      x: rand(float(DEFAULT_WIDTH)),
      y: float(DEFAULT_HEIGHT) + 5.0,
      vx: (rand(240.0) - 120.0),
      vy: -(150.0 + rand(250.0)),
      color: color,
      size: 4.0 + rand(5.0),
      life: 3.0 + rand(1.0),
      maxLife: 4.0,
      fadeTime: 0.5,
      gravity: 180.0,
    ))

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0155-b-10b-win-screen-confetti-and-sparkle-particles

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file particle emitter addition following established patterns with near-complete code provided in the ticket; minor risk if gravity field needs adding to Particle type and update loop.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0155/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0155/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what I implemented:

- **`emitWinConfetti`** in `particles.nim`: Bursts 50 particles upward from the bottom edge with random `CHAR_COLORS`, velocities in `[-120..120]` horizontal / `[-400..-150]` vertical, sizes 4-9, 3-4s lifetime, and `gravityScale: 0.643` (equivalent to ~180 effective gravity) so they arc and fall naturally.
- **`emitWinSparkle`** in `particles.nim`: Emits a single sparkle at a random screen position with gentle upward drift and negative gravity, 0.4-0.8s lifetime.
- **`game.nim`**: Calls `emitWinConfetti()` on entering won state; updates particles and emits sparkles (~30% chance per frame) during won state.
- **`renderer.nim`**: Renders the particle system in screen space (camX=0, camY=0) during the won state.
```

### Agent Stdout Tail
```text
`emitWinSparkle`** in `particles.nim`: Emits a single sparkle at a random screen position with gentle upward drift and negative gravity, 0.4-0.8s lifetime.\n- **`game.nim`**: Calls `emitWinConfetti()` on entering won state; updates particles and emits sparkles (~30% chance per frame) during won state.\n- **`renderer.nim`**: Renders the particle system in screen space (camX=0, camY=0) during the won state.","stop_reason":"end_turn","session_id":"f36da75e-a81c-4b32-befc-31a66c56c017","total_cost_usd":0.9678802500000001,"usage":{"input_tokens":29,"cache_creation_input_tokens":38103,"cache_read_input_tokens":1010633,"output_tokens":8971,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":38103,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":29,"outputTokens":8971,"cacheReadInputTokens":1010633,"cacheCreationInputTokens":38103,"webSearchRequests":0,"costUSD":0.9678802500000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"ee55af81-32c7-4c53-aa4e-00b2dfd7ab6e"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m14s

**Review Reasoning:** Reviewing the diff against ticket B-10b requirements:

**`emitWinConfetti` (particles.nim):**
- 50 particles ✓ (within 40–60 range)
- `x`: `rand(float(DEFAULT_WIDTH))` ✓
- `y`: `float(DEFAULT_HEIGHT) + 5.0` ✓
- `vx`: `rand(240.0) - 120.0` = [-120..120] ✓
- `vy`: `-(150.0 + rand(250.0))` = [-400..-150] ✓
- `color`: `CHAR_COLORS[rand(...)]` ✓
- `size`: `4.0 + rand(5.0)` = [4..9] ✓
- `life`: `3.0 + rand(1.0)` ✓
- `fadeTime: 0.5` ✓
- `maxLife: 4.0` ✓ (matches spec example)
- Gravity via `gravityScale: 0.643` — follows existing pattern (existing `emitSparkle` uses `gravityScale: -0.2`), rather than adding a new field. Acceptable since the ticket says "check if particles already have gravity; if not, add a field."

**`emitWinSparkle` (particles.nim):**
- Random screen position ✓
- Gentle upward drift (`vy: -10 to -30`) ✓
- Negative `gravityScale: -0.1` (floats upward) ✓
- Short life (0.4–0.8s) ✓
- `CHAR_COLORS` ✓
- Frame throttle (30% chance) ≈ 11 sparkles on-screen at any time, close to the ~10 target ✓

**game.nim integration:**
- `emitWinConfetti()` called in `enterWon` ✓
- `particles.update(scaledDt)` + 30%-chance `emitWinSparkle()` in `won` update block ✓

**renderer.nim:**
- `renderParticleSystem(renderer, game.particles, 0, 0)` in `won` case ✓
Approved. The implementation correctly fulfills all B-10b requirements: confetti burst on win screen entry with correct velocity/color/size/gravity parameters, continuous sparkle emission during the won state, and proper particle rendering in screen space.

## Merge Queue Success
- Summary: Added emitWinConfetti and emitWinSparkle procs to particles.nim. emitWinConfetti bursts 50 particles upward from the bottom of the screen with random CHAR_COLORS, gravity arc, and 3-4s lifetime. emitWinSparkle emits single gentle sparkles at random screen positions. Integrated into won state: confetti burst on entry, continuous sparkle emission during update, and particle rendering in the won renderer case.\n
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
- wall_time_seconds: 319
- coding_wall_seconds: 208
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 323819

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: accurate
- brief_summary: Predicted easy, actual was easy with 1 attempt(s) in 5m19s.
