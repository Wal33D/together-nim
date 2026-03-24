# First-meeting character introductions

**Area:** friendship-narrative
**Depends:** 0070

When a new character appears for the first time, pause gameplay briefly and display an introduction narration with an intensifying glow.

## What exists

After 0070, `Game` has `charactersMet: set[int]` tracking which characters have been introduced, and `storyBeat` is available for story screens. The level-win transition uses `transitionPool` tweens. `src/systems/camera.nim` has `snapCamera()` and `queueSnap()`.

## What to do

**Intro detection (in `loadLevel()` or at start of first `playing` update after load):**
- Check if any character in the level's `characters` list is not yet in `charactersMet`.
- If so, schedule an intro sequence for each new character (in level order), with a 1s gap between multiple intros.

**Intro sequence (using a new `introTimer: float` and `introCharacterIdx: int` in `Game`):**
- 2s after level starts: freeze physics (`gameFrozen: bool = true`) for 1.5s.
- Snap camera to the new character's position.
- Tween the new character's glow from 0 to 2× normal intensity over 0.5s (use `introGlowBoost: float` field on `Character`, applied as an additive alpha multiplier in renderer).
- Display intro narration text (typewriter, using the existing narration system fields).
- After narration completes + 0.5s: unfreeze physics (`gameFrozen = false`), mark character as met in `charactersMet`.

**Physics freeze:** add `gameFrozen: bool` to `Game`. In `update()`, skip the physics pass and animation updates when `gameFrozen = true` (still update tweens and camera).

**Introduction narration per character (add to `src/systems/levels.nim` as a lookup proc or constant):**
- Luca: "Something yellow drifted down from above. It fell slowly, as if gravity were just a suggestion. Luca had always been a dreamer."
- Bruno: "The ground shook — gently. A large brown shape stood at the bottom, solid as stone. Bruno didn't need to move fast. He just needed to be there."
- Cara: "A flash of pink darted up the wall. No ledge was too high, no surface too smooth. Cara climbed where others couldn't even look."
- Felix: "Tan and patient, Felix stood at the edge without falling. Others rushed and stumbled. Felix simply... waited."
- Ivy: "Teal and gentle, Ivy floated down like a leaf. Where others crashed, she landed softly. There was no hurry in her descent."

**Do not replay:** check `charactersMet` before triggering — if character is already met, skip.

**Files:** `src/game.nim`, `src/entities/character.nim` (introGlowBoost field), `src/systems/renderer.nim` (apply introGlowBoost to glow alpha)

## Testing

Start level 5 (Luca's first appearance). Verify: gameplay pauses ~2s in, camera snaps to Luca, glow intensifies, narration appears. Resume after narration. Restart level 5: introduction does NOT replay. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0071-first-meeting-moments

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Multi-phase intro sequence state machine across 4 files (game, character, renderer, levels) with timing orchestration, physics freeze integration, camera snapping, glow tweening, and narration coordination — high integration risk likely requiring 2 attempts.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0071/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0071/attempt-01.last_message.txt\n
### Agent Last Message
```text
All done. Here's a summary of the changes across 5 files:

- **`src/entities/character.nim`** — Added `introGlowBoost: float` field (0..2) for the intensifying glow during introductions.

- **`src/systems/levels.nim`** — Added `introNarration()` proc mapping character IDs to their first-meeting narration text (Luca, Bruno, Cara, Felix, Ivy).

- **`src/game.nim`** — Added `gameFrozen`, `introTimer`, `introCharacterIdx`, `introQueue`, `introPhase` fields to `Game`. Modified `loadLevel()` to detect new characters by comparing `charactersMet` before/after `updateCharactersMet()`. Added intro state machine in `update()`: phase 0 (2s delay), phase 1 (frozen, camera snap, glow ramp, narration), phase 2 (0.5s post-narration then unfreeze). Wrapped physics and animation updates with `not gameFrozen` guard.

- **`src/systems/renderer.nim`** — Applied `introGlowBoost` as `(1.0 + ch.introGlowBoost)` multiplier on glow alpha.

- **`tests/test_game.nim`** — Added 4 tests: intro scheduling, no-replay on restart, physics freeze timing, and glow boost verification.
```

### Agent Stdout Tail
```text
a snap, glow ramp, narration), phase 2 (0.5s post-narration then unfreeze). Wrapped physics and animation updates with `not gameFrozen` guard.\n\n- **`src/systems/renderer.nim`** — Applied `introGlowBoost` as `(1.0 + ch.introGlowBoost)` multiplier on glow alpha.\n\n- **`tests/test_game.nim`** — Added 4 tests: intro scheduling, no-replay on restart, physics freeze timing, and glow boost verification.","stop_reason":"end_turn","session_id":"7eb10cb2-abe5-4a08-bf3c-90b67fb7cbb6","total_cost_usd":2.1370209999999994,"usage":{"input_tokens":42,"cache_creation_input_tokens":80548,"cache_read_input_tokens":2378372,"output_tokens":17768,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":80548,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":42,"outputTokens":17768,"cacheReadInputTokens":2378372,"cacheCreationInputTokens":80548,"webSearchRequests":0,"costUSD":2.1370209999999994,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"cc93795a-2e89-45da-925e-a6abaa032043"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 2m41s

**Review Reasoning:** Let me read the key changed files to verify the implementation against the ticket requirements.
The narration typewriter at line 1129-1137 runs unconditionally — it's outside the `gameFrozen` guard, confirming the typewriter still advances during the physics freeze. ✓

Now let me verify the test file to confirm the tests are sound.
The implementation is comprehensive and correctly addresses all ticket requirements. Here's my assessment:

**All requirements met:**
- `introGlowBoost: float` field added to `Character`, initialized to 0.0 ✓
- `introNarration()` proc in `levels.nim` with all 5 character narrations matching the spec ✓
- `gameFrozen`, `introTimer`, `introCharacterIdx`, `introQueue`, `introPhase` fields added to `Game` ✓
- Detection in `loadLevel()` using `oldMet` comparison before/after `updateCharactersMet()` ✓
- State machine: 2s pre-delay → freeze + camera snap + narration start → 0.5s post-narration → unfreeze ✓
- 1s gap between multiple intros ✓
- No-replay: `charactersMet` check prevents re-queuing on level restart ✓
- Physics, input, death timers, animations guarded by `not gameFrozen`; narration typewriter (line 1129-1137) runs unconditionally — stays active during freeze ✓
- Renderer applies `(1.0 + ch.introGlowBoost)` as additive multiplier on glow alpha ✓
- 4 tests covering scheduling, no-replay, freeze timing, and glow boost ✓
Approved. The implementation correctly delivers the full first-meeting introduction system: detection via `oldMet` diff in `loadLevel`, a clean 3-phase state machine (`pre-delay → showing → post-narration`), physics freeze that still allows narration typewriter and camera to run, per-character glow boost applied additively in the renderer, and no-replay via `charactersMet`. Tests cover all key behaviors.
