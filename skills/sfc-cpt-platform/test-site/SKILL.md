---
name: test-site
description: Run tests for the SFC CPT Platform (unit, integration, E2E, coverage)
user_invocable: true
tools: Bash, Read, Grep
---

# Test Site

Run the project test suite. Supports unit, integration, E2E, and coverage modes.

## Usage

`/test-site [mode]`

Modes:
- (no args) or `all` — Run all unit + integration tests
- `unit` — Run only unit tests
- `integration` — Run only integration tests
- `e2e` — Run Playwright E2E smoke tests
- `coverage` — Run tests with coverage report

## Behavior

1. Ensure Node.js is on PATH: `export PATH="/c/Program Files/nodejs:$PATH"`
2. Change to project dir: `cd "D:/VS Code/Claude/sfc-cpt-platform"`
3. Run the appropriate command based on mode:

| Mode | Command |
|------|---------|
| all (default) | `npx vitest run` |
| unit | `npx vitest run tests/unit` |
| integration | `npx vitest run tests/integration` |
| e2e | `npx playwright test` |
| coverage | `npx vitest run --coverage` |

4. Parse the output and report:
   - Total tests passed/failed
   - Failed test names (if any)
   - Coverage summary (for coverage mode)

## Example

```
/test-site unit

Running unit tests...
✓ 3 test files | 50 tests passed | 0 failed
Duration: 321ms
```
