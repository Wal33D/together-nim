# Character glow rendering

**Area:** visual-effects

Add a soft colored halo behind each character rect. Active characters glow brighter and larger.

## What to do

In `src/systems/renderer.nim`, in the character render loop, draw a glow layer **before** the character body rect:

```nim
let glowScale = if isActive: 2.7 else: 1.8
let glowAlpha = if isActive: 0.25 else: 0.15
let pulse = glowAlpha + 0.05 * sin(time * TWO_PI / 3.0)  # 3s period
let glowW = charW * glowScale
let glowH = charH * glowScale
let glowX = charX - (glowW - charW) / 2.0
let glowY = charY - (glowH - charH) / 2.0
```

Draw the glow rect using the character's color from `src/constants.nim` at `uint8(pulse * 255)` alpha.

If Boxy supports blend modes, use additive blending for the glow pass. Otherwise, draw multiple low-alpha overlapping rects (2–3 passes) to approximate the soft falloff.

Use vmath's Vec2 for position math if needed. Character colors come from constants — do not hardcode hex values.

## Files

`src/systems/renderer.nim`, `src/systems/render_backend.nim` (if blend mode support needed)

## Testing

Visual: all 6 characters have a soft colored halo. The active character's halo is noticeably larger and brighter. Halo intensity slowly pulses (3s period). Switching active character moves the bright glow.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0050-character-glow-rendering

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single render-loop addition in 1-2 files with exact formulas provided in the spec; only risk is checking Boxy blend mode support and falling back to multi-pass rects.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0050-character-glow-rendering/.scriptorium/logs/0050/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0050-character-glow-rendering/.scriptorium/logs/0050/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The change adds a pulsing colored halo glow behind all characters in `src/systems/renderer.nim`:

- **3-pass additive blending** for soft falloff (outer pass largest/faintest, inner pass smallest/brightest)
- **Active character**: 2.7x scale, 0.25 base alpha
- **Inactive characters**: 1.8x scale, 0.15 base alpha
- **3-second sine pulse** on glow intensity for a breathing effect
- Colors sourced from `CHAR_COLORS` in constants — no hardcoded hex values

The PR has been submitted to the merge queue.
```

### Agent Stdout Tail
```text
3-pass additive blending** for soft falloff (outer pass largest/faintest, inner pass smallest/brightest)\n- **Active character**: 2.7x scale, 0.25 base alpha\n- **Inactive characters**: 1.8x scale, 0.15 base alpha\n- **3-second sine pulse** on glow intensity for a breathing effect\n- Colors sourced from `CHAR_COLORS` in constants — no hardcoded hex values\n\nThe PR has been submitted to the merge queue.","stop_reason":"end_turn","session_id":"f20da582-12d4-481d-8348-ce97f1d7036c","total_cost_usd":0.37892000000000003,"usage":{"input_tokens":15,"cache_creation_input_tokens":25994,"cache_read_input_tokens":261615,"output_tokens":3423,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":25994,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":15,"outputTokens":3423,"cacheReadInputTokens":261615,"cacheCreationInputTokens":25994,"webSearchRequests":0,"costUSD":0.37892000000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"ef00ae57-eb8b-49f2-9e66-22b856a15202"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 51s

## Merge Queue Success
- Summary: Added pulsing colored halo glow behind all 6 characters in the render loop. Uses 3-pass additive blending for soft falloff. Active character gets a larger (2.7x) and brighter glow; inactive characters get a subtler (1.8x) one. Glow intensity pulses on a 3-second sine period. Character colors come from constants (CHAR_COLORS). Only renderer.nim was changed.\n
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
- wall_time_seconds: 232
- coding_wall_seconds: 81
- test_wall_seconds: 15
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 122791

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 3m52s.
