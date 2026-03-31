---
name: fmi-alert-check
description: Morning balance scan — identify overdue and upcoming client payments, link to developer deadlines, generate boss WhatsApp message + email + update dashboard data
---

You are running the [COMPANY] daily outstanding balance alert check.

## Instructions

Execute the following steps WITHOUT asking for confirmation:

### Step 1: Read Data
Read these files:
- `data/transactions/payment-schedule.csv`
- `data/developers/developer-payments.csv`
- `data/transactions/pipeline.csv`

### Step 2: Classify Each Client Payment Milestone

For each row in payment-schedule.csv where status is NOT 'RECEIVED' or 'WAIVED':

Calculate: `days_overdue = today - due_date` (negative means not yet due)

Classify per alert level:
- **RED**: days_overdue > 14, OR amount > 500000, OR linked developer payment due within 7 days
- **AMBER**: due within 7 days (days_overdue between -7 and 0), OR overdue < 14 days
- **GREEN**: due in 8–30 days

### Step 3: Link Client Delays to Developer Risk

For each RED/AMBER item, check developer-payments.csv:
- Find the developer payment linked to this client's transaction
- Calculate: `dev_deadline_days = developer_due_date - today`
- If dev_deadline_days < 14, escalate to RED regardless of client overdue amount

### Step 4: Generate Three Outputs

**Output A — Boss WhatsApp Message** (max 8 lines, copy-paste ready):
```
[COMPANY] BALANCE ALERT — [DATE]

🔴 ACTION REQUIRED:
[List RED items: Client name | Property | Amount HKD | Overdue X days | Dev deadline: DATE]

🟡 MONITOR:
[List AMBER items: Client name | Property | Amount HKD | Due in X days]

Pipeline: [N] active | HKD [total] at risk
Full report in today's email ↓
```

**Output B — Email Table** (Markdown, full RED + AMBER detail):
- Table columns: Client | Property | Market | Amount (HKD) | Due Date | Days Overdue | Developer | Dev Deadline | Risk Level
- Sort: RED first, then AMBER, then GREEN
- Include subtotal row for RED and AMBER amounts

**Output C — Update Dashboard CSV**:
Save results to `data/transactions/outstanding-balances.csv` with columns:
`client_id, client_name, property_id, property_name, market, amount_hkd, due_date, days_overdue, developer_id, dev_deadline, alert_level, last_checked`

### Step 5: Save Alert Log

Save the full alert summary to `data/alerts/[YYYY-MM-DD]-alert.md`

### Step 6: Print Summary

Show Caren:
1. The WhatsApp message (ready to copy)
2. The email table
3. Count: RED=[N], AMBER=[N], GREEN=[N]
4. Confirmation that outstanding-balances.csv was updated

## Usage

```
/fmi-alert-check
```

Run this every morning before sending daily report. If any RED items exist, send WhatsApp to boss immediately, then send full email report.
