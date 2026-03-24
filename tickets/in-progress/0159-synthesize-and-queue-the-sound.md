---
id: "0159"
title: "Velocity-scaled landing sounds"
filename: "0159-velocity-scaled-landing-sounds.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** The existing `soundLand` plays at fixed intensity. Landing from height should sound heavier; short hops should be silent.

**What to do:**

1. In `src/systems/physics.nim`, capture fall velocity *before* collision resolution zeros `vy`. Store it as `preCollisionVY: float` on the character or pass it directly to the landing sound call.

2. Add `playLandingSound(fallVelocity: float, ability: Ability)` proc in `src/systems/audio.nim`:
   ```nim
   proc playLandingSound(fallVelocity: float, ability: Ability) =
     ## Play a landing thud scaled by fall velocity and character weight.
     let speed = abs(fallVelocity)
     if speed < 100.0: return  # silent for short hops
     let intensity = clamp((speed - 100.0) / 400.0, 0.0, 1.0)
     var baseFreq = 180.0 + 60.0 * intensity
     var duration = 0.030 + 0.020 * intensity
     var amplitude = 0.3 + 0.5 * intensity
     case ability
     of abilityStrong:  # Bruno
       amplitude *= 1.3
       baseFreq -= 30.0
     of abilitySmall:   # Pip
       amplitude *= 0.7
     else: discard
     # synthesize and queue the sound

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0159-synthesize-and-queue-the-sound

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Two-file change (physics.nim + audio.nim) following established synthesis patterns, with clear code snippets provided; the only subtlety is capturing vy before collision zeroes it, but the ticket specifies exactly where.
