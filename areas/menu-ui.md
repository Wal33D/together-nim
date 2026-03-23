# Area B — Menu & UI Overhaul

**Goal:** Every screen feels alive, animated, and polished. Silky + Boxy used to their full potential.

**Priority:** Critical — B-02 (main menu overhaul) is the highest-impact remaining ticket.

---

## Current State

**UI system:** `src/systems/ui.nim` (1,004 lines) uses Silky for immediate-mode UI overlay on Boxy. Renders 7 game states: menu, playing, paused, levelWin, credits, actTitle, settings. Three tween pools (menu, pause, HUD) drive animations. Atlas-based sprite rendering via Silky.

**Current menu features:**
- Title fades in (0.4s easeOutCubic)
- 6 cast cards slide in with staggered delays (0.08s each, 0.5s duration)
- "Begin Journey" button scales in with easeOutElastic (0.3s, delayed 0.82s)
- Button has idle glow halo (sine pulse) and press animation (squash/bounce)
- Cast cards show character info, role descriptions, hero lines
- Settings link at bottom-right of menu
- Menu atmosphere particles exist (`menuAtmosphere` in game.nim)
- Keyboard support (1-6 keys for cast preview)

**What's missing vs spec vision for B-02:**
- No animated bouncing characters background (characters drifting across screen)
- No title glow/shimmer effect (color cycling through 6 character hues, ~8s cycle)
- No title shimmer sweep (white highlight traveling across letterforms every 4-5s)
- Menu uses single "Begin Journey" button instead of 4-button structure (New Game / Continue / Settings / Credits)
- No "Continue" button with save-awareness (dimmed when no save exists)
- No level progress indicator (act-colored blocks showing completion near Continue)
- Cards don't breathe (no ±2% scale sine oscillation with staggered phase)
- Cards don't have hover personality animations (Pip bounces, Luca sways, Bruno settles)
- No "?" silhouettes for locked characters

**Tween system:** `src/systems/animation.nim` (117 lines) — `TweenPool` with 64 slots, delayed start, completion callbacks. Easing functions: linear, easeInOutCubic, easeOutCubic, easeIn, easeOutElastic, easeOutBounce. Complete.

**Squash-stretch:** `src/entities/character.nim` has `squashX`, `squashY` fields with exponential recovery (8.0 * dt), `triggerLanding()` (1.3x/0.7x), `triggerJump()` (0.7x/1.3x), and celebration bounce. Rendering via `drawWidth()`/`drawHeight()` anchored to feet. Missing: movement lean (rotation), fall stretch (velocity-proportional), wall slide compress (Cara), proportional landing intensity, double-jump stretch variant.

**Pause menu:** Fully styled with dark overlay fade (0.2s), modal slide-down (0.25s ease-out-cubic), 4 buttons (Resume, Restart, Menu, Settings) with staggered fade-in. Keyboard and mouse navigation.

**Level transitions:** `TransitionState` implemented in `src/game.nim` (939 lines). `transitionAlpha`, `transitionColor`, `transitionPool` manage fade-out/fade-in sequences. Death flash implemented.

**Contextual HUD:** Character info strip slides in on switch (0.2s easeOutCubic), narration ribbon with typewriter effect (~40 chars/sec), level label fades in/out. All elements auto-dismiss.

**Save system:** `src/systems/save.nim` (50 lines) — `SaveData` with fullscreen, vsync, windowPreset, levelStars `Table[int, array[3, bool]]`. jsony serialization.

**Game states:** `menu`, `playing`, `paused`, `levelWin`, `credits`, `actTitle`, `settings`. No `levelSelect` state.

---

## Tickets

### B-01 · Tween and easing infrastructure `[critical]` — COMPLETE

`src/systems/animation.nim` (117 lines) provides:
- Easing functions: `linear`, `easeInOutCubic`, `easeOutCubic`, `easeIn`, `easeOutElastic`, `easeOutBounce`
- `Tween` object with `startVal`, `endVal`, `duration`, `elapsed`, `easing`, `onUpdate`, `onComplete`
- `TweenPool` with 64 fixed slots, delayed start support
- `initTweenPool()`, `startTween()`, `updateTweens(dt)`, `cancelTween(id)`, `isActive(id)`

**Files:** `src/systems/animation.nim`

---

### B-02 · Main menu overhaul `[critical]`

**Depends on:** B-01

Complete redesign of the main menu for emotional resonance. Thomas Was Alone-inspired: minimalist but warm.

**What exists:** Title fade-in, cast card entrance animations, single "Begin Journey" button with polish, settings link, atmosphere particles, keyboard cast preview.

**What to build — the full spec vision:**

**Animated background:** Characters (unlocked ones from save, or all 6 as silhouettes on fresh start) drift and bounce playfully across the screen. Slow, floaty physics — gentle bounces off screen edges and each other. Muted versions of their colors (60% alpha). Subtle parallax depth: smaller characters drift slower in the back, larger ones closer to the viewer. Creates a living, breathing backdrop that says "these are your friends."

**Title:** "Together" rendered large, center-top. Soft glow halo behind text (character-colored gradient, slow color cycling through all 6 character hues, ~8s full cycle). Shimmer effect: a light sweep passes across the title text every 4-5 seconds (left to right, subtle white highlight traveling across letterforms). Text fades in on menu enter (0.6s ease-out).

**Menu options:** Four vertically stacked buttons, center-screen below title: "New Game", "Continue" (dimmed if no save exists), "Settings", "Credits". Clean rectangles with soft edges. Each button: hover brightens + slight scale (1.03x, 0.12s ease-out), press squash (0.97x vertical, 0.05s) then bounce (1.0x, 0.15s ease-out-elastic). Keyboard/gamepad navigation with animated selection indicator that slides between options (0.15s ease-out). 60ms stagger fade-in on menu enter.

**Level progress indicator:** If save exists, show a compact progress row near the Continue button: small act-colored blocks representing levels (filled = complete, outline = unlocked incomplete, dim = locked). Non-intrusive. Fades in 0.2s after buttons appear.

**Character cards:** Row of character portraits near bottom of screen. Each card: character rectangle at actual proportions with name below in small text, soft glow in character color. Unlocked characters are bright and alive; locked ones are dark silhouettes with "?" mark. Cards breathe (+-2% scale, 2s sine, staggered phase per card). On hover: card brightens, glow intensifies, brief personality animation (Pip bounces, Luca sways, Bruno settles weight).

**Ambient particles:** Gentle particle field across the entire menu. Slow-drifting dots in warm colors (soft gold, pale pink, light teal). ~15 particles on screen, life 4-6s, gentle upward drift (10-20 px/s), slight sine wave on X axis. Low alpha (0.2-0.4). Creates warmth without distraction.

**Overall mood:** Warm color palette — soft golds, gentle pinks, deep comforting background. The screen should feel like a cozy invitation to play. Every element breathes. Nothing is static.

**Implementation delta (what needs to change):**
- Replace single "Begin Journey" button with 4-button vertical menu (New Game, Continue, Settings, Credits)
- Add "Continue" save-awareness: read save data to determine if progress exists, dim button if not
- Add animated bouncing characters to menu background (separate from cast cards — these are background decoration)
- Add title glow halo with color cycling (6 hues, 8s period) and shimmer sweep (4-5s period)
- Add level progress indicator bar near Continue button
- Add card breathing animation (+-2% scale sine, staggered phase)
- Add card hover personality animations
- Add locked character "?" silhouettes based on save progress
- Extend title fade-in to 0.6s (currently 0.4s)
- Move settings from bottom-right link to proper menu button
- Menu atmosphere particles may already partially fulfill the ambient particles spec — verify and enhance

**Files:** `src/systems/ui.nim`, `src/systems/render_backend.nim`, `src/systems/particles.nim`, `src/systems/save.nim`

**Testing:** Visual — enter menu, verify animated background with bouncing characters, title glow/shimmer, 4-button menu, progress indicator (if save exists), breathing character cards, ambient particles. "Continue" should be dimmed on fresh start. Keyboard navigation should slide between all 4 options.

---

### B-03 · Character card personality detail `[high]`

**Depends on:** B-02

Enhance menu character cards from B-02 with richer personality expression.

**What to do:**
- Each card gets idle micro-animations unique to the character:
  - Pip's eyes dart around curiously
  - Luca's body tilts as if daydreaming
  - Bruno settles and shifts weight
  - Cara's gaze scans upward (looking for walls)
  - Felix blinks slowly and contentedly
  - Ivy sways with a graceful rhythm
- On hover: show ability name and a one-line personality quote:
  - Pip: "What's up there?"
  - Luca: "I was just... floating."
  - Bruno: "I'll hold this."
  - Cara: "Watch me."
  - Felix: "...no rush."
  - Ivy: "Gently, now."
- Color brightness pulse via Chroma (+-10% lightness, offset per card)
- Hovered card has brighter glow ring (0.15s ease-in transition)

**Files:** `src/systems/ui.nim`, `src/systems/render_backend.nim`

**Testing:** Hover over each character card, verify unique micro-animation and personality quote. Verify color pulse is staggered per card.

---

### B-04 · Menu button interaction polish `[high]`

**Depends on:** B-02

**What to do:**
- Focused/hovered menu button gets a glow halo behind it (additive blend, slow pulse)
- "New Game" on first launch has a subtle beckoning glow to draw the eye
- "Continue" button shows tiny character silhouettes of the current party at that save point
- Button press triggers a brief warmth flash (screen-wide, very subtle gold overlay, 0.1s fade) before the state transition begins
- Selection state has an animated underline or side indicator that slides smoothly between options on keyboard/gamepad navigation

**Files:** `src/systems/ui.nim`

**Testing:** Hover over menu buttons, verify glow halo. On first launch, verify "New Game" beckoning glow. Press a button, verify warmth flash. Navigate with keyboard, verify sliding selection indicator.

---

### B-05 · Pause menu overhaul `[critical]` — COMPLETE

**Depended on:** B-01

Pause menu with semi-transparent dark overlay (fade 0→0.6 alpha, 0.2s), modal slide-down (0.25s ease-out-cubic), 4 vertically stacked buttons (Resume, Restart, Settings, Return to Menu) with staggered fade-in (50ms). Keyboard and mouse hover navigation.

**Files:** `src/systems/ui.nim`, `src/systems/render_backend.nim`

---

### B-06 · Level transition system `[critical]` — COMPLETE

**Depended on:** B-01

`TransitionState` implemented in game.nim. Level complete → fade to character color (0.4s) → swap level → fade from color (0.4s). Death: flash effect. Full-screen rect with `transitionColor` at `transitionAlpha`. No hard-cut state changes remain.

**Files:** `src/game.nim`, `src/systems/renderer.nim`

---

### B-07 · Contextual HUD `[high]` — COMPLETE

**Depended on:** B-01

Character info strip slides in on character switch (0.2s easeOutCubic from -200 to 20), holds 2s, slides out. Narration ribbon with typewriter reveal (~40 chars/sec), auto-hold, fade-out. Level indicator fades in on level start (0.3s), fades out after 3s. Minimal persistent elements.

**Files:** `src/systems/ui.nim`

---

### B-08 · Level select screen `[medium]`

No dependencies.

**What to do:**
- Add `levelSelect` to game state enum in `src/game.nim`
- Grid or path layout showing levels 1-30 (unlocked based on save progress via `levelStars` in save data)
- Each cell: level number, background tinted to act color, completion checkmark if beaten
- Locked levels: dim silhouettes, no interaction
- Keyboard/gamepad navigation: arrow keys move selection, Enter/A starts level, Escape/B returns to menu
- Star display per level (from `levelStars` in `SaveData`) if H-05 star challenges are implemented
- Accessible from main menu (add to menu buttons once B-02 is done) and from pause menu

**Files:** `src/systems/ui.nim`, `src/game.nim`, `src/systems/save.nim`

**Testing:** Open level select, verify grid with act-colored cells. Navigate with keyboard. Select a completed level, verify it starts. Locked levels are non-selectable. Stars display if earned.

---

### B-09 · Squash-stretch character dynamics `[critical]` — PARTIALLY COMPLETE

**Depends on:** B-01

The single most impactful juice system. Characters deform dynamically in response to physics, making them feel alive and weighty.

**What exists:** Core squash-stretch infrastructure is implemented in `src/entities/character.nim`:
- `squashX`, `squashY` fields (default 1.0) with exponential recovery (lerp toward 1.0 at 8.0 * dt)
- `triggerLanding()`: sets squashX=1.3, squashY=0.7 on ground contact
- `triggerJump()`: sets squashX=0.7, squashY=1.3 on jump initiation
- Celebration bounce: squashY compresses to 0.8, bounces to 1.15, recovers
- `drawWidth()`, `drawHeight()`, `drawX()`, `drawY()` render helpers that apply deformation
- Rendering anchored to character feet (bottom edge stays on ground)
- Physics integration: `triggerLanding()` called in `updatePhysics()` on landing transition

**What's missing vs spec vision:**
- **Movement lean:** While moving horizontally, character should tilt 2-3° in movement direction (via rotation or skew). Lerp to target angle over 0.08s. On direction reversal, overshoot to -1° then settle (0.1s). Return to 0° over 0.12s when stopped. Needs a `rotation: float` field on character and rotation transform in the render pass.
- **Fall stretch:** When falling faster than 200 px/s, character should gradually stretch vertically (up to 0.9x width, 1.15x height at terminal velocity). Proportional to fall speed. Currently no velocity-dependent deformation during falling.
- **Wall slide compress (Cara):** During wall slide, Cara should compress slightly against the wall (0.9x width, 1.05x height, offset 1-2px into wall). Needs wall-slide state detection in physics.
- **Proportional landing intensity:** Spec says landing squash intensity should be proportional to fall velocity with a minimum threshold. Current implementation uses fixed values regardless of fall speed.
- **Double jump stretch:** Pip's double jump should trigger a second smaller stretch (0.9x width, 1.12x height). Currently same as regular jump.

**Implementation notes:**
- Add `rotation: float` to character for movement lean
- Track `fallSpeed` or use `vy` to drive fall stretch proportionally
- Detect wall-slide state in physics (Cara touching wall + falling) for wall compress
- Scale landing squash by `min(1.0, abs(vy) / terminalVelocity)` for proportional intensity
- All deformations layer: fall stretch should be overridden by landing squash on contact

**Files:** `src/entities/character.nim`, `src/systems/renderer.nim`, `src/systems/physics.nim`

**Testing:** Move a character — verify subtle tilt in movement direction. Fall from height — verify vertical stretch increases with speed. Land — verify squash proportional to fall distance. Cara wall-slides — verify compression against wall. Pip double-jumps — verify smaller second stretch.

---

### B-10 · Win celebration screen `[high]`

**Depends on:** B-01, B-06

When the player completes the final level (L30), show a dedicated celebration screen — the emotional payoff for the entire game.

**What to build:**

**Entry:** Fade from H-04's ending to a warm, deep background. All 6 characters arranged in a cozy group near center screen, overlapping glows blending into rich warm light (builds on G-01 if available, or standalone warm glow). Characters do their idle personality animations (F-02) at 1.5x speed — they're happy.

**Particle celebration:** Confetti-style particle burst on entry: 40-60 particles in all 6 character colors, burst upward from bottom with gravity, tumble and spin, life 3-4s. After initial burst, gentle continuous sparkle particles (similar to menu ambient but brighter, more colorful).

**Title:** "Together" reappears, same styling as main menu title (B-02) but with all 6 character color glows active simultaneously. Full shimmer effect.

**Stats:** After 2s, fade in a clean stats summary below the characters: levels completed, total deaths, total time, stars earned (if H-05). Clean, small, not the focus — the characters are the focus.

**Exit:** After 5s or on any key press, "Thank you for playing" fades in below stats. Another key press → fade to credits or main menu.

**Files:** `src/game.nim`, `src/systems/ui.nim`, `src/systems/render_backend.nim`, `src/systems/particles.nim`

**Testing:** Complete level 30 (or simulate win state). Verify: warm background, characters grouped with glows, confetti burst, title with shimmer, stats fade-in, exit flow to credits/menu.

---

## Dependency Graph

```
B-01 (Tweens) ✓ ──┬── B-02 (Main menu overhaul) ──┬── B-03 (Card personality)
                   │                                └── B-04 (Button polish)
                   ├── B-05 (Pause menu) ✓
                   ├── B-06 (Level transitions) ✓ ── B-10 (Win celebration)
                   ├── B-07 (Contextual HUD) ✓
                   └── B-09 (Squash-stretch) ~

B-08 (Level select) — no deps
```

**Remaining work:** B-02 (critical), B-09 (critical — movement lean, fall stretch, wall compress, proportional landing), B-03 (high), B-04 (high), B-10 (high), B-08 (medium).

## Cross-Area Dependencies

- **B-02** (main menu) uses save data from `save.nim` for Continue button awareness and level progress indicator. Compatible with **H-05** (star challenges) which also uses `levelStars`.
- **B-06** (level transitions, complete) interacts with **C-07** (death dissolve) — both modify death/respawn flow.
- **B-07** (contextual HUD, complete) complements **C-09** (character switch flourish) — both fire on character switch.
- **B-08** (level select) displays star ratings from **H-05** (star challenges).
- **B-09** (squash-stretch) enhances **F-04** (level complete celebration) — celebration bounce uses squash-stretch system. Also referenced by **C-08** (screen shake) — landing shake pairs with landing squash for maximum impact.
- **B-10** (win celebration) follows **H-04** (Act 5 homecoming narrative). Uses **G-01** (proximity glow) and **F-02** (idle personality animations) if available. Rendered as dedicated end-game screen.
- **B-02** menu buttons include "Settings" — coordinates with **I-01** (settings screen, complete).

## Technical Notes

- Silky is immediate-mode: animation state must be stored externally and applied each frame during `renderOverlay()`.
- The three tween pools (menu, pause, HUD) are already in ui.nim — B-02 can extend the menu pool.
- The animated bouncing characters background (B-02) should be rendered in `renderer.nim`'s `renderMenu()` proc (Boxy layer), not in the Silky overlay — they're world-space decorations, not UI elements.
- Use Chroma's `lighten()` / `darken()` for color brightness effects.
- Title shimmer effect: render the title text to a Pixie image, then draw a moving highlight band over it using additive blending.
- The 4-button menu structure should preserve keyboard/gamepad navigation. Track `menuCursor: int` (0-3) for button selection.
- "Continue" button save-awareness: check if any level in `levelStars` has completion data, or if the save file exists with progress. If no progress, dim the Continue button and skip it in keyboard navigation.
