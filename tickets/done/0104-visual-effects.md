---
id: "0104"
title: "Add aetherPlane backdrop scene for Act 5"
filename: "0104-act5-backdrop-scene.md"
---

**Area:** visual-effects
**Priority:** medium

## Goal

Add a fifth `BackdropScene` variant — `aetherPlane` — with a bright, near-white prismatic theme that matches Act 5 (Transcendence). Currently Acts 3–5 (levels 13–30) all fall through to `nightSky`, which is dark and mismatched with Act 5's white/prismatic `ActColors` entry.

## What to do

In `src/systems/backdrop.nim`:

1. Add `aetherPlane` to the `BackdropScene` enum.
2. Add a case for `aetherPlane` in `themeForScene` with a light, near-white palette:
   - `skyTop`: near-white with a faint blue tint (e.g. `(230, 235, 255)`)
   - `skyBottom`: soft pale lavender (e.g. `(210, 218, 248)`)
   - `haze`: bright white (e.g. `(248, 248, 255)`)
   - `horizon`: muted silver-blue (e.g. `(180, 190, 220)`)
   - `silhouette`: pale indigo (e.g. `(160, 168, 210)`)
   - `glow`: pure white (e.g. `(255, 255, 255)`)
3. Add a case for `aetherPlane` in `renderCelestialBody`: render a large centered diffuse glow using `renderGlow` at the top-center of the screen.
4. Add a case for `aetherPlane` in `renderStars`: render 20 small bright "motes" (white/pale blue, steady alpha ~40) spread across the screen — not twinkling (no `sin` modulation needed).
5. Add a case for `aetherPlane` in `renderAurora`: render 6 soft vertical bands across the full screen width at very low alpha (≤12) using the haze color.
6. Add a case for `aetherPlane` in `renderMist`: use a higher alpha (30+) to give a cloud-like effect, and use the haze color.
7. Add a case for `aetherPlane` in `renderAmbientStrata`: two overlapping horizontal bands in the mid-sky area using the haze color at alpha 16.

## Naming convention

Follow existing `BackdropScene`/`BackdropTheme` naming patterns in the file. All new proc doc comments must be complete sentences ending in a period, placed inside the proc body with `##`.

## Testing

Temporarily change `levelBackdropScene` to return `aetherPlane` for level 25, launch the game, and play level 25 to verify the sky looks bright and prismatic, distinct from `nightSky`.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0104-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 15
- reasoning: Single-file change but requires adding cases in 7 different procs following existing BackdropScene patterns — straightforward pattern-following with moderate volume, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0104-visual-effects/.scriptorium/logs/0104/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0104-visual-effects/.scriptorium/logs/0104/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added the `aetherPlane` backdrop scene with:

- **Enum**: `aetherPlane` added to `BackdropScene`
- **Theme**: Bright near-white prismatic palette (pale blue sky, white haze/glow, silver-blue horizon, pale indigo silhouette)
- **Level mapping**: Levels 25-30 now use `aetherPlane` instead of falling through to `nightSky`
- **Celestial body**: Large centered diffuse glow at top-center
- **Stars**: 20 steady white/pale-blue motes at alpha 40 (no twinkling)
- **Aurora**: 6 soft full-height vertical bands at alpha 12
- **Mist**: Higher alpha (30+) for cloud-like effect using haze color
- **Ambient strata**: Two overlapping horizontal bands at alpha 16
- **Horizon bands**: Parallax value of 0.06
- **Test**: Verifies levels 25 and 30 map to `aetherPlane`
```

### Agent Stdout Tail
```text
al body**: Large centered diffuse glow at top-center\n- **Stars**: 20 steady white/pale-blue motes at alpha 40 (no twinkling)\n- **Aurora**: 6 soft full-height vertical bands at alpha 12\n- **Mist**: Higher alpha (30+) for cloud-like effect using haze color\n- **Ambient strata**: Two overlapping horizontal bands at alpha 16\n- **Horizon bands**: Parallax value of 0.06\n- **Test**: Verifies levels 25 and 30 map to `aetherPlane`","stop_reason":"end_turn","session_id":"2accdd20-6974-41be-a00b-dfdd1040432f","total_cost_usd":0.806273,"usage":{"input_tokens":24,"cache_creation_input_tokens":40180,"cache_read_input_tokens":750406,"output_tokens":7193,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":40180,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":24,"outputTokens":7193,"cacheReadInputTokens":750406,"cacheCreationInputTokens":40180,"webSearchRequests":0,"costUSD":0.806273,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"6ff639cf-ffb9-4eab-ac09-36f8ff67c56a"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 55s

## Merge Queue Success
- Summary: Add aetherPlane BackdropScene for Act 5 (levels 25-30) with a bright near-white prismatic palette. Added cases in all 7 rendering procs (themeForScene, renderCelestialBody, renderStars, renderAurora, renderHorizonBands, renderMist, renderAmbientStrata) and updated levelBackdropScene to map levels 25-30 to the new scene. Includes test coverage.\n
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
- wall_time_seconds: 242
- coding_wall_seconds: 141
- test_wall_seconds: 19
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 307345

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was trivial with 1 attempt(s) in 4m2s.
