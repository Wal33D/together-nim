---
id: "0132"
title: "Foreground parallax detail strip"
filename: "0132-foreground-parallax-strip.md"
status: ready
priority: low
area: visual-effects
---

# Foreground parallax detail strip

**Area:** visual-effects

## Context

`src/systems/backdrop.nim` currently has three depth layers: horizon bands (~0.05–0.12x), mid-ground silhouettes (0.4x), and near-ground detail (0.8x). A foreground strip scrolling faster than the camera (1.2x) would complete the depth illusion by showing elements that race past the player. This is the last missing parallax tier.

## What to do

Add a `renderForegroundStrip` proc in `src/systems/backdrop.nim`:

- Scroll at **1.2x** camera speed — moves faster than the camera offset.
- Renders a 20–28px tall band anchored at `DEFAULT_HEIGHT - 20` (very bottom of viewport).
- Draws dense overlapping rects (width 8–28px, height 4–16px) using `seededVal(act, i * 7 + 200, ...)` for deterministic positions.
- Color: the act palette color (passed in as `chroma.Color`) lightened by 0.15 using `chroma.lighten`, at alpha 160.
- Wrap with the same double-draw technique as `renderNearGroundDetail` to avoid gaps at screen edges.

Call `renderForegroundStrip(renderer, actColor, act, camX)` at the end of `renderBackdrop`, after `renderNearGroundDetail` and before `renderWaterShimmer`.

Use `chroma` (already imported) for the lighten call. Use `seededVal` (already in file) for deterministic layout.

**Files:** `src/systems/backdrop.nim`

## Acceptance criteria

- A thin band of fast-scrolling foreground rects is visible at the screen bottom.
- Strip scrolls noticeably faster than the near-ground layer.
- Color shifts with act transitions (warm amber → soft cyan → etc.).
- No visual tearing — rects wrap correctly at screen edges.
- `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0132-foreground-parallax-detail-strip

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 11
- reasoning: Single-file addition of one new proc in backdrop.nim following the exact same pattern as existing renderNearGroundDetail, with clear parameters and no integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0132/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0132/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added `renderForegroundStrip` to `src/systems/backdrop.nim` — a 20px-tall strip of dense overlapping rects at the viewport bottom scrolling at 1.2x camera speed, completing the four-tier parallax depth stack. All tests pass and the PR has been submitted.
```

### Agent Stdout Tail
```text
bd-980a-3947f6ad1d40"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":76613,"duration_api_ms":55525,"num_turns":11,"result":"Done. Added `renderForegroundStrip` to `src/systems/backdrop.nim` — a 20px-tall strip of dense overlapping rects at the viewport bottom scrolling at 1.2x camera speed, completing the four-tier parallax depth stack. All tests pass and the PR has been submitted.","stop_reason":"end_turn","session_id":"17c09946-623b-4c74-8740-e84e2be5ab71","total_cost_usd":0.35784425000000003,"usage":{"input_tokens":12,"cache_creation_input_tokens":26945,"cache_read_input_tokens":245706,"output_tokens":2661,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":26945,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":12,"outputTokens":2661,"cacheReadInputTokens":245706,"cacheCreationInputTokens":26945,"webSearchRequests":0,"costUSD":0.35784425000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"cba7a65c-5214-45b4-b037-7e445c1e25a5"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 48s

**Review Reasoning:** The implementation looks correct. Checking against all ticket requirements:

- **1.2x scroll speed**: `int(camX * 1.2) mod DEFAULT_WIDTH` ✅
- **Band anchored at `DEFAULT_HEIGHT - 20`**: `let stripTop = DEFAULT_HEIGHT - 20` ✅
- **Rect dimensions**: width 8–28px, height 4–16px ✅
- **`seededVal` with `i * 7 + 200` pattern**: baseX, h, w, yOff use indices 200–203 ✅
- **`chroma.lighten(actColor, 0.15)` at alpha 160** ✅
- **Double-draw wrapping** (same pattern as `renderNearGroundDetail`): both `x` and `x - DEFAULT_WIDTH` draws ✅
- **Call order**: after `renderNearGroundDetail`, before `renderWaterShimmer` ✅
- **Convention adherence**: doc comment inside proc with `##`, BlendMode reset at end ✅
Approved. The implementation faithfully follows the ticket spec and matches the existing `renderNearGroundDetail` pattern throughout.

## Merge Queue Success
- Summary: Added renderForegroundStrip proc to backdrop.nim: a 20px-tall band of dense overlapping rects at the screen bottom, scrolling at 1.2x camera speed. Uses act palette color lightened by 0.15 at alpha 160, with deterministic layout via seededVal and double-draw wrapping to prevent edge gaps. Called between renderNearGroundDetail and renderWaterShimmer in renderBackdrop. All tests pass.\n
### Quality Check Output
```text
Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns expected defaults
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip all fields
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] saveVsync persists vsync preference
  [OK] saveWindowPreset persists window preset
  [OK] migration from old save without windowPreset
  [OK] migration preserves preset 0 when fullscreen is true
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
- wall_time_seconds: 1599
- coding_wall_seconds: 77
- test_wall_seconds: 13
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 149884

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was medium with 1 attempt(s) in 26m39s.
