---
id: "0179"
title: "Remove menu title colored glow and add dark drop shadow"
filename: "0179-title-remove-glow-add-shadow.md"
area: menu-ui
---

**Area:** menu-ui

## Context

`renderMenu()` in `src/systems/ui.nim` currently draws a color-cycling glow halo and shimmer sweep behind the "TOGETHER" title. The spec requires clean white text with **no colored glow** — only a subtle dark drop shadow for depth.

## Task

1. In `src/systems/ui.nim`, locate the title glow/shimmer code inside `renderMenu()` (the color-cycling halo and shimmer sweep). Delete it entirely.
2. Replace with a single dark drop shadow: draw the title string once in `rgba(0, 0, 0, 0.25)` at offset `(2, 3)` before drawing the white title on top.
3. The white title text must remain alpha-animated (0.6 s ease-out-cubic fade on menu enter) — keep that tween; only remove the glow/shimmer.
4. Confirm no other proc re-adds a colored halo to the title.

## Acceptance

- Menu opens: title fades in as crisp white.
- No colored glow, no shimmer sweep, no color cycling behind the title.
- Subtle dark shadow visible at 2–3 px offset.

**Files:** `src/systems/ui.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0179-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in ui.nim: delete existing glow/shimmer code block and add two lines for a dark drop shadow draw call, with a quick grep to confirm no other proc re-adds the halo.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0179/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0179/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes in `src/systems/ui.nim`:

- **Deleted** the color-cycling glow halo (lines 828–840) and shimmer sweep (lines 844–855) from `renderMenu()`
- **Deleted** the glow/shimmer timing update block (lines 806–819)
- **Deleted** the three state variables: `titleGlowHue`, `titleShimmerX`, `titleShimmerTimer`
- **Added** a dark drop shadow drawn at `(2, 3)` px offset with `rgba(0, 0, 0, 0.25 * titleAlpha)` before the white title
- **Preserved** the `menuTitleAlpha` ease-out-cubic fade tween unchanged
```

### Agent Stdout Tail
```text
mmer sweep (lines 844–855) from `renderMenu()`\n- **Deleted** the glow/shimmer timing update block (lines 806–819)\n- **Deleted** the three state variables: `titleGlowHue`, `titleShimmerX`, `titleShimmerTimer`\n- **Added** a dark drop shadow drawn at `(2, 3)` px offset with `rgba(0, 0, 0, 0.25 * titleAlpha)` before the white title\n- **Preserved** the `menuTitleAlpha` ease-out-cubic fade tween unchanged","stop_reason":"end_turn","session_id":"d5b571e6-da73-4ca9-a9ff-5994dea84a50","total_cost_usd":0.5150440000000001,"usage":{"input_tokens":20,"cache_creation_input_tokens":27608,"cache_read_input_tokens":451788,"output_tokens":4660,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":27608,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":20,"outputTokens":4660,"cacheReadInputTokens":451788,"cacheCreationInputTokens":27608,"webSearchRequests":0,"costUSD":0.5150440000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"4c9386b9-0fa8-49f6-8a3f-3bc076f27ba6"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 37s

**Review Reasoning:** The diff cleanly satisfies all ticket requirements:

1. **Glow halo deleted** — `titleGlowHue` state variable, `GlowCycleSec` constant, and the `sk.drawRect` call with `hsl(titleGlowHue * 360.0, ...)` color are all gone.

2. **Shimmer sweep deleted** — `titleShimmerX`, `titleShimmerTimer`, `ShimmerInterval`, `ShimmerDuration`, and the shimmer draw block are all removed.

3. **Dark drop shadow added** — `shadowAlpha = uint8(float(titleAlpha) * 0.25)` correctly applies the 0.25 factor, and the shadow is drawn via `drawCenteredText` at `heroCenter + layout.px(2)` / `titleY + layout.px(3)` — matching the spec's `(2, 3)` px offset. Crucially, `shadowAlpha` is derived from `titleAlpha` so the shadow fades in with the title (correct behavior).

4. **White title preserved** — `drawCenteredText(..., rgbx(246, 248, 251, titleAlpha))` remains unchanged, keeping the alpha-animated fade.

5. **Tween untouched** — `menuTitleAlpha` and its ease-out-cubic tween are not modified.

The implementation is minimal, focused, and correct.
Approved. The changes correctly remove the color-cycling glow halo and shimmer sweep, replace them with a properly alpha-scaled dark drop shadow at (2, 3) px offset, and leave the title fade-in tween intact.
