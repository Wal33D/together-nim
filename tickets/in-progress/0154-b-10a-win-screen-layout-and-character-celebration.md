**Filename:** 0146-win-screen-layout.md

# B-10a · Win screen layout and character celebration

**Area:** menu-ui
**Priority:** High

## Background

`GameState` in `src/game.nim` has no `won` state. The existing `levelWin` state is the per-level modal ("Everyone made it through."). The spec calls for a separate `won` end-game celebration screen that appears after completing level 30 (the final level). It shows all 6 characters in a cozy group with glows, the "Together" title with all 6 character-color glows active, a stats summary, and a "Thank you for playing" message.

`game.currentLevel` is 0-based; level 30 is index 29. `game.nextLevel()` is called from the level-win modal. Stats would come from fields on `Game` — check what's tracked (deaths, time, levels completed).

## What to do

### 1. Add `won` to `GameState`

```nim
GameState* = enum
  menu, playing, paused, levelWin, credits, actTitle, settings, levelSelect, won

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0154-b-10a-win-screen-layout-and-character-celebration

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Adds a new game state enum, transition trigger from final level, and a multi-element win screen renderer across 3 files, but leverages existing tween/transition/rendering infrastructure heavily — moderate composition work with low integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0154/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0154/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's a summary of the changes across 4 files:

- **`src/game.nim`**: Added `won` to `GameState` enum, `wonTimer` field to `Game`, `FinalLevel` constant (index 29), `enterWon` proc, modified `nextLevel` to trigger `won` after level 30, added `handleKey` and `update` cases for `won` state.
- **`src/systems/ui.nim`**: Added `renderWonScreen` proc with 6-character cozy group (animated bouncing + color glows), "TOGETHER" title with all 6 character-color glow halos, stats summary (levels/stars/time), fade-in "Thank you for playing", and Continue button. Added `won` case to the main render dispatch.
- **`src/systems/renderer.nim`**: Added `won` case to the exhaustive `renderGame` case statement.
- **`src/systems/gamepad.nim`**: Added `won` case so gamepad A button advances to credits.
```

### Agent Stdout Tail
```text
cing + color glows), \"TOGETHER\" title with all 6 character-color glow halos, stats summary (levels/stars/time), fade-in \"Thank you for playing\", and Continue button. Added `won` case to the main render dispatch.\n- **`src/systems/renderer.nim`**: Added `won` case to the exhaustive `renderGame` case statement.\n- **`src/systems/gamepad.nim`**: Added `won` case so gamepad A button advances to credits.","stop_reason":"end_turn","session_id":"95e191a9-e727-475a-a399-44bf4d9679fe","total_cost_usd":2.2590294999999996,"usage":{"input_tokens":67,"cache_creation_input_tokens":63574,"cache_read_input_tokens":2940164,"output_tokens":15651,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":63574,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":67,"outputTokens":15651,"cacheReadInputTokens":2940164,"cacheCreationInputTokens":63574,"webSearchRequests":0,"costUSD":2.2590294999999996,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"537e3343-b5ff-450f-a279-feb3a3fcd55f"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m39s

**Review Feedback:** Several spec deviations need fixing:

**1. "Thank you for playing" appears at 0.5s instead of 5s**
The spec says "After 5s or any key press, 'Thank you for playing' fades in." The implementation uses `game.wonTimer - 0.5` so it begins fading in at 0.5 seconds. Change the threshold to `5.0`.

**2. Two-phase key interaction is missing**
The spec describes two distinct phases:
- Phase 1: after 5s *or* any key press → "Thank you for playing" fades in
- Phase 2: a *second* key press → return to main menu

The current `handleKey` immediately calls `enterCredits()` on the first Enter press, with no two-phase state machine. The win state needs a boolean flag (e.g. `wonThankYouShown: bool`) to track whether the first phase has triggered. First key press sets the flag (showing the thank-you text), second key press exits.

**3. Exits to credits instead of main menu**
The spec says "Another key press → return to main menu." Both `handleKey` (`game.enterCredits()`) and the Continue button tooltip ("Proceed to credits.") send the player to credits. Change the exit target to `game.state = menu` (matching how `credits` state's Enter handler returns to menu).

**4. Stats show "Stars" instead of "Deaths"**
The spec says: "levels completed, total deaths, total time." The implementation displays stars in place of deaths. The stats line should show `game.totalDeaths` (or whatever the deaths field is named on `Game`) rather than the star count. If a deaths field doesn't exist on `Game`, add one and increment it on character death.

**5. Stats summary has no 2-second fade-in delay**
The spec says "After 2s, fade in a clean stats summary below characters." The stats text is rendered unconditionally with no alpha fade and no timer check. Add a fade-in alpha driven by `clamp((game.wonTimer - 2.0) * 2.0, 0.0, 1.0)` (or a similar ramp starting at 2s) and apply it to the stats text color's alpha channel.

**6. `loadSave()` called every render frame**
`renderWonScreen` calls `loadSave()` on every frame, which is a disk I/O operation in the hot render path. Cache the save data when entering the `won` state (e.g. in `enterWon`, read and store the needed counts into `Game` fields, or store a `wonSaveData` snapshot), then read from that cached copy in the renderer.

**Review Reasoning:** Let me review the key parts of the implementation more carefully.
I have enough to complete the review. There are several concrete spec deviations:
Review submitted as **request_changes**. Here's a summary of the issues found:

1. **Wrong "Thank you" timing** — fades in at 0.5s instead of the spec's 5s (`game.wonTimer - 0.5` → `game.wonTimer - 5.0`)

2. **Missing two-phase interaction** — spec requires first keypress to reveal "Thank you for playing", second keypress to exit; current code exits immediately on first Enter

3. **Wrong exit target** — both `handleKey` and the Continue button route to `enterCredits()`, but the spec says "return to main menu"

4. **Deaths stat replaced with stars** — spec explicitly calls for "total deaths" in the stats summary; implementation shows stars instead

5. **Stats have no 2-second fade-in delay** — spec says "After 2s, fade in a clean stats summary"; stats render immediately at full opacity

6. **`loadSave()` called every render frame** — disk I/O in the hot render path; the save snapshot should be cached on `won` state entry

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Six well-specified, localized fixes (timing constants, a boolean flag for two-phase interaction, exit target swap, stat field change, fade-in alpha, and caching a call) concentrated in 2 files with no integration risk since the base implementation already exists.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0154/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0154/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across 4 files:

- **`src/game.nim`**: Added `won` to `GameState`, `wonTimer`/`wonThankYouShown`/`totalDeaths`/`wonLevelsCompleted` fields, `FinalLevel` constant (index 29), `enterWon` proc (caches save data on entry), modified `nextLevel` and finale to trigger `won` instead of `credits`, two-phase `handleKey` (first key shows thank-you, second returns to menu), `update` case with 5s auto-reveal, and `totalDeaths` increment on each death.
- **`src/systems/ui.nim`**: Added `renderWonScreen` with animated character swatches + glows, "TOGETHER" title with 6-color halos, stats fade-in at 2s, "Thank you for playing" at 5s/keypress, and Continue button. Added `won` case to `renderOverlay`.
- **`src/systems/renderer.nim`**: Added `won` case to exhaustive `renderGame` switch.
- **`src/systems/gamepad.nim`**: Added `won` case so gamepad A button triggers `handleKey`.
```

### Agent Stdout Tail
```text
 Added `renderWonScreen` with animated character swatches + glows, \"TOGETHER\" title with 6-color halos, stats fade-in at 2s, \"Thank you for playing\" at 5s/keypress, and Continue button. Added `won` case to `renderOverlay`.\n- **`src/systems/renderer.nim`**: Added `won` case to exhaustive `renderGame` switch.\n- **`src/systems/gamepad.nim`**: Added `won` case so gamepad A button triggers `handleKey`.","stop_reason":"end_turn","session_id":"134e9b3e-d308-425a-8f7a-72b6a7f1593d","total_cost_usd":1.7754862500000002,"usage":{"input_tokens":47,"cache_creation_input_tokens":52925,"cache_read_input_tokens":2243590,"output_tokens":12907,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":52925,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":47,"outputTokens":12907,"cacheReadInputTokens":2243590,"cacheCreationInputTokens":52925,"webSearchRequests":0,"costUSD":1.7754862500000002,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"f0dcf581-89cc-454b-8fef-ae08924b6aba"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m3s

**Review Reasoning:** Let me review the key parts of the diff against the ticket requirements and previous review feedback.
All six issues from the previous review have been addressed:

1. **Thank you timing** — `clamp((t - 5.0) * 2.0, 0.0, 1.0)` starts fade at 5s ✅
2. **Two-phase interaction** — `wonThankYouShown` flag: first key shows thank-you, second returns to menu ✅
3. **Exit target** — `game.state = menu` in both `handleKey` and the button ✅
4. **Deaths stat** — `Deaths: {game.totalDeaths}` shown; `totalDeaths += 1` wired into death handling ✅
5. **Stats fade-in delay** — `clamp((t - 2.0) * 2.0, 0.0, 1.0)` with conditional rendering ✅
6. **No per-frame disk I/O** — `loadSave()` called only in `enterWon()`, cached in `wonLevelsCompleted` ✅

Core spec requirements are all met: `won` enum value added, `FinalLevel = 29` constant, transition from `nextLevel` and finale, animated character swatches with glows, "TOGETHER" title with 6-color halos, stats summary, and correct exit flow.
Approved. All six issues from the previous review are fixed and the implementation satisfies the B-10a spec.
