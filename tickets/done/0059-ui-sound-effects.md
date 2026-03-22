# UI sound effects

**Area:** audio-gameplay
**Depends:** 0039

Add procedural UI sound effects wired to menu interactions. Requires the CoreAudio backend (0039) since it extends the audio synthesis system.

## What to do

### New SoundKind values

Add to the `SoundKind` enum in `src/systems/audio.nim`:
```nim
soundMenuHover, soundMenuSelect, soundMenuBack, soundTransitionSwoosh
```

### Synthesis cases

Add synthesis logic for each new sound in the audio callback (the section that switches on `SoundKind`):

- **`soundMenuHover`:** 200Hz sine, 15ms duration, fast exponential decay envelope. Subtle tick.
- **`soundMenuSelect`:** Frequency sweep 400→600Hz over 40ms, linear ramp up. Ascending confirmation tone.
- **`soundMenuBack`:** Frequency sweep 300→200Hz over 40ms, linear ramp down. Descending cancel tone.
- **`soundTransitionSwoosh`:** White noise (random samples in [-1.0, 1.0]) with a lowpass filter sweep: start high (simulate bandpass centered at 800Hz), sweep center down to 200Hz over 200ms. Approximate bandpass with a single-pole IIR lowpass: `output = output * (1 - coeff) + input * coeff` where `coeff` decreases over time. Apply decay envelope (fade out over 200ms).

### Wire to UI events

In `src/systems/ui.nim`:
- `playSound(soundMenuHover)` when menu navigation moves to a new item (selection index changes)
- `playSound(soundMenuSelect)` when a menu item is activated (Enter pressed)
- `playSound(soundMenuBack)` when Escape/back is pressed in any menu
- `playSound(soundTransitionSwoosh)` when a level transition fade-out begins (tie to `TransitionState.fadeOut` in `src/game.nim`)

## Files

`src/systems/audio.nim`, `src/systems/ui.nim`

## Testing

Navigate menus: each directional move produces a quiet hover tick. Press Enter: ascending confirm tone. Press Escape: descending tone. Complete a level: swoosh sound plays as screen fades. Sounds are clean — no clicks or pops at start/end. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0059-ui-sound-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file changes across audio.nim and ui.nim with moderate synthesis logic (enum additions, four synthesis cases, UI event wiring), but the patterns are well-defined in the ticket and follow existing SoundKind conventions, so one attempt is likely sufficient.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0059-ui-sound-effects/.scriptorium/logs/0059/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0059-ui-sound-effects/.scriptorium/logs/0059/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

**audio.nim**: Added `soundMenuHover`, `soundMenuSelect`, `soundMenuBack`, `soundTransitionSwoosh` to `SoundKind`. Added `envRampUp`/`envRampDown` envelopes and `wfNoise` waveform type with xorshift32 PRNG and single-pole IIR lowpass filter for the swoosh effect.

**ui.nim**: `cycleMenuSpotlight` and `cyclePauseSelection` now play `soundMenuHover` on index change. `activateFocusedAction` plays `soundMenuSelect` for both menu and pause activations. Menu button click also uses `soundMenuSelect`.

**game.nim**: Escape in paused state plays `soundMenuBack`. Level win transition plays `soundTransitionSwoosh` alongside the existing completion sound.

**together.nim**: Removed redundant `soundCharSwitch` calls after navigation, since sounds are now in the ui.nim procs.
```

### Agent Stdout Tail
```text
ndex change. `activateFocusedAction` plays `soundMenuSelect` for both menu and pause activations. Menu button click also uses `soundMenuSelect`.\n\n**game.nim**: Escape in paused state plays `soundMenuBack`. Level win transition plays `soundTransitionSwoosh` alongside the existing completion sound.\n\n**together.nim**: Removed redundant `soundCharSwitch` calls after navigation, since sounds are now in the ui.nim procs.","stop_reason":"end_turn","session_id":"51338667-51a6-4e3f-9a1c-4f7f80b2a04b","total_cost_usd":2.07598825,"usage":{"input_tokens":37,"cache_creation_input_tokens":76505,"cache_read_input_tokens":2126844,"output_tokens":21369,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":76505,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":37,"outputTokens":21369,"cacheReadInputTokens":2126844,"cacheCreationInputTokens":76505,"webSearchRequests":0,"costUSD":2.07598825,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"603036d3-77b4-4441-a1ca-33fe3e4fc143"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 55s

## Merge Queue Success
- Summary: Add four new procedural UI sound effects (soundMenuHover, soundMenuSelect, soundMenuBack, soundTransitionSwoosh) with synthesis logic including noise waveform and IIR lowpass filter for the swoosh. Wire sounds to menu navigation, item activation, escape/back, and level transition fade-outs across audio.nim, ui.nim, game.nim, and together.nim.\n
### Quality Check Output
```text
[OK] vertical separation means no intersection

[Suite] gravity
  [OK] vy increases with gravity each frame
  [OK] gravity accumulates over multiple frames
  [OK] vy is clamped to MAX_FALL_SPEED

[Suite] platform collision
  [OK] character lands on platform from above
  [OK] grounded is false when airborne
  [OK] character does not pass through platform floor
  [OK] horizontal movement is blocked by wall platform

[Suite] applyJump
  [OK] jump sets vy to JUMP_VELOCITY when grounded
  [OK] jump does nothing when not grounded

[Suite] hazard collision
  [OK] character touching hazard is marked dead
  [OK] character not touching hazard is not dead

[Suite] exit detection
  [OK] character in their exit zone is marked exited
  [OK] character in another character's exit is not marked
  [OK] character not in exit zone is not marked

[Suite] button/door mechanics
  [OK] grounded character on button opens matching door
  [OK] heavy button only responds to Bruno
  [OK] Bruno can press heavy button
  [OK] door closes when character leaves button
  [OK] closed door blocks character

[Suite] wall jump (Cara)
  [OK] Cara detects wall touch when hitting wall while airborne
  [OK] Cara wall-slide caps vy at 120

[Suite] moving platforms
  [OK] moving platform position updates with time
  [OK] moving platform ping-pongs at end
  [OK] moving platform ping-pongs at start
  [OK] character lands on moving platform
  [OK] character rides moving platform horizontally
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

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 858
- coding_wall_seconds: 423
- test_wall_seconds: 8
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 701578

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 14m18s.
