# [COMPANY] Business Rules

## These rules apply to ALL work in this project

### Cash Flow Priority

Outstanding client balances are the #1 priority every morning.
Always check `/fmi-alert-check` before doing anything else.
If RED alerts exist, notify boss via WhatsApp BEFORE sending the daily email report.

### EAA Compliance Non-Negotiables

- NEVER advance a client to RESERVED stage without completed KYC
- NEVER process a reservation fee without a signed reservation form
- ALWAYS record the basis for commission calculation in writing
- ALWAYS retain client documents for minimum 5 years (digital in data/ folder)

### Data Integrity Rules

- NEVER edit pipeline.csv without also updating last_updated date
- NEVER delete rows — use status CANCELLED or WITHDRAWN instead
- ALWAYS use client_id when referencing a client (never rely on name alone — duplicate names exist)
- Payment amounts in CSV = HKD, numeric only, no commas, no HKD symbol

### Communication Protocols

Boss communication:
- Morning WhatsApp = ultra-brief (RED alerts only, max 5 lines)
- Morning email = full structured report (pipeline + risk + team)
- Escalation = WhatsApp first, email follows within 1 hour

Client communication:
- Payment reminders: minimum 14 days before due date
- First overdue: polite reminder same day
- 7 days overdue: formal notice, CC Caren
- 14 days overdue: escalate to Caren + boss

Developer communication:
- Confirm payment receipt within 24 hours
- If [COMPANY] payment will be late: notify developer BEFORE deadline, propose solution
- Never surprise a developer with a missed payment

### Report Format Standards

All boss reports:
- Date header: YYYY-MM-DD format
- Currency: HKD with comma formatting (3,200,000 not 3200000)
- Lead with RED alerts in first visible section
- Pipeline totals must cross-check against pipeline.csv (spot-check 3 entries before sending)
- Caren reviews every report before sending — never auto-send

### Security Protocols

- Client passport numbers: store in CSV but NEVER display in reports or on screen
- Bank account numbers: store last 4 digits only
- WhatsApp messages to boss: use client initials only (e.g., "W.T.M.") not full names
- Data backup: export CSVs to OneDrive weekly

### Terminology Glossary

Use consistent terminology across all documents:

| Term | Meaning |
|------|---------|
| SPA | Sales & Purchase Agreement — the main sale contract |
| CDD | Customer Due Diligence — KYC process under EAA |
| Completion | Property handover date — when buyer gets keys |
| Balance | The remaining ~90% of purchase price due at completion |
| Commission | [COMPANY]'s fee, paid by developer after completion |
| Reservation fee | Initial 1-5% deposit, holds the unit for buyer |
| MTD | Month-to-date |
| Pipeline value | Total HKD value of all active deals |
| At-risk amount | Total of all RED + AMBER outstanding balances |
