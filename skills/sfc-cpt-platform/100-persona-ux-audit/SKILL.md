# Skill: 100-Persona Real-Data UX Audit

## Purpose
Run a rigorous, research-grounded UX audit using 100 simulated user personas. Every persona is backed by real industry data, real site crawl findings, and real competitor pricing — zero imagination, zero guessing.

## When to Use
- Before a product launch or marketing push
- After a major feature release to assess readiness
- When expanding into a new market segment
- When the team suspects the product serves only a narrow slice of the addressable market

## Philosophy
> "The v1 20-persona report scored 6.5/10 because it only tested English-fluent power users. The v2 100-persona report scored 3.5/10 because it tested the REAL market. The product didn't get worse — the lens got honest."

---

## Process Overview (5 Phases)

```
Phase 1: Deep Research (4 parallel agents)         → Real data
Phase 2: Live Site Crawl (1 agent)                  → Real findings
Phase 3: Persona Generation (5 parallel agents)     → 100 personas
Phase 4: Full Read & Issue Extraction (6 agents)    → Every issue counted
Phase 5: Fix Plan Synthesis (1 agent)               → Prioritized sprints
```

Total wall-clock time: ~2-3 hours (heavily parallelized)

---

## Phase 1: Deep Research

**Goal**: Gather REAL industry data. No assumptions.

Launch **4 parallel research agents** using WebSearch + WebFetch:

### Agent 1: Industry Demographics
Research the target industry's licensed/registered population:
- Total addressable market size (by license type, role, seniority)
- Demographics: nationality, gender, age distribution
- Real company names by tier (global, regional, local, boutique)
- Common job titles and career paths
- Typical salary ranges by role

**Output**: `docs/{industry}-research.md`

### Agent 2: User Behavior & Device Stats
Research real usage patterns:
- Device split (mobile vs desktop vs tablet) with source
- Browser market share in target geography
- Language preferences with census data
- Internet speed, payment method adoption rates
- Work patterns (hours, commute, WFH rates)

**Output**: Structured stats with sources

### Agent 3: Competitor Analysis & Real Complaints
Research what real users say:
- Forum discussions, reviews, social media posts
- Competitor pricing (exact numbers, not estimates)
- Competitor features (what they have that you don't)
- Industry pain points from surveys/reports
- Regulatory requirements and upcoming changes

**Output**: Sourced findings with URLs

### Agent 4: Live Site Crawl
WebFetch EVERY public page on the deployed site:
- Record exact content (titles, prices, CTAs, form fields)
- Document every error (HTTP status codes, broken features)
- Note what's missing vs what's promised
- Test all API endpoints
- Check auth on protected routes

**Output**: `SITE_CRAWL_REPORT.md`

### Key Rules for Research Phase
- Every stat needs a source (URL, report name, date)
- If a number can't be verified, mark it as "estimated" with reasoning
- Prefer government/regulator reports over blog posts
- Get REAL company names — personas will work at these companies
- Get REAL competitor pricing — personas will compare against these prices

---

## Phase 2: Persona Design

**Goal**: Design 100 personas that mirror the REAL market distribution.

### Distribution Formula
Use the research data to set ratios:

```
Platform Roles:
- 70-75% individual users (mirrors real market)
- 10-15% team managers / compliance officers
- 8-10% organization admins
- 5% internal platform team

Demographics (match real population data):
- Gender ratio from industry stats (e.g., 70/30 M/F)
- Nationality mix from regulator reports
- Age distribution from career stage data
- Device split from StatCounter / similar
- Language preferences from census data

Firm types (match real firm distribution):
- Use REAL company names from research
- Mix of large/medium/small firms
- Include the dominant firms by employee count
```

### Persona Spec Table
Before generating, create a 100-row table:

```markdown
| # | License | Role | Firm (real name) | Nationality | Gender | Age | Device | Special |
```

### Special Coverage (10-15% of personas)
Deliberately include edge cases:
- Elderly / low-tech-literacy users
- Non-dominant language speakers
- Accessibility needs (color blind, vision impaired)
- Price-sensitive / low-income segments
- Pre-license students / career switchers
- Dual-licensed / multi-regulator users
- Consultants / multi-firm managers

---

## Phase 3: Persona Generation

**Goal**: Generate all 100 personas with realistic feedback grounded in real data.

Launch **5 parallel agents**, each generating 20 personas.

### What Each Agent Receives
1. The persona spec table (their 20 rows)
2. Key research stats (industry size, competitor pricing, device data)
3. Live site crawl findings (real bugs, real content, real prices)
4. The output format template

### Persona Format Template
```markdown
### Persona N: [English Name] [Surname] ([Chinese/Local Name]) — [Job Title], [Real Firm]
**Profile**: [Age]/[Gender]/[Nationality] | [License] | [Role] | [Device] | [Language pref]
**Salary range**: [Realistic for role and firm]
**Attitude**: [Quote reflecting real industry sentiment from research]
**Testing focus**: [What they naturally test based on profile]

**Journey**: [Pages visited in realistic order for their goal]

**Feedback**:
- [3-5 observations grounded in REAL site crawl data]
- [At least 1 actual bug from the crawl]
- [At least 1 competitor comparison with real pricing]
- [Language/accessibility/device-specific observation if relevant]

**Score**: [X/10]
**Would pay?**: [Yes/No/Maybe] — [specific reason tied to their profile]
```

### Critical Rules for Generation
- Every feedback point must trace to either: (a) real site crawl data, or (b) real research stats
- Competitor comparisons must use real prices (e.g., "PEAK eCPD at HK$110/hr")
- Salary ranges must be realistic for the role and firm
- Attitudes should reflect real industry sentiment (e.g., "71% box-ticking" from Hubbis survey)
- Each persona must feel like a distinct individual, not a demographic checkbox
- Personas who CAN'T use the site should say so (e.g., Cantonese-only user on English-only site = score 1/10)

### Output Files
Each agent writes to: `docs/ux-audit-personas-{N}-{M}.md`

---

## Phase 4: Full Read & Issue Extraction

**Goal**: Read every persona in full. Count every issue. No skipping.

Launch **5-6 parallel reader agents**, one per persona file.

### What Each Reader Extracts
For EVERY persona:
```
PERSONA N: [Name] — [Title], [Firm]
PROFILE: [full line]
ISSUES FOUND:
- [exact issue description]
SUGGESTIONS:
- [exact suggestion]
SCORE: X/10
WOULD PAY: [exact answer + reason]
```

### At the End of Each Reader
- Complete list of ALL unique issues with citation count
- Average score calculation (show the math)
- Would-pay breakdown (Yes / Maybe / No with counts)

### Why Full Read Matters
- The v1 20-persona report found 34 issues
- The v2 100-persona full-read found 200+ issues
- Summarizing loses the long tail — issues cited by 1-2 personas often reveal critical niche gaps
- Exact quotes from personas make the fix plan more persuasive to stakeholders

---

## Phase 5: Fix Plan Synthesis

**Goal**: Turn 200+ issues into a prioritized, executable implementation plan.

### Deduplication
Merge identical issues across all 5 persona files into a master registry:

```markdown
| ID | Issue | Citations (count) | Severity | Segments Affected |
```

### Severity Tiers
- **CRITICAL** (30+ citations): Blocks revenue from majority of market
- **HIGH** (15-30 citations): Blocks a major segment (enterprise, IA, etc.)
- **MEDIUM** (5-15 citations): Blocks a niche segment or degrades experience
- **LOW** (1-5 citations): Nice-to-have improvement

### Sprint Planning
Group fixes into sprints by dependency and impact:

```
Sprint 1 (Week 1-2):   Security — unblocks enterprise trust
Sprint 2 (Week 3-6):   Localization — unblocks largest market segment
Sprint 3 (Week 3-4):   Core UX — unblocks daily usability (parallel with Sprint 2)
Sprint 4 (Week 5-6):   Market-specific — captures underserved segment
Sprint 5 (Week 7-12):  Enterprise tier — enables B2B revenue
Sprint 6 (Week 13-20): Growth — niche segments + differentiation
```

### For Each Sprint Task
```markdown
#### Task N.M: [Name]
**Files to modify**: [exact paths]
**Pseudo-code**: [implementation sketch]
**Tests to add**: [what to verify]
**Personas unblocked**: [which personas benefit]
```

### Projected Score Impact
Calculate expected score improvement per sprint:
```
| Sprint | Current | After | Delta | Segments |
```

### Output
Save to: `.claude/plan/{project}-fix-plan.md`

---

## Deliverables Checklist

After completion, the project should have:

```
docs/
├── {industry}-research.md              # Phase 1: Demographics + market data
├── ux-audit-personas-1-20.md           # Phase 3: Wave 1
├── ux-audit-personas-21-40.md          # Phase 3: Wave 2
├── ux-audit-personas-41-60.md          # Phase 3: Wave 3
├── ux-audit-personas-61-80.md          # Phase 3: Wave 4
├── ux-audit-personas-81-100.md         # Phase 3: Wave 5
SITE_CRAWL_REPORT.md                    # Phase 1: Live crawl
.claude/plan/
├── 100-persona-ux-audit-v2.md          # Master report (scores, issues, benchmarks)
├── 100-persona-fix-plan.md             # Fix plan (sprints, tasks, files)
```

---

## Lessons Learned (from SFC CPT Platform audit)

### 1. Research First, Generate Second
The 20-persona v1 was generated without research — it scored the platform 6.5/10 because personas were imagined, not researched. The 100-persona v2 was grounded in real data (44,493 SFC licensees, 120,947 IA licensees, 71% box-ticking survey, PEAK at HK$110/hr) — it scored 3.5/10. The product didn't change. The data did.

### 2. Parallel Agents Are Essential
5 waves of 20 personas each, running in parallel, completes in ~5 minutes per wave. Sequential would take 25+ minutes. Same for research (4 agents) and reading (6 agents).

### 3. The Long Tail Matters
Issues cited by only 1-2 personas often reveal critical gaps:
- Persona 90 (travel agent): "I only need 3 hours but there's no minimum-path bundle" → easy revenue capture
- Persona 94 (consultant): "I advise 10+ firms, need multi-org view" → 10x revenue multiplier per account
- Persona 96 (crypto fund): "Only 1 VA course, legislation coming in 2026" → first-mover advantage

### 4. Real Competitor Pricing Changes Everything
Without real pricing data, the platform seemed competitive. With real data: PEAK eCPD charges HK$110/hr vs the platform's HK$250-500/hr. That's a 4-5x gap. No amount of UX polish fixes a 4x pricing disadvantage.

### 5. Enterprise Is Binary — 0% or 100%
Not a single enterprise persona (0/20) said "Yes" to buying. Enterprise sales don't degrade gracefully — missing SSO or auth gaps means 0% conversion, not 50%. Fix security first, then enterprise features.

### 6. Language Is Not a Feature — It's Access
Cantonese-only users scored 0.5-1.5/10 (effectively zero usability). This isn't a "nice-to-have localization" issue — it's a complete access barrier for 88% of the market. The platform accidentally serves only the top ~25% English-fluent segment.

### 7. Test What You Ship
187/187 tests passed. Zero tests covered auth guards. The most critical bug had no test coverage. After every audit, add tests for the top 5 issues found.

---

## Adapting This Process to Other Products

### Replace These Variables
| Variable | SFC CPT Example | Your Product |
|----------|----------------|--------------|
| Regulator/authority | SFC, IA | [Your industry regulator] |
| Licensed population | 170,000 | [Your addressable market] |
| License types | Type 1-10, IA Agent/Broker | [Your user segments] |
| Competitor set | HKSI, PEAK, Kaplan, CPTnow | [Your competitors] |
| Geography | Hong Kong | [Your market] |
| Language split | 88% Cantonese, 58% English | [Your language data] |
| Device split | 57% mobile, 40% desktop | [Your device data] |
| Key survey stat | "71% box-ticking" | [Your industry sentiment] |

### Scale Up or Down
- **50 personas**: 3 waves of ~17. Good for focused single-segment audit.
- **100 personas**: 5 waves of 20. Full market coverage. Recommended.
- **200 personas**: 10 waves of 20. For multi-geography or multi-product audits.

### Minimum Viable Version (if time-constrained)
Skip Phase 4 (full read) and Phase 5 (fix plan synthesis). Just do:
1. Research (4 agents, ~10 min)
2. Site crawl (1 agent, ~5 min)
3. Generate 100 personas (5 agents, ~5 min each)
4. Read the master summary at the top of each file

This gives you 80% of the value in 30% of the time.

---

## Command Reference

```bash
# Full audit (recommended)
# Phase 1: Research + Crawl
Launch 4 research agents + 1 crawl agent in parallel (run_in_background: true)

# Phase 2-3: Design + Generate
Launch 5 persona agents in parallel, each with:
- 20-row persona spec table
- Research data summary
- Site crawl findings
- Output format template

# Phase 4: Full Read
Launch 5-6 reader agents in parallel, one per persona file

# Phase 5: Synthesize
Launch 1 compilation agent to build master report + fix plan
OR write the fix plan directly from reader outputs
```

---

## Lessons Learned v2 (from v3→v4 audit cycle)

### 8. WebFetch Cannot See Client Components — Don't Panic
Client-rendered React components (`"use client"` with `useState`) don't appear in WebFetch/curl output. The v3 audit falsely reported "Chinese UI toggle not visible" and "SSO button missing" — both were working fine for real users with JavaScript. **Always verify client components with Playwright, not WebFetch.**

### 9. Cloud Functions May Not Have Your Env Vars
The `isDemoMode` check (`!supabaseUrl || supabaseUrl.includes("placeholder")`) evaluated to `true` on Firebase Cloud Functions because `.env.local` isn't deployed. This blocked the Free Preview from rendering. **Test features on the actual deployed environment, not just localhost.**

### 10. Student Pricing Without Backend Is a Lie
Adding "HK$250/course" text on a pricing page without implementing a discount mechanism is marketing, not a feature. **If you claim a price, implement the checkout flow.** A contact-based verification flow (email with student ID → get discount code) is an acceptable MVP.

### 11. Playwright Verification Is Non-Negotiable
After v3, we claimed 30+ features were "fixed." Live verification revealed 3 were missing or broken. After adding 17 Playwright tests, we caught: client-rendered components work, Free Preview was blocked by `isDemoMode`, and nav labels were wrong. **Every fix claim needs a browser test before it's counted.**

### 12. Score Inflation Is the Default — Fight It
Every agent naturally inflates scores. Uncle Ho (60yo Cantonese-only) was scored 6/10 after "Chinese UI fix" — but he still has small screen, low tech literacy, no phone support. Honest score: 4-4.5. **Add mandatory self-audit with deflation bias checks.**

### 13. Gap Analysis Must Run After Every Phase
The user caught us skipping gap analysis 3 times:
- Sprint 1: 3 gaps found after user asked "no gaps?"
- v3: Skipped consistency check + gap analysis until called out
- v4: Skipped verification — Free Preview wasn't rendering, student pricing had no backend
**Build gap analysis into the process, don't bolt it on after being caught.**

---

## v4 Process Additions (Add to Phase 3+)

### Phase 3.5: Playwright Verification (NEW — MANDATORY)
After deploying fixes, run browser tests against the LIVE site:
```typescript
// Key tests to always include:
test("Language switcher renders after hydration")
test("SSO button visible on login page")
test("Free Preview visible on course detail")
test("Protected routes redirect to /login")
test("All new pages load (FAQ, blog, etc.)")
```

**Rule: No fix is "done" until Playwright confirms it on the live deployed URL.**

### Phase 5.5: Honest Score Calibration (NEW)
Before publishing scores, verify:
1. Any score jump >+3.0 — is it realistic? Would a real person really jump that much?
2. Any "Would Pay: Yes" from previously blocked personas — what specifically changed?
3. Client-rendered features — were they Playwright-verified or just assumed?
4. Pricing claims — does the checkout actually apply the claimed discount?

---

*Process documented 2026-03-26, updated with v4 learnings.*
*Proven to surface 6x more issues than a 20-persona imagination-based approach.*
*17/17 Playwright tests verify all claimed features work in real browsers.*
