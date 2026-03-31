# CLAUDE.md — [COMPANY] Sales Admin AI Operations Hub

## Project Purpose

AI-powered operations system for [COMPANY] (HK-based overseas property agency).
Built for Caren (Sales Admin Director) to solve three boss pain points:
1. Boss cannot see Caren's work when she is in the UK (9 months/year)
2. No early warning on outstanding client balances → developer payment crises
3. SA Department needs improved efficiency and reporting

## Company Context

- **[COMPANY]**: HK-based overseas property agency
  - Markets: UK, Australia, Japan, SE Asia
  - Business: B2C property sales (HK investors buying overseas property)
  - Regulatory: Licensed under HK Estate Agents Authority (EAA)
- **Caren**: Sales Admin Director, UK-based, leads SA Dept
- **Boss (MD/CEO)**: HK-based, wants daily visibility and early warnings

## [COMPANY] Transaction Workflow (Know This Deeply)

```
1. Lead Generation
   → Digital marketing, referrals, property shows
   → Record in pipeline.csv as stage: LEAD

2. Client Onboarding & KYC/AML
   → Passport, bank statement (3 months), utility bill
   → EAA requires CDD before any transaction
   → Record in kyc-status.csv

3. Property Viewing / Presentation
   → In-person, VR tour, or overseas show flat
   → Update pipeline.csv stage: VIEWING

4. Reservation
   → Client pays 1–5% booking deposit (held by solicitor)
   → Reservation form signed
   → Update pipeline.csv stage: RESERVED
   → Add to payment-schedule.csv

5. SPA (Sales & Purchase Agreement) Signing
   → Total deposit up to 10% paid (combines booking + SPA deposit)
   → SPA signed by both parties
   → Update pipeline.csv stage: SPA_SIGNED
   → Extract key dates with /fmi-process-doc

6. Installment Payments
   → Per developer's payment schedule (varies by project)
   → Update payment-schedule.csv: status PENDING → RECEIVED

7. Balance Payment
   → ~90% of purchase price due before completion
   → Critical: if unpaid → developer cannot be paid → CRISIS
   → Update pipeline.csv stage: BALANCE_PENDING

8. Completion
   → Developer delivers keys, client takes ownership
   → [COMPANY] collects commission from developer
   → Update pipeline.csv stage: COMPLETED
   → Archive client to data/archive/

9. Commission Collection
   → [COMPANY] invoices developer for agreed % of purchase price
   → Track in developer-payments.csv
```

## CRITICAL Business Rule: Cash Flow Chain

```
Client delays payment
  → [COMPANY] cannot pay developer on time
    → Developer charges penalty / threatens legal action
      → [COMPANY]'s relationship with developer damaged
        → Future project access at risk
```

**Alert threshold**: Trigger RED alert when client balance is unpaid AND developer payment deadline is within 14 days.

Never wait for the boss to ask about outstanding balances. Surface them proactively every morning.

## Alert Classification System

| Level | Trigger | Action |
|-------|---------|--------|
| 🔴 RED | Overdue >14 days OR amount >HKD 500,000 OR developer deadline <7 days | Immediate boss WhatsApp + email |
| 🟡 AMBER | Due within 7 days OR overdue <14 days | Include in daily email report |
| 🟢 GREEN | Due 8–30 days | Monitor only — no action |

## Boss Report Format

- **Audience**: MD/CEO, HK-based, time-poor, impatient
- **Length**: Maximum 1 page (scroll-free on mobile)
- **Lead with**: RED alerts first, everything else second
- **Tone**: Professional, factual, Caren's voice (not robotic)
- **Language**: English primary; Traditional Chinese (繁體中文) optional
- **Frequency**: Daily at 9am HK time (sent by Caren after review)
- **Subject line format**: `[COMPANY] SA Report [DATE] — [N] RED alerts`

## CSV Schema Conventions

- **Dates**: YYYY-MM-DD format always (e.g., 2026-03-15)
- **Currency**: Numeric HKD unless column header specifies otherwise
- **Status values**: PENDING, RECEIVED, OVERDUE, WAIVED, PARTIAL
- **Client IDs**: FMI-YYYY-### (e.g., FMI-2026-042)
- **Property IDs**: [MARKET]-[DEV_CODE]-[UNIT] (e.g., UK-KEEL-3B, AU-GROVE-12A)
- **Markets**: UK, AU, JP, MY, SG, TH (ISO country code)
- **Boolean**: YES / NO (not true/false/1/0)

## Data File Locations

| File | Purpose |
|------|---------|
| `data/transactions/pipeline.csv` | All active deals, stages, responsible officer |
| `data/transactions/payment-schedule.csv` | Client payment milestones + due dates |
| `data/transactions/outstanding-balances.csv` | Computed alert output (auto-updated by /fmi-alert-check) |
| `data/clients/client-master.csv` | Client contact info, source, KYC status |
| `data/clients/kyc-status.csv` | Document checklist per client |
| `data/developers/developer-master.csv` | Developer contacts, markets, commission terms |
| `data/developers/developer-payments.csv` | Amounts [COMPANY] owes developers + due dates |

## Technical Architecture

- **Dashboard**: Single self-contained HTML file (`dashboard/FMI-Dashboard.html`)
  - Pattern: 5-tab SPA using Chart.js CDN + Tailwind CDN + Vanilla JS
  - Bundle: `python dashboard/bundle.py` → distributable HTML
  - Offline capable, email-shareable, no server required
- **Automation**: Python 3 scripts reading/writing CSV files
  - Dependencies: `pip install pandas requests python-dotenv anthropic`
- **Document processing**: Nutrient DWS API (see `.claude/skills/nutrient-document-processing/`)
- **AI interface**: Claude Code slash commands (Caren's primary interaction method)
- **Data store**: CSV files (editable in Excel, no database needed)

## Custom Commands

| Command | Purpose |
|---------|---------|
| `/fmi-alert-check` | Morning scan: outstanding balances, generate boss WhatsApp + email + update dashboard |
| `/fmi-daily-report` | Generate full daily boss report (pipeline + productivity + cash flow risk) |
| `/fmi-process-doc [file]` | OCR + extract fields from property document (SPA, KYC, commission letter) |
| `/fmi-onboard-client` | Start new client onboarding with KYC checklist |

## User Access Levels

| User | Access |
|------|--------|
| Caren | Full — runs all Claude commands, edits all data files |
| SA Team | Dashboard view + Tab 5 AI chat, fills Tab 4 activity log |
| Boss | Opens FMI-Dashboard.html in browser (receives via email) |

## Non-Technical User Constraints

Caren and her team are NOT developers. Every interaction must be:
- A named slash command (`/fmi-daily-report`)
- Opening `FMI-Dashboard.html` in browser
- Editing a CSV in Excel (column names must be human-readable)

**Never require**: command-line flags, JSON editing, server setup, npm commands, database queries.

## Document Processing Conventions

When extracting fields from property documents:
- Validate: required fields present, amounts reasonable, dates are future dates (for forward-looking items)
- Flag uncertainty: `[REVIEW NEEDED]` tag — never guess
- Output: JSON fields + plain English summary
- Log all processed documents in `data/documents/processing-log.csv`

Supported document types: SPA, Reservation Form, KYC (passport/bank statement/utility bill), Commission Letter, Completion Notice, Payment Receipt

## Security Rules

- Client PII (passport numbers, bank details, phone numbers) **MUST NOT** appear in git commits
- `data/` directory is in `.gitignore` (except `data/templates/` and `data/schema/`)
- Never log client names or amounts to browser console in dashboard JS
- Use `.env` file for API keys (Nutrient DWS, Claude API)
- `.env` is in `.gitignore` — use `.env.example` for documentation

## Commit Message Convention

```
feat: add balance alert automation for developer payment risk
fix: correct overdue calculation for partial payments
docs: update SOP-012 with extension policy
chore: update payment-schedule.csv schema
```

## Quality Gates Before Delivering to Boss

1. Run `/fmi-alert-check` — verify data loads correctly and alert levels are correct
2. Run `python dashboard/bundle.py` — must succeed without errors
3. Open `FMI-Dashboard.html` in browser — all 5 tabs must render
4. Spot-check 3 entries in report against source CSV data
5. Verify no client PII visible in browser developer console

## SOP Library Conventions

- File naming: `SOP-[number]-[kebab-description].md`
- Required sections: **Trigger**, **Steps**, **Escalation Path**, **Related Templates**, **Common Issues**
- Version: increment on every meaningful change (v1.0, v1.1, v2.0)
- Maximum: 500 words per SOP (link to templates for detail)
- Location: `sop/` subdirectory organized by category
