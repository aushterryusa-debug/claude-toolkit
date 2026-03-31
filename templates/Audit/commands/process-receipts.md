# Process Receipts (Version A)

Process receipt/bank statement files using Claude Vision (manual pipeline).

## Arguments
- `$ARGUMENTS` — Path to a ZIP file or folder containing receipts

## Steps

1. If ZIP provided: extract to `./temp-processing/`
2. Find all supported files: `.jpg`, `.jpeg`, `.png`, `.pdf`, `.xlsx`, `.xls`, `.doc`, `.docx`
3. For EACH file, use vision to extract transactions following the schema in CLAUDE.md
4. Classify: receipt vs bank statement (check filename keywords)
5. Save combined output to `./audit-output.json`
6. Run `node scripts/upload-to-firebase.js` to push to Firestore
7. Print summary: files processed, transactions extracted, items needing attention
8. Clean up `./temp-processing/` if created
