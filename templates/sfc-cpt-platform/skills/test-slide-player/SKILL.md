---
name: test-slide-player
description: Run unit + E2E tests specifically for the SlidePlayer component
user_invocable: true
tools: Bash, Read, Grep
---

# Test Slide Player

Run the full test suite for the SlidePlayer component: unit tests (vitest) and E2E browser tests (playwright).

## Usage

`/test-slide-player [mode]`

Modes:
- (no args) or `all` — Run unit tests + E2E tests sequentially
- `unit` — Run only vitest unit tests for slide-player
- `e2e` — Run only Playwright E2E tests for slide-player
- `quick` — Run only unit tests (fast, no browser needed)

## Behavior

1. Set up environment: `export PATH="/c/Program Files/nodejs:$PATH"`
2. Change to project dir: `cd "D:/VS Code/Claude/sfc-cpt-platform"`
3. Run the appropriate tests:

| Mode | Command |
|------|---------|
| unit / quick | `npx vitest run tests/unit/slide-player.test.ts` |
| e2e | `npx playwright test tests/e2e/slide-player.spec.ts --reporter=list` |
| all (default) | Run unit first, then e2e if unit passes |

4. Parse output and report:
   - Total tests passed/failed
   - Failed test names with error details
   - For E2E: note any hydration errors detected
   - Screenshot paths if E2E captures failures

## What the tests cover

### Unit tests (28 tests)
- `buildChapters` — chapter extraction from slide array
- `readSavedState` — localStorage restore with validation
- `slideClass` — CSS class assignment per slide type
- `canNavigateTo` — forward navigation guard logic
- `isChapterLocked` — chapter sidebar lock logic

### E2E tests (14 tests)
- No hydration errors on render
- Language switching (EN -> 普通話 -> 廣東話 -> back to EN)
- Subtitle shows opposite language
- Forward skip blocked (button + keyboard)
- Backward navigation works freely
- Chapter sidebar locks/unlocks correctly
- Play/pause, speed, mute controls
- Progress bar display
- localStorage persistence

## Example

```
/test-slide-player unit

Running SlidePlayer unit tests...
✓ 28 tests passed | 0 failed
Duration: 167ms
```
