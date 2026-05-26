# PROJECT_BLUEPRINT.md

> **Toybox After Dark — Roblox Two-Month Prototype Blueprint**
> Consolidated from `toybox_after_dark_game_blueprint.md`, `toybox_after_dark_ai_automation_plan.md`, and `toybox_after_dark_ai_guardrails_risk_mitigation.md`.
> All AI-agent workflow content has been intentionally stripped out. This document is purely about the Roblox game project.

---

## 0. Resolving Contradictions Between the Existing Docs

The three existing documents describe a much larger game than a one-or-two-person team can ship in two months:

| Source                                 | Implied Scope                                                                                                  |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `toybox_after_dark_game_blueprint.md`  | 4 toy forms, 3 minigames + 1 finale, Cursed Toy social-deduction, Sleep Meter, shop, mastery, daily quests     |
| `toybox_after_dark_ai_automation_plan` | Same alpha scope, plus DataStore, quests, mastery, mobile polish, analytics                                    |
| Starter game-idea paragraph            | A **clean wave-based arena**: 1 map, 1 controller, 1 weapon/ability, 1 enemy type, 1 wave loop, 1 upgrade path |

**Decision:** Keep the **identity and theme** of *Toybox After Dark* (it is genuinely unique on Roblox), but restructure the **gameplay skeleton** to match the starter prompt's wave-survival model. Multi-minigame variety and Cursed Toy social-deduction are explicitly pushed to *Later Expansion*. The Sleep Meter and Freeze become the *one* signature mechanic that turns a generic wave shooter into "Toybox After Dark."

This blueprint replaces all conflicting scope guidance in the prior docs.

---

## 1. Project Summary

### Title Ideas

1. **Toybox After Dark** *(recommended — already branded, strong hook)*
2. Don't Wake the Kid
3. Midnight Toybox
4. Bedroom: After Hours
5. Plastic Hours

### Final Working Title

**Toybox After Dark**

### One-Sentence Pitch

> A round-based Roblox arena survival game where you mutate into a tiny living toy at midnight and fight waves of shadow toys across a giant bedroom — but every shot, dash, and stomp risks waking the kid sleeping in the bed above you.

### Genre

Round-based **arena wave survival** with a **stealth-tension overlay**. Third-person, action-light combat.

### Theme

Stylized "toy horror." Cute toys, soft bedroom moonlight, oversized props, creepy shadows. No gore. Inspired by Toy Story crossed with a horror minigame.

### Target Audience

Roblox 9–16 core demographic. Players who like *The Mimic*, *Doors*, *Piggy*, *Evade*, and short replayable rounds. Mobile-first.

### Target Session Length

- **One round:** 6–8 minutes
- **One sitting:** 2–4 rounds (15–30 minutes)

### Player Fantasy

> "I am a four-inch-tall plastic toy holding a popsicle-stick sword, and a giant kid is asleep in the bed above me. If I make too much noise killing these shadow things, a hand the size of a car is going to grab me."

### Overall Development Goal

Ship one polished vertical slice that is **fun in 60 seconds** and shows the unique "Don't wake the kid" hook clearly enough to be screenshot-worthy and TikTok-clippable.

### Two-Month Prototype Goal (MVP)

A playable single-arena wave-survival round, one playable toy class, one weapon, one enemy type, the Sleep Meter + Freeze mechanic, the Giant Hand boss-finale, a between-wave upgrade screen, and a clean HUD. **No shop, no DataStore polish, no cosmetics, no minigame variety.**

### Final Long-Term Goal (Beyond Prototype)

Toybox After Dark grows into a full Roblox front-page survival horror game with multiple toy classes, multiple bedroom maps (Playroom, Attic, Daycare), the Cursed Toy social-deduction mode, mastery progression, cosmetics-only monetization, and seasonal events.

---

## 2. Genre and Direction Decision

### Comparison Matrix

Score 1 (worst) – 5 (best). Higher is better for the project, except risk columns where lower is better.

| Direction                                 | Feasibility | Fun | Perf Risk | Asset Load | Script Cx | Replay | Content Need | Scope Creep |
| ----------------------------------------- | ----------- | --- | --------- | ---------- | --------- | ------ | ------------ | ----------- |
| 1. Fast-paced arena wave survival         | 5           | 4   | 2 (low)   | 2          | 3         | 4      | 2            | 2 (low)     |
| 2. Wave-based co-op survival (3–6 player) | 4           | 5   | 3         | 3          | 4         | 5      | 3            | 3           |
| 3. Open-world RPG-lite                    | 1           | 3   | 5 (high)  | 5          | 5         | 4      | 5            | 5 (high)    |
| 4. Obby/combat hybrid                     | 4           | 3   | 2         | 3          | 3         | 3      | 4            | 4           |
| 5. **Round-based arena survival + Sleep Meter overlay** *(Toybox After Dark)* | **4** | **5** | **3** | **3** | **4** | **5** | **3** | **3** |
| 6. Multi-minigame party game (original blueprint)              | 2           | 5   | 4         | 5          | 5         | 5      | 5            | 5           |

### Final Direction

**Direction 5 — Round-based arena wave survival with the Sleep Meter / Freeze overlay.**

Why:

- **Direction 1** is the safest skeleton, but a "kill waves of robots in an arena" prototype has zero identity. It blends into 200 other Roblox games.
- **Direction 2** is the same skeleton with co-op. Co-op netcode adds risk and demands a finished feel. Keep solo+optional-co-op.
- **Direction 3** is dead on arrival for a 2-month team.
- **Direction 4** dilutes the combat focus.
- **Direction 6** (the original Toybox After Dark blueprint) is genuinely great long term but cannot be polished in 2 months.

Direction 5 takes the **clean wave-survival skeleton** of #1, adds **co-op as a stretch goal** (#2), and keeps the **identity-defining mechanics** of the original blueprint (Sleep Meter, Freeze, Giant Hand). It is the only option where the prototype both ships *and* feels like Toybox After Dark.

---

## 3. Core Game Pillars

Four pillars. Every design question gets answered by checking it against this list.

### Pillar 1 — Tense Quiet, Loud Panic

- **What it means:** Players spend most of a wave trying to fight efficiently *without* spiking the Sleep Meter. Then the meter spikes and chaos erupts.
- **Affects design:** Every weapon, ability, and enemy has a noise value. Quiet players are rewarded; loud players are punished collectively.
- **Supports:** Sleep Meter, Freeze events, Giant Hand boss, melee-first weapon design, sneak-kill bonuses.
- **Avoids:** Loud-by-default machine guns, infinite-ammo abilities, explosion spam, screen-shake on every hit.

### Pillar 2 — Tiny Toy in a Giant World

- **What it means:** The world is built at 8–10x normal scale relative to the player character. A pencil is a log. A book is a wall.
- **Affects design:** Camera, scale, props, level layout, animations.
- **Supports:** Oversized bedroom map, scale-driven level design, traversal under/around furniture, vertical hiding spots.
- **Avoids:** Realistic human scale, normal-sized doors, generic open-field maps.

### Pillar 3 — One Round, One Story

- **What it means:** Every round must produce a moment a player wants to retell. "We were on wave 4 and Jamie made the meter pop and the hand grabbed him." Sessions are short, climactic, and clip-worthy.
- **Supports:** 5–7 wave structure, end-of-round Loudness Report, dramatic Freeze events, death-cam, replay button.
- **Avoids:** 30-minute rounds, grinding-for-XP loops, anti-climactic game-overs.

### Pillar 4 — Roblox-First Performance

- **What it means:** The game must run at a stable framerate on a mid-tier Android phone. No exception.
- **Supports:** Anchored props, simple collision boxes, server-authoritative simple AI, capped enemy counts, Tween-based motion, capped particle counts.
- **Avoids:** Unanchored physics piles, mesh collision, dozens of dynamic lights, per-frame `GetDescendants()`, client-physics shenanigans.

---

## 4. Core Gameplay Loop

### Moment-to-Moment Loop (every 1–3 seconds)

1. Player sees a Shadow Toy approaching.
2. Player chooses: melee swing (medium noise), dash-strike (low noise but cooldown), or run away (no noise but they advance).
3. Player checks the Sleep Meter at the top of the screen.
4. Player kills the toy → +1 battery, small noise tick.
5. Repeat.

### Round/Wave Loop (every ~60–90 seconds)

1. Wave countdown ("Wave 3 begins in 3…2…1") — players can spend batteries at upgrade pedestals.
2. Wave starts. Shadow Toys spawn from under-bed and closet portals.
3. Players fight. Sleep Meter rises with combat noise.
4. Sleep Meter passes a threshold → Freeze event triggers (3–5 sec hold-still). Anyone moving is grabbed by the Giant Hand and sent to the Laundry Basket escape mini-loop.
5. All toys defeated → wave clear. Batteries awarded based on wave + quietness bonus.
6. Return to step 1 for next wave.

### Session Loop (every 6–8 minutes)

1. Spawn into Bedroom arena (no separate lobby for MVP — straight in).
2. Survive Waves 1–4 (escalating Shadow Toy counts).
3. Wave 5 = **Giant Hand boss finale**.
4. Win or lose screen, Loudness Report, total batteries earned.
5. "Play Again" button → re-enter the same arena with persisted account totals.

### Long-Term Progression Loop (post-MVP)

1. Earn batteries every round.
2. Unlock weapon upgrades and (later) other toy classes.
3. Earn cosmetic skins from a shop (later).
4. Climb mastery levels for the toy class you play (later expansion).

### Why The Loop Is Fun

- **Pacing:** 60-second wave + 15-second upgrade beat = constant micro-decisions.
- **Tension layer:** The Sleep Meter makes a "boring" wave shooter into a stealth-action hybrid.
- **Punishment is theater:** Getting Hand-grabbed isn't an instant death — it's a quick laundry-basket escape mini-game, then back in.
- **Social retell value:** "We were *one swing* from the wave clear and Tom blew it."

### What Keeps Players Returning

1. **Clip-able moments** (Freeze + Hand grab).
2. **Battery progression** toward upgrades.
3. **High score** (highest wave reached).
4. **Future:** new toy classes, new bedrooms, Cursed Toy mode.

---

## 5. Scope Definition

> Strict. The MVP must be small enough to actually finish.

### MVP Must-Have (Weeks 1–6 of the 8-week plan)

- One arena: **The Bedroom**, blocked out with anchored Roblox parts and basic meshes.
- One playable toy class: **Action Figure** (melee + dash). Default Roblox R15 rig, retextured/scaled.
- One weapon: **Popsicle-Stick Sword** (3-hit melee combo, server-authoritative damage).
- One enemy type: **Shadow Toy** (small dark blob with eyes, walks toward nearest player, melee bite).
- Wave system: Waves 1–5, with Wave 5 = Giant Hand boss finale.
- **Sleep Meter** (noise → 4 thresholds → Freeze event).
- **Freeze event** (server tells clients to hold still; movement-checker grabs offenders).
- **Giant Hand** scripted attack (Tweened, telegraphed, sends grabbed players to Laundry Basket).
- **Laundry Basket escape** (10-second button-mash mini-loop, then respawn at arena).
- Battery currency (server-authoritative, per-round only — no DataStore yet).
- **Upgrade pedestal** between waves (3 fixed upgrades: +damage, +health, -noise).
- HUD: health bar, Sleep Meter, wave counter, battery counter.
- Round-end screen: survived/failed, wave reached, batteries earned, Loudness Report.
- Working solo and 2-player co-op (no matchmaking — friends-only via private server).

### Prototype Should-Have (Weeks 7–8 if time)

- Second toy class: **Plushie** (slow but generates 50% less noise; passive stealth bonus).
- Second weapon: **Battery Pistol** (ranged, loud, ammo-limited).
- Second enemy variant: **Squeaker** (small fast enemy that emits a noise burst on death).
- Persistent battery balance via DataStore (basic save/load).
- Polished animations on Action Figure (idle, run, attack combo, dash, hit reaction, death).
- Round-end "Play Again" auto-queue.
- Mobile touch controls for attack and dash buttons.
- Sound pass: 6–10 essential SFX + one ambient bedroom track.

### Later Expansion (Post-Prototype)

- Toy classes: Robot, Jack-in-the-Box, Toy Soldier, Doll, Race Car, Block Creature.
- Multiple minigame round types (Don't Wake the Kid red-light/green-light, Battery Hunt, The Vacuum).
- Cursed Toy social-deduction mode.
- Shop (cosmetic skins, trails, emotes).
- Toy mastery / per-class XP.
- Daily and weekly quests.
- Additional maps (Playroom, Attic, Daycare, Toy Store).
- Seasonal events (Halloween, Christmas, Summer).
- Gamepasses (VIP Toybox, Loadout Slot, Effects Pack).
- Badges and achievements.

### Do Not Build Yet

- Trading or economy between players.
- Pets or follower system.
- Open-world or multi-bedroom traversal.
- Procedural map generation.
- Player-built rooms or UGC.
- Voice chat features.
- Ranked / competitive matchmaking.
- Story mode with cutscenes.
- Anything requiring custom 3D modeling tools the team does not already use.
- Custom character controllers (use Roblox default Humanoid).

---

## 6. Player Experience

### How The Game Should Feel

- **First 10 seconds:** "Wait, I'm tiny. Look at this bedroom. That's a *bed*."
- **First wave:** "Cool, I can swing this. These shadow things are kinda cute."
- **Wave 2 Sleep Meter spike:** "Oh — oh no — STOP MOVING."
- **First Hand grab:** "AAA-HAHAHA WHAT" + clip pasted into Discord.

### Movement Feel

- Default Roblox Humanoid, no custom controller.
- WalkSpeed: 16 (default) — feels right at the toy scale because the world is huge.
- JumpPower: 50 (default).
- Add a **dash** as the class ability (Action Figure): 0.4-second tween, 3-second cooldown, low noise cost.
- No sprint in MVP. Sprint is a noise-balance nightmare and the dash already covers panic-movement.

### Combat Feel

- **Melee 3-hit combo:** quick → quick → big finish. Animation timing 0.18s / 0.18s / 0.35s.
- Hits register **server-side** via short-range raycast/hitbox query on `Activated`.
- Hit-stop: brief 0.05s pause + small camera shake on hit 3.
- Enemy death: ragdoll *off* (perf), Tween scale-to-zero with a small particle puff.

### Camera Feel

- Default Roblox third-person camera.
- FOV bumped to 75 (the toy scale reads better with slightly wider FOV).
- During Freeze: camera locks but allows look-around (to read the room).
- During Hand grab: short cinematic camera (1.2 sec) before laundry basket cut.

### UI Feel

- Dark navy + warm orange toybox accent + red Freeze warning.
- Mobile-first: large buttons, no tiny text.
- Sleep Meter is the **biggest UI element** by a wide margin — it should always be in your peripheral vision.

### Enemy Difficulty

- Wave 1: 4 Shadow Toys, one at a time.
- Wave 2: 6, two at a time.
- Wave 3: 8, two-to-three at a time, slightly faster.
- Wave 4: 12 mixed pacing.
- Wave 5: Giant Hand boss + 6 trickle-spawn Shadow Toys.

Each wave should be **clear-able in ~60–90 seconds** by a competent solo player.

### Progression Pacing

Within a single round: every wave-clear pays out 5–15 batteries. Upgrades cost 5 / 10 / 15. So Wave 1 pays for the first upgrade, Wave 2 the second, etc. Player feels constant forward momentum without grind.

### Reward Feedback

- Battery pickups: small "ka-ching" + +1 number popup.
- Wave clear: gold flash, "WAVE 2 CLEAR" banner, brief slow-mo (0.4 sec).
- Run end: full report screen with the **Loudness Award** ("Quietest Toy: Plushie #4").

### Failure / Retry Experience

- Losing all health → "BROKEN" screen (not "DEAD" — they're toys), 3-second countdown, respawn at lobby pedestal *if any teammate is still alive*. Otherwise round ends.
- Round end → instant "Play Again" button, no wait.

### Multiplayer / Co-op Expectations

- 1–4 player solo or party. No public matchmaking in MVP.
- Co-op shares the Sleep Meter (a teammate's noise affects you — this is the fun!).
- No friendly fire.
- No revives in MVP. Add them as a later balance lever.

---

## 7. World and Map Design

### Map: The Bedroom (single arena)

- **Theme:** A child's messy bedroom at midnight, viewed from the perspective of a four-inch-tall toy. Soft blue moonlight from one window, warm orange glow from a nightlight.
- **Visual style:** Stylized low-poly. Roblox materials (Plastic, Fabric, Wood) doing most of the work. Anchored, no physics piles.
- **Size:** ~400 studs × 400 studs of *playable area*, with the perimeter raised by walls and oversized furniture so the player feels enclosed. The "ceiling" of the room is invisible (skybox-only) for performance.
- **Combat areas:** The Carpet (open central battlefield), The Toy Pile (multi-level cover area), Under-Desk (tight corridor area).
- **Enemy spawn zones:** Under the Bed (south), Inside the Closet (north), Behind the Toy Chest (east). These are tagged `EnemySpawn` via CollectionService.
- **Safe / spawn area:** The Toybox, in the center-west. Round starts here. Players cannot be damaged within 4 studs of the Toybox (grace period only — disabled during waves).
- **Upgrade / shop area:** Three glowing **Upgrade Pedestals** arranged in a triangle around the Toybox. Visible from spawn.
- **Objective area:** The whole carpet — there is no separate objective in MVP. The objective is *survive*.
- **Landmarks:** Bed (north wall, dominant), Desk (east wall), Closet (north corner), Toybox (center spawn), Window (west wall, light source), Nightlight (turns red during Freeze).
- **Traversal paths:** Mostly flat carpet. Players can climb onto a stack of books for a defended high ground (one-way: jump off to descend). Under the desk is a tight chokepoint enemies must funnel through.
- **Verticality:** Light. One raised platform (book stack, ~12 studs up). No multi-floor verticality in MVP.
- **Cover:** Oversized blocks, a Lego pile (decorative — anchored), a teddy bear lying on the carpet (cover and silhouette).
- **Boundaries:** The bed, walls, and closet form the perimeter. Closed-off areas use giant invisible walls to keep players in the playable zone. The space *under* the bed is reserved as the Giant Hand's "rest position" and is non-walkable.
- **Performance limits (for the whole map):**
  - Total parts: < 3,500
  - Unique mesh assets: < 25
  - Dynamic lights: 3 (window, nightlight, toybox glow)
  - PointLights/SpotLights: ≤ 6 total at any time
  - No real-time shadows on small props
  - StreamingEnabled: ON (with `MinRadius=128`, `TargetRadius=384`)
- **Reusable map pieces:** `BlockBig`, `BlockMed`, `BookProp`, `LegoBrick`, `BatteryProp`, `TeddyDecorBig`, `TeddyDecorSmall`. Build as ModuleScripts that return prefab models, or as templates in `ServerStorage/MapPieces`.

### ASCII Top-Down Map

```
+-------------------------------------------------------------+
|                       NORTH WALL                            |
|   +---------+         +-----------+        +------------+   |
|   | CLOSET  |         |    BED    |        |  BOOKSHELF |   |
|   | (spawn) |         | (Hand at  |        |   (cover)  |   |
|   |  zone)  |         |  rest)    |        +------------+   |
|   +----+----+         +-----+-----+                         |
|        |                    |                               |
|     (path)            (under-bed                            |
|                        spawn zone)                          |
|                                                             |
|           +-------------------+                             |
|           |    BOOK STACK     |  <- elevated cover          |
|           |   (high ground)   |                             |
|           +-------------------+                             |
|                                                             |
| W                  +-----------+                          E |
| I                  |  TOYBOX   |   <- player spawn         |
| N    [Pedestal A]  |  + 3      |   [Pedestal B]            |
| D                  | upgrade   |                            |
| O                  | pedestals |                            |
| W                  +-----------+   [Pedestal C]              |
|                                                             |
|              (open carpet — main combat)                    |
|                                                             |
|   +----------+      +------------+       +-------------+    |
|   |  DESK    |      |  TOY PILE  |       |  TOY CHEST  |    |
|   | (under = |      |  (cover    |       |  (enemy     |    |
|   |  tight   |      |   maze)    |       |   spawn)    |    |
|   |  hall)   |      +------------+       +-------------+    |
|   +----------+                                              |
|                       SOUTH WALL                            |
|                  (Laundry Basket portal)                    |
+-------------------------------------------------------------+
```

### Manual vs Scripted Construction

| Element                          | How It's Made                                                                |
| -------------------------------- | ---------------------------------------------------------------------------- |
| Bedroom geometry (walls, floor)  | **Manually** in Studio. Anchored Parts, basic materials.                     |
| Furniture (bed, desk, shelf)     | **Manually** in Studio from a small kit of MeshParts.                        |
| Enemy spawn zones                | Manual placeholder Parts, **tagged** `EnemySpawn` via CollectionService.     |
| Player spawn (Toybox)            | Manual Part tagged `PlayerSpawn`.                                            |
| Upgrade pedestals                | Manual Models tagged `UpgradePedestal`. ProximityPrompts attached.           |
| Wave logic, enemy spawning       | **Scripted** server-side; reads tagged spawn zones at runtime.               |
| Sleep Meter                      | **Scripted** server-side state, replicated via RemoteEvent.                  |
| Giant Hand                       | **Scripted** server-side, Tween-based. Visual model in `ServerStorage`.      |
| Lighting baseline (sky, ambient) | **Manual** in `Lighting`. ColorCorrection Effect tweened by `ClientFXService`. |
| Nightlight color (Freeze)        | Scripted via Tween from green → red on Freeze.                               |

### CollectionService Tags Used

| Tag                | Object Type     | Used By                        |
| ------------------ | --------------- | ------------------------------ |
| `PlayerSpawn`      | Part            | `RoundService.SpawnPlayers`    |
| `EnemySpawn`       | Part            | `WaveService`                  |
| `UpgradePedestal`  | Model           | `UpgradeService`               |
| `LaundryBasket`    | Part            | `PunishService`                |
| `NoiseProp`        | Part            | `NoiseService` (squeaky toys)  |
| `NightlightLight`  | PointLight      | `ClientFXService`              |
| `HandRestPoint`    | Attachment      | `HandService`                  |
| `HandTargetPoint`  | Attachment      | `HandService` (where it grabs) |

### What Should Be Simple Parts vs Meshes

- **Simple Parts:** Walls, floor, ceiling, toybox, book stack, blocks, ramp colliders, pedestals.
- **Meshes:** Bed (one mesh), desk (one mesh), teddy bear, plushie pile decor, the player toy character.
- **Avoid:** Mesh collision on anything decorative. Decorative meshes get a simple invisible Part collider.

### Asset Needs (summary; full list in §16)

- 1 player toy model (Action Figure)
- 1 enemy model (Shadow Toy)
- 1 boss prop (Giant Hand)
- ~10 furniture / prop meshes
- ~15 SFX
- 1 ambient music loop
- ~12 UI icons



---

## 8. Roblox Studio Hierarchy

This is the **Studio runtime layout** the game will produce — what the developer should expect to see in the Explorer panel during play. Most of this is generated by Rojo from the source tree in §9; some pieces (the map) are built manually in Studio.

```
Workspace
├── Map
│   ├── Bedroom            (Model, anchored)
│   │   ├── Floor
│   │   ├── Walls
│   │   ├── Bed
│   │   ├── Desk
│   │   ├── Closet
│   │   ├── Toybox
│   │   ├── BookStack
│   │   ├── ToyPile
│   │   └── DecorProps
│   ├── Spawns             (Folder)
│   │   └── ToyboxSpawn    (Part, tagged "PlayerSpawn")
│   ├── EnemySpawns        (Folder)
│   │   ├── UnderBedSpawn  (Part, tagged "EnemySpawn")
│   │   ├── ClosetSpawn    (Part, tagged "EnemySpawn")
│   │   └── ToyChestSpawn  (Part, tagged "EnemySpawn")
│   ├── Interactables      (Folder)
│   │   ├── PedestalA      (Model, tagged "UpgradePedestal")
│   │   ├── PedestalB      (Model, tagged "UpgradePedestal")
│   │   └── PedestalC      (Model, tagged "UpgradePedestal")
│   ├── PunishZones        (Folder)
│   │   └── LaundryBasket  (Part, tagged "LaundryBasket")
│   ├── Boundaries         (Folder, invisible walls)
│   ├── HandRig            (Model, the Giant Hand visual)
│   ├── VFX                (Folder, runtime particle parents)
│   └── Debug              (Folder, hidden in production)
│
├── Camera
└── Terrain                (empty — we use Parts for everything)

ReplicatedStorage
├── Shared                 (ModuleScripts shared by client + server)
│   ├── Config
│   ├── Types
│   ├── Util
│   └── State              (read-only state-broadcast helpers)
├── Remotes                (Folder; populated at boot by Network bootstrapper)
│   ├── Combat             (Folder of RemoteEvents/RemoteFunctions)
│   ├── Round
│   ├── Upgrade
│   └── UI
└── Assets                 (Folder of replicated visual assets ONLY)
    ├── ParticleTemplates
    ├── SoundTemplates
    └── UITemplates

ServerScriptService
└── Server
    ├── Bootstrap.server.lua    (single entry point — starts all services)
    ├── Services               (one ModuleScript per service)
    ├── Combat
    ├── NPC
    ├── Rounds
    ├── Rewards
    └── Data

ServerStorage
├── EnemyTemplates          (Models cloned at runtime)
│   └── ShadowToy
├── WeaponTemplates
│   └── PopsicleStickSword
├── BossTemplates
│   └── GiantHand
└── MapPieces               (reusable Models if used)

StarterPlayer
├── StarterPlayerScripts    (LocalScripts auto-run for each player)
│   └── Client
│       ├── Bootstrap.client.lua
│       ├── Controllers
│       ├── Input
│       ├── Camera
│       ├── UI
│       └── Movement
└── StarterCharacterScripts (empty in MVP — we don't override character)

StarterGui
└── MainUI                  (ScreenGui)
    ├── HUD
    │   ├── HealthBar
    │   ├── SleepMeter
    │   ├── WaveCounter
    │   ├── BatteryCounter
    │   └── AbilityButton
    ├── FreezeOverlay       (hidden by default)
    ├── UpgradeScreen       (hidden, shown between waves)
    ├── RoundEndScreen      (hidden)
    └── DebugOverlay        (dev only)

Lighting
└── ColorCorrection         (one Effect, controlled by ClientFXService)

SoundService
├── MusicGroup
├── SFXGroup
└── UIGroup

ReplicatedFirst             (loading screen only)
└── LoadingScreen.client.lua
```

### What Belongs Where (and What Does Not)

| Service / Folder              | Belongs Here                                                                  | Does NOT Belong Here                                                       | Used By                                  | Manual or Rojo                          |
| ----------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------- | --------------------------------------- |
| `Workspace.Map`               | The static, anchored bedroom geometry and tagged interactable Parts/Models    | Scripts. Unanchored physics. Enemy templates (those live in ServerStorage) | Map artist, `WaveService`, `RoundService` | **Manual** in Studio, kept as `.rbxm`   |
| `Workspace.HandRig`           | The Giant Hand visual rig (Model with PrimaryPart, Tween-driven)              | The hand's logic — that lives in `HandService`                              | `HandService`                             | Manual model, scripted control          |
| `Workspace.VFX`               | Runtime-cloned particle parents that the client cleans up                     | Persistent decoration                                                      | `ClientFXService`                         | Created at runtime                      |
| `ReplicatedStorage.Shared`    | ModuleScripts both sides import: configs, types, pure utility, network helper | Service logic. Anything with side effects on require()                     | Almost every script                       | **Rojo**                                |
| `ReplicatedStorage.Remotes`   | RemoteEvents + RemoteFunctions, organized in subfolders by domain             | ModuleScripts                                                              | Both sides                                | **Created by `Network.lua` at boot**   |
| `ReplicatedStorage.Assets`    | Visual templates that the client clones (particles, sounds, UI prefabs)       | Code. Anything with private state                                          | `ClientFXService`, UI controllers         | **Rojo** (mix of `.rbxm` + Lua)         |
| `ServerScriptService.Server`  | All server gameplay logic                                                     | UI. Things players replicate                                                | All server systems                        | **Rojo**                                |
| `ServerStorage`               | Templates cloned by the server (enemies, weapons, the hand)                   | Configs (those go in Shared)                                               | `WaveService`, `CombatService`, `HandService` | **Rojo + `.rbxm` for models**     |
| `StarterPlayer.StarterPlayerScripts.Client` | All client gameplay code: input, camera tweaks, UI controllers      | Server logic. Reward/currency authority                                     | All client systems                        | **Rojo**                                |
| `StarterGui.MainUI`           | The single ScreenGui that holds all gameplay UI                                | Pre-game lobby UI (we don't have a separate lobby in MVP)                  | UI controllers                            | **Rojo** (built from `.rbxmx` + scripts) |
| `Lighting`                    | Default scene lighting + 1 ColorCorrection effect                              | Per-wave lighting changes baked in (do those at runtime)                    | `ClientFXService`                         | **Manual** (lighting properties)        |
| `SoundService`                | SoundGroups for mixing                                                         | Individual Sound instances (those live with their owners)                   | `SoundController`                         | **Manual** (groups), Rojo for properties |
| `ReplicatedFirst`             | Only the loading screen LocalScript and minimal assets                         | Anything heavy                                                              | `LoadingScreen`                            | **Rojo**                                |

---

## 9. Rojo File Structure

### Full Source Tree

```
toybox-after-dark/
├── default.project.json
├── .gitignore
├── README.md
├── docs/
│   └── PROJECT_BLUEPRINT.md         (this file)
├── assets/
│   ├── map/
│   │   └── Bedroom.rbxm             (manually exported from Studio)
│   ├── characters/
│   │   ├── ActionFigure.rbxm
│   │   └── ShadowToy.rbxm
│   ├── boss/
│   │   └── GiantHand.rbxm
│   ├── ui/
│   │   ├── MainUI.rbxmx
│   │   └── icons/                   (PNG references, uploaded to Roblox)
│   └── audio/
│       └── audio_ids.lua            (table of Roblox audio asset IDs)
└── src/
    ├── ReplicatedStorage/
    │   ├── Shared/
    │   │   ├── init.meta.json       (folder marker)
    │   │   ├── Config/
    │   │   │   ├── GameConfig.lua
    │   │   │   ├── WaveConfig.lua
    │   │   │   ├── EnemyConfig.lua
    │   │   │   ├── WeaponConfig.lua
    │   │   │   ├── NoiseConfig.lua
    │   │   │   ├── SleepMeterConfig.lua
    │   │   │   ├── UpgradeConfig.lua
    │   │   │   └── HandConfig.lua
    │   │   ├── Types/
    │   │   │   ├── PlayerState.lua
    │   │   │   ├── RoundState.lua
    │   │   │   └── EnemyState.lua
    │   │   ├── Util/
    │   │   │   ├── Signal.lua
    │   │   │   ├── Maid.lua
    │   │   │   ├── Tagging.lua      (CollectionService helpers)
    │   │   │   ├── RateLimit.lua
    │   │   │   ├── TweenHelper.lua
    │   │   │   └── Logger.lua
    │   │   └── Network/
    │   │       └── Network.lua      (creates+returns Remotes folders)
    │   └── Assets/
    │       ├── ParticleTemplates.rbxmx
    │       ├── SoundTemplates.rbxmx
    │       └── UITemplates.rbxmx
    ├── ServerScriptService/
    │   └── Server/
    │       ├── Bootstrap.server.lua
    │       ├── Services/
    │       │   ├── RoundService.lua
    │       │   ├── WaveService.lua
    │       │   ├── NoiseService.lua       (server side of Sleep Meter)
    │       │   ├── HandService.lua        (Giant Hand boss)
    │       │   ├── PunishService.lua      (Laundry Basket loop)
    │       │   ├── UpgradeService.lua
    │       │   ├── RewardService.lua
    │       │   └── PlayerStateService.lua
    │       ├── Combat/
    │       │   ├── CombatService.lua      (validates attacks)
    │       │   ├── DamageService.lua      (applies damage)
    │       │   └── HitboxQuery.lua        (server raycast helpers)
    │       ├── NPC/
    │       │   ├── EnemyController.lua    (per-enemy script-less controller)
    │       │   ├── ShadowToyAI.lua        (state machine)
    │       │   └── PathHelper.lua         (PathfindingService wrapper)
    │       ├── Rounds/
    │       │   └── RoundStateMachine.lua
    │       ├── Rewards/
    │       │   └── BatteryLedger.lua      (in-memory only for MVP)
    │       └── Data/
    │           └── PlayerData.lua         (stub for MVP, real DataStore in Should-Have)
    ├── ServerStorage/
    │   ├── EnemyTemplates/
    │   │   └── ShadowToy.rbxm
    │   ├── WeaponTemplates/
    │   │   └── PopsicleStickSword.rbxm
    │   ├── BossTemplates/
    │   │   └── GiantHand.rbxm
    │   └── MapPieces/
    │       └── BlockKit.rbxm
    ├── StarterPlayer/
    │   └── StarterPlayerScripts/
    │       └── Client/
    │           ├── Bootstrap.client.lua
    │           ├── Controllers/
    │           │   ├── HUDController.lua
    │           │   ├── SleepMeterController.lua
    │           │   ├── FreezeController.lua
    │           │   ├── UpgradeUIController.lua
    │           │   ├── RoundEndController.lua
    │           │   └── PunishUIController.lua
    │           ├── Input/
    │           │   ├── InputBinder.lua
    │           │   └── MobileButtons.lua
    │           ├── Camera/
    │           │   └── CameraEffects.lua  (FOV + shake + Hand cinematic)
    │           ├── UI/
    │           │   └── UIBuilder.lua      (clones from Assets/UITemplates)
    │           ├── Movement/
    │           │   └── DashController.lua
    │           ├── FX/
    │           │   ├── ClientFXService.lua
    │           │   └── SoundController.lua
    │           └── Combat/
    │               └── ClientCombat.lua   (visual swing only — no damage)
    ├── StarterGui/
    │   └── MainUI/                        (or built from UITemplates + UIBuilder)
    │       └── init.client.lua            (just to keep the folder)
    ├── ReplicatedFirst/
    │   └── LoadingScreen.client.lua
    └── Workspace/
        ├── Map.model.json                 (placeholder; real map imported from .rbxm)
        ├── Lighting.meta.json
        └── SoundService.meta.json
```

### `default.project.json`

```json
{
  "name": "ToyboxAfterDark",
  "tree": {
    "$className": "DataModel",

    "ReplicatedStorage": {
      "$className": "ReplicatedStorage",
      "Shared": {
        "$path": "src/ReplicatedStorage/Shared"
      },
      "Assets": {
        "$path": "src/ReplicatedStorage/Assets"
      }
    },

    "ServerScriptService": {
      "$className": "ServerScriptService",
      "Server": {
        "$path": "src/ServerScriptService/Server"
      }
    },

    "ServerStorage": {
      "$className": "ServerStorage",
      "$path": "src/ServerStorage"
    },

    "StarterPlayer": {
      "$className": "StarterPlayer",
      "StarterPlayerScripts": {
        "$className": "StarterPlayerScripts",
        "Client": {
          "$path": "src/StarterPlayer/StarterPlayerScripts/Client"
        }
      },
      "StarterCharacterScripts": {
        "$className": "StarterCharacterScripts"
      }
    },

    "StarterGui": {
      "$className": "StarterGui",
      "$path": "src/StarterGui"
    },

    "ReplicatedFirst": {
      "$className": "ReplicatedFirst",
      "$path": "src/ReplicatedFirst"
    },

    "Workspace": {
      "$className": "Workspace",
      "$properties": {
        "StreamingEnabled": true,
        "StreamingMinRadius": 128,
        "StreamingTargetRadius": 384
      }
    },

    "Lighting": {
      "$className": "Lighting",
      "$properties": {
        "Ambient": [60, 60, 80],
        "Brightness": 1,
        "ClockTime": 0,
        "FogEnd": 800
      }
    },

    "SoundService": {
      "$className": "SoundService",
      "$properties": {
        "RespectFilteringEnabled": true
      }
    }
  }
}
```

### Folder Responsibilities

| Folder                                  | Belongs Here                                                                | Does NOT Belong Here                              | Depended On By                          |
| --------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------- | --------------------------------------- |
| `Shared/Config/`                        | Plain Lua return-tables of numbers, strings, enums                          | Functions with side effects, requires of services | All services and controllers            |
| `Shared/Types/`                         | Type aliases, Luau type exports, default state shapes                       | Logic                                             | Services, controllers                   |
| `Shared/Util/`                          | Pure stateless helpers (Signal, Maid, RateLimit, Tagging, Logger)           | Game-specific logic                               | All systems                             |
| `Shared/Network/`                       | Single `Network.lua` that creates Remotes hierarchy                         | The actual remotes (those are Roblox instances)   | `Bootstrap.server`, all services        |
| `ServerScriptService/Server/Services/`  | High-level domain services: rounds, waves, noise, hand, upgrades, rewards   | Combat math, UI                                   | `Bootstrap.server`                      |
| `ServerScriptService/Server/Combat/`    | Damage calculation, hitbox queries                                          | Animation                                          | `RoundService`, `WaveService`           |
| `ServerScriptService/Server/NPC/`       | Enemy AI state machines, pathfinding wrappers                               | Player input                                       | `WaveService`                           |
| `ServerScriptService/Server/Rounds/`    | The round state machine                                                     | Wave-spawn details                                 | `RoundService`                          |
| `ServerScriptService/Server/Rewards/`   | Battery ledger (server-only)                                                | DataStore writes (those go in `Data/`)             | `WaveService`, `RoundService`, `UpgradeService` |
| `ServerScriptService/Server/Data/`      | Player save/load (stub in MVP)                                              | Live gameplay state                                | `RewardService`                         |
| `ServerStorage/EnemyTemplates/`         | Pre-built enemy Models                                                       | Scripts                                            | `WaveService` clones from here          |
| `StarterPlayerScripts/Client/Controllers/` | Per-screen UI controllers; one per UI element                            | Server logic                                       | `Bootstrap.client`                      |
| `StarterPlayerScripts/Client/Input/`    | Input binding and mobile button creation                                    | UI rendering                                       | `DashController`, `ClientCombat`        |
| `StarterPlayerScripts/Client/Camera/`   | Camera effects, FOV, shake, cinematic                                       | UI                                                 | Round events, Hand events                |
| `StarterPlayerScripts/Client/Movement/` | Dash visual + cooldown UI                                                   | Damage logic                                       | `DashController`                        |
| `StarterPlayerScripts/Client/FX/`       | Particle and sound playback (cloned from Assets)                            | Persistent state                                   | All client controllers                   |
| `StarterPlayerScripts/Client/Combat/`   | Animation playback for the swing — visual only                              | Damage authority                                   | `InputBinder`                           |

---

## 10. File Responsibility Matrix

Every important file in the MVP, with its job and rules. Tables below cover **server**, **client**, and **shared**.

### Server Files

| File path                                                | Type          | Runs on | Responsibility                                                              | Talks to                                                                | Should NOT do                                  | Phase |
| -------------------------------------------------------- | ------------- | ------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------- | ----- |
| `src/.../Server/Bootstrap.server.lua`                    | Script        | Server  | Single entry point; requires every service in correct order                  | Every service `init()`                                                  | Contain gameplay logic                         | MVP   |
| `src/.../Server/Services/RoundService.lua`               | ModuleScript  | Server  | Owns the round state machine: Lobby → Wave → Upgrade → End                   | `WaveService`, `NoiseService`, `RewardService`, `Round` remotes          | Spawn enemies directly                         | MVP   |
| `src/.../Server/Services/WaveService.lua`                | ModuleScript  | Server  | Spawns enemies for the active wave; tracks alive count                       | `EnemyConfig`, `WaveConfig`, `EnemyController`, `RoundService`           | Read player input                              | MVP   |
| `src/.../Server/Services/NoiseService.lua`               | ModuleScript  | Server  | Owns the Sleep Meter value; raises Freeze events at thresholds               | `NoiseConfig`, `SleepMeterConfig`, `Round` remotes, `HandService`        | Run on the client                              | MVP   |
| `src/.../Server/Services/HandService.lua`                | ModuleScript  | Server  | Telegraphs and Tweens the Giant Hand; resolves grabs                         | `NoiseService`, `PunishService`, `Combat` remotes                       | Use physics constraints                        | MVP   |
| `src/.../Server/Services/PunishService.lua`              | ModuleScript  | Server  | Manages Laundry Basket escape loop                                           | `Combat` remotes, `RoundService`                                         | Award batteries                                 | MVP   |
| `src/.../Server/Services/UpgradeService.lua`             | ModuleScript  | Server  | Sells upgrades at pedestals; mutates `PlayerStateService`                    | `UpgradeConfig`, `PlayerStateService`, `RewardService`                  | Trust client price/level                       | MVP   |
| `src/.../Server/Services/RewardService.lua`              | ModuleScript  | Server  | Server-authoritative battery awards                                          | `BatteryLedger`, `WaveService`, `RoundService`                          | Persist data (use `Data/PlayerData`)            | MVP   |
| `src/.../Server/Services/PlayerStateService.lua`         | ModuleScript  | Server  | Per-player live state (HP, batteries, upgrades, dash CD)                     | `Round` remotes (broadcasts state)                                      | Save data                                       | MVP   |
| `src/.../Server/Combat/CombatService.lua`                | ModuleScript  | Server  | Validates attack remote: range, cooldown, animation phase                    | `WeaponConfig`, `DamageService`, `NoiseService`                         | Read raw UI state                              | MVP   |
| `src/.../Server/Combat/DamageService.lua`                | ModuleScript  | Server  | Applies damage to Humanoids; emits death events                               | `PlayerStateService`, enemy AI                                          | Decide whether to deal damage                  | MVP   |
| `src/.../Server/Combat/HitboxQuery.lua`                  | ModuleScript  | Server  | Spatial queries (OverlapParams) for melee swings                             | `Workspace`                                                              | Apply damage directly                           | MVP   |
| `src/.../Server/NPC/EnemyController.lua`                 | ModuleScript  | Server  | Generic alive/AI ticker; one Heartbeat connection for all enemies             | `ShadowToyAI`, `DamageService`                                          | Per-enemy `while true` loops                    | MVP   |
| `src/.../Server/NPC/ShadowToyAI.lua`                     | ModuleScript  | Server  | State machine for Shadow Toy: Idle → Chase → Attack → Dead                    | `PathHelper`, `DamageService`, `NoiseService`                           | Make every decision per frame                   | MVP   |
| `src/.../Server/NPC/PathHelper.lua`                      | ModuleScript  | Server  | Wrapper around PathfindingService; throttles repaths                          | `PathfindingService`                                                     | Repath every frame                              | MVP   |
| `src/.../Server/Rounds/RoundStateMachine.lua`            | ModuleScript  | Server  | Pure state machine helper used by `RoundService`                              | (none — it's a class)                                                   | Touch Roblox services                           | MVP   |
| `src/.../Server/Rewards/BatteryLedger.lua`               | ModuleScript  | Server  | In-memory `{[userId] = batteries}` for MVP                                    | `RewardService`                                                          | Persist anywhere                                | MVP   |
| `src/.../Server/Data/PlayerData.lua`                     | ModuleScript  | Server  | DataStore wrapper. **Stub in MVP — returns defaults.** Real impl in Should-Have | `BatteryLedger` (later), `PlayerStateService` (later)                  | Block round start on failure                   | Should |

### Client Files

| File path                                                | Type          | Runs on | Responsibility                                                              | Talks to                                                | Should NOT do                                  | Phase |
| -------------------------------------------------------- | ------------- | ------- | --------------------------------------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------- | ----- |
| `src/.../Client/Bootstrap.client.lua`                    | LocalScript   | Client  | Entry point; waits for Remotes; starts every controller                      | All client controllers                                  | Run gameplay logic itself                       | MVP   |
| `src/.../Client/Controllers/HUDController.lua`           | ModuleScript  | Client  | Owns HUD root; routes per-element updates                                    | UI element controllers, `Round`/`UI` remotes            | Compute reward amounts                          | MVP   |
| `src/.../Client/Controllers/SleepMeterController.lua`    | ModuleScript  | Client  | Renders Sleep Meter from server-broadcast value                              | `Round` remotes, HUD                                    | Decide noise values                             | MVP   |
| `src/.../Client/Controllers/FreezeController.lua`        | ModuleScript  | Client  | Plays the red FREEZE overlay + audio sting                                   | `Round` remotes, `CameraEffects`                        | Detect movement (server does that)              | MVP   |
| `src/.../Client/Controllers/UpgradeUIController.lua`     | ModuleScript  | Client  | Shows upgrade screen between waves; sends purchase request                   | `Upgrade` remote                                        | Apply upgrade locally                           | MVP   |
| `src/.../Client/Controllers/RoundEndController.lua`      | ModuleScript  | Client  | Round-end report screen + Play Again button                                  | `Round` remotes                                         | Award batteries                                 | MVP   |
| `src/.../Client/Controllers/PunishUIController.lua`      | ModuleScript  | Client  | Laundry-basket button-mash UI                                                | `Combat` remotes (`PunishProgress`)                     | Decide success                                  | MVP   |
| `src/.../Client/Input/InputBinder.lua`                   | ModuleScript  | Client  | Maps PC + mobile inputs to actions; emits Signals                            | `MobileButtons`, all input-using controllers            | Talk to server directly                         | MVP   |
| `src/.../Client/Input/MobileButtons.lua`                 | ModuleScript  | Client  | Builds touch buttons for Attack / Dash / Interact                            | `InputBinder`                                            | Render HUD                                      | MVP   |
| `src/.../Client/Camera/CameraEffects.lua`                | ModuleScript  | Client  | FOV bump, hit shake, Hand cinematic                                          | `Round` and `Combat` remotes                            | Replace default camera                          | MVP   |
| `src/.../Client/Movement/DashController.lua`             | ModuleScript  | Client  | Dash input → fires `RequestDash` remote → plays local visual                | `Combat` remote `RequestDash`, `InputBinder`            | Move the character on the server                | MVP   |
| `src/.../Client/Combat/ClientCombat.lua`                 | ModuleScript  | Client  | Plays attack animation + swing FX. Fires `RequestAttack`                     | `Combat` remote, animation cache                        | Decide hits                                     | MVP   |
| `src/.../Client/FX/ClientFXService.lua`                  | ModuleScript  | Client  | Spawns particles from `Assets`; cleans them up                               | Round/Combat remotes                                    | Persist effects                                 | MVP   |
| `src/.../Client/FX/SoundController.lua`                  | ModuleScript  | Client  | Plays SFX/music; routes to SoundGroups                                       | `Round`/`Combat` remotes                                | Live-mix music                                  | MVP   |
| `src/.../Client/UI/UIBuilder.lua`                        | ModuleScript  | Client  | Clones UI templates into StarterGui at runtime                               | `Assets/UITemplates`                                    | Hold UI state                                   | MVP   |

### Shared Files

| File path                                                | Type          | Runs on  | Responsibility                                              | Talks to        | Should NOT do                  | Phase |
| -------------------------------------------------------- | ------------- | -------- | ----------------------------------------------------------- | --------------- | ------------------------------ | ----- |
| `src/.../Shared/Config/GameConfig.lua`                   | ModuleScript  | Both     | Top-level constants (player count caps, round time)         | —               | Have functions                 | MVP   |
| `src/.../Shared/Config/WaveConfig.lua`                   | ModuleScript  | Both     | Per-wave enemy counts, types, pacing                        | —               | Reference Roblox instances     | MVP   |
| `src/.../Shared/Config/EnemyConfig.lua`                  | ModuleScript  | Both     | Per-enemy HP, speed, damage, noise-on-death                 | —               | —                              | MVP   |
| `src/.../Shared/Config/WeaponConfig.lua`                 | ModuleScript  | Both     | Per-weapon damage, cooldown, range, noise per swing         | —               | —                              | MVP   |
| `src/.../Shared/Config/NoiseConfig.lua`                  | ModuleScript  | Both     | Numeric noise values for every action                       | —               | —                              | MVP   |
| `src/.../Shared/Config/SleepMeterConfig.lua`             | ModuleScript  | Both     | Thresholds, decay rate, freeze duration                     | —               | —                              | MVP   |
| `src/.../Shared/Config/UpgradeConfig.lua`                | ModuleScript  | Both     | Upgrade list, prices, levels                                | —               | —                              | MVP   |
| `src/.../Shared/Config/HandConfig.lua`                   | ModuleScript  | Both     | Hand telegraph time, sweep speed, grab radius               | —               | —                              | MVP   |
| `src/.../Shared/Types/PlayerState.lua`                   | ModuleScript  | Both     | Default per-player state shape; used for replication        | —               | —                              | MVP   |
| `src/.../Shared/Types/RoundState.lua`                    | ModuleScript  | Both     | Phases enum, default round state                            | —               | —                              | MVP   |
| `src/.../Shared/Util/Signal.lua`                         | ModuleScript  | Both     | Lightweight observer pattern (Sleitnick-style or roll-own)  | —               | —                              | MVP   |
| `src/.../Shared/Util/Maid.lua`                           | ModuleScript  | Both     | Cleanup container for connections                           | —               | —                              | MVP   |
| `src/.../Shared/Util/Tagging.lua`                        | ModuleScript  | Both     | CollectionService helpers                                   | CollectionService | —                            | MVP   |
| `src/.../Shared/Util/RateLimit.lua`                      | ModuleScript  | Both     | Per-player token-bucket rate limiter                        | —               | —                              | MVP   |
| `src/.../Shared/Util/TweenHelper.lua`                    | ModuleScript  | Both     | Common TweenInfo presets                                    | TweenService     | —                              | MVP   |
| `src/.../Shared/Util/Logger.lua`                         | ModuleScript  | Both     | One-line tagged logger                                      | —               | Print spam in production       | MVP   |
| `src/.../Shared/Network/Network.lua`                     | ModuleScript  | Both     | Single source of truth for remote names + creation order    | RemoteEvent/Function | —                          | MVP   |

---

## 11. System Architecture

Below: every system, its purpose, server/client split, dependencies, files, and MVP vs later. Read this as a service catalog.

### 11.1 GameState System

- **Purpose:** Central authority on what phase the game is in (`Lobby`, `Prep`, `Wave`, `BetweenWaves`, `Boss`, `RoundEnd`).
- **Server:** Owns the state, broadcasts changes via `RoundStateChanged` remote.
- **Client:** Subscribes, drives UI transitions.
- **Shared:** `Types/RoundState.lua`, `Config/GameConfig.lua`.
- **Input:** Time elapsed, wave-cleared signal from `WaveService`, all-players-down signal from `PlayerStateService`.
- **Output:** `RoundStateChanged(phase, payload)` to all clients.
- **Dependencies:** `WaveService`, `RewardService`, `NoiseService`.
- **Files:** `RoundService.lua`, `Rounds/RoundStateMachine.lua`.
- **Main events:** Phase enter/exit hooks for each service.
- **Edge cases:** Last player leaves → reset to Lobby. Player joins mid-round → spectator state.
- **MVP:** Lobby → Wave → BetweenWaves → Boss → RoundEnd. Single arena, no map vote.
- **Later:** Multi-map vote, intermission lobby, queue system.

### 11.2 Round / Wave System

- **Purpose:** Spawn the right enemies at the right time for the active wave.
- **Server:** Reads `WaveConfig`, clones from `ServerStorage/EnemyTemplates`, parents into `Workspace`, hands the model to `EnemyController`.
- **Client:** Just renders count via HUD.
- **Shared:** `WaveConfig.lua`.
- **Input:** `RoundService` calls `WaveService:StartWave(n)`.
- **Output:** Per-wave `WaveStarted`/`WaveCleared` signals.
- **Dependencies:** `EnemyController`, `RoundService`, `Tagging` (for spawn points).
- **Files:** `WaveService.lua`, `EnemyController.lua`, `ShadowToyAI.lua`, `PathHelper.lua`.
- **Main events:** `WaveStarted(waveNum, enemyCount)`, `WaveCleared(waveNum, batteriesAwarded)`.
- **Edge cases:** Player dies mid-wave → wave keeps going for living players. Enemy stuck → 10-second alive-no-progress timeout despawns it.
- **MVP:** 5 waves hardcoded in config.
- **Later:** Endless mode, randomized waves, modifier rolls.

### 11.3 PlayerData System

- **Purpose:** Hold per-player live state (HP, batteries, dash cooldown timestamp, owned upgrades).
- **Server:** `PlayerStateService` holds `{[player] = state}`. Broadcasts changes to that one client.
- **Client:** Receives `PlayerStateUpdated` partial diffs.
- **Shared:** `Types/PlayerState.lua`.
- **Input:** Player joining, damage events, reward events, upgrade purchases.
- **Output:** Replicated state.
- **Dependencies:** `RewardService`, `UpgradeService`, `DamageService`.
- **Files:** `PlayerStateService.lua`.
- **Main events:** `PlayerStateUpdated(diff)`.
- **Edge cases:** Player leaves mid-round → state cleaned up via `Maid`.
- **MVP:** Round-only (resets on round end).
- **Later:** Persisted to DataStore.

### 11.4 Movement System

- **Purpose:** Player traversal (default Humanoid + dash).
- **Server:** Validates `RequestDash` remote: cooldown gate, applies brief AssemblyLinearVelocity, rate-limits.
- **Client:** Plays the dash visual; sends remote.
- **Shared:** Dash config in `WeaponConfig` or `GameConfig`.
- **Files:** `DashController.lua` (client), `CombatService.lua` (server-side dash handling).
- **Edge cases:** Dash during Freeze → server rejects. Dash off the map → invisible boundary catches.
- **MVP:** Default Humanoid + dash.
- **Later:** Per-class movement abilities.

### 11.5 Combat System

- **Purpose:** Apply damage to enemies and players.
- **Server:** `CombatService` gates the attack remote (cooldown, range, anim phase). On valid swing, calls `HitboxQuery` for targets, then `DamageService:Apply`.
- **Client:** Plays animation + visual swing arc. Fires `RequestAttack` with the **swing index** (1/2/3 of combo) and **timestamp**, NOT damage or targets.
- **Shared:** `WeaponConfig.lua`.
- **Files:** `ClientCombat.lua`, `CombatService.lua`, `DamageService.lua`, `HitboxQuery.lua`.
- **Edge cases:** Lag → server uses its own time, not the client timestamp. Multi-hit on same target → tracked per-swing.
- **MVP:** One weapon (Popsicle-Stick Sword), 3-hit combo, no parry.
- **Later:** Block, parry, ranged weapon, weapon swap.

### 11.6 Weapon / Ability System

- **Purpose:** Define weapon stats and special moves.
- **Server:** Reads `WeaponConfig`. Owns ability-cooldown state.
- **Client:** Reads same config (read-only) for UI hints (cooldown clock).
- **Files:** `WeaponConfig.lua`, ability handling lives in `CombatService`.
- **MVP:** Sword + Dash only.
- **Later:** Per-class kit (Plushie's `Soft Hide`, Robot's `Scan Pulse`).

### 11.7 Damage / Health System

- **Purpose:** Single chokepoint for HP changes.
- **Server:** `DamageService:Apply(target, amount, source)`. Emits `OnDamage` and `OnDeath`.
- **Files:** `DamageService.lua`, `PlayerStateService.lua`.
- **Edge cases:** Damage during invulnerability window after a Hand-grab → ignored. Self-damage from boss → allowed.
- **MVP:** Player + ShadowToy + Hand can take damage.

### 11.8 NPC AI System

- **Purpose:** Drive Shadow Toy behavior cheaply.
- **Server:** **Single Heartbeat tick** in `EnemyController` walks all alive enemies through their state machines (no per-enemy script). Repaths throttled to once per 0.5s per enemy.
- **States:** `Idle` → `Chase` → `Attack` → `Recovery` → `Dead`.
- **Files:** `EnemyController.lua`, `ShadowToyAI.lua`, `PathHelper.lua`.
- **Edge cases:** Path fails (player on book stack) → fallback straight-line move toward last known position. Stuck > 3s → repath.
- **MVP:** ShadowToy only.
- **Later:** Squeaker (fast), Toy Soldier (ranged), Doll (slow heavy).

### 11.9 Enemy Spawning System

- **Purpose:** Place enemies in the world per wave.
- **Server:** `WaveService` reads `EnemySpawn`-tagged Parts and clones from `ServerStorage`.
- **Files:** `WaveService.lua`.
- **MVP:** Round-robin across the 3 spawn zones.
- **Later:** Director-style adaptive spawning.

### 11.10 Sleep Meter / Noise System  *(SIGNATURE SYSTEM)*

- **Purpose:** Track total noise; trigger Freeze/Hand events.
- **Server:** `NoiseService` holds a single float `noise` (0–100). All gameplay events that make noise call `NoiseService:Add(amount, source)`. Decays at 1.5/sec when below 60. Crosses thresholds → emits `NoiseThresholdHit(level)`.
- **Client:** `SleepMeterController` reads broadcast value at 5 Hz and lerps the bar.
- **Shared:** `NoiseConfig.lua` (per-action numbers), `SleepMeterConfig.lua` (thresholds/decay/freeze duration).
- **Thresholds:** 0–40 Green; 40–70 Yellow; 70–90 Orange (warning sting); 90+ Red Freeze; sustained 100 → Hand strike.
- **Files:** `NoiseService.lua`, `SleepMeterController.lua`, `FreezeController.lua`.
- **Edge cases:** Multiple noise sources in one tick → batched, single broadcast. Freeze cannot retrigger within 8 seconds.
- **MVP:** Required for the game to feel like Toybox After Dark.
- **Later:** Per-class noise modifiers, environment-noise zones.

### 11.11 Freeze System

- **Purpose:** Force all players to hold still for 3–4 seconds; punish movers.
- **Server:** On `NoiseThresholdHit("Freeze")`, snapshots positions, waits 4s, checks each player's distance from snapshot. > 4 studs → `PunishService:GrabPlayer(player)`.
- **Client:** Red overlay + audio sting. Optionally renders camera-only freeze.
- **Files:** `NoiseService.lua` (orchestrates), `FreezeController.lua` (visual).
- **MVP:** Movement check is simple Euclidean distance. Camera rotation allowed.

### 11.12 Reward System

- **Purpose:** Server-authoritative battery awards.
- **Server:** `RewardService:AwardBatteries(player, amount, reason)` → updates `BatteryLedger` → broadcasts to that player.
- **Triggers:** Enemy killed (+1), wave cleared (+5/+8/+10/+12), boss defeated (+20), quietness bonus (+5 if you finish a wave below 30% meter).
- **Files:** `RewardService.lua`, `BatteryLedger.lua`.
- **MVP:** Round-only ledger.
- **Later:** Persistent via `PlayerData`.

### 11.13 Upgrade System

- **Purpose:** Spend batteries between waves at pedestals.
- **Server:** `UpgradeService` listens for `RequestPurchase(pedestalId, upgradeId)`. Validates: pedestal in range, player has batteries, upgrade not maxed. Applies.
- **Client:** `UpgradeUIController` shows a 3-option screen when within 8 studs of a pedestal during `BetweenWaves`.
- **MVP upgrades:** Sharper Stick (+10% damage, max 3); Tougher Plastic (+15 max HP, max 3); Soft Soles (-25% movement noise, max 2).
- **Files:** `UpgradeService.lua`, `UpgradeUIController.lua`.

### 11.14 Shop System

- **Not in MVP.** Stub the file, no UI.
- **Later:** Cosmetics-only, Robux-priced. No gameplay items.

### 11.15 Objective System

- **Purpose:** Track win condition.
- **MVP:** Win = clear Wave 5 (boss). Lose = all players down.
- **Files:** lives inside `RoundService`. Not its own service.

### 11.16 UI System

- **Purpose:** Render game state.
- **Client only.** Each UI element has its own controller.
- **Files:** see §10 client table. UI assets in `Assets/UITemplates`.
- **MVP screens:** HUD, FreezeOverlay, UpgradeScreen, RoundEndScreen, PunishUI.
- **Later:** Settings, Shop, Loadout, Stats.

### 11.17 Audio / VFX System

- **Purpose:** Play sounds and particles cheaply.
- **Client only** for everything visual; server fires events.
- **Files:** `ClientFXService.lua`, `SoundController.lua`.
- **Limits:** ≤ 8 active particle emitters per client at once. SFX polyphony ≤ 6 voices for combat.

### 11.18 Debug / Admin System

- **Purpose:** Speed up testing.
- **Server:** Chat commands gated to UserId allow-list: `/wave 3`, `/noise 80`, `/grab`, `/skip`.
- **Client:** F9 dev overlay shows current Sleep Meter value, FPS, server tick.
- **MVP:** Yes — non-negotiable for testing.

---

## 12. System Interaction Diagrams

### 12.1 Overall System Dependency Graph

```mermaid
graph TD
    Bootstrap[Bootstrap.server] --> RS[RoundService]
    Bootstrap --> NS[NoiseService]
    Bootstrap --> WS[WaveService]
    Bootstrap --> HS[HandService]
    Bootstrap --> PS[PunishService]
    Bootstrap --> US[UpgradeService]
    Bootstrap --> RW[RewardService]
    Bootstrap --> PSS[PlayerStateService]
    Bootstrap --> CS[CombatService]

    RS --> WS
    RS --> NS
    RS --> RW
    WS --> EC[EnemyController]
    EC --> AI[ShadowToyAI]
    AI --> PH[PathHelper]
    AI --> DS[DamageService]
    NS --> HS
    NS --> RS
    HS --> PS
    CS --> DS
    CS --> NS
    CS --> HQ[HitboxQuery]
    DS --> PSS
    US --> PSS
    US --> RW
    RW --> PSS

    Net[Network.lua] -.shared.-> RS
    Net -.shared.-> WS
    Net -.shared.-> NS
    Net -.shared.-> HS
    Net -.shared.-> PS
    Net -.shared.-> US
    Net -.shared.-> CS
```

**Reading:** `Bootstrap.server` is the only thing that imports services in order. Everything below is reachable from there. `Network.lua` is shared and used by both ends. Read top-down: when in doubt, the *upper* service drives the *lower*. AI cannot directly call `RewardService` — it kills, `WaveService` notices, `RewardService` is invoked.

### 12.2 Client–Server Gameplay Flow

```mermaid
sequenceDiagram
    participant P as Player Input
    participant CC as Client Controllers
    participant R as Remotes
    participant SV as Server Services
    participant W as Workspace

    P->>CC: Press attack
    CC->>R: RequestAttack(swingIndex, t)
    R->>SV: CombatService:OnRequestAttack
    SV->>SV: validate cooldown / phase / rate-limit
    SV->>W: HitboxQuery (OverlapParams)
    SV->>SV: DamageService:Apply
    SV->>SV: NoiseService:Add(swingNoise)
    SV->>R: AttackConfirmed(hitTargets)
    SV->>R: NoiseChanged(newValue)
    R->>CC: AttackConfirmed -> ClientCombat plays hit FX
    R->>CC: NoiseChanged -> SleepMeterController updates bar
```

**Reading:** The client never tells the server WHO got hit. The server queries the world itself and only echoes results back for FX. This is the security backbone.

### 12.3 Combat Flow

```mermaid
flowchart LR
    A[Player presses attack] --> B[ClientCombat plays anim]
    B --> C[RequestAttack remote]
    C --> D{CombatService validates}
    D -- reject --> E[Drop silently]
    D -- accept --> F[HitboxQuery in front of player]
    F --> G[DamageService.Apply per target]
    G --> H{Target dies?}
    H -- yes --> I[RewardService awards battery]
    H -- no --> J[Continue]
    G --> K[NoiseService.Add swing noise]
    K --> L[Replicate noise + hit FX]
```

**Reading:** Hit detection is *always* server-side via `OverlapParams`. The client's animation is decorative.

### 12.4 Enemy Spawn and AI Flow

```mermaid
flowchart TD
    Wave[WaveService:StartWave n] --> Read[Read EnemyConfig + WaveConfig]
    Read --> Pick[Pick EnemySpawn-tagged Parts]
    Pick --> Clone[Clone ShadowToy from ServerStorage]
    Clone --> Reg[EnemyController:Register]
    Reg --> Tick[Heartbeat tick all alive enemies]
    Tick --> SM{State}
    SM -- Idle --> S1[Acquire nearest player]
    SM -- Chase --> S2[PathHelper:Update throttled 0.5s]
    SM -- Attack --> S3[Stop, swing, DamageService.Apply]
    SM -- Dead --> S4[Cleanup; RewardService award]
    S2 --> SM
    S3 --> SM
```

**Reading:** **One** Heartbeat connection, not one per enemy. PathfindingService is throttled. The state machine is data; the AI script is the only behavior file.

### 12.5 Wave / Round Flow

```mermaid
stateDiagram-v2
    [*] --> Lobby
    Lobby --> Prep: enough players
    Prep --> Wave: 10s countdown
    Wave --> BetweenWaves: all enemies dead
    BetweenWaves --> Wave: 15s countdown OR all players ready
    Wave --> Boss: wave 5 starts
    Boss --> RoundEnd: hand defeated
    Wave --> RoundEnd: all players down
    Boss --> RoundEnd: all players down
    RoundEnd --> Lobby: 8s
```

**Reading:** Five phases. `BetweenWaves` is when the upgrade screen is interactable. Wave 5 routes to `Boss` instead of another `BetweenWaves`.

### 12.6 Reward and Progression Flow

```mermaid
flowchart LR
    Kill[ShadowToy dies] --> RW1[RewardService: +1 battery]
    Clear[Wave cleared] --> RW2[RewardService: wave bonus]
    Clear --> Q{Quiet finish?}
    Q -- yes --> RW3[+5 quiet bonus]
    Boss[Hand defeated] --> RW4[+20 finale bonus]
    RW1 --> L[BatteryLedger]
    RW2 --> L
    RW3 --> L
    RW4 --> L
    L --> Replicate[Replicate to player]
    Replicate --> HUD[HUDController updates counter]
    Replicate --> UpgradeUI[UpgradeUIController re-checks affordable items]
```

**Reading:** Every battery in the game flows through `RewardService` → `BatteryLedger`. Single source of truth. Client cannot fabricate.

### 12.7 UI Update Flow

```mermaid
flowchart TD
    SV[Server services] -- RoundStateChanged --> RUI[Round UI controllers]
    SV -- NoiseChanged --> SM[SleepMeterController]
    SV -- PlayerStateUpdated --> HUD[HUDController]
    SV -- FreezeStarted --> FZ[FreezeController]
    SV -- HandTelegraph --> CFX[CameraEffects]
    SV -- WaveStarted --> WC[WaveCounter]
    SV -- WaveCleared --> WC
    SV -- RoundEnded --> RES[RoundEndController]
    All[All UI controllers] --> UIB[UIBuilder clones from Assets/UITemplates]
```

**Reading:** UI is reactive. Controllers do not poll. Each subscribes to one or two remotes and updates only its element.

### 12.8 Data Save / Load Flow  *(post-MVP — included for completeness)*

```mermaid
sequenceDiagram
    participant P as Player joins
    participant PD as PlayerData
    participant DS as DataStoreService
    participant Live as PlayerStateService

    P->>PD: PlayerAdded
    PD->>DS: GetAsync(userId) with retries
    alt success
        DS-->>PD: saved profile
        PD->>Live: hydrate batteries, owned upgrades
    else failure after 3 retries
        PD->>Live: hydrate defaults; mark as DO-NOT-SAVE this session
    end
    Note over Live: gameplay runs
    P->>PD: PlayerRemoving
    PD->>DS: SetAsync(userId, profile)
    alt failure
        PD->>PD: log + (later) BindToClose retry
    end
```

**Reading:** **Critical safety rule:** if load fails, do NOT save during that session. Saving over a failed-load is the #1 way to wipe player data. In MVP, the whole flow is stubbed and we only run the in-memory ledger.

---

## 13. Networking and Remotes

### Folder Layout (created at boot by `Network.lua`)

```
ReplicatedStorage/Remotes/
├── Combat/
│   ├── RequestAttack            (RemoteEvent)
│   ├── RequestDash              (RemoteEvent)
│   ├── AttackConfirmed          (RemoteEvent)
│   ├── PunishProgress           (RemoteEvent, bidirectional)
│   └── DamageDealt              (RemoteEvent, server→client visual)
├── Round/
│   ├── RoundStateChanged        (RemoteEvent)
│   ├── WaveStarted              (RemoteEvent)
│   ├── WaveCleared              (RemoteEvent)
│   ├── PlayerStateUpdated       (RemoteEvent)
│   ├── NoiseChanged             (RemoteEvent)
│   ├── FreezeStarted            (RemoteEvent)
│   ├── FreezeEnded              (RemoteEvent)
│   ├── HandTelegraph            (RemoteEvent)
│   └── RoundEnded               (RemoteEvent)
├── Upgrade/
│   ├── RequestPurchase          (RemoteEvent)
│   └── PurchaseResult           (RemoteEvent)
└── UI/
    └── ToggleHUD                (RemoteEvent, debug only)
```

### Remote Specifications

| Remote                  | Type           | Fired By | Received By  | Payload                                      | Validation Rules                                                                                            | Rate Limit         |
| ----------------------- | -------------- | -------- | ------------ | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------ |
| `RequestAttack`         | Event          | Client   | Server       | `swingIndex: 1\|2\|3, t: number`             | Phase = `Wave` or `Boss`; cooldown elapsed (server clock); no Freeze active for player; not in Punish      | 8/sec, burst 3     |
| `RequestDash`           | Event          | Client   | Server       | (none)                                       | Cooldown elapsed (3s); not Frozen; not Punished; alive                                                      | 2/sec, burst 1     |
| `AttackConfirmed`       | Event          | Server   | Client       | `swingIndex, hitCount: number, hitTypes: {string}` | n/a (server-authoritative)                                                                              | n/a                |
| `PunishProgress`        | Event          | C↔S      | Both         | `progress: 0..1` (client → server every 0.2s) | Server verifies player is in Punish state and uses its own progress accumulator                          | 5/sec server-side  |
| `DamageDealt`           | Event          | Server   | Client       | `targetType, position: Vector3`              | n/a                                                                                                          | n/a                |
| `RoundStateChanged`     | Event          | Server   | All clients  | `phase: string, payload: table`              | n/a                                                                                                          | n/a                |
| `WaveStarted`           | Event          | Server   | All clients  | `waveNum: number, totalEnemies: number`      | n/a                                                                                                          | n/a                |
| `WaveCleared`           | Event          | Server   | All clients  | `waveNum, batteriesAwarded: {[player]=n}`    | n/a                                                                                                          | n/a                |
| `PlayerStateUpdated`    | Event          | Server   | One client   | partial diff `{hp?, batteries?, upgrades?, dashCD?}` | n/a                                                                                                  | n/a                |
| `NoiseChanged`          | Event          | Server   | All clients  | `noise: number(0..100), threshold: string`   | n/a                                                                                                          | broadcast 5 Hz max |
| `FreezeStarted`         | Event          | Server   | All clients  | `durationSec: number`                        | n/a                                                                                                          | n/a                |
| `FreezeEnded`           | Event          | Server   | All clients  | `grabbed: {Player}`                          | n/a                                                                                                          | n/a                |
| `HandTelegraph`         | Event          | Server   | All clients  | `targetCFrame: CFrame, sweepTimeSec: number` | n/a                                                                                                          | n/a                |
| `RoundEnded`            | Event          | Server   | All clients  | `result: "win"\|"lose", report: table`       | n/a                                                                                                          | n/a                |
| `RequestPurchase`       | Event          | Client   | Server       | `pedestalId: string, upgradeId: string`      | Phase = `BetweenWaves`; player within 8 studs of pedestal; has batteries; upgrade not maxed                 | 3/sec              |
| `PurchaseResult`        | Event          | Server   | One client   | `success: bool, reason?: string`             | n/a                                                                                                          | n/a                |

### Exploit Risks and Mitigations

| Vector                                | Mitigation                                                                                          |
| ------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Attack spam / autoclickers            | Server cooldown gate per swing index; rate limit on remote; combo state machine on server.          |
| Faking hits on enemies                | Client never names targets. Server uses `OverlapParams` from the player's HRP forward.              |
| Faking Sleep Meter / suppressing it   | Meter exists only on server. Client receives broadcast value. `NoiseChanged` is read-only.          |
| Faking battery awards                 | All awards through `RewardService`. Client cannot send "give me batteries."                         |
| Free upgrades                         | `UpgradeService` re-reads price from `UpgradeConfig` at purchase time.                              |
| Buying upgrades during a wave         | Server checks `phase == BetweenWaves` *and* proximity to pedestal *and* batteries.                  |
| Skipping Freeze                       | Server snapshots positions itself; movement check uses server `HumanoidRootPart.Position`.          |
| Teleporting to escape Hand            | Server position checks at strike time; teleport > 30 studs in 0.2s flagged and rejected.            |
| `RequestDash` to noclip               | Dash is short; server applies a small bounded `AssemblyLinearVelocity`, doesn't disable collisions. |
| Joining mid-Freeze to skip            | Joining mid-round = spectator only until next wave.                                                 |
| Spamming `PunishProgress`             | Server uses its own accumulator at fixed dt; client value only nudges UI.                           |

### Hard Network Rules

| What the Client May Do                                    | What the Client Must NEVER Do                              |
| --------------------------------------------------------- | ---------------------------------------------------------- |
| Request an attack (swing index + timestamp)               | Tell the server which enemy was hit                        |
| Request a dash                                            | Apply damage                                               |
| Request a purchase by id                                  | Decide a purchase succeeded                                |
| Send `PunishProgress` as a hint                           | Decide it escaped the basket                               |
| Render the Sleep Meter from broadcast value                | Compute the Sleep Meter                                    |
| Show the wave countdown                                    | Decide the wave changed                                    |
| Replicate animation state                                  | Replicate damage numbers                                   |
| Show its own battery count from `PlayerStateUpdated`       | Write to `PlayerStateService`                              |
| Show settings UI                                           | Persist anything to DataStore                              |

### Recommended `Network.lua` Pattern

A single ModuleScript creates the folder hierarchy and exposes typed accessors. **Both** server and client `require()` it. The server creates remotes on first require; the client calls `WaitForChild`. Names are constants in one file, so a typo can't ship.



---

## 14. Data Model

### Player Data Schema (`Types/PlayerState.lua`)

For MVP we only need round-scoped state. The schema is designed so the post-MVP DataStore version can save it as-is.

```lua
-- Shared/Types/PlayerState.lua
export type PlayerProfile = {
    schemaVersion: number,        -- always present, drives migrations
    -- persistent (post-MVP DataStore writes these)
    batteries: number,            -- lifetime battery balance
    bestWave: number,             -- highest wave reached, ever
    totalRoundsPlayed: number,
    settings: {
        musicVolume: number,      -- 0..1
        sfxVolume: number,        -- 0..1
        screenShake: boolean,
        firstTimeUser: boolean,
    },
    -- live round state (NOT saved to DataStore)
    round: {
        hp: number,
        maxHp: number,
        roundBatteries: number,   -- earned this round only
        upgrades: {
            sharperStick: number, -- 0..3
            tougherPlastic: number, -- 0..3
            softSoles: number,    -- 0..2
        },
        dashCooldownExpiresAt: number, -- os.clock()
        isPunished: boolean,
        isFrozen: boolean,
    },
}
```

### Default Profile

```lua
return {
    schemaVersion = 1,
    batteries = 0,
    bestWave = 0,
    totalRoundsPlayed = 0,
    settings = {
        musicVolume = 0.6,
        sfxVolume = 0.8,
        screenShake = true,
        firstTimeUser = true,
    },
    round = {
        hp = 100,
        maxHp = 100,
        roundBatteries = 0,
        upgrades = { sharperStick = 0, tougherPlastic = 0, softSoles = 0 },
        dashCooldownExpiresAt = 0,
        isPunished = false,
        isFrozen = false,
    },
}
```

### Validation Rules

| Field                   | Rule                                                                          |
| ----------------------- | ----------------------------------------------------------------------------- |
| `schemaVersion`         | Must equal current expected version, otherwise migrate.                       |
| `batteries`             | Integer, 0–10,000,000. Clamp on read.                                         |
| `bestWave`              | Integer, 0–999. Clamp.                                                        |
| `totalRoundsPlayed`     | Integer, 0–10,000,000. Clamp.                                                 |
| `settings.musicVolume`  | Number, 0–1. Default 0.6 if invalid.                                          |
| `settings.sfxVolume`    | Number, 0–1. Default 0.8 if invalid.                                          |
| `settings.screenShake`  | Boolean. Default true.                                                        |
| `round.upgrades.*`      | Integer, clamped per upgrade max. Reset on round start.                       |
| Anything else           | Stripped on load (whitelist, not blacklist).                                  |

### Autosave Strategy (post-MVP)

- **On round end:** save once. This is the only "checkpoint" save.
- **On settings change:** save once (debounced 2s).
- **On player leaving:** save in `PlayerRemoving` with a 5-second wall-clock budget.
- **On server shutdown:** `BindToClose` saves every player still online with retries.
- **No periodic autosave during gameplay.** Round state is intentionally not persisted.

### Save-on-Leave Strategy

```
PlayerRemoving:
  1. Mark profile dirty
  2. Strip 'round' subtable (live state isn't saved)
  3. SetAsync with up to 3 retries, exponential backoff (1s, 2s, 4s)
  4. If still failing: log to AnalyticsService and bail
```

### DataStore Failure Handling

- **Load failure (3 retries fail):** hydrate defaults; set `profile.failedToLoad = true` in memory. **Do not save** during this session. Show no error to the player; they play normally with defaults.
- **Save failure:** log; keep dirty flag; retry on next save trigger. Never block UI.
- **Throttling:** the only DataStore traffic per player is on join + on leave + on settings change. This stays well inside Roblox limits even at 50 concurrent players per server.

### Migration / Versioning Strategy

- All saves include `schemaVersion`.
- A `Data/Migrations.lua` (post-MVP) holds an array of `{from = N, to = N+1, transform = function(profile) ... end}` migrations.
- Migrations run sequentially on load. Result is saved on next normal save trigger.
- **Never** delete a migration once it ships — old save records will need it forever.

### What NOT to Save (Yet)

- The whole `round` subtable.
- Any cosmetic ownership (no shop in MVP).
- Friends list, party state, server id.
- Analytics counters beyond `totalRoundsPlayed` and `bestWave`.
- Anything client-supplied without server validation.

---

## 15. UI / UX Design

### Visual Style

- **Palette:**
  - Background: deep navy `#0B1428` to indigo `#1A1F3A`
  - Toybox accent: warm amber `#FFB347`
  - Battery / currency: yellow `#FFE066`
  - Health: green `#5DD96E` (full) → red `#E84545` (low)
  - Sleep Meter: gradient green → yellow → orange → red as it fills
  - Freeze warning: pure red `#FF1F2D` with white text
- **Typography:** Roblox built-in `Gotham` family. Bold for state, regular for body.
- **Tone:** clean, modern, mobile-first. Big readable numbers. Minimal panels overlapping gameplay.

### UI Element Catalog

| Element              | Purpose                                              | When Shown                                  | Data Source                                   | Client Module                | Listens To                    | Phase  |
| -------------------- | ---------------------------------------------------- | ------------------------------------------- | --------------------------------------------- | ---------------------------- | ----------------------------- | ------ |
| **Health Bar**       | Show current player HP                                | Always during round                         | `PlayerStateUpdated.hp`                       | `HUDController`              | `PlayerStateUpdated`          | MVP    |
| **Sleep Meter**      | Show kid's sleep level — the signature UI element    | Always during `Wave`, `BetweenWaves`, `Boss` | `NoiseChanged`                                | `SleepMeterController`       | `NoiseChanged`                | MVP    |
| **Wave Counter**     | "Wave 3 / 5"                                          | During and between waves                     | `WaveStarted` + state                          | `HUDController`              | `WaveStarted`, `WaveCleared`  | MVP    |
| **Battery Counter**  | Show current round batteries                          | Always during round                         | `PlayerStateUpdated.roundBatteries`           | `HUDController`              | `PlayerStateUpdated`          | MVP    |
| **Dash Button (mobile)** | Touch button for dash                            | Mobile only                                  | `PlayerStateUpdated.dashCooldownExpiresAt`    | `MobileButtons`              | `PlayerStateUpdated`          | MVP    |
| **Attack Button (mobile)** | Touch button for attack                        | Mobile only                                  | n/a (input)                                   | `MobileButtons`              | n/a                           | MVP    |
| **Interact Prompt**  | "[E] Buy Sharper Stick — 5"                          | Within 8 studs of pedestal during BetweenWaves | distance + state + UpgradeConfig            | `UpgradeUIController`        | proximity tick + state         | MVP    |
| **Upgrade Screen**   | Choose 1 of up-to-3 upgrade options                  | Pressing E at a pedestal in BetweenWaves    | `UpgradeConfig` + player state                | `UpgradeUIController`        | `PurchaseResult`              | MVP    |
| **Freeze Overlay**   | Full-screen red flash + "FREEZE" text + audio sting  | `FreezeStarted`                              | server                                        | `FreezeController`           | `FreezeStarted`, `FreezeEnded` | MVP    |
| **Wave Banner**      | Big "WAVE 3 — START" / "WAVE 3 CLEAR"                | Wave start and wave clear (1.2s each)        | server                                        | `HUDController`              | `WaveStarted`, `WaveCleared`  | MVP    |
| **Hand Telegraph**   | Red shadow on the floor where the hand will strike   | `HandTelegraph`                              | server                                        | `ClientFXService`            | `HandTelegraph`               | MVP    |
| **Punish Mini-UI**   | Big tap-to-mash button + escape progress bar         | While in Laundry Basket                      | local progress + server `PunishProgress`      | `PunishUIController`         | `PunishProgress`              | MVP    |
| **Round End Screen** | Win/Lose + Loudness Report + Play Again              | `RoundEnded`                                 | server                                        | `RoundEndController`         | `RoundEnded`                  | MVP    |
| **Loading Screen**   | First-frame loading splash                            | On join, until first PlayerStateUpdated      | n/a                                            | `ReplicatedFirst/LoadingScreen` | none                       | MVP    |
| **Settings Screen**  | Music/SFX volume, screen shake toggle                | Pause menu (later)                            | profile.settings                               | (later)                       | (later)                        | Should |
| **Tutorial Prompts** | First-time-user hints ("Press LMB to swing")         | Only when `firstTimeUser` true               | profile                                       | (later)                       | first-round events             | Should |
| **Shop Screen**      | Cosmetics                                             | Hub (later)                                   | (later)                                        | (later)                       | (later)                        | Later  |
| **Debug Overlay**    | F9: noise value, FPS, server tick                     | Always for allow-listed UserIds              | local + server tick remote                    | `Bootstrap.client`           | local                          | MVP    |

### Layout Sketch (single ScreenGui, anchored zones)

```
+------------------------------------------------------------+
|                                                            |
|              [WAVE 3 / 5]   <- top center, big              |
|                                                            |
|   [============ SLEEP METER =============]   <- top, wide   |
|   green                                  red                |
|                                                            |
|                                                            |
|                                                            |
|                  (gameplay viewport)                       |
|                                                            |
|                                                            |
|                                                            |
|  HP:  [#######...]                          [BAT] 42       |
|       <- bottom-left                          ^ bottom-right |
|                                                            |
|                              [ATTACK]  [DASH]  <- mobile    |
+------------------------------------------------------------+
```

During Freeze: red translucent overlay + centered "FREEZE — DON'T MOVE" + countdown.
During Hand Telegraph: a large red shadow blob appears on the floor at the strike location, with a 1.5s pulsing intensity.

### UX Rules

- **Sleep Meter is sacred.** Never obscured by other UI.
- **No more than 2 modal screens** in MVP (Upgrade, RoundEnd). Modals pause input but not the game (round time keeps running).
- **All taps and clicks** that send remotes are immediately reflected in UI (optimistic) but server confirmation rolls back if rejected.
- **Mobile-first sizing:** smallest interactable element ≥ 50 px on a 4-inch screen. Test on emulator at 360×640.
- **No idle animations on critical UI.** Sleep Meter doesn't bob; it lerps once per server tick.

---

## 16. Models and Assets Needed

### Player Assets

| Asset                   | Description                                            | Priority | Placeholder OK | Custom or Marketplace                | Performance Notes                       |
| ----------------------- | ------------------------------------------------------ | -------- | -------------- | ------------------------------------ | --------------------------------------- |
| Action Figure character | R15 rig, ~5 studs tall, plastic-y look                 | P0       | Yes (use default Roblox dummy retextured) | Custom by Week 6                | One MeshPart head + body, no accessories |
| Idle animation          | Subtle breathing                                       | P1       | Yes (default)  | Custom (or marketplace)               | Single keyframe loop                     |
| Run animation           | Toy-stomp run                                          | P0       | Yes (default)  | Custom by Week 7                      | —                                       |
| Attack combo (3-part)   | Quick-quick-heavy                                      | P0       | Yes (single anim) | Custom by Week 4                  | Pre-cache on join                        |
| Dash animation          | Forward lean tween                                     | P0       | Yes (just CFrame tween) | Custom (or none)              | —                                       |
| Hit reaction            | Brief flinch                                           | P1       | Yes            | Custom by Week 7                      | —                                       |
| Death                   | Flop down                                              | P0       | Yes            | Custom by Week 7                      | —                                       |
| Popsicle-Stick Sword    | Held weapon mesh                                       | P0       | Yes (a stretched Part) | Custom MeshPart by Week 5     | One part, no collision                   |
| Hit-trail VFX           | Quick arc on swing                                     | P1       | No             | Custom (Beam or Trail)                | Beam, ≤ 0.3s lifetime                    |
| Battery pickup VFX      | Sparkle on collect                                     | P1       | No             | Custom (ParticleEmitter)              | ≤ 8 particles, 0.5s emit                 |

### Enemy Assets

| Asset                   | Description                                            | Priority | Placeholder OK | Custom or Marketplace                 | Performance Notes                       |
| ----------------------- | ------------------------------------------------------ | -------- | -------------- | ------------------------------------- | --------------------------------------- |
| Shadow Toy model        | ~3-stud-tall dark blob with two glowing white eyes     | P0       | Yes (a Part with two PointLights or decals) | Custom MeshPart by Week 4 | One part + decals; no rig at MVP, just CFrame movement |
| Shadow Toy walk anim    | None — uses CFrame bob                                  | P2       | Yes            | None                                  | No anim cost                             |
| Shadow Toy bite anim    | Lunge tween                                            | P0       | Yes (server tween) | None                              | —                                       |
| Shadow Toy death VFX    | Puff of black smoke + scale-down                       | P0       | No             | Custom ParticleEmitter                | ≤ 12 particles, 0.4s lifetime           |
| Giant Hand model        | Large pale hand, ~30 studs long                        | P0       | Yes (oversized Part with mesh later) | Custom by Week 5         | One MeshPart, no rig — Tweened           |
| Hand telegraph decal    | Red shadow on floor                                    | P0       | No             | SurfaceGui + image                    | One per active strike                    |
| Hand grab VFX           | Quick dust burst at impact                             | P1       | Yes            | Custom                                | —                                       |

### Map Assets

| Asset            | Description                              | Priority | Placeholder OK | Custom or Marketplace      | Performance Notes                 |
| ---------------- | ---------------------------------------- | -------- | -------------- | -------------------------- | --------------------------------- |
| Floor (carpet)   | One large textured Part                  | P0       | Yes            | Marketplace texture        | Single Part                       |
| Walls            | 4 large Parts                            | P0       | Yes            | Plastic material           | 4 Parts                           |
| Bed              | Oversized bed mesh                       | P0       | Yes (block-out) | Custom MeshPart by Week 2 | One mesh, simple collision        |
| Desk             | Oversized desk                           | P0       | Yes            | Custom or marketplace      | One mesh                          |
| Closet           | Doorway frame + dark interior            | P0       | Yes            | Block-out + mesh           | Few parts                         |
| Toybox           | Wooden chest with glow inside            | P0       | Yes            | Custom (medium priority)   | ≤ 6 parts                         |
| Bookshelf        | Stacked book meshes                      | P1       | Yes            | Custom or marketplace      | One mesh                          |
| Book stack (cover) | 3-tier oversized books                | P0       | Yes (Parts)    | MeshPart later             | ≤ 4 parts                         |
| Lego pile        | Decorative anchored brick cluster        | P1       | Yes            | Marketplace MeshParts      | ≤ 20 parts; CanCollide off        |
| Teddy bear       | Lying plush, big cover prop              | P1       | Yes            | Custom MeshPart            | One mesh                          |
| Pencils, crayons | Small decorative props                   | P2       | Yes            | Marketplace                | Reuse instances                   |
| Window           | Light source visual                      | P0       | Yes            | Decal or simple geometry   | One Part + one PointLight         |
| Nightlight       | Color-changing PointLight + housing      | P0       | Yes            | Custom (small)             | One PointLight                    |
| Skybox           | Subtle starry blue                       | P1       | Yes            | Marketplace or built-in    | Minimal                           |

### UI Assets

| Asset                 | Description                                  | Priority | Placeholder OK | Custom or Marketplace |
| --------------------- | -------------------------------------------- | -------- | -------------- | --------------------- |
| Battery icon          | 16/32/64 px                                  | P0       | Yes            | Custom                |
| Heart icon            | Health icon                                  | P1       | Yes            | Custom                |
| Sleep Meter frame     | 9-slice frame                                | P0       | Yes            | Custom                |
| Sleep Meter fill bar  | Gradient image                               | P0       | Yes            | Custom or built       |
| Wave banner panel     | 9-slice                                      | P0       | Yes            | Custom                |
| Upgrade card panels   | 3 panels for upgrade screen                  | P0       | Yes            | Custom                |
| Round-end panel       | Big result panel                             | P0       | Yes            | Custom                |
| Mobile attack button  | 96 px circle icon                            | P0       | Yes            | Custom                |
| Mobile dash button    | 96 px circle icon                            | P0       | Yes            | Custom                |
| Freeze overlay image  | Semi-transparent red gradient                | P0       | Yes            | Built in code         |
| Loading splash        | Title + spinner                              | P1       | Yes            | Custom                |

### Audio

| Asset                   | Description                                | Priority | Placeholder OK | Custom or Marketplace |
| ----------------------- | ------------------------------------------ | -------- | -------------- | --------------------- |
| Bedroom ambient loop    | Quiet, slightly creepy                     | P0       | Yes (any quiet loop) | Marketplace     |
| Heartbeat (high meter)  | Speeds up as meter rises                   | P0       | Yes            | Marketplace           |
| Sword swing (×3 variants) | Wooden swish                              | P0       | Yes            | Marketplace           |
| Sword hit               | Meaty thump                                | P0       | Yes            | Marketplace           |
| Shadow Toy spawn        | Whisper-pop                                | P1       | Yes            | Marketplace           |
| Shadow Toy bite         | Quick chomp                                | P0       | Yes            | Marketplace           |
| Shadow Toy death        | Short puff                                 | P0       | Yes            | Marketplace           |
| Battery pickup          | Bright "ka-ching"                          | P0       | Yes            | Marketplace           |
| Wave start sting        | Short brass-style hit                      | P0       | Yes            | Marketplace           |
| Wave clear              | Triumphant 1-second cue                    | P0       | Yes            | Marketplace           |
| Freeze sting            | Sudden silence + low note                  | P0       | Yes            | Marketplace           |
| Hand whoosh             | Air rush                                   | P0       | Yes            | Marketplace           |
| Hand impact             | Heavy thud                                 | P0       | Yes            | Marketplace           |
| UI click                | Small soft click                           | P1       | Yes            | Marketplace           |
| Round-end win           | Warm chime                                 | P1       | Yes            | Marketplace           |
| Round-end lose          | Soft minor chord                           | P1       | Yes            | Marketplace           |

All audio IDs land in `assets/audio/audio_ids.lua` so they can be swapped in one place.

### Assets to AVOID (Performance Risks)

- High-resolution PBR PBR meshes from the Toolbox.
- Animated mesh accessories (hats with built-in animations).
- ParticleEmitters with `Rate > 30` or `Lifetime > 2`.
- Multiple SurfaceGuis on small parts.
- Free-model models that bring scripts (always inspect & strip).
- Unanchored decoration (Lego piles, toy car piles).
- Mesh collision on decorative MeshParts (always set `CollisionFidelity = Box`).
- Decals on every face of every part.
- More than 2 ImageLabels stacked with transparency.

---

## 17. Gameplay Mechanics

### Mechanic Table

| Mechanic         | MVP Version                                                                  | Later Version                                            | Server / Client Split                                                                       | Possible Bugs                                                  | Balancing Notes                                          |
| ---------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------- |
| **Walk**         | Default Humanoid `WalkSpeed = 16`                                            | Per-class speeds                                         | Server owns Humanoid; client gets default character control                                 | Walking off the map at edges                                    | Speed drives noise; `softSoles` upgrade dampens it       |
| **Jump**         | Default `JumpPower = 50`. Adds 2 noise on landing                            | Per-class jump heights                                   | Server detects landing via `StateChanged`; adds noise                                       | Spamming jump during Freeze                                    | Cap noise contribution per second                        |
| **Sprint / Dash**| **Dash only.** 0.4s linear-velocity tween, 18-stud distance, 3s cooldown. Adds 4 noise | Sprint per-class                              | Client `RequestDash` → server validates & applies AssemblyLinearVelocity                    | Dash through walls; dash during Freeze                         | Cooldown is the primary balance lever                    |
| **Attack**       | 3-hit melee combo: 12 / 12 / 25 dmg. Combo window 0.6s. Range 6 studs. Per-swing noise: 3 / 3 / 6 | Block, parry, second weapon              | Client plays anim and fires `RequestAttack`; server validates and applies damage           | Spamming swing-1 only (intentionally allowed); ghost hits      | Swing-3 must feel "worth waiting for"                    |
| **Cooldowns**    | Server-clock based. Stored in `PlayerStateService.round.dashCooldownExpiresAt` | Per-ability cooldowns                              | Server-only authority                                                                       | Client-side cooldown desync looks stuck                        | Show cooldown clock on dash button                       |
| **Ability Use**  | Dash is the only ability                                                     | Class-specific ability                                   | Same as Dash                                                                                | —                                                              | —                                                        |
| **Enemy Aggro**  | Each Shadow Toy targets nearest player by HRP distance, retargets every 1s    | Threat tables, taunts                                    | Server only                                                                                 | All enemies dogpile one player                                  | Cap to 3 enemies on the same player at once              |
| **Enemy Attacks**| Bite at 2 studs, 8 dmg, 0.6s windup, 1.2s cooldown                          | Ranged attacks, charge attacks                            | Server does damage; client gets `DamageDealt` for FX                                        | Bite while inside player                                       | Telegraph windup with a tiny glow                        |
| **Damage**       | Single chokepoint `DamageService.Apply`. No crits. No DoT.                  | Damage types (sharp/blunt), crits, DoTs                  | Server only                                                                                 | Self-damage from boss splash                                    | Boss splash = 60% of full hit                            |
| **Healing**      | None in MVP. HP carries between waves but doesn't regen.                     | Battery-purchasable heal, regen-out-of-combat            | n/a in MVP                                                                                  | n/a                                                            | Forces upgrade buys                                      |
| **Round Progression** | 5 waves, fixed; Wave 5 = boss                                            | Endless mode, modifiers                                  | Server-owned state machine                                                                   | Wave doesn't advance if last enemy stuck                         | 60s per-wave hard timeout with auto-clear                 |
| **Rewards**      | +1 per kill, +5/+8/+10/+12 per wave clear, +5 quietness bonus, +20 boss       | XP, account level, gem currency                          | Server-only, single chokepoint                                                              | Double-award on boss death                                       | Quietness bonus = finished wave with meter < 30%         |
| **Upgrades**     | 3 fixed upgrades, max 2-3 levels each                                        | Branching trees, unlock requirements                      | Server gates purchase; client shows UI                                                       | Buying twice in one BetweenWaves                                 | Re-read price at purchase                                 |
| **Death / Respawn** | Player drops to 0 HP → "BROKEN" overlay → 5s respawn at Toybox (only if any teammate alive) | Revives by teammates                            | Server                                                                                       | Respawn while last teammate dies in same frame                  | Use atomic check                                           |
| **Multiplayer**  | 1–4 players via private server. Shared Sleep Meter. No friendly fire.        | Public matchmaking, spectator                            | Server orchestrates; client mostly visual                                                    | One player AFK = noise from boss is unfair                       | AFK detection (no input 30s) → kicked from round           |

### Tunable Numbers Live Here

All of the above values are stored in `Shared/Config/*.lua`. **No magic numbers in service code.** Example:

```lua
-- Shared/Config/WeaponConfig.lua
return {
    PopsicleStickSword = {
        combo = {
            { damage = 12, swingTime = 0.18, cooldown = 0.10, range = 6, noise = 3 },
            { damage = 12, swingTime = 0.18, cooldown = 0.10, range = 6, noise = 3 },
            { damage = 25, swingTime = 0.35, cooldown = 0.40, range = 7, noise = 6 },
        },
        comboResetTime = 0.6,
    },
    Dash = {
        distance = 18,
        time = 0.4,
        cooldown = 3.0,
        noise = 4,
    },
}
```

---

## 18. Enemy and NPC Design

### MVP Enemy: Shadow Toy

| Field                | Value                                                                       |
| -------------------- | --------------------------------------------------------------------------- |
| **Visual**           | Small (~3 studs) dark blob with two glowing white eye decals                |
| **Movement**         | Walks toward target via PathfindingService (throttled to 0.5s repath)        |
| **Attack behavior**  | Lunge bite at 2 studs; 0.6s windup with eye-glow telegraph; 8 dmg            |
| **Health**           | 25 HP                                                                       |
| **Damage dealt**     | 8                                                                           |
| **Movement speed**   | 8 studs/sec (half of player)                                                |
| **Aggro range**      | 60 studs (effectively the whole arena from any spawn)                       |
| **Pathfinding**      | `PathfindingService` with 4-stud agent radius. Fallback: straight-line.      |
| **Spawn rules**      | At round-robin `EnemySpawn`-tagged Parts. Stagger: one every 0.6s in waves   |
| **Per-wave scaling** | Wave 1: 4 enemies, 1 max alive. Wave 2: 6, 2 alive. Wave 3: 8, 3 alive. Wave 4: 12, 4 alive. Wave 5 (boss): 6 trickled |
| **Death reward**     | +1 battery, +0 noise on death                                                |
| **VFX**              | Black smoke puff + scale-to-zero tween (0.4s)                                |
| **SFX**              | Short whisper-pop on spawn, chomp on attack, soft puff on death              |
| **Behavior cap**     | Max 4 alive per arena at once. Surplus queued in spawner.                    |

### Shadow Toy State Machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Chase: target acquired (within 60 studs)
    Chase --> Attack: distance <= 2 studs
    Attack --> Recovery: bite resolved (1.2s cooldown)
    Recovery --> Chase: target alive & in range
    Recovery --> Idle: target dead
    Chase --> Idle: target dead
    Idle --> [*]: HP <= 0
    Chase --> [*]: HP <= 0
    Attack --> [*]: HP <= 0
```

### Wave Spawn Pacing

| Wave | Total | Max Alive | Inter-spawn Delay | Noise on Death | Notes                          |
| ---- | ----- | --------- | ----------------- | -------------- | ------------------------------ |
| 1    | 4     | 1         | 4.0s              | 0              | Tutorial pacing                 |
| 2    | 6     | 2         | 3.0s              | 0              | Two enemies on screen           |
| 3    | 8     | 3         | 2.5s              | 0              | First real pressure             |
| 4    | 12    | 4         | 2.0s              | 0              | Combat-heavy, meter rises fast  |
| 5 (boss) | 6 (drip-fed) | 2 | 5.0s              | 0              | Boss is the main threat         |

### Boss Wave: The Giant Hand

- **Visual:** A pale oversized hand at rest position above the bed. Lowers from above on attack.
- **Behavior phases:**
  1. **Telegraph** (1.5s): a red shadow appears on the floor at the strike target (the player with the most noise contribution).
  2. **Strike** (0.4s tween): hand sweeps down. Anyone inside the shadow at impact takes 40 dmg and gets sent to Laundry Basket.
  3. **Recovery** (3.0s): hand retreats. During this window, the hand's wrist is exposed and takes damage.
- **HP:** 300
- **Lose condition:** Hand reduces all players to 0 HP.
- **Win condition:** Players reduce hand to 0 HP.
- **Noise integration:** Targeting always picks the player who contributed the most noise this wave. Quiet players are statistically safer.
- **Drip-fed Shadow Toys:** 6 across the wave, 2 alive max, to prevent the player from purely focus-DPS-ing the wrist.

### Future Enemies (Later Expansion — Marked, Not Built)

| Enemy           | Role         | Notes                                                          |
| --------------- | ------------ | -------------------------------------------------------------- |
| **Squeaker**    | Fast skirmisher | Tiny, 2x player speed. Death emits +20 noise as a "screech." Forces tactical play. |
| **Toy Soldier** | Ranged       | Fires plastic darts. Weak HP but pressures cover-camping.       |
| **Cursed Doll** | Slow tank    | Lots of HP, applies a brief "stare" slow. Boss-light.            |
| **Wind-Up Monkey** | Loud chaos | High HP. Each hit on it adds noise. Choose whether to engage.    |
| **Marble**      | Physics novelty | One per arena. Bounces around. Touching it does small damage.   |

### NPC AI Performance Rules

- **No `while true` loops per enemy.** Single Heartbeat in `EnemyController` ticks all alive enemies.
- **Pathfinding throttle:** at most one repath per enemy per 0.5s.
- **Alive cap:** see table. Enforce server-side.
- **Stuck detection:** If position changes < 1 stud over 3 seconds, force repath; over 6 seconds, despawn (counts as kill but no battery).

---

## 19. Progression and Rewards

### Currency

- **Batteries** — single MVP currency.
- Earned in-round, persists between waves, summed at round end.
- Persisted to DataStore in Should-Have phase.

### XP / Levels

- **Not in MVP.** Skipped to avoid scope creep.
- **Later:** account level + per-class mastery (driven by `bestWave` and `totalRoundsPlayed`).

### Rewards Per Activity

| Activity                                | Batteries                         |
| --------------------------------------- | --------------------------------- |
| Kill a Shadow Toy                       | +1                                |
| Survive Wave 1 clear                    | +5                                |
| Survive Wave 2 clear                    | +8                                |
| Survive Wave 3 clear                    | +10                               |
| Survive Wave 4 clear                    | +12                               |
| Defeat the Giant Hand (Wave 5 win)      | +20                               |
| Quietness bonus (clear wave, meter < 30%) | +5                              |
| Co-op rescue (later)                    | +3                                |
| First-of-the-day bonus (later)          | +20                               |

### Upgrade Pricing

| Upgrade            | Effect                       | L1 | L2 | L3 |
| ------------------ | ---------------------------- | -- | -- | -- |
| Sharper Stick      | +10% melee damage            | 5  | 10 | 15 |
| Tougher Plastic    | +15 max HP (also heals 15)   | 5  | 10 | 15 |
| Soft Soles         | -25% movement noise          | 7  | 14 | —  |

A perfect Wave 1 clear (4 kills + 5 wave + 5 quiet = 14 batteries) just barely affords two L1 upgrades. This pacing is intentional: every wave matters.

### Round-End Total

A skilled solo run: ~4+6+8+12 enemies + 4 wave bonuses + 4 quietness bonuses + boss = **~95–110 batteries per round**.

### Balancing Strategy

- **Numbers in `UpgradeConfig.lua`** so balance is config-only.
- **A/B-friendly:** swap two configs for two playtest groups (post-launch lever).
- **No reset on round loss.** Lifetime batteries are kept (post-MVP DataStore).
- **No premium currency in MVP.** Avoids economy-design rabbit holes.

### Anti-Grind Considerations

- Batteries persist but **most upgrades are round-scoped only** (they reset between rounds in MVP). A player can't grind for permanent power.
- When the cosmetics shop ships (later), batteries fund cosmetics — there's no "skip the gameplay" purchase.
- `bestWave` is the bragging metric — capped at 5 in MVP, so post-launch endless mode is the natural progression hook.

---

## 20. Performance Rules

### Roblox-Specific Budgets

| Resource                              | MVP Budget                              | Stop-The-World Threshold                |
| ------------------------------------- | --------------------------------------- | --------------------------------------- |
| Total Workspace parts                 | < 3,500                                 | > 6,000                                  |
| Unanchored parts at any time          | < 25                                    | > 60                                    |
| Concurrent active enemies             | ≤ 4                                      | > 8                                      |
| Pathfinding compute calls / sec       | ≤ 8                                      | > 20                                    |
| RemoteEvent calls / player / sec      | ≤ 15                                    | > 40                                    |
| Active particle emitters / client     | ≤ 8                                      | > 20                                    |
| Particle emitter `Rate`                | ≤ 30                                    | > 80                                     |
| Dynamic lights (Point/Spot)           | ≤ 6                                      | > 12                                    |
| Dynamic shadows                       | Off on small props                       | Any decorative shadow                   |
| Active animation tracks / character   | ≤ 4                                      | > 8                                      |
| ScreenGui descendants                 | ≤ 200                                    | > 500                                   |
| `GetDescendants()` on Workspace per-frame | 0                                    | Any                                     |
| `while true do` loops                 | 0 outside of one Heartbeat aggregator    | Any per-enemy                           |
| Memory at 50 players                  | < 800 MB                                 | > 1.4 GB                                |
| Network throughput / player           | < 30 KB/s                                | > 70 KB/s                               |

### Physics Rules

- **Anchor by default.** Unanchor only for the brief Hand strike or a bouncy battery pickup.
- **Mesh collision = `Box`** (or `Hull` for the bed). Never `PreciseConvexDecomposition` on decorative meshes.
- **No constraints** (HingeConstraint, RopeConstraint, SpringConstraint) in MVP — they ship with non-trivial perf cost.

### Mesh Rules

- One MeshPart per logical prop. No 50-part Models for a single decoration.
- LOD via Roblox's built-in `RenderFidelity = Automatic`.
- Texture target: 256×256 or 512×512 per mesh, never 2048+.

### NPC Limits

- **Max 4 alive enemies in the arena.** Enforced in `WaveService`.
- **Max 1 ranged path query per enemy per 0.5s.**
- **One Heartbeat tick** drives all alive enemies.

### UI Update Limits

- Sleep Meter lerp-only on `NoiseChanged` ticks (5 Hz).
- HP bar updates only on `PlayerStateUpdated` (rare).
- No `Heartbeat` updates on UI in MVP.

### VFX Limits

- Pre-cache particle templates in `ReplicatedStorage/Assets/ParticleTemplates`.
- Each spawn is a clone parented to a runtime `Workspace.VFX` folder, with a `Debris:AddItem` cleanup of `lifetime + 0.5s`.
- No persistent emitters in the world geometry.

### Animation Limits

- Pre-load all character animations at character spawn.
- No anim track left running idle. Stop on state exit.

### Streaming

- `StreamingEnabled = true`, `MinRadius = 128`, `TargetRadius = 384`. The bedroom is small so streaming is mild but it cuts initial load.

### Red Flags — STOP DEVELOPMENT and FIX FIRST

1. Server step time > 16 ms.
2. Client framerate < 30 on a mid-tier mobile during a wave.
3. Memory growing > 5 MB/min over 10 minutes (memory leak).
4. RemoteEvent throughput > 60 KB/s/player.
5. Any unexplained `GetDescendants()` call in a hot path.
6. Any AI doing per-frame pathfinding.
7. Particle count visibly growing across waves (cleanup missing).
8. UI stutters during Freeze (the worst possible time).

---

## 21. Security and Exploit Prevention

### Server-Authoritative Rule

The server is the only authority for:

- All damage application
- All enemy state and AI decisions
- All cooldowns
- The Sleep Meter value
- All Freeze events and movement-during-Freeze checks
- All battery awards
- All upgrade purchases
- All round/wave state
- All player position validation (anti-teleport)
- All persisted data (post-MVP)

The client is **only** authoritative for:

- What animation it plays (purely visual)
- What input it sent (ephemeral)
- UI interactivity (subject to server confirmation)
- Local sound volume (the player's settings)

### Validation Rules per Remote

| Remote               | Server Checks                                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------------------------------- |
| `RequestAttack`      | (1) round phase is `Wave` or `Boss`; (2) player alive; (3) not Frozen; (4) not Punished; (5) cooldown expired (server clock); (6) combo index follows last; (7) rate limit; (8) hitbox is a server-side `OverlapParams` query — not a client list |
| `RequestDash`        | (1) cooldown expired; (2) not Frozen; (3) not Punished; (4) alive; (5) rate limit; (6) movement velocity bounded     |
| `RequestPurchase`    | (1) phase is `BetweenWaves`; (2) player within 8 studs of pedestal; (3) batteries ≥ price (re-read from config); (4) upgrade not maxed; (5) rate limit |
| `PunishProgress`     | (1) player is currently Punished; (2) accumulator advances at server's own rate, client value only nudges UI         |

### Distance / Range Checks

- **Attack range:** server checks distance to hit candidates. Anything > weapon range from the attacker's HRP is rejected.
- **Pedestal range:** ≤ 8 studs.
- **Anti-teleport:** if a player's HRP moves > 30 studs in 0.2s without a server-applied teleport, log + roll back to last validated position.

### Cooldown Checks

- All cooldowns use `os.clock()` *on the server*. Client cooldown timers are display-only.
- Negative time deltas (clock-skew attempts) → reject and log.

### Reward Validation

- `RewardService` is the only path to mutate batteries.
- Each reward call records `{player, amount, reason, timestamp}` so an audit log is trivial to add later.
- No "bonus" remote — the client never asks for a reward.

### DataStore Protection (Should-Have)

- Save only via `PlayerData`.
- All writes go through a single function that strips unknown keys.
- All reads validate `schemaVersion` and run migrations.
- A failed load disables saving for that session (see §14).

### Inventory / Upgrade Validation

- Upgrade prices are server-side constants. The server re-reads them at purchase time.
- Upgrade levels are clamped at max on every read and write.

### Shop Validation (Later)

- Cosmetic-only.
- Robux purchases use `MarketplaceService.ProcessReceipt` with `PurchaseGranted` / retry on `NotProcessedYet`.
- Receipt id stored to DataStore per player to deduplicate.

### Anti-Spam Checks

- `RateLimit.lua` token-bucket per `(player, remoteName)`.
- Defaults from §13 table. Exceeding the bucket → drop the request silently (no error, no log, except an aggregated count).

### Server-Time Snapshotting

- On `FreezeStarted`: server snapshots HRP positions at the same tick it broadcasts.
- On `FreezeEnded`: server checks delta against snapshot. Tolerance 4 studs (covers float error and minor jitter).

### What the Client May Be Trusted With

- "I want to do X" requests.
- UI optimism (preview actions before confirmation; rollback on rejection).
- Local FX (particles, camera shake, sound).
- Settings volumes and toggles.

### What the Client Must NEVER Be Trusted With

- The damage number.
- Which target was hit.
- Whether a cooldown elapsed.
- Whether it has currency.
- Whether its purchase succeeded.
- The Sleep Meter value.
- Whether a Freeze event began or ended.
- Whether a wave changed.
- Whether a round was won.
- Persisted player data.



---

## 22. Development Roadmap

Eight weeks. The vertical slice (one playable round end-to-end) is required by **end of Week 4**. Every week after Week 4 is polish + scope-add, in that order.

### Week 1 — Foundation

- **Goal:** Repo, Rojo, Studio plug-in, can place-down a working empty project that boots without errors.
- **Systems:** Rojo project, `Bootstrap.server.lua`, `Bootstrap.client.lua`, `Network.lua`, `Logger.lua`, `Signal.lua`, `Maid.lua`, `Tagging.lua`, basic `RoundService` skeleton (Lobby phase only).
- **Files touched:** all foundation files in §10.
- **Studio work:** create the place; install Rojo plug-in; sync; verify hierarchy matches §8.
- **Testing focus:** Rojo sync without errors; client receives a single test remote ping from server.
- **Definition of done:** I can press Play in Studio and see "[BOOT] Server up" + "[BOOT] Client up" in output, with no warnings.
- **Risks:** Rojo path mismatches between `default.project.json` and the source tree. Mitigation: build the `default.project.json` from the tree by hand and commit it before any code.

### Week 2 — Map Block-out + Player Spawn

- **Goal:** A walkable Bedroom block-out and a player who can spawn into it.
- **Systems:** `RoundService.Lobby` and `Prep` phases, `PlayerStateService` (just HP+spawn), spawn tagging via CollectionService.
- **Files touched:** `RoundService.lua`, `PlayerStateService.lua`, `GameConfig.lua`, `Tagging.lua`.
- **Studio work:** build the bedroom block-out (oversized parts, no meshes yet), tag `ToyboxSpawn` and the three `EnemySpawn` parts, place `LaundryBasket` part.
- **Testing focus:** join the place and spawn at the Toybox; walk the whole map; verify boundaries are solid; check StreamingEnabled doesn't break the small map.
- **Definition of done:** Two players can join, spawn at the Toybox, walk to every named area without falling out of bounds.
- **Risks:** Scale feels wrong. Mitigation: place a default Roblox dummy next to a Studio-imported real-world reference (a chair) and eyeball.

### Week 3 — Combat + One Enemy

- **Goal:** A player can attack a Shadow Toy and kill it.
- **Systems:** `CombatService`, `DamageService`, `HitboxQuery`, `ClientCombat`, `WeaponConfig`, `EnemyController` (skeleton), `ShadowToyAI` (Idle + Chase + Attack), `EnemyConfig`, `WaveService` (just `:SpawnOne` for now).
- **Files touched:** the entire Combat + NPC folders.
- **Studio work:** import or block-out Shadow Toy template; place it in `ServerStorage.EnemyTemplates`; add Popsicle-Stick Sword stand-in.
- **Testing focus:** swing connects when in range and misses when out of range; damage applies server-side; enemy dies and despawns; rate limit triggers if you spam.
- **Definition of done:** I attack a Shadow Toy with the 3-hit combo; it bites me back; one of us dies first.
- **Risks:** Hitbox query feels bad. Mitigation: use a forward `OverlapParams` cylinder, not a single ray. Tune range numerically before tuning visuals.

### Week 4 — Sleep Meter + Freeze + Hand (Vertical Slice)

- **Goal:** The signature mechanic works end to end. Vertical slice playable: kill enemies, meter rises, Freeze triggers, Hand grabs, Laundry Basket escape, respawn.
- **Systems:** `NoiseService`, `SleepMeterController`, `FreezeController`, `HandService`, `PunishService`, `PunishUIController`, `NoiseConfig`, `SleepMeterConfig`, `HandConfig`.
- **Files touched:** the noise/freeze/hand stack + UI.
- **Studio work:** import the Giant Hand model into `ServerStorage.BossTemplates`; set up `HandRig` rest position above the bed.
- **Testing focus:** spike the meter manually with `/noise 80`; see Yellow → Orange → Red → Freeze → Hand strike → Laundry Basket → escape → respawn. Repeat.
- **Definition of done:** A 90-second clip exists where two players play the loop end-to-end and one of them gets Hand-grabbed for being loud.
- **Risks:** Freeze feels unfair (camera-only motion triggers it). Mitigation: only check HRP world position delta, not look direction.

### Week 5 — Wave Loop + Upgrade Pedestals + HUD

- **Goal:** A complete 5-wave round, with upgrade pedestals between waves, end-of-round screen, Play Again.
- **Systems:** `WaveService` full implementation, `RoundService` all phases, `UpgradeService`, `UpgradeUIController`, `UpgradeConfig`, `RewardService`, `BatteryLedger`, `RoundEndController`, full HUD (`HUDController` + sub-controllers).
- **Files touched:** the full Round + Reward + Upgrade stack + UI controllers.
- **Studio work:** place 3 Upgrade Pedestal Models around the Toybox with ProximityPrompts; attach UI build paths.
- **Testing focus:** play 5 waves solo; verify battery counts match expected (§19); verify upgrade prices re-checked server-side; round-end screen shows correct stats; Play Again resets the round.
- **Definition of done:** A clean solo run from Wave 1 → Wave 5 → Win → Round End → Play Again works without errors. **This is MVP.**
- **Risks:** Boss fight too easy or impossible. Mitigation: reserve a half-day to playtest and tune `HandConfig` numbers.

### Week 6 — Polish Pass 1 (Look + Sound + Mobile)

- **Goal:** Make the vertical slice feel like a real game.
- **Systems:** `ClientFXService`, `SoundController`, `CameraEffects`, `MobileButtons`, simple animations.
- **Files touched:** all `Client/FX/`, `Client/Camera/`, `Client/Input/MobileButtons.lua`.
- **Studio work:** import P0 audio IDs into `audio_ids.lua`; place hero meshes (bed, desk, toybox); add the nightlight + window light; set `Lighting` properties for night mood.
- **Testing focus:** mobile play test on a real phone (or Studio's mobile emulator at 360×640); verify FPS ≥ 30 during a busy wave; Mobile buttons reachable with one thumb.
- **Definition of done:** First-time-user can complete a round on a phone without confusion.
- **Risks:** Performance dives. Mitigation: profile with `MicroProfiler`; check §20 budgets.

### Week 7 — Should-Haves: Plushie + Battery Pistol + DataStore

- **Goal:** Two playable classes, two weapons, and persistent batteries.
- **Systems:** Per-class config (extend `WeaponConfig`), simple class-pick UI on first round, `PlayerData` real DataStore impl.
- **Files touched:** `WeaponConfig.lua`, `PlayerData.lua`, new class controllers.
- **Studio work:** import Plushie character + retex; import Battery Pistol mesh; add a class-select pedestal at the Toybox.
- **Testing focus:** verify Plushie's noise reduction works; verify pistol cooldown & ammo; verify save-on-leave + load-on-join survives a server hop; verify load failure → no save.
- **Definition of done:** I can pick Plushie, kill Wave 1 quietly, leave, rejoin, and my battery balance is intact.
- **Risks:** DataStore corruption. Mitigation: schemaVersion gate + reject-and-default fallback (§14). Two days of buffer.

### Week 8 — Polish Pass 2 + Soft-Launch Prep

- **Goal:** Stable build playable by an outside group of testers (10–20 people).
- **Systems:** Bug-fix sprint; Loudness Report polish; loading screen; tutorial prompts (FTUE).
- **Files touched:** any with bugs from Week 7 playtests.
- **Studio work:** thumbnail + game icon; game page copy; final lighting pass.
- **Testing focus:** 4-player co-op stress test; full regression against the §24 checklist; exploit-simulator pass.
- **Definition of done:** A 10-person playtest produces zero stop-the-world bugs and at least 5 clip-worthy moments. Ship a private soft-launch link.
- **Risks:** Last-minute scope add. Mitigation: feature freeze on Day 1 of Week 8. Anything not done by then ships post-soft-launch.

### Roadmap Summary Diagram

```mermaid
gantt
    title Toybox After Dark — 8 Week Plan
    dateFormat  YYYY-MM-DD
    section Foundation
    Rojo + Bootstrap            :a1, 2026-06-01, 7d
    Map Block-out               :a2, after a1, 7d
    section Vertical Slice
    Combat + Shadow Toy         :b1, after a2, 7d
    Sleep Meter + Hand (SLICE)  :b2, after b1, 7d
    section MVP
    Wave Loop + UI (MVP DONE)   :c1, after b2, 7d
    section Polish
    Polish Pass 1               :d1, after c1, 7d
    Plushie + Pistol + DataStore:d2, after d1, 7d
    Polish 2 + Soft Launch      :d3, after d2, 7d
```

---

## 23. First 25 Implementation Tasks

These are the first 25 tasks in build order. Each is small enough to complete in one or two sittings. The sequence enforces the §22 roadmap.

### Task 1 — Initialize Repository and Rojo Project

- **Files:** `default.project.json`, `.gitignore`, `README.md`
- **Output:** A buildable empty Rojo project, version-controlled.
- **Dependencies:** none
- **Test:** `rojo serve` starts; `rojo build` produces a `.rbxlx`.
- **Risk:** Low
- **DoD:** `rojo build -o ToyboxAfterDark.rbxlx` produces a non-empty file with the §8 hierarchy.

### Task 2 — Add Shared Utilities

- **Files:** `Shared/Util/Signal.lua`, `Maid.lua`, `Logger.lua`, `RateLimit.lua`, `Tagging.lua`, `TweenHelper.lua`
- **Output:** Stateless utility modules.
- **Dependencies:** Task 1
- **Test:** Unit-style assertions in a temporary test script that gets deleted before Week 2 ends.
- **Risk:** Low
- **DoD:** Each module loads via `require` without error and basic API works.

### Task 3 — Add Network Module + Remotes Bootstrap

- **Files:** `Shared/Network/Network.lua`
- **Output:** A single source of truth for remote names and the folders they live in. On server require, it builds the folder hierarchy under `ReplicatedStorage.Remotes`.
- **Dependencies:** Task 2
- **Test:** Server creates folders. Client `:Get("RequestAttack")` returns the same RemoteEvent instance.
- **Risk:** Low
- **DoD:** All §13 remotes exist after server boot; Studio shows the tree.

### Task 4 — Server Bootstrap

- **Files:** `Server/Bootstrap.server.lua`
- **Output:** Single entry point that requires services in order. For now, only `Network`.
- **Dependencies:** Task 3
- **Test:** Output shows `[BOOT] Server up`. Zero warnings.
- **Risk:** Low
- **DoD:** Pressing Play emits the boot log and no errors.

### Task 5 — Client Bootstrap + Loading Screen

- **Files:** `Client/Bootstrap.client.lua`, `ReplicatedFirst/LoadingScreen.client.lua`
- **Output:** Loading screen shows; client waits for Remotes; `[BOOT] Client up` logs.
- **Dependencies:** Task 4
- **Test:** Loading screen visible briefly; HUD root cleared.
- **Risk:** Low
- **DoD:** Both client and server boot logs visible; no missing-instance errors.

### Task 6 — All Config Files (Stubs)

- **Files:** all `Shared/Config/*.lua` listed in §9
- **Output:** Configs return tables with the values referenced in §17–§19.
- **Dependencies:** Task 2
- **Test:** Each `require()` returns a table; spot-check fields exist.
- **Risk:** Low — mostly typing.
- **DoD:** All configs require cleanly. No service depends on them yet.

### Task 7 — Round State Machine (Skeleton)

- **Files:** `Server/Rounds/RoundStateMachine.lua`, `Server/Services/RoundService.lua`
- **Output:** State machine with phases `Lobby`, `Prep`, `Wave`, `BetweenWaves`, `Boss`, `RoundEnd`. `RoundService` cycles through them on a timer (no gameplay yet — just transitions and `RoundStateChanged` broadcasts).
- **Dependencies:** Task 6, Task 4
- **Test:** Output logs each phase change; client receives `RoundStateChanged`.
- **Risk:** Medium — state machine bugs are subtle.
- **DoD:** Server cycles Lobby → Prep → Wave (10s) → BetweenWaves → Wave → … → RoundEnd → Lobby loop without stopping.

### Task 8 — Bedroom Block-out (Studio)

- **Files:** `assets/map/Bedroom.rbxm` (committed binary), Studio manual edit
- **Output:** Walkable bedroom block-out: floor, 4 walls, bed (oversized cube), desk (oversized cube), closet (cube + opening), toybox (cube), book stack (3 stacked cubes), boundaries.
- **Dependencies:** Task 1
- **Test:** Player can walk every named area without falling out.
- **Risk:** Low — block-out only.
- **DoD:** Map matches the §7 ASCII diagram approximately.

### Task 9 — Spawn Tagging + Player Spawn

- **Files:** `PlayerStateService.lua`, manual tagging in Studio
- **Output:** Tag the Toybox part `PlayerSpawn`, the 3 enemy spawn parts `EnemySpawn`. `PlayerStateService` listens for `PlayerAdded`, sets HP, and teleports the character to a `PlayerSpawn`.
- **Dependencies:** Tasks 7, 8, plus `Tagging.lua`
- **Test:** Two players join — both spawn at the Toybox.
- **Risk:** Low
- **DoD:** Joining always spawns at the Toybox.

### Task 10 — Player State Replication

- **Files:** `PlayerStateService.lua` (extend), `Types/PlayerState.lua`
- **Output:** Server holds per-player state; broadcasts `PlayerStateUpdated` diffs to that player only.
- **Dependencies:** Task 9
- **Test:** Damage the player via a debug command; client receives an update.
- **Risk:** Low
- **DoD:** Client `print` of received state shows correct HP after a manual damage call.

### Task 11 — HUD Skeleton (Health + Wave + Battery)

- **Files:** `Client/Controllers/HUDController.lua`, `Client/UI/UIBuilder.lua`, `Assets/UITemplates.rbxmx` (or in-code build)
- **Output:** Health bar, Wave counter, Battery counter visible on screen. Bound to `PlayerStateUpdated` and round-state events.
- **Dependencies:** Task 10
- **Test:** Force HP and battery changes via commands; HUD updates.
- **Risk:** Low
- **DoD:** All three elements visible and reactive.

### Task 12 — Damage Service

- **Files:** `Server/Combat/DamageService.lua`
- **Output:** `Apply(target, amount, source) -> died: bool`. Updates Humanoid health for NPCs and `PlayerStateService` for players. Emits `OnDeath`.
- **Dependencies:** Task 10
- **Test:** Damage a placeholder Part-Humanoid; observe HP drop and death.
- **Risk:** Low
- **DoD:** Calling `Apply` works for both player and NPC targets.

### Task 13 — Hitbox Query Helper

- **Files:** `Server/Combat/HitboxQuery.lua`
- **Output:** `QueryFront(player, range, halfWidth) -> {Humanoid}`. Uses `OverlapParams` with `WhitelistDescendantsInstances` of an Enemies folder.
- **Dependencies:** Task 12
- **Test:** Stand a placeholder enemy in front and behind; only front-facing query returns it.
- **Risk:** Medium — easy to use wrong overlap shape.
- **DoD:** Returns a list of distinct Humanoids in front of the player within range.

### Task 14 — Combat Service (Attack Validation)

- **Files:** `Server/Combat/CombatService.lua`
- **Output:** Listens for `RequestAttack`. Validates phase, alive, cooldown, combo index, rate limit. Calls `HitboxQuery`. Calls `DamageService.Apply`. Sends `AttackConfirmed`.
- **Dependencies:** Tasks 12, 13, plus `RateLimit.lua`
- **Test:** Spam attack remote — only valid swings register.
- **Risk:** Medium — combo state machine is the trickiest piece.
- **DoD:** A 3-hit combo lands within window; out-of-window resets to swing 1; spam is dropped silently.

### Task 15 — Client Combat (Animation + Request)

- **Files:** `Client/Combat/ClientCombat.lua`, `Client/Input/InputBinder.lua`
- **Output:** Mouse/tap fires `RequestAttack`. Plays a placeholder swing animation locally.
- **Dependencies:** Task 14, plus a temporary swing animation (built in Roblox's Animator or marketplace)
- **Test:** Click → server logs an attack; an animation plays.
- **Risk:** Low
- **DoD:** Visual swing visible; server validates and confirms.

### Task 16 — Shadow Toy Template + Enemy Controller Skeleton

- **Files:** `ShadowToy.rbxm` in `ServerStorage`, `Server/NPC/EnemyController.lua`, `Server/NPC/ShadowToyAI.lua`, `Server/NPC/PathHelper.lua`
- **Output:** A debug command `/spawnshadow` clones a Shadow Toy at a tagged spawn point; `EnemyController` ticks it through Idle → Chase → Attack states.
- **Dependencies:** Tasks 6, 12, 13
- **Test:** Spawn one; it walks toward you; bites you; you can hit it back.
- **Risk:** Medium — pathfinding edge cases.
- **DoD:** Two-way combat with a single Shadow Toy works.

### Task 17 — Wave Service

- **Files:** `Server/Services/WaveService.lua`
- **Output:** `:StartWave(n)` reads `WaveConfig`, spawns enemies according to pacing, fires `WaveStarted` and `WaveCleared`. Tracks alive count.
- **Dependencies:** Task 16
- **Test:** Run Wave 1 (4 enemies); confirm only 1 alive at a time; Wave 2 (6 enemies, 2 alive).
- **Risk:** Medium
- **DoD:** Five waves run when triggered manually; `WaveCleared` fires when alive=0 and all spawned.

### Task 18 — RoundService Wires to WaveService

- **Files:** `RoundService.lua` (extend)
- **Output:** Phase `Wave` calls `WaveService:StartWave(currentWave)`; phase `BetweenWaves` runs after. Wave 5 routes to `Boss` phase (placeholder for now).
- **Dependencies:** Task 17
- **Test:** Full round runs through 5 waves automatically.
- **Risk:** Low
- **DoD:** Going from start to RoundEnd works end-to-end without manual commands.

### Task 19 — Reward Service (Round-Scoped Ledger)

- **Files:** `Server/Rewards/BatteryLedger.lua`, `Server/Services/RewardService.lua`
- **Output:** Per-kill +1, per-wave-clear bonus, server-authoritative. Updates `PlayerStateService.round.roundBatteries` and broadcasts.
- **Dependencies:** Tasks 17, 10
- **Test:** Kill enemies → counter rises; clear wave → bonus added.
- **Risk:** Low
- **DoD:** Battery counter HUD matches expected total per §19.

### Task 20 — Noise Service + Sleep Meter UI

- **Files:** `Server/Services/NoiseService.lua`, `Client/Controllers/SleepMeterController.lua`
- **Output:** Server tracks noise (0–100) with decay; broadcasts at 5 Hz. Combat hooks into `NoiseService:Add(amount, source)`. Client renders a top-of-screen meter that lerps.
- **Dependencies:** Tasks 14, 11
- **Test:** Spam attacks → meter rises. Stop attacking → meter decays.
- **Risk:** Medium — bar smoothness is a feel issue.
- **DoD:** Meter is visible, smooth, and clearly tied to player actions.

### Task 21 — Freeze Event + Punish Loop

- **Files:** `NoiseService.lua` (extend), `Client/Controllers/FreezeController.lua`, `Server/Services/PunishService.lua`, `Client/Controllers/PunishUIController.lua`
- **Output:** Threshold 90 → `FreezeStarted` fires. Server snapshots positions, waits 4s, checks deltas. Movers go to Laundry Basket via `PunishService` for a 10-second tap-to-mash escape, then respawn.
- **Dependencies:** Task 20
- **Test:** Spike noise to 95 via `/noise 95`; FREEZE overlay shows; moving sends you to the basket; mashing returns you.
- **Risk:** Medium — easy to make Freeze feel unfair.
- **DoD:** Two distinct outcomes (held still = stay; moved = grabbed) work reliably.

### Task 22 — Hand Service (Boss Strike)

- **Files:** `Server/Services/HandService.lua`, `HandRig` Model in Workspace, `HandConfig.lua`
- **Output:** Hand telegraphs (1.5s red shadow), Tweens down (0.4s strike), grabs anyone in the shadow at impact, retreats (3.0s recovery, wrist takes damage).
- **Dependencies:** Task 21
- **Test:** Trigger via `/handstrike`. Stand in or out of the shadow; verify outcomes. Damage the wrist; verify HP drops.
- **Risk:** Medium — physics avoidance + cinematic timing.
- **DoD:** Hand cycle is clean and clip-worthy.

### Task 23 — Boss Wave (Wave 5)

- **Files:** `WaveService.lua` (extend), `RoundService.lua` (Boss phase)
- **Output:** Wave 5 starts the Hand fight + drips 6 Shadow Toys. Win condition: Hand HP = 0. Lose condition: all players down.
- **Dependencies:** Task 22
- **Test:** Reach Wave 5; defeat or die to the Hand.
- **Risk:** Medium — balance.
- **DoD:** Round ends with Win or Lose state via the Hand.

### Task 24 — Upgrade Pedestals + UI

- **Files:** `Server/Services/UpgradeService.lua`, `Client/Controllers/UpgradeUIController.lua`, place 3 pedestal Models in Workspace tagged `UpgradePedestal`, attach ProximityPrompts.
- **Output:** During `BetweenWaves`, walking up to a pedestal opens a 3-card upgrade screen. Buying applies the upgrade, debits batteries, plays a confirm sting.
- **Dependencies:** Task 19
- **Test:** Buy each upgrade; verify damage/HP/noise effects in the next wave.
- **Risk:** Low
- **DoD:** A solo player can clear Wave 1, buy an upgrade, and feel it in Wave 2.

### Task 25 — Round End Screen + Play Again

- **Files:** `Client/Controllers/RoundEndController.lua`, `RoundService.lua` (`RoundEnded` payload with Loudness Report)
- **Output:** Shows Win/Lose, wave reached, batteries earned, a Loudness Report (top noise contributor), and a Play Again button that resets to Lobby phase.
- **Dependencies:** Tasks 18, 19, 20, 23
- **Test:** Finish a round → screen appears with correct stats → Play Again → new round starts cleanly.
- **Risk:** Low
- **DoD:** **MVP COMPLETE.** A full round can be played start-to-finish-to-restart with no errors.

### What's Explicitly NOT in the First 25

- DataStore (post-Task 25, Week 7).
- Plushie / second class.
- Battery Pistol / second weapon.
- Squeaker / second enemy.
- Audio + animation polish (Week 6).
- Mobile button polish (Week 6).
- Shop, cosmetics, mastery, quests (later expansion).
- Anything Cursed-Toy-related (later expansion).

---

## 24. Testing Plan

Optimised for a one-or-two-person team. Manual + scripted, no test framework dependency.

### Daily Solo Test (5 minutes, end of every day)

1. `rojo build`, open in Studio, press Play.
2. Verify boot logs appear with no warnings.
3. Spawn at Toybox. Walk one lap.
4. Hit `/wave 1` (debug). Kill all enemies. Confirm batteries.
5. Hit `/noise 95`. Confirm Freeze. Stand still. Confirm "no grab."
6. Hit `/noise 95` again. Move. Confirm grab → Laundry Basket → escape → respawn.
7. Hit `/wave 5`. Survive or die. Confirm Round End screen → Play Again.

If anything in this list breaks, fix it before adding new code.

### Local Server Multiplayer Test (15 minutes, end of every week)

1. Start a 2-player local server in Studio.
2. Have both players join.
3. Both run a clean round end-to-end.
4. One player intentionally goes loud → verify their noise gets the others Hand-grabbed.
5. One player leaves mid-round → verify the round continues.
6. The remaining player loses → verify Round End shows correctly.

### Movement Tests

- Walk every map area. No fall-out. No sticky corners.
- Jump on every cover prop. No infinite-jump glitches.
- Dash forward, backward, sideways. Never clips through a wall. Cooldown displays correctly.
- Dash during Freeze → rejected, no movement.

### Combat Tests

- 3-hit combo from front. All hits register.
- Swing 1, wait 0.7s, swing 2 → swing 2 should reset to swing 1 (combo window expired).
- Spam attack at max rate → server only registers ≤ 8/sec; rest dropped silently.
- Swing range edge (5.9 vs 6.1 studs from enemy) → 5.9 hits, 6.1 misses.
- Swing while a wall is between you and target → misses (overlap params should respect the wall via raycast filter; if not, document and add a follow-up task).

### Enemy AI Tests

- Spawn 4 Shadow Toys → max 4 alive at once, never 5.
- Stand on book stack → enemies path around or queue up below; they don't levitate.
- Kill all enemies → wave clears within 1 second.
- Stand inside an enemy → bite still resolves at 2 studs.

### Wave Tests

- All 5 waves run in sequence with the correct enemy counts.
- BetweenWaves shows for 15 seconds (or until all players are at the Toybox — later).
- Wave 5 routes to Boss, not BetweenWaves.

### UI Tests

- HP bar matches `PlayerStateUpdated.hp`.
- Battery counter matches server ledger.
- Sleep Meter never goes < 0 or > 100.
- Freeze overlay shows for the full 4 seconds.
- Upgrade screen shows correct prices; buying re-checks server-side; trying to buy without enough batteries → error toast.
- Round End screen shows correct stats. Play Again restarts cleanly.
- All UI is readable on a 360×640 mobile emulator.

### Saving Tests (Should-Have phase only)

- Earn 50 batteries → leave → rejoin → 50 batteries restored.
- Crash the server (`game:Shutdown()`) → players reconnect, data intact.
- Simulate DataStore failure (rename data store key on read) → load defaults; in-session saves are blocked; rejoining a working state restores correctly.
- Schema migration: write a v1 profile manually, set current version to 2, add a v1→v2 migration, verify load applies it.

### Performance Tests

- Open `View → Stats → MicroProfiler`. Record a 60-second Wave 4 + Boss session.
- Server step ≤ 10 ms average, ≤ 16 ms p99.
- Client framerate ≥ 30 on a mid-tier mobile, ≥ 60 on PC.
- Memory after 30 minutes of continuous play ≤ 800 MB. Watch for monotonic growth.
- RemoteEvent throughput ≤ 30 KB/s/player. If higher, audit `NoiseChanged` cadence.

### Exploit Simulation Tests

- Use a test client that fires `RequestAttack` 100/sec → server should register ≤ 8/sec; no errors.
- Fire `RequestAttack` from outside hit range of any enemy → 0 damage applied, no exception.
- Fire `RequestPurchase` for an upgrade with batteries=0 → rejected.
- Fire `RequestPurchase` from > 8 studs of pedestal → rejected.
- Try to teleport via remote-fired velocity → `AssemblyLinearVelocity` bounded; no large displacement.
- Fire `RequestDash` 50/sec → server only respects 1/3-sec cooldown.

### Regression Checklist (run every Friday)

| Item                                                                | Pass? |
| ------------------------------------------------------------------- | ----- |
| Studio Play boots without warnings                                  |       |
| Player spawns at Toybox                                             |       |
| Combat 3-hit combo lands and resets correctly                       |       |
| Wave 1 → Wave 5 runs cleanly with correct enemy counts              |       |
| Sleep Meter rises and decays correctly                              |       |
| Freeze triggers at 90; held-still players stay; movers grabbed      |       |
| Hand telegraph visible; strike grabs only players inside shadow     |       |
| Laundry Basket escape works                                         |       |
| Boss wave win and lose both end the round correctly                 |       |
| Upgrades cost the right amount, max out at correct level            |       |
| Round End screen accurate; Play Again restarts                      |       |
| Mobile play works at 360×640                                        |       |
| Two-player co-op completes a round                                  |       |
| Player leaving mid-round doesn't crash the server                   |       |
| Server step time ≤ 16 ms p99 in a busy wave                         |       |
| No memory growth over 10 minutes idle                                |       |

### Test Data / Debug Commands

Available to allow-listed UserIds via chat:

| Command            | Effect                                     |
| ------------------ | ------------------------------------------ |
| `/wave N`          | Skip to wave N                             |
| `/noise N`         | Set Sleep Meter to N (0–100)                |
| `/grab`            | Force-trigger a Hand strike on you          |
| `/skip`            | Force-end current wave                      |
| `/heal`            | Reset HP to max                             |
| `/give N`          | Give N batteries                            |
| `/spawnshadow`     | Spawn one Shadow Toy at the nearest spawn   |
| `/dump`            | Print current `RoundService` state to log   |

These commands are removed (or gated to a build flag) before public release.

---

## 25. Final Recommendation

### 1. Final Chosen Game Direction

**Round-based arena wave-survival** with the Sleep Meter / Freeze / Giant Hand mechanic as the signature overlay. Solo and 1–4 player private-server co-op. **Toybox After Dark** branding kept.

### 2. Final Theme

**Stylized toy horror.** Tiny toys in a giant midnight bedroom. Soft moonlight, warm toybox glow, red Freeze warning. No gore. Cute-but-creepy reads.

### 3. Final MVP Scope

| Element            | MVP Decision                                                     |
| ------------------ | ---------------------------------------------------------------- |
| Map                | Bedroom (single arena)                                            |
| Player class       | Action Figure                                                     |
| Weapon             | Popsicle-Stick Sword (3-hit combo)                                |
| Ability            | Dash                                                              |
| Enemy              | Shadow Toy                                                        |
| Wave count         | 5 (Wave 5 = Giant Hand boss)                                      |
| Currency           | Batteries (round-scoped only in MVP)                              |
| Upgrades           | 3 pedestals × 3 upgrade types, max 2–3 levels each                |
| Persistence        | None in MVP. DataStore added in Should-Have (Week 7).             |
| Multiplayer        | 1–4 via private server. No public matchmaking.                    |
| Cosmetics / Shop   | None.                                                             |
| Cursed Toy         | None (later expansion).                                           |
| Other minigames    | None (later expansion).                                           |

### 4. Final Rojo Structure Summary

```
src/
  ReplicatedStorage/Shared/   (Config, Types, Util, Network)
  ReplicatedStorage/Assets/   (visual templates only)
  ServerScriptService/Server/ (Bootstrap, Services, Combat, NPC, Rounds, Rewards, Data)
  ServerStorage/              (EnemyTemplates, WeaponTemplates, BossTemplates, MapPieces)
  StarterPlayer/.../Client/   (Bootstrap, Controllers, Input, Camera, UI, Movement, FX, Combat)
  StarterGui/                 (MainUI built at runtime)
  ReplicatedFirst/            (LoadingScreen)
```

Single `default.project.json` (provided in §9). Map is committed as `assets/map/Bedroom.rbxm` and pulled into Workspace by the project file's `$path` (or imported once and version-controlled as a binary).

### 5. Final Roblox Studio Hierarchy Summary

`Workspace.Map` (manual, anchored geometry + tagged interactables) + `Workspace.HandRig` (Tween-driven boss) + `Workspace.VFX` (runtime effects) + `Workspace.Debug`. Everything else is generated by Rojo. Scripts live in `ServerScriptService.Server` and `StarterPlayer.StarterPlayerScripts.Client`. Templates live in `ServerStorage`. No physics piles, no unanchored decoration.

### 6. Most Important Systems

In ranked order — these are the systems whose failure ends the project:

1. **NoiseService + Freeze + Hand** — the signature mechanic. Without this the game has no identity.
2. **CombatService + DamageService + HitboxQuery** — the core verb. Must feel good and must be exploit-resistant.
3. **RoundService + WaveService** — without a round loop, there's nothing to play.
4. **PlayerStateService** — the truth-source for player gameplay state.
5. **RewardService + UpgradeService** — the engagement hook (forward-momentum).

### 7. Biggest Risks

| Risk                                     | Severity | Mitigation                                                                  |
| ---------------------------------------- | -------- | --------------------------------------------------------------------------- |
| Freeze feels unfair                      | High     | HRP-only delta check, generous tolerance, clear telegraph + sting          |
| Combat feels mushy                       | High     | Weekly tuning passes; keep numbers in `WeaponConfig`                        |
| Mobile performance dips                  | High     | Enforce §20 budgets; profile every Friday                                   |
| Scope creep (more classes, more enemies) | High     | §5 list is the contract; deviating requires a written justification         |
| Pathfinding stutter                      | Medium   | Cap repaths to 0.5s/enemy; alive cap of 4                                  |
| Hand feels random                        | Medium   | Targeting always picks loudest player; show a clear telegraph               |
| Network exploits                         | Medium   | §13 + §21 rules; rate limits; server queries                                |
| DataStore wipe on first save (post-MVP)  | High     | Failed-load → no-save flag; schemaVersion gate                              |
| Last-minute polish overrun in Week 8     | Medium   | Hard feature freeze on Day 1 of Week 8                                      |

### 8. What to Build First

In one sentence: **build the loop end-to-end before you build any one part well.** Specifically: Tasks 1–25 in §23 in order. Do not jump ahead. Do not polish art before Week 6.

The ground-zero priorities in build order:

1. Rojo + Bootstrap (Task 1–5) so everything else has a home.
2. Configs (Task 6) so no magic numbers leak into services.
3. Map block-out + spawning (Task 8–9) so there's a place to play.
4. Combat + one enemy (Task 12–16) so there's something to do.
5. Sleep Meter + Freeze + Hand (Task 20–22) so the game has identity.
6. Wave loop + upgrades + round end (Task 17–19, 23–25) so it's a *game*.

### 9. What NOT to Build Yet

- Cursed Toy social-deduction.
- More than one minigame type. The wave loop *is* the minigame.
- More than one player class.
- More than one enemy type.
- More than one weapon.
- A separate lobby place.
- Public matchmaking.
- Cosmetics shop, gamepasses, monetization.
- Daily quests, mastery, account level.
- Multiple maps.
- Pets, trading, clans, ranked.
- Voice chat features.
- Custom character controllers.
- Free-models / Toolbox imports without inspection.

### 10. The Exact Next Step

> **Create the GitHub repository for this project and commit:**
>
> 1. This `PROJECT_BLUEPRINT.md` at the repo root (or under `docs/`).
> 2. The `default.project.json` from §9.
> 3. An empty `src/` tree matching §9.
> 4. A short `README.md` pointing to the blueprint.
> 5. A `.gitignore` for Roblox / VS Code (`*.rbxlx`, `*.rbxlx.lock`, `*.rbxl.lock`, `.vscode/`, `*.rbxlx.bak`).
>
> Then start Task 1 in §23. Do not start Task 2 until Task 1's DoD passes.

---

*End of `PROJECT_BLUEPRINT.md`. Treat the §5 scope list and the §22 roadmap as binding contracts. Every new idea gets routed through the §5 lists first; if it isn't already in MVP Must-Have, it doesn't get built this prototype.*
