# GAME_DESIGN.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §1 + §3 + §4 + §6 + §17 + §18 + §19.
> This document covers what the game *is* and how it *plays*. For technical/architectural concerns, see [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md) and [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md).

---

## 1. Pitch

**Toybox After Dark** is a round-based Roblox arena survival game where you mutate into a tiny living toy at midnight and fight waves of shadow toys across a giant bedroom — but every shot, dash, and stomp risks waking the kid sleeping in the bed above you.

- **Genre:** Round-based arena wave survival with a stealth-tension overlay
- **Theme:** Stylized "toy horror" — cute toys, soft moonlight, oversized props, creepy shadows. No gore.
- **Target audience:** Roblox 9–16 mobile-first; players of *The Mimic*, *Doors*, *Piggy*, *Evade*
- **Session:** 6–8 minutes per round; 2–4 rounds per sitting
- **Player fantasy:** "I'm a four-inch plastic toy with a popsicle-stick sword. A giant kid is asleep in the bed above me. If I get loud, a hand the size of a car grabs me."

---

## 2. Core Pillars

Every design question gets answered by checking it against these four pillars.

### Pillar 1 — Tense Quiet, Loud Panic

The Sleep Meter rewards efficient, quiet play and punishes loudness collectively. Most of a wave is restrained; then the meter spikes and the round becomes a clip-worthy panic moment.

- **Supports:** Sleep Meter, Freeze events, Giant Hand boss, melee-first weapons, sneak-kill bonuses
- **Avoids:** loud-by-default machine guns, explosion spam, screen-shake on every hit

### Pillar 2 — Tiny Toy in a Giant World

The world is built at 8–10× normal scale relative to the player. A pencil is a log; a book is a wall.

- **Supports:** oversized bedroom, scale-driven cover, traversal under furniture
- **Avoids:** realistic human-scale doors, generic open-field maps

### Pillar 3 — One Round, One Story

Every round must produce a moment a player wants to retell. Sessions are short, climactic, clip-worthy.

- **Supports:** 5-wave structure, end-of-round Loudness Report, dramatic Freeze events, replay button
- **Avoids:** 30-minute rounds, grinding-for-XP loops, anti-climactic game-overs

### Pillar 4 — Roblox-First Performance

Stable framerate on a mid-tier Android phone is non-negotiable.

- **Supports:** anchored props, simple collision, server-authoritative AI, capped enemy counts, Tween motion
- **Avoids:** unanchored physics piles, mesh collision, dozens of dynamic lights, per-frame `GetDescendants()`

---

## 3. Core Gameplay Loop

### Moment-to-moment (every 1–3 seconds)

1. Player sees a Shadow Toy approaching
2. Choose: **swing** (medium noise), **dash-strike** (low noise, on cooldown), or **run** (no noise, but enemy advances)
3. Glance at Sleep Meter
4. Kill toy → +1 battery + small noise tick
5. Repeat

### Round / wave loop (~60–90 seconds per wave)

1. **Wave countdown** — players spend batteries at upgrade pedestals
2. Wave starts; Shadow Toys spawn from under-bed / closet / toy chest
3. Players fight; Sleep Meter rises with combat noise
4. Meter crosses threshold → **Freeze** (4s hold-still). Movers get **Hand-grabbed** → Laundry Basket escape
5. All toys defeated → wave clear, batteries awarded with quietness bonus
6. Loop back to step 1

### Session loop (6–8 minutes)

1. Spawn into Bedroom (no separate lobby in MVP)
2. Survive Waves 1–4 (escalating)
3. Wave 5 = **Giant Hand boss finale**
4. Win/Lose screen with Loudness Report + total batteries
5. **Play Again** restarts the round

### Long-term loop (post-MVP)

Earn batteries → unlock upgrades / classes → cosmetics shop → mastery levels → endless mode.

### Why it's fun

- Constant micro-decisions (60s wave + 15s upgrade beat)
- Stealth-action hybrid layered onto a wave shooter
- Hand grabs are *theater*, not insta-death — Laundry Basket is comedic
- Every round produces a story to retell

---

## 4. Player Experience

### How it should feel

| Moment                       | Target reaction                                             |
| ---------------------------- | ----------------------------------------------------------- |
| First 10 seconds             | "Wait, I'm tiny. Look at this bedroom. That's a *bed*."     |
| First wave                   | "Cool, I can swing this."                                   |
| Wave 2 Sleep Meter spike     | "Oh — STOP MOVING."                                         |
| First Hand grab              | "AAA-HAHAHA WHAT" + clip pasted into Discord                |

### Movement

- Default Roblox Humanoid; **no custom controller**
- WalkSpeed 16, JumpPower 50 (defaults — feels right at the toy scale)
- Dash: 0.4s tween, 18 studs, 3s cooldown, low noise
- **No sprint in MVP** (sprint is a noise-balance nightmare; dash covers panic-movement)

### Combat

- 3-hit melee combo: 0.18s / 0.18s / 0.35s timing
- Hits register **server-side** via `OverlapParams`
- Brief 0.05s hit-stop + small camera shake on hit 3
- Enemy death: scale-to-zero Tween + small particle puff (no ragdoll)

### Camera

- Default Roblox third-person, FOV 75
- Freeze: camera locks but still allows look-around
- Hand grab: 1.2s cinematic before Laundry Basket cut

### UI feel

- Dark navy + warm orange toybox accent + red Freeze warning
- Mobile-first; large buttons, no tiny text
- Sleep Meter is the **biggest UI element** by a wide margin

### Difficulty curve

| Wave | Enemies | Pacing                     |
| ---- | ------- | -------------------------- |
| 1    | 4       | One at a time, tutorial    |
| 2    | 6       | Two at a time              |
| 3    | 8       | Two-to-three, slightly faster |
| 4    | 12      | Mixed                      |
| 5    | Giant Hand boss + 6 trickle-fed Shadow Toys | Climax |

Each wave clears in 60–90 seconds for a competent solo player.

### Reward feedback

- Battery pickup: "ka-ching" + "+1" popup
- Wave clear: gold flash, banner, brief 0.4s slow-mo
- Round end: full report screen with **Loudness Award** (e.g. "Quietest Toy: Plushie #4")

### Failure / retry

- 0 HP → "BROKEN" overlay (not "DEAD" — they're toys), 3s countdown, respawn at Toybox if any teammate alive; otherwise round ends
- Round end → instant Play Again, no wait

### Multiplayer / co-op

- 1–4 player solo or party via private server (no public matchmaking in MVP)
- **Shared Sleep Meter** — a teammate's noise affects you (this is the fun)
- No friendly fire
- No revives in MVP (later balance lever)

---

## 5. Mechanics (MVP-only specs)

All numbers below live in `Shared/Config/*.lua`. **No magic numbers in service code.**

| Mechanic         | MVP value                                                                              |
| ---------------- | -------------------------------------------------------------------------------------- |
| Walk             | WalkSpeed 16; landing adds 2 noise                                                     |
| Jump             | JumpPower 50                                                                           |
| Dash             | 0.4s, 18 studs, 3s cooldown, +4 noise                                                  |
| Sword combo      | 12 / 12 / 25 dmg; combo window 0.6s; range 6 studs; per-swing noise 3 / 3 / 6          |
| Cooldowns        | Server-clock based (`os.clock()` on server)                                            |
| Enemy aggro      | Each Shadow Toy targets nearest player by HRP distance; retargets every 1s             |
| Enemy attack     | Bite at 2 studs, 8 dmg, 0.6s windup, 1.2s cooldown                                     |
| Damage           | Single chokepoint `DamageService:Apply`. No crits. No DoT.                             |
| Healing          | None in MVP; HP carries between waves but doesn't regen                                |
| Death            | 0 HP → "BROKEN" overlay → 5s respawn at Toybox if teammate alive                       |

---

## 6. Enemy Design (MVP)

### Shadow Toy

| Field             | Value                                                                                |
| ----------------- | ------------------------------------------------------------------------------------ |
| Visual            | ~3-stud-tall dark blob with two glowing white eye decals                             |
| HP                | 25                                                                                   |
| Damage            | 8 (bite at 2 studs, 0.6s windup, 1.2s cooldown)                                      |
| Speed             | 8 studs/sec (half of player)                                                         |
| Aggro range       | 60 studs (effectively the whole arena)                                               |
| Pathfinding       | `PathfindingService` with 4-stud agent radius; throttled to 1 repath / 0.5s          |
| Death VFX         | Black smoke puff + scale-to-zero tween (0.4s)                                        |
| Death reward      | +1 battery                                                                           |
| Alive cap         | Max 4 simultaneously per arena (enforced server-side)                                |

### State machine

```
Idle → Chase (target ≤ 60 studs) → Attack (distance ≤ 2) → Recovery (1.2s) → Chase
```

Path fail → fallback to straight-line toward last known position. Stuck > 3s = repath; > 6s = despawn (counts as kill, no battery).

### Wave pacing

| Wave | Total | Max alive | Inter-spawn | Notes                          |
| ---- | ----- | --------- | ----------- | ------------------------------ |
| 1    | 4     | 1         | 4.0s        | Tutorial pacing                |
| 2    | 6     | 2         | 3.0s        | Two enemies on screen          |
| 3    | 8     | 3         | 2.5s        | First real pressure            |
| 4    | 12    | 4         | 2.0s        | Combat-heavy, meter rises fast |
| 5    | 6 drip-fed | 2     | 5.0s        | Boss is the main threat        |

### Boss: The Giant Hand (Wave 5)

- **Visual:** pale oversized hand at rest above the bed
- **Phases:** Telegraph (1.5s red shadow) → Strike (0.4s sweep, 40 dmg in shadow) → Recovery (3.0s, wrist takes damage)
- **HP:** 300
- **Targeting:** picks the player who contributed the most noise this wave
- **Win:** reduce hand HP to 0 — **Lose:** all players down

### Future enemies (Later Expansion only)

| Enemy          | Role             |
| -------------- | ---------------- |
| Squeaker       | Fast skirmisher  |
| Toy Soldier    | Ranged           |
| Cursed Doll    | Slow tank        |
| Wind-Up Monkey | Loud chaos       |
| Marble         | Physics novelty  |

### NPC AI performance rules

- **No `while true` loops per enemy.** Single Heartbeat ticks all alive enemies.
- One repath per enemy per 0.5s, max
- Alive cap enforced server-side; surplus queued in spawner
- Stuck detection runs at 3s and 6s thresholds

---

## 7. Progression & Rewards (MVP)

### Currency

**Batteries** — single MVP currency. Earned in-round, summed at round end.
**Round-scoped only in MVP** — no DataStore yet (DataStore lands in Should-Have, Week 7).

### Rewards table

| Activity                                  | Batteries |
| ----------------------------------------- | --------- |
| Kill a Shadow Toy                         | +1        |
| Survive Wave 1 clear                      | +5        |
| Survive Wave 2 clear                      | +8        |
| Survive Wave 3 clear                      | +10       |
| Survive Wave 4 clear                      | +12       |
| Defeat the Giant Hand (Wave 5)            | +20       |
| Quietness bonus (clear wave, meter < 30%) | +5        |

A skilled solo run earns **~95–110 batteries / round**.

### Upgrade pricing

| Upgrade          | Effect                       | L1 | L2 | L3 |
| ---------------- | ---------------------------- | -- | -- | -- |
| Sharper Stick    | +10% melee damage            | 5  | 10 | 15 |
| Tougher Plastic  | +15 max HP (also heals 15)   | 5  | 10 | 15 |
| Soft Soles       | -25% movement noise          | 7  | 14 | —  |

A perfect Wave 1 (4 kills + 5 wave + 5 quiet = 14) just barely affords two L1 upgrades. **This pacing is intentional** — every wave matters.

### XP / levels — NOT in MVP

Skipped for scope. Later: account level + per-class mastery driven by `bestWave` and `totalRoundsPlayed`.

### Anti-grind

- Most upgrades are **round-scoped** in MVP — no permanent power grind possible
- Cosmetics shop (later) is the only thing batteries fund post-launch
- `bestWave` is the bragging metric; capped at 5 in MVP — endless mode is the natural post-launch hook

---

## 8. What this doc does NOT cover

- Networking specs and exploit prevention → [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md)
- System architecture and dependency diagrams → [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md)
- Map layout and Studio construction → [`MAP_PLAN.md`](./MAP_PLAN.md)
- UI element specs → [`UI_PLAN.md`](./UI_PLAN.md)
- Asset list and priorities → [`ASSET_LIST.md`](./ASSET_LIST.md)
- Schedule and tasks → [`ROADMAP.md`](./ROADMAP.md)
- Test plans → [`TESTING_PLAN.md`](./TESTING_PLAN.md)
- Final binding scope → [`MVP_SCOPE.md`](./MVP_SCOPE.md)
