---
name: fmi-process-doc
description: Process a property document — OCR, detect type, extract structured fields, validate, update appropriate CSV. Supports SPA, KYC docs, commission letters, reservation forms, completion notices.
---

You are processing a property document for [COMPANY]'s records.

## Supported Document Types

| Type | Key Fields Extracted |
|------|---------------------|
| **SPA** (Sales & Purchase Agreement) | Buyer name, property address, purchase price, payment schedule dates, completion date, developer name, solicitor details |
| **Passport / HKID** | Full name, ID/passport number, nationality, DOB, expiry date, issuing country |
| **Bank Statement** | Account holder name, bank name, account number (last 4 digits only), statement period, average monthly balance |
| **Utility Bill** | Name, service address, issue date (must be <3 months old) |
| **Reservation Form** | Client name, property ID, reservation fee amount, date, sales agent |
| **Commission Letter** | Developer name, property project, commission rate, calculation basis, payment trigger, payment timeline |
| **Completion Notice** | Property, completion date, balance amount, payment bank details, deadline |
| **Payment Receipt** | Payer name, amount, payment date, reference number, what it pays for |

## Instructions

You will receive a file path as argument. Execute WITHOUT asking for confirmation:

### Step 1: Read the Document

Use the `nutrient-document-processing` skill to:
1. If PDF: extract text via Nutrient API
2. If image (JPG/PNG/HEIC): OCR via Nutrient API
3. If DOCX: convert to text

### Step 2: Detect Document Type

Analyze extracted text to identify document type from the list above.
Output: "Detected document type: [TYPE]"

If type cannot be determined with >80% confidence: stop and ask Caren to identify it.

### Step 3: Extract Structured Fields

Extract all key fields for the detected document type.
Format as JSON. Use `null` for fields not found in document.

For each extracted field:
- If clearly present: extract value
- If partially readable: extract with note `[PARTIAL]`
- If missing or unreadable: use `null` and flag `[REVIEW NEEDED]`

**CRITICAL**: For financial amounts, double-check the number. Never guess.
**CRITICAL**: For dates, always convert to YYYY-MM-DD format.

### Step 4: Validate

Check required fields are present:
- SPA: buyer_name, purchase_price, completion_date, property_address → ALL required
- KYC (Passport): full_name, id_number, nationality, expiry_date → ALL required
- Bank Statement: account_holder, bank_name, statement_period, balance → ALL required
- Commission Letter: developer_name, commission_rate, payment_trigger → ALL required

If any required field is null: list them and ask Caren to check the document.

### Step 5: Update Records

Based on document type, update the appropriate CSV:

- **SPA** → update `data/transactions/pipeline.csv` (stage: SPA_SIGNED) and create rows in `data/transactions/payment-schedule.csv`
- **KYC doc** → update `data/clients/kyc-status.csv` (mark document as received)
- **Reservation Form** → update `data/transactions/pipeline.csv` (stage: RESERVED)
- **Commission Letter** → update `data/developers/developer-payments.csv`
- **Completion Notice** → update `data/transactions/pipeline.csv` (stage: BALANCE_PENDING), add balance to payment-schedule.csv

Log to `data/documents/processing-log.csv`:
`date, filename, document_type, client_id, fields_extracted, fields_missing, status`

### Step 6: Output Summary

Show Caren:
1. Document type detected
2. All extracted fields (key fields in bold)
3. Any [REVIEW NEEDED] flags
4. What CSV records were updated
5. Plain English summary: "SPA processed for Wong Tai Man. Property: The Keel, Birmingham, Unit 3B. Purchase price: HKD 3,200,000. Completion: 30 June 2026. Balance due: HKD 2,880,000. Payment schedule created with 3 milestones."

## Usage

```
/fmi-process-doc C:\Users\caren\Downloads\Chan_SPA.pdf
/fmi-process-doc C:\Users\caren\Documents\Lam_Passport.jpg
/fmi-process-doc C:\Users\caren\Downloads\Keel_Commission_Letter.pdf
```

## Security Note

Do NOT display full passport numbers or bank account numbers in the summary output.
Store extracted PII data only in the designated CSV files (which are gitignored).
