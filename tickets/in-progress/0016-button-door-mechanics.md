# Implement button and door interaction mechanics

**Area:** physics
**Depends:** 0015

In `src/systems/physics.nim`, add button/door interaction:
1. Check if any character is standing on a button (overlapping the button rect while grounded)
2. If button has `requiresHeavy = true`, only Bruno (ability == heavy) can press it
3. When a button is pressed, find the door with matching `doorId` and set `isOpen = true`
4. When no character is on the button, set the door back to `isOpen = false`
5. The level's doors seq needs to be mutable — change `updatePhysics` to take `var Level` or track door state in Game

Also wire wall-jump for Cara:
- Detect when Cara is touching a platform's side while airborne
- Allow jump when touching wall (set vy to jumpForce, flip vx direction)
- Visual: Cara slides slowly down walls (cap vy at 120 px/s when wall-sliding)

## Acceptance criteria
- Buttons open corresponding doors when stood on
- Heavy buttons only respond to Bruno
- Doors close when character leaves button
- Cara can wall-jump off platform sides
- `make test` passes

**Worktree:** /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0016-button-door-mechanics

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 32
- reasoning: Two distinct mechanics (button/door interaction requiring mutable Level state threading, plus wall-jump detection with sliding physics) touching physics.nim plus likely game.nim/level.nim for state changes, moderate integration risk across character-specific collision logic warranting 2+ attempts.
