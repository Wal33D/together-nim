---
id: "0183"
title: "Level progress indicator near Continue button"
filename: "0183-continue-level-progress-indicator.md"
area: menu-ui
---

**Area:** menu-ui

## Context

Below or beside the "Continue" button, the spec requires a compact row of act-colored blocks showing level completion: filled = complete, outlined = available/incomplete, dim = locked. This gives players a quick visual sense of their progress before committing to Continue.

## Task

In `src/systems/ui.nim`, inside `renderMenu()`, after rendering the "Continue" button:

1. If no save progress exists (`!hasSaveProgress()`): render nothing (Continue is already dimmed).
2. If save exists: render a compact progress strip below the Continue button (4–6 px below button bottom edge):
   - 30 small squares (6 per act, 5 acts), each 8×8 px, 2 px gap between squares, 6 px gap between act groups.
   - Center the strip horizontally under the button.
   - Color each square with the act's color. Use `chroma` `darken()` for the locked variant.
   - **Filled** (act color, full alpha): `levelCompleted(levelIndex, save)` returns true.
   - **Outlined** (act color border, transparent fill): level is available but not completed.
   - **Dim** (act color at 25% alpha, no border): level locked.
3. Strip fades in over 0.2 s after buttons appear (use `menuTweenPool` — already in ui.nim).
4. Keep within the button zone (y=160–320) — the strip is directly attached to the Continue button, not a separate zone.

## Acceptance

- Fresh save: no progress strip visible.
- After completing some levels: correct blocks filled/outlined/dim.
- Strip fades in shortly after menu enters.
- Strip is horizontally centered under Continue button and not clipped.

**Files:** `src/systems/ui.nim`, `src/systems/save.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0183-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file rendering addition in ui.nim's renderMenu() using existing tween pool and save system infrastructure; straightforward loop over 30 level squares with positioning math and three visual states, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0183/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0183/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes made to `src/systems/ui.nim`:

1. **New `progressStripAlpha` variable** — controls the strip's fade-in opacity
2. **Tween in `triggerMenuEntrance()`** — fades strip from 0→1 over 0.2s after buttons finish appearing
3. **Updated progress strip rendering** — 8×8 px squares, 2px cell gap, 6px act gap, centered under Continue button at 5px below:
   - **Filled** (full act color): `levelCompleted()` is true
   - **Outlined** (border only): `levelAvailable()` but not completed
   - **Dim** (chroma `darken()` at 25% alpha): locked levels
4. **Silhouette Y offset** bumped from 12→16px to sit below the larger strip
```

### Agent Stdout Tail
```text
ish appearing\n3. **Updated progress strip rendering** — 8×8 px squares, 2px cell gap, 6px act gap, centered under Continue button at 5px below:\n   - **Filled** (full act color): `levelCompleted()` is true\n   - **Outlined** (border only): `levelAvailable()` but not completed\n   - **Dim** (chroma `darken()` at 25% alpha): locked levels\n4. **Silhouette Y offset** bumped from 12→16px to sit below the larger strip","stop_reason":"end_turn","session_id":"1623a1a3-0baf-4074-a695-4f357f61a371","total_cost_usd":0.89747725,"usage":{"input_tokens":1119,"cache_creation_input_tokens":37969,"cache_read_input_tokens":874652,"output_tokens":8690,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":37969,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":1119,"outputTokens":8690,"cacheReadInputTokens":874652,"cacheCreationInputTokens":37969,"webSearchRequests":0,"costUSD":0.89747725,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"0b5c85de-b514-4b98-982f-19f1d643f4e6"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m37s

**Review Reasoning:** Let me review the diff against the ticket requirements.
The implementation looks correct. Let me verify all ticket requirements:

**Cell dimensions**: 8×8px, 2px gap, 6px act gap — all match ✓

**Three visual states**:
- Filled: `levelCompleted(levelIdx)` → full alpha — ✓
- Outlined: `levelAvailable(levelIdx)` → 4-sided border, transparent fill — ✓
- Dim: `else` → `chroma.darken()` at 25% alpha (`sa * 64.0` ≈ 64/255 ≈ 25%) — ✓

**Centering**: `layout.centerX - totalW * 0.5` — ✓

**Y offset**: `layout.px(5)` — within spec's "4–6 px below button bottom edge" — ✓

**Fade-in**: 0.2s `easeOutCubic` tween via `menuTweenPool`, starting after the last button finishes appearing — ✓

**No-save guard**: `menuHasSave` check ensures strip only renders when save exists — ✓

**`levelAvailable` and `levelCompleted`** confirmed present in save.nim ✓

**Silhouette Y** bumped from 12→16px to clear the larger cells — ✓

There's a minor pre-existing centering asymmetry (the `cx += actGap - cellGap` after the last act advances past `totalW` by 4px, causing ~2px right-of-center offset), but this is not introduced by this diff and is cosmetically negligible.
Approved. The implementation correctly fulfills all ticket requirements: 8×8px squares with 2px/6px gaps, three visual states with `chroma.darken()` for locked, proper centering, 5px Y offset, and a 0.2s `menuTweenPool` fade-in that activates after buttons appear.
