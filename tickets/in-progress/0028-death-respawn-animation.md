# Implement death and respawn visual effects

**Area:** effects

When a character dies (touches hazard or falls off screen):
1. Flash the character red 3 times rapidly (50ms on, 50ms off)
2. Small burst of particles in the character's color (8-10 particles exploding outward)
3. Brief screen shake (4px amplitude, 300ms duration) — offset all rendering slightly
4. After 500ms, respawn the character at their spawn point with a fade-in effect (alpha 0->255 over 300ms)
5. Track death animation state in Character: `deathTimer`, `respawnTimer`, `deathFlashCount`
6. During death animation, character is non-interactive (no input, no physics)

## Acceptance criteria
- Death has visible feedback (flash + particles + shake)
- Respawn has fade-in effect
- Animation doesn't interrupt other characters
- `make test` passes

**Worktree:** /private/var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0028-death-respawn-animation

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Cross-module visual effects implementation touching character state, rendering pipeline, particle system, and screen shake across 4+ files with precise timing logic and animation state management, likely requiring 2+ attempts due to integration complexity.
