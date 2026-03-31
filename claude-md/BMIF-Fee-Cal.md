# BMIF Fee Calculator — Project CLAUDE.md

## Project Overview

**Stack:** Python 3.13 (FastAPI backend) + Next.js 14 (frontend) + Firebase (Hosting + Cloud Run)
**Purpose:** Internal webapp for BMI Funds Management staff to calculate management and performance fees from PDF broker statements.

## Critical Rules

### Python Conventions
- Type hints on all function signatures — `from __future__ import annotations`
- `Decimal` for ALL financial calculations — never `float`
- `frozen=True` dataclasses — immutable data throughout
- `pathlib.Path` for file operations
- `logging.getLogger(__name__)` — no `print()`
- f-strings for formatting
- UTF-8 fix in main: `sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')`

### Financial Calculations
- Management Fee = closing_AUM × 1% × (days / 365)
- Performance Fee = 20% × max(0, closing_AUM - adjusted_HWM)
- HWM ratchets up only
- AUM = Total (cash + stock + accrued interest + on hold)
- All amounts in HKD (convert non-HKD using statement FX rates)
- Round to 2 decimal places at output only

### Security
- No hardcoded secrets
- No client data in git
- Validate all uploaded files (PDF/Excel only, size limits)
- No PII in logs

## Environment

- Python: `C:/Python313/python.exe`
- Node.js: requires `export PATH="/c/Program Files/nodejs:$PATH"` in Git Bash
- Platform: Windows 11, Git Bash

## Commands

- `/plan` — review implementation plan
- `/verify` — build + test verification
- `/code-review` — quality review
