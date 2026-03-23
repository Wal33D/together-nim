---
id: "0131"
title: "Scene-specific mid-ground silhouette shapes"
filename: "0131-scene-specific-silhouettes.md"
status: ready
priority: low
area: visual-effects
---

# Scene-specific mid-ground silhouette shapes

**Area:** visual-effects

## Context

`renderMidGroundSilhouettes` in `src/systems/backdrop.nim` (line 299) draws identical rect columns for every backdrop scene. All five acts share the same silhouette vocabulary (plain rectangles of varying widths), so a dawnMeadow and an aetherPlane look structurally the same. Per-scene shape variation makes the mid-ground layer feel purposefully designed rather than generic.

## What to do

Modify `renderMidGroundSilhouettes` in `src/systems/backdrop.nim` to accept the current `BackdropScene` and vary shape geometry per scene:

- `dawnMeadow` — tapered tree silhouettes: for each column draw a wide base rect and a narrower top rect (2:1 width ratio) to suggest treetops.
- `riverValley` — rounded bush mounds: draw 2–3 stacked rects of decreasing width, centered horizontally, like a dome profile.
- `stoneRuins` — broken columns: draw the main pillar rect with a 30–50% narrower cap rect offset slightly left or right (alternating, seeded from index).
- `nightSky` — crystal spires: draw a tall narrow base with a short pointed tip (a 4-pixel-wide rect above the main column).
- `aetherPlane` — floating disconnected blocks: draw 2 separate rects vertically separated by a seeded gap of 10–20px.

All geometry uses `seededVal` for deterministic layout. Pass the `BackdropScene` from `renderBackdrop` (it is already available via `theme.scene`).

**Files:** `src/systems/backdrop.nim`

## Acceptance criteria

- Each backdrop scene renders visually distinct mid-ground silhouette profiles.
- Shapes scroll at the same 0.4x parallax rate as before.
- `seededVal` drives all shape parameters — same level always produces the same layout.
- `make test` passes (no compilation errors; no runtime changes to game logic).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0131-scene-specific-mid-ground-silhouette-shapes

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change to backdrop.nim with five distinct but structurally similar shape-drawing branches using existing seededVal infrastructure; moderate logic complexity from per-scene geometry math but no cross-module integration risk.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change to backdrop.nim adding five per-scene shape-drawing branches within an existing proc, using already-available seededVal and BackdropScene infrastructure; moderate geometry logic but no cross-module risk, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0131/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0131/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The single-file change to `src/systems/backdrop.nim` adds a `scene: BackdropScene` parameter to `renderMidGroundSilhouettes` and branches on it to draw five distinct silhouette profiles:

- **dawnMeadow** — tapered trees (wide base + half-width top)
- **riverValley** — bush mounds (2–3 stacked rects shrinking upward)
- **stoneRuins** — broken columns (pillar + narrower cap offset alternately left/right)
- **nightSky** — crystal spires (column + 4px tip)
- **aetherPlane** — floating blocks (two rects separated by a seeded 10–20px gap)

All tests pass, parallax rate unchanged, all randomness via `seededVal`.
```

### Agent Stdout Tail
```text
ide base + half-width top)\n- **riverValley** — bush mounds (2–3 stacked rects shrinking upward)\n- **stoneRuins** — broken columns (pillar + narrower cap offset alternately left/right)\n- **nightSky** — crystal spires (column + 4px tip)\n- **aetherPlane** — floating blocks (two rects separated by a seeded 10–20px gap)\n\nAll tests pass, parallax rate unchanged, all randomness via `seededVal`.","stop_reason":"end_turn","session_id":"65f1159c-96de-4591-a5b9-04ee32873dee","total_cost_usd":0.45147250000000005,"usage":{"input_tokens":12,"cache_creation_input_tokens":28866,"cache_read_input_tokens":253400,"output_tokens":5772,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":28866,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":12,"outputTokens":5772,"cacheReadInputTokens":253400,"cacheCreationInputTokens":28866,"webSearchRequests":0,"costUSD":0.45147250000000005,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"6a9fd97d-aa76-4447-b77d-1dab714fc384"}
```
