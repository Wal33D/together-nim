# Add gamepad/controller support

**Area:** input

Add SDL2 gamepad support:
1. Initialize SDL2 game controller subsystem
2. Detect and open first available controller on startup
3. Map controls:
   - Left stick / D-pad: move left/right
   - A button (bottom): jump
   - Start: pause/unpause
   - Bumpers (LB/RB): switch to prev/next character
   - B button: restart level
4. Handle controller connect/disconnect events
5. Both keyboard and gamepad work simultaneously
6. Add controller hint to menu: "Gamepad: A=jump, Bumpers=switch, Start=pause"

## Acceptance criteria
- Game is fully playable with Xbox/PS controller
- Keyboard still works alongside gamepad
- Controller disconnect doesn't crash
- `make test` passes
