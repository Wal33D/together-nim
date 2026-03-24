# Together — Narrative Puzzle-Platformer in Nim

## Game Overview

A narrative puzzle-platformer inspired by Thomas Was Alone. Players guide a family of 6 sentient colored rectangles through 30 levels across 5 acts. Each character has a unique ability. No character can reach every exit alone — cooperation is the core mechanic and message.

Reference: original TypeScript version at `~/Documents/GitHub/candycomp`

---

## Characters

| # | Name | Color | Hex | Size | Ability | Personality |
|---|------|-------|-----|------|---------|-------------|
| 1 | Pip | Pink | #FF6B9D | 30x30 | Double jump | Curious explorer. First introduced. |
| 2 | Luca | Yellow | #FFD93D | 25x40 | Float/glide | Dreamer. Drifts gently when falling. |
| 3 | Bruno | Brown | #6B4423 | 50x50 | Heavy — activates weight-sensitive buttons | Slow but strong. |
| 4 | Cara | Light Pink | #FF9FF3 | 20x45 | Wall jump | Climbs where others can't. |
| 5 | Felix | Tan | #D4A574 | 35x35 | Extended coyote time | Patient, never rushed. |
| 6 | Ivy | Teal | #A8D8EA | 28x42 | Graceful fall (slow fall speed) | Lands in peace. |

---

## Technical Architecture

**Stack:** Pure Nim with treeform ecosystem. **NO SDL2.**

- **Windowing/Input:** Windy (treeform)
- **World Rendering:** Boxy (treeform) — OpenGL-backed batched renderer
- **UI Overlay:** Silky (treeform) — immediate-mode UI on top of Boxy
- **Image Handling:** Pixie (treeform) — compositing, effects, atlas generation
- **Color:** Chroma — color manipulation and conversion
- **Math:** vmath — vector/matrix math
- **Geometry:** bumpy — AABB, rectangles, collision helpers
- **Audio:** Pure Nim procedural audio via macOS CoreAudio/AudioToolbox (replace SDL2 audio)
- **Gamepad:** Pure Nim via IOKit/GameController framework or lightweight binding (replace SDL2 gamepad)

**Build:**
```
nim c -o:together -d:release -d:withAudio src/together.nim
```
Requirements: nim >= 2.0.0, packages from nimble/nimby.

### Source Modules (`src/`)

| File | Responsibility |
|------|---------------|
| `together.nim` | Entry point, Windy window, game loop, fullscreen toggle |
| `game.nim` | Game state machine (menu, playing, paused, levelComplete, won); orchestrates all systems |
| `constants.nim` | Physics constants, colors, dimensions, timing values |
| `build_info.nim` | Compile-time version and git commit info |
| `entities/character.nim` | Character type: position, velocity, dimensions, color, ability, emotional state |
| `entities/level.nim` | Level type: platforms, hazards, exits, buttons, doors, narration |
| `systems/physics.nim` | Gravity, AABB collision detection & resolution, per-character physics |
| `systems/camera.nim` | Smooth-follow camera with death/win hold beats |
| `systems/render_backend.nim` | Boxy wrapper: world rendering, backgrounds, platforms, characters, particles |
| `systems/ui.nim` | Silky-based UI: menus, HUD, pause screen, narration, level transitions |
| `systems/ui_assets.nim` | Pixie-based UI atlas generation (text, icons, sprites) |
| `systems/levels.nim` | All level definitions and level loader |
| `systems/audio.nim` | Procedural audio: sine wave synthesis, ambient music, sound effects |
| `systems/particles.nim` | Particle system: landing dust, proximity sparkles, death/respawn effects |
| `systems/animation.nim` | Squash/stretch, idle sway, emotional glow |
| `systems/save.nim` | JSON save/load for progress and preferences |
| `systems/gamepad.nim` | Controller/gamepad input |

---

## Current State (v0.3.0)

### What Works
- 12-level campaign (Acts 1-2) with Felix and Ivy playable
- Windy windowing with pseudo-fullscreen toggle (F11)
- Boxy world rendering with atmospheric parallax backgrounds
- Silky UI with menu, pause, HUD, and narration
- Procedural ambient music (sine wave synthesis)
- Particle system (landing dust, proximity sparkles)
- Jump buffering and coyote time polish
- Camera with smooth follow and death/win hold beats
- JSON save system with level progress and preferences
- Keyboard navigation for menu and pause screens

### What Needs Work — Iteration Priorities

#### 1. DROP SDL2 COMPLETELY (Critical)
SDL2 is currently used ONLY for:
- `systems/audio.nim` — procedural sine wave audio callbacks
- `systems/gamepad.nim` — controller input

Replace with:
- **Audio:** macOS CoreAudio/AudioToolbox via Nim FFI, or a pure Nim audio solution. Keep the procedural synthesis approach.
- **Gamepad:** macOS IOKit/GameController framework, or Windy-native input if available.

Goal: zero SDL2 dependency. Pure treeform stack + native macOS APIs.

#### 2. MENU AND UI OVERHAUL (Critical)
The menu and UI are functional but flat and lifeless. They need a complete emotional overhaul — Thomas Was Alone quality, minimalist but emotionally resonant:
- **Main menu atmosphere** — animated background with characters bouncing playfully, clean white title (no colored glow), compact hero panel (max 120px tall), warm inviting feel about friendship
- **Proper menu structure** — New Game, Continue (with progress), Settings, Credits. All 4 buttons visible below hero panel with clear 20px gap. Fixed vertical layout budget (see B-02).
- **Character presence** — all 6 character cards visible in ribbon at bottom, evenly spaced, with personality, breathing animations, hover details
- **Particles and warmth** — subtle ambient particles, soft glows, warm color palette that says "come play with us"
- **Smooth animations** — fade-ins, slide transitions, eased motion on every state change
- **Pause menu** — styled to match, with blur/dim background effect
- **Level transitions** — cinematic fade/wipe between levels, not hard cuts
- **HUD** — minimal, elegant, unobtrusive. Show info contextually.
- **Level select** — add a proper level select screen with star ratings / completion markers
- Use Silky and Boxy to their full potential for all UI rendering.

#### 3. VISUAL POLISH (High)
- **Glow effects** — characters should softly glow their color. Active character glows brighter.
- **Parallax backgrounds** — more depth layers, atmospheric color shifts per act
- **Screen transitions** — fade, wipe, dissolve between game states
- **Particle juice** — more particle types: jump burst, wall slide sparks, button activation shimmer, exit beckoning
- **Lighting** — soft ambient lighting that changes with mood/act
- Use Pixie for compositing effects, Chroma for color manipulation.

#### 4. GAMEPLAY FEEL (High)
- **Squash-stretch dynamics** — characters deform on landing, jumping, moving, and falling. The foundation of all game juice. Characters should feel weighty and alive, not rigid.
- **Tighter controls** — review acceleration/deceleration curves
- **Better feedback** — screen shake on death/landing/hazards, flash on hazard contact, subtle rumble feel on button activation
- **Death/respawn** — satisfying animation (dissolve out, reform at spawn), not just teleport
- **Character switching** — visual/audio flourish when switching active character
- **Level complete celebration** — slow-motion beat, happy bounces, confetti particles, rising chime
- **Win screen** — dedicated celebration screen after final level with all characters together
- **Moving platforms** — smooth, predictable, with visual cues

#### 5. AUDIO EVOLUTION (Medium)
- Replace SDL2 audio backend with pure Nim / CoreAudio
- Keep procedural synthesis — it's unique and beautiful
- Add musical progression: each act has a distinct tonal palette
- Contextual sound design: different ambience per level theme
- UI sounds: menu hover, select, back, transition swooshes

#### 6. CAMPAIGN AND NARRATIVE (Medium)
- Flesh out levels 13-30 (Acts 3-5)
- Narrative beats between levels — brief story moments
- Environmental storytelling through level design and background art
- Memorable ending for Act 5 — all characters converging
- Per-character flavor text and personality moments

#### 7. TECHNICAL QUALITY (Medium)
- Performance profiling and optimization
- Save system: add star ratings, per-level best times
- Clean module boundaries and reduce coupling
- Gamepad support without SDL2
- Accessibility: colorblind modes, input remapping

---

## Areas & Tickets (v0.4.0)

Each ticket is independently mergeable and testable. Dependency arrows show required ordering; tickets without dependencies can be worked in parallel.

### Area A — SDL2 Removal

Goal: zero SDL2 dependency. Pure treeform stack + native macOS APIs.

**A-01 · CoreAudio audio backend** `[critical]`
Replace SDL2 audio callback in `systems/audio.nim` with macOS AudioQueue (AudioToolbox framework) via Nim `{.importc.}` / `{.header.}` FFI. Keep the existing procedural sine wave synthesis, envelope shaping, and 16-voice mixer unchanged. Maintain the `-d:withAudio` compile flag so test builds still get silent stubs. Deliverable: `playSound()`, `startMusic()`, `stopMusic()` work identically but through CoreAudio. Files: `systems/audio.nim`.

**A-02 · IOKit gamepad backend** `[critical]`
Replace SDL2 gamecontroller in `systems/gamepad.nim` with IOKit HID Manager (`IOHIDManager`) via Nim FFI. Preserve the existing button/axis mapping, 8000-unit deadzone, and `applyControllerSnapshot()` test interface. Hot-plug connect/disconnect callbacks. Files: `systems/gamepad.nim`.

**A-03 · Replace SDL2 scancodes in input** `[critical]`
`systems/input.nim` imports sdl2 only for SCANCODE constants. Replace with Windy `ButtonKey` equivalents (Windy already handles keyboard in `together.nim`). Remove the sdl2 import. Files: `systems/input.nim`.

**A-04 · Purge SDL2 from project** `[critical]` · depends on: A-01, A-02, A-03
Remove `import sdl2` and `sdl2.init()` from `together.nim`. Remove `requires "sdl2"` from `together.nimble`. Verify `nim c -d:release -d:withAudio src/together.nim` builds and runs with zero SDL2 references. Files: `together.nim`, `together.nimble`, `Makefile`.

```
A-01 ──┐
A-02 ──┼── A-04
A-03 ──┘
```

---

### Area B — Menu & UI Overhaul

Goal: every screen feels alive, animated, and polished. Silky + Boxy used to their full potential.

**B-01 · Tween and easing infrastructure** `[critical]`
Create `systems/animation.nim` with: easing functions (linear, ease-in-out-cubic, ease-out-elastic, ease-out-bounce), a `Tween` object (start/end value, duration, easing, callback), a `TweenPool` (max 64 active tweens), and `updateTweens(dt)`. This is the foundation for all UI motion. Files: new `systems/animation.nim`.

**B-02 · Main menu overhaul** `[critical]` · depends on: B-01
Complete redesign of the main menu for emotional resonance. Thomas Was Alone-inspired: minimalist but warm.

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

**Menu buttons (y=160 to y=320):** Four vertically stacked buttons centered horizontally: "New Game", "Continue" (dimmed if no save exists), "Settings", "Credits". **All four buttons must be visible at all times.** Each button is 34px tall with 6px vertical gap between them. Buttons are positioned BELOW the hero panel with a clear 20px gap — never behind or overlapping the panel. Clean rectangles with soft edges. Each button: hover brightens + slight scale (1.03×, 0.12s ease-out), press squash (0.97× vertical, 0.05s) then bounce (1.0×, 0.15s ease-out-elastic). Keyboard/gamepad navigation with animated selection indicator that slides between options (0.15s ease-out). 60ms stagger fade-in on menu enter.

**Level progress indicator:** If save exists, show a compact progress row near the Continue button: small act-colored blocks representing levels (filled = complete, outline = unlocked incomplete, dim = locked). Non-intrusive. Fades in 0.2s after buttons appear.

**Character ribbon (y=340 to y=400):** Horizontal row of **all 6** character cards, evenly spaced across the screen width. Every card must be visible — no cards hidden or clipped. Each card: character rectangle at actual proportions (scaled to fit within 60px height) with name below in small text, soft glow in character color. Unlocked characters are bright and alive; locked ones are dark silhouettes with "?" mark. Cards breathe (±2% scale, 2s sine, staggered phase per card). On hover: card brightens, glow intensifies, brief personality animation (Pip bounces, Luca sways, Bruno settles weight), and the hero panel preview updates to show that character's details.

**Animated background:** Characters (unlocked ones from save, or all 6 as silhouettes on fresh start) drift and bounce playfully across the screen behind all UI elements. Slow, floaty physics — gentle bounces off screen edges and each other. Muted versions of their colors (60% alpha). Subtle parallax depth: smaller characters drift slower in the back, larger ones closer to the viewer.

**Ambient particles:** Gentle particle field across the entire menu. Slow-drifting dots in warm colors (soft gold, pale pink, light teal). ~15 particles on screen, life 4-6s, gentle upward drift (10-20 px/s), slight sine wave on X axis. Low alpha (0.2-0.4). Creates warmth without distraction.

**Overall mood:** Warm color palette — soft golds, gentle pinks, deep comforting background. The screen should feel like a cozy invitation to play. Every element breathes. Nothing is static.

Files: `systems/ui.nim`, `systems/render_backend.nim`, `systems/particles.nim`, `systems/save.nim`.

**B-03 · Character card personality detail** `[high]` · depends on: B-02
Enhance menu character cards from B-02 with richer personality expression. Each card gets idle micro-animations unique to the character: Pip's eyes dart around curiously, Luca's body tilts as if daydreaming, Bruno settles and shifts weight, Cara's gaze scans upward (looking for walls), Felix blinks slowly and contentedly, Ivy sways with a graceful rhythm. On hover: show ability name and a one-line personality quote (Pip: "What's up there?", Bruno: "I'll hold this.", etc.). Color brightness pulse via Chroma (±10% lightness, offset per card). Hovered card has brighter glow ring (0.15s ease-in transition). Files: `systems/ui.nim`, `systems/render_backend.nim`.

**B-04 · Menu button interaction polish** `[high]` · depends on: B-02
Focused/hovered menu button gets a glow halo behind it (additive blend, slow pulse). "New Game" on first launch has a subtle beckoning glow to draw the eye. "Continue" button shows tiny character silhouettes of the current party at that save point. Button press triggers a brief warmth flash (screen-wide, very subtle gold overlay, 0.1s fade) before the state transition begins. Selection state has an animated underline or side indicator that slides smoothly between options on keyboard/gamepad navigation. Files: `systems/ui.nim`.

**B-05a · Pause overlay and background dim** `[high]` · depends on: B-01
When pausing, keep the game world rendering behind a dark overlay that fades from 0→0.7 alpha over 0.2s (ease-out). Desaturate the world via Chroma (shift saturation to 20%). Slow world time to 10% — characters drift gently, particles still float, but gameplay is frozen. Creates a "world is waiting for you" feel instead of a dead screen. Files: `systems/ui.nim`, `systems/render_backend.nim`.

**B-05b · Pause modal card and title** `[high]` · depends on: B-01
Pause card slides down from top of screen (0.25s ease-out-cubic), centered both axes. Clean dark rectangle with subtle rounded corners and thin border in the active character's color (1px, 30% alpha). Title "Paused" in warm white with gentle breathing scale (±1%, 2s sine). Files: `systems/ui.nim`.

**B-05c · Pause button layout and interaction** `[high]` · depends on: B-05b
Four buttons stacked vertically with 12px even spacing: Resume, Restart Level, Settings, Return to Menu. Fixed-width rectangles, centered text. Hover: brighten background + scale 1.03× (0.12s ease-out) + active character color accent line slides in from left. Press: squash 0.97× vertical (0.05s) then bounce to 1.0× (0.15s ease-out-elastic). Buttons fade in with 50ms stagger on pause enter. Keyboard/gamepad navigation with sliding selection indicator (0.15s ease-out). Files: `systems/ui.nim`.

**B-06a · Fade overlay infrastructure** `[critical]` · depends on: B-01
Add `TransitionState` enum to game: `none`, `fadeOut`, `hold`, `fadeIn`. Add `transitionAlpha`, `transitionColor`, `transitionTimer` fields to game state. Render a full-screen color overlay at `transitionAlpha` after the world pass but before UI. Provide `startTransition(color, fadeOutDur, holdDur, fadeInDur)` proc that drives the alpha through the three phases using tweens. Swap game state during the `hold` phase via a callback. Files: `game.nim`, `systems/render_backend.nim`.

**B-06b · Level-to-level fade transitions** `[high]` · depends on: B-06a
Replace hard-cut level changes with smooth fades. Same-act transitions: fade to active character's color (0.4s ease-in), swap level data during hold, fade into new level (0.4s ease-out). Menu-to-game and game-to-menu: fade to black (0.3s out, 0.5s in). If inter-level narration exists (H-01), hold on solid color with narration text centered before fading in. Files: `game.nim`.

**B-06c · Act transition title cards** `[high]` · depends on: B-06a
When crossing act boundaries, show a cinematic title card. Fade to black (0.6s). Display act title card on solid dark background: act number in small text, act title ("Awakening", "Belonging", etc.) in large warm text. Card fades in over 0.5s, holds 2.0s, fades out 0.5s. Then fade into first level of new act (0.6s). These are major narrative punctuation marks. Files: `game.nim`, `systems/ui.nim`.

**B-06d · Death flash overlay** `[medium]` · depends on: B-06a
On character death: quick white flash overlay (0.1s fade in, 0.1s hold, 0.1s fade out) — sharp and startling. No full-screen fade transition — death should feel immediate. After flash, respawn animation plays (C-07). Uses the fade overlay infrastructure but with a short one-shot flash instead of a full transition sequence. Files: `game.nim`.

**B-07 · Contextual HUD** `[high]` · depends on: B-01
The HUD should be nearly invisible most of the time. Information appears when relevant and dissolves when not. No persistent clutter.

**Active character indicator:** Thin vertical bar (3px wide, 40px tall) at the left screen edge in the active character's color. Slides in on level start (0.2s), stays persistent but unobtrusive. On character switch: old bar slides out, new bar slides in with new color (0.15s, ease-out). Gentle pulse (±15% alpha, 2s sine) to feel alive.

**Character switch notification:** On switch, a compact info strip slides in from the left edge (0.2s ease-out): character color swatch + character name + ability name in small text. Holds 2.0s, slides back out (0.3s ease-in). Semi-transparent dark background pill shape. Only the first switch per character per level shows the ability name; subsequent switches show name only (player already knows).

**Narration ribbon:** Semi-transparent dark bar (0.85 alpha) anchored to bottom of screen, 60px tall. Text in warm white (Pixie-rendered), centered. Typewriter reveal at 40 chars/sec with a soft blinking cursor. Bar slides up from below screen edge (0.3s ease-out) when narration triggers, holds until text completes + 2.0s or until player presses a key, slides back down (0.3s ease-in). Subtle inner glow in the speaking character's color along the top edge of the bar.

**Level indicator:** On level start, top-center: "Act N — Level M" in clean text, fades in (0.3s), holds 3.0s, fades out (0.5s). Act name shown on first level of each act only.

**Death counter:** Appears in bottom-right corner only after the first death in a level. Small text: skull icon + count. Fades in gently (0.3s). Stays for remainder of level. Low alpha (0.4) to avoid distraction.

Files: `systems/ui.nim`, `systems/render_backend.nim`.

**B-08a · Level select state and act-grouped layout** `[medium]`
Fresh approach: simple act-grouped grid instead of complex path map. Register `levelSelect` game state in `game.nim`. Render 5 horizontal rows, one per act. Each row: act title header on the left ("Act 1 — Awakening" in act color), then 6 level cells in a horizontal strip. Accessible from main menu via "Level Select" button (add to B-02 menu options). Back button returns to menu. Silky layout, clean spacing, dark background. Files: `game.nim`, `systems/ui.nim`.

**B-08b · Level cell rendering and save integration** `[medium]` · depends on: B-08a
Each level cell is a small square (48x48) showing the level number centered. Three visual states driven by save data: completed (filled with act color, small checkmark in corner), available (outlined in act color, bright), locked (dim gray silhouette, no number). Currently selected cell has a bright border pulse. Read completion state from save system. Files: `systems/ui.nim`, `systems/save.nim`.

**B-08c · Level select navigation and launch** `[medium]` · depends on: B-08b
Arrow key and gamepad navigation across the level grid. Left/right moves between levels within an act row. Up/down moves between act rows, preserving column position. Select/enter key launches the chosen level (transition via B-06a). Cannot select locked levels — show brief flash rejection on attempt. Escape returns to menu. Files: `systems/ui.nim`, `game.nim`.

**B-09a · Squash-stretch state fields and render integration** `[critical]` · depends on: B-01
Add `squashX`, `squashY`, `rotation` float fields to `Character` type. Default all to 1.0/1.0/0.0. In the render pass, apply squashX/squashY as scale transform and rotation as a slight skew, anchored to character center-bottom (feet stay on ground, top deforms). All deformations layer: landing squash overrides fall stretch. This ticket only adds the fields and render integration — no triggers yet. Files: `entities/character.nim`, `systems/render_backend.nim`.

**B-09b · Landing squash and jump stretch** `[critical]` · depends on: B-09a
Landing squash: on ground contact after falling, snap to 1.25× width, 0.75× height. Intensity proportional to fall velocity (minimum threshold so short falls don't trigger). Recovery via ease-out-elastic tween over 0.15s back to 1.0×. Jump stretch: on jump initiation, snap to 0.85× width, 1.2× height over 0.05s, return to 1.0× over 0.12s ease-out. Pip's double jump triggers a second smaller stretch (0.9×, 1.12×). Files: `systems/animation.nim`, `systems/physics.nim`.

**B-09c · Fall stretch and movement lean** `[high]` · depends on: B-09a
Fall stretch: when falling faster than 200 px/s, gradually stretch to 0.9× width, 1.15× height at terminal velocity. Proportional to fall speed. Movement lean: while moving horizontally, tilt 2-3° in movement direction (lerp over 0.08s). On direction reversal, briefly overshoot to -1° then settle (0.1s). Standing still: return to 0° over 0.12s. Cara wall slide: compress 0.9× width, 1.05× height, offset 1-2px into wall. Files: `systems/animation.nim`.

**B-10a · Win screen layout and character arrangement** `[high]` · depends on: B-01, B-06a
When the player completes the final level (L30), after H-04c's ending, transition to a dedicated `won` game state. Warm, deep background. All 6 characters arranged in a cozy group near center screen with overlapping warm glows. "Together" title reappears center-top with all 6 character color glows active. After 2s, fade in a clean stats summary below characters: levels completed, total deaths, total time. After 5s or any key press, "Thank you for playing" fades in. Another key press → return to main menu. Files: `game.nim`, `systems/ui.nim`, `systems/render_backend.nim`.

**B-10b · Win screen confetti particles** `[medium]` · depends on: B-10a
On win screen entry: confetti-style particle burst — 40-60 particles in all 6 character colors, burst upward from bottom with gravity, tumble and spin (rotate while falling), life 3-4s. After initial burst, gentle continuous sparkle particles (bright, colorful, slow upward drift, ~10 on screen). Files: `systems/particles.nim`.

```
B-01 ──┬── B-02 ──┬── B-03
       │          └── B-04
       ├── B-05a
       ├── B-05b ── B-05c
       ├── B-06a ──┬── B-06b
       │           ├── B-06c
       │           ├── B-06d
       │           └── B-10a ── B-10b
       ├── B-07
       └── B-09a ──┬── B-09b
                   └── B-09c

B-08a ── B-08b ── B-08c
```

---

### Area C — Visual Effects & Particle Juice

Goal: every interaction has visual feedback. The game should feel alive.

**C-01 · Character glow rendering** `[high]`
Each character renders a soft color glow behind them: draw a larger, transparent, blurred rectangle (Pixie blur or scaled-up rect with low alpha) in character color. Active character glow radius is 1.5× others. Glow intensity pulses gently (sine, 3s period). Use additive blend mode. Files: `systems/renderer.nim`, `systems/render_backend.nim`.

**C-02 · Enhanced parallax depth layers** `[high]`
Add 2 more parallax layers to each backdrop theme: mid-ground silhouettes (trees/columns/rocks at 0.4× scroll speed) and near-ground detail (grass tufts/debris at 0.8× scroll speed). Per-act color palette via Chroma `mix()` for smooth act transitions. Files: `systems/backdrop.nim`.

**C-03 · Jump burst particles** `[medium]`
On jump: emit 6-8 particles downward from character feet. Fan angle 120°, velocity 80-150 px/s, life 0.3s. Color matches character with slight white tint. Double-jump burst is larger (10 particles, wider spread). Files: `systems/particles.nim`.

**C-04 · Wall slide spark particles** `[medium]`
When Cara is wall-sliding: emit 2 spark particles per frame from contact edge. Tiny (2-3px), bright white/yellow, life 0.15s, downward drift. Files: `systems/particles.nim`, `systems/physics.nim` (detect wall-slide state).

**C-05 · Button activation shimmer** `[medium]`
When a pressure plate activates: emit 12 particles in a ring burst. Color matches button/door link color. Particles rise slowly with slight outward drift, life 0.5s. Files: `systems/particles.nim`, `game.nim`.

**C-06 · Exit beckoning particles** `[medium]`
Exit zones continuously emit slow-drifting particles: 1 particle every 0.3s, character-colored, float upward (30 px/s), gentle sine drift on X, life 2s, fade out over final 0.5s. When character is nearby (<100px), emission rate doubles. Files: `systems/particles.nim`.

**C-07 · Death dissolve and respawn reform** `[high]`
On death: character fragments into 15-20 particles that burst outward from center, each a small rect in character color, with gravity. Takes 0.4s. On respawn: particles converge from random positions toward spawn point, reform into character shape over 0.3s. Character is invulnerable during reform. Files: `systems/particles.nim`, `systems/renderer.nim`, `game.nim`.

**C-08a · Core screen shake system** `[high]`
Add `shakeCamera(intensity, duration)` proc to `systems/camera.nim`. Track active shakes as a small seq (max 4 concurrent). Each shake: damped sine wave oscillation (frequency ~30Hz) that decays over its duration. Sum all active shake offsets each frame. Apply as camera translation offset before render. Cap combined offset at ±12px to prevent nausea. Multiple shakes blend additively. Files: `systems/camera.nim`.

**C-08b · Landing and death shake triggers** `[high]` · depends on: C-08a
Wire shake triggers into gameplay events. Landing shake: ±2px, 0.1s duration, triggers on landing from fall exceeding 300 px/s. Bruno's landing shake is ±3px (he's heavy). Pairs with landing squash (B-09b). Death shake: ±6px, 0.25s duration — the most dramatic shake. Don't shake during respawn animation. Hazard contact: ±4px, 0.15s, paired with brief red-tinted screen flash (0.05s, 15% alpha red overlay). Button activation rumble: ±1px, 0.08s, tiny and subliminal. Files: `systems/camera.nim`, `game.nim`.

**C-09 · Character switch flourish** `[medium]`
On switching active character: brief white flash ring expanding outward from new active character (0.2s, fade out). Outgoing character dims slightly (0.8 brightness, 0.3s). Play `soundCharSwitch`. Files: `systems/renderer.nim`, `systems/particles.nim`.

**C-10 · Ambient lighting overlay** `[low]`
Render a full-screen gradient overlay after world, before UI. Per-act color palette: Act 1 warm gold, Act 2 soft blue, Act 3 muted purple, Act 4 deep indigo, Act 5 white/prismatic. Vignette effect (darken edges). Use multiply or soft-light blend. Files: `systems/renderer.nim`, `systems/render_backend.nim`.

**C-11 · Camera zoom reveal on level start** `[medium]`
At the start of certain levels (configurable per level, primarily Act 3+), the camera briefly zooms out to show the full puzzle layout (1.5s ease-out to ~40% zoom), holds for 1.0s, then smoothly zooms back to follow the characters (1.0s ease-in-out). During the zoom-out, characters are frozen (no input accepted). Gives players a planning moment before complex puzzles. Levels opt in via a `showOverview: true` flag in level data. Short levels and tutorials (Acts 1-2) skip this. Files: `systems/camera.nim`, `entities/level.nim`, `game.nim`.

**C-12 · Directional landing dust** `[medium]`
Landing dust particles emit biased by the character's horizontal movement direction, not just symmetrically downward. If moving right on landing, particles fan rightward (velocity bias up to +30° offset). If moving left, fan leftward. If landing with no horizontal velocity, symmetric downward fan (current behavior). Bias angle proportional to horizontal speed at landing. Makes landings feel dynamic and directional — a character running and landing kicks up dust behind them. Files: `systems/particles.nim`.

**C-13 · Scaled impact effects** `[medium]`
Dust and splash particle effects scale with fall distance. Track fall start Y position per character (set when character leaves ground). On landing, compute fall distance. Short falls (<80px): small puff (4 particles, low velocity, 0.2s life). Medium falls (80-200px): standard burst (8 particles, medium velocity, 0.3s life). Long falls (>200px): big impact cloud (12-16 particles, high velocity spread, 0.5s life, 1.5× particle size). Bruno's effects are 1.3× scale at all tiers (he's heavy). Pairs with screen shake (C-08b) and landing squash (B-09b) for maximum impact feel. Files: `systems/particles.nim`, `systems/physics.nim`.

**C-14 · Atmospheric shadow walls** `[low]`
Add `ShadowWall` level element: dark, semi-transparent rectangles rendered in the background layer (behind platforms, in front of deep parallax). No collision — purely visual. Create depth, framing, and atmosphere. Alpha 0.15-0.3 depending on designer-specified depth. Per-act tinting via Chroma: Act 1 warm brown shadows, Act 2 cool blue, Act 3 purple-gray, Act 4 deep indigo, Act 5 soft white-gray. Level designers place shadow walls to frame the playable space, create atmospheric alcoves, and add visual weight to backgrounds. Files: `entities/level.nim`, `systems/render_backend.nim`, `systems/levels.nim`.

**C-15 · Lens flare and warm light sources** `[low]`
Add `LightSource` level element: positioned point lights rendered as soft radial gradients (Pixie or additive-blend circles). Each has a color, radius, and intensity. Renders after platforms, before characters. Subtle animated flicker (±5% intensity, randomized sine, staggered per light). Optional lens flare: when a light source is near screen edge, render 2-3 small hexagonal bokeh shapes trailing toward screen center at 15-20% alpha. Creates warmth and inviting atmosphere without gameplay impact. 4-6 light sources per level maximum for performance. Files: `entities/level.nim`, `systems/render_backend.nim`, `systems/levels.nim`.

```
C-01 through C-07, C-09 through C-15: all independent, no cross-dependencies
C-08a ── C-08b
```

---

### Area D — Audio & Gameplay Polish

**D-01 · UI sound effects** `[medium]` · depends on: A-01
Add procedural sounds: menu hover (200Hz click, 15ms), menu select (400→600Hz sweep, 40ms), menu back (300→200Hz sweep, 40ms), transition swoosh (white noise with bandpass sweep, 200ms). Files: `systems/audio.nim`.

**D-02 · Per-act tonal palettes** `[medium]` · depends on: A-01
Each act's ambient music uses different base frequencies/intervals: Act 1 C major (warm), Act 2 F major (flowing), Act 3 D minor (tense), Act 4 A minor (melancholy), Act 5 C major → open fifth (resolution). Files: `systems/audio.nim`, `constants.nim`.

**D-03 · Control curve tuning** `[medium]`
Review acceleration (currently instant?), add acceleration ramp (0→max in 0.08s), deceleration friction (stop in 0.05s), and air control damping (60% of ground accel). Make movement feel responsive but not twitchy. Files: `systems/physics.nim`, `constants.nim`.

**D-04 · Moving platforms** `[medium]`
Platform type with waypoints and speed. Smooth sinusoidal motion between points. Visual: subtle directional arrows or track marks. Characters ride platforms (add platform velocity to character). Collision: treat as moving AABB. Files: `entities/level.nim`, `systems/physics.nim`, `systems/levels.nim`, `systems/renderer.nim`.

**D-05 · Checkpoint zones** `[high]`
Add `Checkpoint` level element: invisible rectangular zones placed within levels. When a character passes through a checkpoint, it becomes that character's active respawn point. On death, respawn at the nearest activated checkpoint instead of level start. Visual feedback on first activation: subtle pulse of warm light (character-colored, 0.3s fade, one-shot). Checkpoints are per-character — each character tracks their own last checkpoint independently (so characters in different parts of the level respawn correctly). Longer levels (Acts 3+) should have 1-3 checkpoints placed after major puzzle sections. Acts 1-2 levels are short enough to not need them. Less punishing, more encouraging — players experiment more when the penalty for failure is small. Files: `entities/level.nim`, `systems/physics.nim`, `game.nim`, `systems/levels.nim`.

**D-06 · Bounce pads** `[medium]`
Add `BouncePad` platform element: a special platform surface that launches characters upward on contact from above. Bounce velocity configurable per pad (default: -600 px/s, stronger than a normal jump). Visual: colored platform strip with animated upward chevrons (gentle bounce animation, 0.5s sine cycle on chevron Y offset). On bounce: character receives launch velocity overriding current Y velocity, squash-stretch triggers (wide squash 1.3× → tall stretch 0.8× width / 1.25× height), emit 6-8 particles in pad color fanning outward, play a springy bounce sound (procedural: quick pitch-up sweep 200→500Hz, 60ms). Characters cannot hold-cancel a bounce — full launch always applies. Fun, playful, and useful for reaching high platforms without character stacking. Files: `entities/level.nim`, `systems/physics.nim`, `systems/particles.nim`, `systems/render_backend.nim`, `systems/levels.nim`.

```
D-01 ── A-01
D-02 ── A-01
D-03 (no deps)
D-04 (no deps)
D-05 (no deps)
D-06 (no deps)
```

---

### Area E — Character-Character Collision

Goal: characters are solid to each other. Stacking enables new vertical puzzles.

**E-01 · Character-character AABB collision** `[critical]`
After the platform collision pass in `systems/physics.nim`, add a character-character collision pass. For each pair of characters, check AABB overlap using bumpy. Resolve by pushing along the smallest penetration axis (prefer vertical resolution so characters land on top of each other rather than sliding sideways). Characters are solid rectangles — they cannot walk through one another. Files: `systems/physics.nim`.

**E-02 · Stacking and riding** `[critical]` · depends on: E-01
A character standing on top of another character is grounded (can jump again). When a character moves horizontally, add their velocity to any character riding on top. Detect "riding" via a thin downward raycast or overlap check each frame. Bruno (50x50) is the natural base. Pip (30x30) rides on top. Support multi-level stacks (3+ characters). Files: `systems/physics.nim`, `entities/character.nim`.

**E-03 · Stacking puzzle levels** `[medium]` · depends on: E-02
Add 2-3 levels in Acts 3-4 that require character stacking. At least one level needs Bruno as a stepping stone to reach a high platform. At least one requires a 3-character stack. Level design should teach the mechanic gradually. Files: `systems/levels.nim`.

```
E-01 ── E-02 ── E-03
```

---

### Area F — Emotional Expression & Cuteness

Goal: characters feel alive and adorable. Personality through animation.

**F-01 · Character faces** `[high]`
Add tiny dot eyes and subtle mouth to character rectangles. Eyes: 2 small filled circles (2-3px radius) positioned in the upper third of the rectangle. Mouth: thin arc or horizontal line in the lower third. Rendered via Pixie or directly in the render pass. Proportional to character size — Bruno's eyes are slightly larger, Pip's are tiny. Files: `systems/render_backend.nim`.

**F-02 · Idle personality animations** `[high]`
When a character is idle for >2s, play a personality-specific fidget animation. Pip: bounces in place (small hop). Luca: sways dreamily side-to-side. Bruno: shifts weight (subtle lean left/right). Cara: looks left then right (eyes shift). Felix: slow blink (eyes close briefly). Ivy: gentle breathing (height oscillation ±1px). Each loops on a staggered timer. Files: `systems/animation.nim`, `systems/render_backend.nim`.

**F-03 · Proximity awareness reactions** `[medium]` · depends on: F-01
Characters within 80px of another character react: lean 1-2px toward the nearest character, eyes look toward them, color brightens slightly via Chroma (+5% lightness). When multiple characters are nearby, face the closest. Revert smoothly over 0.3s when characters separate. Files: `systems/animation.nim`, `systems/render_backend.nim`.

**F-04a · Level complete slow-motion beat** `[high]`
When all characters reach their exits, trigger a celebratory state before the level transition. Game time slows to 50% for 0.4s (brief slow-motion feel), then returns to normal speed for the celebration. Add a `levelComplete` celebration timer to game state that counts through the celebration phases before handing off to the level transition (B-06b). Total celebration duration: ~1.0s from trigger. Files: `game.nim`.

**F-04b · Character happy bounce on level complete** `[high]` · depends on: F-04a
During the level complete celebration: each character does a vertical hop (40% of their height) with squash-stretch (B-09b): anticipation squash (0.05s), launch stretch, landing squash, settle. 100ms stagger between characters (left-to-right screen order). If faces are available (F-01), eyes become happy upward arcs and mouths curve into smiles. After the last bounce, hand off to level transition. Files: `systems/animation.nim`, `game.nim`.

**F-04c · Level complete confetti particles** `[medium]` · depends on: F-04a
During the level complete celebration: each character emits 8-10 confetti particles at their bounce apex. Particles burst upward in a fan, character-colored with white tint, tiny rectangles that tumble (rotate while falling), life 0.8s, gravity-affected. Combined across all characters this creates a multi-colored celebration burst. Confetti particles continue rendering during the fade-out transition for visual continuity. Files: `systems/particles.nim`.

```
F-01 ── F-03

F-02 (no deps)
F-04a ──┬── F-04b
        └── F-04c
```

---

### Area G — Limbic Resonance

Goal: proximity = warmth, separation = loneliness. Players feel the friendship through sight and sound.

**G-01 · Proximity glow blending** `[high]` · depends on: C-01
When two characters are within 120px, their glow auras overlap and blend to create warm combined light. Use additive color blending via Chroma `mix()`. Closer proximity = brighter, warmer overlap region. Fully separated characters have dim, thin glows (loneliness). All 6 together = rich, warm, overlapping light that fills the space. Files: `systems/render_backend.nim`.

**G-02 · Harmonic proximity audio** `[high]` · depends on: A-01
Each character maps to a note in a chord (e.g., Pip=C5, Luca=E4, Bruno=G3, Cara=B4, Felix=D4, Ivy=A4). When a character is alone on screen, their note plays thin and sparse (low amplitude, simple sine). As characters approach each other (<200px), harmonic layers blend in: 2 together = interval, 3 = triad, 6 = full warm chord. Amplitude scales inversely with distance. Use existing procedural synthesis with per-character oscillators. Files: `systems/audio.nim`, `constants.nim`.

**G-03 · Emotional arc audio progression** `[medium]` · depends on: G-02
Music evolves across acts to mirror the friendship arc. Act 1: isolated single notes, long silences (loneliness). Act 2: tentative intervals, two notes finding each other (curiosity). Act 3: triads, rhythmic confidence (friendship). Act 4: suspended/unresolved chords, notes pulling apart (separation anxiety). Act 5: full warm resolution, all notes together (coming home). Files: `systems/audio.nim`, `constants.nim`.

```
G-01 ── C-01
G-02 ── A-01
G-02 ── G-03
```

---

### Area H — Friendship Narrative & Difficulty

Goal: narration about finding your people. Difficulty that makes Act 5 earn its emotional payoff.

**H-01 · Narration system expansion** `[high]`
Expand narration beyond per-level text. Support: inter-level story beats (brief text shown between levels), character thought triggers (contextual text based on proximity/idle), first-meeting flags (track which characters have been introduced). Narration themes: isolation → curiosity → friendship → trust → unity. Files: `systems/ui.nim`, `entities/level.nim`.

**H-02 · First-meeting moments** `[high]` · depends on: H-01, B-06
When a new character appears for the first time (Luca in L2, Bruno in L4, Cara in L7, Felix in L13, Ivy in L14): brief gameplay pause, spotlight glow-in on the new character, introduction narration capturing their personality, then resume. These are the emotional anchors of the story. Each meeting should feel meaningful. Files: `systems/ui.nim`, `game.nim`, `systems/levels.nim`.

**H-03 · Character thought bubbles** `[medium]` · depends on: H-01
When two characters are idle and within 80px for >3s, show a small thought text above one of them. Context-sensitive to the pair: Pip near Bruno → "He's so big... I feel safe." Bruno near Pip → "Must be gentle. She's so small." 10-15 unique thoughts per character pair. Thoughts fade in/out gently. Files: `systems/ui.nim`, `entities/character.nim`.

**H-04 · Act 5 homecoming narrative** `[high]` · depends on: H-01
Act 5 narration theme: "coming home." Final level (L30): single shared exit for all 6 characters — they must arrive together. Narration builds to emotional climax about belonging, being seen, and finding your people. Post-completion: special ending screen with all characters together in warm overlapping glow, resolved music, fade to white. Make the player cry happy tears. Files: `systems/levels.nim`, `systems/ui.nim`, `game.nim`.

**H-05 · Star challenges per level** `[medium]`
Each level has 3 optional star challenges: time target (complete under X seconds — tuned per level), no deaths (complete without any character dying), secret (hidden collectible or hard-to-reach area per level). Stars tracked in save file and displayed on level select screen (B-08). Adds replayability and rewards mastery. Files: `systems/levels.nim`, `entities/level.nim`, `systems/save.nim`.

**H-06 · Acts 3-5 difficulty design** `[high]` · depends on: E-02, D-04
Acts 3-4 require real thought: tighter timing windows, precise jumps, puzzles requiring characters used in specific sequence, stacking mechanics. Act 5 is genuinely hard but fair — complex multi-character cooperation where every character's ability matters. Design notes per act: Act 3 teaches stacking and moving platforms under pressure. Act 4 separates characters across the level — trust the team. Act 5 demands mastery of every mechanic simultaneously. Files: `systems/levels.nim`.

**H-07 · Trigger-based narration zones** `[high]` · depends on: H-01
Add `NarrationTrigger` level element: invisible rectangular zones placed throughout levels that fire narration when a character enters. Each trigger has: a narration text string, an optional `characterFilter` (only fires for specific characters — e.g., only Pip triggers this line), a `once` flag (default true — fires only the first time per level attempt, prevents re-triggering on backtrack), and a `requireAll` flag (fires only when all active characters are in the zone — for group moments). This replaces the current level-start-only narration model with discovery-based mid-level story beats. Players walking through different parts of a level encounter narration organically: a trigger at a scenic vista, one at a dangerous ledge ("Don't look down..."), one where two paths reunite ("You found each other."), one at a puzzle solution. Narration fires through the existing narration ribbon (B-07). Multiple triggers per level supported. Trigger placement becomes a key tool for level designers to pace emotional beats within gameplay, not just between levels. Files: `entities/level.nim`, `systems/ui.nim`, `game.nim`, `systems/levels.nim`.

```
H-01 ──┬── H-02
       ├── H-03
       ├── H-04
       └── H-07

H-02 ── B-06
H-05 (no deps)
H-06 ── E-02, D-04
```

---

### Area I — Settings & Resolution

Goal: professional settings experience. Real game feel.

**I-01 · Settings screen** `[high]`
New game state `settings`, accessible from both main menu and pause menu. Clean layout: title "Settings" at top, options listed vertically with labels left-aligned and controls right-aligned. Window size presets: 800x500, 1120x700, 1440x900, 1920x1200. Fullscreen toggle. VSync toggle. Each option: keyboard/gamepad navigable, hover highlight, left/right to change value. Back button returns to previous screen. Files: `systems/ui.nim`, `game.nim`.

**I-02 · Settings persistence and application** `[medium]` · depends on: I-01
Persist resolution, fullscreen, and vsync to the JSON save file. On startup: read preferences and apply. Window resize via Windy API for presets. Fullscreen toggle via existing Windy pseudo-fullscreen. VSync toggle via OpenGL swap interval. If saved resolution is unavailable, fall back to 1120x700. Files: `systems/save.nim`, `together.nim`.

```
I-01 ── I-02
```

---

### Area J — Character Combo Interactions

Goal: specific character pairings unlock special interactions, rewarding cooperation and discovery. Each combo is a unique physics event that emerges from the characters' existing abilities when used together.

**J-01 · Combo interaction system** `[high]` · depends on: E-02
Add a combo interaction framework. When the active character is stacked on or adjacent to a specific partner character and presses jump, check for a registered combo pair. Each combo is a hardcoded character-pair check with custom physics response. The system runs after the normal jump check: if a combo condition is met, override the normal jump with the combo move. Only one combo can be active at a time. 0.5s cooldown between combo triggers to prevent spam. Combo availability indicated by a subtle sparkle between the two characters when they're in valid combo position (2 particles per second, mixed colors of both characters). Files: `systems/physics.nim`, `entities/character.nim`, `game.nim`.

**J-02 · Pip-Bruno super bounce** `[high]` · depends on: J-01
When Pip stands on top of Bruno and jumps, she launches with 1.5× normal jump velocity (super bounce off Bruno's mass). Bruno does a heavy squash animation (0.15s, 1.3× width, 0.7× height) as the launchpad — he absorbs the impact. Emit 10 particles in pink+brown mix from the contact point, fanning upward. Play a combined spring+thud sound (procedural: low thud 100Hz 30ms layered with pitch-up sweep 300→700Hz 50ms). Pip can still double-jump after the super bounce for extreme height. This is the signature combo — designed into multiple Act 3-5 puzzles as a core vertical reach mechanic. Files: `systems/physics.nim`, `systems/particles.nim`, `systems/animation.nim`.

**J-03 · Cara-Luca wall-float relay** `[medium]` · depends on: J-01
When Cara is wall-sliding and Luca is directly below her (within 60px horizontally, any vertical distance below), Luca's float ability extends upward to slow Cara's wall-slide descent to 50% speed. Visual: Luca glows brighter while the link is active, a faint teal updraft line connects them (2px wide, Luca's color, 40% alpha, gentle wave animation). Both characters' glows pulse in sync while connected. This lets Cara reach higher walls by sliding down more slowly while Luca floats below as an anchor — a vertical relay where one character's ability augments another's. Files: `systems/physics.nim`, `systems/render_backend.nim`.

**J-04 · Felix-Ivy graceful landing** `[medium]` · depends on: J-01
When Felix and Ivy land simultaneously (within 0.15s of each other, both transitioning from airborne to grounded in the same frame window), both get a brief invulnerability window (0.5s) and a satisfying harmonic chime plays (Felix's note + Ivy's note as a perfect fifth interval via procedural synthesis). Visual: golden ring expands from the midpoint between them (0.3s, fade out), both characters' glows intensify to 2× for the invulnerability duration. Rewards keeping the patient one and the graceful one together — they're natural partners. Files: `systems/physics.nim`, `systems/audio.nim`, `systems/particles.nim`.

```
J-01 ──┬── J-02
       ├── J-03
       └── J-04
```

---

### Suggested Work Order

**Phase 1 — Foundation (parallel tracks):**
- Track 1: A-01, A-02, A-03 → A-04 (SDL2 removal)
- Track 2: B-01 (tween infrastructure)
- Track 3: E-01, E-02 (character-character collision — foundational mechanic)

**Phase 2 — Core Systems (after Phase 1):**
- B-09 (squash-stretch dynamics — single highest-impact juice system)
- B-02, B-06 (menu animations, level transitions — highest visual impact)
- B-05 (pause menu overhaul — most-seen UI)
- C-01 (character glow rendering — needed for G-01)
- C-08 (screen shake system — broadly used by later tickets)
- D-05 (checkpoint zones — less punishing death, foundational for harder acts)
- F-01 (character faces — small but transformative)

**Phase 3 — Emotional Layer (after Phase 2):**
- G-01 (proximity glow blending)
- G-02, G-03 (harmonic proximity audio, emotional arc)
- F-02, F-03, F-04 (idle animations, proximity awareness, level complete celebration)
- H-01, H-02 (narration expansion, first-meeting moments)
- H-07 (trigger-based narration zones — mid-level story beats, after H-01)
- J-01, J-02 (combo interaction system, Pip-Bruno super bounce — after E-02)

**Phase 4 — Visual Juice (parallel with Phase 3):**
- C-03, C-04, C-05, C-06 (particle types — all independent)
- C-07, C-09 (death dissolve, switch flourish)
- C-12, C-13 (directional landing dust, scaled impact effects)
- B-03, B-04 (character card personality, menu button polish — after B-02)
- J-03, J-04 (Cara-Luca relay, Felix-Ivy graceful landing — after J-01)

**Phase 5 — Settings & Campaign:**
- I-01, I-02 (settings screen, persistence)
- B-07, B-08 (contextual HUD, level select)
- C-11 (camera zoom reveal — pairs with level design)
- H-05 (star challenges)
- D-01, D-02 (UI sounds, tonal palettes)

**Phase 6 — Campaign Completion & Victory:**
- H-03, H-04 (thought bubbles, Act 5 homecoming)
- B-10 (win celebration screen — follows H-04 narrative)
- H-06, E-03 (difficulty design, stacking levels)
- D-03, D-04, D-06 (control curves, moving platforms, bounce pads)
- C-02, C-10, C-14, C-15 (parallax depth, ambient lighting, shadow walls, lens flare)

---

## Game Mechanics

### Physics
- Gravity: 980 px/s^2
- Jump velocity: -450 px/s
- AABB collision for all entities
- Time scale: 0.83 (contemplative feel)

### Character-Character Collision
Characters are solid AABB rectangles that collide with each other like platforms — they cannot walk through one another. After the platform collision pass in `physics.nim`, a character-character collision pass checks each pair for AABB overlap and resolves by pushing along the smallest penetration axis. A character standing on top of another is grounded (can jump). A moving character carries any riders on top. This enables stacking: Bruno (50x50) becomes a stepping stone, Pip (30x30) rides on top. Multi-character stacks unlock vertical reach for harder puzzles in Acts 3-5.

### Per-Character Physics
- **Pip** — double jump allowed once mid-air
- **Luca** — reduced fall speed (glide) when holding jump
- **Bruno** — heavier mass; activates weight-sensitive pressure plates
- **Cara** — wall jump: jump off vertical surfaces
- **Felix** — extended coyote time (longer grace window after walking off edge)
- **Ivy** — graceful fall: reduced terminal velocity / fall speed

### Level Elements
- **Platforms** — static collision surfaces
- **Buttons (pressure plates)** — activated by standing on them; some require Bruno's weight
- **Doors** — open/close based on button state
- **Exits** — per-character zones; all characters must reach their exit to complete a level
- **Hazards (spikes)** — kill on contact; respawn at nearest activated checkpoint (or level start if none)
- **Moving platforms** — introduced in Act 3
- **Bounce pads** — platform surface that launches characters upward on contact; configurable launch velocity
- **Checkpoint zones** — invisible mid-level respawn points; activated when a character passes through; per-character tracking
- **Trigger zones** — invisible areas that fire narration or scripted events when a character enters; supports character filters and once-only flags
- **Shadow walls** — dark visual-only background rectangles for depth and atmosphere; no collision
- **Light sources** — positioned point lights rendered as soft radial gradients; optional lens flare bokeh
- **Star challenges** — 3 optional stars per level: time target (complete under X seconds), no deaths (no character dies), secret (hidden collectible or hard-to-reach area)

---

## Level Structure (5 Acts, 30 Levels)

| Act | Levels | Title | Focus |
|-----|--------|-------|-------|
| 1 | 1-6 | Awakening | Introduce Pip alone, then Luca, then Bruno. Tutorial pace. First-meeting moments for each new character. |
| 2 | 7-12 | Belonging | Add Cara. Multi-character cooperation with buttons and doors. Friendship forming. Gentle teamwork. |
| 3 | 13-18 | Challenge | Add Felix and Ivy. Tighter timing, precise jumps, stacking puzzles requiring all available characters. Real challenge begins. |
| 4 | 19-24 | Separation | Split paths requiring trust. Characters separated. Puzzles require all 6 in sequence. Difficulty ramps hard. |
| 5 | 25-30 | Transcendence | All 6 characters. Genuinely hard but fair. Complex multi-character sequences. Final level: one shared exit. Coming home. |

---

## Quality Gates

| Command | What it runs |
|---------|-------------|
| `make test` | `tests/test_*.nim` — unit tests for physics, collision, level validation, character abilities |
| `make integration-test` | `tests/integration_*.nim` — currently a placeholder that passes |

---

## Design Principles

- **Treeform ecosystem first** — use Windy, Boxy, Silky, Pixie, Chroma, vmath, bumpy. No SDL2.
- **Beautiful and emotional** — every visual and audio detail should serve the mood
- **Juice everywhere** — animations, particles, transitions, feedback on every interaction
- **Friendship is the mechanic** — proximity = warmth, separation = loneliness. Cooperation isn't just puzzle design, it's the emotional core
- **Cuteness through minimalism** — tiny dot eyes, subtle mouths, personality fidgets. Rectangles that feel alive without being over-designed
- **Limbic resonance** — overlapping glows, harmonic layers, warmth that players feel before they understand why
- **Earn the tears** — Act 5's emotional payoff requires real difficulty in Acts 3-4. Hard but fair. The reunion means more when it was hard to get there
- **Small mergeable tickets** — each change should be independently testable and shippable
- **Performance matters** — 60fps minimum, batched rendering, no allocations in hot loops
- **Accessibility** — colorblind support, keyboard-first UI, clear visual language

---

## v1.0 Final Polish Sprint — NEW WORK

The following items are NOT yet implemented and need tickets generated:

### Gameplay Juice (not yet done)
- Landing dust puff particles for ALL characters (currently only some have them)
- Jump launch particle burst at feet on takeoff
- Wall-slide sparks for Cara
- Double-jump ring/flash effect for Pip
- Float shimmer trail behind Luca while gliding
- Heavy landing camera shake for Bruno (offset + exponential decay)
- Exit door glow pulse that intensifies as character approaches
- Button/pressure plate visual depress + color feedback
- Moving platform subtle rumble particles
- Death/respawn: character dissolves into particles, reforms at spawn
- Level complete: synchronized character bounce celebration
- Camera: brief overview pan showing full level on start, then smooth zoom to characters → **now ticket C-11**

### Narrative Moments (not yet done)
- Act 1 opening crawl text before level 1 starts
- First-meeting unique dialogue for every new character introduction (Pip+Luca, Pip+Bruno, etc.)
- Act transition screens with act name, color fade, and emotional text
- Character idle thought bubbles (character-specific musings after 5s idle)
- End-game epilogue: text sequence after beating level 30, before credits
- Narration callback moments: later levels reference earlier narration lines

### Audio Polish (not yet done)
- Unique jump sound per character (pitch/timbre based on size/personality)
- Landing sound intensity scaled by fall distance
- Menu hover sound as musical note (different per button)
- Level complete short fanfare that incorporates current act's tonal palette
- Act transition musical stinger
- Footstep sounds varying by character weight/size
- Button/switch activation click sound
- Exit door activation chime
- Death sound: gentle, not punishing (soft dissolve tone)

### Level Content (not yet done)
- Secret collectible areas hidden in 5 existing levels
- Bonus level 36: all 6 characters, every mechanic, victory lap celebration level
- Environmental storytelling: background visual details that change per act (clouds, stars, weather)
- Difficulty review: ensure levels 1-6 are gentle tutorial, 7-12 teach cooperation, 13+ ramp
