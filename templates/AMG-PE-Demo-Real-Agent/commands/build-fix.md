# Build and Fix

Incrementally fix build and validation errors in AMG-AI-Agent.html with minimal, safe changes.

## Step 1: Run Validation

```bash
bash test-agent.sh
```

Also open AMG-AI-Agent.html in browser and check console for runtime errors.

## Step 2: Parse and Group Errors

1. Capture test-agent.sh output
2. Group errors by type:
   - **HTML structure** — unclosed tags, duplicate closings
   - **JS syntax/runtime** — undefined vars, missing functions
   - **Tool errors** — PE_TOOLS missing, TOOL_DECLARATIONS mismatch
   - **i18n errors** — missing AGENT_LANG keys (EN or ZH)
   - **Security errors** — missing escapeHtml(), localStorage usage
   - **CDN errors** — jsPDF/Tailwind/font not loading
   - **PE accuracy** — wrong waterfall math, wrong WHT rates
3. Sort by severity (CRITICAL first)
4. Count total for progress tracking

## Step 3: Fix Loop (One Error at a Time)

For each error:

1. **Read the file** — Use Read tool to see error context in AMG-AI-Agent.html
2. **Diagnose** — Identify root cause
3. **Fix minimally** — Use Edit tool for the smallest change that resolves the error
4. **Re-run validation** — `bash test-agent.sh` — verify error gone, no new errors
5. **Move to next** — Continue with remaining errors

## Step 4: Common Fixes

| Error | Fix |
|-------|-----|
| Missing closing tag | Add `</tag>` at correct nesting level |
| Duplicate `</html>` | Remove duplicate |
| Undefined variable | Check spelling, add declaration |
| jsPDF not loaded | Check CDN URL, add `typeof jspdf` guard |
| Tailwind not loaded | Check CDN URL, verify classes render |
| Font not loaded | Add fallback font-family in CSS |
| i18n key missing | Add to AGENT_LANG for both EN and ZH |
| Tool not in TOOL_DECLARATIONS | Add tool schema matching PE_TOOLS function |
| Tool missing from PE_TOOLS | Add function matching TOOL_DECLARATIONS schema |
| innerHTML without escape | Add `escapeHtml()` wrapper |
| Waterfall math wrong | Verify: `(carryRate / (1 - carryRate)) * prefReturnPaid` |
| WHT rates wrong | Dividends 5%, Interest 7%, Royalties 7% |
| CPT hours wrong | 12 hours/year for ROs |

## Step 5: 13 Tool Verification

After fixes, verify all 13 tools exist in BOTH locations:

```
PE_TOOLS: search_lps, get_lp_details, run_kyc_screening, calculate_waterfall,
          generate_capital_call, get_fund_metrics, get_portfolio_overview,
          check_compliance, cross_border_check, generate_lp_report,
          add_lp, update_fund_params, update_lp

TOOL_DECLARATIONS: (same 13 names with matching schemas)
```

## Step 6: Guardrails

Stop and ask the user if:
- A fix introduces **more errors than it resolves**
- The **same error persists after 3 attempts**
- The fix requires **architectural changes** (not just a build fix)

## Step 7: Summary

Show results:
- Errors fixed (with line numbers)
- Errors remaining (if any)
- New errors introduced (should be zero)
- All 13 tools verified: YES/NO

Fix one error at a time for safety. Prefer minimal diffs over refactoring.
