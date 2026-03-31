---
paths:
  - "**/*.ts"
  - "**/*.tsx"
---
# Coding Style — HK Education App

## Immutability
Create new objects, never mutate. Use spread operator for updates.

## File Organization
- 200-400 lines typical, 800 max
- Organize by feature/domain
- Components in `src/components/`, pages in `src/app/`, data in `src/data/`

## TypeScript
- Strict mode — no `any` types
- Use interfaces for data shapes, types for unions
- Validate at boundaries (user input from search/filters)

## Tailwind
- Utility classes only — no CSS modules
- Use `className` string concatenation for conditional styles
- Keep class strings readable — break long ones across lines

## Bilingual Content
- Every user-facing string MUST have EN + ZH variants
- Use Traditional Chinese (繁體中文) for HK audience
- Suffix pattern: `title` / `titleZh`, `description` / `descriptionZh`

## Next.js
- Server components by default
- Only add `"use client"` when using hooks or browser APIs
- Use `@/` import alias for all internal imports
- No `console.log` in production code

## Error Handling
- Handle null/undefined gracefully (school data has many nullable fields)
- Use optional chaining and nullish coalescing
- Provide fallback UI for missing data
