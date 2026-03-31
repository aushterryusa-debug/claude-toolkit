---
description: Build features using the full project toolbox — agents, skills, rules, and domain knowledge. Orchestrates planning, implementation, review, and verification in one workflow.
---

# /build-with-toolbox — Orchestrated Feature Building

Build a feature or fix using the project's full toolbox of agents, skills, components, and rules.

## Usage

```
/build-with-toolbox <task description>
```

## What This Command Does

Orchestrates the project's agents, skills, and rules into a structured build workflow:

1. **Plan** → 2. **Implement** → 3. **Review** → 4. **Verify** → 5. **Report**

## Toolbox Inventory

Before starting, confirm these are available:

| Tool | Location | Purpose |
|------|----------|---------|
| **Planner agent** | `.claude/agents/planner.md` | Break tasks into phases with HK education context |
| **Code Reviewer agent** | `.claude/agents/code-reviewer.md` | Review for quality, bilingual content, accessibility |
| **Build Error Resolver agent** | `.claude/agents/build-error-resolver.md` | Fix Next.js 16 build/type errors |
| **HK Enrollment skill** | `.claude/skills/hk-enrollment/SKILL.md` | SSPA domain knowledge |
| **Coding Style rules** | `.claude/rules/coding-style.md` | Immutability, Tailwind, bilingual conventions |
| **Security rules** | `.claude/rules/security.md` | External link verification, data safety |

### Reusable Components

| Component | Purpose |
|-----------|---------|
| `DeadlineCard` | Deadline display with past/upcoming state |
| `DocumentChecklist` | Interactive document checklist |
| `PhaseOverview` | Phase summary card |
| `TipsList` | Bilingual tips list |
| `SchoolCard` | School preview card |
| `SchoolFilters` | Search + filter with results grid |
| `SchoolCompare` | Side-by-side school comparison |
| `CurrentStatusBanner` | Countdown to next deadline |
| `BandingExplainer` | Visual banding guide |
| `DssTimeline` | DSS non-participating school timeline |

### Data Sources

| Data | Location |
|------|----------|
| SSPA deadlines, phases, documents | `src/data/secondary-school.ts` |
| 623 schools (typed) | `src/data/schools.ts` |
| Raw school JSON | `skills/hk-secondary-enrollment/assets/secondary-schools.json` |
| Enriched school data (CHSC) | `skills/hk-secondary-enrollment/assets/batch-enriched-merged.json` |

---

## Phase 1: Plan (use Planner agent)

$ARGUMENTS

1. **Read domain skill** — Load `.claude/skills/hk-enrollment/SKILL.md` for SSPA context
2. **Read rules** — Load coding-style and security rules
3. **Analyze task** — Break down the requested feature:
   - What pages/components are needed?
   - What data sources are required?
   - Is bilingual content needed? (almost always yes)
   - Which existing components can be reused?
   - What new data needs to be added to `secondary-school.ts` or `schools.ts`?
4. **Output plan** with phases, files affected, and risks
5. **Wait for user confirmation** before proceeding

## Phase 2: Implement

Execute the plan:

1. **Data first** — Add/modify data in `src/data/` files
2. **Components** — Create or modify components in `src/components/`
   - Reuse existing components where possible
   - Server components by default, `"use client"` only for interactivity
   - All text bilingual (EN + ZH)
   - Tailwind utility classes only
3. **Pages** — Create or modify pages in `src/app/`
   - Use Next.js 16 patterns (`params: Promise<{...}>`, `await params`)
   - Add `generateStaticParams` for dynamic routes
   - Add `metadata` export for SEO
4. **Navigation** — Update layout/nav if new pages added

### Implementation Guardrails

- Import paths: Always use `@/` alias
- School data changes: Run `npm run build:data` to regenerate `schools.ts`
- New data fields: Update the `School` interface in `build-school-data.js`
- After each file edit: Check for TypeScript errors
- Never pass functions from Server to Client components

## Phase 3: Review (use Code Reviewer agent)

Launch the Code Reviewer agent to check:

- [ ] Bilingual completeness — all user-facing text has EN + ZH
- [ ] Tailwind only — no inline styles or CSS modules
- [ ] Server/Client boundary — `"use client"` only where needed
- [ ] Data accuracy — deadlines, dates, school info match EDB sources
- [ ] Accessibility — semantic HTML, aria labels, keyboard navigation
- [ ] Link safety — external links have `target="_blank"` + `rel="noopener noreferrer"`
- [ ] No hardcoded dates — use data layer

Fix any issues found before proceeding.

## Phase 4: Verify (use Build Error Resolver if needed)

1. Run `npm run build` — must produce 0 errors
2. Run `npx tsc --noEmit` — must produce 0 type errors
3. Run `npm run lint` — check for warnings
4. If errors: launch Build Error Resolver agent to fix

Report page count and any warnings.

## Phase 5: Report

Output a structured report:

```
BUILD COMPLETE
==============
Task: [description]
Pages: [total static pages]

FILES CHANGED
-------------
[List of created/modified files with brief description]

COMPONENTS USED
---------------
[Existing components reused + new components created]

DATA CHANGES
------------
[Any data additions/modifications]

REVIEW STATUS
-------------
Bilingual: [PASS/FAIL]
Build:     [PASS/FAIL]
Types:     [PASS/FAIL]
Lint:      [PASS/FAIL]

READY TO COMMIT: [YES/NO]
```

If ready, ask user if they want to commit and push.

---

## Example

```
/build-with-toolbox Add a school net lookup page where parents can enter their primary school or district and see which secondary schools are in their net
```

This would:
1. Plan: New page at `/secondary/school-nets`, needs school net data, filter component
2. Implement: Data extraction from schools.ts, new SchoolNetLookup component, page
3. Review: Bilingual check, accessibility, data accuracy
4. Verify: Build, types, lint
5. Report: Summary of changes
