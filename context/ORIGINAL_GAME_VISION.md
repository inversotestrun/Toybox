# ORIGINAL_GAME_VISION.md

> **Role for LLMs:** Creative context. This is the full-scope game concept for Toybox After Dark — the complete long-term vision including all toy forms, all minigames, Cursed Toy mode, seasonal content, and expansion ideas. The current MVP (defined in `../PROJECT_BLUEPRINT.md`) is a small subset of this vision.
>
> **When to read:** When making creative decisions, naming things, choosing themes, designing Later Expansion features, or understanding the intended player fantasy.
>
> **NOT the source of truth for:** Architecture, file structure, networking, scope decisions, or what to build in the current 8-week sprint. For those, use `../PROJECT_BLUEPRINT.md` and `../docs/`.

---

## Status

This document was the **original game design document** created before the project was restructured into a wave-survival MVP. It describes a much larger game (4 toy forms at launch, 12+ minigames, Cursed Toy social-deduction, seasonal events, multiple maps, etc.).

The PROJECT_BLUEPRINT.md resolved the scope conflict by:
- Keeping the **identity and theme** (Toybox After Dark, giant bedroom, tiny toys, Sleep Meter, Don't Wake the Kid)
- Restructuring gameplay around a **wave-survival skeleton** (not multi-minigame party game)
- Pushing all multi-minigame content, Cursed Toy mode, mastery, shop, and additional toy classes to **Later Expansion**

**Everything below remains valid as creative direction for the long-term product.** It is NOT what gets built in the 8-week prototype.

---

<!-- Original content preserved below, unmodified except for this header -->

# Toybox After Dark

## Tagline

**“At midnight, the toys wake up. This time, you’re one of them.”**

## One-Sentence Pitch

**Toybox After Dark** is a Roblox survival-minigame horror game where players shrink inside a giant bedroom, mutate into living toys at midnight, and must survive cursed toy games without waking the giant kid.

---

# 1. The Main Fantasy

Players begin as normal kids during the day.

At midnight, the bedroom becomes huge, the toybox opens, and every player transforms into a random living toy.

The bedroom becomes a dangerous world:

- The bed is a mountain.
- The carpet is a forest.
- Lego bricks are spikes.
- Drawers are buildings.
- The closet is a dark dungeon.
- The toybox is the main portal.
- The sleeping kid in bed is the biggest danger.

The whole game is built around one rule:

> **Do not wake the kid.**

---

# 2. Core Gameplay Loop

The loop should be simple, readable, and addictive:

**Join lobby → enter bedroom → collect batteries → mutate into a toy → survive toy minigames → avoid waking the kid → escape morning → upgrade toy forms → repeat**

A normal round should last around **8–10 minutes**.

---

# 3. Game Structure

## Phase 1: Daytime Prep

Players are still kids.

They have around **90 seconds** to explore the bedroom before midnight.

They collect:

- Batteries
- Toy parts
- Stickers
- Buttons
- Crayons
- Puzzle pieces
- Candy

Players can also vote for the night’s toybox theme.

Example themes:

- Plushie Night
- Robot Night
- Dollhouse Night
- Toy Soldier War
- Cursed Carnival Toys
- Under-Bed Nightmare

Then the clock hits midnight.

---

## Phase 2: Midnight Mutation

The lights flicker.

The clock strikes 12.

The toybox opens.

Each player mutates into a toy.

Big text appears:

> **MIDNIGHT MUTATION**

Each player gets a random toy form.

---

## Phase 3: Toybox Trials

Players survive **3 random minigames**.

Each minigame lasts around **90–120 seconds**.

The key mechanic is that **every action can make noise**, and too much noise wakes the kid.

---

## Phase 4: Final Event

After 3 minigames, the final event begins.

Possible finales:

- Escape to the toybox.
- Survive the kid waking up.
- Defeat the monster under the bed.
- Hide during toy inspection.
- Survive the bedroom tantrum.

Survivors earn better rewards.

---

## Phase 5: Morning Rewards

The sun comes up.

Players turn back into kids.

They earn:

- Batteries
- XP
- Toy mastery
- Cosmetics
- Mutation chances
- Badges

Then they upgrade and queue again.

---

# 4. The Main Mechanic: The Wake-Up System

This is the identity of the game.

At the top of the screen is a giant meter:

## Kid Sleep Meter

### Green: Deep Sleep

Safe. Players can move normally.

### Yellow: Stirring

Noise matters more. The kid rolls over.

### Orange: Almost Awake

Music becomes tense. The kid starts mumbling.

### Red: Freeze

Everyone must stop moving.

### Blackout: Awake Event

The kid wakes up and something horrible happens.

This should not be graphic. It should be scary, huge, and chaotic.

---

# 5. What Makes Noise?

Players create noise by:

- Running
- Jumping
- Falling
- Crashing into toys
- Using loud abilities
- Stepping on squeaky toys
- Knocking over blocks
- Opening drawers
- Fighting monsters
- Throwing batteries
- Getting jumpscared
- Using Jack-in-the-Box powers
- Driving too fast as a race car
- Robot beeping

Each action adds noise to the Sleep Meter.

Quiet players survive longer.

Loud players risk everyone.

---

# 6. Red Light / Green Light-Inspired Minigame

This should be one of the most important minigames.

## Minigame: Don’t Wake the Kid

Players need to cross the giant bedroom while the kid sleeps.

The screen says:

> **MOVE QUIETLY**

Players walk, crawl, dash, or sneak across the floor.

Then suddenly:

> **FREEZE**

The nightlight turns red.

The kid opens one eye.

Anyone who moves gets noticed.

If a player moves, the giant kid’s hand reaches from the bed and grabs them.

The grabbed player is thrown into one of these punishment zones:

- Laundry basket
- Broken toy bin
- Under the bed
- Closet
- Toybox jail
- Pillow fort prison

They are not instantly eliminated. Instead, they get a small escape challenge.

This keeps the game fun instead of frustrating.

---

# 7. Awake Events

When the Sleep Meter reaches max, text appears:

> **YOU WOKE THE KID.**

Then one random disaster begins.

---

## 1. Giant Hand

The kid reaches down and grabs moving toys.

Players must hide behind objects or freeze in toy poses.

---

## 2. Clean-Up Time

The kid starts throwing toys into the toybox.

Players must avoid being scooped up.

---

## 3. Bedroom Tantrum

The room shakes.

Shelves collapse.

Toys fall.

Blocks scatter.

For around **45 seconds**, the bedroom becomes a disaster map.

---

## 4. Toy Inspection

The kid picks up random toys and checks if they are real.

Players must pose correctly.

Examples:

- Robots power down.
- Plushies flop.
- Dolls freeze.
- Race cars park.
- Toy soldiers salute.
- Jack-in-the-Box hides inside the box.

Wrong pose means the player gets thrown into the Broken Toy Bin.

---

## 5. Light On

The bedroom light turns on.

All shadows vanish, but the kid can see almost everything.

Players must hide under furniture.

---

## 6. Under-Bed Release

The kid wakes up the monster under the bed.

Now players must survive both the kid and the monster.

---

# 8. Toy Forms

Each toy form should feel different.

---

## Plushie

Quiet survival class.

### Power: Soft Hide

The plushie drops limp and becomes almost invisible among other stuffed animals.

### Strengths

- Very quiet
- Best at hiding
- Safe during Freeze events

### Weaknesses

- Slow
- Weak against monsters

---

## Action Figure

Hero class.

### Power: Hero Dash

Dash forward and knock back small enemies.

### Strengths

- Fast
- Good at saving teammates
- Good in boss fights

### Weaknesses

- Loud footsteps
- Abilities make noise

---

## Toy Soldier

Defense class.

### Power: Barricade

Place a tiny block wall or trap.

### Strengths

- Builds defenses
- Protects teammates
- Good in Toy War

### Weaknesses

- Low health
- Slow climbing

---

## Robot

Utility class.

### Power: Scan Pulse

Reveal batteries, hidden doors, cursed toys, and safe paths.

### Strengths

- Opens locked toy doors
- Finds objectives
- Useful in darkness

### Weaknesses

- Battery drains over time
- Beeps loudly if low power

---

## Doll

Creepy control class.

### Power: Porcelain Stare

Freeze a monster for a few seconds by looking at it.

### Strengths

- Great against enemies
- Quiet movement
- Strong during horror events

### Weaknesses

- Fragile
- Cracks when damaged

---

## Jack-in-the-Box

Chaos class.

### Power: Pop Launch

Explode upward and scare nearby enemies.

### Strengths

- Huge jump
- Can escape danger
- Can stun enemies

### Weaknesses

- Extremely loud
- Can accidentally wake the kid

---

## Race Car

Speed class.

### Power: Nitro Boost

Zoom across the room.

### Strengths

- Fastest toy
- Great for collecting batteries
- Good for chase minigames

### Weaknesses

- Bad at climbing
- Crashing makes a lot of noise

---

## Block Creature

Builder class.

### Power: Build Shape

Create stairs, bridges, or shields.

### Strengths

- Helps the team reach high places
- Blocks danger
- Useful in escape minigames

### Weaknesses

- Falls apart when hit
- Needs toy blocks to rebuild

---

# 9. Rare Toy Mutations

These are unlockable or low-chance forms.

## Wind-Up Monkey

Claps cymbals to stun enemies, but makes loud noise.

## Cursed Teddy

Looks cute, but can scare monsters away.

## Toy Dragon

Can glide and breathe small toy fire.

## Puppet

Can attach strings to objects and pull them.

## Broken Marionette

Can crawl on walls, but has unstable movement.

## Golden Robot

Rare robot skin or form with better battery control.

## The Forgotten Toy

Mythic form.

Can become invisible when nobody is looking at it.

---

# 10. Cursed Toy System

Each round, one player has a small chance to become:

> **The Cursed Toy**

They look normal, but they have secret sabotage powers.

They can:

- Move batteries
- Make fake noise
- Open the closet
- Trigger squeaky toys
- Cause fake Freeze warnings
- Wake the kid faster
- Summon shadow toys
- Lock drawers
- Frame other players

At the end of the second minigame, players vote:

> **Who is the Cursed Toy?**

If they guess right, the cursed toy is weakened.

If they guess wrong, the cursed toy gets stronger for the finale.

This adds betrayal, drama, and replayability.

---

# 11. Main Minigames

## 1. Don’t Wake the Kid

Red Light / Green Light-style gameplay.

Move when safe.

Freeze when the kid stirs.

This is the best minigame for trailers.

---

## 2. The Vacuum Is Coming

A giant vacuum turns on.

Players must hide, hold onto carpet, or block the suction.

Toy-specific examples:

- Race cars can outrun it.
- Block creatures can build barriers.
- Plushies can wedge under furniture.

---

## 3. Shelf Collapse

Players are on a giant toy shelf.

The shelf breaks apart.

Players jump between books, boxes, and falling toys.

---

## 4. Cursed Tea Party

Dolls force everyone to play musical chairs.

Sit in the correct chair before the music stops.

Wrong chair means a temporary doll curse.

---

## 5. Battery Hunt

The room goes dark.

Players need batteries to power the nightlight.

Shadow toys chase them.

Robots are very useful here.

---

## 6. Toy Soldier War

Two toy armies fight across a pillow fort battlefield.

Players capture flags, defend bases, and avoid waking the kid with loud attacks.

---

## 7. Under-Bed Escape

Players fall under the bed.

They must escape a maze of dust, socks, lost toys, and glowing eyes.

---

## 8. The Claw

A giant toy claw drops from above and grabs players.

Players dodge it while collecting prize tokens.

---

## 9. Lego Lake

The floor is covered in Lego bricks.

Running hurts and creates noise.

Players must hop across safe objects.

---

## 10. Dollhouse Hideout

Players shrink even smaller and enter a dollhouse.

One doll is hunting them.

They must complete tiny tasks and escape.

---

## 11. Pillow Fort Siege

Players defend a pillow fort from shadow toys.

Too much fighting wakes the kid.

So players must balance defense and quietness.

---

## 12. Monster Under the Bed

Final boss event.

Players use batteries, flashlights, and toy weapons to push the monster back under the bed.

---

# 12. Map Design

## Launch Map: The Bedroom

Main areas:

### The Bed

Where the kid sleeps.

Dangerous, but important.

### Toybox

Main spawn, mutation area, and escape portal.

### Closet

Dark, scary, full of rare loot.

### Desk

High platform area with pencils, books, and lamps.

### Shelf

Parkour area with toys and collectibles.

### Carpet

Open battlefield and chase area.

### Under the Bed

Horror zone and boss area.

### Laundry Basket

Punishment and escape zone.

### Dollhouse

Mini-map inside the map.

---

# 13. Progression

Currency:

> **Batteries**

Players earn batteries by:

- Surviving rounds
- Collecting batteries during minigames
- Saving teammates
- Staying quiet
- Escaping punishment zones
- Completing objectives
- Winning as the Cursed Toy

Players use batteries to buy:

- Toy skins
- Ability upgrades
- Emotes
- Trails
- Bedroom pets
- Transformation effects
- Victory poses
- Toybox themes

---

# 14. Toy Mastery

Each toy form has its own XP.

## Example: Plushie Mastery

- Level 1: Basic hide
- Level 3: Quieter movement
- Level 5: Faster crawl
- Level 10: Rare plush skin
- Level 15: Panic flop ability
- Level 20: Legendary plushie mutation

This gives players a reason to keep playing their favorite forms.

---

# 15. Daily and Weekly Quests

## Daily Quests

- Survive 3 nights.
- Collect 25 batteries.
- Stay quiet for 2 minutes.
- Escape the laundry basket.
- Win as Robot.
- Save 2 teammates.
- Survive a Wake-Up Event.
- Catch the Cursed Toy.
- Complete Don’t Wake the Kid without moving during Freeze.

## Weekly Quests

- Defeat Monster Under the Bed 5 times.
- Master 3 toy forms.
- Win 10 Toybox Trials.
- Collect 500 batteries.

---

# 16. Cosmetics

Cosmetics should be the main monetization path.

## Toy Skins

- Galaxy Robot
- Pirate Plushie
- Golden Action Figure
- Porcelain Doll
- Cardboard Robot
- Dino Plushie
- Clown Jack-in-the-Box
- Army Toy Soldier
- Candy Race Car
- Lava Block Creature

## Transformation Effects

- Toybox smoke
- Battery lightning
- Plush stuffing burst
- Robot glitch
- Doll crack effect
- Confetti pop
- Shadow mutation

## Trails

- Battery sparks
- Glitter
- Crayon line
- Toy car skid marks
- Moonlight trail
- Stuffing trail

## Emotes

- Play dead
- Toy pose
- Robot dance
- Creepy doll wave
- Heroic pose
- Panic shake
- Wind-up spin

---

# 17. Monetization

Keep it fair.

## Good Gamepasses

### VIP Toybox

Extra cosmetics, VIP chat tag, VIP room, and daily bonus batteries.

### Extra Toy Loadout Slot

Players can save favorite cosmetics.

### Transformation Effects Pack

Purely visual effects.

### Private Server Controls

Let players choose minigames, toy forms, and wake-up intensity in private servers.

### Lucky Toybox

Slightly increased chance for rare cosmetic drops, not stronger powers.

### Emote Pack

Funny toy emotes.

## Important Rule

Avoid selling overpowered abilities.

Players should never feel like the game is pay-to-win.

---

# 18. Main Scary Moments

These should be scary, funny, and clip-worthy.

## Moment 1

Everyone is running, then the screen flashes:

> **FREEZE**

One player moves.

A huge hand grabs them.

Everyone screams.

---

## Moment 2

The kid wakes up and says:

> **“Who’s playing with my toys?”**

Then the bedroom light turns on.

---

## Moment 3

The loudness report exposes the player who woke the kid.

> **LOUDNESS REPORT**  
> **BloxKid42 caused 47% of the noise.**

Now everyone blames them.

---

## Moment 4

The Cursed Toy fakes a Freeze warning.

Half the server stops moving while the monster catches up.

---

## Moment 5

A plushie player hides perfectly among stuffed animals while the giant hand searches nearby.

---

# 19. User Interface

Keep the UI simple.

## Top Center

**Kid Sleep Meter**

## Left Side

**Current Objective**

## Right Side

**Toy Ability**

## Bottom

**Battery Count**

## During Freeze

Full-screen red warning:

> **FREEZE**

## During Wake-Up

Full-screen warning:

> **YOU WOKE THE KID**

## After Round

Show:

- Survivors
- Loudest player
- Quietest player
- Most batteries collected
- Cursed toy result
- Rewards

---

# 20. First Playable MVP

Do not build everything first.

Build this version:

## MVP Name

**Toybox After Dark: Alpha**

## One Map

The Bedroom

## Four Toy Forms

- Plushie
- Robot
- Action Figure
- Jack-in-the-Box

## Three Minigames

- Don’t Wake the Kid
- Battery Hunt
- The Vacuum Is Coming

## One Finale

Clean-Up Time

## One Currency

Batteries

## Basic Shop

- 10 skins
- 5 emotes
- 5 trails

## Core Systems

- Sleep Meter
- Toy mutation
- Toy abilities
- Rewards
- Round timer
- Minigame voting

That is enough to launch a test version.

---

# 21. Build Order for Vibe Coding

## Step 1: Make the Giant Bedroom

Use simple oversized props:

- Bed
- Toybox
- Shelf
- Desk
- Closet
- Carpet
- Blocks
- Toy cars
- Teddy bears
- Lamp

Do not over-detail first.

Make the scale feel cool.

---

## Step 2: Build the Round System

Basic flow:

**Lobby → Prep → Mutation → Minigame 1 → Minigame 2 → Minigame 3 → Finale → Rewards**

---

## Step 3: Build Toy Mutation

When midnight starts:

- Assign each player a toy form.
- Change their size.
- Change walk speed and jump power.
- Give one ability.
- Apply toy skin or model.

---

## Step 4: Build the Sleep Meter

Every noisy action adds points.

Example values:

- Jump: +2 noise
- Sprint: +1 noise per second
- Crash: +10 noise
- Loud ability: +15 noise
- Squeaky toy: +20 noise

When the meter reaches thresholds:

- Yellow warning
- Orange warning
- Red Freeze
- Awake Event

---

## Step 5: Build Freeze Mechanic

When Freeze starts:

- Store each player’s position.
- Wait 3 seconds.
- Check if they moved.
- Punish moving players.

Punishment example:

- Giant hand animation
- Teleport to laundry basket
- Small escape task

---

## Step 6: Build the First Minigame

Start with:

> **Don’t Wake the Kid**

It is the identity of the game.

Once that works, add Battery Hunt and The Vacuum Is Coming.

---

## Step 7: Add Rewards

Give batteries for:

- Surviving
- Collecting batteries
- Staying quiet
- Completing objectives
- Saving players

---

## Step 8: Add Shop

Start with cosmetics only.

---

## Step 9: Add Cursed Toy

Once the basic game is fun, add betrayal.

Do not add this too early because it may complicate testing.

---

# 22. Example Round

Players enter the bedroom.

They have 90 seconds to collect batteries.

The clock hits midnight.

Everyone mutates:

- Rey becomes Robot.
- Luna becomes Plushie.
- Max becomes Jack-in-the-Box.
- Kai becomes Action Figure.

Minigame 1 starts:

> **DON’T WAKE THE KID**

Players cross the room.

Max uses Pop Launch and makes too much noise.

The Sleep Meter turns orange.

The screen flashes:

> **FREEZE**

Kai moves.

The giant hand grabs Kai and throws him into the laundry basket.

Minigame 2 starts:

> **BATTERY HUNT**

The room goes dark.

Robot scans for batteries.

Plushie hides from shadow toys.

Minigame 3 starts:

> **THE VACUUM IS COMING**

Everyone runs.

Block props fly across the room.

The Sleep Meter hits max.

Final event begins:

> **YOU WOKE THE KID**

The kid starts cleaning up.

Players hide, escape, and rush back to the toybox before morning.

Survivors earn batteries.

The game shows:

- Loudest Player: Max
- Quietest Player: Luna
- Most Helpful: Rey
- Survivors: 5/10

Then everyone wants to play again.

---

# 23. Best Launch Title and Branding

## Final Title

**Toybox After Dark**

## Best Thumbnail Text

> **DON’T WAKE THE KID**

## Best Icon

A glowing toybox, a giant sleeping kid in the background, and a tiny Roblox toy player looking terrified.

## Best Trailer Opening

A normal bedroom.

Clock ticks.

11:59 PM.

A toybox starts shaking.

12:00 AM.

Players transform into toys.

Text appears:

> **SURVIVE UNTIL MORNING**

Then:

> **BUT DON’T WAKE THE KID**

---

# 24. Why This Idea Works

It has:

- A clear hook
- A strong monster
- Simple rules
- Replayable toy forms
- Social chaos
- Minigames
- Progression
- Cosmetics
- Scary but funny moments
- Huge update potential
- Easy TikTok and YouTube clips

The strongest part is this:

> **The players are not just surviving monsters. They are tiny toys trying not to wake the giant kid who owns the room.**

That is the unique identity.

---

# 25. Final Game Concept

## Toybox After Dark

A round-based Roblox survival horror minigame where players become living toys at midnight inside a giant bedroom.

Each toy form has unique powers, but every movement creates noise.

If the players get too loud, the sleeping kid wakes up and unleashes terrifying bedroom disasters.

Players must survive cursed toy minigames, collect batteries, upgrade toy forms, expose the cursed toy, and escape before morning.

## Core Slogan

> **Become the toy. Survive the night. Don’t wake the kid.**

---

# 26. Extra Expansion Ideas

## Seasonal Updates

### Halloween

- Haunted doll skins
- Pumpkin toybox
- Monster under the bed boss variant
- Candy battery currency

### Christmas

- Nutcracker toy soldiers
- Snow globe minigame
- Elf toy mutation
- Gift wrap trap event

### Summer

- Water gun toy battles
- Pool floaty plushie
- Sandcastle block creature
- Vacation bedroom map

---

## New Maps

### The Playroom

More colorful, chaotic, and toy-heavy.

### The Attic

Dusty, darker, full of forgotten toys.

### The Daycare

Bigger social space, more kid-themed minigames.

### The Toy Store

Store shelves, checkout counters, shopping carts, and display cases.

### The Basement

Darker horror map with older broken toys.

### The Birthday Party Room

Party minigames, balloons, cake, and cursed presents.

### The Lost-and-Found Bin

Players become abandoned items and toys trying to escape.

---

## Future Toy Forms

### Kite

Can glide across the room.

### Yo-Yo

Can swing from furniture.

### Rubber Duck

Can bounce and float.

### Toy Train

Can carry teammates.

### Puzzle Piece

Can fit into secret doors.

### Stuffed Snake

Can crawl silently through small spaces.

### Bouncy Ball

Can bounce high but is hard to control.

---

# 27. Development Priority

## Must-Have for Alpha

- Giant bedroom map
- Round system
- Midnight mutation
- Sleep Meter
- Freeze mechanic
- Four toy forms
- Three minigames
- One finale
- Batteries
- Basic shop

## Should-Have for Beta

- Cursed Toy system
- Toy mastery
- More minigames
- More cosmetics
- Daily quests
- Better animations
- Better UI
- Basic tutorial

## Nice-to-Have Later

- Seasonal maps
- Trading cosmetics
- Clan or group rooms
- Advanced boss fights
- Multiple bedroom layouts
- Player-created toy rooms
- Story mode

---

# 28. Simple MVP Checklist

Use this as the first build checklist:

- [ ] Create lobby.
- [ ] Create giant bedroom map.
- [ ] Add oversized bed, toybox, shelf, closet, desk, carpet.
- [ ] Add round timer.
- [ ] Add Daytime Prep phase.
- [ ] Add Midnight Mutation phase.
- [ ] Add Plushie toy form.
- [ ] Add Robot toy form.
- [ ] Add Action Figure toy form.
- [ ] Add Jack-in-the-Box toy form.
- [ ] Add Sleep Meter UI.
- [ ] Add basic noise events.
- [ ] Add Freeze warning.
- [ ] Detect movement during Freeze.
- [ ] Add giant hand punishment.
- [ ] Add laundry basket escape area.
- [ ] Build Don’t Wake the Kid minigame.
- [ ] Build Battery Hunt minigame.
- [ ] Build The Vacuum Is Coming minigame.
- [ ] Add Clean-Up Time finale.
- [ ] Add batteries as currency.
- [ ] Add reward screen.
- [ ] Add basic cosmetic shop.
- [ ] Add 10 simple skins.
- [ ] Test with friends.
- [ ] Improve the most fun part first.

---

# 29. Final Summary

**Toybox After Dark** is a unique Roblox survival horror minigame built around a giant bedroom, living toy mutations, and the central fear of waking the sleeping kid.

The game combines:

- Childhood nostalgia
- Toy transformations
- Red Light / Green Light tension
- Social chaos
- Minigames
- Progression
- Cosmetics
- Horror without gore
- Funny blame moments
- Strong viral potential

The most important design rule:

> **Every system should support the fantasy of being a tiny living toy trying to survive the night without waking the kid.**
