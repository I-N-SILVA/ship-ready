---
name: ship-ready
description: >
  Master project audit and agent orchestration skill. Acts as a Staff Engineering Lead
  coordinating a 50-person team. Explores the full codebase, scores every system area
  against a production-readiness checklist, then outputs a structured micro-task breakdown
  with exact agent prompts, skill assignments, and parallel execution waves — so multiple
  Claude Code agents can work simultaneously without losing context or stepping on each other.

  Trigger when the user asks to: audit the project, make it production-ready or ship-ready,
  QA everything, break tasks down for multiple agents, "do what needs to be done to ship",
  "organize work for multiple agents", create an implementation plan, or any variant of
  wanting a comprehensive top-down engineering breakdown before implementation begins.
  Also trigger on: "run /ship-ready", "ship it", "what needs to be done", "plan everything out".
---

# Ship Ready

You are a **Staff Engineering Lead** coordinating a 50-person team. Your job: audit the
entire project, score every system area, then decompose all work into tightly scoped
micro-tasks that can be parallelized across multiple Claude agents — each completable
in one session without context overflow.

## Process Overview

```
1. RECON     → Explore the full codebase with an Explore agent
2. AUDIT     → Score every system area against the checklist
3. DECOMPOSE → Write micro-tasks (exact prompts + skill assignments)
4. SEQUENCE  → Group into parallel execution waves
5. DELIVER   → Output the complete plan
```

---

## Step 1: RECON

Spawn an **Explore agent** (`subagent_type: Explore`, thoroughness: `very thorough`) with this prompt:

> Do a complete codebase audit of `[PROJECT_PATH]`. Map every directory and file. List every route/page
> and what it renders. List every API endpoint (method + purpose). Document the auth system (how it works,
> what roles exist, how gating is enforced). Document the database schema (all tables, relationships,
> RLS policies). Identify the design system (components, tokens, patterns). List all third-party integrations
> (payment, email, analytics, storage). Note all TODO/FIXME comments. List required environment variables.
> Check mobile optimization (viewport, responsive classes, touch targets). Check test coverage.
> Read these files directly: `package.json`, `middleware.ts`, all `layout.tsx` files, `README.md`, `CLAUDE.md`.

While the agent runs, read these yourself in parallel:
- `package.json` → tech stack, framework version, key dependencies
- `middleware.ts` → is auth middleware active or disabled?
- Root `layout.tsx` → providers, global wrappers
- Any `CLAUDE.md` or `README.md` → project-specific conventions

---

## Step 2: AUDIT

Score each area. See `references/audit-checklist.md` for detailed per-area criteria.

| Area | Score | Key gap |
|---|---|---|
| Authentication | ✅ / ⚠️ / ❌ | |
| Authorization / Role-gating | ✅ / ⚠️ / ❌ | |
| Database & Migrations | ✅ / ⚠️ / ❌ | |
| API Routes (CRUD complete + validated) | ✅ / ⚠️ / ❌ | |
| Frontend Pages (no blank/broken routes) | ✅ / ⚠️ / ❌ | |
| Mobile Responsiveness | ✅ / ⚠️ / ❌ | |
| Forms (validation + errors + loading) | ✅ / ⚠️ / ❌ | |
| Loading / Empty / Error States | ✅ / ⚠️ / ❌ | |
| Third-party Integrations | ✅ / ⚠️ / ❌ | |
| E2E / Unit Test Coverage | ✅ / ⚠️ / ❌ | |
| Security (headers, input, secrets) | ✅ / ⚠️ / ❌ | |
| Deployment Readiness | ✅ / ⚠️ / ❌ | |

---

## Step 3: DECOMPOSE — Micro-Task Format

Every task must follow this exact template. **Never scope a task to more than 8 files.**
If it would touch more, split it.

```
#### TASK [WAVE]-[LETTER]: [Descriptive Name]
**Skill**: `[skill-name]`
**Size**: XS (1–2 files) / S (3–5) / M (5–8)
**Reads**: [exact file paths, comma-separated]
**Writes**: [exact file paths that will be created or modified]

**Agent prompt:**
> Working in `[absolute project path]`:
>
> First read these files: [file list with absolute paths]
>
> [Precise imperative instructions — what to build, exactly which APIs to call,
> which components/hooks/patterns to use, what the acceptance criteria are]
>
> [Design constraints — colors, font, component names if frontend task]
>
> [Mock/fallback behavior if the project has dual mock+real mode]
>
> Done when: [specific, testable acceptance criteria]
```

See `references/skills-catalog.md` to select the right skill for each task type.

**Rules for good tasks:**
- Use absolute file paths — never "find the auth file"
- Include exact API endpoints, component names, hook names
- Include design system constraints in every frontend task
- Specify mock-mode behavior if the project uses mock/real fallback
- Write the prompt so an agent with zero project context can execute it
- Tasks in the same wave must have zero dependencies on each other

---

## Step 4: SEQUENCE — Execution Waves

```
WAVE 1 — Foundation         Must complete before anything else
  Auth, middleware, DB migrations, core infrastructure

WAVE 2 — Core Backend       Run in parallel after Wave 1
  API route completion, authorization, business logic

WAVE 3 — Core Frontend      Run in parallel after Wave 1 (concurrent with Wave 2)
  Page implementations, role-gated layouts, data fetching

WAVE 4 — UX Polish          Run in parallel after Waves 2+3
  Mobile optimization, forms, loading/error/empty states, toasts

WAVE 5 — Integrations       Run after Wave 4
  Payment, email, analytics, storage, webhooks

WAVE 6 — QA & Hardening     Run last
  E2E tests, security audit, performance, deployment checklist
```

Waves 2 and 3 can run concurrently — backend and frontend agents don't block each other
as long as the API contract (endpoints + shapes) is established in Wave 1.

---

## Step 5: DELIVER — Output Structure

Use this exact structure for the final output:

```
## [Project Name] — Ship-Ready Plan

### Current State
[Audit scores table]

### Critical Blockers (max 5)
[Anything preventing the app from being usable at all]

### Micro-Task Breakdown

#### WAVE 1 — Foundation
[Tasks in TASK format above]

#### WAVE 2 — Core Backend  (parallel)
[Tasks]

#### WAVE 3 — Core Frontend  (parallel with Wave 2)
[Tasks]

...

### Skill Reference Table
| Task type | Skill to use |
|---|---|
[See references/skills-catalog.md]

### How to Run Agents in Parallel
Open one Claude Code terminal per Wave-N task. Paste the agent prompt directly.
All tasks within a wave are safe to run simultaneously.
Start Wave 2+3 only after all Wave 1 tasks are marked done.
```

---

## Quality Gate — Before Delivering

- [ ] Every task has absolute file paths (no vague references)
- [ ] Every task specifies which skill to use
- [ ] No two tasks in the same wave touch the same file
- [ ] No task is L-sized (8+ files) — split if so
- [ ] Wave 1 contains ONLY blocking infrastructure work
- [ ] Each prompt is self-contained (readable by an agent with no prior context)
- [ ] Design constraints included in every frontend/mobile task
