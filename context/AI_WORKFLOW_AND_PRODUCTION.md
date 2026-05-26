# AI_WORKFLOW_AND_PRODUCTION.md

> **Role for LLMs:** Process guide. This describes how a 1–2 person AI-assisted team should structure work on Toybox After Dark — which agents to use, what AI should generate vs what humans own, tool stack, and daily workflow rhythms.
>
> **When to read:** When planning sprints, assigning AI tasks, deciding what to automate vs hand-craft, or onboarding a new agent to the project.
>
> **NOT the source of truth for:** What to build (use `../PROJECT_BLUEPRINT.md` and `../docs/ROADMAP.md`), or hard constraints (use `AI_GUARDRAILS_AND_CONSTRAINTS.md`).

---

## Status

This document was originally written alongside the game concept. It has been updated to align with the restructured MVP (wave-survival, not multi-minigame).

**Key changes from the original:**
- The MVP is now a **wave-survival loop** (Sleep Meter + Freeze + Giant Hand boss), not 4 toy forms + 3 party minigames
- The architecture is restructured per `../PROJECT_BLUEPRINT.md` §8–§13
- The 8-week plan is defined in `../docs/ROADMAP.md` and takes precedence over the weekly plan below
- Cursed Toy, mastery, quests, and shop are **Later Expansion** — do not build them in the current sprint

If something in this file conflicts with `PROJECT_BLUEPRINT.md`, the blueprint wins.

---

## 1. Core Philosophy

> **AI drafts, generates, tests, and accelerates. Humans decide, integrate, polish, and playtest.**

AI is a production multiplier. Humans are creative directors.

The best rule:
> AI builds first drafts. You own the final game.

---

## 2. What AI Should Generate

### Code scaffolding (strongest AI use case)

- Service skeletons matching `docs/FILE_STRUCTURE.md`
- Config files (`Shared/Config/*.lua`)
- Utility modules (Signal, Maid, RateLimit, Tagging, Logger)
- Remote setup (`Network.lua`)
- UI controller stubs
- Debug command handlers
- Test harnesses

### Textures and materials

- Plush fabric, worn carpet, plastic toy, cracked porcelain, cardboard, battery glow, dusty shadows
- Style: "stylized Roblox toy horror, readable from distance, slightly worn, not photorealistic"

### Simple 3D props (drafts only)

- Toy blocks, crayons, batteries, books, pillows, shelves, Lego bricks
- NOT hero assets (player model, Shadow Toy, Giant Hand, bed — those need human polish)

### UI

- Layout wireframes, button labels, color palette options, icon concepts, warning screen copy

### Documentation

- Task breakdowns, test cases, bug report templates, sprint summaries

### QA support

- Test checklists, edge case lists, log analysis, regression checking

---

## 3. What Humans Must Own

| Area | Why |
|------|-----|
| Core game feel / timing | The difference between "mid" and "addictive" |
| Final art direction | AI art drifts without a consistent hand |
| Map layout / level design | Paths, cover, readability = human spatial judgment |
| Network security | AI often writes insecure Roblox code |
| Scope decisions | AI will suggest features forever |
| Playtesting interpretation | AI can't tell if a game is *fun* |
| Economy balance | Tiny numbers make or break retention |
| Bug prioritization | Not all bugs matter equally |

---

## 4. Recommended Agent Setup (5–6 agents max)

| Agent | Job | Output |
|-------|-----|--------|
| **Game Architect** | Maintain blueprint, break features into tasks, keep scope controlled | Weekly sprint plan, risk list |
| **Systems Coder** | Generate Luau modules, one service at a time, matching `FILE_STRUCTURE.md` | Small PRs with test instructions |
| **Studio Builder** | Place props, blockouts, organize Workspace hierarchy | Map `.rbxm`, prop placement |
| **UI/UX Agent** | Design HUD, icons, warning screens, shop layout | ScreenGui structure, icon prompts |
| **QA/Test Agent** | Create test cases, inspect logs, make bug reports | Bugs with repro steps, severity |
| **Art/Asset Agent** | Generate prompts for textures/models/icons, enforce style | Prompt lists, import checklists |

Do NOT run 20 agents. Complexity of coordination kills small teams.

---

## 5. Tool Stack

### Core
- Roblox Studio
- Rojo (source of truth for code)
- Git / GitHub (version control + PRs)
- VS Code or Cursor (with Luau extension)

### Helpful
- StyLua (formatting)
- Selene (linting)
- Roblox Studio MCP (for Studio-aware AI interactions)
- Image generation tool (for texture/icon concepts)
- GitHub Projects or similar (task tracking)

### Source of truth hierarchy
1. `PROJECT_BLUEPRINT.md` → game design + architecture + scope
2. `docs/` → practical split documents
3. `context/` → creative vision + AI rules (background, not normative for scope)

---

## 6. Daily Workflow

### Morning
- Review yesterday's bugs
- Pick 1–3 tasks from `docs/ROADMAP.md`
- Confirm scope with Game Architect agent
- Assign coding tasks to Systems Coder agent

### Midday
- Integrate code
- Test in Studio (daily solo test from `docs/TESTING_PLAN.md`)
- Fix obvious errors
- Ask QA agent to generate edge cases

### Afternoon
- Playtest the feature
- Adjust feel manually (numbers in Config files)
- Commit working changes
- Update task board

### End of day
- Record what works / what's broken
- Cut anything too complicated
- Prepare next day's tasks

**Critical rule:**
> Never let AI continue building on broken systems. Fix the foundation first.

---

## 7. Weekly Rhythm

| Day | Focus |
|-----|-------|
| Monday | Sprint planning, task assignment |
| Tue–Thu | Build + integrate + test |
| Friday | Regression test (see `docs/TESTING_PLAN.md`), performance check, cut/polish |
| Weekend | (Optional) creative exploration, asset concepts, playtest with friends |

---

## 8. Studio Connection Workflows

### Workflow A: Rojo + Git (main source of truth)

All scripts as real files → Git version control → review changes → revert bad AI edits → run linters.

Use for: all gameplay code, configs, types, utilities.

### Workflow B: Roblox Studio MCP (Studio-aware edits)

Use for: inspecting hierarchy, placing objects, quick prototyping, running Studio commands.

**Recommendation:** Rojo is the authority. MCP is the helper.

---

## 9. What's Changed Since the Original Plan

| Original plan said | Current reality |
|-------------------|-----------------|
| 4 toy forms at launch | 1 (Action Figure); Plushie is a Should-Have |
| 3 party minigames + finale | Wave-survival loop (5 waves + boss) |
| Cursed Toy system in alpha | Later Expansion |
| Shop + mastery + quests in 8 weeks | Later Expansion |
| ToyFormService, MinigameService | Replaced by CombatService, WaveService, NoiseService |

The 8-week plan in `docs/ROADMAP.md` is the binding schedule. This file provides workflow *process* context — not *what* to build.

---

## 10. Cross-references

- What to build → `../PROJECT_BLUEPRINT.md` + `../docs/ROADMAP.md`
- Hard constraints → `AI_GUARDRAILS_AND_CONSTRAINTS.md`
- Creative vision (long-term) → `ORIGINAL_GAME_VISION.md`
- File structure → `../docs/FILE_STRUCTURE.md`
- Testing → `../docs/TESTING_PLAN.md`
