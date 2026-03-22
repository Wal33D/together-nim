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
