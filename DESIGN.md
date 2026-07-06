# WORLD CUP RUN — Design Document (v1 Vertical Slice)

Build-ready spec for a Three.js endless runner. Desktop-first, 60 FPS target, low-poly
procedural art, no external assets. All units: **meters (m), seconds (s), m/s** unless
stated otherwise. All tunables in this document are consolidated in §13 and should be
implemented as a single `CONFIG` object.

**Coordinate convention (locked for this spec):** the player runs toward **−Z**. The
player's Z position is fixed at `z = 0` and the world scrolls toward **+Z** (floating
origin — avoids float precision drift on long runs). "Ahead" = −Z. Lanes are offsets on
X. Y is up. Camera sits at +Z behind the player.

---

## 1. Vision & Fun Hypothesis

World Cup Run is a soccer-flavored Subway Surfers built entirely from Three.js
primitives: you're a national-team footballer dribbling a ball down an endless pitch (or
city street), weaving through defenders, cones, pedestrians, and traffic at
ever-increasing speed. The twist that carries the game is the **ball**: a mistake
doesn't kill you — it knocks the ball loose and gives you ~2.5 tense seconds to chase it
down before a defender pounces. **Fun hypothesis:** the loose-ball recovery converts the
genre's binary "dodge or die" into a two-beat drama (mistake → clutch save) that players
will chase, and the Nutmeg-streak multiplier makes *stylish* dodging (sliding through a
defender's legs) score better than safe dodging, giving skilled players a risk dial.

---

## 2. Core Gameplay Loop (second-by-second)

1. **t = 0.0** — Fade in from team select. Player spawns in the center lane at 10 m/s,
   ball glued to feet, HUD live. First 250 m spawns only single-lane cones and standing
   defenders (Tier 0, §8) — a de facto tutorial with no text.
2. **Every ~1.5–2.5 s** — an obstacle row scrolls into reaction range (~35 m visible
   past fog edge). Player reads silhouette → chooses: lane change (←/→), jump (↑/Space),
   or slide (↓). Slide through a "Wall" defender's legs = **NUTMEG** popup, streak +2.
3. **Continuously** — score ticks up 1 point per meter. Collectible lines (mini balls)
   appear in safe lanes ~60% of chunks; each grab = 10 × multiplier points and a rising
   "pop" cue.
4. **Every 8 / 20 / 36 / 56 clean clears** — multiplier badge upgrades ×2/×3/×4/×5 with
   a flash and stinger.
5. **Every 400–600 m** — a Golden Boot pickup appears on a pedestal in a safe lane.
   Grabbing it: 6 s of +35% speed, invincibility, obstacles fling aside, FOV kicks out,
   gold trail.
6. **On a mistake** — ball knocks loose into a flagged lane 6 m ahead; player stumbles
   (brief speed dip), a 2.5 s radial timer appears; player steers into the ball's lane
   to re-collect. Success: 1.2 s of grace i-frames, streak/multiplier reset to ×1, run
   continues. Failure (timer expires or second hit): a defender slide-tackles in from
   off-screen, pounce animation (0.8 s), **game over**.
7. **Game over screen** — final score, distance, collectibles, best-multiplier, personal
   best (localStorage). `R`/Space restarts instantly into the same team/environment; `T`
   returns to team select.
8. Speed ramps +0.6 m/s per 100 m toward a 26 m/s cap; spawn density scales with it
   (§8). A typical decent run: 1,500–2,500 m, 2–4 minutes.

---

## 3. Controls & Player States

### 3.1 Input map

| Action | Desktop (primary) | Touch (secondary) |
|---|---|---|
| Lane left / right | ← / → (also A / D) | Swipe left / right (≥ 40 px, ≤ 300 ms) |
| Jump | ↑ or Space (also W) | Swipe up |
| Slide | ↓ (also S) | Swipe down |
| Pause | Esc or P | Two-finger tap |
| Restart (game over) | R or Space | Tap button |

Input handling rules:

- **Input buffer: 0.15 s.** Any action pressed while illegal (mid-lane-change into a
  wall of the course edge, mid-slide, etc.) is stored and fired the first frame it
  becomes legal. Buffer holds **one** action (latest wins).
- Lane inputs **queue up to 2** (a fast ←← from right lane chains two changes).
- Keys are read via `keydown` with repeat suppressed; touch via pointer events with the
  thresholds above.

### 3.2 State machine

States: `RUNNING`, `JUMPING`, `SLIDING`, `STUMBLE` (ball loose), `POUNCED` (dead).
`GOLDEN` (Golden Boot) is an **overlay flag**, not a state — it composes with
RUNNING/JUMPING/SLIDING.

| State | Duration | Enter from | Allowed inputs | Notes |
|---|---|---|---|---|
| RUNNING | ∞ | any | all | Ball glued 0.45 m ahead of feet, alternating small left/right foot taps every 0.35 s (dribble anim). |
| JUMPING | 0.55 s air time | RUNNING, SLIDING | lane change (full speed), fast-fall | Apex 1.35 m. Down input mid-air = fast-fall (gravity ×2.5) landing directly into SLIDING. Ball is "flicked up" and tracks the player's feet (cosmetic — ball hitbox ignored while airborne). No double jump. |
| SLIDING | 0.70 s | RUNNING, JUMPING (fast-fall) | lane change; jump-cancel after 0.25 s | Hurtbox height 1.8 m → 0.8 m. Ball rolls alongside. Re-trigger allowed immediately after end (no cooldown). |
| STUMBLE | ≤ 2.5 s window | RUNNING/JUMPING/SLIDING on hit | lane change only for first 0.5 s, then jump/slide re-enabled | See §5. Speed ×0.8 for first 0.4 s, then back to 100%. |
| POUNCED | 0.8 s anim → game-over UI | STUMBLE fail | none | Defender flies in from camera-left, both tumble, ball rolls away. |

Cooldowns: none on lane change (only the queue cap), none on slide, jump limited by
being grounded. This game is meant to feel instant; difficulty comes from the course,
not sluggish controls.

---

## 4. Three-Lane System & Movement Arcs

- **Lane X positions: −2.2, 0, +2.2** (lane width 2.2 m). Course total width 6.6 m plus
  0.9 m visual shoulder each side (touchline / curb).
- **Lane change: 0.18 s**, easeOutQuad on X. Cancellable: an opposite input mid-change
  retargets from the current X (no snap-back). A second same-direction input queues the
  next lane. Player mesh banks (Z-rotation) ±12° during the change, returning over 0.1 s.
- **Jump:** fixed arc, air time **0.55 s**, apex **1.35 m**. Implied gravity
  `g = 8·h/t² ≈ 35.7 m/s²` (≈3.6× real — snappy, arcadey). Takeoff velocity ≈ 9.8 m/s
  up. Horizontal run speed unchanged in air, so jump distance grows with run speed
  (5.5 m at 10 m/s → 14.3 m at 26 m/s) — jumpable obstacles are sized for the *low* end
  and stay trivially clearable later; the challenge at speed is reaction time, not arc
  precision.
- **Fast-fall:** holding/pressing ↓ airborne multiplies gravity ×2.5 for the descent and
  chains into SLIDING on touchdown.
- **Slide:** 0.70 s at full run speed; collider shrinks to 0.8 m tall for the middle
  0.55 s (0.075 s ramp in/out so edge cases feel forgiving).
- Vertical player collider: capsule r = 0.35 m, height 1.8 m standing / 0.8 m sliding.

---

## 5. Ball-Loss / Recovery Mechanic (core identity)

### 5.1 Knock-loose trigger
The ball knocks loose when the player's hurtbox intersects any obstacle hitbox while
**not** invincible (Golden Boot), **not** in recovery grace, and **not** already in
STUMBLE. There is no health; every non-invincible hit is a knock-loose (or, during
STUMBLE, a death — see 5.5).

### 5.2 What happens on knock-loose
1. Time does not slow (keep the pressure honest), but a 0.15 s camera shake (amplitude
   0.12 m) and a hard "thud + whistle" cue fire.
2. **Target lane selection:** the ball is knocked into the lane that has **no obstacle
   within 18 m ahead**, preferring an adjacent lane over the player's current lane,
   random tiebreak. (There is always at least one such lane — the spawner's
   solvability rule in §6.4 guarantees a clear path, and additionally the spawner
   suppresses new spawns in the ball's lane for the duration of the window.)
3. The ball visibly arcs 6 m forward into the target lane (0.4 s flight), then rolls,
   drifting **back toward the player at 2 m/s relative** (i.e., it scrolls at world
   speed + 2). It reaches the player's Z in ~3 s if ignored — but the window expires
   first, at 2.5 s.
4. Player enters STUMBLE: trips forward, arms flail, speed ×0.8 for 0.4 s, then back to
   100%. Lane changes stay available the whole time; jump/slide lock out for the first
   0.5 s.
5. HUD: the ball-status indicator (bottom center) switches to a **radial countdown
   (2.5 s)** around a ball icon; the screen edge pulses red at 2 Hz; a defender
   silhouette visibly sprints into frame behind the player (telegraphs the stakes).

### 5.3 Recovery
The ball is re-collected automatically when the player's lane == ball's lane **and**
longitudinal distance ≤ 1.2 m. No button press — steering to it is the whole skill test.
On recovery:
- Ball snaps back to the feet with a satisfying "thump + crowd cheer" cue and a 0.2 s
  white flash on the ball.
- **Recovery grace: 1.2 s of invincibility** (player flickers at 8 Hz).
- Streak and multiplier reset to ×1 (the real cost of a mistake).
- Score is untouched.

### 5.4 Invulnerability frames (summary)
| Grace | Duration | Purpose |
|---|---|---|
| Post-knock i-frames | 0.6 s | The obstacle you just hit can't also kill you as it scrolls past. |
| Recovery grace | 1.2 s | Room to reorient after the save. |
| Golden Boot | full effect (6 s) | Powerup invincibility. |

### 5.5 Exactly what causes game over
Game over occurs **only** from STUMBLE, via either:
1. **Window expiry** — 2.5 s elapse without recovery, or
2. **Second hit** — the player's hurtbox intersects any obstacle during STUMBLE after
   the 0.6 s post-knock i-frames.

Either way: the chasing defender lunges (POUNCED, 0.8 s), the ball rolls off, camera
pulls up 1.5 m and holds, then the game-over panel slides in. Cars are **not** a special
case — same rule, the pounce animation just plays at the curb.

Fairness rule: for 1.5 s after recovery, the spawner will not emit a pattern that
*requires* a lane change (§6.4).

---

## 6. Obstacles

All obstacles are lane-aligned, pooled, and spawned in 30 m course chunks (§6.4).
Hitboxes are AABBs sized to read slightly *smaller* than the visual mesh (−10% XZ) —
always err player-friendly.

### 6.1 The four types

| # | Type | Low-poly form (primitives) | Lanes / height | Counter | Env differences |
|---|---|---|---|---|---|
| 1a | **Wall Defender** (standing) | Capsule torso (r 0.3, h 1.1) + box pelvis, cylinder legs spread 0.7 m apart, sphere head, opponent-kit colors (fixed neutral: white shirt #ECEFF1 / black shorts). Arms out (boxes, T-pose-ish). 1.9 m tall. | 1 lane, full height | **Slide through legs (= NUTMEG, streak +2) or dodge.** Not jumpable. | Pitch: opposing outfielder. Streets: street baller in hoodie (box hood on head, same collider). |
| 1b | **Lunging Defender** (sliding tackle) | Same parts posed horizontal: torso prone, one leg extended; 0.75 m tall, 1.8 m long along the lane. Spawns standing, drops into the lunge when player is 22 m away (readable telegraph: 0.3 s crouch first). | 1 lane, low (0.75 m) | **Jump over** (slide fails, dodge works). | Same both envs; streets version wears track pants. |
| 2 | **Cones** | Orange cone: CylinderGeometry(0.05, 0.28, 0.55) + white torus band. Spawn as: single, row-of-3-in-lane (1.2 m spacing), or slalom pair across two lanes. 0.55 m tall. | 1–2 lanes, low | **Jump** or dodge. Slide fails (you plow them — still just a knock-loose). | Identical in both envs (training cones / roadwork cones). Streets adds a striped barrier board variant (box 2.0×0.9×0.1 m on two cone legs): jumpable, same collider height 0.9 m. |
| 3 | **Pedestrian / Jogger** | Capsule body (r 0.28, h 1.0), sphere head, cylinder legs with a 2-frame walk swing; carries a box (shopping bag). 1.75 m tall. **Drifts laterally:** walks toward an adjacent lane at 1.0 m/s, starting when player is 30 m away; changes lane at most once; never drifts into a lane occupied at the same Z. | 1 lane (moving), full height | **Dodge only** — read the drift. Not jumpable/slideable. | Streets: pedestrian (muted clothing palette). Pitch: warm-up **jogger** in a bib (same AI, bright yellow bib #FFEB3B so it never reads as a Wall Defender). |
| 4 | **Car** | Box body (1.9×1.2×4.2 m) + box cabin (1.7×0.55×2.0) + 4 cylinder wheels + emissive box headlights. Parked or **oncoming at 4 m/s** (relative +4 toward player). 1.75 m tall — **never jumpable, never slideable; dodge only.** Occupies its lane for 4.2 m of Z. | 1 lane, full height + long | **Dodge only.** | **Streets only.** Pitch has no analog (locked). Oncoming variant unlocks at Tier 2; parked variant from Tier 1. |

Visual language rule (readability at 26 m/s): **jumpable = below knee-to-waist and
warm-colored (orange/stripes); slideable = a human with visible leg gap; dodge-only =
full-height or vehicle mass.** Never violate this mapping.

### 6.2 Passing & streak credit
An obstacle is "cleared" when its Z scrolls 1 m behind the player without a collision:
streak +1. A Wall Defender cleared by sliding through its legs (player in same lane,
sliding during overlap): streak **+2** and a "NUTMEG!" popup. Golden Boot smashes also
count +1 each.

### 6.3 Spawn / difficulty table

Speed tiers (also govern §8). Obstacle rows spawn with a longitudinal gap sampled
uniformly from the range below (gap measured player-relative, so it's a *time* gap that
naturally compresses less than distance would suggest).

| Tier | Distance | Speed | Row gap | Max lanes blocked per row | Allowed types (pitch) | Allowed types (streets) |
|---|---|---|---|---|---|---|
| T0 | 0–250 m | 10→11.5 | 18–24 m | 1 | cones, Wall Defender | cones, Wall Defender |
| T1 | 250–700 m | 11.5–14.2 | 14–20 m | 2 | + Lunging Defender, jogger | + Lunging Defender, pedestrian, parked car |
| T2 | 700–1400 m | 14.2–18.4 | 12–16 m | 2 | full pitch mix, paired patterns | + oncoming car, barrier board |
| T3 | 1400–2400 m | 18.4–24.4 | 10–14 m | 2 (3 if one is jumpable/slideable) | full mix, drift joggers more aggressive (1.3 m/s) | full mix |
| T4 | 2400+ m | 24.4–26 (cap) | 9–12 m | 2 (3 if one is counterable) | full mix, min gaps | full mix, min gaps |

Per-row composition weights (T2+, pitch): Wall 30%, Lunging 20%, cones 30%, jogger 20%.
Streets: Wall 20%, Lunging 15%, cones 20%, pedestrian 20%, car 25%.

### 6.4 Solvability rules (hard constraints, checked at chunk build)
1. **Clear-path invariant:** in any 8 m Z window there is at least one lane that is
   passable (empty, or occupied only by a jumpable/slideable obstacle). If a candidate
   row violates this, downgrade one blocker to a cone.
2. **Reaction spacing:** if row N forces the player out of a lane, row N+1 may not force
   them out of the destination lane unless the two rows are ≥ `max(10 m, speed × 0.8 s)`
   apart.
3. Cars never appear in the same row as another full-height blocker unless the third
   lane is completely empty.
4. Pedestrian drift may never result in all three lanes blocked within an 8 m window
   (drift AI checks before committing).
5. No forced-lane-change pattern spawns within 1.5 s (of scroll time) after a ball
   recovery, and no spawns at all in the loose ball's lane during a recovery window.

---

## 7. Collectibles & Powerups

### 7.1 Collectibles
- **Mini ball** (the "coin"): IcosahedronGeometry(0.22, 0) white + black pentagon
  vertex-color patches, spinning 2 rev/s, hovering at y 0.9 m with a ±0.08 m sine bob.
  Worth **10 × current multiplier**.
- **Star**: 5-point extruded star (or flattened octahedron), gold #FFD54F emissive 0.4,
  worth **50 × multiplier**. Replaces the middle ball of a line with probability 1/8.
- **Spawn logic:** 60% of chunks include one line of **5** collectibles, 1.6 m spacing,
  placed in a lane verified clear for the line's full length. 25% of jumpable obstacles
  get a 5-ball **arc** over them (apex 1.4 m — collecting it confirms a good jump).
  Collect radius 0.7 m (generous). On grab: scale-pop 1→1.4→0 over 0.15 s + rising pluck
  (pitch rises with each ball in a line, resets per line).

### 7.2 Golden Boot — **fully implemented in v1**
- **Spawn:** every 400–600 m, on a 0.4 m gold pedestal (box) in a lane verified clear
  for 20 m; a slowly rotating gold boot (two boxes + cylinder heel, emissive #FFC107,
  intensity 0.6) with 8 orbiting spark billboards.
- **Effect (6.0 s):** speed ×1.35 (applied to current speed, hard-capped at 30 m/s);
  full invincibility; obstacles in the player's lane within 1.5 m are flung (0.5 s
  tumble tween — no physics engine) and count +1 streak; collectibles within 3 m are
  pulled in at 12 m/s (mini-magnet, cheap and satisfying); FOV +8° over 0.3 s; gold
  ribbon trail (20-segment triangle strip, vertex-faded).
- **Ending:** final 1.5 s the gold aura flashes at 3 Hz + ticking cue; effects lerp out
  over 0.4 s. If a knock-loose *would* occur in the last frames, it can't — invincible
  until the lerp-out completes.
- Does **not** stack: grabbing a second boot while active resets the 6 s timer.

### 7.3 Nutmeg streak / multiplier — **implemented in v1** (it *is* the score multiplier)
- Streak counter: +1 per cleared obstacle, +2 per nutmeg slide (§6.2).
- Multiplier thresholds: streak **8 → ×2, 20 → ×3, 36 → ×4, 56 → ×5 (cap)**.
- Applies to collectible points only (locked formula: `score = meters + collectibles ×
  multiplier`). Distance points are never multiplied.
- **Reset to ×1** (streak 0) on any knock-loose. Nothing else resets it.
- HUD badge flashes + stinger on each tier-up; badge shows `×N` and a thin progress
  ring to the next tier.

### 7.4 Magnet — **DEFERRED past v1** (specced for later)
Pickup: horseshoe magnet (torus cut, red #E53935 + steel tips). Effect 8 s: attraction
radius 4 m, pull speed 12 m/s, works through lanes. Spawn cadence would share the
Golden Boot pedestal system (alternating). Everything about it reuses the Golden Boot's
mini-magnet code path — deferral is cheap.

---

## 8. Difficulty & Pacing Curve

- **Start speed 10 m/s. Ramp: +0.6 m/s per 100 m** (linear in distance). **Cap 26 m/s**
  (reached at 2,667 m). Golden Boot may exceed to 30 m/s temporarily.
- Spawn density scales via the tier table (§6.3): row gaps shrink from 18–24 m to
  9–12 m; at 26 m/s that's a decision every ~0.35–0.46 s — the practical skill ceiling.
- Distance-to-speed is authoritative: `speed = min(26, 10 + 0.006 × meters)`. Stumble's
  ×0.8 dip and Golden Boot's ×1.35 are multipliers on this base, never permanent.
- Pedestrian drift speed: 1.0 m/s (T1–T2) → 1.3 m/s (T3+). Oncoming car relative speed
  fixed at +4 m/s (already scary at high tiers; do not scale).
- Expected run lengths: first-session death ~400–800 m; competent ~1,500–2,500 m;
  expert runs bounded mainly by attention (~4,000 m+). Tune T3/T4 gaps first if experts
  survive indefinitely.

---

## 9. Camera

- PerspectiveCamera, **FOV 55°** base, near 0.1, far 200.
- **Offset from player: (x·0.6, +3.4, +7.0)** — i.e., camera X follows the player's X at
  60% (lanes feel wide without nausea), 3.4 m up, 7.0 m behind.
- **LookAt: player position + (0, 1.2, −5)** — aims down the course, player sits in the
  lower third of frame with ~35 m of readable track above them.
- **Damping:** X and lookAt lerp with exponential smoothing λ = 8 /s
  (`lerp(cam, target, 1 − e^(−8·dt))`). Y follows jump at only **25%** of the player's
  jump height (ground context stays stable). Slide: camera drops 0.3 m over 0.1 s.
- **Speed FOV:** +1° per 2 m/s above 10 m/s, capped +8° (63° at speed cap). Golden Boot
  adds a further +8° kick over 0.3 s.
- **Stumble:** 0.15 s shake, amplitude 0.12 m, decaying. **Pounce/death:** camera stops
  following Z-shake, rises +1.5 m and eases lookAt to the tackle over 0.8 s, then holds
  as the UI enters.
- No camera roll except the player-mesh bank; the camera itself never rolls (comfort).

---

## 10. Art Direction & Procedural Model Spec

**Direction:** bold flat-shaded low-poly ("crayon FIFA"). `MeshLambertMaterial` (or
`MeshStandardMaterial` with roughness 1, metalness 0 — pick Lambert for cost) with
`flatShading: true` everywhere. Saturated fills, zero textures except two small
`CanvasTexture`s (pitch stripes, building windows). Silhouette first: every gameplay
object must be identifiable in solid black.

### 10.1 Lighting rig (both environments)
- **1 DirectionalLight** ("sun"), intensity 1.1, color #FFF3E0 (pitch, late-afternoon) /
  #FFE8CC (streets, dusk). Position offset (−15, 25, −10) from player, **casts the only
  shadows**. Shadow: `PCFSoftShadowMap`, **one 2048² map**, orthographic frustum locked
  to 40×40 m centered 12 m ahead of the player, near 5 / far 60. The light target
  follows the player so shadows never swim off.
- **1 HemisphereLight**: sky #B3D9FF / ground #4A7A3A (pitch) or #3A3A44 (streets),
  intensity 0.55.
- **Fog:** `THREE.Fog`, near 60, far 140, color matched to horizon (#BFD9E8 pitch,
  #C9A6A0 streets). Fog is the pop-in curtain — chunks spawn at 150 m out, invisible.
- **Shadow casters are budgeted:** player, ball, and obstacles within 40 m ahead —
  **max 25 casters**; beyond that, nearest wins. Collectibles, crowd, buildings, and all
  dressing **do not cast** (receive only). This is the single biggest perf lever; do not
  exceed it for visual richness.

### 10.2 Player (~14 primitives)
Torso: box 0.5×0.6×0.3 in kit primary. Shorts: box 0.45×0.3×0.3 in kit shorts color.
Legs: 2 cylinders r 0.09 × 0.45 (skin tone from a 4-tone set assigned per nation
randomly) + sock cylinders in kit secondary + boot boxes (black, or gold during Golden
Boot). Arms: 2 cylinders r 0.07 × 0.4, kit primary with secondary cuff bands. Head:
sphere r 0.16 + hair cap (flattened sphere, 4 dark tones). Chest gets a small
secondary-color chevron box; back gets a white box "number plate". Run cycle: legs
counter-swing ±35° at (speed/2) Hz, arms opposite, torso +4° forward lean scaling to
+9° at speed cap. All parts under one `Group`; animation is rotation-only (no skinning).

**Ball:** IcosahedronGeometry(0.22, 1), white, 12 faces vertex-colored black. Glued
state: 0.45 m ahead of feet, rolling rotation matched to speed, nudged 0.12 m left/right
alternating with the foot taps (sells "dribbling").

### 10.3 Environment A — SOCCER PITCH (the **polished** path)
- **Ground:** one 8×2 m-segment plane per chunk, grass green striped via a 2×64
  CanvasTexture (repeat along Z): #55A630 / #63B33B alternating every 10 m. White
  touchlines (thin boxes) at x ±3.3. Every 150 m a full white pitch-line set (halfway
  line + center circle from a torus lying flat) scrolls past for a sense of place.
- **Dressing (receive-only, instanced):** ad hoardings — boxes 3×0.9 m, alternating 4
  solid colors with 3-letter white "text" made of small boxes (no fonts) — lining both
  sides; behind them, **stands**: 3 stepped rows of long boxes (grey #9E9E9E) filled
  with an `InstancedMesh` crowd of ~1,200 0.25 m boxes vertex-colored in randomized fan
  colors (30% tinted toward the player's nation primary). Crowd "waves" via a cheap
  vertex-shader sine bob (amplitude 0.05 m) — one draw call. Four floodlight pylons
  (cylinder + 6 emissive spheres) per 150 m. 2 low-poly cloud clumps (3 merged
  spheres, white, unlit) drifting at 0.5 m/s.
- **Sky:** 190 m radius sphere, `BackSide`, vertex-gradient #7EC8E3 (zenith) → #FDE9C8
  (horizon). No texture.

### 10.4 Environment B — CITY STREETS (functional, lighter pass)
- **Ground:** asphalt #3E4147 plane, dashed white lane lines (instanced thin boxes),
  sidewalks (light grey #8D9199 boxes, 0.15 m tall) outside the touch shoulder.
- **Dressing:** `InstancedMesh` buildings — boxes 8–22 m tall, 8–12 m wide, 6-color
  facade palette, one shared 64×64 window CanvasTexture (emissive amber grid, dusk
  vibe); streetlights (cylinder + emissive sphere, unlit-glow, **no extra shadow
  lights**) every 25 m; parked-car dressing beyond the sidewalk (non-colliding, greyed);
  occasional crosswalk stripes. Sky sphere: dusk gradient #5C6BC0 → #F2A65A.
- Streets reuses every obstacle system; its "lighter" status = less dressing variety and
  no bespoke tuning pass, **not** missing features.

### 10.5 Performance guardrails (where richness yields)
- Budgets: **≤ 120 draw calls, ≤ 150k triangles, 1 shadow-casting light, ≤ 25 shadow
  casters, shadow map 2048² (auto-drop to 1024²)**.
- Everything repeated is `InstancedMesh` (cones, collectibles, crowd, buildings,
  hoardings, lane dashes) or merged static geometry per chunk. All gameplay objects are
  **pooled** — zero allocation during a run.
- **Auto-quality:** if mean frame time > 18 ms over 120 consecutive frames, step down in
  order: (1) shadow map 2048→1024, (2) `renderer.setPixelRatio` from min(dpr, 2) →
  1.25, (3) crowd instance count −50%. Never degrade gameplay-object visibility.
- No postprocessing in v1 (no bloom — fake glow with emissive + additive sprite
  billboards). Antialias: MSAA via `antialias: true`.
- 7 active chunks (6 ahead, 1 behind = 210 m); recycle, never rebuild geometry.

---

## 11. Team Select — Starter Nations

Fixed pitch green is #55A630 and street asphalt is #3E4147; every kit below was chosen
to contrast with both. Global readability rule: every shirt carries a **secondary-color
chevron + cuffs**, white back number-plate, and the player receives a subtle rim
highlight (hemisphere light does this for free) — so even Mexico's green pops off grass.

| Nation | Display name | Flag palette (hex) | Kit primary (shirt) | Kit secondary (accents/socks) | Shorts |
|---|---|---|---|---|---|
| Brazil | BRAZIL | #009C3B, #FFDF00, #002776 | #FFDF00 yellow | #009C3B green | #002776 blue |
| Argentina | ARGENTINA | #74ACDF, #FFFFFF, #F6B40E | #74ACDF sky (white chest stripe) | #F6B40E gold | #1B1B1B black |
| France | FRANCE | #0055A4, #FFFFFF, #EF4135 | #0055A4 blue | #EF4135 red | #FFFFFF white |
| Germany | GERMANY | #000000, #DD0000, #FFCE00 | #FFFFFF white | #DD0000 red + #000 trim | #000000 black |
| Spain | SPAIN | #AA151B, #F1BF00 | #AA151B red | #F1BF00 yellow | #1F2A5A navy |
| England | ENGLAND | #FFFFFF, #CE1124 | #FFFFFF white | #CE1124 red | #1F2A5A navy |
| Portugal | PORTUGAL | #046A38, #DA291C, #FFE900 | #DA291C red | #FFE900 yellow | #046A38 green |
| Italy | ITALY | #008C45, #F4F9FF, #CD212A | #1D6FB8 azzurro | #FFFFFF white | #FFFFFF white |
| USA | USA | #B22234, #FFFFFF, #3C3B6E | #FFFFFF white | #B22234 red | #3C3B6E navy |
| Mexico | MEXICO | #006847, #FFFFFF, #CE1126 | #006847 green (white chevron, mandatory) | #CE1126 red | #FFFFFF white |
| Canada | CANADA | #D80621, #FFFFFF | #D80621 red | #FFFFFF white | #D80621 red (white side stripe) |

Selection also tints: 30% of the crowd, the HUD accent color, and the game-over panel
trim. Flags on the select cards are pure CSS (linear-gradients / flex stripes) — no
images; a simple colored circle/star/leaf block stands in for emblems (Canada gets a red
11-sided polygon "leaf" via clip-path; Brazil a yellow diamond + blue circle).

---

## 12. UI / UX

Desktop-first: DOM/CSS overlay for all UI (crisp text, zero cost to the WebGL frame).
Font: system stack `-apple-system, "Segoe UI", Roboto, sans-serif`, weight 800 for
numerals. Min layout target 1280×720; scales to ultrawide by pinning HUD to corners.

### 12.1 Team select screen
- Full-screen panel over a blurred live render of the stadium (the scene idles behind).
- Title "WORLD CUP RUN" top-center. Below: **11 nation cards in a 4/4/3 grid** — flag
  (CSS), name, kit swatch pair. Arrow keys + Enter navigate/select; mouse hover =
  scale 1.05 + accent border; selected card shows the player model recolored live in a
  corner viewport.
- Below the grid: **environment toggle** — two large cards, "STADIUM PITCH" /
  "CITY STREETS" (Tab or click). Then a pulsing **PLAY (Enter)** button.
- Persist last team + environment in localStorage; preselect on return.

### 12.2 In-game HUD (all corners inset 24 px)
- **Top-left:** SCORE (36 px, mono-spaced digits) with the Golden Boot timer bar
  (140×6 px, gold) beneath when active.
- **Top-center:** distance "1 284 m" (24 px, 70% opacity).
- **Top-right:** multiplier badge — 56 px circle, `×3`, thin progress ring to next tier;
  flashes + scales 1.3→1 on tier-up. Nation flag chip beside it.
- **Bottom-center:** **ball status** — a 40 px ball icon; normal play: subtle. On
  knock-loose it grows to 64 px with the 2.5 s radial wipe + screen-edge red pulse.
  "NUTMEG!" popups appear just above it (0.6 s, rise + fade).
- Pause overlay (Esc): dimmed, Resume / Restart / Change Team.

### 12.3 Game-over screen
After the 0.8 s pounce: dark panel (nation-trimmed) slides up with **TACKLED!**, final
score (counts up over 0.8 s), rows for Distance, Collectibles, Best multiplier, and
BEST score (localStorage, "NEW BEST!" flare when beaten). Buttons: **RUN IT BACK
(R / Space)** and **CHANGE TEAM (T)**. Restart re-enters gameplay in < 0.5 s (pools make
this free).

### 12.4 Audio / feedback cues (stubbed via WebAudio oscillators — no audio files)
| Event | Cue |
|---|---|
| Collect ball | 60 ms square pluck, pitch steps up per ball in a line (C5→A5) |
| Star | 3-note arp, 120 ms |
| Jump / land | soft noise-burst whoosh / low thump |
| Nutmeg | two quick pops + 300 ms crowd "ooh" (filtered noise swell) |
| Multiplier tier-up | rising 2-note stinger |
| Knock-loose | low thud + sharp referee-whistle chirp (2.8 kHz saw, 150 ms) |
| Recovery | thump + 400 ms crowd cheer (noise swell) |
| Golden Boot | fanfare arp + low loop while active; ticking in last 1.5 s |
| Game over | descending 3-note sting + long crowd noise fade |
| Music | none in v1 (deferred); crowd-noise bed (looped filtered noise, −18 dB) on pitch |

Every cue has a visual twin (popup/flash/shake) — the game must read fully muted.

---

## 13. Data Model — Consolidated Tuning Constants

Implement as one exported `CONFIG` object; every number above appears here.

| Key | Value | Unit / note |
|---|---|---|
| `lane.positionsX` | [−2.2, 0, 2.2] | m |
| `lane.changeDuration` | 0.18 | s, easeOutQuad |
| `lane.queueMax` | 2 | inputs |
| `input.bufferTime` | 0.15 | s |
| `run.baseSpeed` | 10 | m/s |
| `run.rampPer100m` | 0.6 | m/s |
| `run.speedCap` | 26 | m/s |
| `jump.airTime` | 0.55 | s |
| `jump.apexHeight` | 1.35 | m |
| `jump.fastFallGravityMult` | 2.5 | × |
| `slide.duration` | 0.70 | s |
| `slide.colliderHeight` | 0.8 | m (standing 1.8) |
| `slide.jumpCancelAfter` | 0.25 | s |
| `player.colliderRadius` | 0.35 | m |
| `ball.dribbleOffset` | 0.45 | m ahead |
| `stumble.window` | 2.5 | s |
| `stumble.speedMult` | 0.8 | × for 0.4 s |
| `stumble.actionLockout` | 0.5 | s (jump/slide) |
| `stumble.postHitIFrames` | 0.6 | s |
| `stumble.ballKnockAhead` | 6 | m |
| `stumble.ballDriftBack` | 2 | m/s relative |
| `stumble.ballLaneClearCheck` | 18 | m |
| `stumble.recoverRadius` | 1.2 | m, same lane |
| `recovery.graceIFrames` | 1.2 | s |
| `recovery.noForcedPattern` | 1.5 | s |
| `pounce.animDuration` | 0.8 | s |
| `score.perMeter` | 1 | pts |
| `collect.ballValue` | 10 | pts × mult |
| `collect.starValue` | 50 | pts × mult |
| `collect.starChance` | 0.125 | per line |
| `collect.lineLength` | 5 | items, 1.6 m spacing |
| `collect.lineChunkChance` | 0.6 | per 30 m chunk |
| `collect.arcOverJumpableChance` | 0.25 | — |
| `collect.radius` | 0.7 | m |
| `streak.perClear` | 1 | +2 for nutmeg |
| `streak.tiers` | 8/20/36/56 | → ×2/×3/×4/×5 |
| `boot.spawnEvery` | 400–600 | m |
| `boot.duration` | 6.0 | s |
| `boot.speedMult` | 1.35 | ×, hard cap 30 m/s |
| `boot.smashRadius` | 1.5 | m, own lane |
| `boot.magnetRadius` | 3 | m |
| `boot.warnTime` | 1.5 | s |
| `magnet.duration` (deferred) | 8 | s |
| `magnet.radius` (deferred) | 4 | m, pull 12 m/s |
| `spawn.chunkLength` | 30 | m, 6 ahead + 1 behind |
| `spawn.rowGapByTier` | 18–24 / 14–20 / 12–16 / 10–14 / 9–12 | m, T0–T4 |
| `spawn.tierStarts` | 0 / 250 / 700 / 1400 / 2400 | m |
| `spawn.reactionRule` | max(10, speed×0.8) | m between forcing rows |
| `ped.driftSpeed` | 1.0 (T1–2) / 1.3 (T3+) | m/s |
| `ped.driftTriggerDist` | 30 | m |
| `lunger.triggerDist` | 22 | m (0.3 s telegraph) |
| `car.oncomingSpeed` | 4 | m/s relative |
| `cam.offset` | (x×0.6, 3.4, 7.0) | m |
| `cam.lookAhead` | (0, 1.2, −5) | m |
| `cam.damping` | 8 | /s exp smoothing |
| `cam.fovBase` | 55 | ° (+1°/2 m/s, cap +8; boot +8) |
| `cam.jumpFollow` | 0.25 | fraction of jump height |
| `cam.shake` | 0.12 / 0.15 | m amplitude / s |
| `fog.nearFar` | 60 / 140 | m |
| `perf.drawCallBudget` | 120 | — |
| `perf.triBudget` | 150000 | — |
| `perf.shadowCastersMax` | 25 | within 40 m |
| `perf.shadowMap` | 2048 → 1024 | auto-quality |
| `perf.frameTimeTrigger` | 18 ms × 120 frames | step-down |
| `touch.swipeMinPx` / `MaxMs` | 40 / 300 | px / ms |

---

## 14. v1 Build Order & Deferred List

Build in this order — each step is playable/verifiable before the next:

1. **Scaffold:** renderer, resize, fixed-timestep update (accumulator @ 120 Hz sim,
   render at rAF), `CONFIG` object, keyboard input with buffer.
2. **Track & camera:** scrolling chunk recycler with striped pitch ground, fog, lighting
   rig, chase cam with damping + speed FOV. (Grey-box everything.)
3. **Player & lanes:** capsule stand-in, 3-lane switching, jump, slide, fast-fall,
   input queue. *Feel checkpoint: tune §3–§4 numbers here, before any content.*
4. **Obstacles + collision:** pooled spawner, cones + Wall Defender (grey-box), AABB
   collision, tier table T0–T1, solvability rules.
5. **Ball + knock-loose loop:** dribble glue, STUMBLE, loose-ball chase, recovery,
   pounce, restart flow. *This is the identity — playtest hard here.*
6. **Remaining obstacles:** Lunging Defender, pedestrian/jogger drift AI, cars; full
   tier table; streets ground variant so cars have a home.
7. **Scoring & HUD:** distance, collectible lines, streak/multiplier, DOM HUD, popups.
8. **Golden Boot** complete with smash/fling, mini-magnet, trail, timers.
9. **Real models:** player from primitives with run cycle, kit recolor system, all
   obstacle meshes per §10, ball detail.
10. **Pitch dressing pass:** hoardings, stands + instanced crowd, floodlights, sky,
    clouds. Then streets dressing (lighter): buildings, streetlights, sidewalks.
11. **Team select + game over screens**, localStorage bests, nation tinting.
12. **Audio stubs** (WebAudio cues per §12.4).
13. **Touch controls** (swipes) + pause.
14. **Perf & tuning pass:** auto-quality ladder, shadow-caster cap enforcement, then a
    full difficulty-curve playtest sweep of §6.3/§8 numbers.

**Explicitly deferred past v1:** Magnet powerup (specced §7.4); Nutmeg-streak stays —
it's the core multiplier, not deferrable; city-streets *polish/tuning* pass (streets
ships functional with all obstacles but the pitch is the tuned path); music &
sampled audio; touch-onboarding overlay; leaderboards / accounts; multiple player
models per nation; weather/time-of-day variants; gamepad; post-processing (bloom).
