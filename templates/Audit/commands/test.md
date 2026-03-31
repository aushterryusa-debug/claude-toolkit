# Run E2E Tests

Run Playwright E2E tests against the live app at https://audit-ocr-chris.web.app

## Steps

1. Ensure dummy test fixtures exist in `tests/fixtures/` — if not, run `node scripts/generate-dummy-data.js`
2. Run: `npx playwright test`
3. Analyze results:
   - If all pass: report success
   - If failures: read the error output, check screenshots in `test-results/`
   - Distinguish between test bugs vs app bugs
4. Print summary: passed, failed, skipped counts

## Options
- Run specific file: `npx playwright test tests/e2e/version-b-upload.spec.ts`
- Run headed: `npx playwright test --headed`
- View HTML report: `npx playwright show-report`
