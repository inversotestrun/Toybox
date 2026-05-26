# Toybox After Dark: AI Automation and 2-Month Production Plan

## Purpose

This document explains what parts of **Toybox After Dark** can be automated or accelerated with AI, how to structure a small AI-assisted Roblox development workflow, and what a realistic two-month production plan should look like for a one-person or two-person team.

The goal is not to have AI make the entire game automatically.

The goal is:

> **AI drafts, generates, tests, and accelerates. Humans decide, integrate, polish, and playtest.**

---

# 1. Overall Strategy

As a one-person or two-person team, the strongest setup is:

- Use AI for code scaffolding.
- Use AI for asset variations.
- Use AI for UI drafts.
- Use AI for texture and icon ideas.
- Use AI for documentation and task breakdowns.
- Use AI for test checklists and bug reproduction.
- Use humans for gameplay feel, final art direction, integration, playtesting, and polish.

AI should speed up production, but it should not control the full creative direction.

The best rule:

> **AI builds first drafts. You own the final game.**

---

# 2. Best Things to Automate with AI

## Code Scaffolding

AI is very useful for creating the first version of repetitive systems.

Good systems to generate with AI:

- Round system
- Phase manager
- Toy mutation system
- Sleep Meter / noise system
- Ability framework
- Minigame framework
- Reward system
- Shop system
- Quest system
- UI controllers
- DataStore wrapper
- Debug commands
- Admin testing tools

Example modules:

```text
RoundService
NoiseService
ToyFormService
AbilityService
MinigameService
RewardService
PlayerDataService
UIService
CursedToyService
```

Important rule:

> Do not let AI write one giant script that controls everything.

Instead, use small modules with clear jobs.

---

## Studio Connection and Agent Workflow

There are two good workflows.

## Workflow A: Roblox Studio MCP

Use Roblox Studio MCP when you want AI tools to interact with the actual Roblox Studio scene.

Use it for:

- Inspecting game hierarchy
- Editing scripts
- Inserting objects
- Creating test instances
- Placing props
- Running small Studio commands
- Checking where systems are located

Studio MCP is useful when the AI needs awareness of the actual Studio environment.

## Workflow B: Rojo + Git

Use Rojo and Git for the main codebase.

This lets you:

- Work in VS Code, Cursor, Claude Code, Codex, or another AI coding setup
- Keep scripts as real files
- Use Git version control
- Review changes
- Revert bad AI edits
- Organize the project professionally

Recommended setup:

> **Use Rojo + Git as the source of truth. Use MCP for Studio-aware edits and quick prototyping.**

---

# 3. Textures and Materials

Textures are one of the best things to automate.

AI can help generate:

- Plush fabric
- Worn carpet
- Plastic toy texture
- Cracked porcelain doll material
- Old wood shelf material
- Rubber toy material
- Cardboard toybox texture
- Dusty under-bed material
- Glowing battery texture
- Sticker decals
- UI icons
- Shop icons
- Badge icons

Good texture style for Toybox After Dark:

> **Cute toy materials mixed with dark bedroom horror lighting.**

Example texture prompts:

```text
Soft worn plush fabric texture, slightly dusty, cozy but creepy, stylized Roblox toy horror, seamless material
```

```text
Scratched glossy plastic toy texture, colorful but worn, stylized game asset, clean readable details
```

```text
Dark blue bedroom carpet texture with subtle fibers, nighttime lighting, stylized Roblox horror environment
```

AI can generate many options quickly.

Human job:

- Pick the best ones.
- Keep the style consistent.
- Avoid messy or over-detailed textures.
- Make sure everything fits Roblox performance limits.

---

# 4. 3D Models and Props

AI can help create or draft simple props.

Good AI-generated or procedural-model targets:

- Toy blocks
- Crayons
- Toy cars
- Batteries
- Toy soldiers
- Pillows
- Books
- Shelves
- Dollhouse furniture
- Puzzle pieces
- Buttons
- Cardboard boxes
- Toybox decorations
- Stickers
- Plastic ramps
- Squeaky toys

Be careful with hero assets.

Human-polish targets:

- Main toy character models
- The giant kid
- Monster under the bed
- Important boss assets
- Main thumbnail assets
- Key animations
- Main map composition

AI can create drafts and variations, but the game’s identity depends on the main characters and map looking strong.

---

# 5. Movement and Animation

AI can automate simple movement scripts, but humans must tune the feel.

Good AI-assisted movement systems:

- TweenService movement scripts
- Giant hand grab sequence
- Vacuum movement path
- Shelf collapse sequence
- Toybox opening animation
- Lights flickering
- Camera shake
- Red-light freeze effect
- Robot scan pulse
- Jack-in-the-Box pop launch
- Action figure dash
- Plushie flop pose
- Race car boost movement

Human-tuned elements:

- Walk speed
- Acceleration
- Jump height
- Ability cooldowns
- Camera shake intensity
- Hitboxes
- Animation timing
- Character scale
- Mobile responsiveness

Important rule:

> AI can write the first version of movement. Humans must tune the feel.

For a two-month alpha, avoid building a complex custom character controller.

Use Roblox default movement where possible, then layer toy abilities on top.

---

# 6. UI and UX

AI can help heavily with UI.

AI can generate:

- UI layout ideas
- HUD wireframes
- Button labels
- Shop layout
- Quest UI
- Round results screen
- Warning messages
- Tooltip copy
- Icon prompts
- Color palette ideas

Essential UI for Toybox After Dark:

- Kid Sleep Meter
- Objective panel
- Toy ability button
- Battery counter
- Round timer
- Freeze warning
- Awake event warning
- Reward screen
- Shop screen

Recommended style:

> **Dark bedroom blue/purple + warm toybox glow + red danger warnings.**

The UI should look modern but stay simple.

Players should instantly understand:

- What phase they are in
- How close the kid is to waking up
- What their ability does
- Where they need to go
- What reward they earned

---

# 7. Minigame Creation

AI can help create minigame structure, but the launch set should stay small.

For the first two months, build only:

1. Don’t Wake the Kid
2. Battery Hunt
3. The Vacuum Is Coming
4. Clean-Up Time finale

AI can generate:

- Minigame state machines
- Objective logic
- Spawn-point setup
- Hazard scripts
- Reward logic
- Timer logic
- Debug commands

Humans must tune:

- Pacing
- Difficulty
- Map routes
- Hiding spots
- Whether the minigame is actually fun

Important rule:

> Do not launch with 12 minigames. Launch with 3 polished ones.

---

# 8. QA and Bug Finding

AI is very useful for QA support.

Use AI/test agents for:

- Walking through the tutorial
- Checking if rounds start correctly
- Checking if rounds end correctly
- Testing if Freeze detects movement
- Testing if players can escape punishment zones
- Testing if rewards are granted
- Testing if UI updates properly
- Checking logs for errors
- Simulating players leaving mid-round
- Creating bug reports with reproduction steps

Humans still need to playtest.

AI can catch technical issues.

Humans decide whether the game is fun.

---

# 9. What Not to Automate Too Much

## Core Game Feel

The difference between an average game and an addictive one will be timing.

Human-tune:

- How long Freeze lasts
- How fast noise builds
- How scary the kid wake-up feels
- How fast players move
- How punishing failure is
- Whether players want another round

AI can suggest numbers.

You must test and tune them.

---

## Final Map Layout

AI can place props, but humans need to design readable paths.

A good map needs:

- Obvious escape routes
- Hiding spots
- High-risk/high-reward zones
- Line-of-sight blockers
- Safe zones
- Chase routes
- Vertical routes
- Clear objective areas

A good map is not just pretty.

A good map creates stories.

---

## Network and Security Logic

Do not trust client-side code for important gameplay systems.

Human-review all:

- RemoteEvents
- RemoteFunctions
- DataStore writes
- Shop purchases
- Reward granting
- Ability cooldowns
- Player stats
- Anti-exploit checks
- Currency changes
- Win/loss states

Important rule:

> Rewards, currency, cooldowns, and win states should be server-authoritative.

AI often writes insecure Roblox code unless you explicitly ask for secure server-side logic.

---

## Final Art Taste

AI art can become inconsistent.

You need a style guide.

Recommended style direction:

> **Modern toy horror: cute shapes, glossy toy materials, soft bedroom lighting, creepy shadows, and simple readable silhouettes.**

Every asset should match that style.

---

# 10. Recommended Agent Setup

For a one-person or two-person team, do not run 20 agents.

Use around 5–6 clear agents.

---

## Agent 1: Game Architect

Job:

- Maintain the game design document
- Break features into tasks
- Keep scope under control
- Separate MVP features from later features
- Track weekly goals

Output:

- Weekly sprint plan
- Feature checklist
- Risk list
- Priority list

---

## Agent 2: Roblox Systems Coder

Job:

- Generate Luau modules
- Write server/client structure
- Create services
- Build minigame framework
- Help with Roblox APIs

Output:

- Small pull requests
- One module at a time
- Comments
- Test instructions

---

## Agent 3: Studio Builder / World Agent

Job:

- Place props
- Generate map variants
- Create blockouts
- Use procedural models
- Organize Workspace hierarchy
- Set up zones

Output:

- Bedroom blockout
- Prop placement
- Minigame zones
- Map iteration notes

---

## Agent 4: UI/UX Agent

Job:

- Design HUD
- Create UI copy
- Generate icon concepts
- Create warning screens
- Improve clarity
- Suggest better onboarding

Output:

- ScreenGui structure
- UI style guide
- Icon prompt list
- Warning text
- Shop layout

---

## Agent 5: QA/Test Agent

Job:

- Create playtest checklist
- Test edge cases
- Inspect logs
- Make bug reports
- Re-test fixes

Output:

- Bugs with reproduction steps
- Severity labels
- Suggested fixes
- Regression checklist

---

## Agent 6: Art/Asset Prompt Agent

Job:

- Generate prompts for textures
- Generate prompts for models
- Generate prompts for icons
- Keep art style consistent
- Create asset naming rules

Output:

- Texture prompts
- Model prompts
- Icon prompts
- Asset import checklist

---

# 11. Two-Month Production Plan

## Week 1: Foundation

Goal:

> Build the playable skeleton.

Build:

- Rojo/Git setup
- Roblox Studio place
- Giant bedroom blockout
- Round state machine
- Player spawn/lobby
- Basic Sleep Meter UI
- Basic battery pickup

AI helps with:

- Code scaffolding
- Folder structure
- Map prop list
- GDD-to-task breakdown

Human focus:

- Scale of the bedroom
- Mood
- Deciding what feels fun

---

## Week 2: Mutation System

Goal:

> Players can become toys.

Build:

- Toy form assignment
- Toy stats
- Ability framework
- Plushie
- Robot
- Action Figure
- Jack-in-the-Box

AI helps with:

- ToyFormService
- AbilityService
- First ability scripts
- Tooltips
- UI copy

Human focus:

- Movement feel
- Ability timing
- Making each toy feel different

---

## Week 3: Sleep Meter and Freeze

Goal:

> The main hook works.

Build:

- Noise events
- Sleep Meter thresholds
- Freeze warning
- Movement detection
- Giant hand punishment
- Laundry basket escape

AI helps with:

- Movement detection logic
- Noise source table
- Giant hand sequence draft
- Test cases

Human focus:

- Tension
- Warning timing
- Making Freeze feel fair

This is the most important week.

---

## Week 4: First Minigame

Goal:

> One genuinely fun minigame.

Build:

- Don’t Wake the Kid
- Crossing objective
- Safe/hazard zones
- Red light / green light timing
- Reward logic
- Fail logic

AI helps with:

- Minigame framework
- Timer logic
- UI messages
- Debug tools

Human focus:

- Fun
- Clarity
- Camera and sound moments

By the end of Week 4, the game should have a vertical slice.

---

## Week 5: Two More Minigames

Goal:

> Full basic round.

Build:

- Battery Hunt
- The Vacuum Is Coming
- Minigame voting or randomizer
- Battery rewards
- Round results screen

AI helps with:

- Darkness logic
- Battery spawn logic
- Vacuum pathing
- Reward screen UI

Human focus:

- Pacing
- Avoiding frustration
- Making each minigame feel distinct

---

## Week 6: Progression and Cosmetics

Goal:

> Players have a reason to replay.

Build:

- Player data
- Battery currency
- Shop
- Basic skins
- Toy mastery level
- Daily quests

AI helps with:

- Shop UI
- DataStore wrapper
- Quest templates
- Cosmetic names
- Cosmetic descriptions

Human focus:

- Secure server-side rewards
- Simple economy
- No pay-to-win

---

## Week 7: Polish and QA

Goal:

> Make it feel like a real game.

Build/fix:

- Animations
- Sounds
- Lighting
- UI polish
- Mobile controls
- Bug fixes
- Loading screens
- Tutorial prompts
- Private test server

AI helps with:

- Bug triage
- Playtest scripts
- Error log analysis
- Polish checklist

Human focus:

- Playtesting with real people
- Cutting anything broken
- Improving the first 60 seconds

---

## Week 8: Launch-Ready Alpha

Goal:

> Stable public test.

Build:

- Onboarding
- Thumbnail/icon
- Game page copy
- Badges
- Analytics events
- Final balance pass
- Bug fixing
- Release checklist

AI helps with:

- Store copy
- Thumbnail prompt ideas
- Update notes
- Tutorial text
- Analytics checklist

Human focus:

- Final QA
- Server stability
- First player experience

---

# 12. Realistic Two-Month MVP

## Must-Have

- One giant bedroom map
- Four toy forms
- Three minigames
- One finale
- Sleep Meter
- Freeze system
- Giant hand punishment
- Batteries
- Basic shop
- Round rewards
- Modern UI
- Good lighting
- Basic sound design
- Mobile-friendly controls

## Cut Until Later

- Cursed Toy system
- 12 minigames
- Trading
- Pets
- Advanced story
- Multiple maps
- Rare/mythic toy forms
- Huge boss fight
- Complex procedural generation
- Ranked mode
- Clans

The Cursed Toy system is cool, but it should come after the base game is fun.

Social deduction adds complexity and bugs.

---

# 13. Recommended Technical Architecture

Use a clean service-based structure.

```text
ReplicatedStorage
  Shared
    Config
      ToyForms.lua
      NoiseValues.lua
      Minigames.lua
      Rewards.lua
    Packages
    Util

ServerScriptService
  Server
    Services
      RoundService.lua
      NoiseService.lua
      ToyFormService.lua
      AbilityService.lua
      MinigameService.lua
      RewardService.lua
      PlayerDataService.lua
      ShopService.lua
      QuestService.lua

StarterPlayer
  StarterPlayerScripts
    Client
      Controllers
        UIController.lua
        AbilityController.lua
        CameraController.lua
        SoundController.lua

StarterGui
  HUD
  ShopUI
  RewardUI
```

Keep configs separate so AI can safely edit values without touching important logic.

Example config:

```lua
return {
    Jump = 2,
    SprintPerSecond = 1,
    Crash = 10,
    LoudAbility = 15,
    SqueakyToy = 20,
    RobotLowBatteryBeep = 5,
    JackInTheBoxPop = 25,
}
```

This makes balancing easier.

---

# 14. What AI Can Model Specifically

## Environment Props

Good to automate:

- Toy blocks
- Crayons
- Toy cars
- Books
- Pillows
- Shelves
- Toybox
- Puzzle pieces
- Buttons
- Stickers
- Plastic ramps
- Dollhouse furniture

## Textures

Good to automate:

- Plush fabric
- Plastic scratches
- Carpet fibers
- Cardboard
- Old wood
- Porcelain cracks
- Battery glow
- Dusty shadows

## UI Assets

Good to automate:

- Battery icon
- Sleep meter icon
- Toy ability icons
- Shop icons
- Quest icons
- Warning panels
- Badge art

## Motion Sequences

Good to automate with scripts:

- Toybox opening
- Lights flicker
- Red freeze pulse
- Giant hand moving along a path
- Vacuum patrolling
- Shelf collapse
- Battery glow pulse
- Robot scan ring
- Jack-in-the-Box pop

## Character Animations

Partially automate:

- Idle poses
- Toy pose freeze
- Plushie flop
- Robot power-down
- Action figure dash pose
- Doll stare pose

Human polish is still needed for animation timing.

---

# 15. Biggest Risks

## Risk 1: Too Much Scope

This idea can become huge.

Do not build all toy forms and all minigames.

Your goal is not a complete final game.

Your goal is:

> **One addictive loop.**

---

## Risk 2: AI-Generated Spaghetti Code

Avoid giant scripts.

Rule:

> **One module, one job, one change at a time.**

Use Git so you can revert bad changes.

---

## Risk 3: Pretty But Not Fun

AI can make things look good, but you need constant testing.

Every week, ask:

- Did people understand what to do?
- Did they laugh or panic?
- Did they want another round?
- Did anyone get unfairly punished?
- Was the Sleep Meter clear?

---

## Risk 4: Bad Performance

Many Roblox players are on mobile or tablet.

Avoid:

- Too many physics objects
- Too many unanchored props
- Huge particle spam
- Complex mesh overload
- Too many real-time lights
- Expensive pathfinding for lots of NPCs

Use fake motion where possible:

- TweenService
- Anchored models
- Simple hitboxes
- Trigger zones
- Pre-baked paths

---

# 16. Recommended Alpha Scope

Build **Toybox After Dark: Alpha** like this:

## Core Alpha

- One polished bedroom
- Four toy forms
- Three minigames
- One finale
- Sleep Meter
- Freeze mechanic
- Giant hand punishment
- Batteries and basic shop
- Modern UI
- Good lighting and sound

## Core Viral Moment

The key moment should be:

> Everyone is running.  
> The screen flashes **FREEZE**.  
> One player moves.  
> A giant hand grabs them.  
> The end screen says they caused 47% of the noise.

That one moment can carry the game.

---

# 17. Human Responsibilities

Even with AI agents, the humans must own:

- Scope decisions
- Final gameplay feel
- Final art direction
- Bug prioritization
- Playtest interpretation
- Economy balance
- Security review
- Release quality
- Player feedback decisions

Your two most important jobs:

1. **Keep the game scoped.**
2. **Make the core loop feel good.**

---

# 18. AI Responsibilities

AI should help with:

- Drafting code
- Creating repetitive systems
- Generating task lists
- Making UI copy
- Creating texture prompts
- Drafting shop items
- Generating icons
- Writing test cases
- Explaining bugs
- Refactoring modules
- Creating documentation
- Suggesting balance values
- Producing multiple asset variations

AI is the production multiplier.

Humans are the creative directors.

---

# 19. Practical Daily Workflow

## Morning

- Review yesterday’s bugs.
- Pick 1–3 tasks only.
- Ask Game Architect agent to confirm scope.
- Assign coding tasks to Systems Coder agent.

## Midday

- Integrate code.
- Test in Studio.
- Fix obvious errors.
- Ask QA agent to generate test cases.

## Afternoon

- Playtest the feature.
- Adjust feel manually.
- Commit working changes.
- Update task board.

## End of Day

- Record what works.
- Record what is broken.
- Cut anything that is too complicated.
- Prepare next day’s tasks.

Important rule:

> Never let the AI continue building on broken systems.

Fix the foundation first.

---

# 20. Suggested Tool Stack

## Core

- Roblox Studio
- Roblox Studio MCP
- Rojo
- GitHub
- VS Code or Cursor
- Luau language tooling

## Helpful

- StyLua for formatting
- Selene for Luau linting
- Blender for important hero models
- Figma or similar for UI layouts
- Image generation tool for icons and texture concepts
- Trello, Linear, Notion, or GitHub Projects for task tracking

## Source of Truth

Use Git as the source of truth for code.

Use Studio for world-building and testing.

Use a living Markdown document for game design and production plans.

---

# 21. Final Recommendation

A good playable alpha in two months is realistic if the scope is disciplined.

A polished, bug-free full game is not realistic.

Target this instead:

> **A strong alpha that players can understand, play, enjoy, and replay.**

The strongest build target is:

- One polished bedroom
- Four toy forms
- Three minigames
- One finale
- One great Sleep Meter system
- One unforgettable giant kid wake-up moment

The game’s heart is not the number of features.

The game’s heart is:

> **Tiny living toys trying not to wake the giant kid who owns the room.**

Everything should support that fantasy.

---

# 22. Source Links

Useful public references for this workflow:

- Roblox Studio MCP documentation: https://create.roblox.com/docs/studio/mcp
- Roblox Studio agentic workflows announcement: https://about.roblox.com/newsroom/2026/04/roblox-studio-going-agentic
- Rojo documentation: https://rojo.space/docs/v7/
- Rojo GitHub repository: https://github.com/rojo-rbx/rojo
- Roblox Texture Generator documentation: https://create.roblox.com/docs/studio/texture-generator
- Roblox Procedural Models documentation: https://create.roblox.com/docs/parts/procedural-models
