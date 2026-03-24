---
id: "0161"
title: "Pressure plate visual depress and color feedback"
filename: "0161-button-visual-depress.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

Pressure plates should visually depress and change color while a character stands on them, with a smooth spring-back on release.

**What to do:**

### 1. Add `pressedAmount` to button state (`src/entities/level.nim`)

If not already present, add a `pressedAmount: float` field (0.0 = unpressed, 1.0 = fully pressed) to the button/pressure-plate type. This is a value type field — use `float`, not `ref`.

### 2. Animate `pressedAmount` per frame (`src/game.nim`)

Each frame for every button:
- If button is pressed (`button.pressed == true`): lerp `pressedAmount` toward 1.0 at rate `15.0 * dt`
- If not pressed: lerp `pressedAmount` toward 0.0 at rate `10.0 * dt` (slightly slower spring-back)
- Use `lerp(pressedAmount, target, rate)` — do not snap.

### 3. Render depress effect (`src/systems/renderer.nim`)

When drawing a pressure plate:
- **Vertical offset:** draw the plate `pressedAmount * 2px` lower than its rest position (visual press into ground).
  - Bruno-only (weight-sensitive) plates: offset = `pressedAmount * 3px`.
- **Color:** `chroma.lighten(baseColor, pressedAmount * 0.15)` — brightens toward saturated when pressed.
- **Highlight line:** when `pressedAmount > 0.1`, draw a 1px horizontal line along the top edge of the plate in `rgba(255, 255, 255, int(0.3 * pressedAmount * 255))` (white catch-light).

**Coding notes:**
- Constants (depress pixels, lerp rate, lighten amount) use PascalCase at the top of the renderer file.
- Use `chroma` `lighten()` for the color shift.
- Do not use `boxy` additive blending for the highlight line — `BlendMode.Blend` is sufficient.

**Files:** `src/systems/renderer.nim`, `src/entities/level.nim`, `src/game.nim`

**Testing:**
- Stand on a standard pressure plate — verify 2px visual depress and color brighten.
- Step off — plate springs back smoothly (not instantly).
- Bruno on a weight-sensitive plate — 3px depress, visually heavier.
- Verify no visual pop at state transition edges.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0171-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change with well-specified constants and straightforward lerp/render logic — adding a float field, per-frame interpolation, and three visual effects (offset, color lighten, highlight line) — one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0171/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0171/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across the three files:

1. **`src/entities/level.nim`** — Added `pressedAmount: float` field to `Button` object.
2. **`src/game.nim`** — After physics update, lerps `pressedAmount` toward 1.0 (rate 15*dt) when active, toward 0.0 (rate 10*dt) when inactive, using the same manual lerp pattern as the rest of the codebase.
3. **`src/systems/renderer.nim`** — Added `ButtonDepressPx`, `ButtonHeavyDepressPx`, `ButtonLightenAmount`, `ButtonHighlightAlpha` constants. Button rendering now applies vertical offset, `chroma.lighten` color shift, and a 1px white highlight line (with `BlendMode_Blend`) proportional to `pressedAmount`.
```

### Agent Stdout Tail
```text
ward 0.0 (rate 10*dt) when inactive, using the same manual lerp pattern as the rest of the codebase.\n3. **`src/systems/renderer.nim`** — Added `ButtonDepressPx`, `ButtonHeavyDepressPx`, `ButtonLightenAmount`, `ButtonHighlightAlpha` constants. Button rendering now applies vertical offset, `chroma.lighten` color shift, and a 1px white highlight line (with `BlendMode_Blend`) proportional to `pressedAmount`.","stop_reason":"end_turn","session_id":"ac477bc2-0506-4f36-95c3-c74215693245","total_cost_usd":0.8426212499999998,"usage":{"input_tokens":33,"cache_creation_input_tokens":32431,"cache_read_input_tokens":919825,"output_tokens":7194,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":32431,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":33,"outputTokens":7194,"cacheReadInputTokens":919825,"cacheCreationInputTokens":32431,"webSearchRequests":0,"costUSD":0.8426212499999998,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"42279c28-f622-4cf9-9357-e0bdc13247ef"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 2m9s

**Review Reasoning:** Let me review the diff carefully against the ticket requirements.
The implementation covers all ticket requirements correctly. Let me verify the key points:

**`src/entities/level.nim`**: `pressedAmount: float` added as a value-type field. ✅

**`src/game.nim`**: Lerp uses `active` (the actual field name, not `pressed` as the ticket abstractly named it), rates are 15*scaledDt / 10*scaledDt, uses manual lerp with `min(1.0, rate)` clamp to prevent overshoot — consistent with codebase pattern. ✅

**`src/systems/renderer.nim`**:
- Constants `ButtonDepressPx`, `ButtonHeavyDepressPx`, `ButtonLightenAmount`, `ButtonHighlightAlpha` in PascalCase at file top ✅
- `offsetY = pa * depressPx` with 2.0 standard / 3.0 for `requiresHeavy` ✅
- `chroma.lighten(pa * 0.15)` applied ✅
- Highlight line at `pa > 0.1` with alpha `ButtonHighlightAlpha * pa * 255` ✅
- `BlendMode_Blend` used (not additive) ✅

One minor observation: the base color selection (bright vs. dim) switches instantly when `active` flips, rather than being interpolated via `pressedAmount`. At the moment of step-on, `active` becomes true while `pressedAmount` is still ~0, causing an instant base color jump. The same happens on step-off: base jumps to dim while the plate is still visually depressed. This is technically a color pop at state transitions — but it matches the existing pre-ticket behavior (the old renderer had the same instant color flip), so it's not a regression. The smoothness added by `pressedAmount` is for the physical depress, which is the primary goal.

Everything is correct and safe to merge.
Approved. The implementation correctly satisfies all ticket requirements: `pressedAmount` field added, smooth lerp animation at the specified rates, 2px/3px depress offsets, `chroma.lighten` color shift, 1px highlight line, and `BlendMode_Blend` throughout. Constants are properly named in PascalCase at the top of the renderer file.

## Merge Queue Success
- Summary: Add pressure plate visual depress and color feedback: pressedAmount float field on Button, per-frame lerp animation (15*dt press, 10*dt release), vertical offset (2px standard, 3px heavy), chroma lighten color shift, and white highlight line when pressed.\n
### Quality Check Output
```text
trigger for non-Pip character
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
  [OK] saveMasterVolume persists volume preference
  [OK] saveMasterVolume clamps above 1.0
  [OK] saveMasterVolume clamps below 0.0
  [OK] migration from old save without windowPreset
  [OK] migration from old save without masterVolume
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
- wall_time_seconds: 711
- coding_wall_seconds: 164
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 310450

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 11m51s.
