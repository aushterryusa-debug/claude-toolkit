# BMI Invoice Generator

## Context
- **Developer**: Terry Leung (builds the tool)
- **End User**: Fonnie Chong @ BMI Corporate Services (issues invoices to clients)
- **Terry does NOT handle money** — no payment processing, no billing, no merchant accounts
- Payment method (bank transfer, Alipay, etc.) is Fonnie's business decision

## Current State (v1.0 — 2026-02-27)
Single-page HTML app that parses CSA Report RTF files and generates DOCX invoices
matching the BMI Corporate Services template. All client-side, no backend.

### What Works
- RTF upload + parsing (company, items, pricing, discounts, exclusions)
- Multi-file upload with tab switching
- DOCX generation matching template (docx.js v9.0.2)
- Batch preview + individual file download
- 6 sample datasets for testing
- 96/96 evals passing (3 eval suites)

### Evals
| Eval | Checks | Status |
|------|--------|--------|
| docx-template-match | 44 (14 source sync + 9 regression + 21 capability) | READY |
| data-population | 27 (3 regression + 24 capability) | READY |
| csa-parser | 25 (4 regression + 21 capability) | READY |

### Key Architecture Decisions
- DOCX generation is CLIENT-SIDE (browser) via docx.js — no server cost
- Items table has VISIBLE borders (thick frame + thin dividers)
- Layout tables (header, subject, signature) have TRANSPARENT borders
- State is immutable (Object.freeze + updateState returns new copy)
- Multi-doc uses documents[] array with activeDocIdx pointer

## Roadmap (NOT YET BUILT — discuss before implementing)

### Phase 1: Firebase Deploy
- Static hosting on Firebase CDN
- Security headers (CSP, X-Frame-Options)
- Keep DOCX generation client-side

### Phase 2: Auth
- Firebase Auth for Fonnie's team only (admin-only, no public signup)
- Firestore security rules (deny-all default, admin claim required)
- PDPO compliance (no PII in logs, encryption at rest)
- XSS prevention on RTF content

### Phase 3: Admin Dashboard + Firestore
- Save invoices to Firestore (status: Draft/Sent/Paid/Overdue)
- DOCX blobs to Cloud Storage
- List/search/filter invoices
- Per-client summary (total billed, invoice count)
- Status tracking (Fonnie manually updates Paid/Sent)

### Phase 4: Nice-to-Have (if Fonnie requests)
- Email delivery via Cloud Functions + SendGrid
- Monthly summary export to Excel
- Invoice numbering (auto-sequential)
- Payment link in invoice remarks (Fonnie provides her own FPS/Alipay QR)

### Out of Scope (NOT Terry's responsibility)
- Payment processing (Alipay, WeChat Pay, Stripe, bank transfer)
- Merchant account setup
- Payment gateway integration
- Billing model decisions (per-invoice, month-end, retainer)
- Client-facing portal (unless Fonnie specifically requests)

## Security Requirements
- Firebase Auth required for all access
- Firestore rules: no wildcard allow, validate on write
- No PII in Cloud Functions logs
- No financial data stored (no card numbers, no bank accounts)
- Content-Security-Policy on Firebase Hosting
- RTF content sanitized before DOM insertion
- Status changes logged with timestamp + user ID
