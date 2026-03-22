# Area B — Menu & UI Overhaul

**Goal:** Every screen feels alive, animated, and polished. Silky + Boxy used to their full potential.

**Priority:** Critical — the tween infrastructure (B-01) is a foundation that unblocks 5 other tickets.

---

## Current State

**UI system:** `src/systems/ui.nim` (520 lines) uses Silky for immediate-mode UI rendering on top of Boxy. Handles menu, pause, HUD, and narration display. Functional but static — no animations, no transitions, hard cuts between states.

**UI assets:** `src/systems/ui_assets.nim` (67 lines) uses Pixie for atlas generation.

**Game state machine:** `src/game.nim` manages states: menu, playing, paused, levelComplete, won. State transitions are instant.

**Save system:** `src/systems/save.nim` (31 lines) — JSON save/load for level progress and preferences.

**Animation system:** Does not exist yet. No `src/systems/animation.nim` file. Animation logic (squash/stretch, idle sway) is distributed across renderer/particle systems.

---

## Tickets

### B-01 · Tween and easing infrastructure `[critical]`

Create `src/systems/animation.nim` from scratch.

**What to build:**
- Easing functions: `linear`, `easeInOutCubic`, `easeOutElastic`, `easeOutBounce`, `easeOutCubic`, `easeIn` — pure `proc(t: float): float` signatures
- `Tween` object: `startVal`, `endVal`, `duration`, `elapsed`, `easing: proc(t: float): float`, `onUpdate: proc(val: float)`, `active: bool`
- `TweenPool` object: fixed array of 64 `Tween` slots, `activeTweens` count
- `initTweenPool(): TweenPool`
- `startTween(pool, startVal, endVal, duration, easing, onUpdate): int` — returns tween ID
- `updateTweens(pool, dt: float)` — advance all active tweens, fire callbacks, deactivate completed ones
- `cancelTween(pool, id: int)`
- Use `object` (value type) for `Tween` since it's small and lives in a fixed array

**Design notes:**
- 64 concurrent tweens is generous for UI; keeps allocation-free in hot loop
- Easing functions are stateless — can be passed by proc reference
- `onUpdate` callback receives interpolated value, allowing callers to set any property
- Consider adding `onComplete: proc()` callback for chaining (B-02 needs staggered sequences)

**Files:** new `src/systems/animation.nim`

**Testing:** Unit test with a tween that eases from 0→1 over 1.0s, step by 0.5s, verify intermediate value matches easing curve.

---

### B-02 · Menu entrance animations `[critical]`

**Depends on:** B-01

Add animated entrance to the menu state in `src/systems/ui.nim`.

**What to do:**
- On entering menu state, trigger a sequence of tweens:
  1. Title: alpha 0→1, 0.4s, ease-out
  2. Character cards (6 total): Y offset slides from +200→0 with 80ms stagger between cards, 0.5s each, ease-out-cubic
  3. Begin Journey button: scale 0→1, 0.3s ease-out-elastic, starts 0.2s after last card lands
- Store animation state (alpha, offset, scale) as fields on the menu UI state
- On re-entering menu (e.g., from pause→menu), replay the entrance

**Files:** `src/systems/ui.nim`

**Testing:** Visual — enter menu, verify staggered entrance. Re-enter from pause, verify replay.

---

### B-03 · Character card breathing and glow `[high]`

No dependencies (uses sine oscillation, not tweens).

**What to do:**
- Each of the 6 character spotlight cards in the menu gets:
  - Scale oscillation: `1.0 + 0.02 * sin(time * PI / period)` where period=2.0s, offset per card (card_index * 0.33s)
  - Color brightness pulse: use Chroma to shift lightness by `sin(time) * 0.10` (±10% lightness), offset per card
  - Hover state: on hover, render a glow ring (larger rect with low alpha in character color), transition to full brightness over 0.15s
  - Active character card: persistent glow ring, no oscillation needed (steady glow)

**Files:** `src/systems/ui.nim`, `src/systems/renderer.nim` (if glow ring is rendered via Boxy)

**Testing:** Visual — hover over cards, verify breathing animation and glow response.

---

### B-04 · Begin Journey button polish `[high]`

**Depends on:** B-01

**What to do:**
- Glow halo: draw a larger, low-alpha rect behind the button in button color, pulsing radius via sine (period 2s)
- Hover: tween scale to 1.05 (0.15s ease-in)
- Press: tween squash to 0.95 vertically (0.05s), then bounce to 1.0 (0.2s ease-out-elastic)
- Optional: emit 1-2 particles per second from button edges (reuse particle system from `src/systems/particles.nim`)

**Files:** `src/systems/ui.nim`

**Testing:** Visual — hover and click the button, verify scale/squash/bounce feedback.

---

### B-05 · Pause menu with background dim `[high]`

**Depends on:** B-01

**What to do:**
- On pause: render a full-screen rect with color `rgba(0, 0, 0, alpha)` where alpha tweens 0→0.6 over 0.2s
- Pause modal: Y position tweens from -300→center (0.25s ease-out-cubic)
- Resume/Restart/Menu buttons: alpha tweens 0→1 with 50ms stagger
- On unpause: reverse the overlay fade (0.15s), slide modal up
- Style buttons to match main menu visual language

**Files:** `src/systems/ui.nim`, `src/systems/renderer.nim`

**Testing:** Visual — pause/unpause, verify dim overlay and slide animation.

---

### B-06 · Level transition system `[critical]`

**Depends on:** B-01

**What to do:**
- Add `TransitionState` enum to game: `none`, `fadeOut`, `fadeIn`
- Add transition fields to game state: `transitionState`, `transitionAlpha`, `transitionColor`
- Level complete → next level flow:
  1. Set `transitionState = fadeOut`, tween alpha 0→1 (0.4s), color = active character's color
  2. At alpha=1.0: swap to next level, set `transitionState = fadeIn`, tween alpha 1→0 (0.4s)
- Death flow: quick white flash (alpha 0→1→0 over 0.1s total), then respawn
- Render transition as full-screen rect with `transitionColor` at `transitionAlpha`, drawn after everything else but before UI
- Replace all hard-cut state changes in `game.nim`

**Files:** `src/game.nim`, `src/systems/renderer.nim`

**Testing:** Complete a level, verify fade-to-color transition. Die, verify flash. No hard cuts remain.

---

### B-07 · Contextual HUD `[medium]`

**Depends on:** B-01

**What to do:**
- Character info strip: on character switch, slide in from left (0.2s), show character name + color swatch, hold 2s, slide out (0.2s)
- Narration ribbon: typewriter text reveal at 40 chars/sec. Text appears letter by letter. On complete, hold for `max(2s, text_length / 10)`, then fade out
- Level indicator: "Level X — Act Name" fades in on level start (0.3s), holds 3s, fades out (0.5s)
- Keep HUD minimal — no persistent elements cluttering the screen

**Files:** `src/systems/ui.nim`

**Testing:** Switch characters, verify info strip slide. Start a level with narration, verify typewriter and fade.

---

### B-08 · Level select screen `[medium]`

No dependencies.

**What to do:**
- Add `levelSelect` to game state enum in `game.nim`
- Grid layout: 6 columns, 5 rows (30 levels). Show levels 1-12 as unlocked (based on save data), rest locked
- Each cell: level number, background tinted to act color, completion checkmark if beaten
- Locked levels: dim silhouette, no interaction
- Keyboard/gamepad navigation: arrow keys move selection, Enter/A starts level, Escape/B returns to menu
- Read `save.nim` for progress data (which levels are complete)
- Accessible from main menu (add "Level Select" button) and from pause menu

**Files:** `src/systems/ui.nim`, `src/game.nim`, `src/systems/save.nim`

**Testing:** Open level select, verify grid. Navigate with keyboard. Select level 1, verify it starts. Locked levels are non-selectable.

---

## Dependency Graph

```
B-01 (Tweens) ──┬── B-02 (Menu entrance)
                ├── B-04 (Button polish)
                ├── B-05 (Pause dim)
                ├── B-06 (Level transitions)
                └── B-07 (Contextual HUD)

B-03 (Card breathing) — no deps
B-08 (Level select)   — no deps
```

B-01 is the critical path. B-03 and B-08 can start immediately in parallel with everything.

## Cross-Area Dependencies

- B-06 (level transitions) interacts with C-07 (death dissolve) — both modify death/respawn flow. C-07 should layer on top of B-06's flash, not replace it.
- B-07 (contextual HUD) complements C-09 (character switch flourish) — the HUD strip and the visual flourish fire on the same event.

## Technical Notes

- Silky is immediate-mode: animation state must be stored externally and applied each frame during `drawUI()`.
- The tween pool should be a module-level singleton or passed through the game state — avoid allocating tweens per frame.
- Existing squash/stretch logic in the renderer should eventually use the tween system, but that's a follow-up refactor, not part of these tickets.
- Use Chroma's `lighten()` / `darken()` for color brightness effects rather than manual RGB math.
