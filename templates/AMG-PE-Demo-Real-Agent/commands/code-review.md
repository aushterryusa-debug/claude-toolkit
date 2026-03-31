# Code Review

Comprehensive security and quality review of uncommitted changes:

1. Get changed files: git diff --name-only HEAD

2. For each changed file, check for:

**Security Issues (CRITICAL):**
- Hardcoded credentials, API keys, tokens
- XSS vulnerabilities (missing `escapeHtml()`)
- XSS in jsPDF content (unsanitized user input in PDF)
- API key in URL query params (must use header)
- API key in localStorage (must use sessionStorage)
- Raw API error bodies exposed to UI
- Missing input validation in add_lp, update_fund_params, update_lp
- Prototype pollution in modifiable data tools

**PE Domain Accuracy (CRITICAL):**
- Waterfall: 20% effective carry, catch-up formula correct
- WHT: Dividends 5%, Interest 7%, Royalties 7%
- CPT: 12 hours/year for ROs
- ILPA: 60-day deadline
- SFC regulation references must be real

**Code Quality (HIGH):**
- Functions > 50 lines
- Nesting depth > 4 levels
- Missing error handling
- console.log statements
- Mutation patterns (use immutable instead)

**Tool Completeness (HIGH):**
- All 13 tools in PE_TOOLS match TOOL_DECLARATIONS
- New tools (add_lp, update_fund_params, update_lp) have input validation
- Tool parameter schemas are accurate

**Bilingual Completeness (HIGH):**
- All UI strings in AGENT_LANG with EN and ZH
- Language toggle switches ALL visible text
- Quick task buttons bilingual (labels AND prompts)
- PDF generation supports both languages

**Best Practices (MEDIUM):**
- Missing i18n strings for new UI elements
- Accessibility issues
- jsPDF CDN fallback handling

3. Generate report with severity, file location, issue, and suggested fix

4. Block delivery if CRITICAL or HIGH issues found

Never approve code with security vulnerabilities or wrong PE numbers!
