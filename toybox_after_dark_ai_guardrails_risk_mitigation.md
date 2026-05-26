# Toybox After Dark: AI Agent Guardrails and Risk Mitigation Plan

## Purpose

This document defines the rules, prompts, constraints, and risk-mitigation systems for using AI agents to help build **Toybox After Dark** in Roblox.

The goal is to stop AI agents from generating messy, slow, overcomplicated, or unshippable work.

AI should help build the game faster, but every AI output must respect performance, scope, readability, Roblox limitations, and the two-month alpha goal.

Core rule:

> **AI may generate drafts. Humans approve production work.**

---

# 1. Global Rules for All AI Agents

Every AI agent working on this project must follow these rules.

## Hard Rules

- Do not create huge all-in-one scripts.
- Do not generate systems that depend on dozens of untested moving parts.
- Do not add new gameplay systems unless they support the current MVP.
- Do not add unnecessary physics.
- Do not add large unoptimized meshes.
- Do not create excessive particles, lights, or post-processing.
- Do not create client-authoritative rewards, currency, damage, cooldowns, or win states.
- Do not add pay-to-win mechanics.
- Do not add 10 versions of a feature before one version works.
- Do not build advanced features before the core loop works.
- Do not generate code without explaining where it belongs.
- Do not edit unrelated files.
- Do not rename core folders without permission.
- Do not create assets without naming and organization rules.
- Do not create assets that break the chosen visual style.

## Must-Follow Rules

- Keep every system modular.
- Keep every file responsible for one clear job.
- Keep code readable and testable.
- Prioritize mobile performance.
- Use anchored objects unless physics is required.
- Use simple hitboxes and simple collision where possible.
- Keep the alpha scope small.
- Add debug tools for every major system.
- Add comments for important gameplay logic.
- Use config files for balance values.
- Keep server logic authoritative.
- Test every new feature in isolation.
- Make sure the first 60 seconds are understandable.
- Cut complexity before adding more features.

---

# 2. Performance Philosophy

Toybox After Dark should feel polished, modern, and atmospheric, but it must still run well on normal Roblox devices.

The visual style should be:

> **Stylized toy horror, readable silhouettes, strong lighting, simple geometry, controlled effects.**

The game should not rely on:

- Thousands of tiny parts
- Many unanchored physics objects
- Complex mesh collisions
- Huge particle spam
- Excessive real-time lights
- Expensive NPC pathfinding everywhere
- Overly detailed textures
- Overbuilt UI animations
- Large numbers of constantly running loops

The game should rely on:

- Strong art direction
- Smart lighting
- Anchored set pieces
- Simple collision
- Tweened motion
- Clear UI
- Reusable props
- Controlled effects
- Good sound design
- Scripted sequences
- Tight gameplay timing

---

# 3. Roblox-Specific Guardrails

## Physics Objects

Physics can become expensive when many moving objects are active at once.

### Avoid

- Large piles of unanchored toys.
- Hundreds of loose blocks.
- Many objects constantly colliding.
- Physics-based clutter purely for decoration.
- Ragdolling lots of NPCs or props.
- Letting AI generate “realistic toy piles” using dozens of physical parts.
- Using physics when a TweenService animation would work.

### Prefer

- Anchored props.
- Fake motion using TweenService.
- Limited interactive physics objects.
- Simple hitboxes.
- Trigger zones.
- One or two hero physics moments per minigame.
- Pre-baked or scripted movement.

### Prompt rule for AI

```text
Do not use unanchored physics objects unless the gameplay explicitly requires them.
Use anchored models and TweenService for movement wherever possible.
If an object needs collision, use a simple invisible hitbox rather than complex geometry.
```

---

## Mesh Complexity

Complex meshes can hurt performance, memory, collision, and readability.

### Avoid

- High-poly models for small props.
- Over-detailed toys with unnecessary geometry.
- Complex mesh collision on decorative objects.
- Meshes with tiny details that players will not notice.
- Too many unique meshes where reusable props would work.
- Dense imported models with no optimization pass.

### Prefer

- Low-poly stylized meshes.
- Simple silhouettes.
- Reusable prop kits.
- MeshParts only where needed.
- Simple collision boxes.
- Lower-detail versions for background assets.
- Strong materials instead of geometry-heavy detail.

### Prompt rule for AI

```text
Generate a stylized low-poly Roblox-ready toy asset.
Use simple readable shapes.
Avoid tiny geometry details.
Avoid complex internal geometry.
Design for simple box or hull collision.
The asset should be optimized for a multiplayer Roblox game and mobile devices.
```

---

## Collision

Collision should be simple and intentional.

### Avoid

- Complex collision on decorative meshes.
- Every tiny prop being collidable.
- Players getting stuck on small objects.
- Mesh collision that matches every visual detail.
- Collision on background clutter.

### Prefer

- Invisible collision boxes.
- No collision for pure decoration.
- Smooth navigation paths.
- Clear player movement lanes.
- Collision groups.
- Simple hazard hitboxes.

### Prompt rule for AI

```text
For every model, separate visual detail from gameplay collision.
Use simple invisible collision boxes for player interaction.
Decorative parts should usually have CanCollide disabled.
Do not make small decorative pieces block player movement.
```

---

## Lighting and Effects

Atmosphere matters, but performance matters more.

### Avoid

- Too many dynamic lights.
- Large particle emitters everywhere.
- Constant full-screen effects.
- Excessive bloom.
- Expensive effects during every second of play.
- Overlapping transparent effects.

### Prefer

- A small number of important lights.
- Baked-feeling lighting setups.
- Short burst effects.
- Clear warning effects.
- Local-only cosmetic effects where appropriate.
- Controlled red warning flash for Freeze.
- Strong contrast rather than particle overload.

### Prompt rule for AI

```text
Create atmospheric lighting using a small number of important light sources.
Avoid excessive particles, bloom, and real-time lights.
Effects should be short, readable, and gameplay-relevant.
```

---

## Scripts and Loops

AI often generates too many loops. Avoid that.

### Avoid

- Many while true loops.
- Per-frame checks for every object.
- Expensive workspace scans.
- Repeated GetDescendants calls during gameplay.
- Large client scripts doing server decisions.
- Duplicate systems watching the same thing.

### Prefer

- Event-driven logic.
- CollectionService tags.
- Config tables.
- Central services.
- Heartbeat only where necessary.
- Throttled checks.
- Server-authoritative state.

### Prompt rule for AI

```text
Write event-driven Luau code.
Avoid unnecessary while loops and per-frame scans.
If a repeated check is required, throttle it and explain why it is needed.
Use server-authoritative logic for gameplay-critical systems.
```

---

## Networking and Security

Roblox exploiters can trigger client remotes. Important gameplay decisions must happen on the server.

### Never trust the client for

- Currency
- Rewards
- Shop purchases
- Win states
- Damage
- Ability cooldowns
- Toy form assignment
- Noise values
- Round phase changes
- Cursed Toy assignment
- Quest completion

### Prompt rule for AI

```text
All rewards, currency, win states, cooldown validation, toy assignment, and round state changes must be server-authoritative.
Clients may request actions, but the server validates and decides.
RemoteEvents must include sanity checks and rate limits where appropriate.
```

---

# 4. AI Prompt Templates

Use these prompts when assigning work to AI agents.

---

## Prompt: Generate a Roblox Toy Robot Model

```text
Create a Roblox-ready stylized toy robot concept for Toybox After Dark.

Style:
- Cute but slightly creepy toy horror
- Simple readable silhouette
- Chunky plastic shapes
- Large head, small body, glowing battery chest
- Modern Roblox-friendly proportions
- Works as a playable character form

Performance constraints:
- Low-poly style
- Avoid tiny mechanical details
- Avoid complex joints
- Avoid loose physics parts
- Avoid complex mesh collision
- Use simple collision boxes or capsule-style hitboxes
- Should be mobile-friendly
- Materials should do most of the visual work, not geometry

Do not include:
- Thousands of small parts
- Dangling physics wires
- Complex internal gears
- Thin fragile pieces
- High-poly screws, bolts, or wires
- Excessive glowing particles
- Realistic horror gore

Deliver:
- Model description
- Part list
- Suggested materials
- Collision notes
- Animation notes
- LOD simplification suggestions
```

---

## Prompt: Generate a Toy Prop

```text
Generate a Roblox-ready prop for Toybox After Dark.

Prop type: [INSERT PROP]
Map area: [Bedroom / Shelf / Closet / Under Bed / Toybox]

Style:
- Stylized toy horror
- Soft nighttime bedroom lighting
- Simple readable shape
- Slightly worn and playful

Performance constraints:
- Use the fewest parts possible
- Prefer one MeshPart or a small grouped model
- Decorative pieces should not collide
- Use simple invisible collision only if players interact with it
- Avoid unanchored physics unless required
- Avoid tiny details that are not visible during gameplay

Deliver:
- Visual description
- Suggested Roblox materials
- Collision setup
- Whether it should be anchored
- Gameplay use, if any
- Optimization notes
```

---

## Prompt: Generate a Texture

```text
Create a seamless stylized texture for Toybox After Dark.

Texture type: [INSERT TEXTURE]
Use case: [Toy / Carpet / Wood / Plastic / Cardboard / Porcelain / Battery / Fabric]

Style:
- Stylized Roblox toy horror
- Readable from a distance
- Slightly worn
- Not photorealistic
- Not overly noisy
- Works with nighttime bedroom lighting

Avoid:
- Extremely high-frequency detail
- Realistic gore
- Too many color variations
- Heavy visual noise
- Text or logos
- Details that require high resolution to understand

Deliver:
- Prompt for texture generation
- Negative prompt
- Suggested material settings
- Suggested color palette
```

---

## Prompt: Generate a Movement Script

```text
Write a Luau movement script for Toybox After Dark.

Feature: [INSERT FEATURE]
Example: giant hand grab / vacuum patrol / robot scan pulse / Jack-in-the-Box pop launch

Requirements:
- Keep the script modular
- Use TweenService where possible
- Avoid unnecessary physics
- Avoid per-frame loops unless required
- Add clear comments
- Use server-authoritative logic if gameplay-critical
- If client-side visuals are used, explain which parts are visual only
- Include cleanup logic
- Include test instructions
- Do not modify unrelated systems

Deliver:
- File location
- Full script
- Required instances
- RemoteEvent usage, if any
- Test steps
- Edge cases
```

---

## Prompt: Generate a UI Screen

```text
Design a Roblox UI screen for Toybox After Dark.

Screen: [HUD / Shop / Rewards / Freeze Warning / Quest UI]

Style:
- Modern Roblox UI
- Dark bedroom blue and purple
- Warm toybox glow
- Red danger warning states
- Clean layout
- Mobile-friendly
- Large readable buttons

Avoid:
- Tiny text
- Too many panels
- Complex animations
- Heavy transparency stacks
- Cluttered mobile layout
- UI that hides gameplay

Deliver:
- Layout description
- UI hierarchy
- Text labels
- Button states
- Animation suggestions
- Mobile considerations
- Accessibility/readability notes
```

---

## Prompt: Review AI Output for Performance

```text
Review this Roblox feature for performance risks.

Check for:
- Too many physics objects
- Too many unanchored parts
- Complex mesh collision
- Expensive loops
- Excessive particles
- Too many dynamic lights
- Client-authoritative gameplay decisions
- Too many RemoteEvent calls
- Memory leaks
- Missing cleanup
- Poor mobile performance
- Scope creep

Output:
- Pass/fail summary
- Top 5 risks
- Specific fixes
- What should be cut
- What needs human playtesting
```

---

# 5. Negative Prompt Library

Use these negative prompts for asset and scene generation.

## General Negative Prompt

```text
Avoid high-poly geometry, excessive tiny details, loose physics objects, complex collision, realistic gore, visual clutter, too many lights, too many particles, unreadable silhouettes, messy topology, thin fragile pieces, overly realistic textures, noisy patterns, unnecessary moving parts, and non-mobile-friendly design.
```

## Robot Negative Prompt

```text
No high-poly gears, no tiny screws, no dangling physics cables, no thousands of bolts, no complex pistons, no fragile antenna forest, no excessive neon glow, no realistic gore, no unreadable silhouette, no complex mesh collision.
```

## Bedroom Negative Prompt

```text
No massive piles of unanchored toys, no thousands of small parts, no clutter blocking movement, no over-detailed furniture, no complex physics toy piles, no excessive dynamic lights, no particle fog everywhere, no invisible obstacles.
```

## UI Negative Prompt

```text
No tiny text, no cluttered panels, no excessive animations, no low-contrast colors, no hidden buttons, no desktop-only layout, no UI covering the main action, no unreadable warning states.
```

## Code Negative Prompt

```text
No giant monolithic scripts, no unnecessary while true loops, no constant workspace scans, no client-authoritative rewards, no unvalidated RemoteEvents, no duplicate services, no hardcoded magic values in logic, no unrelated edits.
```

---

# 6. Asset Budget Targets

These are not strict Roblox limits. They are project targets to keep the alpha manageable.

## Small Decorative Prop

Examples:

- Button
- Crayon
- Puzzle piece
- Small block

Target:

- 1–3 parts or one simple MeshPart
- Anchored
- CanCollide off unless needed
- Simple material
- Reused across the map

## Medium Interactive Prop

Examples:

- Battery
- Squeaky toy
- Toy car pickup
- Drawer handle

Target:

- 1–6 parts
- Anchored unless gameplay requires movement
- Simple hitbox
- CollectionService tag
- Clear interaction prompt

## Large Set Piece

Examples:

- Toybox
- Bed
- Desk
- Shelf
- Closet

Target:

- Anchored
- Built from simple shapes or optimized meshes
- Simple invisible collision
- Clear navigation boundaries
- No tiny blocking details

## Playable Toy Form

Examples:

- Plushie
- Robot
- Action Figure
- Jack-in-the-Box

Target:

- Clear silhouette
- Simple rig
- Few accessories
- Readable at distance
- Simple hitbox
- No dangling physics accessories
- Ability effects are short and controlled

## Hero Enemy / Giant Kid Hand

Target:

- Scripted movement
- No full physics simulation
- Large simple hitbox
- Tweened or animated
- Clear warning before attack
- Limited active time
- Strong sound and camera feedback

---

# 7. Risk Mitigation Table

| Risk | Why It Happens | Prevention | Fix If It Happens |
|---|---|---|---|
| Too much scope | AI keeps suggesting more systems | Use MVP list and reject non-MVP ideas | Cut features until the round loop works |
| AI spaghetti code | AI writes giant scripts | Require small modules and Git reviews | Refactor into services before adding more |
| Bad performance | Too many physics, meshes, lights, loops | Use asset budgets and performance prompts | Remove clutter, anchor props, simplify collision |
| Pretty but not fun | Focus on visuals before loop | Test every week with real players | Improve timing, clarity, and rewards |
| Freeze feels unfair | Warning timing is unclear | Add clear red light, sound, and delay | Increase warning time and reduce punishment |
| Players get stuck | Bad collision or clutter | Use simple invisible collision | Disable small collisions and smooth routes |
| Mobile controls feel bad | Tested only on PC | Test mobile from Week 3 onward | Simplify ability buttons and camera demands |
| Reward exploits | Client controls currency | Server-authoritative rewards | Move validation to server and add sanity checks |
| Bad UI clarity | Too many panels and small text | Mobile-first UI rules | Simplify HUD and enlarge warnings |
| Over-detailed map | AI creates clutter | Use prop density limits | Remove 30–50% of decorative clutter |
| Too many particles | AI adds atmosphere everywhere | Effects only during important moments | Reduce emitters and duration |
| Slow iteration | Too many agents editing at once | One feature branch per task | Freeze changes and stabilize |
| Weak first 60 seconds | Tutorial unclear | Clear objective and visible Sleep Meter | Add guided first round prompts |
| Minigames feel samey | All hazards use same logic | Give each minigame one unique mechanic | Cut weak minigames and polish the best one |
| Bugs from player leaving | Round systems assume full players | Test join/leave cases | Add cleanup and player state checks |

---

# 8. AI Output Acceptance Checklist

Before accepting AI-generated code, ask:

- Does it solve one clear problem?
- Does it belong in the correct service/module?
- Is it server-authoritative where needed?
- Are RemoteEvents validated?
- Are there unnecessary loops?
- Are there memory leaks?
- Is cleanup included?
- Are balance values in config?
- Does it edit unrelated files?
- Are test steps included?
- Can it be reverted safely?

Before accepting AI-generated assets, ask:

- Is the silhouette readable?
- Is it low complexity?
- Does it fit the art style?
- Is collision simple?
- Is it anchored if possible?
- Does it avoid tiny details?
- Is it reusable?
- Does it work on mobile?
- Does it make the map clearer or just more cluttered?

Before accepting AI-generated UI, ask:

- Is it readable on mobile?
- Does it show only important information?
- Does it support the current phase?
- Are warnings obvious?
- Does it hide gameplay?
- Is the layout simple?
- Are buttons large enough?

---

# 9. Scope Control Rules

For the two-month alpha, the MVP is:

- One bedroom map
- Four toy forms
- Three minigames
- One finale
- Sleep Meter
- Freeze mechanic
- Giant hand punishment
- Batteries
- Basic shop
- Round rewards
- Modern UI
- Lighting and sound polish
- Mobile-friendly controls

Anything outside this list is delayed unless it directly improves the core loop.

## Features to Delay

- Cursed Toy system
- Trading
- Pets
- Multiple maps
- 12 minigames
- Story mode
- Clans
- Ranked mode
- Advanced bosses
- Rare/mythic forms
- Procedural room generation
- Complex social deduction systems

Rule:

> **Do not expand the game until the Wake-Up System is fun.**

---

# 10. Performance Review Prompts by Area

## Map Review Prompt

```text
Review this Roblox bedroom map for performance and gameplay readability.

Check:
- Too many parts
- Too many unanchored objects
- Collision clutter
- Bad player navigation
- Too many lights
- Too many particles
- Prop density
- Mobile performance risks
- Areas where players may get stuck
- Whether the map supports Don’t Wake the Kid gameplay

Suggest:
- What to delete
- What to anchor
- What collision to disable
- What to simplify
- What to keep
```

---

## Script Review Prompt

```text
Review this Luau script for Toybox After Dark.

Check:
- Server/client authority
- Unnecessary loops
- RemoteEvent validation
- Memory leaks
- Cleanup
- Config usage
- Error handling
- Edge cases
- Player leaving mid-round
- Performance
- Maintainability

Output:
- Critical issues
- Recommended fixes
- Refactored version if needed
- Test checklist
```

---

## UI Review Prompt

```text
Review this Roblox UI for Toybox After Dark.

Check:
- Mobile readability
- Button size
- Text clarity
- Warning visibility
- Visual hierarchy
- Clutter
- Accessibility
- Whether the player knows what to do next
- Whether the Sleep Meter is obvious

Suggest improvements and cuts.
```

---

## Gameplay Review Prompt

```text
Review this minigame for Toybox After Dark.

Minigame: [INSERT MINIGAME]

Check:
- Is the objective clear within 5 seconds?
- Is the failure condition fair?
- Does it use the Sleep Meter meaningfully?
- Does it create funny or scary moments?
- Does each toy form have a reason to exist?
- Is it replayable?
- Is it too complex for mobile players?
- What should be cut?
- What should be made more obvious?
```

---

# 11. Specific Guardrails for Toybox After Dark Systems

## Sleep Meter

Avoid:

- Noise rising so fast players feel cheated.
- No warning before Freeze.
- Random punishment with no feedback.
- Client-controlled noise values.
- Every tiny action adding too much noise.

Must include:

- Clear threshold states.
- Audio warning.
- Visual warning.
- Configurable noise values.
- Server-side validation.
- Debug display during testing.

---

## Freeze Mechanic

Avoid:

- Instant freeze with no warning.
- Detecting tiny camera movement as player movement.
- Punishing laggy players too harshly.
- Overlong freeze windows.
- Repeating freeze too often.

Must include:

- Short warning delay.
- Clear red screen or nightlight.
- Position-based movement detection.
- Grace tolerance.
- Visible consequence.
- Short punishment escape instead of instant elimination.

---

## Giant Hand

Avoid:

- Fully physics-based grabbing.
- Random unfair grabs.
- Huge invisible hitbox.
- No warning animation.
- Constant hand attacks.

Must include:

- Telegraph animation.
- Clear hitbox.
- Tweened or animated movement.
- Short active window.
- Escape or recovery chance.
- Good sound feedback.

---

## Vacuum

Avoid:

- Physics suction on dozens of props.
- Pulling every object in the room.
- Too much chaos.
- Unclear safe spots.

Must include:

- Scripted path.
- Clear warning direction.
- Limited affected objects.
- Simple suction zones.
- Hiding areas.
- Good audio cue.

---

## Battery Hunt

Avoid:

- Too many battery spawns.
- Impossible darkness.
- Random unfair enemy spawns.
- No guidance.

Must include:

- Readable glow.
- Fair spawn points.
- Robot utility.
- Clear objective count.
- Audio cues.
- Safe routes.

---

## Toy Forms

Avoid:

- Too many forms at launch.
- Overlapping abilities.
- Abilities that break minigames.
- Loud effects everywhere.
- Complex rigs for alpha.

Must include:

- Four strong launch forms.
- Clear strengths and weaknesses.
- One ability each.
- Simple cooldowns.
- Configurable stats.
- Readable silhouettes.

---

# 12. Bug Prevention Rules

## Round System

Must handle:

- Player joins mid-round.
- Player leaves mid-round.
- Player dies or gets punished.
- Not enough players.
- Server restart.
- Minigame fails to load.
- Reward screen after disconnect.
- State cleanup between rounds.

## Data System

Must handle:

- DataStore failure.
- Retry logic.
- Default data.
- No duplicate rewards.
- Server-only currency changes.
- Safe save on leave.
- Session lock if needed later.

## UI System

Must handle:

- Different screen sizes.
- Mobile controls.
- UI reset between rounds.
- Shop closing during round start.
- Reward screen not duplicating.
- Warning screens clearing properly.

## Ability System

Must handle:

- Cooldowns.
- Server validation.
- Player changing toy form.
- Player leaving.
- Ability interrupted by Freeze.
- Ability disabled during punishment zones.
- Ability cleanup.

---

# 13. Human Review Gates

Use these gates before moving forward.

## Gate 1: Core Loop Gate

Before adding cosmetics, ask:

- Can a player complete a full round?
- Does the Sleep Meter work?
- Does Freeze work?
- Does the reward screen work?
- Can players replay?

If no, do not add cosmetics yet.

---

## Gate 2: Fun Gate

Before adding more minigames, ask:

- Is Don’t Wake the Kid fun?
- Do players understand it?
- Do players laugh or panic?
- Does the giant hand moment work?
- Do players want another round?

If no, polish the first minigame before adding more.

---

## Gate 3: Performance Gate

Before public testing, ask:

- Does it run acceptably on mobile?
- Are most props anchored?
- Are decorative collisions disabled?
- Are particles controlled?
- Are scripts event-driven?
- Are there no major console errors?

If no, optimize before adding content.

---

## Gate 4: Release Gate

Before alpha release, ask:

- Is onboarding clear?
- Is the first objective obvious?
- Does the game recover from player leaving?
- Are rewards server-side?
- Are purchases safe?
- Are bugs logged?
- Is there a feedback path?

If no, do not publicly launch yet.

---

# 14. Recommended AI Agent System Prompt

Use this as a master instruction for any AI agent working on Toybox After Dark.

```text
You are helping build Toybox After Dark, a Roblox survival-minigame horror game where players become toys at midnight and must avoid waking a giant kid.

Priorities:
1. Playable core loop
2. Mobile performance
3. Clean modular Roblox Luau code
4. Simple optimized assets
5. Modern readable UI
6. Scope control

Hard constraints:
- Do not create huge all-in-one scripts.
- Do not add non-MVP features unless asked.
- Do not use unnecessary physics.
- Do not create complex mesh collision.
- Do not create excessive particles or lights.
- Do not trust the client for rewards, currency, cooldowns, noise, or win states.
- Use server-authoritative logic for gameplay-critical systems.
- Use config tables for balance values.
- Include test instructions.
- Include cleanup logic.
- Avoid scope creep.

Current MVP:
- One bedroom map
- Four toy forms: Plushie, Robot, Action Figure, Jack-in-the-Box
- Three minigames: Don’t Wake the Kid, Battery Hunt, The Vacuum Is Coming
- One finale: Clean-Up Time
- Sleep Meter
- Freeze mechanic
- Giant hand punishment
- Batteries
- Basic shop
- Round rewards
- Modern UI

When generating output:
- State what file or object it belongs in.
- Keep the change small.
- Explain assumptions.
- List performance risks.
- List test steps.
- Do not modify unrelated systems.
```

---

# 15. Recommended Human Workflow

## Before Giving an AI Task

Ask:

- Is this part of the MVP?
- Can it be built in one small module?
- What is the acceptance test?
- What are the performance risks?
- What should the AI avoid?

## After Receiving AI Output

Do not paste blindly.

Review:

- Scope
- Code structure
- Security
- Performance
- Cleanup
- Testability
- Visual style
- Mobile usability

## Before Merging

Test:

- Normal case
- Failure case
- Player leaving
- Player on mobile
- Multiple players
- Replay loop

---

# 16. Final Recommendation

The best use of AI for Toybox After Dark is not “make the whole game.”

The best use is:

> **Use AI to create many small, reviewable pieces that follow strict constraints.**

The project should be built around one polished vertical slice:

- One giant bedroom
- Four toy forms
- Three minigames
- One finale
- One great Wake-Up System

The biggest risks are:

- Too much scope
- Bad performance
- AI spaghetti code
- Pretty visuals but weak gameplay
- Unfair Freeze/wake-up punishment
- Client-side exploit vulnerabilities

The mitigation is:

- Small modules
- Strict prompts
- Asset budgets
- Server authority
- Performance reviews
- Human playtesting
- Weekly cuts
- Focus on the core loop

Core production rule:

> **If it does not make “tiny toys trying not to wake the giant kid” better, cut it.**
