# Code Review

Comprehensive quality review of uncommitted changes in HK Education App:

1. Get changed files: `git diff --name-only HEAD`

2. For each changed file, check for:

**Security Issues (CRITICAL):**
- Hardcoded credentials, API keys, tokens
- XSS vulnerabilities in rendered content
- Missing input sanitization

**Code Quality (HIGH):**
- Functions > 50 lines
- Files > 500 lines
- Missing TypeScript types (no `any`)
- console.log statements left in production code

**HK Education App Specific (HIGH):**
- Missing bilingual content (every user-facing string needs both EN and ZH)
- Broken links to EDB/CHSC sources
- Dates that don't match the 2024/2026 SSPA cycle
- Missing `"use client"` directive on components using hooks

**Accessibility (MEDIUM):**
- Missing alt text on images
- Missing aria-labels on interactive elements
- Color contrast issues (especially for past/upcoming deadline states)

**Best Practices (MEDIUM):**
- Tailwind class ordering consistency
- Proper use of Next.js App Router patterns (Server vs Client components)
- Import path using `@/` alias

3. Generate report with severity, file:line, description, and suggested fix.
