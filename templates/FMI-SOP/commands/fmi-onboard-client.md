---
name: fmi-onboard-client
description: Start a new client onboarding — create client record, generate KYC checklist, set up pipeline entry. Ensures EAA compliance from day one.
---

You are onboarding a new client for [COMPANY].

## Instructions

Collect information interactively and WITHOUT skipping steps:

### Step 1: Collect Basic Client Information

Ask Caren for:
1. Client full name (English)
2. Client full name (Chinese, if applicable)
3. Contact phone (WhatsApp preferred)
4. Contact email
5. Nationality
6. HK resident or overseas? (If overseas: which country?)
7. Source of lead (referral / property show / digital ad / agent / other)
8. Interested property: Market (UK/AU/JP/MY/SG/TH) and specific project if known
9. Estimated budget (HKD)
10. Sales agent handling this client

### Step 2: Assign Client ID

Generate next sequential client ID: check highest existing ID in `data/clients/client-master.csv`
Format: FMI-[YYYY]-[###] (e.g., FMI-2026-043)

### Step 3: Create Client Record

Add new row to `data/clients/client-master.csv`:
`client_id, name_en, name_zh, phone, email, nationality, residence, lead_source, interested_market, budget_hkd, sales_agent, created_date, kyc_status`

Set kyc_status = PENDING

### Step 4: Create KYC Checklist

Add rows to `data/clients/kyc-status.csv` for this client:

**For ALL clients:**
- [ ] Valid Passport (or HKID for HK residents) — must be valid >6 months
- [ ] Bank Statement — last 3 months, account holder must match client name
- [ ] Proof of Address — utility bill or bank statement, issued <3 months ago

**For non-HK residents (additional):**
- [ ] Source of Funds declaration letter
- [ ] Proof of income (payslip or tax return)

**For purchases >HKD 5 million:**
- [ ] Enhanced due diligence — written explanation of fund source
- [ ] Professional reference letter

### Step 5: Add to Pipeline

Add row to `data/transactions/pipeline.csv`:
`deal_id, client_id, client_name, property_id, property_name, market, stage, deal_value_hkd, sales_agent, created_date, last_updated`

Set stage = LEAD
Generate deal_id: FMI-[YYYY]-T[###]

### Step 6: Output Client Summary

Show Caren:
1. Client ID and deal ID assigned
2. KYC checklist (formatted as checkboxes)
3. What documents to request from client immediately
4. Next step reminder: "Send KYC document request to client. Use template: sop/05-document-templates/TMPL-kyc-request.md"

## EAA Compliance Note

Under EAA guidelines, Customer Due Diligence (CDD) must be completed BEFORE:
- Signing any reservation form
- Accepting any deposit
- Providing property viewing (for serious purchasers)

Do NOT advance the pipeline to RESERVED stage until kyc_status = COMPLETE.

## Usage

```
/fmi-onboard-client
```

Run when a new serious lead is ready to begin the purchase process.
