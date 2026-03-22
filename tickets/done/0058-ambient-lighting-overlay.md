# Ambient lighting overlay — per-act tint and vignette

**Area:** visual-effects

Render a full-screen ambient overlay after the world but before UI: a per-act color tint plus vignette darkening at edges. This is distinct from the vignette in ticket 0034 (screen effects) — 0034 handles death/flash effects; this ticket handles the always-on atmospheric overlay.

## What to do

### Per-act tint

Define act tint colors as constants:
```nim
const ActTints: array[5, (uint8, uint8, uint8, uint8)] = [
  (255'u8, 200'u8, 100'u8, 20'u8),  # Act 1: warm gold
  (100'u8, 160'u8, 255'u8, 20'u8),  # Act 2: soft blue
  (160'u8, 100'u8, 200'u8, 20'u8),  # Act 3: muted purple
  (60'u8,  60'u8,  140'u8, 26'u8),  # Act 4: deep indigo
  (255'u8, 255'u8, 255'u8, 15'u8),  # Act 5: white/prismatic
]
```

Look up act from current level number (levels 1–6 = Act 1, 7–12 = Act 2, 13–18 = Act 3, 19–24 = Act 4, 25–30 = Act 5).

Draw a full-screen rect with the act tint color and alpha after all world rendering, before UI.

### Vignette

Draw 4 darkening rects (or gradient-approximation rects) at screen edges:
- Each rect is ~100px wide/tall at each edge
- Color: black at increasing alpha — draw multiple overlapping rects at 5–10 alpha each to build up a soft edge
- Target: ~38 alpha (0.15 × 255) at the corner extremes

A simple approximation: draw 3 passes per edge, each 30% narrower and slightly higher alpha. This avoids a shader requirement.

### Rendering order

In `src/systems/renderer.nim`, after all world objects (characters, platforms, particles) but before UI draws:
1. Draw per-act tint overlay (full-screen rect)
2. Draw vignette rects (4 edges)

### Coordinate note

If ticket 0034 (screenEffects.nim) is already implemented and draws a vignette, check for conflict. If so, remove the vignette from 0034's scope and consolidate here.

## Files

`src/systems/renderer.nim`

## Testing

Visual: play levels in each act — subtle color shift visible. Edges of the screen are darker than the center. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0058-ambient-lighting-overlay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file change to renderer.nim with straightforward rect drawing (tint overlay + vignette edge rects), simple act-lookup math, no complex logic or cross-module integration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0058-ambient-lighting-overlay/.scriptorium/logs/0058/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0058-ambient-lighting-overlay/.scriptorium/logs/0058/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The implementation adds to `src/systems/renderer.nim`:

1. **Constants** — `ActTints` array with 5 per-act RGBA tuples, `VignetteDepth` (100px), and `VignettePasses` (3)
2. **`renderAmbientOverlay` proc** — looks up the act from the current level index, draws a full-screen tint rect, then draws 3 passes of overlapping black rects at each screen edge (narrowing inward with increasing alpha) to approximate a vignette
3. **Call site** — invoked at the end of `renderGameplay` after characters, particles, and ring particles, keeping it before the UI layer
```

### Agent Stdout Tail
```text
(100px), and `VignettePasses` (3)\n2. **`renderAmbientOverlay` proc** — looks up the act from the current level index, draws a full-screen tint rect, then draws 3 passes of overlapping black rects at each screen edge (narrowing inward with increasing alpha) to approximate a vignette\n3. **Call site** — invoked at the end of `renderGameplay` after characters, particles, and ring particles, keeping it before the UI layer","stop_reason":"end_turn","session_id":"dc24d478-0731-471b-a854-ae5cb65beafb","total_cost_usd":0.68627325,"usage":{"input_tokens":18,"cache_creation_input_tokens":45831,"cache_read_input_tokens":620029,"output_tokens":3589,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":45831,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":18,"outputTokens":3589,"cacheReadInputTokens":620029,"cacheCreationInputTokens":45831,"webSearchRequests":0,"costUSD":0.68627325,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"e98647dd-0685-4d36-adaf-119a171b9917"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m17s

## Merge Queue Success
- Summary: Added ambient lighting overlay to renderer.nim: per-act color tint (5 act colors with low alpha) drawn as a full-screen rect, plus vignette edge darkening using 3-pass overlapping black rects at each screen edge. Rendered after all world objects but before UI. All tests pass.\n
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
- wall_time_seconds: 317
- coding_wall_seconds: 104
- test_wall_seconds: 13
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 258320

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: accurate
- brief_summary: Predicted easy, actual was easy with 1 attempt(s) in 5m17s.
