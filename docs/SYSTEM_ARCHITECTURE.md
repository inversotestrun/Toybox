# SYSTEM_ARCHITECTURE.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §11 + §12.
> System catalog and interaction diagrams. For specific networking, security, and performance rules, see [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md). For where each file lives, see [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md).

---

## 1. System Catalog

Each system has a single **purpose**, a clear **server / client split**, and a list of **files**. Read top-down: upper services drive lower ones.

### 1.1 GameState (RoundService)

- **Purpose:** Central authority on what phase the game is in: `Lobby`, `Prep`, `Wave`, `BetweenWaves`, `Boss`, `RoundEnd`
- **Server:** owns the state, broadcasts `RoundStateChanged`
- **Client:** subscribes, drives UI transitions
- **Dependencies:** `WaveService`, `RewardService`, `NoiseService`
- **Files:** `RoundService.lua`, `Rounds/RoundStateMachine.lua`
- **Edge cases:** last player leaves → reset to Lobby; mid-round joiner → spectator until next wave
- **MVP:** Lobby → Wave → BetweenWaves → Boss → RoundEnd

### 1.2 Round / Wave (WaveService)

- **Purpose:** spawn the right enemies at the right time per wave
- **Server:** reads `WaveConfig`, clones from `ServerStorage/EnemyTemplates`, registers with `EnemyController`
- **Files:** `WaveService.lua`, `EnemyController.lua`, `ShadowToyAI.lua`, `PathHelper.lua`
- **Events:** `WaveStarted(n, total)`, `WaveCleared(n, awards)`
- **Edge cases:** stuck enemy → 10s no-progress timeout despawns it; player dies mid-wave → wave continues for living players
- **MVP:** 5 waves hardcoded; round-robin across the 3 spawn zones

### 1.3 PlayerData (PlayerStateService)

- **Purpose:** per-player live state — HP, batteries, dash CD, owned upgrades
- **Server:** holds `{[player] = state}`, broadcasts diffs only to that player
- **Client:** receives `PlayerStateUpdated` partial diffs
- **Dependencies:** `RewardService`, `UpgradeService`, `DamageService`
- **MVP:** round-only (resets on round end). Persistent via `PlayerData` in Should-Have.

### 1.4 Movement

- **Purpose:** default Humanoid traversal + a Dash ability
- **Server:** validates `RequestDash` (cooldown, not Frozen, not Punished); applies bounded velocity
- **Client:** plays the dash visual; sends remote
- **Files:** `DashController.lua` (client), `CombatService.lua` (server-side dash handling)

### 1.5 Combat (CombatService + DamageService + HitboxQuery)

- **Purpose:** apply damage to enemies and players
- **Server:** validates attack remote (cooldown, range, anim phase); does its own `OverlapParams` query; applies damage
- **Client:** plays animation + visual swing arc; sends `RequestAttack(swingIndex, t)` — never targets, never damage
- **Files:** `ClientCombat.lua`, `CombatService.lua`, `DamageService.lua`, `HitboxQuery.lua`
- **MVP:** one weapon, 3-hit combo, no parry

### 1.6 Weapon / Ability

- **Purpose:** define weapon stats and special moves; cooldowns
- **Server:** reads `WeaponConfig`; owns ability cooldowns
- **MVP:** Sword + Dash only. Per-class kits in Later Expansion.

### 1.7 Damage / Health

- **Purpose:** single chokepoint for HP changes
- **Server:** `DamageService:Apply(target, amount, source)` → emits `OnDamage`/`OnDeath`
- **Edge cases:** invuln window after Hand grab; self-damage from boss splash allowed (60% of full)

### 1.8 NPC AI

- **Purpose:** drive Shadow Toy behavior cheaply
- **Server:** **single Heartbeat tick** in `EnemyController` walks all alive enemies through their state machine; repaths throttled to 0.5s
- **States:** `Idle → Chase → Attack → Recovery → Dead`
- **Edge cases:** path fails → straight-line fallback; stuck > 3s → repath; > 6s → despawn

### 1.9 Enemy Spawning

- **Purpose:** place enemies in the world per wave
- **Server:** `WaveService` reads `EnemySpawn`-tagged Parts and clones from `ServerStorage`

### 1.10 Sleep Meter / Noise (NoiseService) — **SIGNATURE SYSTEM**

- **Purpose:** track total noise; trigger Freeze and Hand events
- **Server:** holds `noise` (0–100). Every noisy event calls `NoiseService:Add(amount, source)`. Decays at 1.5/sec when below 60. Crossing thresholds emits `NoiseThresholdHit(level)`.
- **Client:** `SleepMeterController` reads broadcast at 5 Hz and lerps the bar
- **Thresholds:** 0–40 Green; 40–70 Yellow; 70–90 Orange (warning sting); 90+ Red Freeze; sustained 100 → Hand strike
- **Edge cases:** multiple sources in one tick → batched, single broadcast; Freeze cannot retrigger within 8s
- **MVP:** required for the game to feel like Toybox After Dark

### 1.11 Freeze

- **Purpose:** force all players still for 3–4 seconds; punish movers
- **Server:** snapshots positions on `NoiseThresholdHit("Freeze")`, waits 4s, checks deltas; > 4 studs → `PunishService:GrabPlayer(player)`
- **Client:** red overlay + audio sting

### 1.12 Reward (RewardService + BatteryLedger)

- **Purpose:** server-authoritative battery awards
- **Triggers:** kill (+1), wave clear (+5/+8/+10/+12), boss (+20), quietness bonus (+5 if meter < 30%)
- **MVP:** in-memory ledger only. Persistent via `PlayerData` later.

### 1.13 Upgrade (UpgradeService)

- **Purpose:** spend batteries between waves at pedestals
- **Server:** validates phase + proximity (≤ 8 studs) + batteries + max-level on `RequestPurchase`
- **Client:** `UpgradeUIController` shows 3-card screen during BetweenWaves
- **MVP upgrades:** Sharper Stick (+10% dmg, max 3), Tougher Plastic (+15 HP, max 3), Soft Soles (-25% noise, max 2)

### 1.14 Shop — NOT in MVP

Stub the file, no UI. Later: cosmetics-only, Robux-priced.

### 1.15 Objective

Win = clear Wave 5 (boss). Lose = all players down. Lives inside `RoundService`; not its own service.

### 1.16 UI

Client only. Each UI element has its own controller. MVP screens: HUD, FreezeOverlay, UpgradeScreen, RoundEndScreen, PunishUI.

### 1.17 Audio / VFX

Client only for visuals; server fires events. Limits: ≤ 8 active particle emitters per client; SFX polyphony ≤ 6 voices for combat.

### 1.18 Debug / Admin

Server: chat commands gated to UserId allow-list — `/wave N`, `/noise N`, `/grab`, `/skip`, `/heal`, `/give N`, `/spawnshadow`, `/dump`. Client: F9 dev overlay (FPS, server tick, current noise). Removed (or build-flag-gated) before public release.

---

## 2. Interaction Diagrams

### 2.1 Overall system dependency graph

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

`Bootstrap.server` is the only thing that imports services in order. `Network.lua` is shared and used by both ends. AI cannot directly call `RewardService` — it kills, `WaveService` notices, `RewardService` is invoked.

### 2.2 Client–server gameplay flow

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

The client **never** tells the server who got hit. The server queries the world itself and only echoes results back for FX. Security backbone.

### 2.3 Combat flow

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

### 2.4 Enemy spawn and AI flow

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

**One** Heartbeat connection, not one per enemy.

### 2.5 Wave / round flow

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

### 2.6 Reward and progression flow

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

Every battery in the game flows through `RewardService` → `BatteryLedger`. Single source of truth.

### 2.7 UI update flow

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

UI is reactive. Controllers do not poll. Each subscribes to one or two remotes and updates only its element.

### 2.8 Data save / load flow (post-MVP)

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

**Critical safety rule:** if load fails, do NOT save during that session. Saving over a failed-load is the #1 way to wipe player data.

---

## 3. Cross-references

- File and module layout → [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md)
- Networking specifications → [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md)
- Schedule and tasks → [`ROADMAP.md`](./ROADMAP.md)
