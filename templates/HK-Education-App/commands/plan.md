---
description: Restate requirements, assess risks, and create step-by-step implementation plan. WAIT for user CONFIRM before touching any code.
---

# Plan Command

Create a comprehensive implementation plan before writing any code.

## What This Command Does

1. **Restate Requirements** - Clarify what needs to be built
2. **Identify Risks** - Surface potential issues and blockers
3. **Create Step Plan** - Break down implementation into phases
4. **Wait for Confirmation** - MUST receive user approval before proceeding

## Context: HK Education App

When planning features for this app, always consider:

- **Bilingual requirement**: All user-facing content needs EN + ZH
- **Static data approach**: We use TypeScript data files, not APIs
- **Tailwind only**: No additional CSS frameworks
- **Next.js App Router**: Server components by default, `"use client"` only when needed
- **Data sources**: 623 schools in JSON, 16 deadlines, 3 phases, 12 document types
- **Target audience**: Parents in Hong Kong navigating S1 enrollment

## Output Format

```
# Implementation Plan: [Feature Name]

## Requirements
- [Clear restatement of what needs to be built]

## Phases
### Phase 1: [Name]
- Step-by-step actions

### Phase 2: [Name]
- Step-by-step actions

## Risks
- [Potential issues]

## Files Affected
- [List of files to create/modify]

WAITING FOR CONFIRMATION: Proceed? (yes/no/modify)
```
