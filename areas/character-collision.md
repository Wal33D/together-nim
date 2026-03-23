# Area E — Character-Character Collision

**Goal:** Characters are solid to each other. Stacking enables new vertical puzzles.

**Priority:** Critical — E-01 and E-02 are confirmed complete. E-03 (stacking puzzle levels) exists as bonus levels but needs integration into the main campaign.

---

## Current State

**Physics:** `src/systems/physics.nim` (345 lines) handles gravity, AABB collision with platforms, moving platform riding, hazard/exit detection, and per-character ability physics. The `updatePhysics()` proc includes a character-character collision pass after platform collision. Characters are solid to each other. `ridingCharacterId` field tracks stacking relationships.

**Character type:** `src/entities/character.nim` (268 lines) defines the `Character` ref object with position (x, y), velocity (vx, vy), dimensions (width, height), grounded state, ability enum, `ridingCharacterId: int` for stacking.

**Character dimensions (from code):**
| Character | Width | Height | Notes |
|-----------|-------|--------|-------|
| Pip | 24 | 24 | Smallest — natural rider |
| Luca | 28 | 28 | Medium |
| Bruno | 40 | 40 | Largest — natural base for stacking |
| Cara | 20 | 20 | Narrowest — wall jump specialist |
| Felix | 20 | 50 | Tall and thin |
| Ivy | 28 | 28 | Medium |

**Levels:** `src/systems/levels.nim` (1,310 lines) defines 35 levels. Levels 31-35 are dedicated stacking puzzle levels:
- L31 "Shoulders" — Bruno + Pip, high ledge requires stacking
- L32 "Towers" — Pip + Luca + Bruno, triple stack to reach top platform
- L33 "Shoulders" — Bruno + Pip, simpler variant
- L34 "Carried" — Moving platform + stacking, 3 characters
- L35 "Summit" — Complex stacking with hazards, 3 characters

These exist as bonus levels beyond the 30-level main campaign. The main campaign (levels 1-30) does not yet require stacking as a mandatory mechanic.

---

## Tickets

### E-01 · Character-character AABB collision `[critical]` — COMPLETE

Character-character collision pass implemented in `src/systems/physics.nim` after the platform collision pass. Characters are solid AABB rectangles — they cannot walk through one another. Collision resolution pushes along the smallest penetration axis. Vertical resolution preferred when penetration depths are close, so characters land on top of each other rather than sliding sideways.

**Files:** `src/systems/physics.nim`

---

### E-02 · Stacking and riding `[critical]` — COMPLETE

**Depended on:** E-01

`ridingCharacterId: int` field on `Character` (default -1). Riding detection: character grounded on top of another character. Carry riders: moving character adds displacement to any rider on top. Characters standing on others are grounded (can jump). Multi-level stacks supported.

**Files:** `src/systems/physics.nim`, `src/entities/character.nim`

---

### E-03 · Stacking puzzle levels `[medium]` — PARTIALLY COMPLETE

**Depends on:** E-02

**What exists:** 5 stacking levels (levels 31-35) exist with full definitions:
- L31/L33 "Shoulders" — simple 2-character stack (Bruno base, Pip on top to reach high ledge)
- L32 "Towers" — 3-character stack (Bruno + Luca + Pip, triple stack to top platform)
- L34 "Carried" — moving platform + stacking over spike chasm
- L35 "Summit" — complex stacking with hazards and walls

**What remains:**
- These levels are placed as levels 31-35 (beyond the 30-level finale). Per the spec, stacking puzzles should appear in Acts 3-4 (levels 13-24) where the mechanic is naturally introduced.
- Integration decision: either (a) renumber/move these levels into the Act 3-4 range, or (b) keep them as bonus post-game levels and ensure the main campaign (levels 16-24) also incorporates stacking.
- The main campaign levels 16-24 should include at least some stacking requirements as part of the difficulty ramp (H-06).
- Narration for stacking levels exists: "Bruno held steady. He knew they needed him exactly where he was." and "Pip had never been this high. She could see everything from up here."

**Files:** `src/systems/levels.nim`

**Testing:** Play each stacking level. Verify: cannot complete without stacking, all characters reach exits, narration displays correctly.

---

## Dependency Graph

```
E-01 (AABB collision) ✓ ── E-02 (Stacking/riding) ✓ ── E-03 (Stacking levels) ~
```

**Remaining work:** E-03 (integrate stacking levels into campaign or verify bonus placement).

## Cross-Area Dependencies

- **H-06** (Acts 3-5 difficulty design) depends on E-02 — stacking is a core mechanic for hard puzzles. H-06 levels may already incorporate stacking (levels 16-30 all exist).
- **E-03** (stacking levels) should be consistent with the act structure. Decision needed on whether levels 31-35 are bonus content or should replace/augment main campaign levels.
- **F-03** (proximity awareness, complete) reacts to character distance — stacking characters are close enough to trigger proximity effects.

## Technical Notes

- The physics system uses a time scale of 0.83 (`TIME_SCALE` in constants.nim). Character-character collision resolution respects scaled delta time.
- Character dimensions in the code differ from the spec table. Use code values (Pip 24x24, Bruno 40x40) as authoritative.
- The `ridingCharacterId` field enables particle and audio systems to detect stacking for visual/audio feedback.
- Wall jump (Cara) + character collision: Cara can wall-jump off another character's side. This falls out naturally from horizontal collision resolution.
- Moving platform riding already exists. Stacking "carry" logic uses the same pattern: apply base character's displacement to rider.
- Max theoretical stack height: Bruno(40) + Felix(50) + Luca(28) + Ivy(28) + Pip(24) + Cara(20) = 190px.
