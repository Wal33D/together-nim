# Implement save/load game progress

**Area:** core-engine
**Depends:** 0030

Save and load player progress:
1. Save file at `~/.together/save.json` containing:
   - `highestCompletedLevel: int`
   - `totalDeaths: int`
   - `totalPlayTime: float` (seconds)
2. Save automatically when completing a level
3. Load on game startup
4. Create directory if it doesn't exist
5. Use Nim's `json` module for serialization
6. Display stats on credits screen: levels completed, deaths, play time

## Acceptance criteria
- Progress persists between game sessions
- Save file is human-readable JSON
- Corrupted save file doesn't crash the game (fallback to fresh start)
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0031-save-progress

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file integration (new save/load module, level-completion hook, startup loader, credits screen display) with straightforward JSON serialization and file I/O logic; one attempt expected with slight integration risk across 3-4 modules.
