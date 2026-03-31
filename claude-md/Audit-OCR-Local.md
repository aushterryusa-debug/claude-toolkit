# OCR Local — Claude Code Instructions

Local offline receipt/invoice OCR processor. No cloud, no API keys — Claude Code vision reads images directly.

## Processing Workflow

When user says "process photos", "OCR", or "process receipts":

### Step 1 — Find Images
- Scan `TL Invoices/` folder (and subfolders) for: `.jpg`, `.jpeg`, `.png`, `.pdf`
- Report count: "Found N images in M folders"

### Step 2 — Read Each Image
Use the Read tool on each image file. Extract structured data per receipt/invoice:

```json
{
  "sourceFile": "Photos-3-001/20260313_141120.jpg",
  "date": "2026-03-01",
  "vendor": "7-Eleven",
  "location": "百利達廣場物商場(1103)",
  "items": [
    { "name": "百利達牛奶", "qty": 1, "amount": 12.00 }
  ],
  "totalAmount": 12.00,
  "currency": "HKD",
  "paymentMethod": "現金",
  "category": "Meals & Entertainment / 膳食及招待",
  "confidence": { "date": 0.95, "amount": 0.98, "vendor": 0.99 },
  "needsAttention": false,
  "rawText": "full extracted text from receipt"
}
```

### Extraction Rules
- **date**: YYYY-MM-DD format. Read from receipt timestamp. If unreadable, use filename date prefix.
- **vendor**: Store/company name (e.g., 7-Eleven, McDonald's, PARKnSHOP)
- **location**: Branch/address if visible
- **items**: Array of line items with name, qty, unit price
- **totalAmount**: Final total (總金額). Number only, no currency symbol.
- **currency**: Default HKD unless stated otherwise
- **paymentMethod**: 現金(cash), 信用卡(credit), 八達通(Octopus), 支付寶(Alipay), etc.
- **category**: Best-fit from standard categories below
- **confidence**: 0.0-1.0 per key field. Be honest about readability.
- **needsAttention**: true if ANY confidence < 0.80
- **rawText**: Full text visible on receipt (preserve original language)

### Standard Categories
- Meals & Entertainment / 膳食及招待
- Transportation / 交通費
- Office Supplies / 文具及辦公室用品
- Telecommunications / 電訊費
- Utilities / 公用設施
- Professional Fees / 專業費用
- Rent / 租金
- Insurance / 保險
- Bank Charges / 銀行手續費
- Medical / 醫療費
- Clothing & Uniform / 服裝
- Groceries / 日用品
- Others / 其他

### Step 3 — Save JSON
Save all extracted records to `data/extracted.json`:
```json
{
  "processedAt": "2026-03-13T14:30:00",
  "totalFiles": 20,
  "totalAmount": 450.00,
  "currency": "HKD",
  "transactions": [ ... ]
}
```

### Step 4 — Generate Excel
Run: `C:/Python313/python.exe process.py`
Output: `Output/audit-ocr-YYYYMMDD.xlsx`

### Step 5 — Update HTML
Tell user to open `index.html` in browser to review results.

## Notes
- Photos may be rotated (sideways receipts) — still readable by vision
- Preserve Chinese text as-is, don't translate
- If receipt is too blurry, set confidence low and `needsAttention: true`
- Multiple items on one receipt = one transaction record with items array
