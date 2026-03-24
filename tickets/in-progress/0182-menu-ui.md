---
id: "0182"
title: "Locked character silhouettes with ? mark in menu ribbon"
filename: "0182-menu-ribbon-locked-silhouettes.md"
area: menu-ui
---

**Area:** menu-ui

## Context

All 6 character cards appear in the menu ribbon. Characters that are not yet unlocked should show as a dark silhouette with a centered "?" instead of their name and colored glow. They must not be interactive.

## Task

In `src/systems/ui.nim`, inside the character ribbon rendering section of `renderMenu()`:

1. For each of the 6 cards, check whether the character is unlocked. Use save data — a character is unlocked if any level in their act has been completed (`save.levelCompleted(actFirstLevel + i)`), or define an `isCharUnlocked(charIndex: int, save: SaveData): bool` helper in `src/systems/save.nim`.
2. **Locked card rendering:**
   - Draw the card rectangle filled with `rgba(40, 40, 40, 200)` (dark silhouette).
   - Render a centered "?" in dim gray text instead of the character name.
   - Do not apply breathing scale animation or glow to locked cards.
   - Skip locked cards in keyboard/mouse hover detection.
3. **Unlocked card rendering:** existing bright treatment unchanged.
4. Pass the active `SaveData` into `renderMenu()` (it is already accessible via `game.saveData` or equivalent).

## Acceptance

- Fresh save (no progress): all 6 cards show dark silhouette with "?".
- After completing Act 1 levels, Act 1 characters show bright and interactive.
- Locked cards are visually dim and do not respond to hover or keyboard selection.

**Files:** `src/systems/ui.nim`, `src/systems/save.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0182-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (ui.nim and save.nim) with straightforward conditional rendering logic and a small helper function, but requires careful integration with existing menu ribbon rendering and save data flow.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0182/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0182/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's a summary of the changes to `src/systems/ui.nim`:

- **`isCharLocked`** — switched from `savedContinueLevel()` comparison to `not levelCompleted(CharUnlockLevels[idx])`, so fresh saves (no stars) show all 6 cards locked
- **Locked card rendering** — fill changed to `rgbx(40, 40, 40, 200)`, removed the small color square, centered "?" in dim gray (`rgbx(120, 120, 120, 255)`)
- **Breathing & idle animations** — disabled for locked cards (added `or locked` checks)
- **`cycleMenuSpotlight`** — skips locked characters when navigating with keyboard
- **Hero panel** — shows "?" instead of character name/details when spotlight is on a locked card
```

### Agent Stdout Tail
```text
dering** — fill changed to `rgbx(40, 40, 40, 200)`, removed the small color square, centered \"?\" in dim gray (`rgbx(120, 120, 120, 255)`)\n- **Breathing & idle animations** — disabled for locked cards (added `or locked` checks)\n- **`cycleMenuSpotlight`** — skips locked characters when navigating with keyboard\n- **Hero panel** — shows \"?\" instead of character name/details when spotlight is on a locked card","stop_reason":"end_turn","session_id":"409d1698-aa3d-453b-ba84-9c7b8516c0ce","total_cost_usd":1.00396175,"usage":{"input_tokens":1119,"cache_creation_input_tokens":45199,"cache_read_input_tokens":953846,"output_tokens":9558,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":45199,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":1119,"outputTokens":9558,"cacheReadInputTokens":953846,"cacheCreationInputTokens":45199,"webSearchRequests":0,"costUSD":1.00396175,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"95311775-8620-4fb5-b8b1-b27ea08e8322"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m4s

**Review Reasoning:** Let me review the diff against the ticket requirements.
The `noteHot("cast_" & name)` call at line 730 comes after the early `return` at line 713, confirming mouse hover is properly skipped for locked cards.

**Review summary:**

| Requirement | Status |
|---|---|
| `isCharLocked` uses `levelCompleted()` (fresh save shows all locked) | ✓ |
| Locked fill `rgba(40,40,40,200)` | ✓ `rgbx(40,40,40,200)` |
| Centered "?" in dim gray | ✓ `rgbx(120,120,120,255)` |
| No breathing animation for locked | ✓ `if selected or locked: 1.0` |
| No idle animation for locked | ✓ `if selected or locked: 0.0` |
| Skip locked in keyboard nav | ✓ loop in `cycleMenuSpotlight` |
| Skip locked in mouse hover | ✓ early `return` before `noteHot` call |
| Hero panel shows "?" for locked spotlight | ✓ `spotlightLocked` branch |
| Unlocked card treatment unchanged | ✓ only additive guards |
Approved. The implementation cleanly satisfies all ticket requirements with minimal, focused changes.
