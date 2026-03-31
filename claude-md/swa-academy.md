# SWA Academy (信永亞洲學院)

## Architecture
- **Frontend**: Next.js 14 (static export) + next-intl (EN/zh-HK) + Tailwind CSS + react-hook-form
- **Backend**: Firebase (Firestore + Cloud Functions + Hosting)
- **Auth**: Firebase Auth (admin only)
- **Payment**: Manual (FPS, Bank Transfer, Cheque, Others) — no Stripe/credit card

## Key Directories
```
src/
  app/[locale]/         # Pages (register, admin, programmes, contact, etc.)
  components/           # Shared React components
  lib/                  # Firebase config, registration, admin, payments, pricing
messages/               # i18n JSON (en.json, zh-HK.json)
functions/src/          # Cloud Functions (email triggers, payment records)
```

## Build Commands
```bash
npm run build           # Frontend static export
cd functions && npm run build  # Cloud Functions
```

## Deploy Commands
```bash
firebase deploy --only firestore:rules,firestore:indexes
cd functions && npm install && npm run build && firebase deploy --only functions
npm run build && firebase deploy --only hosting
```

## Firestore Collections
- `degree-registrations` — Degree programme applications
- `short-course-registrations` — Short course registrations
- `governance-registrations` — Governance Fast-Track registrations
- `contact-enquiries` — Contact form submissions
- `news-posts` — News/blog posts (public read)
- `payments` — Payment tracking (CF-created, admin-managed)

## Cloud Functions
- `onDegreeRegistration` / `onShortCourseRegistration` / `onGovernanceRegistration` — Admin email notifications
- `onDegreeStudentEmail` / `onShortCourseStudentEmail` / `onGovernanceStudentEmail` — Student confirmation emails
- `onDegreePaymentRecord` / `onShortCoursePaymentRecord` / `onGovernancePaymentRecord` — Auto-create payment records

## Payment Flow
1. Student registers → Firestore doc created
2. Cloud Function auto-creates `payments` doc (status: "pending")
3. Cloud Function sends bilingual confirmation email to student
4. Student pays via chosen method, emails receipt to info@swaacademy.org
5. Admin marks payment as "paid" in dashboard

## Constraints
- Static export: No server-side rendering, no API routes
- i18n: All user-facing strings in messages/*.json, use `useTranslations()` hook
- Payment methods: FPS, Bank Transfer, Cheque, Others only
- Environment variables: `NEXT_PUBLIC_FPS_ID`, `NEXT_PUBLIC_BANK_ACCOUNT`, `NEXT_PUBLIC_BANK_BRANCH`

## Programmes (9 total)
| Slug | Category | Price | Status |
|------|----------|-------|--------|
| governance-fast-track | short-course | HK$12,800 | **active** (featured) |
| dba | degree | TBD | coming-soon |
| mba | degree | TBD | coming-soon |
| mfintech | degree | TBD | coming-soon |
| esg | degree | TBD | coming-soon |
| maccg | degree | TBD | coming-soon |
| mrmic | degree | TBD | coming-soon |
| cpa | short-course | TBD | coming-soon |
| cpd | short-course | TBD | coming-soon |

## Static Assets
- `public/docs/governance-fast-track-brochure.pdf` — Downloadable programme brochure (18 MB)
