# Idle personality animations

**Area:** emotional-expression

Each character plays a unique fidget animation after being idle for >2 seconds.

## What exists

`src/entities/character.nim` has `idleTimer: float` (incremented each frame) and `idleSway()` (gentle sine oscillation when grounded and slow). All characters use the same idle behavior — no per-character personality fidgets.

`squashX`, `squashY` fields drive squash/stretch deformation in the renderer.

## What to do

**Add field to `Character`:**
- `idleFidgetTimer: float` — initialized to `character index * 0.5` in `newCharacter()` so characters don't all fidget at the same moment.

**In `updateAnimation()` in `src/entities/character.nim`,** when `idleTimer > 2.0`, apply per-ability fidget logic:

- **Pip (doubleJump):** small bounce — every 3s, set `squashY = 0.9`, let the existing squash recovery lerp it back. Purely visual, no position change.
- **Luca (floatAbility):** dreamy side-sway — add `2.0 * sin(idleTimer * 1.5)` px horizontal offset stored in a new `idleOffsetX: float` field (applied in renderer, not physics).
- **Bruno (heavy):** weight shift — `squashX` oscillates between 0.97 and 1.03 over a 4s period using `sin(idleTimer * PI / 2.0) * 0.03`.
- **Cara (wallJump):** look-around — store a `lookDir: int` field cycling -1 → +1 → 0 every 1s; the renderer uses this to override pupil offset if faces (ticket 0066) are implemented.
- **Felix (coyoteTime):** slow blink — every 5s, set a `blinking: bool = true` for 0.2s, then clear it. The renderer skips eye rendering when `blinking = true`.
- **Ivy (gracefulFall):** breathing — `squashY` oscillates ±0.02 on a 3s sine period.

**Stagger:** set `idleFidgetTimer = characterIndexInLevel * 0.5` when loading a level (in `newCharacter()` or `loadLevel()`).

**Reset:** all fidget state resets to default when `idleTimer` resets to 0 (on any input/movement).

**Files:** `src/entities/character.nim` (new fields + fidget logic), `src/systems/renderer.nim` (apply `idleOffsetX`, skip eyes when `blinking`, use `lookDir` for pupils if F-01 done)

## Testing

Let all 6 characters sit idle for 5+ seconds. Each should exhibit a distinct behavior. After moving a character, its fidget should stop immediately (idleTimer resets). `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0067-idle-personality-animations

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Well-specified two-file change adding 6 per-character fidget behaviors with clear formulas, plus renderer integration for visual offsets/blink/lookDir — moderate logic spread but low integration risk, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0067-idle-personality-animations/.scriptorium/logs/0067/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0067-idle-personality-animations/.scriptorium/logs/0067/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across 3 files:

- **`src/entities/character.nim`**: Added 5 new fields (`idleFidgetTimer`, `idleOffsetX`, `lookDir`, `blinking`, `blinkTimer`), idle timer reset logic on input/movement, and per-ability fidget logic in `updateAnimation()` — Pip bounces, Luca sways, Bruno shifts weight, Cara looks around, Felix blinks, Ivy breathes.
- **`src/game.nim`**: Set `idleFidgetTimer = i * 0.5` in `loadLevel()` to stagger fidgets.
- **`src/systems/renderer.nim`**: Apply `idleOffsetX` to draw position, skip eye rendering when `blinking`, use `lookDir` to override pupil offset.

All tests pass.
```

### Agent Stdout Tail
```text
input/movement, and per-ability fidget logic in `updateAnimation()` — Pip bounces, Luca sways, Bruno shifts weight, Cara looks around, Felix blinks, Ivy breathes.\n- **`src/game.nim`**: Set `idleFidgetTimer = i * 0.5` in `loadLevel()` to stagger fidgets.\n- **`src/systems/renderer.nim`**: Apply `idleOffsetX` to draw position, skip eye rendering when `blinking`, use `lookDir` to override pupil offset.\n\nAll tests pass.","stop_reason":"end_turn","session_id":"745be436-dbbc-4462-a751-019a3154ee48","total_cost_usd":0.98105925,"usage":{"input_tokens":24,"cache_creation_input_tokens":45873,"cache_read_input_tokens":831766,"output_tokens":11134,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":45873,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":24,"outputTokens":11134,"cacheReadInputTokens":831766,"cacheCreationInputTokens":45873,"webSearchRequests":0,"costUSD":0.98105925,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"f453a7a9-9e80-4b4f-9e15-d51c257b5dfd"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 40s

## Merge Queue Success
- Summary: Added per-character idle personality fidget animations. Each of the 6 characters has a unique fidget behavior after 2s idle: Pip bounces (squashY impulse every 3s), Luca sways horizontally (sine offset), Bruno shifts weight (squashX oscillation), Cara looks around (lookDir cycling), Felix blinks slowly (eyes hidden every 5s for 0.2s), and Ivy breathes (squashY oscillation). Fidgets are staggered by character index and reset on any input/movement. Renderer updated to apply idleOffsetX, skip eye rendering when blinking, and use lookDir for pupil offset.\n
### Quality Check Output
```text
 characters are pushed apart horizontally
  [OK] character lands on top of another character
  [OK] dying characters are skipped in collision
  [OK] respawning characters are skipped in collision

[Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns fullscreen false
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip fullscreen true
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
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
- wall_time_seconds: 947
- coding_wall_seconds: 226
- test_wall_seconds: 10
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 326093

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: accurate
- brief_summary: Predicted medium, actual was medium with 1 attempt(s) in 15m47s.
