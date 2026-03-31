# AMG AI Agent — PE Fund Operations Demo

## Project Purpose
Interactive HTML demo for Terry Leung's interview with a China-based PE firm opening an SFC Type 4 & Type 9 licensed corporation in Hong Kong. The demo proves Terry understands PE workflows and can automate them with AI — despite his background being in mutual funds/FoF, NOT PE.

## The Role
- Sole Responsible Officer (RO) for middle & back office
- KYC/AML onboarding (especially mainland China LP investors)
- Monthly/quarterly LP reporting
- Fund accounting oversight & admin
- SFC compliance (Type 1, 4, 9 experience transfers)

## Cultural Context
- **Client**: China mainland PE firm expanding to HK
- **Communication**: Respect hierarchy, relationship-first (guanxi), indirect risk-raising ("we may want to consider..." not "this is a problem")
- **Face (面子)**: Position the firm as leading-edge, never spotlight gaps
- **Bilingual**: All UI must support English AND Simplified Chinese toggle
- **Long-term commitment**: Frame everything as partnership, not transactional

## Tech Stack
- Single self-contained HTML file (no build tools, no server needed)
- Chart.js (CDN) for all charts: IRR J-curve, waterfall bars, DPI/RVPI gauges
- Tailwind CSS (CDN) for professional layout
- Vanilla JavaScript for AI agent chat simulation
- Dark professional theme (navy/charcoal) with blue accents

## 5-Tab Architecture
1. **LP KYC Onboarding** — PEP screening, risk tier (3-tier: Standard/Enhanced/High), document tracker, China-specific SOW checks
2. **Capital Call Manager** — Pro-rata drawdown calc, notice generator, LP commitment table, default flagging
3. **Waterfall Calculator** — Interactive 4-tier waterfall (Return of Capital → Preferred Return → GP Catch-Up → Residual Split), European/American toggle
4. **LP Quarterly Report** — IRR J-curve chart, MOIC/DPI/RVPI dashboard, ILPA 2025 format, portfolio company table
5. **AI Agent Console** — Chat interface simulating AI responses to PE ops queries

## Key PE Concepts in the Demo
- Capital calls: drawdown notices, pro-rata allocation, unfunded commitment tracking
- Waterfall: 8% hurdle, 20% carry, 80/20 catch-up, European vs American
- Metrics: IRR (gross/net), MOIC, DPI ("DPI is king"), RVPI, TVPI
- China cross-border: QDLP, QDIE, QFLP, SAFE regulations, WHT (10% standard, 5% HK-China treaty)
- KYC risk tiers: Tier 1 (regulated institutional), Tier 2 (SOE/govt-guided), Tier 3 (individual HNW/offshore)

## Terry's Background (for AI chat responses)
- CFA Charterholder, 15+ years in HK finance
- RO Type 1, 4, 9 at BMI Funds Management
- Built operations from zero: KYC/AML, pre/post-trade monitoring, risk management
- Led SFC inspection cycles
- AI/RPA automation: UiPath, PowerAutomate, Claude, ChatGPT
- Co-manages 15 ILAS multi-asset FoF portfolios
- Manages HNW discretionary portfolios (HK/US equities & fixed income)
- NO PE experience — honest about this, demo proves understanding

## File Structure
```
src/
  index.html            — Main single-page app (all 5 tabs, inline JS)
  js/ai-chat.js         — AI agent chat engine (dynamic, data-driven)
  js/i18n.js            — EN/ZH bilingual strings
  data/sample-data.json — Fund/LP/portfolio data
bundle.py               — Bundles src/ into single self-contained HTML
test-loop.sh            — Human test loop — run BEFORE every delivery
AMG-AI-Agent-Demo.html  — Bundled output (single file, offline-ready)
.claude/
  agents/               — code-reviewer, security-reviewer, build-error-resolver
  commands/             — code-review, verify
  rules/common/         — coding-style, security, testing, etc.
```

## Quality Gates (MANDATORY)

Every code change MUST pass these gates before delivery:

1. **Code Review** — Run code-reviewer agent on all changed files
2. **Security Review** — Run security-reviewer agent (XSS, injection, secrets)
3. **Bundle** — Run `python bundle.py` — must succeed with no warnings
4. **Human Test Loop** — Run `bash test-loop.sh` — validates bundled HTML structure
5. **Manual Smoke Test** — Open bundled HTML in browser, verify all 5 tabs render

## Anti-Patterns (DO NOT)

- Do NOT deliver bundled HTML without running test-loop.sh first
- Do NOT use `innerHTML` with unsanitized user input — always `escapeHtml()`
- Do NOT mutate state objects directly — use immutable patterns (spread, map)
- Do NOT use regex with `[^}]+` to match nested braces — it WILL break
- Do NOT assume fetch() works in bundled mode — use `typeof sampleData` check
- Do NOT ship blank pages — EVER
