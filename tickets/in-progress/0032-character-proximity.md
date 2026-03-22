# Implement character proximity emotional system

**Area:** effects

Characters should respond emotionally to nearby characters:
1. In game.update(): calculate distance between each pair of characters
2. When characters are within 80px of each other:
   - Both characters' `contentment` increases (builds warmth)
   - Render subtle connection line between them (very faint, alpha 15-20)
3. When characters are far apart (>200px from any other character):
   - `contentment` decreases faster
   - Character sways slightly more (lonely animation)
4. `anticipation` field: increases when character is moving toward another character
5. Visual: characters with high contentment have a warmer glow (shift color toward yellow slightly)

## Acceptance criteria
- Characters visibly respond to proximity
- Connection lines appear between close characters
- Emotional state affects visual rendering
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0032-character-proximity

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file changes across character types, game update loop, and rendering/effects modules with moderate logic (pairwise distance calculations, emotional state interpolation, connection line rendering, glow color shifts), but each individual piece is straightforward — one attempt expected.
