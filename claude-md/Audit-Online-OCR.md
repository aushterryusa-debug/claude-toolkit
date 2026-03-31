# Audit OCR Processor — Claude Code Instructions

This project processes receipts and bank statements for Chris (HK SME auditor).

## Project Architecture

**Two processing versions coexist:**
- **Version A (Manual):** Terry runs Claude to OCR files locally → `audit-output.json` → `node scripts/upload-to-firebase.js`
- **Version B (Automated):** Chris uploads via web UI → Firebase Storage → Cloud Function → Gemini 1.5 Flash → Firestore

**Stack:**
- Frontend: Single-page `public/index.html` (vanilla JS, Firebase Compat SDK v10)
- Backend: Firebase Cloud Functions v2 (Node.js 22) in `functions/`
- Database: Firestore (users, batches, transactions, bankStatements, adminQueue, config)
- Storage: Firebase Storage (bucket: `audit-ocr-chris.firebasestorage.app`, region: us-east1)
- OCR: Google Gemini 1.5 Flash Vision API
- Testing: Playwright E2E against live app at `https://audit-ocr-chris.web.app`

**Key paths:**
- `public/index.html` — Main web app (~2300 lines, login + admin dashboard + user dashboard)
- `functions/index.js` — 3 Cloud Functions: processReceipt, onBatchCreated, onBatchUpdated
- `functions/.env` — Gemini API key (NEVER commit)
- `firestore.rules` — Security rules for all collections
- `storage.rules` — Storage security rules
- `tests/e2e/` — Playwright E2E tests
- `tests/fixtures/` — Dummy test images for E2E upload tests
- `scripts/` — Utility scripts (seed, upload, generate-dummy-data)

## Firebase Project
- Project ID: `audit-ocr-chris`
- Hosting URL: `https://audit-ocr-chris.web.app`
- Admin email: `aushterryusa@gmail.com`
- Functions region: us-east1 (processReceipt), us-central1 (Firestore triggers)

## Version A: Manual Processing

When Terry says "process receipts" or drops a ZIP/folder:

### Step 1 — Locate Files
- ZIP: extract to `./temp-processing/`
- Folder: use directly
- Find: `.jpg`, `.jpeg`, `.png`, `.pdf`, `.xlsx`, `.xls`, `.doc`, `.docx`

### Step 2 — Extract Transactions
Use vision to read each file. Return JSON array per file:
```json
{
  "sourceFile": "receipt_001.jpg",
  "pageNumber": 1,
  "date": "2026-01-15",
  "description": "辦公室用品",
  "amount": 125.50,
  "currency": "HKD",
  "category": "Stationery / 文具及辦公室用品",
  "confidence": { "date": 0.97, "description": 0.91, "amount": 0.99, "category": 0.72 },
  "needsAttention": false,
  "status": "pending",
  "rawText": "full extracted text"
}
```

Rules:
- `date`: YYYY-MM-DD. Best guess if partial. Unreadable → today + confidence 0.3
- `description`: Preserve ORIGINAL language (Chinese/English/mixed)
- `amount`: Number only, no symbols
- `currency`: HKD default
- `confidence`: 0.0–1.0 per field, honest about quality
- `needsAttention`: true if ANY confidence < 0.80
- `status`: "NEEDS_REVIEW" if ANY confidence < 0.60, else "pending"

### Bank Statement Detection
Keywords: "statement", "bank", "hsbc", "hang seng", "boc", "scb", "dbs", "citibank", "月結單", "對帳單", "結單"

Additional fields for bank statements:
```json
{ "documentType": "bank_statement", "transactionType": "debit", "debitAmount": 450.00, "creditAmount": null, "runningBalance": 49550.00, "sequenceNumber": 1 }
```

### Standard Categories
- Revenue / 收入
- Office Rent / 辦公室租金
- Salaries / 薪酬
- Professional Fees / 專業費用
- Travel & Entertainment / 差旅及招待
- Utilities / 公用設施
- Stationery / 文具及辦公室用品
- Telecommunications / 電訊費
- Bank Charges / 銀行手續費
- Maintenance & Repairs / 維修及保養
- Insurance / 保險
- Marketing & Advertising / 市場推廣
- Others / 其他

### Step 3 — Output
Save to `./audit-output.json` then run `node scripts/upload-to-firebase.js`

## Deployment

```bash
# Deploy everything
firebase deploy

# Deploy specific targets
firebase deploy --only hosting
firebase deploy --only functions
firebase deploy --only firestore:rules
firebase deploy --only storage

# Seed Firestore (admin + categories)
node scripts/seed-firestore.js
```

## Testing

```bash
# Run all E2E tests
npx playwright test

# Run specific test file
npx playwright test tests/e2e/version-b-upload.spec.ts

# Run with browser visible
npx playwright test --headed

# View report
npx playwright show-report

# Generate dummy test fixtures
node scripts/generate-dummy-data.js
```

## Error Handling
- Corrupted/password-protected files: skip, add error entry
- Firebase upload fails: output saved in `audit-output.json`, retry manually
- Zero readable transactions: include with error status

## Security Notes
- `functions/.env` contains Gemini API key — in `.gitignore`, never commit
- `serviceAccountKey.json` — for Version A, never commit
- Storage rules restrict uploads to authenticated users under their own path
- Firestore rules enforce user isolation
