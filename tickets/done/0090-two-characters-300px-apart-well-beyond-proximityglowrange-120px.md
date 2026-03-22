---
id: "0087"
title: "Add proximity glow behavior tests"
filename: "0087-proximity-glow-tests.md"
area: limbic-resonance
---

**Area:** limbic-resonance

## Goal

Add unit tests verifying that the proximity glow system drives `glowScale` and `glowAlpha` toward the correct target values based on character distance, and that the full-group gold mix activates when all characters are within range.

## Context

The proximity glow system in `src/game.nim` (lines 829–890) sets target values for `glowScale`, `glowAlpha`, and `glowGoldMix` and lerps toward them at 4.0/s. The logic is:

- **Alone** (minDist > 120px): `targetScale = 1.2`, `targetAlpha = 0.08`
- **Companion** (minDist ≤ 120px): `targetScale = 1.8 + 1.0 * t`, `targetAlpha = 0.15 + 0.10 * t` where `t = 1.0 - dist/120.0`
- **Full group** (all active within range of at least one other): `targetGoldMix = 0.15`, alpha boosted by 1.3×

These behaviours are exercised by gameplay but have no dedicated tests.

## What to do

Add a new suite `"proximity glow"` at the bottom of `tests/test_game.nim`:

```nim
suite "proximity glow":
  proc makePlayingGame(chars: seq[Character]): Game =
    ## Helper: game in playing state with a flat platform.
    result = newGame()
    result.state = playing
    result.currentLevel = 0
    result.currentLevelState = Level(
      platforms: @[Platform(x: 0.0, y: 400.0, width: 800.0, height: 20.0)],
      hazards: @[], exits: @[], buttons: @[], doors: @[],
      movingPlatforms: @[],
      levelWidth: 800.0, levelHeight: 500.0,
    )
    result.characters = chars
    result.activeCharacterIndex = 0

  test "alone character glow lerps toward dim, small target":
    # Two characters 300px apart — well beyond ProximityGlowRange (120px).
    var pip = newCharacter("pip")
    pip.x = 50.0; pip.y = 370.0; pip.grounded = true
    var luca = newCharacter("luca")
    luca.x = 400.0; luca.y = 370.0; luca.grounded = true
    var g = makePlayingGame(@[pip, luca])

    # Advance enough frames for lerp to converge (4.0/s rate, ~60 frames)
    for _ in 0..120:
      g.update(FIXED_TIMESTEP)

    # Both characters should approach the lonely targets
    check g.characters[0].glowScale < 1.5   # converging toward 1.2
    check g.characters[0].glowAlpha < 0.12  # converging toward 0.08
    check g.characters[1].glowScale < 1.5
    check g.characters[1].glowAlpha < 0.12

  test "close characters glow larger and brighter":
    # Two characters 30px apart — well within ProximityGlowRange (120px).
    var pip = newCharacter("pip")
    pip.x = 50.0; pip.y = 370.0; pip.grounded = true
    var luca = newCharacter("luca")
    luca.x = 80.0; luca.y = 370.0; luca.grounded = true
    var g = makePlayingGame(@[pip, luca])

    for _ in 0..120:
      g.update(FIXED_TIMESTEP)

    # t ≈ 0.75 at 30px → targetScale ≈ 2.55, targetAlpha ≈ 0.225
    check g.characters[0].glowScale > 2.0
    check g.characters[0].glowAlpha > 0.18
    check g.characters[1].glowScale > 2.0

  test "full group activates gold mix":
    # Three characters all within 50px of each other.
    var pip = newCharacter("pip")
    pip.x = 50.0; pip.y = 370.0; pip.grounded = true
    var luca = newCharacter("luca")
    luca.x = 90.0; luca.y = 370.0; luca.grounded = true
    var bruno = newCharacter("bruno")
    bruno.x = 130.0; bruno.y = 370.0; bruno.grounded = true
    var g = makePlayingGame(@[pip, luca, bruno])

    for _ in 0..120:
      g.update(FIXED_TIMESTEP)

    # Full group — gold mix should be rising toward 0.15
    check g.characters[0].glowGoldMix > 0.05
    check g.characters[1].glowGoldMix > 0.05
    check g.characters[2].glowGoldMix > 0.05

  test "separated characters have no gold mix":
    var pip = newCharacter("pip")
    pip.x = 50.0; pip.y = 370.0; pip.grounded = true; pip.glowGoldMix = 0.1
    var luca = newCharacter("luca")
    luca.x = 600.0; luca.y = 370.0; luca.grounded = true; luca.glowGoldMix = 0.1
    var g = makePlayingGame(@[pip, luca])

    for _ in 0..120:
      g.update(FIXED_TIMESTEP)

    check g.characters[0].glowGoldMix < 0.02
    check g.characters[1].glowGoldMix < 0.02

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0090-two-characters-300px-apart-well-beyond-proximityglowrange-120px

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file test addition with all test code provided verbatim in the ticket; only risk is minor compilation mismatches with field names or constructors requiring a quick fix attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0090-two-characters-300px-apart-well-beyond-proximityglowrange-120px/.scriptorium/logs/0090/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0090-two-characters-300px-apart-well-beyond-proximityglowrange-120px/.scriptorium/logs/0090/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added the `"proximity glow"` test suite with 4 tests to `tests/test_game.nim`:

1. **alone character glow lerps toward dim, small target** — verifies characters 300px apart converge to lonely glow values
2. **close characters glow larger and brighter** — verifies characters 30px apart get expanded/brightened glow
3. **full group activates gold mix** — verifies 3 characters within range trigger gold tint
4. **separated characters have no gold mix** — verifies gold mix decays when characters are far apart

All 30 tests pass. Changes committed and submitted for merge.
```

### Agent Stdout Tail
```text
ters 300px apart converge to lonely glow values\n2. **close characters glow larger and brighter** — verifies characters 30px apart get expanded/brightened glow\n3. **full group activates gold mix** — verifies 3 characters within range trigger gold tint\n4. **separated characters have no gold mix** — verifies gold mix decays when characters are far apart\n\nAll 30 tests pass. Changes committed and submitted for merge.","stop_reason":"end_turn","session_id":"f94f0637-0788-4c75-b365-e82aca8a5bd8","total_cost_usd":0.37612975,"usage":{"input_tokens":18,"cache_creation_input_tokens":20299,"cache_read_input_tokens":308542,"output_tokens":3796,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":20299,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":18,"outputTokens":3796,"cacheReadInputTokens":308542,"cacheCreationInputTokens":20299,"webSearchRequests":0,"costUSD":0.37612975,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"cf06bb8e-d365-493f-99b0-520c3074c214"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 20s

## Merge Queue Success
- Summary: Added 4 proximity glow behavior tests verifying: alone characters lerp toward dim/small targets, close characters glow larger/brighter, full group activates gold mix, and separated characters have no gold mix. All tests pass.\n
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
- wall_time_seconds: 147
- coding_wall_seconds: 73
- test_wall_seconds: 19
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 94519

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 2m27s.
