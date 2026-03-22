# Enhanced parallax depth layers

**Area:** visual-effects

Add two new procedurally generated parallax layers to `src/systems/backdrop.nim` for mid-ground and near-ground depth.

## What to do

The existing backdrop system has one parallax layer. Add two more:

### Mid-ground silhouettes (0.4× scroll speed)

Procedurally generated column shapes (rectangles of varying heights suggesting trees/columns/rocks):
- Generate 8–12 silhouette rects per screen width at fixed X positions (seeded per act)
- Heights: random 60–180px, widths: random 20–50px
- Color: `chroma.darken(actColor, 0.4)` — dark shade of the act palette color
- Scroll at 0.4× camera X offset

### Near-ground detail (0.8× scroll speed)

Small rect clusters (grass tufts / debris):
- Generate 20–30 small rects per screen width
- Heights: 4–12px, widths: 6–20px
- Positioned at ground level (bottom 15% of screen)
- Color: slightly lighter than mid-ground: `chroma.lighten(actColor, 0.1)`
- Scroll at 0.8× camera X offset

### Per-act color palette

Use chroma's `mix()` to derive act colors. Define act base colors as constants:
- Act 1: warm amber `(220, 160, 60)`
- Act 2: soft cyan `(80, 160, 200)`
- Act 3: muted purple `(140, 100, 180)`
- Act 4: deep indigo `(60, 60, 160)`
- Act 5: near-white `(220, 220, 240)`

Look up act from current level number (levels 1–6 = Act 1, 7–12 = Act 2, etc.) and apply to both new layers.

### Act boundary transitions

When crossing an act boundary, `mix()` the current and next act's color over a 2s window.

Use chroma for all color operations. Use vmath's Vec2 for any position math.

## Files

`src/systems/backdrop.nim`

## Testing

Visual: play levels in different acts — distinct parallax depth (3 layers of parallax motion), with color changing per act. Cross an act boundary and verify smooth color blend in the background layers.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0051-enhanced-parallax-depth

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change to backdrop.nim but involves procedural generation for two layers, per-act color palette lookup, seeded randomization, and timed act-boundary color transitions — moderate logic density likely completed in one attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0051-enhanced-parallax-depth/.scriptorium/logs/0051/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0051-enhanced-parallax-depth/.scriptorium/logs/0051/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The implementation adds to `src/systems/backdrop.nim`:

- **5 act base colors** as constants (warm amber, soft cyan, muted purple, deep indigo, near-white)
- **Act lookup** mapping levels 1-6 to Act 1, 7-12 to Act 2, etc.
- **`renderMidGroundSilhouettes`** — 8-12 seeded column rects per act, `chroma.darken(actColor, 0.4)`, scrolling at 0.4× camX
- **`renderNearGroundDetail`** — 20-30 small rects in the bottom 15% of screen, `chroma.lighten(actColor, 0.1)`, scrolling at 0.8× camX
- **Act boundary transitions** — `chroma.mix()` blends previous and current act colors over a 2-second window
- Deterministic `seededVal` for procedural generation seeded per act
```

### Agent Stdout Tail
```text
 seeded column rects per act, `chroma.darken(actColor, 0.4)`, scrolling at 0.4× camX\n- **`renderNearGroundDetail`** — 20-30 small rects in the bottom 15% of screen, `chroma.lighten(actColor, 0.1)`, scrolling at 0.8× camX\n- **Act boundary transitions** — `chroma.mix()` blends previous and current act colors over a 2-second window\n- Deterministic `seededVal` for procedural generation seeded per act","stop_reason":"end_turn","session_id":"ba9020d5-9833-4464-9417-04054dda1b4b","total_cost_usd":0.9379090000000001,"usage":{"input_tokens":19,"cache_creation_input_tokens":46436,"cache_read_input_tokens":620678,"output_tokens":13490,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":46436,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":19,"outputTokens":13490,"cacheReadInputTokens":620678,"cacheCreationInputTokens":46436,"webSearchRequests":0,"costUSD":0.9379090000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"75c385af-1e04-4067-a9a7-14e66cc8fd42"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m6s

## Merge Queue Success
- Summary: Added two new procedurally generated parallax layers to backdrop.nim: mid-ground silhouettes (0.4x scroll, darkened act color, 8-12 column rects) and near-ground detail (0.8x scroll, lightened act color, 20-30 small rects in bottom 15%). Includes per-act color palette (5 acts mapped from level IDs) using chroma darken/lighten/mix, with smooth 2-second color blending at act boundaries.\n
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
- wall_time_seconds: 514
- coding_wall_seconds: 232
- test_wall_seconds: 16
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 257931

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 8m34s.
