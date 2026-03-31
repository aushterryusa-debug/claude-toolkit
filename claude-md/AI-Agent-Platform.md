# AI Agent Platform

Meta-platform that interviews businesses, designs AI company org structures (McKinsey frameworks), generates agent teams, and executes tasks through orchestrated agents.

## Honest Status (Last updated: 2026-03-19)

### V3 — `/build-company` Skill (PRIMARY — production-ready ~90%)

The main product is now a Claude Code skill, not the web platform. Runs entirely in terminal.

**What works:**
- `/build-company [business] in [region]` — full 5-phase pipeline
- Phase 1: 5-stage WebSearch research (industry, ops, pain points, competitors, synthesis)
- Phase 2: McKinsey 7-S org design (CEO archetype, org pattern, orchestration pattern, C-suite evaluation)
- Phase 3: Agent Factory (named agents with hierarchy, KPIs, domain expertise, model tiers)
- Phase 4A: CEO routing (2-4 dept heads selected per task)
- Phase 4B: REAL subagent execution via Agent tool — ALL agents run on Opus 4.6, spawned in parallel
- Phase 4C: CEO synthesis (cross-dept dependencies, conflicts, action items, recommendation)
- Phase 5: Persist to `companies/{id}/` (research, blueprint, team, task history)
- Phase 0: Load existing company (built, untested in fresh session)
- Prior task context injection (agents get summaries of previous tasks)
- Structured task JSON with response summaries, deliverables, dependencies

**4 companies built** in `companies/`:
- bubble-tea-hk (19 agents, 2 tasks executed with real subagents)
- dental-clinic-hk (14 agents, 0 tasks)
- auditor-hk (16 agents, 0 tasks)
- pe-asset-mgmt-hk (partial — research + blueprint + team only)

**What's untested:**
- Phase 4D: Direct agent chat ("talk to [name]")
- Phase 0: Loading in a fresh session
- Prior task context: task-003 referencing task-001/002

**Key files:**
- Skill: `~/.claude/skills/build-company/SKILL.md` (289 lines)
- Plans: `.claude/plan/v1-v2-v3-master-plan.md`, `.claude/plan/v3-phase4-real-subagents.md`

### V1/V2 — Web Platform (COMPLETE, not actively developed)

**What works:**
- Next.js web app in `frontend/` — all features built
- 26 API routes, 99 unit tests, 40 E2E tests, build green
- Onboarding, Expert Consultant, Agent Factory, Research Engine, Orchestrator, Tool Registry
- Dashboard (Org Chart, Agents, Blueprint, Task Panel), Auth, Billing, Settings, Dark mode

**External dependencies not connected (V1/V2 only):**
- No Supabase project (uses file-based fallback)
- No Stripe account (billing code ready)
- No Tavily API key (search falls back gracefully)

## Architecture

Self-contained Next.js app with server-side modules.

```
frontend/
├── src/app/api/
│   ├── onboarding/          <- Interview chat (Haiku)
│   ├── agents/[id]/
│   │   ├── generate/        <- Expert Consultant → Agent Factory (Sonnet)
│   │   ├── team/            <- Get team config
│   │   ├── blueprint/       <- Get OrgBlueprint
│   │   ├── run/             <- Execute single agent (V1/V2)
│   │   ├── orchestrate/     <- Multi-agent orchestration (V2)
│   │   ├── execute-team/    <- Multi-agent batch execution
│   │   ├── execution/stream <- SSE real-time execution updates
│   │   ├── memory/          <- Shared memory GET/POST
│   │   └── tasks/           <- Task history
│   ├── research/
│   │   ├── start/           <- 7-stage research pipeline
│   │   └── [id]/status|report|stream|refine
│   ├── billing/             <- checkout, usage, webhook
│   ├── settings/            <- Platform settings GET/PUT
│   ├── tools/               <- List registered tools
│   └── health/
├── src/app/
│   ├── page.tsx             <- Landing page
│   ├── onboarding/          <- Interview chat UI
│   ├── dashboard/[id]/      <- Org Chart + Agents + Blueprint + Task Panel
│   ├── research/            <- Research input + results
│   ├── settings/            <- Settings page
│   ├── (auth)/login|signup  <- Auth pages
│   └── history/             <- Session list
├── src/components/
│   ├── auth/                <- AuthForm (email + Google OAuth)
│   ├── chat/                <- ChatWindow, ChatInput, ChatMessage
│   ├── dashboard/           <- OrgChart, AgentCard, TaskPanel, BlueprintSummary, AgentTeamView
│   ├── execution/           <- ExecutionDashboard, AgentStatusList, RealtimeLogViewer,
│   │                           OrchestratorRoutingViz, ToolCallDetails, SharedMemoryViewer
│   ├── org-chart/           <- OrgChartView (CSS tree), OrgChartNode
│   ├── research/            <- ResearchInput, ResearchProgress, ResearchReport, ConfidenceBadge,
│   │                           ResearchTimeline, CustomerPersonaCards, RegionalContext,
│   │                           DigDeeperButton, SourcesList
│   ├── tool-registry/       <- ToolRegistryTable
│   └── ui/                  <- 14 shadcn/ui components + theme-toggle
├── src/lib/
│   ├── types.ts             <- All types (AgentSpec, OrgBlueprint, etc.)
│   ├── api-client.ts        <- Frontend API client
│   ├── supabase/            <- client.ts, server.ts, middleware.ts
│   ├── stripe/              <- server.ts, client.ts
│   └── server/
│       ├── anthropic.ts     <- Claude SDK client
│       ├── sessions.ts      <- Dual-mode persistence (Supabase + file fallback)
│       ├── prompts.ts       <- Agent Factory prompts
│       ├── expert-consultant.ts  <- McKinsey org design
│       ├── agent-runner.ts  <- V1 text + V2 tool loop execution
│       ├── orchestrator.ts  <- 4 orchestration patterns
│       ├── tool-registry.ts <- 5 built-in tools
│       ├── search-client.ts <- Tavily web search wrapper
│       ├── shared-memory.ts <- Inter-agent state (remember/recall)
│       ├── execution-manager.ts <- Multi-agent execution lifecycle
│       └── research/        <- 7-stage pipeline modules
│           ├── industry-discovery.ts
│           ├── operations-mapping.ts
│           ├── regional-context.ts
│           ├── pain-point-analysis.ts
│           ├── competitor-analysis.ts
│           ├── customer-personas.ts
│           ├── synthesis.ts
│           └── research-pipeline.ts

backend/                     <- ARCHIVED FastAPI prototype (not used)
supabase/migrations/         <- 001_initial_schema.sql (10 tables + RLS)
```

## Quick Start

```bash
cd frontend
npm install
cp .env.local.example .env.local   # Add ANTHROPIC_API_KEY (required), TAVILY_API_KEY (optional)
npm run dev
```

## Persistence

### V3 (active) — `companies/` in project root
```
companies/{company-id}/
├── research-report.json    — 5-stage research synthesis
├── org-blueprint.json      — McKinsey 7-S org design
├── agent-team.json         — all agents with specs
└── task-history/
    ├── task-001.json       — routing + summaries + synthesis
    └── task-002.json
```

### V1/V2 (archived) — `frontend/.data/` (deleted, was empty placeholders)

## API Routes (26)

| Method | Route | Purpose |
|--------|-------|---------|
| POST | /api/onboarding/start | Start interview |
| POST | /api/onboarding/[id]/message | Chat message |
| GET | /api/onboarding/[id] | Resume session |
| GET | /api/onboarding/sessions | Session history |
| POST | /api/agents/[id]/generate | Expert Consultant → Agent Factory |
| GET | /api/agents/[id]/team | Get team config |
| GET | /api/agents/[id]/blueprint | Get org blueprint |
| POST | /api/agents/[id]/run | Execute single agent (V1 text / V2 tools) |
| POST | /api/agents/[id]/orchestrate | CEO-routed multi-agent orchestration |
| POST | /api/agents/[id]/execute-team | Multi-agent batch execution |
| GET | /api/agents/[id]/execution/stream | SSE real-time execution updates |
| GET/POST | /api/agents/[id]/memory | Shared memory read/write |
| GET | /api/agents/[id]/tasks | Task history |
| POST | /api/research/start | 7-stage research pipeline |
| GET | /api/research/[id]/status | Research polling |
| GET | /api/research/[id]/report | Get research report |
| GET | /api/research/[id]/stream | SSE research progress |
| POST | /api/research/[id]/refine | Refine specific section |
| POST | /api/billing/checkout | Stripe checkout session |
| GET | /api/billing/usage | Usage stats |
| POST | /api/billing/webhook | Stripe webhook |
| GET/PUT | /api/settings | Platform settings |
| GET | /api/tools | List registered tools |
| GET | /api/health | Health check |

## Key Patterns

- **Model tiering**: Haiku (interviews, routine), Sonnet (agent factory, reasoning), Opus (CEO, strategy)
- **Expert Consultant**: McKinsey 7-S, CEO archetypes, org patterns, span of control
- **Orchestration**: CEO routes tasks → department heads → synthesis (supervisor pattern default)
- **Tool execution loop**: Agent calls tools → handler executes → result fed back → up to 10 turns
- **Research pipeline**: 7 stages (5 core + regional-context + customer-personas) with SSE streaming
- **Dual-mode persistence**: Supabase when env vars set, file-based JSON fallback (.data/)
- **Shared memory**: Remember/recall tools for inter-agent state during execution

## What's NOT Built (external only)

1. **Supabase project** — no cloud project created (code ready, schema written)
2. **Stripe account** — no account (code + webhook ready)
3. **Tavily API key** — not configured (search falls back gracefully)
4. **Bilingual search** — English only
5. **pgvector** — shared memory uses text search, not semantic/vector

## Commands

- **Dev**: `cd frontend && npm run dev`
- **Build**: `cd frontend && npx next build`
- **Unit Tests**: `cd frontend && npm test` (99 tests, Vitest)
- **E2E Tests**: `cd frontend && npm run test:e2e` (40 tests, Playwright)
- **Coverage**: `cd frontend && npm run test:coverage`
- **Deploy**: `cd frontend && firebase deploy --only hosting`
