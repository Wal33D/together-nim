---
id: "0184"
title: "Per-character idle micro-animations on menu cards"
filename: "0184-menu-card-idle-micro-animations.md"
area: menu-ui
---

**Area:** menu-ui

## Context

Each character card in the menu ribbon should have a subtle idle personality animation that plays continuously. These are card-level visual effects (offset, scale, rotation of the card rectangle), not full character renders.

## Task

In `src/systems/ui.nim`, add a `cardIdleOffset(charIndex: int, t: float): Vec2` proc and a `cardIdleScale(charIndex: int, t: float): float` proc driven by `menuTime` (already in `Game`). Use staggered phase per card (`phase = charIndex * 0.8`).

Per-character animations (applied each frame during ribbon render):

| Character | Index | Animation |
|-----------|-------|-----------|
| Pip | 0 | Rapid small vertical bounces: `y = sin(t * 4.0 + phase) * 3.0` |
| Luca | 1 | Slow left–right sway: `x = sin(t * 1.2 + phase) * 4.0` |
| Bruno | 2 | Slow settle pulse: `scale = 1.0 + sin(t * 0.8 + phase) * 0.015` (slight weight-shift) |
| Cara | 3 | Quick upward dart: `y = -abs(sin(t * 2.5 + phase)) * 3.0` (asymmetric, always jumps up) |
| Felix | 4 | Very slow drift: `x = sin(t * 0.5 + phase) * 2.0` (relaxed) |
| Ivy | 5 | Graceful sine sway: `x = sin(t * 1.0 + phase) * 3.5`, slight counter-scale |

Apply `cardIdleOffset` as a positional offset to the card center. Apply `cardIdleScale` on top of the breathing scale (`±2%` sine already in `cardPhases`).

These are additive on top of existing card breathing — do not replace `cardPhases`.

## Acceptance

- Ribbon cards each move distinctly without appearing chaotic.
- Pip visibly bounces; Luca sways; Bruno pulses weight; Cara darts upward; Felix drifts lazily; Ivy sways gracefully.
- Animations are continuous and staggered — no two cards move identically in phase.

**Files:** `src/systems/ui.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0184-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change adding two small procs with explicit sine-wave formulas provided in the spec, plus wiring them into the existing ribbon render loop — straightforward math, no integration risk, one attempt expected.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change adding two small procs with explicit sine-wave formulas provided in the spec, plus wiring them into the existing ribbon render loop — straightforward math, no integration risk, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0184/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0184/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The changes in `src/systems/ui.nim`:

1. **Added `cardIdleOffset` proc** (line 101) — returns per-character positional offsets driven by `menuTime` with staggered phase (`charIndex * 0.8`): Pip bounces vertically, Luca sways horizontally, Cara darts upward, Felix drifts slowly, Ivy sways gracefully.

2. **Added `cardIdleScale` proc** (line 113) — returns per-character scale multiplier: Bruno gets a slow settle pulse (`±1.5%`), Ivy gets a slight counter-scale (`-0.8%`), others return `1.0`.

3. **Updated `renderCastCard`** (line 698) — replaced the inline ad-hoc idle animations with calls to the new procs. The idle scale is multiplied on top of the breathing scale, and idle offsets are added to the card position. Both are disabled for selected/locked cards.
```

### Agent Stdout Tail
```text
) — returns per-character scale multiplier: Bruno gets a slow settle pulse (`±1.5%`), Ivy gets a slight counter-scale (`-0.8%`), others return `1.0`.\n\n3. **Updated `renderCastCard`** (line 698) — replaced the inline ad-hoc idle animations with calls to the new procs. The idle scale is multiplied on top of the breathing scale, and idle offsets are added to the card position. Both are disabled for selected/locked cards.","stop_reason":"end_turn","session_id":"f4770807-3853-4f32-9efc-378fe4d98455","total_cost_usd":0.4346115,"usage":{"input_tokens":19,"cache_creation_input_tokens":19800,"cache_read_input_tokens":405933,"output_tokens":4312,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":19800,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":19,"outputTokens":4312,"cacheReadInputTokens":405933,"cacheCreationInputTokens":19800,"webSearchRequests":0,"costUSD":0.4346115,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"407f6386-675a-418b-b6e4-0599c588a665"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 42s

**Review Reasoning:** The diff matches the ticket requirements precisely:

- `cardIdleOffset` implements all 6 characters with exact spec formulas and correct staggered phase (`float(charIndex) * 0.8`)
- `cardIdleScale` handles Bruno (slow settle pulse) and Ivy (counter-scale) correctly
- Integration in `renderCastCard` multiplies `idleScl` onto `scaledW`/`scaledH` which already carry the breathing scale — additive, not replacing `cardPhases`
- Offsets applied additively to card position
- Both animations disabled for selected/locked cards
- Old ad-hoc inline animations (with different, non-spec formulas) are cleanly replaced
- Stale `mt` variable removed; remaining `menuTime.float32` usage at the Felix blink is correct
Approved. The implementation is a clean, spec-faithful extraction of the idle micro-animation logic into dedicated procs, with correct wiring on top of the existing breathing system.

## Merge Queue Success
- Summary: Added cardIdleOffset and cardIdleScale procs with spec-matching per-character idle animations (Pip bounces, Luca sways, Bruno pulses, Cara darts up, Felix drifts, Ivy sways with counter-scale). Animations are staggered by phase = charIndex * 0.8 and applied additively on top of existing card breathing.\n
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
- wall_time_seconds: 200
- coding_wall_seconds: 91
- test_wall_seconds: 22
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 359807

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 3m20s.
