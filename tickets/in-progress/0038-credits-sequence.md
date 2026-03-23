# Implement full credits sequence

**Area:** rendering
**Depends:** 0026

After completing level 30, show a proper credits sequence:
1. All 6 character squares slowly descend from the top of screen in a line
2. As they settle, each one gets a title card:
   - "Pip — The Curious One"
   - "Luca — The Dreamer"
   - "Bruno — The Protector"
   - "Cara — The Determined"
   - "Felix — The Patient"
   - "Ivy — The Graceful"
3. After all 6 are shown (staggered timing, 1s apart), display:
   - "They were shapes. They were colors."
   - "They were consciousness discovering itself."
   - "They were love in geometric form."
   - "They were together."
4. Final screen: "TOGETHER" with all 6 character squares arranged in a heart shape
5. "Press Enter to return to menu"
6. Auto-scroll at gentle pace, skippable with Enter

## Acceptance criteria
- Credits sequence plays after level 30
- Each character gets individual recognition
- Final message matches the game's emotional tone
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0038-credits-sequence

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Multi-phase animation sequence with staggered timing, heart-shape coordinate math, and game-flow integration after level 30 — likely 2 attempts to get timing and layout right.
