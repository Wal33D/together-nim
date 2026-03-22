# Implement screen effects (shake, zoom, flash)

**Area:** effects

Create `src/systems/screenEffects.nim`:
1. Screen shake: `triggerShake(amplitude, duration)` — random x/y offset applied to all rendering
2. Screen flash: `triggerFlash(color, duration)` — full-screen color overlay that fades out
3. Vignette: subtle darkening at screen edges (always on during gameplay, very subtle)
4. Update effects each frame, decay over time
5. Integrate into renderer — apply shake offset before all world rendering, draw flash/vignette after

Use screen shake on death (4px, 0.3s), screen flash white on level complete (0.5s).

## Acceptance criteria
- Screen shake works smoothly without jitter
- Flash overlay fades correctly
- Vignette adds subtle depth
- Effects triggered at correct moments
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0034-screen-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: New module with three distinct but straightforward effect types (shake/flash/vignette), plus renderer integration and event hookups across 2-3 files; logic is simple decay math but integration with Boxy rendering pipeline may need iteration.
