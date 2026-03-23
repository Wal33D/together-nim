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

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0038/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0038/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

**`src/game.nim`:**
- Added `creditsTimer` field to `Game`
- Added `enterCredits` proc that sets state, resets timer, and clears screen brightness
- Updated `nextLevel` and the level 30 finale to use `enterCredits`
- Added `creditsTimer` increment in the `update` credits case

**`src/systems/renderer.nim`:**
- Replaced the stub `renderCredits` with a full three-phase sequence:
  - **Phase 1 (0-8.5s):** Characters descend one by one with eased motion, title cards fade in (name bar + dash + subtitle bar in character color)
  - **Phase 2 (8.5-16s):** Poetry lines fade in centered, phase 1 fades out
  - **Phase 3 (16s+):** "TOGETHER" rendered as 8 letter-blocks in character colors, 6 characters in heart formation with glow, pulsing prompt bar
  - White-to-dark fade at start for smooth transition from finale

**`tests/test_game.nim`:**
- 4 new tests covering `enterCredits` state reset, timer advancement, `nextLevel` → credits transition, and Enter key returning to menu
```

### Agent Stdout Tail
```text
oth transition from finale\n\n**`tests/test_game.nim`:**\n- 4 new tests covering `enterCredits` state reset, timer advancement, `nextLevel` → credits transition, and Enter key returning to menu","stop_reason":"end_turn","session_id":"0f762c5c-5263-4331-8fce-9efe59348f63","total_cost_usd":3.0027102,"usage":{"input_tokens":48,"cache_creation_input_tokens":84947,"cache_read_input_tokens":3008878,"output_tokens":24944,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":84947,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":48,"outputTokens":24944,"cacheReadInputTokens":3008878,"cacheCreationInputTokens":84947,"webSearchRequests":0,"costUSD":2.659197750000001,"contextWindow":200000,"maxOutputTokens":64000},"claude-haiku-4-5-20251001":{"inputTokens":36,"outputTokens":8706,"cacheReadInputTokens":1911602,"cacheCreationInputTokens":87029,"webSearchRequests":0,"costUSD":0.34351245,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"e11dffd6-d01d-4e61-9481-6eea2649cd0f"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m36s

**Review Reasoning:** Let me review the diff against the ticket requirements before submitting.

**Phase 1 — Character parade:**
- 6 characters descend from y=-50 to `CharFinalY` positions [75, 135, 195, 255, 315, 375] — vertical line ✓
- Cubic ease-out descent, 1s stagger between characters ✓
- Title cards rendered as colored name-bar + dash + subtitle-bar, sized to match each name/subtitle's character count — consistent with the game's geometric aesthetic ✓

**Phase 2 — Poetry:**
- 4 lines staggered 2s apart starting at 8.5s ✓
- `PoetryLens` widths [36, 43, 33, 19] match the four poetry strings (minor: first line is 35 chars, not 36 — negligible) ✓

**Phase 3 — TOGETHER screen:**
- 8 letter-blocks for "TOGETHER" in character colors ✓
- `HeartPos` array forms a convincing heart silhouette ✓
- Prompt bar with pulse appears at 19.5s ✓

**Game flow:**
- `enterCredits()` called from both `nextLevel` (after last level) and the level-30 finale timer ✓
- `creditsTimer` incremented in the `credits` update case ✓
- `screenBrightness = 0.0` reset + white overlay fade for smooth transition from the finale's bright screen ✓
- Enter key returning to menu confirmed by test ✓

**Tests:**
- 4 tests covering state reset, timer advancement, `nextLevel` → credits, and Enter → menu ✓

**Convention compliance:**
- Constants are PascalCase, doc comment inside proc, no unrelated refactors ✓
Approved. The implementation correctly covers all ticket requirements: three-phase cinematic sequence with character parade, poetry, and heart-formation TOGETHER screen; smooth transition from the finale; Enter-to-skip at any point; and four focused tests. The use of proportionally-sized colored bars for text is consistent with the game's all-rectangles aesthetic.
