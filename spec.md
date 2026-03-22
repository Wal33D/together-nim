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
The menu and UI are functional but ugly and static. They need:
- **Smooth animations** — fade-ins, slide transitions, eased motion on every state change
- **Character spotlight** — the 6 character cards should feel alive (subtle breathing, color pulse, hover glow)
- **Begin Journey button** — needs visual weight, press feedback, glow effect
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
- **Tighter controls** — review acceleration/deceleration curves
- **Better feedback** — screen shake on death, flash on hazard contact, subtle rumble feel
- **Death/respawn** — satisfying animation (dissolve out, reform at spawn), not just teleport
- **Character switching** — visual/audio flourish when switching active character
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

## Game Mechanics

### Physics
- Gravity: 980 px/s^2
- Jump velocity: -450 px/s
- AABB collision for all entities
- Time scale: 0.83 (contemplative feel)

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
- **Hazards (spikes)** — kill on contact; respawn character at level start
- **Moving platforms** — introduced in Act 3

---

## Level Structure (5 Acts, 30 Levels)

| Act | Levels | Title | Focus |
|-----|--------|-------|-------|
| 1 | 1-6 | Awakening | Introduce Pip alone, then Luca, then Bruno. Simple platforming. |
| 2 | 7-12 | Belonging | Add Cara. Multi-character cooperation with buttons and doors. |
| 3 | 13-18 | Challenge | Add Felix and Ivy. Hazards, moving platforms, harder puzzles. |
| 4 | 19-24 | Separation | Split paths requiring trust. Characters separated across the level. |
| 5 | 25-30 | Transcendence | All 6 characters. Complex cooperation. Final level: one exit for all. |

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
- **Small mergeable tickets** — each change should be independently testable and shippable
- **Performance matters** — 60fps minimum, batched rendering, no allocations in hot loops
- **Accessibility** — colorblind support, keyboard-first UI, clear visual language
