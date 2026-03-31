---
name: verify-slide-player
description: Full verification loop for SlidePlayer — build + types + unit + E2E + hydration check
user_invocable: true
tools: Bash, Read, Grep, WebFetch
---

# Verify Slide Player

Complete verification pipeline for the SlidePlayer component. Runs all checks in sequence, stops on first failure.

## Usage

`/verify-slide-player`

No arguments. Runs the full pipeline every time.

## Pipeline Steps

Execute these in order. Stop and report on first failure.

### Step 1: TypeScript Build
```bash
export PATH="/c/Program Files/nodejs:$PATH"
cd "D:/VS Code/Claude/sfc-cpt-platform"
npx next build 2>&1
```
- PASS: "Compiled successfully" in output
- FAIL: Any TypeScript errors or build failures

### Step 2: Unit Tests
```bash
npx vitest run tests/unit/slide-player.test.ts 2>&1
```
- PASS: All tests pass
- FAIL: Any test failure

### Step 3: Hydration Check (SSR vs Client)
Start dev server if not running, then:
```bash
curl -s http://localhost:3000/test/slide-player 2>/dev/null | python -c "
import sys
html = sys.stdin.read()
# Check for server-rendered content markers
checks = [
  ('text-yellow-300' in html, 'Subtitle uses EN-default yellow color'),
  ('1/27' in html or '1/' in html, 'Slide counter rendered'),
  ('text-gray-300' not in html.split('bg-black')[1] if 'bg-black' in html else True, 'No Chinese-default gray in subtitle bar'),
]
all_ok = True
for ok, label in checks:
  status = 'PASS' if ok else 'FAIL'
  print(f'  [{status}] {label}')
  if not ok: all_ok = False
sys.exit(0 if all_ok else 1)
"
```
- PASS: SSR output matches EN defaults (no localStorage bleed)
- FAIL: Hydration mismatch likely

### Step 4: E2E Browser Tests
```bash
npx playwright test tests/e2e/slide-player.spec.ts --reporter=list 2>&1
```
- PASS: All E2E tests pass, no hydration console errors
- FAIL: Any test failure or hydration error detected

## Output Format

```
=== SlidePlayer Verification ===

[1/4] Build .............. PASS (3.2s)
[2/4] Unit Tests ......... PASS (28/28, 167ms)
[3/4] Hydration Check .... PASS (3 checks)
[4/4] E2E Tests .......... PASS (14/14, 12.3s)

Result: ALL CHECKS PASSED
```

Or on failure:
```
[2/4] Unit Tests ......... FAIL
  ✗ readSavedState > rejects invalid lang
    Expected: "en", Received: "fr"

Result: FAILED at step 2/4 — fix unit tests before proceeding
```

## When to Use

- After ANY change to `src/components/course/slide-player.tsx`
- After changing `src/lib/data/slides-c04-l11.ts`
- After changing `src/actions/lesson-actions.ts` (progress saving)
- Before committing slide player changes
