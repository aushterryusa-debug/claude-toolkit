---
name: hk-enrollment
description: Domain knowledge for Hong Kong secondary school enrollment (SSPA system) — deadlines, phases, school types, banding, and parent guidance.
origin: HK-Education-App
---

# HK Secondary School Enrollment Knowledge

Domain expertise for the SSPA (Secondary School Places Allocation) system used in Hong Kong for S1 secondary school placement.

## When to Activate

- Adding or modifying enrollment deadline data
- Building school directory or comparison features
- Writing bilingual content about the SSPA process
- Answering questions about HK secondary school admission
- Working with school data (JSON assets)

## SSPA System Overview

### Three Phases

1. **Discretionary Places (DP) 自行分配學位** — Jan–Mar
   - Schools reserve up to 30% of S1 places
   - Parents apply directly to up to 2 schools (no district restriction)
   - Schools set own criteria (academic results, interview, extracurriculars)

2. **Central Allocation (CA) 統一派位** — Apr–Jul
   - EDB computer assigns remaining ~65% of places
   - Part A: 3 unrestricted choices (any district) — uses 10% of CA places
   - Part B: 30 choices within school net — uses 90% of CA places
   - Allocated by band (1-3) then random number within band

3. **叩門 (Knocking) 叩門** — Jul (1-3 days after results)
   - Post-results appeal to preferred schools
   - Very limited places (reduced since 2023)
   - Must still register at allocated school

### Key Concepts

- **Banding**: Students divided into 3 bands by scaled P5-P6 internal assessments (呈分試). Band 1 = top third. Parents never officially told.
- **School Net**: Geographic zone for CA Part B. ~18 nets across HK.
- **DSS Schools**: Direct Subsidy Scheme — charge fees, some participate in SSPA (use DP quota), some don't (independent timeline).
- **eSSPA**: Electronic platform for SSPA submissions (requires iAM Smart+).

### School Types

| Type | Funding | Fees | SSPA |
|------|---------|------|------|
| Government | Fully govt | Free | Yes |
| Aided | Govt-funded | Free | Yes |
| Caput | Partially govt | Free | Yes |
| DSS (participating) | Govt subsidy | Fees apply | DP only |
| DSS (non-participating) | Govt subsidy | Fees apply | No |
| Private | Self-funded | Fees apply | No |

### Critical Rules

- Maximum 2 DP applications (cannot change after submission)
- Schools/primary schools CANNOT ask about choice order
- If accepted by non-participating DSS, must reply by April 10 (accepting = withdrawing from CA)
- MUST register at allocated school on results day even if pursuing 叩門
- Pre-S1 HKAT taken by all new S1 students (for streaming, not admission)

## Data Sources

- EDB Official: `edb.gov.hk` — System rules, deadlines, school nets
- CHSC: `chsc.hk` — School profiles, facilities, teacher stats
- GovHK Press: `info.gov.hk/gia` — Official announcements
- School Websites: Individual admission pages and 叩門 policies

## Bilingual Convention

All user-facing strings use this pattern:
```typescript
{
  title: "English title",
  titleZh: "中文標題",
  description: "English description",
  descriptionZh: "中文描述"
}
```

Always provide both languages. Use Traditional Chinese (繁體中文) for the HK audience.
