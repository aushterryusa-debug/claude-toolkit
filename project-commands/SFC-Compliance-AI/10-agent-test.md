# /10-agent-test — 10 Virtual AI Agent UX Testing Panel

Simulate 10 diverse users testing the live SFC Compliance AI Hub. Each agent has a unique persona, background, device, and goal. They test the site, report findings, and score the experience.

---

## How It Works

1. Fetch the live site (or localhost) HTML for each key page
2. Each of 10 virtual personas "walks through" the site from their perspective
3. Each persona reports: first impression, task completion, frustrations, suggestions, score (1-10)
4. Aggregate findings into a prioritized fix list

---

## The 10 Personas

| # | Name | Role | Experience | Device | Goal |
|---|------|------|-----------|--------|------|
| 1 | **Sarah Wong** | Junior Compliance Officer | 1 year, first job at a Type 1 broker | Mobile (iPhone) | Find what AML guidelines apply to her firm |
| 2 | **Raymond Chan** | Senior RO (Type 1, 4, 9) | 20 years, runs compliance at mid-size firm | Desktop (Windows) | Check what changed in latest Code of Conduct |
| 3 | **Priya Sharma** | MLRO / AML Officer | 8 years, focused only on AML/CFT | Desktop (Mac) | Download AML risk assessment tool, review AML guideline changes |
| 4 | **David Li** | Legal Counsel | 12 years at a law firm advising LCs | Desktop (Windows) | Research takeover code changes for client advice |
| 5 | **Jenny Chen** | CEO of startup applying for Type 9 | Business background, not technical | Mobile (Android) | Figure out what license she needs, download fit & proper tool |
| 6 | **Michael Yip** | IT/Operations Manager at broker | Technical but knows nothing about compliance | Desktop (Windows) | Boss asked him to "check that compliance website", evaluate tools |
| 7 | **Catherine Ho** | Fund Manager (Type 9 RO) | 15 years in asset management | Tablet (iPad) | Find CPT tracker, check fund manager code changes |
| 8 | **Kevin Tsang** | Compliance Headhunter | Recruits ROs and compliance staff | Mobile (iPhone) | Evaluate site credibility, see if Terry is worth referring to clients |
| 9 | **Amy Lau** | SFC Examiner | Works at SFC, reviewing a firm's inspection readiness | Desktop (Windows) | See what compliance tools firms are using, check accuracy |
| 10 | **Uncle Ming** | Admin Assistant | Non-technical, 55 years old, asked to find info | Desktop (old monitor, large font) | Boss said "go to this website and download the inspection checklist" |

---

## Test Procedure

For each persona, the agent must:

### Step 1: Fetch Pages
Use WebFetch to load these pages from the live site (`https://sfc-compliance-ai.web.app`):
- Homepage `/`
- Their most relevant page (based on goal)
- One tool landing page `/tools/[relevant-tool]`
- One tool HTML file `/tools/[relevant-tool].html`

### Step 2: Persona Walkthrough
As this persona, answer:
1. **First Impression** (3 seconds): What do you see? Is it clear what this site does? Does it look trustworthy/professional?
2. **Navigation**: Can you find what you need? How many clicks?
3. **Task Completion**: Did you achieve your goal? What blocked you?
4. **Content Quality**: Is the information useful, accurate, clear?
5. **Trust Signals**: Would you give your work email? Why/why not?
6. **Frustrations**: What annoyed you or confused you?
7. **Mobile/Accessibility**: (if mobile/tablet/accessibility persona) How does it feel on your device?
8. **Suggestions**: Top 3 things to improve

### Step 3: Score
Rate 1-10 on:
- **Usefulness**: Does this solve my problem?
- **Usability**: Can I figure out how to use it?
- **Trust**: Do I trust this enough to use professionally?
- **Design**: Does it look professional?
- **Overall**: Would I bookmark this?

---

## Output Format

```markdown
# 10-Agent UX Test Report — SFC Compliance AI Hub
Date: {date}
URL: https://sfc-compliance-ai.web.app

## Individual Reports

### Persona 1: Sarah Wong (Junior CO, Mobile)
**Goal**: Find AML guidelines for Type 1 broker
**First Impression**: ...
**Task Completion**: ✅/❌ ...
**Frustrations**: ...
**Suggestions**: 1. ... 2. ... 3. ...
**Scores**: Usefulness X/10 | Usability X/10 | Trust X/10 | Design X/10 | Overall X/10

[... repeat for all 10 ...]

## Aggregate Scores
| Persona | Usefulness | Usability | Trust | Design | Overall |
|---------|-----------|-----------|-------|--------|---------|
| Sarah | X | X | X | X | X |
[...]
| **Average** | **X.X** | **X.X** | **X.X** | **X.X** | **X.X** |

## Priority Fix List (from all personas)

### CRITICAL (blocks task completion)
1. ...

### SHOULD FIX (degrades experience)
1. ...

### NICE TO HAVE (polish)
1. ...

## Top 5 Most Common Complaints
1. ...
```

---

## Execution

Launch 10 parallel subagents (one per persona) using the `live-tester` agent type. Each fetches pages and writes their persona report. Main thread aggregates results.

Save report to `.claude/ux-reports/10-agent-test-{date}.md`
