# FOUNDING_CONVERSATION.md

> **Role for LLMs:** Historical context. This is the original chat transcript that produced the Toybox After Dark game concept and AI automation plan. It captures the user's intent, priorities, and thinking process.
>
> **When to read:** When you need to understand *why* a decision was made, or when the user references "the original chat" or "what we talked about before."
>
> **NOT the source of truth for:** Anything normative. If this file conflicts with `../PROJECT_BLUEPRINT.md`, the blueprint wins. This is history, not specification.

---

## Status

This is the raw chat log preserved exactly as it was. It predates the PROJECT_BLUEPRINT.md restructuring. Key context it provides:

1. The user's original intent: a unique Roblox survival horror game with toy transformations
2. The "Don't Wake the Kid" concept as the core identity
3. The decision to use AI agents for production acceleration
4. The two-month timeline constraint
5. The preference for modern UI, clean movement, and mobile-first design
6. The explicit desire to avoid scope creep, spaghetti code, and pay-to-win

The blueprint consolidated and restructured all of this into a shippable plan.

---

<!-- Original chat transcript preserved below -->

I’ll package the full A–Z blueprint into a clean Markdown document with headings, sections, and a launch/MVP build plan.

Thought for a few seconds

Done — I made the full Markdown file here:

Download the Toybox After Dark blueprint 

what parts can we automate with ai, Essentially, what parts can we automate by AI, whether it's textures, movements? I plan on having a multitude of agents running in order to develop this. I know there is a way to link up Roblox Studio with your code, so what parts can we model? Let's say I'm a one-person team, up to two people. What do you think would be best in order to fully get this done within two months, have actual good movements, no issues, no bugs? Of course, there's going to be bugs, but to get like a sort of good playthrough working, I know you want to make sure it's modern graphics, modern UI, playable characters. So all of that, what do you think?

I’ll treat this like a real two-month production plan for a tiny team: what AI should generate, what humans must own, and how to connect Roblox Studio to a code/agent workflow without creating chaos.

Thought for 20s

Yes — as a 1–2 person team, you can use AI heavily, but you should not try to let AI “make the whole game.” The winning setup is:

AI builds drafts, variations, boilerplate, assets, tests, and content.
You own taste, integration, playtesting, polish, and final decisions.

Roblox now officially supports AI-assisted workflows through Roblox Assistant, Studio MCP, and agentic planning/build/test workflows. Roblox says Studio’s MCP server can connect AI coding tools to Studio so they can read game structure, edit scripts, insert models, and execute code. Roblox also announced newer agentic workflows for planning, building, and testing, including Assistant analyzing code/data models, creating editable action plans, mesh/procedural generation, and playtesting agents.

For Toybox After Dark, here is what I would automate.

Best AI automation areas
1. Code scaffolding

AI should help generate the boring but important systems:

Round system
Phase manager
Toy mutation system
Sleep Meter / noise system
Ability framework
Minigame framework
Reward system
Shop system
Quest system
UI controllers
DataStore wrapper
Debug commands
Admin testing tools

For example, AI can generate first-pass modules like:

RoundService
NoiseService
ToyFormService
AbilityService
MinigameService
RewardService
PlayerDataService
UIService
CursedToyService

Do not let AI randomly write huge scripts straight into Studio without review. Use it to produce small modules, then test them one by one.

Best approach: use Rojo + VS Code/Cursor/Claude/Codex + GitHub. Rojo is designed to let Roblox developers use external files, VS Code, Git, and professional code tooling with Roblox projects.

2. Studio connection / agent workflow

You have two good workflows:

Workflow A: Roblox Studio MCP

Use Studio MCP when you want AI tools to interact with the actual Studio scene: inspect hierarchy, insert objects, edit scripts, run code, and make changes inside the place file. Roblox’s own docs describe MCP as a way to connect AI coding tools to Studio for reading structure, editing scripts, inserting models, and executing code.

Use MCP for:

placing map objects
creating test instances
editing scripts
checking object hierarchy
running small Studio commands
asking AI to inspect where systems are located
Workflow B: Rojo + Git

Use Rojo for serious code. This lets you keep your Roblox scripts as real files, use Git, review changes, revert bad AI edits, and run linters/formatters. Rojo’s docs specifically highlight external editors, Git/version control, and tools like Selene and StyLua.

My recommendation:
Use Rojo + Git as the main source of truth. Use MCP for Studio-aware edits and quick prototyping.

What AI should make for Toybox After Dark
Textures and materials

This is one of the best areas to automate.

Use AI for:

plush fabric
worn carpet
plastic toy texture
cracked porcelain doll material
old wood shelf material
rubber toy material
cardboard toybox texture
dusty under-bed material
glowing battery texture
sticker decals
UI icons
shop icons
badge icons

Roblox has a Texture Generator for creating custom textures for meshes from text prompts, and Roblox has also discussed mesh/procedural generation tools for textured meshes and reusable procedural objects.

What I would not automate fully: final art direction. AI can give you 20 texture options, but you pick the style.

3D models and props

Automate simple props, not hero assets.

Good AI-generated / procedural-model targets:

blocks
crayons
toy cars
batteries
toy soldiers
pillows
books
shelves
dollhouse furniture
puzzle pieces
buttons
cardboard boxes
toybox decorations

Roblox’s procedural model docs describe generating procedural models using Assistant or the Studio MCP server, and Roblox’s agentic announcement specifically mentions mesh and procedural model generation.

Human-polish targets:

main toy character models
the giant kid
monster under the bed
hero thumbnail assets
important animations
main map composition

AI can make drafts, but the game’s identity depends on these looking good.

Movement and animation

You can automate simple motion, but not all character feel.

AI can help with:

TweenService movement scripts
giant hand grab sequence
vacuum movement path
shelf collapse sequence
toybox opening animation
lights flickering
camera shake
red-light freeze effect
robot scan pulse
Jack-in-the-Box pop launch
action figure dash
plushie flop pose
race car boost movement

For actual “good movement,” you should manually tune:

walk speed
acceleration
jump height
ability cooldowns
camera shake amount
hitboxes
animation timing
character scale
responsiveness on mobile

AI can write the first version of movement. Humans must tune the feel.

For two months, I would avoid complex custom character controllers. Use Roblox default movement where possible, then add ability-based movement on top.

UI

AI can automate a lot here.

Use AI for:

UI layout ideas
HUD wireframes
button naming
shop layout
quest UI
round results screen
warning messages
tooltip copy
icon prompts
color palette variations

For Toybox After Dark, the essential UI is:

Kid Sleep Meter
Objective panel
Toy ability button
Battery counter
Round timer
Freeze warning
Awake event warning
Reward screen
Shop screen

Human polish matters here. The UI should feel modern, but not overloaded.

Best UI style: dark bedroom blue/purple + warm toybox glow + red danger warnings.

Minigame creation

AI can help you create the structure for minigames, but you should keep the launch set small.

For the first two months, build only:

Don’t Wake the Kid
Battery Hunt
The Vacuum Is Coming
Clean-Up Time finale

AI can generate:

minigame state machines
objective logic
spawn-point setup
hazard scripts
reward logic
timer logic
debug commands

Humans should tune:

pacing
difficulty
map routes
hiding spots
whether the minigame is actually fun

Do not launch with 12 minigames. Launch with 3 polished ones.

QA and bug-finding

This is a huge AI use case.

Roblox’s newer Assistant playtesting agent beta is described as being able to test against the original plan, analyze code/data model, read logs, and use a player character as an automated QA tester.

Use AI/test agents for:

walking through the tutorial
checking if rounds start/end correctly
testing if Freeze detects movement
testing if players can escape punishment zones
testing if rewards are granted
testing if UI updates
checking logs for errors
simulating bad cases like players leaving mid-round

Still, you need human playtests. AI will not know if the game is genuinely fun.

What I would not automate too much

These should stay human-led:

1. Core game feel

The difference between “mid” and “addictive” will be timing:

How long Freeze lasts
How fast noise builds
How scary the kid wake-up feels
How fast players move
How much punishment hurts
Whether players want another round

AI can suggest numbers. You must test and tune them.

2. Final map layout

AI can place props, but you need to design readable paths:

obvious escape routes
hiding spots
high-risk/high-reward zones
line-of-sight blockers
safe zones
chase routes
vertical routes

A good map is not just pretty. It creates stories.

3. Network/security logic

Do not trust client-side code for rewards, currency, abilities, damage, or win states.

Human-review all:

RemoteEvents
RemoteFunctions
DataStore writes
shop purchases
reward granting
ability cooldowns
player stats
anti-exploit checks

AI often writes insecure Roblox code if you do not specifically ask for server-authoritative logic.

4. Final art taste

AI art can become messy or inconsistent. You need a style guide.

Pick one style:

Modern toy horror: cute shapes, glossy toy materials, soft bedroom lighting, creepy shadows, simple readable silhouettes.

Then force every generated asset to match that.

Agent setup I would use

For a one-person or two-person team, do not run 20 agents. Use 5–6 clear agents.

Agent 1: Game Architect

Job:

maintain the GDD
break features into tasks
keep scope under control
decide MVP vs later

Output:

weekly sprint plan
feature checklist
risk list
Agent 2: Roblox Systems Coder

Job:

generate Luau modules
write server/client structure
create services
build minigame framework

Output:

small pull requests
one module at a time
comments and test instructions
Agent 3: Studio Builder / World Agent

Job:

place props
generate map variants
create blockouts
use procedural models
organize Workspace hierarchy

Output:

bedroom blockout
prop placement
minigame zones
Agent 4: UI/UX Agent

Job:

design HUD
create UI copy
generate icons
create warning screens
improve clarity

Output:

ScreenGui structure
UI style guide
icon prompt list
Agent 5: QA/Test Agent

Job:

playtest checklist
test edge cases
inspect logs
make bug reports

Output:

bugs with reproduction steps
severity labels
suggested fixes
Agent 6: Art/Asset Prompt Agent

Job:

generate prompts for textures/models/icons
keep style consistent
create asset naming rules

Output:

texture prompts
model prompts
asset import checklist
The two-month plan
Week 1: Foundation

Goal: playable skeleton.

Build:

Rojo/Git setup
Roblox Studio place
giant bedroom blockout
round state machine
player spawn/lobby
basic Sleep Meter UI
basic battery pickup

AI helps with:

code scaffolding
folder structure
map prop list
GDD-to-task breakdown

Human focus:

scale of the bedroom
mood
deciding what feels fun
Week 2: Mutation system

Goal: players become toys.

Build:

toy form assignment
toy stats
ability framework
Plushie
Robot
Action Figure
Jack-in-the-Box

AI helps with:

ToyFormService
AbilityService
first ability scripts
tooltips and UI copy

Human focus:

movement feel
ability timing
making each toy feel different
Week 3: Sleep Meter and Freeze

Goal: the main hook works.

Build:

noise events
Sleep Meter thresholds
Freeze warning
movement detection
giant hand punishment
laundry basket escape

AI helps with:

movement detection logic
noise source table
giant hand sequence draft
testing cases

Human focus:

tension
warning timing
making Freeze feel fair

This is the most important week.

Week 4: First minigame

Goal: one genuinely fun minigame.

Build:

Don’t Wake the Kid
crossing objective
safe/hazard zones
red light/green light timing
reward logic
fail logic

AI helps with:

minigame framework
timer logic
UI messages
debug tools

Human focus:

fun
clarity
camera and sound moments

By the end of Week 4, you should have a vertical slice.

Week 5: Two more minigames

Goal: full basic round.

Build:

Battery Hunt
The Vacuum Is Coming
minigame voting/randomizer
battery rewards
round results screen

AI helps with:

darkness logic
battery spawn logic
vacuum pathing
reward screen UI

Human focus:

pacing
avoiding frustration
making each minigame feel distinct
Week 6: Progression and cosmetics

Goal: players have a reason to replay.

Build:

player data
battery currency
shop
basic skins
toy mastery level
daily quests

AI helps with:

shop UI
DataStore wrapper
quest templates
cosmetic names/descriptions

Human focus:

secure server-side rewards
simple economy
no pay-to-win
Week 7: Polish and QA

Goal: make it feel like a real game.

Build/fix:

animations
sounds
lighting
UI polish
mobile controls
bug fixes
loading screens
tutorial prompts
private test server

AI helps with:

bug triage
playtest scripts
error log analysis
polish checklist

Human focus:

playtesting with real people
cutting anything broken
improving the first 60 seconds
Week 8: Launch-ready alpha

Goal: stable public test.

Build:

onboarding
thumbnail/icon
game page copy
badges
analytics events
final balance pass
bug fixing
release checklist

AI helps with:

store copy
thumbnail prompt ideas
update notes
tutorial text
analytics checklist

Human focus:

final QA
server stability
first player experience
Realistic two-month MVP

For two months, this is the version I would target:

Must-have
One giant bedroom map
Four toy forms
Three minigames
One finale
Sleep Meter
Freeze system
Giant hand punishment
Batteries
Basic shop
Round rewards
Modern UI
Good lighting
Basic sound design
Mobile-friendly controls
Cut until later
Cursed Toy system
12 minigames
trading
pets
advanced story
multiple maps
rare/mythic toy forms
huge boss fight
complex procedural generation
ranked mode
clans

The Cursed Toy system is cool, but I would add it after the base game is fun. Social deduction adds complexity and bugs.

Best technical architecture

Use a clean service-based structure.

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

Keep configs separate so AI can safely edit values without touching logic.

Example:

return {
    Jump = 2,
    SprintPerSecond = 1,
    Crash = 10,
    LoudAbility = 15,
    SqueakyToy = 20,
    RobotLowBatteryBeep = 5,
    JackInTheBoxPop = 25,
}

This makes balancing easier.

What AI can model specifically
Environment props

Good to automate:

toy blocks
crayons
toy cars
books
pillows
shelves
toybox
puzzle pieces
buttons
stickers
plastic ramps
dollhouse furniture
Textures

Good to automate:

plush fabric
plastic scratches
carpet fibers
cardboard
old wood
porcelain cracks
battery glow
dusty shadows
UI assets

Good to automate:

battery icon
sleep meter icon
toy ability icons
shop icons
quest icons
warning panels
badge art
Motion sequences

Good to automate with scripts:

toybox opening
lights flicker
red freeze pulse
giant hand moving along a path
vacuum patrolling
shelf collapse
battery glow pulse
robot scan ring
Jack-in-the-Box pop
Character animations

Partially automate:

idle poses
toy pose freeze
plushie flop
robot power-down
action figure dash pose
doll stare pose

Human polish still needed for animation timing.

Biggest risks
Risk 1: Too much scope

This idea can become huge. Do not build all toy forms and all minigames.

Your goal is not “complete game.”
Your goal is one addictive loop.

Risk 2: AI-generated spaghetti code

Avoid giant scripts.

Rule:

One module, one job, one PR/change at a time.

Risk 3: Pretty but not fun

AI can make things look good, but you need constant testing.

Every week, ask:

Did people understand what to do?
Did they laugh or panic?
Did they want another round?
Did anyone get unfairly punished?
Was the Sleep Meter clear?
Risk 4: Bad performance

Roblox players are often on mobile/tablet.

Avoid:

too many physics objects
too many unanchored props
huge particle spam
complex mesh overload
too many real-time lights
expensive pathfinding for lots of NPCs

Use fake motion where possible: TweenService, anchored models, simple hitboxes.

My honest recommendation

Build Toybox After Dark: Alpha like this:

One polished bedroom. Four toy forms. Three minigames. One terrifying Sleep Meter system.

Make the Wake-Up System amazing before adding anything else.

The core viral moment should be:

Everyone is running.
The screen flashes FREEZE.
One player moves.
A giant hand grabs them.
The end screen says they caused 47% of the noise.

That one moment can carry the game.

Your AI agents should speed up production, but your two human jobs are:

Keep the game scoped.
Make the core loop feel good.

With AI, MCP, Rojo, Roblox Assistant, and a disciplined scope, a good playable alpha in two months is realistic. A polished, bug-free full game is not. A strong alpha that people can play, understand, and replay is the right target.

turn the above into a md file mate.

I’ll turn the AI automation/production plan into a clean Markdown file, separate from the first game blueprint, so you have both documents.

Thought for a few seconds

Done — I made the AI automation and two-month production plan as a Markdown file:

Download the AI automation plan 