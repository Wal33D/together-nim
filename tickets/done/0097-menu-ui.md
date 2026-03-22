---
id: "0097"
filename: "0097-menu-bouncing-characters-background.md"
title: "Animated bouncing characters in menu background"
area: menu-ui
---

**Area:** menu-ui

## Goal

Add slowly drifting, gently bouncing character shapes to the menu background — rendered on the Boxy layer (not Silky overlay) so they feel like world-space decoration behind the UI.

## What to build

### Background entity state (new module-level vars in `src/systems/renderer.nim` or `src/game.nim`)

```nim
type
  BgChar = object
    pos: Vec2
    vel: Vec2
    charIdx: int    # 0-5, maps to character color
    size: float     # 24..56 px — smaller = further back (slower)
    alpha: float    # 0.5..0.7

var
  bgChars: array[8, BgChar]
  bgCharsInit: bool = false

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0097-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Requires new data structure, initialization, per-frame update loop with bounce physics, and Boxy-layer rendering across 1-2 files — straightforward but multi-component; one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0097-menu-ui/.scriptorium/logs/0097/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0097-menu-ui/.scriptorium/logs/0097/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The implementation adds to `src/systems/renderer.nim`:

- **`BgChar` type** with `Vec2` position/velocity, character color index, size (24-56px), and alpha (0.5-0.7)
- **8 background characters** initialized lazily on first menu render with random positions, drift velocities scaled by size (smaller = slower = further back), and cycling through the 6 character colors
- **Bounce physics** — shapes reverse direction when hitting screen edges
- **Boxy-layer rendering** — drawn after the gradient background but before the fog panels, so they feel like world-space decoration behind the UI
```

### Agent Stdout Tail
```text
aracters** initialized lazily on first menu render with random positions, drift velocities scaled by size (smaller = slower = further back), and cycling through the 6 character colors\n- **Bounce physics** — shapes reverse direction when hitting screen edges\n- **Boxy-layer rendering** — drawn after the gradient background but before the fog panels, so they feel like world-space decoration behind the UI","stop_reason":"end_turn","session_id":"bc0eeb21-07de-4f3c-9cf3-6e842e940fa9","total_cost_usd":0.8529577500000001,"usage":{"input_tokens":22,"cache_creation_input_tokens":42725,"cache_read_input_tokens":750233,"output_tokens":8428,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":42725,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":22,"outputTokens":8428,"cacheReadInputTokens":750233,"cacheCreationInputTokens":42725,"webSearchRequests":0,"costUSD":0.8529577500000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"35955f5f-78f6-469f-a434-a37ad1e25f66"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m17s

## Merge Queue Success
- Summary: Added 8 animated bouncing character-colored shapes to the menu background, rendered on the Boxy layer behind UI panels. Each shape drifts slowly and bounces off screen edges, with smaller shapes moving slower to create a depth illusion. Uses character palette colors at 50-70% alpha.\n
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
- wall_time_seconds: 337
- coding_wall_seconds: 172
- test_wall_seconds: 19
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 350039

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 5m37s.
