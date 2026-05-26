# TECHNICAL_DESIGN.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §13 + §14 + §20 + §21.
> Networking, data, performance budgets, and exploit-prevention rules for Toybox After Dark.
> System-level architecture is in [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md). File layout is in [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md).

---

## 1. Networking and Remotes

### 1.1 Folder layout (created at boot by `Network.lua`)

```
ReplicatedStorage/Remotes/
├── Combat/
│   ├── RequestAttack            (RemoteEvent, client→server)
│   ├── RequestDash              (RemoteEvent, client→server)
│   ├── AttackConfirmed          (RemoteEvent, server→client)
│   ├── PunishProgress           (RemoteEvent, bidirectional)
│   └── DamageDealt              (RemoteEvent, server→client visual)
├── Round/
│   ├── RoundStateChanged        (RemoteEvent)
│   ├── WaveStarted
│   ├── WaveCleared
│   ├── PlayerStateUpdated
│   ├── NoiseChanged
│   ├── FreezeStarted
│   ├── FreezeEnded
│   ├── HandTelegraph
│   └── RoundEnded
├── Upgrade/
│   ├── RequestPurchase          (RemoteEvent, client→server)
│   └── PurchaseResult           (RemoteEvent, server→client)
└── UI/
    └── ToggleHUD                (debug only)
```

### 1.2 Remote specifications

| Remote               | Type  | Direction | Payload                                            | Validation                                                                                          | Rate limit            |
| -------------------- | ----- | --------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------- |
| `RequestAttack`      | Event | C→S       | `swingIndex (1\|2\|3), t: number`                  | Phase ∈ {Wave, Boss}; alive; not Frozen; not Punished; cooldown elapsed (server clock); valid combo index | 8/sec, burst 3        |
| `RequestDash`        | Event | C→S       | (none)                                             | Cooldown 3s elapsed; not Frozen; not Punished; alive                                                | 2/sec, burst 1        |
| `AttackConfirmed`    | Event | S→C       | `swingIndex, hitCount, hitTypes: {string}`         | n/a (server-authoritative)                                                                          | n/a                   |
| `PunishProgress`     | Event | C↔S       | `progress: 0..1` (client → server every 0.2s)      | Server uses its own accumulator; client value only nudges UI                                        | 5/sec server-side     |
| `DamageDealt`        | Event | S→C       | `targetType, position: Vector3`                    | n/a                                                                                                 | n/a                   |
| `RoundStateChanged`  | Event | S→C       | `phase: string, payload: table`                    | n/a                                                                                                 | n/a                   |
| `WaveStarted`        | Event | S→C       | `waveNum, totalEnemies`                            | n/a                                                                                                 | n/a                   |
| `WaveCleared`        | Event | S→C       | `waveNum, batteriesAwarded: {[player]=n}`          | n/a                                                                                                 | n/a                   |
| `PlayerStateUpdated` | Event | S→C       | partial diff `{hp?, batteries?, upgrades?, dashCD?}` | n/a (sent to one client only)                                                                     | n/a                   |
| `NoiseChanged`       | Event | S→C       | `noise: 0..100, threshold: string`                 | n/a                                                                                                 | broadcast 5 Hz max    |
| `FreezeStarted`      | Event | S→C       | `durationSec: number`                              | n/a                                                                                                 | n/a                   |
| `FreezeEnded`        | Event | S→C       | `grabbed: {Player}`                                | n/a                                                                                                 | n/a                   |
| `HandTelegraph`      | Event | S→C       | `targetCFrame: CFrame, sweepTimeSec: number`       | n/a                                                                                                 | n/a                   |
| `RoundEnded`         | Event | S→C       | `result: "win"\|"lose", report: table`             | n/a                                                                                                 | n/a                   |
| `RequestPurchase`    | Event | C→S       | `pedestalId: string, upgradeId: string`            | Phase = `BetweenWaves`; ≤ 8 studs from pedestal; batteries ≥ price; upgrade not maxed                | 3/sec                 |
| `PurchaseResult`     | Event | S→C       | `success: bool, reason?: string`                   | n/a                                                                                                 | n/a                   |

### 1.3 Hard network rules

| What the client MAY do                              | What the client MUST NEVER do                |
| --------------------------------------------------- | -------------------------------------------- |
| Request an attack (swing index + timestamp)         | Tell the server which enemy was hit          |
| Request a dash                                      | Apply damage                                 |
| Request a purchase by ID                            | Decide a purchase succeeded                  |
| Send `PunishProgress` as a hint                     | Decide it escaped the basket                 |
| Render the Sleep Meter from broadcast value         | Compute the Sleep Meter                      |
| Show wave countdown                                 | Decide the wave changed                      |
| Replicate animation state                           | Replicate damage numbers                     |
| Show its own battery count from `PlayerStateUpdated` | Write to `PlayerStateService`                |
| Show settings UI                                    | Persist anything to DataStore                |

### 1.4 `Network.lua` pattern

A single shared ModuleScript creates the folder hierarchy and exposes typed accessors. **Both** server and client `require()` it. The server creates remotes on first require; the client calls `WaitForChild`. Remote names are constants in one file so a typo can't ship.

---

## 2. Data Model

### 2.1 Player profile schema (`Shared/Types/PlayerState.lua`)

```lua
export type PlayerProfile = {
    schemaVersion: number,        -- always present, drives migrations
    -- persistent (post-MVP DataStore writes these)
    batteries: number,            -- lifetime balance
    bestWave: number,
    totalRoundsPlayed: number,
    settings: {
        musicVolume: number,      -- 0..1
        sfxVolume: number,        -- 0..1
        screenShake: boolean,
        firstTimeUser: boolean,
    },
    -- live round state (NOT saved)
    round: {
        hp: number,
        maxHp: number,
        roundBatteries: number,
        upgrades: {
            sharperStick: number,   -- 0..3
            tougherPlastic: number, -- 0..3
            softSoles: number,      -- 0..2
        },
        dashCooldownExpiresAt: number,  -- os.clock()
        isPunished: boolean,
        isFrozen: boolean,
    },
}
```

### 2.2 Default profile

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
        hp = 100, maxHp = 100,
        roundBatteries = 0,
        upgrades = { sharperStick = 0, tougherPlastic = 0, softSoles = 0 },
        dashCooldownExpiresAt = 0,
        isPunished = false, isFrozen = false,
    },
}
```

### 2.3 Validation rules

| Field                  | Rule                                                                      |
| ---------------------- | ------------------------------------------------------------------------- |
| `schemaVersion`        | Must equal current expected version, otherwise migrate                    |
| `batteries`            | Integer, 0–10,000,000. Clamp on read.                                     |
| `bestWave`             | Integer, 0–999. Clamp.                                                    |
| `totalRoundsPlayed`    | Integer, 0–10,000,000. Clamp.                                             |
| `settings.*`           | Type + range checked; default if invalid                                  |
| `round.upgrades.*`     | Integer, clamped per upgrade max. Reset on round start.                   |
| Anything else          | Stripped on load (whitelist, not blacklist)                               |

### 2.4 Save / load strategy (post-MVP — DataStore is *stub* in MVP)

- **On round end:** save once
- **On settings change:** save once (debounced 2s)
- **On `PlayerRemoving`:** save with 5-second wall-clock budget; up to 3 retries with exponential backoff (1s/2s/4s)
- **`BindToClose`:** save every player still online with retries
- **No periodic autosave during gameplay**

### 2.5 DataStore failure handling — CRITICAL

- **Load failure (3 retries fail):** hydrate defaults; set in-memory `failedToLoad = true`. **Do not save** during this session. Player plays normally with defaults.
- **Save failure:** log; keep dirty flag; retry on next save trigger. Never block UI.
- **Throttling:** join + leave + settings change only. Stays well inside Roblox limits even at 50 concurrent players per server.

### 2.6 Migration / versioning

- All saves include `schemaVersion`
- `Data/Migrations.lua` (post-MVP) holds `{from, to, transform}` array
- Migrations run sequentially on load; result saved on next save trigger
- **Never delete a migration once shipped** — old records need it forever

### 2.7 What NOT to save (yet)

- The whole `round` subtable
- Cosmetic ownership (no shop in MVP)
- Friends list, party state, server id
- Analytics counters beyond `totalRoundsPlayed` and `bestWave`
- Anything client-supplied without server validation

---

## 3. Performance Rules

### 3.1 Budgets

| Resource                                | MVP budget                       | Stop-the-world              |
| --------------------------------------- | -------------------------------- | --------------------------- |
| Total Workspace parts                   | < 3,500                          | > 6,000                     |
| Unanchored parts at any time            | < 25                             | > 60                        |
| Concurrent active enemies               | ≤ 4                              | > 8                         |
| Pathfinding compute calls / sec         | ≤ 8                              | > 20                        |
| RemoteEvent calls / player / sec        | ≤ 15                             | > 40                        |
| Active particle emitters / client       | ≤ 8                              | > 20                        |
| Particle emitter `Rate`                 | ≤ 30                             | > 80                        |
| Dynamic lights (Point/Spot)             | ≤ 6                              | > 12                        |
| Dynamic shadows                         | Off on small props               | Any decorative shadow       |
| Active animation tracks / character     | ≤ 4                              | > 8                         |
| ScreenGui descendants                   | ≤ 200                            | > 500                       |
| `GetDescendants()` on Workspace per-frame | 0                              | Any                         |
| `while true do` loops                   | 0 outside one Heartbeat aggregator | Any per-enemy             |
| Memory at 50 players                    | < 800 MB                         | > 1.4 GB                    |
| Network throughput / player             | < 30 KB/s                        | > 70 KB/s                   |

### 3.2 Physics

- **Anchor by default.** Unanchor only for the brief Hand strike or a bouncy battery pickup.
- **Mesh collision = `Box`** (or `Hull` for the bed). Never `PreciseConvexDecomposition` on decorative meshes.
- **No constraints** in MVP (HingeConstraint, RopeConstraint, SpringConstraint).

### 3.3 Meshes

- One MeshPart per logical prop. No 50-part Models for one decoration.
- LOD via `RenderFidelity = Automatic`
- Texture target 256×256 or 512×512, never 2048+

### 3.4 NPC limits

- **Max 4 alive enemies in the arena**, enforced in `WaveService`
- Max 1 path query per enemy per 0.5s
- One Heartbeat tick drives all alive enemies

### 3.5 UI

- Sleep Meter lerps only on `NoiseChanged` ticks (5 Hz)
- HP bar updates only on `PlayerStateUpdated`
- No `Heartbeat`-driven UI updates

### 3.6 VFX

- Pre-cache particle templates in `ReplicatedStorage/Assets/ParticleTemplates`
- Each spawn is a clone parented to runtime `Workspace.VFX`, with `Debris:AddItem` cleanup at `lifetime + 0.5s`
- No persistent emitters in world geometry

### 3.7 Animation

- Pre-load all character animations on character spawn
- No anim track left running idle; stop on state exit

### 3.8 Streaming

`StreamingEnabled = true`, `MinRadius = 128`, `TargetRadius = 384`.

### 3.9 Red flags — STOP DEVELOPMENT and FIX FIRST

1. Server step time > 16 ms
2. Client framerate < 30 on a mid-tier mobile during a wave
3. Memory growing > 5 MB/min over 10 minutes (memory leak)
4. RemoteEvent throughput > 60 KB/s/player
5. Any unexplained `GetDescendants()` call in a hot path
6. Any AI doing per-frame pathfinding
7. Particle count visibly growing across waves (cleanup missing)
8. UI stutters during Freeze (the worst possible time)

---

## 4. Security & Exploit Prevention

### 4.1 The server is the only authority for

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

### 4.2 The client is *only* authoritative for

- What animation it plays (purely visual)
- What input it sent (ephemeral)
- UI interactivity (subject to server confirmation)
- Local sound volume (player settings)

### 4.3 Per-remote validation

| Remote               | Server checks                                                                                                                                                                                                                                                |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `RequestAttack`      | (1) phase ∈ {Wave, Boss}; (2) alive; (3) not Frozen; (4) not Punished; (5) cooldown elapsed (server clock); (6) combo index follows last; (7) rate limit; (8) hitbox is server-side `OverlapParams` query — *never* a client-supplied target list |
| `RequestDash`        | Cooldown expired; not Frozen / Punished; alive; rate-limited; movement velocity bounded                                                                                                                                                                      |
| `RequestPurchase`    | Phase = `BetweenWaves`; within 8 studs of pedestal; batteries ≥ price (re-read from config); upgrade not maxed; rate-limited                                                                                                                                |
| `PunishProgress`     | Player currently Punished; server uses own accumulator at fixed dt; client value only nudges UI                                                                                                                                                              |

### 4.4 Distance / range / cooldown / position

- **Attack range:** server checks distance to hit candidates; > weapon range = rejected
- **Pedestal range:** ≤ 8 studs
- **Anti-teleport:** HRP move > 30 studs in 0.2s without server-applied teleport → log + roll back to last validated position
- **Cooldowns:** `os.clock()` *on the server*. Negative deltas (clock-skew attempts) → reject + log

### 4.5 Reward / shop / upgrade validation

- `RewardService` is the only path to mutate batteries
- Each reward call records `{player, amount, reason, timestamp}` (audit log trivial to add later)
- No "bonus" remote — the client never asks for a reward
- Upgrade prices are server-side constants, re-read at purchase time
- Upgrade levels clamped at max on every read and write
- Shop (later): `MarketplaceService.ProcessReceipt` with retry on `NotProcessedYet`; receipt id stored to dedupe

### 4.6 Anti-spam

- `RateLimit.lua` token-bucket per `(player, remoteName)`
- Defaults from §1.2 above
- Exceeding the bucket → drop silently (no error, no log; aggregate count only)

### 4.7 Server-time snapshotting (for Freeze)

- `FreezeStarted`: server snapshots HRP positions at the same tick it broadcasts
- `FreezeEnded`: server checks delta against snapshot; tolerance 4 studs

### 4.8 Exploit vectors and mitigations

| Vector                                | Mitigation                                                                          |
| ------------------------------------- | ----------------------------------------------------------------------------------- |
| Attack spam / autoclickers            | Server cooldown gate + remote rate limit + combo state machine                      |
| Faking hits on enemies                | Client never names targets; server uses `OverlapParams`                             |
| Faking / suppressing Sleep Meter      | Meter exists only on server; client gets read-only broadcast                        |
| Faking battery awards                 | All awards through `RewardService`; no client-facing "give me batteries" remote     |
| Free upgrades                         | `UpgradeService` re-reads price from `UpgradeConfig` at purchase time               |
| Buying upgrades during a wave         | Server checks phase + proximity + batteries                                         |
| Skipping Freeze                       | Server snapshots positions itself; movement check uses server `HumanoidRootPart`    |
| Teleporting to escape Hand            | Anti-teleport check at strike time                                                  |
| `RequestDash` to noclip               | Bounded `AssemblyLinearVelocity`; collisions never disabled                          |
| Joining mid-Freeze to skip            | Mid-round joiners = spectator until next wave                                       |
| Spamming `PunishProgress`             | Server uses own accumulator at fixed dt                                             |

---

## 5. Cross-references

- High-level system design and dependency graphs → [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md)
- File and folder layout → [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md)
- Gameplay numbers and tuning → [`GAME_DESIGN.md`](./GAME_DESIGN.md)
- Scope contract → [`MVP_SCOPE.md`](./MVP_SCOPE.md)
