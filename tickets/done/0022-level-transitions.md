# Implement smooth level transition effects

**Area:** rendering

Add visual transitions between levels:

1. When level is won (all characters at exits), fade to white over 1 second before showing win screen
2. When starting a new level, fade from black over 0.5 seconds
3. Implement as a transition overlay in renderer:
   - `TransitionState` enum: none, fadeOut, fadeIn
   - `transitionAlpha`: 0-255 float
   - `transitionColor`: white for win, black for new level
4. In game.nim: trigger fadeOut on level win, fadeIn on level load
5. During transition, draw a full-screen rect with transitionColor at transitionAlpha
6. Update transition timer in game.update()

## Acceptance criteria
- Winning a level fades to white smoothly
- Starting a level fades in from black
- Transitions feel cinematic and gentle
- `make test` passes

**Worktree:** /private/var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0022-level-transitions
