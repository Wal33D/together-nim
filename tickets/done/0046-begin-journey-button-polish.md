# Begin Journey button polish

**Area:** menu-ui
**Depends:** 0043

Add hover, press, and idle glow animations to the Begin Journey button using tweens from 0043.

## What to do

Add animation state in `src/systems/ui.nim`:
```nim
var
  btnScale: float = 1.0
  btnGlowAlpha: float = 0.0
```

### Idle glow halo

Each frame, draw a glow rect (button bounds expanded by 8px each side) in the button color:
- Alpha: `uint8(20 + 15 * sin(time * PI))` (2s period)
- Draw before the button itself

### Hover

When cursor/focus enters button:
- `startTween(pool, btnScale, 1.05, 0.15, easeIn, proc(v) = btnScale = v)`

When cursor/focus leaves:
- `startTween(pool, btnScale, 1.0, 0.15, easeOutCubic, proc(v) = btnScale = v)`

Apply `btnScale` when computing button draw rect (scale dimensions, keep center).

### Press

On button press-down:
- `startTween(pool, 1.0, 0.95, 0.05, linear, proc(v) = btnScale = v)`

In `onComplete`, chain the bounce:
- `startTween(pool, 0.95, 1.0, 0.2, easeOutElastic, proc(v) = btnScale = v)`

## Files

`src/systems/ui.nim`

## Testing

Visual: idle button has a pulsing glow halo. Hover — scales up slightly. Click — squashes down then bounces back with elastic feel.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0046-begin-journey-button-polish

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file change in ui.nim with well-specified tween calls and simple sine math; the tween API from dependency 0043 is already built, so this is mostly wiring up callbacks and adding a glow rect draw call.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0046-begin-journey-button-polish/.scriptorium/logs/0046/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0046-begin-journey-button-polish/.scriptorium/logs/0046/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes in `src/systems/ui.nim`:

- **Idle glow halo**: Draws a rect expanded by 8px per side in the button accent color with alpha `20 + 15 * sin(time * PI)` (2s period), rendered before the button itself.
- **Hover scale**: Tweens `btnScale` to 1.05 on hover enter (easeIn, 0.15s) and back to 1.0 on leave (easeOutCubic, 0.15s). Combined with `menuButtonScale` for the entrance animation.
- **Press bounce**: On click, squashes to 0.95 over 0.05s (linear), then chains an elastic bounce back to 1.0 over 0.2s (easeOutElastic).
```

### Agent Stdout Tail
```text
 with alpha `20 + 15 * sin(time * PI)` (2s period), rendered before the button itself.\n- **Hover scale**: Tweens `btnScale` to 1.05 on hover enter (easeIn, 0.15s) and back to 1.0 on leave (easeOutCubic, 0.15s). Combined with `menuButtonScale` for the entrance animation.\n- **Press bounce**: On click, squashes to 0.95 over 0.05s (linear), then chains an elastic bounce back to 1.0 over 0.2s (easeOutElastic).","stop_reason":"end_turn","session_id":"8be16f6a-8ccb-423e-b8c4-7e34a7415625","total_cost_usd":0.6782967499999999,"usage":{"input_tokens":23,"cache_creation_input_tokens":34115,"cache_read_input_tokens":665576,"output_tokens":5287,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":34115,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":23,"outputTokens":5287,"cacheReadInputTokens":665576,"cacheCreationInputTokens":34115,"webSearchRequests":0,"costUSD":0.6782967499999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"a6e154f4-f922-4240-822d-11ecfa2c3433"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 54s

## Merge Queue Success
- Summary: Added hover, press, and idle glow animations to the Begin Journey button in src/systems/ui.nim. Idle: pulsing glow halo using sin-driven alpha drawn before the button. Hover: tween scales button to 1.05x on enter, back to 1.0x on leave. Press: squash to 0.95x then elastic bounce back to 1.0x. All animations use the existing menuTweenPool from ticket 0043.\n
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
- wall_time_seconds: 565
- coding_wall_seconds: 124
- test_wall_seconds: 11
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 247694

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: accurate
- brief_summary: Predicted easy, actual was easy with 1 attempt(s) in 9m25s.
