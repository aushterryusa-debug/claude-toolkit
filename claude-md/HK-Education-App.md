# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

**HK Education App** — A bilingual (English/Chinese) guide for Hong Kong secondary school enrollment via the SSPA (Secondary School Places Allocation) system. Built for parents navigating the 2024/2026 cycle for S1 entry in the 2026/27 school year.

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript 5.9 (strict mode)
- **Styling**: Tailwind CSS 4.2 (utility classes only, no CSS modules)
- **Data**: Static TypeScript data layer + JSON school data files
- **Path alias**: `@/*` maps to `./src/*`

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── layout.tsx          # Root layout with nav + footer
│   ├── page.tsx            # Homepage
│   └── secondary/          # S1 enrollment section
│       ├── page.tsx            # Timeline overview
│       ├── discretionary-places/  # DP phase
│       ├── central-allocation/    # CA phase
│       └── knocking/              # 叩門 phase
├── components/             # Reusable React components
│   ├── DeadlineCard.tsx        # Deadline display with past/upcoming state
│   ├── DocumentChecklist.tsx   # Interactive document checklist
│   ├── PhaseOverview.tsx       # Phase summary card
│   └── TipsList.tsx            # Bilingual tips list
└── data/
    └── secondary-school.ts # SSPA data: deadlines, phases, documents, system info

skills/hk-secondary-enrollment/
└── assets/                 # 623 schools JSON + scraped admission data
    ├── secondary-schools.json       # Main school dataset
    ├── batch-enriched-merged.json   # Enriched school data with CHSC profiles
    └── school-data-schema.json      # JSON schema
```

## Commands

```bash
# Development
npm run dev          # Start dev server (localhost:3000)
npm run build        # Production build (verifies all pages compile)
npm run lint         # ESLint check

# Type checking
npx tsc --noEmit     # TypeScript check without build
```

## Key Conventions

1. **Bilingual content**: All user-facing text has English + Chinese variants (use `Zh` suffix: `title`/`titleZh`)
2. **Static data**: All school/deadline data is in TypeScript files — no API calls needed
3. **Server components by default**: Only add `"use client"` when using hooks/interactivity
4. **Tailwind only**: Style everything with utility classes. No CSS files beyond globals.css
5. **Import paths**: Always use `@/` alias (e.g., `import { deadlines } from "@/data/secondary-school"`)

## Data Sources

- **EDB Official**: education.gov.hk — SSPA deadlines, school nets, system rules
- **CHSC Profiles**: chsc.hk — school facilities, class structure, teacher qualifications
- **School Websites**: Direct scraping for admission criteria, 叩門 policies

## Domain Knowledge

- **SSPA**: Secondary School Places Allocation — HK government system for S1 placement
- **DP**: Discretionary Places — schools fill 30% of places directly (Jan–Mar)
- **CA**: Central Allocation — EDB computer assigns remaining 65% by banding (Apr–Jul)
- **叩門** (Knocking): Post-results appeal process, very tight window (1-3 days in July)
- **Banding**: Students grouped into 3 bands by scaled P5-P6 internal assessments
- **School Net**: Geographic allocation zone for CA Part B (30 choices within net)
- **DSS**: Direct Subsidy Scheme — semi-private schools, some participate in SSPA, some don't
