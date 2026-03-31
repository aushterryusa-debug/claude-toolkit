# Verification Command

Run comprehensive verification on the AMG AI Agent.

## Instructions

Execute verification in this exact order:

1. **HTML Structure Check**
   - Verify AMG-AI-Agent.html exists and is valid HTML
   - Check for duplicate closing tags
   - Verify all script/style blocks are closed
   - Verify jsPDF CDN script tag present

2. **Tool Completeness Check**
   - All 13 tools exist in PE_TOOLS object
   - All 13 tools declared in TOOL_DECLARATIONS array
   - Tool names match between PE_TOOLS and TOOL_DECLARATIONS
   - Tools: search_lps, get_lp_details, run_kyc_screening, calculate_waterfall, generate_capital_call, get_fund_metrics, get_portfolio_overview, check_compliance, cross_border_check, generate_lp_report, add_lp, update_fund_params, update_lp

3. **Security Check**
   - No hardcoded API keys or secrets
   - `escapeHtml()` function exists and is used on all dynamic content
   - API key uses `x-goog-api-key` header (not URL param)
   - `sessionStorage` used (not `localStorage`)
   - CSP meta tag present
   - Prompt injection hardening in system prompt
   - Input validation in add_lp, update_fund_params, update_lp
   - jsPDF content sanitized

4. **PE Domain Accuracy**
   - Waterfall formula produces 20% effective carry
   - WHT rates: Dividends 5%, Interest 7%, Royalties 7%
   - CPT: 12 hours/year for ROs
   - ILPA: 60-day deadline
   - All SFC regulation references are real

5. **Bilingual Check**
   - AGENT_LANG object exists with EN and ZH keys
   - All UI strings have both EN and ZH versions
   - Language toggle actually switches ALL visible text
   - Quick task buttons have bilingual labels AND prompts
   - System prompt includes language instruction
   - PDF generation supports bilingual content

6. **Error Handling Check**
   - fetchWithRetry() exists with exponential backoff
   - Status-code-specific error messages (401, 403, 400, 429)
   - Gemini safety-block null check on candidates/content/parts
   - Conversation history trimming (max 20 turns)
   - Agent loop max turns (8)

7. **PDF Check**
   - jsPDF CDN script present
   - generatePDF() function exists
   - Download button appears after tool-generated reports
   - PDF includes proper headers, tables, formatting

8. **Git Status**
   - Show uncommitted changes

## Output

```
VERIFICATION: [PASS/FAIL]

HTML:        [OK/FAIL]
Tools (13):  [OK/X missing]
Security:    [OK/X issues]
PE Data:     [OK/X errors]
Bilingual:   [OK/X missing]
Errors:      [OK/X issues]
PDF:         [OK/FAIL]

Ready for delivery: [YES/NO]
```

## Arguments

$ARGUMENTS can be:
- `quick` - Only HTML + security + tools
- `full` - All checks (default)
- `pre-delivery` - Full checks plus manual smoke test checklist
