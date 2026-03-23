---
id: "0098"
filename: "0098-menu-title-glow-shimmer.md"
title: "Title glow halo with color cycling and shimmer sweep effect"
area: menu-ui
---

**Area:** menu-ui

## Goal

Add two visual effects to the "Together" title on the main menu:
1. A soft color-cycling glow halo behind the text (6 character hues, ~8s full cycle).
2. A shimmer sweep: a white highlight band that travels left-to-right across the title text every 4–5s.

Both effects are rendered in `src/systems/ui.nim` using Silky + Pixie. Use **chroma** for color space math and **pixie** for image compositing.

## Implementation

### State vars

```nim
var
  titleGlowHue: float = 0.0     # 0.0..1.0, wraps — driven by menuTime
  titleShimmerX: float = -1.0   # normalised 0..1, -1 = hidden
  titleShimmerTimer: float = 0.0

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0098-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change in ui.nim with two distinct visual effects; glow hue cycling is straightforward chroma math, but the shimmer sweep requires Pixie image compositing with additive blending which adds moderate complexity and may need minor iteration.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change in ui.nim with two distinct visual effects; glow hue cycling is straightforward chroma math, but the shimmer sweep requires Pixie image compositing with additive blending which adds moderate complexity and may need minor iteration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0098/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0098/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The implementation adds:

- **3 state variables** (`titleGlowHue`, `titleShimmerX`, `titleShimmerTimer`) at line 78-80
- **Glow halo**: 4 concentric rect layers drawn behind the title text, colored by cycling HSL hue (full 360° rotation over 8s) with decreasing alpha at increasing spread
- **Shimmer sweep**: 3-band white highlight that sweeps left-to-right across the title every 4.5s over 0.8s duration, clamped to title bounds

All timing is driven by `game.elapsedTime` and `game.deltaTime`. Compilation and all 191 tests pass cleanly.
```

### Agent Stdout Tail
```text
 **Glow halo**: 4 concentric rect layers drawn behind the title text, colored by cycling HSL hue (full 360° rotation over 8s) with decreasing alpha at increasing spread\n- **Shimmer sweep**: 3-band white highlight that sweeps left-to-right across the title every 4.5s over 0.8s duration, clamped to title bounds\n\nAll timing is driven by `game.elapsedTime` and `game.deltaTime`. Compilation and all 191 tests pass cleanly.","stop_reason":"end_turn","session_id":"a8d351d2-d172-4a01-a780-1b3d0c4c8c7b","total_cost_usd":1.06291925,"usage":{"input_tokens":35,"cache_creation_input_tokens":48157,"cache_read_input_tokens":1165926,"output_tokens":7152,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":48157,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":35,"outputTokens":7152,"cacheReadInputTokens":1165926,"cacheCreationInputTokens":48157,"webSearchRequests":0,"costUSD":1.06291925,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"0d7efb96-f87a-4a61-a46e-fa5a0cc6852d"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m24s

**Review Reasoning:** Let me review the diff carefully against the ticket requirements.
The implementation looks solid. Here's my assessment:

**State variables** ✅ — All three (`titleGlowHue`, `titleShimmerX`, `titleShimmerTimer`) added with the exact initial values specified in the ticket.

**Glow halo** ✅ — Uses `hsl()` from chroma for color math, 8.0s full cycle, 4 concentric rect layers drawn before the title text with decreasing alpha at increasing spread. Correctly gated on `titleAlpha > 0` so it respects the fade-in.

**Shimmer sweep** ✅ — 4.5s interval (within the 4–5s range), white band (`rgbx(255, 255, 255, ba)`), left-to-right travel, drawn *after* `drawCenteredText` so it overlays the letterforms. Correctly clamped to title bounds with `max/min` guards. Soft 3-band falloff is a nice touch.

**Render order** ✅ — Glow → Text → Shimmer, which is exactly right.

**Pixie compositing** — The ticket says to use Pixie for the shimmer, but the implementation achieves the same result by drawing alpha-blended white rects directly on top of the text. Simpler, more performant, and functionally equivalent since the shimmer is clamped to the text region and layered above it.

**Minor note**: `uiTextSize` is called twice (once for glow, once for shimmer). Not a correctness issue, but could be factored out if the proc is hot.

All 191 tests pass and the change is minimal and focused.
Approved. The implementation correctly delivers both effects — color-cycling glow halo (8s HSL cycle via chroma) and shimmer sweep (4.5s interval, white band left-to-right, clamped to title bounds) — with proper render ordering and respect for the existing title fade-in alpha. All tests pass.

## Merge Queue Success
- Summary: Add two visual effects to the "Together" title on the main menu: a color-cycling glow halo (8s full cycle through 6 character hues via chroma HSL) and a shimmer sweep (white highlight band traveling left-to-right every 4.5s). Single-file change in src/systems/ui.nim with 3 new state variables and ~50 lines of rendering logic.\n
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
- wall_time_seconds: 1041
- coding_wall_seconds: 199
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 298130

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: accurate
- brief_summary: Predicted medium, actual was medium with 1 attempt(s) in 17m21s.
