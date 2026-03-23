---
id: "0099"
filename: "0099-menu-card-breathing-silhouettes.md"
title: "Character card breathing animation and locked silhouettes"
area: menu-ui
---

**Area:** menu-ui

## Goal

Make character cards in the main menu feel alive:
- Each card breathes (±2% scale, 2s sine cycle, staggered phase per card).
- Locked characters render as dark silhouettes with a "?" label instead of their normal card.

## What exists

`src/systems/ui.nim` renders 6 character cards with `menuCardOffsets` entrance animation and `menuCardHoverAlphas` for hover brightening. Cards are positioned in a row near the bottom of the screen.

## What to change

### `src/systems/ui.nim`

1. Add state:
   ```nim
   var
     cardPhases: array[6, float]  # staggered sine phase per card, init at startup

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0099-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file change in ui.nim adding a sine-based scale oscillation to existing card rendering and a conditional branch for locked silhouettes — both features build directly on existing menuCardOffsets/menuCardHoverAlphas patterns with no cross-module integration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0099/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0099/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes in `src/systems/ui.nim`:

- **Breathing animation**: Fixed sine cycle from 4s to 2s (`time * PI`), added `cardPhases` array initialized with staggered offsets (`i * PI/3`) in `triggerMenuEntrance`.
- **Locked silhouettes**: Added `isCharLocked` using `savedContinueLevel()` against `CharUnlockLevels` (derived from first level each character appears in). Locked cards render as dark panels with a centered "?" label and return early before hover/glow/name rendering.
```

### Agent Stdout Tail
```text
sine cycle from 4s to 2s (`time * PI`), added `cardPhases` array initialized with staggered offsets (`i * PI/3`) in `triggerMenuEntrance`.\n- **Locked silhouettes**: Added `isCharLocked` using `savedContinueLevel()` against `CharUnlockLevels` (derived from first level each character appears in). Locked cards render as dark panels with a centered \"?\" label and return early before hover/glow/name rendering.","stop_reason":"end_turn","session_id":"2d02c075-89d4-40a9-b0b3-55fc0d59a9ea","total_cost_usd":0.9550660000000001,"usage":{"input_tokens":31,"cache_creation_input_tokens":41034,"cache_read_input_tokens":964147,"output_tokens":8655,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":41034,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":31,"outputTokens":8655,"cacheReadInputTokens":964147,"cacheCreationInputTokens":41034,"webSearchRequests":0,"costUSD":0.9550660000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"35f1dcc4-b032-469a-8b41-c64bffed19b4"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m17s

**Review Reasoning:** Reviewing the diff against ticket requirements:

**Breathing animation (±2% scale, 2s sine cycle, staggered phase):**
- Old formula: `time * PI / 2.0` → 4s cycle. New: `time * PI` → 2s cycle (period = 2π/π = 2s) ✓
- `cardPhases[i] = float(i) * PI / 3.0` gives 6 evenly-distributed staggered phases ✓
- Initialized in `triggerMenuEntrance` so phases reset consistently ✓
- `±0.02` amplitude = ±2% scale ✓

**Locked silhouettes with "?" label:**
- `isCharLocked` uses `savedContinueLevel() < CharUnlockLevels[idx]` — clean save-aware check ✓
- `CharUnlockLevels[0] = 0` means Pip is always unlocked (progress ≥ 0) ✓
- Dark silhouette panel rendered, "?" centered, early `return` stops hover/glow/name rendering ✓

**Code conventions:**
- `const` block with PascalCase (`CharUnlockLevels`) ✓
- `##` doc comment inside proc ✓
- `fill`/`border` correctly moved to a new `let` block after the early return ✓

The implementation is minimal and correct. Locked cards also subtly breathe (since `pos`/`size` are computed before the lock check), which is a reasonable design choice — silhouettes feel equally alive.
Approved. Both ticket requirements are correctly implemented: the breathing animation is fixed to 2s cycle with properly staggered phases, and locked characters render as dark silhouettes with "?" labels and early return to skip all normal card rendering.

## Merge Queue Success
- Summary: Add character card breathing animation with 2s sine cycle and staggered phases, plus locked character silhouettes with "?" label based on save progress.\n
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
- wall_time_seconds: 412
- coding_wall_seconds: 190
- test_wall_seconds: 20
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 323791

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: accurate
- brief_summary: Predicted easy, actual was easy with 1 attempt(s) in 6m52s.
