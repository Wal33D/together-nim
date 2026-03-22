# Implement scripted emotional moments

**Area:** narration
**Depends:** 0023

Add special scripted moments triggered by gameplay events:
1. Level 7 (Bruno introduction): When Bruno first presses a button, all characters do a small celebration bounce (vy = -100 briefly)
2. Level 13 (all 6 together): When the last character reaches their exit, trigger special narration: "Together. Finally, together."
3. Level 19 (Pip alone then reunion): When Pip reaches the other characters, trigger narration: "They were waiting. They had always been waiting."
4. Level 30 (finale): When all characters enter the single exit, hold for 2 seconds with screen slowly brightening before transitioning to credits
5. Implement as a `checkScriptedMoments(game, level)` proc called after physics each frame
6. Track which moments have triggered to avoid repeats (`triggeredMoments: set[int]`)

## Acceptance criteria
- At least 4 scripted moments trigger correctly
- Moments enhance emotional experience
- Don't re-trigger on replay
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0033-scripted-moments
