# Level transition enhancements

**Area:** menu-ui
**Depends:** 0043

Upgrade the existing basic level transition fades (ticket 0022) to use character-colored transitions and a death flash.

## What to do

### Character-colored level complete transition

Currently `transitionColor` is always white. On level complete:
- Set `transitionColor` to the active character's color (from constants)
- Tween alpha 0 to 1 over 0.4s with `easeOutCubic`
- In `onComplete`: swap to next level, then tween alpha 1 to 0 over 0.4s

### Death flash

On character death (before respawn):
- Quick white flash: chain two tweens — 0→1 over 0.05s (`linear`), then 1→0 over 0.05s
- `transitionColor` = white

### Remove hard-cut state changes

Verify no remaining instant state switches in `src/game.nim` for level-complete or death — all go through the transition system.

## Files

`src/game.nim`, `src/systems/renderer.nim`

## Testing

- Complete a level: transition fades to active character's color, then fades in to new level
- Die: brief white flash before respawn
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0048-level-transition-enhancements

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 15
- reasoning: Builds on existing transition system from ticket 0043, requiring targeted changes in 2 files to swap transition color and add a chained death-flash tween — moderate logic but low integration risk with one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0048-level-transition-enhancements/.scriptorium/logs/0048/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0048-level-transition-enhancements/.scriptorium/logs/0048/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

**`src/game.nim`:**
- Added module-level transition state (`transitionAlpha`, `transitionColor`, `transitionPool`, `transitionPendingNextLevel`)
- **Level complete**: Sets `transitionColor` to the active character's color, tweens alpha 0→1 over 0.4s (easeOutCubic), then on completion auto-advances to next level and tweens alpha 1→0
- **Death flash**: Chains two tweens — white flash 0→1 in 0.05s (linear), then 1→0 in 0.05s
- Removed the hard-cut `KeyEnter` handler for `levelWin` since transitions auto-advance
- Transition pool updates every frame regardless of game state

**`src/systems/renderer.nim`:**
- Added transition overlay rendering at the end of `renderGame` — full-screen rect with `transitionColor` at `transitionAlpha`
```

### Agent Stdout Tail
```text
 flash**: Chains two tweens — white flash 0→1 in 0.05s (linear), then 1→0 in 0.05s\n- Removed the hard-cut `KeyEnter` handler for `levelWin` since transitions auto-advance\n- Transition pool updates every frame regardless of game state\n\n**`src/systems/renderer.nim`:**\n- Added transition overlay rendering at the end of `renderGame` — full-screen rect with `transitionColor` at `transitionAlpha`","stop_reason":"end_turn","session_id":"9a4f1282-44e6-43f4-b534-69d1c467aab4","total_cost_usd":1.9915737499999997,"usage":{"input_tokens":36,"cache_creation_input_tokens":81045,"cache_read_input_tokens":1928975,"output_tokens":20815,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":81045,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":36,"outputTokens":20815,"cacheReadInputTokens":1928975,"cacheCreationInputTokens":81045,"webSearchRequests":0,"costUSD":1.9915737499999997,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"a03355a9-9863-40f1-b8c3-e65536a15e65"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m16s

## Merge Queue Success
- Summary: Add character-colored level complete transitions (fade to active character's color over 0.4s, swap level, fade back out) and death flash (brief white flash on death to mask respawn). Remove hard-cut KeyEnter handler for levelWin since transitions auto-advance. Transition overlay rendered in renderer.nim on top of all game content.\n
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
- wall_time_seconds: 555
- coding_wall_seconds: 444
- test_wall_seconds: 0
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 527289

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 9m15s.
