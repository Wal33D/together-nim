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
