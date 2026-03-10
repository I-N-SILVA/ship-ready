# Skills Catalog — Task Assignment Reference

Use this table when assigning a skill to each micro-task.

## Core Task → Skill Mapping

| Task Type | Skill | Notes |
|---|---|---|
| Backend logic, API routes, business logic | `compound-engineering:workflows:work` | Primary workhorse for implementation |
| Auth, middleware, session, role-gating | `compound-engineering:workflows:work` | Auth is backend-first |
| Database migrations, schema, RLS | `supabase-postgres-best-practices` | Postgres-specific optimization |
| Supabase client, queries, realtime | `supabase` | Supabase-specific patterns |
| UI components, page layouts, design systems | `frontend-design` | High visual quality output |
| Mobile optimization, responsive fixes | `frontend-design` | Tailwind responsive patterns |
| Landing pages, marketing pages | `frontend-design` | Visual-first approach |
| Forms, validation, UX flows | `compound-engineering:workflows:work` | react-hook-form + Zod patterns |
| Payment, subscriptions, billing | `stripe-integration` | Complete Stripe system |
| Stripe-specific patterns (webhooks, etc.) | `stripe-best-practices` | Implementation detail layer |
| PDF generation or manipulation | `pdf` | Any .pdf file work |
| Word document creation/editing | `docx` | Any .docx file work |
| E2E tests, Playwright | `compound-engineering:workflows:work` | Test implementation |
| Browser automation, UI testing | `webapp-testing` | Playwright-based UI tests |
| Code review after a wave completes | `compound-engineering:workflows:review` | Post-wave quality check |
| Security audit | `compound-engineering:workflows:review` | Security-focused review pass |
| Feature planning (ambiguous requirements) | `compound-engineering:workflows:brainstorm` | Use before decomposing unclear features |
| MCP server / tool integration | `mcp-builder` | External service integrations |
| Claude API / Anthropic SDK | `claude-api` | AI feature implementation |
| Image generation | `compound-engineering:gemini-imagegen` | Gemini-based image creation |
| Cloud storage / file upload | `compound-engineering:rclone` | S3, R2, Backblaze uploads |
| Git worktrees for isolation | `compound-engineering:git-worktree` | Parallel branch work |
| Agent-native architecture | `compound-engineering:agent-native-architecture` | Building agent-first features |

---

## Decision Tree — Which Skill?

```
Is this task primarily about UI/visual appearance?
  YES → frontend-design
  NO  ↓

Is this task about Stripe payments?
  YES → stripe-integration (or stripe-best-practices for patterns)
  NO  ↓

Is this task about database schema or Postgres queries?
  YES → supabase-postgres-best-practices
  NO  ↓

Is this task about Supabase client, auth, or realtime?
  YES → supabase
  NO  ↓

Is this a code review pass?
  YES → compound-engineering:workflows:review
  NO  ↓

Is the requirement ambiguous / needs exploration?
  YES → compound-engineering:workflows:brainstorm first, then work
  NO  ↓

Default → compound-engineering:workflows:work
```

---

## Skill Descriptions (Quick Reference)

### `compound-engineering:workflows:work`
Execute work plans efficiently. Use for: API routes, auth, business logic, forms,
data fetching hooks, backend service layers, E2E tests, migrations. The default
workhorse skill for any implementation task.

### `frontend-design`
Create distinctive, production-grade UI. Use for: any page that needs to look great,
mobile optimization, component design, landing pages, dashboards, responsive layouts.
Produces polished code that avoids generic AI aesthetics.

### `supabase`
Supabase-specific database and auth expertise. Use for: writing queries, setting up
realtime subscriptions, configuring auth providers, RLS policy writing.

### `supabase-postgres-best-practices`
Postgres optimization from Supabase. Use for: index design, query optimization,
schema decisions, migration safety, constraint design.

### `stripe-integration`
Complete Stripe integration — payments, subscriptions, billing portal, webhooks,
dunning, metered billing, Connect. Use for anything Stripe-related.

### `compound-engineering:workflows:review`
Exhaustive multi-agent code review. Use after each wave completes or before shipping.
Reviews for: correctness, security, performance, type safety, maintainability.

### `webapp-testing`
Browser testing with Playwright. Use for: writing E2E tests, verifying UI behavior,
debugging frontend issues, capturing screenshots.

### `compound-engineering:workflows:brainstorm`
Collaborative requirement exploration. Use when a task description is ambiguous or
has multiple valid implementation approaches — before decomposing into micro-tasks.

---

## Skill Stacking — When to Use Multiple Skills

Some tasks benefit from running two agents sequentially:

| Scenario | Agent 1 | Agent 2 |
|---|---|---|
| Build a complex feature | `compound-engineering:workflows:work` | `compound-engineering:workflows:review` |
| Build a payment page | `stripe-integration` | `frontend-design` |
| Optimize a slow query | `supabase-postgres-best-practices` | `compound-engineering:workflows:review` |
| Ambiguous requirement | `compound-engineering:workflows:brainstorm` | `compound-engineering:workflows:work` |

---

## Tech Stack Variants

### Next.js / React Projects
- Pages: `frontend-design`
- API routes: `compound-engineering:workflows:work`
- Auth (NextAuth / Supabase): `compound-engineering:workflows:work`
- DB: `supabase` or `supabase-postgres-best-practices`

### Rails Projects
- Controllers/models: `compound-engineering:dhh-rails-style`
- Frontend (Hotwire): `compound-engineering:dhh-rails-style`
- Gems: `compound-engineering:andrew-kane-gem-writer`

### Python Projects
- API: `compound-engineering:workflows:work`
- Code review: `compound-engineering:review:kieran-python-reviewer`

### TypeScript Projects
- Code review: `compound-engineering:review:kieran-typescript-reviewer`
