# context/ — LLM Context Files

> **These files are NOT the project source of truth.**
> The source of truth is [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md) and the `docs/` folder.

---

## Purpose

This folder contains **context documents for AI agents and LLMs** working on Toybox After Dark. They describe the original creative vision, AI-assisted workflow rules, guardrails for generated output, and the founding chat that produced the project.

**When an LLM is given a task on this project, it should read these files to understand:**

1. The creative origin and full-scope vision (even the parts not in the MVP)
2. How AI agents should behave when generating code, assets, or designs
3. What constraints exist for Roblox performance, security, and scope
4. The conversational history that led to the current blueprint

---

## File Roles

| File | Role for LLMs | When to read |
|------|---------------|--------------|
| `ORIGINAL_GAME_VISION.md` | **Creative context.** The full-scope game concept including all toy forms, all minigames, Cursed Toy mode, seasonal content, and expansion ideas. Use this to understand the *long-term* direction and theme when making design decisions. The MVP is a subset of this vision. | When making creative decisions, naming things, choosing themes, or designing Later Expansion features. |
| `AI_WORKFLOW_AND_PRODUCTION.md` | **Process guide.** How a small AI-assisted team should structure work, which agents to use, what AI should generate vs what humans own, and the two-month production rhythm. | When planning sprints, assigning AI tasks, or deciding what to automate vs hand-craft. |
| `AI_GUARDRAILS_AND_CONSTRAINTS.md` | **Hard rules.** Performance constraints, prompt templates, negative prompts, acceptance checklists, scope control rules, and Roblox-specific guardrails that ALL generated output must respect. | **Every time** before generating code, assets, UI, or making architectural decisions. This is the safety net. |
| `FOUNDING_CONVERSATION.md` | **Historical context.** The original chat transcript that produced the game concept and AI plan. Useful for understanding intent behind decisions. Not normative — if it conflicts with `PROJECT_BLUEPRINT.md`, the blueprint wins. | When you need to understand *why* a decision was made, or when the user references "the original chat." |

---

## Relationship to PROJECT_BLUEPRINT.md

```
PROJECT_BLUEPRINT.md (master source of truth)
├── docs/           (split practical docs — what to build NOW)
└── context/        (background context — creative vision + AI rules)
```

If there is a conflict between `context/` files and `PROJECT_BLUEPRINT.md`:
- **The blueprint wins** for scope, architecture, and technical decisions.
- **The context files win** for creative direction on Later Expansion features (because the blueprint intentionally defers those).
- **The guardrails file always applies** regardless of what's being built.

---

## How to Use These Files

### For a coding agent:
1. Read `AI_GUARDRAILS_AND_CONSTRAINTS.md` (mandatory)
2. Read the relevant `docs/` file for your task
3. Optionally read `ORIGINAL_GAME_VISION.md` if you need creative context

### For a design/creative agent:
1. Read `ORIGINAL_GAME_VISION.md` for the full vision
2. Read `AI_GUARDRAILS_AND_CONSTRAINTS.md` for constraints
3. Check `docs/MVP_SCOPE.md` to know what's in scope NOW vs later

### For a production/planning agent:
1. Read `AI_WORKFLOW_AND_PRODUCTION.md`
2. Read `docs/ROADMAP.md` for the current schedule
3. Read `AI_GUARDRAILS_AND_CONSTRAINTS.md` for acceptance criteria
