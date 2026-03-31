# SFC CPT Training Platform

## Project Overview
Hong Kong's modern CPT/CPD training platform for SFC and IA licensed professionals. Courses, exams, certificates, and compliance management.

## Tech Stack
- **Framework**: Next.js 15 (App Router) with TypeScript (strict)
- **Styling**: Tailwind CSS v4 + shadcn/ui (new-york style, neutral base, blue primary)
- **Database**: Supabase (PostgreSQL with RLS)
- **Auth**: Supabase Auth (email/password, Google OAuth)
- **Payments**: FPS, Alipay HK, WeChat Pay, PayMe (manual confirmation)
- **Email**: Resend with React Email templates
- **PDF**: @react-pdf/renderer for certificates
- **Deploy**: Vercel

## Architecture
- **Server Components by default**, Client Components only for interactivity (`"use client"`)
- **Server Actions** in `src/actions/` for mutations
- **Route Groups**: `(marketing)`, `(auth)`, `(dashboard)`, `(compliance)`, `(org-admin)`, `(admin)`
- **Supabase clients**: browser in `lib/supabase/client.ts`, server in `lib/supabase/server.ts`, admin in `lib/supabase/admin.ts`

## Key Commands
```bash
npm run dev          # Start dev server
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run all unit + integration tests (vitest)
npm run test:e2e     # Run Playwright E2E tests
npx supabase start   # Local Supabase
npx supabase gen types typescript --local > src/types/database.ts  # Regenerate types
```

## Testing
- **Unit tests**: `tests/unit/` — Pure logic tests (vitest, no browser)
- **E2E tests**: `tests/e2e/` — Browser tests (Playwright, needs dev server)
- **Test route**: `/test/slide-player` — Renders SlidePlayer without auth for manual/E2E testing
- **Hydration check**: After any `useState` change in client components, verify SSR output matches client defaults

## Claude Skills (project-level)
| Skill | Usage | Purpose |
|-------|-------|---------|
| `/test-site` | `/test-site [mode]` | Run full test suite (unit/integration/e2e/coverage) |
| `/test-slide-player` | `/test-slide-player [unit\|e2e\|all]` | Test SlidePlayer specifically (28 unit + 14 E2E) |
| `/verify-slide-player` | `/verify-slide-player` | Full pipeline: build + types + unit + hydration + E2E |
| `/check-hydration` | `/check-hydration [path]` | Detect SSR vs client hydration mismatches |

## Hooks (auto-triggers)
- **After build**: Runs all vitest tests automatically
- **After editing slide-player**: Runs slide-player unit tests automatically
- **On session end**: Runs full test suite

## Project Structure
```
src/
├── app/              # Next.js App Router pages
├── components/ui/    # shadcn/ui components
├── components/       # Feature components (course/, exam/, certificate/, etc.)
├── lib/supabase/     # Supabase client factories
├── lib/utils/        # Business logic (cpt-calculator, constants)
├── actions/          # Server Actions
├── hooks/            # Custom React hooks
└── types/            # TypeScript types (database.ts auto-generated)
```

## Conventions
- Use `@/` path alias for imports (maps to `src/`)
- Immutable patterns — never mutate, always return new objects
- Validate at system boundaries (user input, API responses)
- Error handling at every level with user-friendly messages
- Small files (200-400 lines typical, 800 max)
- Small functions (<50 lines)
- No hardcoded values — use constants from `lib/utils/constants.ts`

## Critical: Hydration Safety
**NEVER** read `localStorage`, `window`, or browser APIs inside `useState` initializers. This causes SSR/client mismatch.

```tsx
// BAD — reads localStorage during SSR
const [lang, setLang] = useState(() => readFromStorage());

// GOOD — server-safe default, restore in useEffect
const [lang, setLang] = useState<Lang>("en");
const [mounted, setMounted] = useState(false);
useEffect(() => {
  const saved = readFromStorage();
  if (saved !== "en") setLang(saved);
  setMounted(true);
}, []);
```

After any client component change: run `/check-hydration` or `/verify-slide-player`.

## Business Logic
- **SFC CPT**: Calendar year (Jan-Dec). LR: 10 hrs/yr, RO: 12 hrs/yr
- **IA CPD**: Assessment year (Aug-Jul). Agent: 15 hrs/yr, Travel: 3 hrs/yr
- **Group discounts**: 5-19 users (10%), 20-49 (15%), 50-99 (20%), 100+ (25%)
- **Currencies**: HKD, stored in cents
- **Certificate format**: CPT-YYYY-XXXXX

## 4 User Roles
1. `learner` — Take courses, pass exams, get certificates
2. `compliance_manager` — View team progress, download certs, assign courses
3. `org_admin` — Manage company account, users, billing
4. `platform_admin` — Manage courses, content, users, analytics
