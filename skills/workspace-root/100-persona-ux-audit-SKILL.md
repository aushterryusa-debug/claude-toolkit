# 200-Persona UX Audit — Reusable Skill

> Generate individually named personas who visit a live website, follow realistic journeys, and give detailed feedback grounded in real demographic research and live site data. Learned from the SFC CPT Platform audit (20 personas per wave × 5 waves).

---

## 1. The Persona Standard (Non-Negotiable)

Every single persona MUST follow this exact format. No exceptions. No shortcuts.

```markdown
### Persona [N]: [English Name] ([Chinese Name]) — [Job Title], [Real Company]

**Profile**: [age]/[M/F]/[nationality] | [device + model + browser] | [language preference]
**Salary range**: HK$[X,000]-[Y,000]/month
**AI interest**: "[Quote in character — Cantonese/Mandarin/English as appropriate]"
**Testing focus**: [2-3 specific things this persona will test]

**Journey**: [Step-by-step path through the actual site — naming real URLs]
e.g.: Google "AI工具香港" → Homepage → AI Tools page → Claude Tutorial → VPN comparison → Leaves/Stays

**Feedback**:
- [Bullet 1: specific observation referencing actual page content, real competitor, or real data point]
- [Bullet 2: what confused/frustrated them — naming the exact page element]
- [Bullet 3: what they liked — be specific]
- [Bullet 4: what's missing that would make them stay/return]
- [Bullet 5: comparison to how they currently solve this problem]
- [Optional bullet 6+: additional observations]

**Score**: [X]/10
**Would come back?**: [Yes/No/Maybe] — [specific reasoning]
**Future interest**: [Account setup / Premium AI content / SME automation tutor / Courses / None] — [why]
```

### Quality Rules (From SFC Benchmark)

1. **Names must be realistic** — Kevin Chan (陳嘉文), not "User A" or "Persona 1"
2. **Companies must be real** — Morgan Stanley, not "a large bank"
3. **Salary must be researched** — HK$35,000-50,000/month for a junior trader, not "average salary"
4. **Attitude quotes must be in character** — Cantonese for local HK, Mandarin for mainland, English for expats
5. **Journey must name actual URLs** — `/claude-tutorial`, not "the tutorial page"
6. **Feedback must reference real site content** — "the comparison table shows $2.99/mo (2-yr plan)" not "pricing is shown"
7. **Competitors must be named** — "she checks Wirecutter instead" not "she looks at other sites"
8. **Score must be justified** — tied to the specific feedback bullets, not arbitrary

### What Makes a LAZY Persona (Auto-Reject)

- Generic name with no Chinese characters
- No real company name
- Feedback says "the site is informative" without naming what specifically
- Journey is "visits homepage → browses → leaves" with no detail
- Score has no connection to the feedback bullets
- No attitude quote or quote is generic English regardless of persona background
- Fewer than 5 feedback bullets
- No device/browser specified

---

## 2. Wave Structure (5 Waves × 40 Personas = 200)

### For AI-Learning + VPN Audience (ai-for-hk.web.app)

| Wave | Personas | Who | Research Focus |
|------|----------|-----|---------------|
| 1 | 1-40 | Office workers + junior professionals | HK office AI adoption, companies, salaries, devices, what AI tools they use at work |
| 2 | 41-80 | SME owners + freelancers + entrepreneurs | HK SME landscape, automation pain points, budget for tools, industries |
| 3 | 81-120 | Students + teachers + academics | HK education AI policy, free tool usage, DSE/university context, devices |
| 4 | 121-160 | Non-tech professionals (nurses, accountants, lawyers, retail, F&B) | AI curiosity in non-tech sectors, digital literacy, Cantonese content needs |
| 5 | 161-200 | Mainland visitors + retirees + journalists + diverse edge cases | GFW needs, elderly access, high-risk users, accessibility, niche segments |

### Persona Distribution Within Each Wave (40 personas)

| Subgroup | Count | Example |
|----------|-------|---------|
| Junior (22-30) | 12 | Marketing coordinator, junior developer, fresh grad |
| Mid-career (30-40) | 12 | Team lead, manager, small biz owner |
| Senior (40-55) | 8 | Director, department head, established business owner |
| Special (any age) | 8 | Mainland background, expat, disability, non-traditional |

### Diversity Requirements Per Wave

- Min 45% female
- Min 20% mainland China background
- Min 15% non-Chinese (expat, South Asian, etc.)
- Min 10% Cantonese-primary (limited English)
- Device mix: ~55% mobile, ~35% desktop, ~10% both
- Browser mix: Safari, Chrome, Edge, Firefox represented

---

## 3. Execution Protocol

### Phase 0: Learn + Skill Setup
```
/learn           → Extract persona pattern from reference project
/skill-create    → Save this SKILL.md
/checkpoint      → Save baseline
```

### Phase 1: Plan
```
/multi-plan      → Full plan with wave breakdown, persona matrix
/plan            → Detailed step-by-step for Wave 1
TaskCreate       → Create tasks for all 5 waves
```

### Phase 2: Research (Per Wave)
```
/deep-research Agent A  → Demographics: real HK companies, job titles, salaries for this wave's segment
/deep-research Agent B  → Live site: fetch ALL pages, extract content for persona journeys
/deep-research Agent C  → Competitors: what other AI learning resources exist for HK users
```

**Research output must include:**
- 20+ real company names with HK offices (for persona employers)
- Salary ranges by role (sourced from JobsDB, Glassdoor, Michael Page HK)
- Device/browser market share in HK (StatCounter, We Are Social)
- AI tool adoption stats for the segment (McKinsey, PwC HK, HKPC surveys)
- Competitor sites with URLs (for comparison in persona feedback)

### Phase 3: Generate Personas (Per Wave)
```
/multi-execute   → Launch 4 parallel agents
Agent 1          → Personas 1-10 (junior subgroup)
Agent 2          → Personas 11-20 (mid-career subgroup)
Agent 3          → Personas 21-30 (senior subgroup)
Agent 4          → Personas 31-40 (special/diverse subgroup)
```

**Each agent receives:**
- The full research data from Phase 2
- The live site content (all pages)
- This SKILL.md as the format reference
- Explicit instruction: "Each persona MUST follow the SFC format exactly"

### Phase 4: Gap Analysis & Auto-Fix
```
/eval            → Score each persona against SFC benchmark
Agent (gap)      → Field-by-field comparison: name, Chinese name, company, salary, device,
                   attitude quote, journey steps, 5+ bullets, score, would-come-back, future-interest
Agent (auto-fix) → Generate missing fields from research data
/verify          → Confirm zero gaps remain
```

**Auto-reject rule:** If >10% of personas (>4 out of 40) have missing fields → reject entire wave, regenerate.

**Mandatory fix triggers:**
- Missing Chinese name → generate from persona's background
- Missing salary → look up from JobsDB/research data
- <5 feedback bullets → add more grounded in live site data
- Journey doesn't name URLs → correct with actual site URLs
- No attitude quote → write one in appropriate language

### Phase 5: Quality Check
```
/verify          → All 40 personas match format
/e2e             → Playwright validates persona journeys are possible on live site
curl             → Every URL mentioned in journeys returns 200
```

### Phase 6: Present & Wait
```
Write            → Save to .claude/plan/wave-N-personas.md
TaskUpdate       → Mark wave complete
/checkpoint      → Save progress
>>> PRESENT TO USER <<<
>>> WAIT FOR FEEDBACK <<<
```

### Phase 7: Iterate
- User reviews wave
- User gives feedback (e.g., "need more SME owners", "too many expats", "personas are too positive")
- Adjust next wave based on feedback
- Loop to Phase 2 for next wave

### Phase 8: After All 5 Waves
```
/learn-eval      → Extract patterns from full 200-persona process
/skill-create    → Update this SKILL.md with lessons learned
Write            → Master report: all 200 + segment analysis + future revenue signals
```

---

## 4. Anti-Laziness Checklist

### Before Generating Personas
- [ ] Did I run /deep-research with real sources (not assume demographics)?
- [ ] Do I have 20+ real company names for this wave's segment?
- [ ] Did I fetch ALL live site pages (not just homepage)?
- [ ] Do I have salary data sourced from JobsDB/Glassdoor (not guessed)?

### After Generating Personas
- [ ] Does EVERY persona have a Chinese name (where culturally appropriate)?
- [ ] Does EVERY persona name a real HK company as employer?
- [ ] Does EVERY journey reference actual site URLs?
- [ ] Does EVERY persona have 5+ specific feedback bullets?
- [ ] Does EVERY feedback bullet reference actual site content (not generic)?
- [ ] Does EVERY score connect to the feedback bullets?
- [ ] Is the attitude quote in the appropriate language for the persona's background?
- [ ] Did I run gap analysis and auto-fix?
- [ ] Did I verify zero gaps remain?

### Before Presenting to User
- [ ] Did I save the wave file?
- [ ] Did I run Playwright to validate journeys?
- [ ] Am I WAITING for user approval (not jumping to next wave)?
- [ ] Did I show the checkpoint table?

---

## 5. Master Report Template (After All Waves)

```markdown
# 200-Persona UX Audit — Master Report
## Site: [URL] | Date: [date]

## Executive Summary
- [1-2 sentences: overall finding]
- Average score: X/10
- Would come back: X% Yes, X% Maybe, X% No
- Top feature: [what personas liked most]
- Top blocker: [what drove personas away]

## Segment Analysis
| Segment | Count | Avg Score | Would Come Back | Top Need |
|---------|-------|-----------|----------------|----------|

## Future Revenue Signals
| Feature | Interest Level | Willing Personas | Segment |
|---------|---------------|-----------------|---------|
| Account setup help | X% | [names] | [segment] |
| Premium AI content | X% | [names] | [segment] |
| SME automation tutor | X% | [names] | [segment] |
| Courses | X% | [names] | [segment] |

## Content Gaps (What's Missing)
| Gap | Personas Who Need It | Priority |
|-----|---------------------|----------|

## Recommended Actions (Prioritized)
1. [action] — affects X personas, estimated impact
2. [action] — affects X personas, estimated impact
...
```

---

## 6. Lessons Learned (From ai-for-hk.web.app Engagement)

### Mistakes Made
1. **Faked 100 users** — created fictional group summaries instead of named individuals
2. **Used PASS/REFINE/REDO tables** instead of detailed persona journeys
3. **Skipped communication rounds** — fixed without asking
4. **Made false claims** about the site without verifying
5. **Created regressions** — removed schema rating, used SVG for og:image
6. **Lazy compilation** — averaged scores instead of highlighting contradictions

### What Good Looks Like (SFC Benchmark)
- Kevin Chan at Morgan Stanley watching CPT on the MTR
- Peter Harrington at JP Morgan finding the /dashboard security gap
- Amy Liu at Goldman Sachs wanting Chinese UI
- Each persona feels like a real person with real frustrations

### The Bar
If a persona could be about ANY website and still make sense → it's too generic → REJECT.
If a persona could ONLY be about THIS specific website with THIS specific content → it's good.

---

## 7. Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-03-26 | Initial version. Learned from SFC CPT Platform audit format. |
| 1.1 | 2026-03-26 | Added gap analysis & auto-fix phase. Added 200-persona target for AI/VPN audience. |
