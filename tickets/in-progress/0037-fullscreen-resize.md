# Implement fullscreen toggle and window resize handling

**Area:** core-engine

1. F11 or Alt+Enter toggles fullscreen mode
2. When fullscreen, render to a viewport that maintains 800x500 aspect ratio (letterboxed)
3. When windowed, allow resize — scale rendering to fit window while maintaining aspect ratio
4. Use SDL2's `SDL_RenderSetLogicalSize` for automatic scaling
5. Handle SDL_WINDOWEVENT_RESIZED events
6. Save fullscreen preference in save file

## Acceptance criteria
- F11 toggles fullscreen
- Game renders correctly at any window size
- Aspect ratio is maintained (no stretching)
- `make test` passes

**Worktree:** /private/var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0037-fullscreen-resize

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Multi-file changes across together.nim, game.nim, constants.nim, and save system, but SDL2's SDL_RenderSetLogicalSize handles the hard scaling/letterboxing work — moderate integration across input handling, window events, and persistence with one attempt expected.
