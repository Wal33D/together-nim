# IOKit gamepad backend (replace SDL2 game controller)

**Area:** sdl2-removal

Replace SDL2 game controller APIs in `src/systems/gamepad.nim` and `tests/test_gamepad.nim` with IOKit HID Manager via Nim FFI.

## Background

`src/systems/gamepad.nim` imports `sdl2`, `sdl2/gamecontroller`, and `sdl2/joystick`. All game logic (button mapping, deadzone, d-pad vs stick tracking, `applyControllerSnapshot`) is pure Nim — only the device lifecycle and event model use SDL2.

## What to do

- Replace SDL2 imports with IOKit HID FFI bindings:
  - `{.header: "<IOKit/hid/IOHIDManager.h>".}` and `{.header: "<IOKit/hid/IOHIDDevice.h>".}`
  - Declare `IOHIDManagerRef`, `IOHIDDeviceRef`, `IOHIDValueRef`
  - Declare `IOHIDManagerCreate`, `IOHIDManagerSetDeviceMatchingMultiple`, `IOHIDManagerRegisterDeviceMatchingCallback`, `IOHIDManagerRegisterInputValueCallback`, `IOHIDManagerScheduleWithRunLoop`, `IOHIDManagerOpen`
  - Declare `IOHIDValueGetIntegerValue`, `IOHIDElementGetUsage`, `IOHIDElementGetUsagePage`
  - Declare HID usage page constants: `kHIDPage_GenericDesktop`, `kHIDUsage_GD_GamePad`, `kHIDUsage_GD_Joystick`, `kHIDUsage_GD_X`, `kHIDUsage_GD_Y`, `kHIDPage_Button`
- On startup create an `IOHIDManager`, set matching for GamePad and Joystick usage, schedule on the main run loop
- Device connect callback maps to `openFirstController` equivalent (store `IOHIDDeviceRef`, set `controllerConnected = true`)
- Device disconnect callback maps to `closeController` equivalent
- Input value callback reads usage page/usage/value:
  - Button page usages 1-4 → A, B, X, Y
  - Button usages 5-6 → LB, RB
  - Button usage 9 → Start
  - GD X/Y usages → analog stick axes (apply `AXIS_DEADZONE = 8000`)
  - GD hat switch usage → d-pad directions
- Preserve existing `applyControllerSnapshot(game, snapshot)` test seam — must not require a physical device
- Link with `-framework IOKit -framework CoreFoundation` via `{.passL.}` pragma
- Remove `sdl2` imports from `tests/test_gamepad.nim`; keep tests that use `applyControllerSnapshot`

## Files

`src/systems/gamepad.nim`, `tests/test_gamepad.nim`

## Testing

- `make test` must pass (snapshot-based tests do not require hardware)
- Manual: connect Xbox/PS controller, verify button mapping (A=jump, B=restart, Start=pause, LB/RB=character switch)
- Verify connect/disconnect does not crash
- Verify d-pad and analog stick work without fighting each other

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0040-iokit-gamepad-backend

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Replacing SDL2 gamepad with IOKit HID Manager requires extensive platform-specific FFI declarations, multiple C callback implementations with correct interop signatures, and non-trivial HID value interpretation (hat switches, axis ranges, usage pages) across 2 files — likely needs 2+ attempts due to FFI subtleties and hardware-dependent integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 2\n- Attempt Count: 2\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0040-iokit-gamepad-backend/.scriptorium/logs/0040/attempt-02.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0040-iokit-gamepad-backend/.scriptorium/logs/0040/attempt-02.last_message.txt\n
### Agent Last Message
```text
Done. The IOKit gamepad backend is implemented and submitted:

- **`src/systems/gamepad.nim`**: Replaced all SDL2 imports with IOKit HID Manager FFI bindings. Device matching callbacks handle connect/disconnect. Input value callback reads button presses (usages 1-6, 9), hat switch for d-pad, and GD_X axis with normalization. Linked with `-framework IOKit -framework CoreFoundation`. All game logic (button mapping, deadzone, `applyControllerSnapshot` test seam) preserved.

- **`tests/test_gamepad.nim`**: Removed `sdl2/gamecontroller` import. Replaced SDL2 constants with new module constants (`ButtonA`, `ButtonB`, `ButtonStart`, `ButtonLB`, `ButtonRB`, `ButtonDpadLeft`, `ButtonDpadRight`, `AxisLeftX`). All 17 tests pass.
```

### Agent Stdout Tail
```text
tion. Linked with `-framework IOKit -framework CoreFoundation`. All game logic (button mapping, deadzone, `applyControllerSnapshot` test seam) preserved.\n\n- **`tests/test_gamepad.nim`**: Removed `sdl2/gamecontroller` import. Replaced SDL2 constants with new module constants (`ButtonA`, `ButtonB`, `ButtonStart`, `ButtonLB`, `ButtonRB`, `ButtonDpadLeft`, `ButtonDpadRight`, `AxisLeftX`). All 17 tests pass.","stop_reason":"end_turn","session_id":"acb0ced6-12fd-476d-aeee-fdf55bed5365","total_cost_usd":1.5490580000000003,"usage":{"input_tokens":20,"cache_creation_input_tokens":51770,"cache_read_input_tokens":721541,"output_tokens":34585,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":51770,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":20,"outputTokens":34585,"cacheReadInputTokens":721541,"cacheCreationInputTokens":51770,"webSearchRequests":0,"costUSD":1.5490580000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"416b5614-503e-4685-a742-b2ee5e155a93"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m24s
