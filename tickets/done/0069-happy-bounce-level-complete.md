# Happy bounce on level complete

**Area:** emotional-expression

When all characters reach their exits, each character plays a staggered happy bounce animation before the level transition fires.

## What exists

`src/game.nim` detects the win condition (`allAtExit`) and transitions to `levelWin` state with a `levelWinTimer` counting up. The level transition (fade-out) fires after the tween completes. Characters at exits have `contentment: float` and `atExit: bool`. Squash/stretch is already supported via `squashX`/`squashY` on `Character`.

## What to do

**Add fields to `Character` in `src/entities/character.nim`:**
- `celebrateTimer: float` — counts down from a stagger delay, then triggers the bounce.
- `celebrating: bool` — true while the bounce sequence is active.

**On win condition detection in `src/game.nim`** (the `allAtExit` block):
- For each character at index i, set `celebrateTimer = float(i) * 0.1` (100ms stagger per character).

**In `updateAnimation()` in `src/entities/character.nim`,** handle celebration:
- Count down `celebrateTimer`. When it reaches 0 and `celebrating` is not yet active:
  - Set `celebrating = true`.
  - Apply squash/stretch: `squashY = 0.8` (compress down).
- After the compress phase (0.08s): spring to `squashY = 1.15` (overshoot).
- Let the existing squash/stretch lerp recover to 1.0 naturally over ~0.4s.
- Clear `celebrating` when `squashY` is within 0.02 of 1.0.

**Mouth expression (if F-01 faces are implemented):** when `celebrating = true`, render the mouth as an upward arc (a taller filled rect, `height: 3`, shifted 1px upward) instead of the flat neutral line.

**Files:** `src/entities/character.nim` (new fields + celebration logic), `src/game.nim` (trigger celebration on win), `src/systems/renderer.nim` (happy mouth if faces exist)

## Testing

Complete a level with multiple characters. Verify: bounces fire in staggered sequence (100ms apart), each character compresses then overshoots before settling. Verify mouth changes to a taller rect during the bounce if F-01 is implemented. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0069-happy-bounce-level-complete

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change adding celebration state fields, staggered trigger logic, and a phase-based bounce animation, but all values are precisely specified and it builds directly on existing squash/stretch and win-detection systems, so one attempt should suffice.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0069-happy-bounce-level-complete/.scriptorium/logs/0069/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0069-happy-bounce-level-complete/.scriptorium/logs/0069/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was changed across 3 files:

- **`src/entities/character.nim`**: Added `celebrateTimer` and `celebrating` fields. In `updateAnimation`, the timer counts down then triggers a compress (squashY=0.8) → overshoot (squashY=1.15) → settle sequence using the existing squash/stretch recovery lerp.
- **`src/game.nim`**: On win detection (`allAtExit`), sets each character's `celebrateTimer = i * 0.1` for 100ms stagger. Also added `updateAnimation` calls in the `levelWin` state so bounces play during the transition.
- **`src/systems/renderer.nim`**: When `celebrating` is true, renders the mouth as a taller filled rect (height 3, shifted 1px up) instead of the flat neutral line.
```

### Agent Stdout Tail
```text
/stretch recovery lerp.\n- **`src/game.nim`**: On win detection (`allAtExit`), sets each character's `celebrateTimer = i * 0.1` for 100ms stagger. Also added `updateAnimation` calls in the `levelWin` state so bounces play during the transition.\n- **`src/systems/renderer.nim`**: When `celebrating` is true, renders the mouth as a taller filled rect (height 3, shifted 1px up) instead of the flat neutral line.","stop_reason":"end_turn","session_id":"6c8ae1e9-298b-49ab-89f9-cbeac321d535","total_cost_usd":0.6992332499999998,"usage":{"input_tokens":17,"cache_creation_input_tokens":48351,"cache_read_input_tokens":602759,"output_tokens":3823,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":48351,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":17,"outputTokens":3823,"cacheReadInputTokens":602759,"cacheCreationInputTokens":48351,"webSearchRequests":0,"costUSD":0.6992332499999998,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"b4ce628c-7632-4e35-aaa3-7c13e98d0bd4"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m15s

**Review Feedback:** **Bug: first character's bounce never fires**

In `src/game.nim` line 658, character at index 0 gets `celebrateTimer = float(0) * 0.1 = 0.0`.

In `src/entities/character.nim` line 135, the countdown block only runs when `c.celebrateTimer > 0.0`:

```nim
if c.celebrateTimer > 0.0 and not c.celebrating:
```

Since the guard is a strict `> 0.0`, the first character is never entered into the countdown path and never sets `celebrating = true` or `squashY = 0.8`. The first character's bounce silently does nothing.

**Fix:** Give every character a small positive timer by adding a tiny epsilon offset so they all pass through the countdown path, e.g.:

```nim
game.characters[i].celebrateTimer = float(i) * 0.1 + 0.001
```

Or alternatively, change the trigger condition to `>= 0.0` paired with a separate "has been armed" sentinel (e.g. initialise `celebrateTimer` to `-1.0` and only arm it on win).

Everything else looks correct: stagger values, squash/overshoot sequence, settle-and-clear logic, `levelWin` animation update, and the happy-mouth renderer change all match the ticket requirements.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change with phase-based animation state machine and staggered triggers, all values precisely specified building on existing squash/stretch infrastructure; the off-by-zero edge case caught in review (first character timer = 0.0 skipping the > 0.0 guard) adds a short fix attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0069-happy-bounce-level-complete/.scriptorium/logs/0069/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0069-happy-bounce-level-complete/.scriptorium/logs/0069/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across 3 files:

- **`src/entities/character.nim`** — Added `celebrateTimer`/`celebrating` fields and phase-based bounce logic (compress → overshoot → settle) in `updateAnimation`.
- **`src/game.nim`** — On win detection, sets staggered celebrate timers with `float(i) * 0.1 + 0.001` (fixes the index-0 bug from review). Added `updateAnimation` calls in `levelWin` state.
- **`src/systems/renderer.nim`** — Renders taller happy mouth (height 3, shifted 1px up) when `celebrating`.
```

### Agent Stdout Tail
```text
lebrating` fields and phase-based bounce logic (compress → overshoot → settle) in `updateAnimation`.\n- **`src/game.nim`** — On win detection, sets staggered celebrate timers with `float(i) * 0.1 + 0.001` (fixes the index-0 bug from review). Added `updateAnimation` calls in `levelWin` state.\n- **`src/systems/renderer.nim`** — Renders taller happy mouth (height 3, shifted 1px up) when `celebrating`.","stop_reason":"end_turn","session_id":"793dafd3-1ccc-421f-9a7a-4ebdfe58a3f7","total_cost_usd":0.5869154999999999,"usage":{"input_tokens":21,"cache_creation_input_tokens":27824,"cache_read_input_tokens":536621,"output_tokens":5784,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":27824,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":21,"outputTokens":5784,"cacheReadInputTokens":536621,"cacheCreationInputTokens":27824,"webSearchRequests":0,"costUSD":0.5869154999999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"52a6b2fe-89f6-46ec-ae5f-25de92770c57"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 45s

## Merge Queue Success
- Summary: Added happy bounce celebration on level complete with staggered timing per character. Fixed the review-identified bug where character at index 0 never bounced (celebrateTimer=0.0 skipped the >0.0 guard) by adding a +0.001 epsilon offset. Changes across 3 files: character fields + bounce animation logic, win trigger with stagger, and happy mouth rendering.\n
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
- wall_time_seconds: 219
- coding_wall_seconds: 152
- test_wall_seconds: 2
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 252930

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was trivial with 1 attempt(s) in 3m39s.
