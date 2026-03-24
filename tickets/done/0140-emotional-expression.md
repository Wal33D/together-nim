**Filename:** 0140-f04c-confetti-particles.md
**Title:** F-04c · Confetti tumble particles on level complete
**Area:** emotional-expression
**Depends:** 0138

## Description

Enhance the level-complete particle burst to emit tumbling confetti rectangles instead of plain particles.

**What to implement:**

1. In `src/systems/particles.nim`, add `angle: float` and `angularVelocity: float` fields to the particle type (or the confetti-specific variant).
2. Add a new emission proc `emitConfetti(pos: Vec2, color: Color)` (or extend `emitCompletion()`) that emits 8–10 particles per call with:
   - Random initial `angularVelocity` in roughly ±4.0 rad/s
   - Character color with a slight white tint
   - Lifetime of `0.8s`, gravity-affected
   - Emission position at the character's bounce apex (top of squash/stretch bounding box), not center
3. During rendering, rotate each confetti particle rect by its `angle` (use **pixie** `Context.rotate` or a manual rotation transform). Update `angle += angularVelocity * dt` each frame.
4. In `src/game.nim`, call `emitConfetti` (not the old `emitCompletion`) per character on level win. Combined burst across 6 characters = 48–60 tumbling confetti pieces.
5. Confetti particles must continue rendering during the fade-out transition for visual continuity.

Use **pixie** (`pixie` library, guzba) for any 2D rendering of rotated rects — already a project dependency.
Use **vmath** (`vmath` library, treeform) for Vec2 as used elsewhere in the particle system.

**Files:** `src/systems/particles.nim`, `src/game.nim`

**Testing:** Complete a level. Verify confetti emits from near the top of each character, individual pieces visibly rotate/tumble as they fall, colors are character-tinted, and confetti persists through the fade-out.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0140-emotional-expression

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change adding rotation fields and a new emission proc to an existing particle system; the pixie rotation rendering for tumbling rects is the main complexity, but the well-structured 328-line particle system reduces integration risk to one attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0140/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0140/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 4 files:

- **`src/systems/particles.nim`**: Added `ConfettiParticle` type with `angle`/`angularVelocity` fields, `confettiParticles` seq on `ParticleSystem`, `emitConfetti` proc (8-10 particles, ±4 rad/s angular velocity, 0.8s lifetime, white-tinted character color, gravity-affected), and confetti update logic in `update`.

- **`src/systems/render_backend.nim`**: Added `drawRotatedFilledRect` that uses boxy's save/translate/rotate/restore transform stack to draw centered rotated rectangles.

- **`src/systems/renderer.nim`**: Added confetti rendering loop after the regular particle system render, drawing each confetti piece as a rotated, alpha-faded rectangle.

- **`src/game.nim`**: Updated `emitCompletionParticles` to call `emitConfetti` with each character's color and visual top position (`drawY`), producing 48-60 tumbling confetti pieces across 6 characters.
```

### Agent Stdout Tail
```text
tered rotated rectangles.\n\n- **`src/systems/renderer.nim`**: Added confetti rendering loop after the regular particle system render, drawing each confetti piece as a rotated, alpha-faded rectangle.\n\n- **`src/game.nim`**: Updated `emitCompletionParticles` to call `emitConfetti` with each character's color and visual top position (`drawY`), producing 48-60 tumbling confetti pieces across 6 characters.","stop_reason":"end_turn","session_id":"ec31cf33-4f37-432c-90bc-0e41e9bb196a","total_cost_usd":1.5981622500000001,"usage":{"input_tokens":40,"cache_creation_input_tokens":61549,"cache_read_input_tokens":1871712,"output_tokens":11097,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":61549,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":40,"outputTokens":11097,"cacheReadInputTokens":1871712,"cacheCreationInputTokens":61549,"webSearchRequests":0,"costUSD":1.5981622500000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"afdfd912-5a01-4095-a0c0-cc5cdc63b260"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m26s

**Review Reasoning:** Let me examine the key parts of the implementation before submitting my verdict.
All key dependencies check out:

- `blendWithWhite` exists at `particles.nim:84` ✓
- `CHAR_COLORS` is a well-established constant used throughout the codebase ✓
- `drawY()` exists on `Character` at `character.nim:231` ✓
- `drawRotatedFilledRect` correctly uses boxy's transform stack (save/translate/rotate/drawRect/restore) ✓
- `rand(2)` in Nim returns `[0, 2]` inclusive → `8 + rand(2)` = 8, 9, or 10 particles ✓
- `ConfettiLife = 0.8`, `angularVelocity: randRange(-4.0, 4.0)`, gravity via `cp.vy += 280.0 * dt` all match spec ✓
- `emitCompletionParticles` now calls `emitConfetti` with `c.drawY()` (visual top) instead of center ✓
- Confetti rendered inside `renderGameplay` — naturally persists beneath any fade-out overlay ✓
- Project conventions followed: PascalCase constants, doc comment inside proc with `##`, minimal implementation ✓
Approved. The implementation correctly satisfies all ticket requirements: `ConfettiParticle` type with `angle`/`angularVelocity` fields, `emitConfetti` proc producing 8–10 particles per character with ±4 rad/s rotation, white-tinted character colors, 0.8s lifetime with gravity, emission from `drawY()` (visual top/bounce apex), rotated rect rendering via boxy's transform stack, and natural persistence through fade-out as part of `renderGameplay`.

## Merge Queue Success
- Summary: Add tumbling confetti particles on level complete: new ConfettiParticle type with angle/angularVelocity, emitConfetti proc (8-10 particles per character, ±4 rad/s rotation, white-tinted character colors, 0.8s lifetime, gravity-affected), rotated rect rendering via boxy transforms, emission from character visual top.\n
### Quality Check Output
```text
duces horizontal acceleration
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
- wall_time_seconds: 1410
- coding_wall_seconds: 249
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 467943

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: accurate
- brief_summary: Predicted medium, actual was medium with 1 attempt(s) in 23m30s.
