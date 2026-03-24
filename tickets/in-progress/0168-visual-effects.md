---
id: "0158"
title: "Universal landing dust puffs for all characters"
filename: "0158-universal-landing-dust.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

Ensure all 6 characters emit landing dust puffs on ground contact, with intensity and size scaled per character.

**What to do:**

1. In `src/systems/particles.nim`, update `emitLanding()` (or create it if missing) so it accepts a character type parameter and a fall velocity magnitude:
   - **Particle count:** `3 + clamp(int(fallSpeed / 100), 0, 5)` — short falls produce 3–4 particles, hard falls produce 6–8.
   - **Particle color:** `chroma.mix(charColor, Color(r:0.5, g:0.5, b:0.5, a:1.0), 0.5)` — warm gray tint of character color.
   - **Per-character size/spread overrides:**
     - Bruno: radius 5px, spread angle 140° (widest), life 0.35s
     - Pip: radius 2px, spread angle 90°, life 0.20s
     - All others: radius 3px, spread angle 110°, life 0.28s
   - Particles emit from the character's feet in a downward arc; use velocity ~40–80 px/s, gravity pulls them down quickly.

2. In `src/game.nim` and/or `src/systems/physics.nim`, audit every landing detection site. Remove any character-type guard that prevents `emitLanding()` from firing. All 6 characters must call it on ground contact after falling.

3. Constants (spread angles, particle counts, fall speed threshold) use PascalCase at the top of the relevant file.

**Coding notes:**
- Reference character colors from `src/constants.nim`, not hardcoded hex values.
- Use `vmath` for velocity/angle math.
- Use `chroma` `mix()` for the gray-tint blend.

**Files:** `src/systems/particles.nim`, `src/game.nim` or `src/systems/physics.nim`

**Testing:** Drop each of the 6 characters from a height. All produce dust puffs. Bruno's dust is visibly larger/wider than Pip's. A short hop produces fewer particles than a long fall.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0168-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Multi-file change across particles.nim and game.nim/physics.nim, but the particle system already has 14 emission types providing clear patterns to follow; per-character branching and formula logic are well-specified, one attempt expected.
