# Deploy to Firebase

Deploy the Audit OCR app to Firebase. Checks for issues before deploying.

## Steps

1. Read `functions/index.js` and `public/index.html` to verify no syntax errors
2. Run `firebase deploy` from the project root
3. If deploy fails, diagnose and fix:
   - Functions: check `functions/package.json` dependencies, Node.js version
   - Hosting: check `firebase.json` config
   - Rules: check `firestore.rules` and `storage.rules` syntax
4. Verify deployment at https://audit-ocr-chris.web.app
5. Print deployment summary with status of each target

## Common issues
- `functions.config()` is deprecated — use `process.env` with `functions/.env`
- Cloud Functions v2 API required (firebase-functions v6+)
- Storage trigger region must match bucket region (us-east1)
- Node.js 22 runtime required
