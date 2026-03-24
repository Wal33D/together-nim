---
id: "0177"
title: "Cara-Luca wall-float relay combo"
priority: medium
status: open
area: combo-interactions
depends: ["0175"]
---

**Area:** combo-interactions
**Depends:** 0175

## Summary

When Cara wall-slides and Luca is directly below her within 60 px horizontally, Luca's float ability slows Cara's wall-slide descent to half speed. A faint animated connection line and boosted glow provide visual feedback.

## What to do

### Physics (`src/systems/physics.nim`)

- Detect relay condition each frame (no jump input required — this is a continuous passive effect):
  - Cara is in wall-slide state: touching a wall and falling (`vy > 0`, capped at 120 px/s).
  - Luca's `x` position is within 60 px horizontally of Cara's `x`.
  - Luca is at any `y` below Cara (`luca.y > cara.y`).
- While the relay is active, cap Cara's wall-slide `vy` at `60` px/s instead of `120` px/s. Add `WallFloatRelaySpeedCap = 60.0` to `src/constants.nim`.
- Break the link and restore the normal cap when Cara leaves the wall or Luca moves > 60 px out of horizontal alignment. Use **bumpy**/**vmath** for the distance check.

### Visual feedback (`src/systems/renderer.nim`)

- **Glow boost:** While link is active, multiply Luca's glow alpha by `1.5`. Both characters' glows pulse in sync using a shared sine phase (`sin(game.elapsedTime * TwoPi / 3.0)`).
- **Connection line:** Render a 2 px wide line from Luca's position to Cara's position:
  - Color: blend of Luca's yellow (`#FFD166`) and Cara's teal (`#06D6A0`), alpha 0.40
  - Gentle horizontal wave: add `sin(game.elapsedTime * TwoPi / 3.0) * 2.0` px offset to X at the midpoint (approximate as a quadratic bezier or two-segment polyline)
  - Render after all character sprites, before UI layer

## Constants to add in `src/constants.nim`

```nim
const
  WallFloatRelaySpeedCap   = 60.0   # px/s — slowed wall-slide cap during relay
  WallFloatRelayMaxHorizDist = 60.0 # px — horizontal alignment window

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0177-combo-interactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change (physics, constants, renderer) with straightforward proximity detection and a moderately involved connection-line renderer; all logic is conditional caps and sine-wave visuals with no architectural risk, one attempt expected.
