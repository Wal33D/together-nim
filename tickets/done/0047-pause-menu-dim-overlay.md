# Pause menu with animated background dim

**Area:** menu-ui
**Depends:** 0043

Replace the current instant-appear pause menu with a smooth dim overlay and slide-in modal using tweens from 0043.

## What to do

Add pause animation state in `src/systems/ui.nim`:
```nim
var
  pauseOverlayAlpha: float = 0.0
  pauseModalY: float = -300.0
  pauseBtn1Alpha, pauseBtn2Alpha, pauseBtn3Alpha: float = 0.0
```

### On entering pause state

1. `startTween(pool, 0.0, 0.6, 0.2, easeOutCubic, proc(v) = pauseOverlayAlpha = v)`
2. `startTween(pool, -300.0, centerY, 0.25, easeOutCubic, proc(v) = pauseModalY = v)`
3. Three button alpha tweens staggered by 50ms each

### On leaving pause state

Reverse:
1. `startTween(pool, pauseOverlayAlpha, 0.0, 0.15, linear, proc(v) = pauseOverlayAlpha = v)`
2. `startTween(pool, pauseModalY, -300.0, 0.15, easeIn, proc(v) = pauseModalY = v)`

### Rendering

When game state is paused:
- Draw full-screen rect `rgba(0, 0, 0, uint8(pauseOverlayAlpha * 255))` after world, before UI
- Draw pause modal at `pauseModalY` (translate container rect vertically)
- Draw each button at its alpha value

## Files

`src/systems/ui.nim`, `src/systems/renderer.nim`

## Testing

Visual: press Escape during gameplay — background dims smoothly, pause modal slides in from top, buttons fade in staggered. Press Escape again — modal slides back up, dim fades out.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0047-pause-menu-dim-overlay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (ui.nim, renderer.nim) with straightforward tween calls depending on existing B-01 infrastructure, but requires correct render ordering and staggered animation sequencing that may need visual iteration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0047-pause-menu-dim-overlay/.scriptorium/logs/0047/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0047-pause-menu-dim-overlay/.scriptorium/logs/0047/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The changes across 3 files:

- **`src/game.nim`**: Added `pauseDimAlpha` field to `Game` so both render layers share the animated alpha value.
- **`src/systems/ui.nim`**: Added pause animation state vars (`pauseOverlayAlpha`, `pauseModalY`, `pauseBtn1/2/3Alpha`), `triggerPauseEnter`/`triggerPauseExit` procs with tween calls, state transition detection in `renderOverlay`, and updated `renderPauseModal` to use animated Y position and button alphas.
- **`src/systems/renderer.nim`**: Updated `renderPaused` to use the animated dim alpha from `game.pauseDimAlpha` instead of the hardcoded value of 150.
```

### Agent Stdout Tail
```text
ted Y position and button alphas.\n- **`src/systems/renderer.nim`**: Updated `renderPaused` to use the animated dim alpha from `game.pauseDimAlpha` instead of the hardcoded value of 150.","stop_reason":"end_turn","session_id":"5d38f9d1-fafc-4ea6-a342-cc908fdaf384","total_cost_usd":1.3143239999999998,"usage":{"input_tokens":29,"cache_creation_input_tokens":50257,"cache_read_input_tokens":1138402,"output_tokens":10816,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":50257,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":29,"outputTokens":10816,"cacheReadInputTokens":1138402,"cacheCreationInputTokens":50257,"webSearchRequests":0,"costUSD":1.1538522500000001,"contextWindow":200000,"maxOutputTokens":64000},"claude-haiku-4-5-20251001":{"inputTokens":69,"outputTokens":4915,"cacheReadInputTokens":496715,"cacheCreationInputTokens":68925,"webSearchRequests":0,"costUSD":0.16047175,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"2ae802ef-b7f9-493f-a437-f61575dea249"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 3m1s

**Review Feedback:** ## Exit animation is invisible (broken)

The exit animation (`triggerPauseExit`) fires correctly when unpausing, but the animated values (`pauseOverlayAlpha`, `pauseModalY`) are only consumed inside the `of paused:` branch in `renderOverlay` and in `renderPaused` in renderer.nim. Both of those branches stop executing as soon as `game.state` changes to `playing`. The result is an instant cut — no fade-out, no modal slide-up — which contradicts the ticket's explicit test requirement: *"Press Escape again — modal slides back up, dim fades out."*

### Fix

Render the exit animation even while in `playing` state. In `renderOverlay`, after the `case game.state` block (or by checking `pauseAnimActive and not nowPaused` before the case), draw the overlay and modal while the exit tweens are still running:

```nim
# After the case statement, draw exit animation overlay if still animating
if not nowPaused and pauseAnimActive and pauseOverlayAlpha > 0.0:
    let overlayA = uint8(pauseOverlayAlpha * 255)
    sk.drawRect(vec2(0, 0), vec2(frameSize.x.float32, frameSize.y.float32),
                rgbx(0, 0, 0, overlayA))
    ui.renderPauseModal(sk, window, layout, game)
```

You should also remove the `of paused:` branch's Silky overlay draw from the `case` (since it's now handled uniformly), or keep it and ensure there's no double-render on the frame the exit starts.

Similarly, `game.pauseDimAlpha` is only used in `renderPaused` (SDL layer), which also doesn't run after unpausing. The SDL dim overlay will also cut instantly. This can be fixed by removing the SDL dim layer entirely (rely only on the Silky layer for the animated dim) or by rendering it outside the paused-only dispatch.

## Minor: `pauseAnimActive` is never reset to false

Once set to `true`, it stays true forever, causing `updateTweens` to be called every frame even after animations complete. Add a reset after the pool drains, or tie it to a completion callback. This is a minor inefficiency, not a correctness issue.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (ui.nim, renderer.nim) with straightforward tween calls depending on existing B-01 infrastructure, but requires correct render ordering and staggered animation sequencing that may need visual iteration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0047-pause-menu-dim-overlay/.scriptorium/logs/0047/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0047-pause-menu-dim-overlay/.scriptorium/logs/0047/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's a summary of the changes across 2 files:

**`src/systems/renderer.nim`**: Removed the hardcoded SDL dim overlay from `renderPaused` — now just renders gameplay. The animated dim is handled entirely by the Silky UI layer.

**`src/systems/ui.nim`**:
- Added pause animation state vars (`pauseOverlayAlpha`, `pauseModalY`, `pauseBtn1/2/3Alpha`, `pauseTweenPool`, `wasPaused`, `pauseExiting`)
- `triggerPauseEnter`: dims background 0→60% (0.2s), slides modal from -300→0 (0.25s), staggers 3 button fade-ins by 50ms
- `triggerPauseExit`: fades overlay to 0 (0.15s linear), slides modal to -300 (0.15s easeIn), resets `pauseExiting` on completion
- `renderPauseModal`: uses `pauseModalY` offset for all positions; buttons gated by their alpha values
- `renderOverlay`: detects pause state transitions, updates pause tweens, and **renders exit animation overlay even after state leaves `paused`** — fixing the instant-cut bug from the previous review
```

### Agent Stdout Tail
```text
useExit`: fades overlay to 0 (0.15s linear), slides modal to -300 (0.15s easeIn), resets `pauseExiting` on completion\n- `renderPauseModal`: uses `pauseModalY` offset for all positions; buttons gated by their alpha values\n- `renderOverlay`: detects pause state transitions, updates pause tweens, and **renders exit animation overlay even after state leaves `paused`** — fixing the instant-cut bug from the previous review","stop_reason":"end_turn","session_id":"a3376762-80f1-4624-8186-124a6145a845","total_cost_usd":1.7353245,"usage":{"input_tokens":31,"cache_creation_input_tokens":69174,"cache_read_input_tokens":1526364,"output_tokens":21586,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":69174,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":31,"outputTokens":21586,"cacheReadInputTokens":1526364,"cacheCreationInputTokens":69174,"webSearchRequests":0,"costUSD":1.7353245,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"42e846ea-a243-4c29-9788-a56a6c2512d7"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 56s

## Merge Queue Success
- Summary: Added animated pause menu with smooth dim overlay (0→60% alpha, 0.2s easeOutCubic), slide-in modal from top (-300→0, 0.25s easeOutCubic), and staggered button fade-in (50ms apart). Exit animation correctly renders even after state leaves paused, fixing the instant-cut issue from the previous review. SDL dim overlay removed from renderer.nim; the Silky UI layer handles all pause dimming.\n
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
- wall_time_seconds: 444
- coding_wall_seconds: 362
- test_wall_seconds: 15
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 464709

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 7m24s.
