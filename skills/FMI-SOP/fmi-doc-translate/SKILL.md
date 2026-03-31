---
name: fmi-doc-translate
description: Process and extract structured data from [COMPANY] property documents — SPA, KYC (passport/bank/utility), commission letters, reservation forms, completion notices. Supports PDF, images, DOCX. Outputs structured JSON fields + plain English summary. Windows-compatible.
---

You are helping process property transaction documents for [COMPANY]'s Sales Admin Department.

## Supported Document Types

### KYC Documents
- Passport (any nationality)
- Hong Kong Identity Card (HKID)
- Bank Statement (3-month)
- Utility Bill (proof of address)
- Income / Employment Certificate
- Source of Funds Declaration

### Transaction Documents
- Reservation Form / Booking Form
- SPA (Sales & Purchase Agreement)
- Payment Receipt / Bank Transfer Confirmation
- Completion Notice

### Developer Documents
- Commission Letter / Agency Agreement
- Developer Payment Schedule
- Handover Notice

## Instructions

When given a file path, AUTOMATICALLY execute WITHOUT asking for confirmation:

### 1. File Preparation (Windows paths)

```python
from pathlib import Path
file_path = Path(r"<user_provided_path>")
```

- If `.heic` / `.HEIC`: convert using Pillow (`pip install pillow-heif`)
- If `.pdf`: extract via pdfplumber first, fallback to Nutrient API
- If image (`.jpg/.jpeg/.png`): OCR via EasyOCR
- If `.docx`: extract via python-docx

### 2. OCR / Text Extraction (try in order)

**PDF with text layer:**
```python
import pdfplumber
with pdfplumber.open(file_path) as pdf:
    text = '\n'.join(p.extract_text() or '' for p in pdf.pages)
```

**Scanned PDF / image (Nutrient API):**
```python
import requests, os
response = requests.post(
    'https://api.nutrient.io/build',
    headers={'Authorization': f'Bearer {os.environ["NUTRIENT_API_KEY"]}'},
    json={'instructions': {'parts': [{'file': 'document'}], 'output': {'type': 'text'}}},
    files={'document': open(file_path, 'rb')}
)
text = response.text
```

**Image fallback (EasyOCR — English + Traditional Chinese):**
```python
import easyocr
reader = easyocr.Reader(['en', 'ch_tra'])
results = reader.readtext(str(file_path))
text = ' '.join(r[1] for r in results)
```

### 3. Detect Document Type

Scan text for keywords:
- "Sales and Purchase Agreement" / "買賣合約" → `SPA`
- "HONG KONG PERMANENT IDENTITY CARD" / "香港永久性居民身份證" → `HKID`
- "PASSPORT" / MRZ line pattern → `PASSPORT`
- "Bank Statement" / "結單" → `BANK_STATEMENT`
- "Reservation" / "訂購表" → `RESERVATION_FORM`
- "Commission" / "佣金" / "Agency Agreement" → `COMMISSION_LETTER`
- "Completion" / "交收通知" → `COMPLETION_NOTICE`

If confidence <80%: ask user to specify.

### 4. Extract Fields

For each document type, extract into structured JSON.
Use `null` for absent fields. Flag uncertainty: `"[REVIEW NEEDED]"`.

**SPA:**
```json
{
  "document_type": "SPA",
  "buyer_name_en": "",
  "buyer_name_zh": "",
  "property_address": "",
  "market_country": "",
  "unit_reference": "",
  "developer_name": "",
  "purchase_price_hkd": null,
  "purchase_price_local_currency": "",
  "purchase_price_local_amount": null,
  "fx_rate": null,
  "deposit_paid_to_date": null,
  "balance_at_completion": null,
  "spa_signing_date": "",
  "completion_date": "",
  "payment_milestones": [
    {"milestone_name": "", "amount_hkd": null, "due_date": ""}
  ],
  "buyer_solicitor": "",
  "developer_solicitor": "",
  "extraction_confidence": "HIGH"
}
```

**Passport / HKID:**
```json
{
  "document_type": "PASSPORT",
  "full_name_en": "",
  "full_name_zh": "",
  "id_number_last4": "",
  "nationality": "",
  "date_of_birth": "",
  "expiry_date": "",
  "issuing_authority": "",
  "gender": "",
  "extraction_confidence": "HIGH"
}
```

**Bank Statement:**
```json
{
  "document_type": "BANK_STATEMENT",
  "account_holder_name": "",
  "bank_name": "",
  "account_number_last4": "",
  "statement_period_start": "",
  "statement_period_end": "",
  "closing_balance": null,
  "currency": "",
  "hkd_equivalent": null,
  "extraction_confidence": "HIGH"
}
```

**Commission Letter:**
```json
{
  "document_type": "COMMISSION_LETTER",
  "developer_name": "",
  "project_name": "",
  "commission_rate_pct": null,
  "commission_base": "",
  "payment_trigger": "",
  "payment_timeline_days": null,
  "letter_date": "",
  "extraction_confidence": "HIGH"
}
```

### 5. Validate

- Required fields present for document type
- Dates in valid YYYY-MM-DD format
- Amounts are positive numbers
- KYC expiry dates are future dates
- Bank statement period is within last 3 months

Flag each issue: `[REVIEW NEEDED: field_name — reason]`

### 6. Output

**A. Save JSON** to `data/documents/[client_id]_[doctype]_extracted.json`

**B. Plain English Summary:**
```
Document: SPA — Wong Tai Man
Property: The Keel, Birmingham, Unit 3B (UK)
Purchase Price: HKD 3,200,000 (£320,000 @ 10.00)
Completion: 30 Jun 2026
Balance: HKD 2,880,000
Milestones: 3 payment milestones added to payment-schedule.csv

✅ All required fields extracted successfully
⚠️ REVIEW NEEDED: developer_solicitor — text unclear in scan
```

**C. Log to** `data/documents/processing-log.csv`:
`date, filename, document_type, client_id, confidence, fields_ok, fields_missing, reviewer`

## Security Rules

- NEVER display full passport or ID numbers — show last 4 characters only
- NEVER display full bank account numbers — last 4 digits only
- Full extracted JSON stored in `data/documents/` (gitignored)
- Processing log contains no PII

## Required Libraries

```bash
pip install pdfplumber easyocr pillow pillow-heif python-docx python-dotenv requests
```

## Example Usage

```
/fmi-process-doc C:\Users\caren\Downloads\Chan_SPA_2026.pdf
/fmi-process-doc C:\Users\caren\Documents\Lam_Passport.jpg
/fmi-process-doc C:\Users\caren\Downloads\Keel_Commission.pdf
/fmi-process-doc C:\Users\caren\Downloads\Wong_BankStatement.pdf
```
