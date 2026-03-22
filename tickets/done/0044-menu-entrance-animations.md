# Menu entrance animations

**Area:** menu-ui
**Depends:** 0043

Add animated entrance to the main menu state using the tween engine from 0043.

## What to do

Add animation state as module-level vars in `src/systems/ui.nim`:
```nim
var
  menuTitleAlpha: float = 0.0
  menuCardOffsets: array[6, float]  # Y offset per card, starts at 200.0
  menuButtonScale: float = 0.0
  menuEntrancePlaying: bool = false
```

### Entrance sequence (triggered on entering menu state)

1. Title fade-in: `startTween(pool, 0.0, 1.0, 0.4, easeOutCubic, proc(v) = menuTitleAlpha = v)`
2. Character cards: for each card i=0..5, start a tween with 80ms stagger:
   - `startTween(pool, 200.0, 0.0, 0.5, easeOutCubic, ...)` delayed by `i * 0.08` seconds
   - Implement delay by setting `elapsed = -delay` on the tween
3. Begin Journey button: scale 0→1 over 0.3s with `easeOutElastic`, starts 0.2s after last card lands

### Rendering changes

In the menu draw calls:
- Apply `menuTitleAlpha` to title alpha
- Apply `menuCardOffsets[i]` as Y offset to each character card rect
- Apply `menuButtonScale` as scale to the Begin Journey button rect

### Replay on re-entry

When game state transitions to `menu`, reset all values to start state and re-trigger the entrance.

## Files

`src/systems/ui.nim`

## Testing

Visual: enter game — title fades in, cards slide up with stagger, button pops with elastic bounce. Navigate to pause, return to menu — entrance replays.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0044-menu-entrance-animations

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change with well-specified tween calls, but requires understanding the existing 520-line UI module to correctly hook animation state into rendering paths and state transitions, with moderate stagger/delay logic.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0044-menu-entrance-animations/.scriptorium/logs/0044/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0044-menu-entrance-animations/.scriptorium/logs/0044/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes:

- **`src/systems/animation.nim`**: Added optional `delay` parameter to `startTween` — sets initial `elapsed = -delay` so the tween waits before animating.
- **`src/systems/ui.nim`**: 
  - Module-level vars for `menuTitleAlpha`, `menuCardOffsets`, `menuButtonScale`, and a `TweenPool`
  - `triggerMenuEntrance()` resets state and starts the three-phase sequence: title fade-in (0.4s), 6 cards sliding up with 80ms stagger (0.5s each), button elastic pop (0.3s, starts 0.2s after last card)
  - `renderMenu` applies alpha to title text, Y offset per card, and center-scaled button size
  - `renderOverlay` detects menu state transitions to trigger/reset the entrance
```

### Agent Stdout Tail
```text
le`, and a `TweenPool`\n  - `triggerMenuEntrance()` resets state and starts the three-phase sequence: title fade-in (0.4s), 6 cards sliding up with 80ms stagger (0.5s each), button elastic pop (0.3s, starts 0.2s after last card)\n  - `renderMenu` applies alpha to title text, Y offset per card, and center-scaled button size\n  - `renderOverlay` detects menu state transitions to trigger/reset the entrance","stop_reason":"end_turn","session_id":"274736e8-3241-43d5-bd77-0435e6ff5307","total_cost_usd":1.3046115000000005,"usage":{"input_tokens":21,"cache_creation_input_tokens":69404,"cache_read_input_tokens":1014863,"output_tokens":14532,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":69404,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":21,"outputTokens":14532,"cacheReadInputTokens":1014863,"cacheCreationInputTokens":69404,"webSearchRequests":0,"costUSD":1.3046115000000005,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"8ea86d10-c689-4178-af8a-9f5cb76d834e"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 57s

## Merge Queue Success
- Summary: Added menu entrance animations using the tween engine from ticket 0043. Title fades in over 0.4s with easeOutCubic, character cards slide up with 80ms stagger delay, and the Begin Journey button scales in with easeOutElastic bounce. Entrance replays on every re-entry to the menu state. Added optional delay parameter to startTween for stagger support.\n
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
- wall_time_seconds: 374
- coding_wall_seconds: 286
- test_wall_seconds: 11
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 524267

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 6m14s.
