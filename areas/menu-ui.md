# Area B — Menu & UI Overhaul

**Goal:** Every screen feels alive, animated, and polished. Silky + Boxy used to their full potential.

**Priority:** Critical — B-02 (main menu overhaul) is the highest-impact remaining ticket.

---

## Current State

**UI system:** `src/systems/ui.nim` (1,230 lines) uses Silky for immediate-mode UI overlay on Boxy. Renders 7 game states: menu, playing, paused, levelWin, credits, actTitle, settings. Three tween pools (menu, pause, HUD) drive animations. Atlas-based sprite rendering via Silky.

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
- No layout budget system (spec requires fixed 500px vertical layout with absolute Y positions for every element)
- No hero panel (compact dark panel y=20-140 with title, tagline, character preview)
- Title still uses colored glow — spec now requires clean white "TOGETHER" text with NO colored glow (only subtle dark shadow for depth)
- No tagline ("A quiet platformer about color, cooperation, and timing")
- No character preview in hero panel (updates on ribbon hover)
- Menu uses single "Begin Journey" button instead of 4-button structure (New Game / Continue / Settings / Credits) at y=160-320
- No "Continue" button with save-awareness (dimmed when no save exists)
- No level progress indicator (act-colored blocks showing completion near Continue)
- No character ribbon at y=340-400 — currently uses cast cards with different layout. Spec requires all 6 cards evenly spaced in 60px ribbon
- Cards don't breathe (no ±2% scale sine oscillation with staggered phase)
- Cards don't have hover personality animations (Pip bounces, Luca sways, Bruno settles)
- Card hover doesn't update hero panel preview
- No "?" silhouettes for locked characters
- No animated bouncing characters background (characters drifting across screen behind all UI)

**Tween system:** `src/systems/animation.nim` (116 lines) — `TweenPool` with 64 slots, delayed start, completion callbacks. Easing functions: linear, easeInOutCubic, easeOutCubic, easeIn, easeOutElastic, easeOutBounce. Complete.

**Squash-stretch:** `src/entities/character.nim` (268 lines) has `squashX`, `squashY` fields with exponential recovery (8.0 * dt), `triggerLanding()` (1.3x/0.7x), `triggerJump()` (0.7x/1.3x), and celebration bounce. Per-character idle fidgets implemented (Pip bounce, Luca sway, Bruno weight shift, Cara look-around, Felix blink, Ivy breathing). Rendering via `drawWidth()`/`drawHeight()` anchored to feet. Missing: movement lean (no `rotation` field), fall stretch (velocity-proportional), wall slide compress (Cara), proportional landing intensity, double-jump stretch variant.

**Pause menu:** Fully styled with dark overlay fade (0.2s), modal slide-down (0.25s ease-out-cubic), 4 buttons (Resume, Restart, Menu, Settings) with staggered fade-in. Keyboard and mouse navigation. Complete.

**Level transitions:** `TransitionState` implemented in `src/game.nim` (1,012 lines). `transitionAlpha`, `transitionColor`, `transitionPool` manage fade-out/fade-in sequences. Death flash implemented. Act title cards with fade/hold/fade sequence. Complete.

**Contextual HUD:** Character info strip slides in on switch (0.2s easeOutCubic), narration ribbon with typewriter effect (~40 chars/sec), level label fades in/out. All elements auto-dismiss. Complete.

**Save system:** `src/systems/save.nim` (72 lines) — `SaveData` with fullscreen, vsync, windowPreset, levelStars `Table[int, array[3, bool]]`. jsony serialization.

**Game states:** `menu`, `playing`, `paused`, `levelWin`, `credits`, `actTitle`, `settings`. No `levelSelect` or `won` state.

---

## Tickets

### B-01 · Tween and easing infrastructure `[critical]` — COMPLETE

`src/systems/animation.nim` (116 lines) provides:
- Easing functions: `linear`, `easeInOutCubic`, `easeOutCubic`, `easeIn`, `easeOutElastic`, `easeOutBounce`
- `Tween` object with `startVal`, `endVal`, `duration`, `elapsed`, `easing`, `onUpdate`, `onComplete`
- `TweenPool` with 64 fixed slots, delayed start support
- `initTweenPool()`, `startTween()`, `updateTweens(dt)`, `cancelTween(id)`, `isActive(id)`

**Files:** `src/systems/animation.nim`

---

### B-02 · Main menu overhaul `[critical]`

**Depends on:** B-01

Complete redesign of the main menu for emotional resonance. Thomas Was Alone-inspired: minimalist but warm. Strict layout-budgeted design — every element has a fixed vertical slot.

**What exists:** Title fade-in, cast card entrance animations, single "Begin Journey" button with polish, settings link, atmosphere particles, keyboard cast preview.

**What to build — the full spec vision:**

**Layout budget (500px design height, all Y values absolute):**
The menu must fit within the visible window. Every element has a fixed vertical slot. Nothing overlaps; nothing is pushed off-screen.

| Zone | Y range | Height | Content |
|------|---------|--------|---------|
| Hero panel | 20–140 | 120px | Title, tagline, selected character preview |
| Gap | 140–160 | 20px | Empty breathing room |
| Buttons | 160–320 | 160px | 4 buttons, 34px tall each, 6px gap between |
| Gap | 320–340 | 20px | Empty breathing room |
| Character ribbon | 340–400 | 60px | All 6 character cards, evenly spaced |
| Gap | 400–420 | 20px | Empty |
| Help text | 420 | — | Navigation hints |
| Version stamp | 460 | — | Build version |

**Hero panel (y=20 to y=140, max 120px):** A compact dark panel. Contains only: title, tagline, and a small character preview for the currently selected/hovered character. The panel must NOT exceed 140px bottom edge — this is the hard constraint that keeps buttons visible.

**Title:** "TOGETHER" rendered in clean white text, horizontally centered within the hero panel. **No colored glow behind the title text.** The old green/yellow glow effect is removed entirely. If any glow is used, it must be a very subtle dark shadow (black at 20-30% alpha, 2-3px offset) for depth only — never a bright or colored halo. The title must read as crisp white on dark background. Text fades in on menu enter (0.6s ease-out).

**Tagline:** "A quiet platformer about color, cooperation, and timing" — rendered below the title with **at least 20px vertical gap** from the title baseline to the tagline top. Small warm-white text, centered. Must not crowd the title.

**Character preview in hero panel:** When a character card is hovered/selected in the ribbon below, a small preview appears in the hero panel: character name, role text (e.g., "nimble, precise / double jump"), and a one-line personality hint. Each text line within the preview must have **at least 20px vertical spacing** between lines. No cramming.

**Menu buttons (y=160 to y=320):** Four vertically stacked buttons centered horizontally: "New Game", "Continue" (dimmed if no save exists), "Settings", "Credits". **All four buttons must be visible at all times.** Each button is 34px tall with 6px vertical gap between them. Buttons are positioned BELOW the hero panel with a clear 20px gap — never behind or overlapping the panel. Clean rectangles with soft edges. Each button: hover brightens + slight scale (1.03x, 0.12s ease-out), press squash (0.97x vertical, 0.05s) then bounce (1.0x, 0.15s ease-out-elastic). Keyboard/gamepad navigation with animated selection indicator that slides between options (0.15s ease-out). 60ms stagger fade-in on menu enter.

**Level progress indicator:** If save exists, show a compact progress row near the Continue button: small act-colored blocks representing levels (filled = complete, outline = unlocked incomplete, dim = locked). Non-intrusive. Fades in 0.2s after buttons appear.

**Character ribbon (y=340 to y=400):** Horizontal row of **all 6** character cards, evenly spaced across the screen width. Every card must be visible — no cards hidden or clipped. Each card: character rectangle at actual proportions (scaled to fit within 60px height) with name below in small text, soft glow in character color. Unlocked characters are bright and alive; locked ones are dark silhouettes with "?" mark. Cards breathe (+-2% scale, 2s sine, staggered phase per card). On hover: card brightens, glow intensifies, brief personality animation (Pip bounces, Luca sways, Bruno settles weight), and the hero panel preview updates to show that character's details.

**Animated background:** Characters (unlocked ones from save, or all 6 as silhouettes on fresh start) drift and bounce playfully across the screen behind all UI elements. Slow, floaty physics — gentle bounces off screen edges and each other. Muted versions of their colors (60% alpha). Subtle parallax depth: smaller characters drift slower in the back, larger ones closer to the viewer.

**Ambient particles:** Gentle particle field across the entire menu. Slow-drifting dots in warm colors (soft gold, pale pink, light teal). ~15 particles on screen, life 4-6s, gentle upward drift (10-20 px/s), slight sine wave on X axis. Low alpha (0.2-0.4). Creates warmth without distraction.

**Overall mood:** Warm color palette — soft golds, gentle pinks, deep comforting background. The screen should feel like a cozy invitation to play. Every element breathes. Nothing is static.

**Implementation delta (what needs to change):**
- Replace single "Begin Journey" button with 4-button vertical menu (New Game, Continue, Settings, Credits) at fixed Y=160-320
- Add hero panel (y=20-140) with title, tagline, and character preview — max 120px tall
- Title: clean white "TOGETHER", **remove all colored glow/shimmer**. Only subtle dark shadow for depth. No color cycling.
- Add tagline below title with 20px gap
- Add character preview in hero panel that updates on ribbon hover
- Add "Continue" save-awareness: read save data to determine if progress exists, dim button if not
- Replace old cast card layout with character ribbon (y=340-400) — all 6 cards evenly spaced, 60px height zone
- Add animated bouncing characters to menu background (behind all UI elements)
- Add level progress indicator bar near Continue button
- Add card breathing animation (+-2% scale sine, staggered phase)
- Add card hover personality animations + hero panel preview update
- Add locked character "?" silhouettes based on save progress
- Extend title fade-in to 0.6s (currently 0.4s)
- Move settings from bottom-right link to proper menu button
- Menu atmosphere particles may already partially fulfill the ambient particles spec — verify and enhance

**Files:** `src/systems/ui.nim`, `src/systems/render_backend.nim`, `src/systems/particles.nim`, `src/systems/save.nim`

**Testing:** Visual — enter menu, verify layout budget (hero panel ≤140px, buttons at 160-320, ribbon at 340-400). Title is clean white with NO colored glow. All 4 buttons visible. All 6 character cards visible in ribbon. Hovering a card updates the hero panel preview. Animated background with bouncing characters behind UI. "Continue" dimmed on fresh start. Keyboard navigation slides between all 4 options.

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

### B-05a · Pause overlay and background dim `[high]` — COMPLETE

**Depended on:** B-01

Dark overlay fades from 0→0.6 alpha over 0.2s (ease-out). Game world continues rendering behind the overlay. Creates a "world is waiting for you" feel.

**Files:** `src/systems/ui.nim`, `src/systems/render_backend.nim`

---

### B-05b · Pause modal card and title `[high]` — COMPLETE

**Depended on:** B-01

Pause card slides down from top of screen (0.25s ease-out-cubic), centered. "Paused" title in warm white.

**Files:** `src/systems/ui.nim`

---

### B-05c · Pause button layout and interaction `[high]` — COMPLETE

**Depended on:** B-05b

Four buttons stacked vertically: Resume, Restart Level, Settings, Return to Menu. Staggered fade-in (50ms). Keyboard and mouse hover navigation.

**Files:** `src/systems/ui.nim`

---

### B-06a · Fade overlay infrastructure `[critical]` — COMPLETE

**Depended on:** B-01

`TransitionState` enum in game.nim. `transitionAlpha`, `transitionColor`, `transitionTimer` fields. Full-screen color overlay rendered after world pass, before UI. `startTransition()` drives alpha through fade-out/hold/fade-in phases via tweens.

**Files:** `src/game.nim`, `src/systems/render_backend.nim`

---

### B-06b · Level-to-level fade transitions `[high]` — COMPLETE

**Depended on:** B-06a

Same-act transitions fade to active character's color (0.4s), swap level data during hold, fade into new level (0.4s). Menu-to-game and game-to-menu fade to black.

**Files:** `src/game.nim`

---

### B-06c · Act transition title cards `[high]` — COMPLETE

**Depended on:** B-06a

`actTitle` game state shows act name with fade/hold/fade sequence when crossing act boundaries. Cinematic title card on solid dark background.

**Files:** `src/game.nim`, `src/systems/ui.nim`

---

### B-06d · Death flash overlay `[medium]` — COMPLETE

**Depended on:** B-06a

On character death: quick flash overlay using the fade overlay infrastructure. Sharp and immediate. Respawn animation follows (C-07).

**Files:** `src/game.nim`

---

### B-07 · Contextual HUD `[high]` — COMPLETE

**Depended on:** B-01

Character info strip slides in on character switch (0.2s easeOutCubic from -200 to 20), holds 2s, slides out. Narration ribbon with typewriter reveal (~40 chars/sec), auto-hold, fade-out. Level indicator fades in on level start (0.3s), fades out after 3s. Minimal persistent elements.

**Files:** `src/systems/ui.nim`

---

### B-08a · Level select state and act-grouped layout `[medium]`

No dependencies.

**What to do:**
- Register `levelSelect` game state in `src/game.nim` (currently not in the `GameState` enum)
- Render 5 horizontal rows, one per act. Each row: act title header on the left ("Act 1 — Awakening" in act color), then 6 level cells in a horizontal strip
- Accessible from main menu via "Level Select" button (add to B-02 menu options once B-02 is done, or add to current menu)
- Back button returns to menu
- Silky layout, clean spacing, dark background

**Files:** `src/game.nim`, `src/systems/ui.nim`

**Testing:** Open level select from menu, verify 5 act rows with level cells. Back button returns to menu.

---

### B-08b · Level cell rendering and save integration `[medium]`

**Depends on:** B-08a

**What to do:**
- Each level cell is a small square (48x48) showing the level number centered
- Three visual states driven by save data:
  - Completed: filled with act color, small checkmark in corner
  - Available: outlined in act color, bright
  - Locked: dim gray silhouette, no number
- Currently selected cell has a bright border pulse
- Read completion state from save system (`levelStars` in `SaveData`)

**Files:** `src/systems/ui.nim`, `src/systems/save.nim`

**Testing:** Verify cells match save progress. Completed levels show checkmarks. Locked levels are dim.

---

### B-08c · Level select navigation and launch `[medium]`

**Depends on:** B-08b

**What to do:**
- Arrow key and gamepad navigation across the level grid
- Left/right moves between levels within an act row. Up/down moves between act rows, preserving column position
- Select/enter key launches the chosen level (transition via B-06a)
- Cannot select locked levels — show brief flash rejection on attempt
- Escape returns to menu

**Files:** `src/systems/ui.nim`, `src/game.nim`

**Testing:** Navigate grid with keyboard. Select completed level — starts. Locked level — rejection flash. Escape → menu.

---

### B-09a · Squash-stretch state fields and render integration `[critical]` — COMPLETE

**Depended on:** B-01

`squashX`, `squashY` float fields on `Character` type (default 1.0). Render pass applies scale transforms via `drawWidth()`/`drawHeight()` anchored to character center-bottom (feet stay on ground). Exponential recovery (8.0 * dt) in `updateAnimation()`. All deformations layer through these fields.

**Files:** `src/entities/character.nim`, `src/systems/render_backend.nim`

---

### B-09b · Landing squash and jump stretch `[critical]` — PARTIALLY COMPLETE

**Depends on:** B-09a

**What exists:**
- `triggerLanding()`: sets squashX=1.3, squashY=0.7 on ground contact
- `triggerJump()`: sets squashX=0.7, squashY=1.3 on jump initiation
- Called from `updatePhysics()` on landing transition

**What's missing vs spec:**
- **Proportional landing intensity:** Spec says landing squash should scale with fall velocity (minimum threshold so short falls don't trigger). Current implementation uses fixed 1.3/0.7 values regardless of fall speed. Should scale: `squashX = 1.0 + 0.25 * min(1.0, abs(vy) / TerminalVelocity)`.
- **Double-jump stretch:** Pip's double jump should trigger a second smaller stretch (0.9x width, 1.12x height). Currently uses same values as regular jump.
- **Elastic recovery via tween:** Spec says landing recovery should use ease-out-elastic over 0.15s. Current implementation uses exponential decay (simpler, close, but not elastic).

**Files:** `src/systems/animation.nim`, `src/systems/physics.nim`, `src/entities/character.nim`

**Testing:** Fall from different heights — verify squash proportional to fall distance. Pip double-jump — verify smaller second stretch.

---

### B-09c · Fall stretch and movement lean `[high]`

**Depends on:** B-09a

**What to do:**
- **Fall stretch:** When falling faster than 200 px/s, gradually stretch to 0.9x width, 1.15x height at terminal velocity. Proportional to fall speed. Implement by setting `squashX`/`squashY` directly based on `vy` during falling (override idle recovery while airborne and falling fast).
- **Movement lean:** Add `rotation: float` field to `Character` (does not exist yet). While moving horizontally, tilt 2-3° in movement direction (lerp over 0.08s). On direction reversal, briefly overshoot to -1° then settle (0.1s). Standing still: return to 0° over 0.12s. Apply rotation transform in render pass anchored to center-bottom.
- **Cara wall slide compress:** During wall slide (Cara touching wall + falling, detected in physics), compress 0.9x width, 1.05x height, offset 1-2px into wall.

**Files:** `src/entities/character.nim` (new `rotation` field), `src/systems/renderer.nim` (rotation transform), `src/systems/physics.nim` (wall-slide compress trigger)

**Testing:** Move a character — verify subtle tilt. Fall from height — verify vertical stretch increases. Cara wall-slides — verify compression.

---

### B-10a · Win screen layout and character arrangement `[high]`

**Depends on:** B-01, B-06a

**What to do:**
- When the player completes the final level (L30), after H-04's ending, transition to a dedicated `won` game state (currently no `won` state exists — `levelWin` is the per-level win screen)
- Warm, deep background. All 6 characters arranged in a cozy group near center screen with overlapping warm glows
- "Together" title reappears center-top with all 6 character color glows active
- After 2s, fade in a clean stats summary below characters: levels completed, total deaths, total time
- After 5s or any key press, "Thank you for playing" fades in. Another key press → return to main menu

**Note:** The existing `levelWin` state has a `renderWinModal()` proc showing "Together" title, "Everyone made it through." message, and earned stars. The `won` state would be distinct — a dedicated end-game celebration, not the per-level win screen.

**Files:** `src/game.nim`, `src/systems/ui.nim`, `src/systems/render_backend.nim`

**Testing:** Complete level 30 (or simulate win state). Verify: warm background, characters grouped with glows, title, stats fade-in, exit flow to menu.

---

### B-10b · Win screen confetti particles `[medium]`

**Depends on:** B-10a

**What to do:**
- On win screen entry: confetti-style particle burst — 40-60 particles in all 6 character colors, burst upward from bottom with gravity, tumble and spin (rotate while falling), life 3-4s
- After initial burst, gentle continuous sparkle particles (bright, colorful, slow upward drift, ~10 on screen)

**Files:** `src/systems/particles.nim`

**Testing:** Enter win screen. Verify confetti burst followed by continuous sparkles in character colors.

---

## Dependency Graph

```
B-01 (Tweens) ✓ ──┬── B-02 (Main menu) ──┬── B-03 (Card personality)
                   │                       └── B-04 (Button polish)
                   ├── B-05a (Pause overlay) ✓
                   ├── B-05b (Pause modal) ✓ ── B-05c (Pause buttons) ✓
                   ├── B-06a (Fade infra) ✓ ──┬── B-06b (Level fades) ✓
                   │                          ├── B-06c (Act title cards) ✓
                   │                          ├── B-06d (Death flash) ✓
                   │                          └── B-10a (Win layout) ── B-10b (Win confetti)
                   ├── B-07 (Contextual HUD) ✓
                   └── B-09a (Squash fields) ✓ ──┬── B-09b (Landing/jump) ~
                                                  └── B-09c (Fall/lean)

B-08a (Level select state) ── B-08b (Cell render) ── B-08c (Navigation)
```

**Remaining work:** B-02 (critical), B-09b (critical — proportional landing, double-jump), B-09c (high — fall stretch, movement lean, wall compress), B-03 (high), B-04 (high), B-10a (high), B-10b (medium), B-08a/b/c (medium).

## Cross-Area Dependencies

- **B-02** (main menu) uses save data from `save.nim` for Continue button awareness and level progress indicator. Compatible with **H-05** (star challenges, complete) which uses `levelStars`.
- **B-06** (level transitions, complete) interacts with **C-07** (death dissolve, complete) — both modify death/respawn flow.
- **B-07** (contextual HUD, complete) complements **C-09** (character switch flourish, complete) — both fire on character switch.
- **B-08** (level select) displays star ratings from **H-05** (star challenges, complete).
- **B-09b** (landing squash) pairs with **C-08b** (landing shake) for maximum impact feel.
- **B-10a** (win celebration) follows **H-04** (Act 5 homecoming narrative). Uses **G-01** (proximity glow) and **F-02** (idle personality animations, complete) if available.
- **B-02** menu buttons include "Settings" — coordinates with **I-01** (settings screen, complete).

## Technical Notes

- Silky is immediate-mode: animation state must be stored externally and applied each frame during `renderOverlay()`.
- The three tween pools (menu, pause, HUD) are already in ui.nim — B-02 can extend the menu pool.
- The layout budget (500px design height) is the hard constraint. All Y positions are absolute — no dynamic layout. If the window is taller than 500px, center the layout vertically.
- Hero panel (y=20-140): render as a dark filled rect with soft edges. Character preview within the panel shows text info only — no mini character render needed.
- Title: "TOGETHER" in clean white. **Remove all colored glow/shimmer code.** Any existing glow halo, color cycling, or shimmer sweep must be deleted. Only a subtle dark drop shadow (black at 20-30% alpha, 2-3px offset) is permitted for depth.
- The animated bouncing characters background (B-02) should be rendered in `renderer.nim`'s `renderMenu()` proc (Boxy layer), not in the Silky overlay — they're world-space decorations, not UI elements. Rendered behind all UI elements.
- Use Chroma's `lighten()` / `darken()` for color brightness effects.
- The 4-button menu structure (y=160-320) should preserve keyboard/gamepad navigation. Track `menuCursor: int` (0-3) for button selection. Each button 34px tall with 6px gap.
- "Continue" button save-awareness: check if any level in `levelStars` has completion data. If no progress, dim the Continue button and skip it in keyboard navigation.
- Character ribbon (y=340-400): evenly space all 6 cards across screen width. Each card scaled to fit within 60px height. On hover, update hero panel preview with character details.
- Movement lean (B-09c): anchor rotation at character center-bottom so feet stay planted. Small angles (2-3°) avoid visual artifacts with axis-aligned rendering.
