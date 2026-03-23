# Add character shadows and visual polish

**Area:** rendering

Visual polish pass:
1. Each character casts a small shadow below them:
   - Ellipse (or small dark rectangle) at the character's x position
   - Shadow y = nearest platform below character (or ground level)
   - Shadow alpha decreases with distance from ground (close=40 alpha, far=10 alpha)
   - Shadow width matches character width, height = character width * 0.3
2. Platform rendering improvements:
   - Slight gradient on platforms (lighter at top edge, darker at bottom)
   - 1px dark outline around platforms for definition
3. Exit zones render with a pulsing glow (sine wave on alpha, period 2s)

## Acceptance criteria
- Shadows appear below characters
- Shadow opacity varies with height
- Platforms have more visual definition
- Exit zones pulse gently
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0035-character-shadows

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three distinct rendering features (shadows, platform gradients, exit pulse) all localized to the rendering module with moderate graphics logic (alpha interpolation, gradient fills, sine-wave animation), likely one attempt.
