# Seed Test Data

Seed Firestore with admin config, categories, and optionally test transaction data.

## Steps

1. Run `node scripts/seed-firestore.js` to set up:
   - Admin email config (`config/admins`)
   - 13 standard HK SME categories (`config/categories`)
2. Verify seed completed by checking console output
3. Optionally generate dummy test fixture files: `node scripts/generate-dummy-data.js`

## Notes
- Uses Firebase Application Default Credentials (ADC) from `firebase login`
- Safe to run multiple times (uses `.set()` which is idempotent)
- Admin email: `aushterryusa@gmail.com`
