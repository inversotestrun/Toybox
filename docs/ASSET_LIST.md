# ASSET_LIST.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §16.
> All models, animations, UI elements, and audio needed for the Toybox After Dark MVP.
> **P0** = required for MVP; **P1** = required by Week 6 polish; **P2** = optional.

---

## 1. Player Assets

| Asset                   | Description                                                | Priority | Placeholder OK             | Custom or Marketplace             | Performance notes                            |
| ----------------------- | ---------------------------------------------------------- | -------- | -------------------------- | --------------------------------- | -------------------------------------------- |
| Action Figure character | R15 rig, ~5 studs tall, plastic-y look                     | P0       | Yes (default Roblox dummy retextured) | Custom by Week 6           | One MeshPart head + body, no accessories     |
| Idle animation          | Subtle breathing                                           | P1       | Yes (default)              | Custom (or marketplace)            | Single keyframe loop                         |
| Run animation           | Toy-stomp run                                              | P0       | Yes (default)              | Custom by Week 7                   | —                                            |
| Attack combo (3-part)   | Quick-quick-heavy                                          | P0       | Yes (single anim)          | Custom by Week 4                   | Pre-cache on join                            |
| Dash animation          | Forward lean tween                                         | P0       | Yes (just CFrame tween)    | Custom (or none)                   | —                                            |
| Hit reaction            | Brief flinch                                               | P1       | Yes                        | Custom by Week 7                   | —                                            |
| Death                   | Flop down                                                  | P0       | Yes                        | Custom by Week 7                   | —                                            |
| Popsicle-Stick Sword    | Held weapon mesh                                           | P0       | Yes (a stretched Part)     | Custom MeshPart by Week 5          | One part, no collision                       |
| Hit-trail VFX           | Quick arc on swing                                         | P1       | No                         | Custom Beam or Trail               | Beam, ≤ 0.3 s lifetime                       |
| Battery pickup VFX      | Sparkle on collect                                         | P1       | No                         | Custom ParticleEmitter             | ≤ 8 particles, 0.5 s emit                    |

---

## 2. Enemy Assets

| Asset                | Description                                                  | Priority | Placeholder OK                              | Custom or Marketplace        | Performance notes                                             |
| -------------------- | ------------------------------------------------------------ | -------- | ------------------------------------------- | ---------------------------- | ------------------------------------------------------------- |
| Shadow Toy model     | ~3-stud-tall dark blob with two glowing white eyes           | P0       | Yes (Part with two PointLights or decals)   | Custom MeshPart by Week 4    | One part + decals; no rig at MVP, just CFrame movement        |
| Shadow Toy walk anim | None — uses CFrame bob                                        | P2       | Yes                                          | None                         | No anim cost                                                  |
| Shadow Toy bite anim | Lunge tween                                                   | P0       | Yes (server tween)                           | None                         | —                                                             |
| Shadow Toy death VFX | Puff of black smoke + scale-down                              | P0       | No                                           | Custom ParticleEmitter       | ≤ 12 particles, 0.4 s lifetime                                |
| Giant Hand model     | Large pale hand, ~30 studs long                               | P0       | Yes (oversized Part with mesh later)         | Custom by Week 5             | One MeshPart, no rig — Tweened                                |
| Hand telegraph decal | Red shadow on floor                                           | P0       | No                                           | SurfaceGui + image            | One per active strike                                         |
| Hand grab VFX        | Quick dust burst at impact                                    | P1       | Yes                                          | Custom                        | —                                                             |

---

## 3. Map Assets

| Asset                | Description                                  | Priority | Placeholder OK         | Custom or Marketplace      | Performance notes                |
| -------------------- | -------------------------------------------- | -------- | ---------------------- | -------------------------- | -------------------------------- |
| Floor (carpet)       | One large textured Part                       | P0       | Yes                    | Marketplace texture         | Single Part                      |
| Walls                | 4 large Parts                                 | P0       | Yes                    | Plastic material            | 4 Parts                          |
| Bed                  | Oversized bed mesh                            | P0       | Yes (block-out)        | Custom MeshPart by Week 2   | One mesh, simple collision       |
| Desk                 | Oversized desk                                | P0       | Yes                    | Custom or marketplace       | One mesh                         |
| Closet               | Doorway frame + dark interior                 | P0       | Yes                    | Block-out + mesh            | Few parts                        |
| Toybox               | Wooden chest with glow inside                 | P0       | Yes                    | Custom (medium priority)    | ≤ 6 parts                        |
| Bookshelf            | Stacked book meshes                           | P1       | Yes                    | Custom or marketplace       | One mesh                         |
| Book stack (cover)   | 3-tier oversized books                        | P0       | Yes (Parts)            | MeshPart later              | ≤ 4 parts                        |
| Lego pile            | Decorative anchored brick cluster             | P1       | Yes                    | Marketplace MeshParts       | ≤ 20 parts; CanCollide off       |
| Teddy bear           | Lying plush, big cover prop                   | P1       | Yes                    | Custom MeshPart             | One mesh                         |
| Pencils, crayons     | Small decorative props                        | P2       | Yes                    | Marketplace                 | Reuse instances                  |
| Window               | Light source visual                            | P0       | Yes                    | Decal or simple geometry    | One Part + one PointLight        |
| Nightlight           | Color-changing PointLight + housing           | P0       | Yes                    | Custom (small)              | One PointLight                   |
| Skybox               | Subtle starry blue                             | P1       | Yes                    | Marketplace or built-in     | Minimal                          |

---

## 4. UI Assets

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

---

## 5. Audio

| Asset                         | Description                                | Priority | Placeholder OK         | Custom or Marketplace |
| ----------------------------- | ------------------------------------------ | -------- | ---------------------- | --------------------- |
| Bedroom ambient loop          | Quiet, slightly creepy                     | P0       | Yes (any quiet loop)   | Marketplace           |
| Heartbeat (high meter)        | Speeds up as meter rises                   | P0       | Yes                    | Marketplace           |
| Sword swing (×3 variants)     | Wooden swish                               | P0       | Yes                    | Marketplace           |
| Sword hit                     | Meaty thump                                | P0       | Yes                    | Marketplace           |
| Shadow Toy spawn              | Whisper-pop                                | P1       | Yes                    | Marketplace           |
| Shadow Toy bite               | Quick chomp                                | P0       | Yes                    | Marketplace           |
| Shadow Toy death              | Short puff                                 | P0       | Yes                    | Marketplace           |
| Battery pickup                | Bright "ka-ching"                          | P0       | Yes                    | Marketplace           |
| Wave start sting              | Short brass-style hit                      | P0       | Yes                    | Marketplace           |
| Wave clear                    | Triumphant 1-second cue                    | P0       | Yes                    | Marketplace           |
| Freeze sting                  | Sudden silence + low note                  | P0       | Yes                    | Marketplace           |
| Hand whoosh                   | Air rush                                   | P0       | Yes                    | Marketplace           |
| Hand impact                   | Heavy thud                                 | P0       | Yes                    | Marketplace           |
| UI click                      | Small soft click                           | P1       | Yes                    | Marketplace           |
| Round-end win                 | Warm chime                                 | P1       | Yes                    | Marketplace           |
| Round-end lose                | Soft minor chord                           | P1       | Yes                    | Marketplace           |

> **All audio IDs land in `assets/audio/audio_ids.lua`** so they can be swapped in one place.

---

## 6. Assets to AVOID (perf risks)

- High-resolution PBR meshes from the Toolbox
- Animated mesh accessories (hats with built-in animations)
- ParticleEmitters with `Rate > 30` or `Lifetime > 2`
- Multiple SurfaceGuis on small parts
- Free-model models that bring scripts (always inspect & strip)
- Unanchored decoration (Lego piles, toy car piles)
- Mesh collision on decorative MeshParts (always set `CollisionFidelity = Box`)
- Decals on every face of every part
- More than 2 ImageLabels stacked with transparency

---

## 7. Asset Production Schedule (matches [`ROADMAP.md`](./ROADMAP.md))

| Week | Asset target                                                                       |
| ---- | ---------------------------------------------------------------------------------- |
| 1    | None (foundation week)                                                              |
| 2    | Bed, desk, closet, toybox block-out meshes; placeholder Action Figure rig           |
| 3    | Shadow Toy mesh; sword stand-in                                                    |
| 4    | Giant Hand mesh; nightlight model; window light                                     |
| 5    | UI 9-slices; upgrade card panels; round-end panel                                   |
| 6    | All P0 audio imported; final bedroom polish; lighting pass                          |
| 7    | (Should-Have) Plushie character; Battery Pistol mesh; Squeaker mesh                 |
| 8    | Game thumbnail + icon; final art polish                                              |

---

## 8. Cross-references

- Where these files live in the repo → [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md), §2 Rojo source tree
- What gameplay these assets support → [`GAME_DESIGN.md`](./GAME_DESIGN.md)
- Map-specific assets → [`MAP_PLAN.md`](./MAP_PLAN.md)
- UI prefab specs → [`UI_PLAN.md`](./UI_PLAN.md)
- Performance budgets they must respect → [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md), §3
