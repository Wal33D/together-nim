# Implement act title cards between level groups

**Area:** rendering

Display a cinematic title card when transitioning between acts:
1. New GameState: `actTitle`
2. Act definitions: Act 1 "Awakening" (1-6), Act 2 "Belonging" (7-12), Act 3 "Challenge" (13-18), Act 4 "Separation" (19-24), Act 5 "Transcendence" (25-30)
3. When starting the first level of a new act, show title card first:
   - Black background
   - "Act N" in small text at top
   - Act name in large text centered
   - Fade in over 1s, hold 2s, fade out over 1s
4. After title card, transition to the level normally
5. Each act has a theme color (match the character introduced in that act)

## Acceptance criteria
- Title card appears before each new act
- Smooth fade in/out transitions
- Act names and numbers are correct
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0029-act-title-cards

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file change adding a new GameState variant, act definition data, fade-in/out animation logic, and title card rendering — well-specified but touches state management, rendering, and level transition flow across 3-4 modules.
