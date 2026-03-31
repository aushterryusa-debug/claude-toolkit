# Verify

Run comprehensive verification on the HK Education App codebase.

## Instructions

Execute verification in this exact order:

1. **Build Check**
   - Run `npm run build`
   - If it fails, report errors and STOP

2. **Type Check**
   - Run `npx tsc --noEmit`
   - Report all errors with file:line

3. **Lint Check**
   - Run `npm run lint`
   - Report warnings and errors

4. **Data Integrity**
   - Verify all phase IDs in secondary-school.ts match route folders
   - Verify deadline dates are in chronological order
   - Verify all bilingual fields (title/titleZh, description/descriptionZh) are present

5. **Git Status**
   - Show uncommitted changes
   - Show files modified since last commit

## Output

Produce a concise verification report:

```
VERIFICATION: [PASS/FAIL]

Build:    [OK/FAIL]
Types:    [OK/X errors]
Lint:     [OK/X issues]
Data:     [OK/X issues]

Ready for PR: [YES/NO]
```

If any critical issues, list them with fix suggestions.
