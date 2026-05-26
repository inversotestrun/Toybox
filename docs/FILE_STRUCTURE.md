# FILE_STRUCTURE.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §8 + §9 + §10.
> The Studio runtime hierarchy, the Rojo source tree, and the responsibility-per-file matrix.

---

## 1. Roblox Studio Hierarchy (runtime)

This is what the developer should expect to see in the Explorer panel during play.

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
│   ├── Spawns
│   │   └── ToyboxSpawn       (Part, tagged "PlayerSpawn")
│   ├── EnemySpawns
│   │   ├── UnderBedSpawn     (Part, tagged "EnemySpawn")
│   │   ├── ClosetSpawn       (Part, tagged "EnemySpawn")
│   │   └── ToyChestSpawn     (Part, tagged "EnemySpawn")
│   ├── Interactables
│   │   ├── PedestalA         (Model, tagged "UpgradePedestal")
│   │   ├── PedestalB         (Model, tagged "UpgradePedestal")
│   │   └── PedestalC         (Model, tagged "UpgradePedestal")
│   ├── PunishZones
│   │   └── LaundryBasket     (Part, tagged "LaundryBasket")
│   ├── Boundaries            (invisible walls)
│   ├── HandRig               (Model, the Giant Hand visual)
│   ├── VFX                   (runtime particle parents)
│   └── Debug                 (hidden in production)

ReplicatedStorage
├── Shared
│   ├── Config
│   ├── Types
│   ├── Util
│   └── Network
├── Remotes                   (populated at boot by Network.lua)
│   ├── Combat
│   ├── Round
│   ├── Upgrade
│   └── UI
└── Assets                    (visual templates ONLY)
    ├── ParticleTemplates
    ├── SoundTemplates
    └── UITemplates

ServerScriptService
└── Server
    ├── Bootstrap.server.lua
    ├── Services
    ├── Combat
    ├── NPC
    ├── Rounds
    ├── Rewards
    └── Data

ServerStorage
├── EnemyTemplates
├── WeaponTemplates
├── BossTemplates
└── MapPieces

StarterPlayer
└── StarterPlayerScripts
    └── Client

StarterGui
└── MainUI                    (single ScreenGui)
    ├── HUD
    ├── FreezeOverlay         (hidden by default)
    ├── UpgradeScreen         (hidden)
    ├── RoundEndScreen        (hidden)
    └── DebugOverlay          (dev only)

Lighting
└── ColorCorrection           (one Effect, controlled by ClientFXService)

SoundService
├── MusicGroup
├── SFXGroup
└── UIGroup

ReplicatedFirst
└── LoadingScreen.client.lua
```

### What belongs where (and what does not)

| Service / Folder                            | Belongs here                                            | Does NOT belong here                              | Manual or Rojo                |
| ------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------- | ----------------------------- |
| `Workspace.Map`                             | Static anchored geometry, tagged interactables          | Scripts, unanchored physics, enemy templates      | Manual (`.rbxm`)              |
| `Workspace.HandRig`                         | The Giant Hand visual rig                               | The hand's logic (lives in `HandService`)         | Manual model + scripted control |
| `Workspace.VFX`                             | Runtime-cloned particle parents                         | Persistent decoration                              | Created at runtime            |
| `ReplicatedStorage.Shared`                  | Configs, types, pure utility, network helper            | Service logic, anything with side effects on require() | Rojo                       |
| `ReplicatedStorage.Remotes`                 | RemoteEvents/Functions in subfolders                     | ModuleScripts                                      | Created by `Network.lua`      |
| `ReplicatedStorage.Assets`                  | Visual templates the client clones                       | Code, anything with private state                  | Rojo                          |
| `ServerScriptService.Server`                | All server gameplay logic                                | UI, replicated objects                             | Rojo                          |
| `ServerStorage`                             | Templates cloned by the server                           | Configs (those go in Shared)                       | Rojo + `.rbxm` for models     |
| `StarterPlayer.StarterPlayerScripts.Client` | All client gameplay code                                 | Server logic, reward authority                     | Rojo                          |
| `StarterGui.MainUI`                         | The single ScreenGui                                     | Pre-game lobby UI (no separate lobby in MVP)       | Rojo (built from templates)   |
| `Lighting`                                  | Default scene + 1 ColorCorrection Effect                 | Per-wave lighting changes                          | Manual                         |
| `SoundService`                              | SoundGroups for mixing                                   | Individual Sound instances                         | Manual                         |
| `ReplicatedFirst`                           | Loading screen + minimal assets                          | Anything heavy                                     | Rojo                          |

---

## 2. Rojo Source Tree

```
toybox-after-dark/
├── default.project.json
├── .gitignore
├── README.md
├── docs/
│   ├── PROJECT_BLUEPRINT.md      (master)
│   ├── GAME_DESIGN.md
│   ├── TECHNICAL_DESIGN.md
│   ├── SYSTEM_ARCHITECTURE.md
│   ├── FILE_STRUCTURE.md         (this file)
│   ├── MAP_PLAN.md
│   ├── UI_PLAN.md
│   ├── ASSET_LIST.md
│   ├── ROADMAP.md
│   ├── TESTING_PLAN.md
│   └── MVP_SCOPE.md
├── assets/
│   ├── map/Bedroom.rbxm
│   ├── characters/{ActionFigure,ShadowToy}.rbxm
│   ├── boss/GiantHand.rbxm
│   ├── ui/{MainUI.rbxmx, icons/}
│   └── audio/audio_ids.lua
└── src/
    ├── ReplicatedStorage/
    │   ├── Shared/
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
    │   │   │   ├── Tagging.lua
    │   │   │   ├── RateLimit.lua
    │   │   │   ├── TweenHelper.lua
    │   │   │   └── Logger.lua
    │   │   └── Network/
    │   │       └── Network.lua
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
    │       │   ├── NoiseService.lua
    │       │   ├── HandService.lua
    │       │   ├── PunishService.lua
    │       │   ├── UpgradeService.lua
    │       │   ├── RewardService.lua
    │       │   └── PlayerStateService.lua
    │       ├── Combat/
    │       │   ├── CombatService.lua
    │       │   ├── DamageService.lua
    │       │   └── HitboxQuery.lua
    │       ├── NPC/
    │       │   ├── EnemyController.lua
    │       │   ├── ShadowToyAI.lua
    │       │   └── PathHelper.lua
    │       ├── Rounds/
    │       │   └── RoundStateMachine.lua
    │       ├── Rewards/
    │       │   └── BatteryLedger.lua
    │       └── Data/
    │           └── PlayerData.lua          (stub in MVP)
    ├── ServerStorage/
    │   ├── EnemyTemplates/ShadowToy.rbxm
    │   ├── WeaponTemplates/PopsicleStickSword.rbxm
    │   ├── BossTemplates/GiantHand.rbxm
    │   └── MapPieces/BlockKit.rbxm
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
    │           │   └── CameraEffects.lua
    │           ├── UI/
    │           │   └── UIBuilder.lua
    │           ├── Movement/
    │           │   └── DashController.lua
    │           ├── FX/
    │           │   ├── ClientFXService.lua
    │           │   └── SoundController.lua
    │           └── Combat/
    │               └── ClientCombat.lua
    ├── StarterGui/
    │   └── MainUI/
    │       └── init.client.lua
    ├── ReplicatedFirst/
    │   └── LoadingScreen.client.lua
    └── Workspace/
        ├── Map.model.json
        ├── Lighting.meta.json
        └── SoundService.meta.json
```

---

## 3. `default.project.json`

```json
{
  "name": "ToyboxAfterDark",
  "tree": {
    "$className": "DataModel",

    "ReplicatedStorage": {
      "$className": "ReplicatedStorage",
      "Shared": { "$path": "src/ReplicatedStorage/Shared" },
      "Assets": { "$path": "src/ReplicatedStorage/Assets" }
    },

    "ServerScriptService": {
      "$className": "ServerScriptService",
      "Server": { "$path": "src/ServerScriptService/Server" }
    },

    "ServerStorage": {
      "$className": "ServerStorage",
      "$path": "src/ServerStorage"
    },

    "StarterPlayer": {
      "$className": "StarterPlayer",
      "StarterPlayerScripts": {
        "$className": "StarterPlayerScripts",
        "Client": { "$path": "src/StarterPlayer/StarterPlayerScripts/Client" }
      },
      "StarterCharacterScripts": { "$className": "StarterCharacterScripts" }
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
      "$properties": { "RespectFilteringEnabled": true }
    }
  }
}
```

---

## 4. Folder Responsibilities (Rojo source)

| Folder                                       | Belongs                                                              | Forbidden                                       |
| -------------------------------------------- | -------------------------------------------------------------------- | ----------------------------------------------- |
| `Shared/Config/`                             | Plain Lua return-tables of numbers, strings, enums                    | Functions with side effects, requires of services |
| `Shared/Types/`                              | Type aliases, default state shapes                                    | Logic                                            |
| `Shared/Util/`                               | Stateless helpers: Signal, Maid, RateLimit, Tagging, Logger          | Game-specific logic                              |
| `Shared/Network/`                            | Single `Network.lua` that creates the Remotes hierarchy               | The actual remotes (those are Roblox instances)  |
| `ServerScriptService/Server/Services/`       | Domain services: rounds, waves, noise, hand, upgrades, rewards        | Combat math, UI                                  |
| `ServerScriptService/Server/Combat/`         | Damage calc + hitbox queries                                          | Animation                                         |
| `ServerScriptService/Server/NPC/`            | Enemy AI state machines + pathfinding wrappers                        | Player input                                     |
| `ServerScriptService/Server/Rounds/`         | The round state machine                                               | Wave-spawn details                                |
| `ServerScriptService/Server/Rewards/`        | Battery ledger (server-only)                                          | DataStore writes (those go in `Data/`)            |
| `ServerScriptService/Server/Data/`           | Player save/load (stub in MVP)                                        | Live gameplay state                               |
| `ServerStorage/EnemyTemplates/`              | Pre-built enemy Models                                                | Scripts                                           |
| `StarterPlayerScripts/Client/Controllers/`   | One UI controller per element                                         | Server logic                                      |
| `StarterPlayerScripts/Client/Input/`         | Input binding + mobile buttons                                        | UI rendering                                      |
| `StarterPlayerScripts/Client/Camera/`        | FOV, shake, cinematic                                                  | UI                                                |
| `StarterPlayerScripts/Client/Movement/`      | Dash visual + cooldown UI                                              | Damage logic                                      |
| `StarterPlayerScripts/Client/FX/`            | Particle and sound playback                                            | Persistent state                                  |
| `StarterPlayerScripts/Client/Combat/`        | Animation playback for the swing — visual only                         | Damage authority                                  |

---

## 5. File Responsibility Matrix

For every file in MVP. Phase column: **MVP** = Weeks 1–5. **Should** = Weeks 7–8 stretch.

### 5.1 Server files

| File path                                                | Type          | Responsibility                                                          | Talks to                                              | Should NOT do                              | Phase  |
| -------------------------------------------------------- | ------------- | ----------------------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------ | ------ |
| `Server/Bootstrap.server.lua`                            | Script        | Single entry point; requires every service in correct order              | Every service `init()`                                 | Contain gameplay logic                     | MVP    |
| `Server/Services/RoundService.lua`                       | ModuleScript  | Owns round state machine: Lobby → Wave → Upgrade → End                  | `WaveService`, `NoiseService`, `RewardService`         | Spawn enemies directly                     | MVP    |
| `Server/Services/WaveService.lua`                        | ModuleScript  | Spawns enemies for active wave; tracks alive count                       | `EnemyConfig`, `WaveConfig`, `EnemyController`         | Read player input                          | MVP    |
| `Server/Services/NoiseService.lua`                       | ModuleScript  | Owns Sleep Meter; raises Freeze events                                   | `NoiseConfig`, `SleepMeterConfig`, `HandService`       | Run on the client                          | MVP    |
| `Server/Services/HandService.lua`                        | ModuleScript  | Telegraphs and Tweens the Giant Hand; resolves grabs                    | `NoiseService`, `PunishService`                         | Use physics constraints                    | MVP    |
| `Server/Services/PunishService.lua`                      | ModuleScript  | Manages Laundry Basket escape loop                                       | Combat remotes, `RoundService`                         | Award batteries                            | MVP    |
| `Server/Services/UpgradeService.lua`                     | ModuleScript  | Sells upgrades at pedestals                                              | `UpgradeConfig`, `PlayerStateService`, `RewardService` | Trust client price/level                   | MVP    |
| `Server/Services/RewardService.lua`                      | ModuleScript  | Server-authoritative battery awards                                      | `BatteryLedger`, `WaveService`, `RoundService`         | Persist data                               | MVP    |
| `Server/Services/PlayerStateService.lua`                 | ModuleScript  | Per-player live state (HP, batteries, upgrades, dash CD)                 | Round remotes (broadcasts state)                       | Save data                                  | MVP    |
| `Server/Combat/CombatService.lua`                        | ModuleScript  | Validates attack remote: range, cooldown, anim phase                     | `WeaponConfig`, `DamageService`, `NoiseService`        | Read raw UI state                          | MVP    |
| `Server/Combat/DamageService.lua`                        | ModuleScript  | Applies damage to Humanoids; emits death events                          | `PlayerStateService`, enemy AI                         | Decide *whether* to deal damage            | MVP    |
| `Server/Combat/HitboxQuery.lua`                          | ModuleScript  | Spatial queries (`OverlapParams`) for melee swings                       | `Workspace`                                            | Apply damage directly                      | MVP    |
| `Server/NPC/EnemyController.lua`                         | ModuleScript  | One Heartbeat connection ticks all alive enemies                         | `ShadowToyAI`, `DamageService`                         | Per-enemy `while true` loops               | MVP    |
| `Server/NPC/ShadowToyAI.lua`                             | ModuleScript  | State machine: Idle → Chase → Attack → Recovery → Dead                  | `PathHelper`, `DamageService`, `NoiseService`          | Make every decision per frame              | MVP    |
| `Server/NPC/PathHelper.lua`                              | ModuleScript  | Wrapper around PathfindingService; throttles repaths                     | `PathfindingService`                                   | Repath every frame                         | MVP    |
| `Server/Rounds/RoundStateMachine.lua`                    | ModuleScript  | Pure state machine helper                                                | (none — it's a class)                                  | Touch Roblox services                      | MVP    |
| `Server/Rewards/BatteryLedger.lua`                       | ModuleScript  | In-memory `{[userId] = batteries}` for MVP                                | `RewardService`                                        | Persist anywhere                           | MVP    |
| `Server/Data/PlayerData.lua`                             | ModuleScript  | DataStore wrapper; **stub in MVP, real in Should-Have**                   | `BatteryLedger` (later)                                | Block round start on failure               | Should |

### 5.2 Client files

| File path                                                | Type          | Responsibility                                                          | Talks to                                              | Should NOT do                              | Phase |
| -------------------------------------------------------- | ------------- | ----------------------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------ | ----- |
| `Client/Bootstrap.client.lua`                            | LocalScript   | Entry point; waits for Remotes; starts every controller                  | All client controllers                                  | Run gameplay logic                         | MVP   |
| `Client/Controllers/HUDController.lua`                   | ModuleScript  | Owns HUD root; routes per-element updates                                 | UI controllers, Round/UI remotes                       | Compute reward amounts                     | MVP   |
| `Client/Controllers/SleepMeterController.lua`            | ModuleScript  | Renders Sleep Meter from server-broadcast value                            | Round remotes, HUD                                      | Decide noise values                        | MVP   |
| `Client/Controllers/FreezeController.lua`                | ModuleScript  | Plays the red FREEZE overlay + audio sting                                | Round remotes, `CameraEffects`                          | Detect movement                            | MVP   |
| `Client/Controllers/UpgradeUIController.lua`             | ModuleScript  | Shows upgrade screen between waves                                         | Upgrade remote                                          | Apply upgrade locally                      | MVP   |
| `Client/Controllers/RoundEndController.lua`              | ModuleScript  | Round-end report + Play Again                                              | Round remotes                                           | Award batteries                            | MVP   |
| `Client/Controllers/PunishUIController.lua`              | ModuleScript  | Laundry-basket button-mash UI                                              | Combat remotes (`PunishProgress`)                       | Decide success                             | MVP   |
| `Client/Input/InputBinder.lua`                           | ModuleScript  | Maps PC + mobile inputs to actions; emits Signals                          | `MobileButtons`, controllers                            | Talk to server directly                    | MVP   |
| `Client/Input/MobileButtons.lua`                         | ModuleScript  | Builds touch buttons for Attack / Dash / Interact                          | `InputBinder`                                            | Render HUD                                 | MVP   |
| `Client/Camera/CameraEffects.lua`                        | ModuleScript  | FOV bump, hit shake, Hand cinematic                                        | Round and Combat remotes                                | Replace default camera                     | MVP   |
| `Client/Movement/DashController.lua`                     | ModuleScript  | Dash input → fires `RequestDash` → plays local visual                      | `RequestDash` remote, `InputBinder`                     | Move character on the server               | MVP   |
| `Client/Combat/ClientCombat.lua`                         | ModuleScript  | Plays attack animation + swing FX; fires `RequestAttack`                  | Combat remote, animation cache                          | Decide hits                                | MVP   |
| `Client/FX/ClientFXService.lua`                          | ModuleScript  | Spawns particles from `Assets`; cleans them up                              | Round/Combat remotes                                    | Persist effects                            | MVP   |
| `Client/FX/SoundController.lua`                          | ModuleScript  | Plays SFX/music; routes to SoundGroups                                     | Round/Combat remotes                                    | Live-mix music                             | MVP   |
| `Client/UI/UIBuilder.lua`                                | ModuleScript  | Clones UI templates into StarterGui at runtime                              | `Assets/UITemplates`                                    | Hold UI state                              | MVP   |

### 5.3 Shared files

| File path                                                | Type          | Responsibility                                              | Talks to            | Should NOT do                  | Phase |
| -------------------------------------------------------- | ------------- | ----------------------------------------------------------- | ------------------- | ------------------------------ | ----- |
| `Shared/Config/GameConfig.lua`                           | ModuleScript  | Top-level constants (player count caps, round time)         | —                   | Have functions                 | MVP   |
| `Shared/Config/WaveConfig.lua`                           | ModuleScript  | Per-wave enemy counts, types, pacing                         | —                   | Reference Roblox instances     | MVP   |
| `Shared/Config/EnemyConfig.lua`                          | ModuleScript  | Per-enemy HP, speed, damage                                  | —                   | —                              | MVP   |
| `Shared/Config/WeaponConfig.lua`                         | ModuleScript  | Per-weapon damage, cooldown, range, noise per swing          | —                   | —                              | MVP   |
| `Shared/Config/NoiseConfig.lua`                          | ModuleScript  | Numeric noise values for every action                        | —                   | —                              | MVP   |
| `Shared/Config/SleepMeterConfig.lua`                     | ModuleScript  | Thresholds, decay rate, freeze duration                      | —                   | —                              | MVP   |
| `Shared/Config/UpgradeConfig.lua`                        | ModuleScript  | Upgrade list, prices, levels                                 | —                   | —                              | MVP   |
| `Shared/Config/HandConfig.lua`                           | ModuleScript  | Hand telegraph time, sweep speed, grab radius                | —                   | —                              | MVP   |
| `Shared/Types/PlayerState.lua`                           | ModuleScript  | Default per-player state shape                               | —                   | —                              | MVP   |
| `Shared/Types/RoundState.lua`                            | ModuleScript  | Phases enum, default round state                             | —                   | —                              | MVP   |
| `Shared/Util/Signal.lua`                                 | ModuleScript  | Lightweight observer pattern                                 | —                   | —                              | MVP   |
| `Shared/Util/Maid.lua`                                   | ModuleScript  | Cleanup container for connections                            | —                   | —                              | MVP   |
| `Shared/Util/Tagging.lua`                                | ModuleScript  | CollectionService helpers                                     | CollectionService    | —                              | MVP   |
| `Shared/Util/RateLimit.lua`                              | ModuleScript  | Per-player token-bucket                                       | —                   | —                              | MVP   |
| `Shared/Util/TweenHelper.lua`                            | ModuleScript  | Common TweenInfo presets                                     | TweenService         | —                              | MVP   |
| `Shared/Util/Logger.lua`                                 | ModuleScript  | Tagged logger                                                 | —                   | Print spam in production       | MVP   |
| `Shared/Network/Network.lua`                             | ModuleScript  | Single source of truth for remote names + creation order      | RemoteEvent/Function | —                              | MVP   |

---

## 6. CollectionService Tags

| Tag                | Object Type     | Used by                        |
| ------------------ | --------------- | ------------------------------ |
| `PlayerSpawn`      | Part            | `RoundService.SpawnPlayers`    |
| `EnemySpawn`       | Part            | `WaveService`                  |
| `UpgradePedestal`  | Model           | `UpgradeService`               |
| `LaundryBasket`    | Part            | `PunishService`                |
| `NoiseProp`        | Part            | `NoiseService` (squeaky toys)  |
| `NightlightLight`  | PointLight      | `ClientFXService`              |
| `HandRestPoint`    | Attachment      | `HandService`                  |
| `HandTargetPoint`  | Attachment      | `HandService`                  |

---

## 7. Cross-references

- High-level system catalog → [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md)
- Networking + data + security + perf → [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md)
- What's actually in the bedroom → [`MAP_PLAN.md`](./MAP_PLAN.md)
- What asset files to put in `assets/` → [`ASSET_LIST.md`](./ASSET_LIST.md)
