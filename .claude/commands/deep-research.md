---
description: Deep research on any topic. Enforces minimum sources, sub-link following, cross-verification, and self-scoring. Outputs structured .md knowledge files.
---

# Deep Research Command

Rigorous, multi-phase research that prevents lazy single-source summaries. Works for ANY topic.

## Arguments

`$ARGUMENTS` format: `[mode] <topic> [output-path]`

Parse `$ARGUMENTS`:
- **mode**: If `quick` keyword present → quick mode. If `add` keyword present → incremental mode (appends to existing file). Otherwise → deep mode (default).
- **output-path**: Any argument containing `/` or `\` or ending in `.md` → output path. Default: `./research/<topic-slug>.md`
- **topic**: Everything remaining after extracting mode and path.

If no arguments provided, ask the user: "What topic should I research?"

## Mode Comparison

| | Quick | Deep (default) | Add (incremental) |
|--|-------|----------------|-------------------|
| Min sources | 5 | 8+ | 4+ new sources |
| Source tiers required | 2+ Tier 1-2 | 3+ Tier 1-2 | 2+ Tier 1-2 |
| Sub-links | No | Yes (1-2 per page) | Yes |
| Sub-topics | 2-3 | 3-6 | User-specified or auto-detect gaps |
| Parallel agents | No | Yes (model: opus) | Optional |
| Search queries per sub-topic | 1 | 2+ | 2+ |
| Pass score | 7/12 | 9/12 | 9/12 (whole file re-scored) |

## Source Tier System

Every source must be classified:
- **Tier 1** (Official): Official documentation, specifications, regulatory bodies, academic papers, RFCs
- **Tier 2** (Verified Community): Stack Overflow accepted answers, GitHub repos with 100+ stars, established community forums with upvoted answers
- **Tier 3** (General): Blog posts, tutorials, Medium articles, unverified forum posts

**Rule**: At least 3 sources must be Tier 1-2 (deep mode) or 2 (quick mode). Tier 3 alone is never sufficient.

## Domain-Specific Source Hints

Before searching, check if the topic matches known domains and prioritize these sources:

| Domain keywords | Priority sources |
|----------------|-----------------|
| UiPath, RPA, automation | docs.uipath.com, academy.uipath.com, forum.uipath.com, github.com/UiPath |
| SFC, licensing, compliance, HK regulation | sfc.hk, elegislation.gov.hk, hkma.gov.hk, gazette.gov.hk |
| Python | docs.python.org, PyPI, PEPs, realpython.com |
| JavaScript, TypeScript, React, Next.js | developer.mozilla.org, react.dev, nextjs.org, nodejs.org |
| Go, Golang | go.dev, pkg.go.dev, gobyexample.com |
| Firebase, GCP | firebase.google.com/docs, cloud.google.com/docs |
| Finance, fund management | investopedia.com, cfainstitute.org, relevant regulatory body sites |
| PostgreSQL, database | postgresql.org/docs, supabase.com/docs |

If topic doesn't match any domain, proceed with general web search.

---

## PHASE 1: Scope Definition

**STOP-AND-CHECK GATE: Do NOT proceed to Phase 2 until this phase is complete.**

1. Break the topic into **3-6 sub-topics** (2-3 for quick mode)
2. For each sub-topic, define what "thorough coverage" looks like in one sentence
3. Identify likely primary sources using the Domain-Specific Source Hints table above
4. Create a task checklist tracking each sub-topic using TaskCreate

Output a table:

```
RESEARCH SCOPE
==============
Topic: <topic>
Mode:  <deep/quick/add>
Output: <file path>

Sub-topics:
| # | Sub-topic | Thorough = | Primary sources to check |
|---|-----------|------------|--------------------------|
| 1 | ...       | ...        | ...                      |
```

For **add** mode: Read the existing file first, identify gaps or thin sections, and define sub-topics based on what's missing.

---

## PHASE 2: Research Execution

**STOP-AND-CHECK GATE: Do NOT proceed to Phase 3 until ALL sub-topics have been researched with required depth.**

### Parallel Execution (deep mode with 4+ sub-topics)

Launch parallel subagents using the Agent tool (model: opus). Each subagent researches 1-2 sub-topics. Each subagent MUST follow all rules below.

### Sequential Execution (quick mode or <4 sub-topics)

Research sub-topics one at a time.

### Research Rules (MANDATORY — cannot be skipped)

For EACH sub-topic:

1. **Multiple search queries**: Use at least 2 different search queries (deep mode) or 1 (quick mode). Vary the phrasing — don't just rephrase, change the angle.

2. **WebFetch is mandatory**: You MUST WebFetch pages before summarizing them. Search result snippets are NOT sufficient. If you cannot WebFetch a page, mark it as "Access restricted" and do NOT count it toward the source minimum.

3. **Sub-link following (deep mode)**: For each WebFetched page, identify 1-2 critical internal links (e.g., "See also", "Related", detailed sub-pages) and WebFetch those too. Track sub-links followed.

4. **Extract specifics, not generalities**: For each source, extract:
   - Specific facts, numbers, dates, version numbers
   - Real code snippets, configurations, or command examples
   - Step-by-step procedures
   - Gotchas, warnings, edge cases
   - NOT vague summaries like "this is important" or "widely used"

5. **Source tracking**: For every source, record: URL, title, tier (1/2/3), date accessed, and what was extracted from it.

6. **Cross-verification**: If two sources contradict each other on a factual claim, FLAG the contradiction explicitly. Research further to resolve it. Do NOT silently pick one version.

7. **No premature stopping**: Do NOT stop researching a sub-topic after finding one good source. Continue until you have at least 2 sources per sub-topic.

### Anti-Laziness Enforcement

READ THESE RULES. THEY ARE NOT OPTIONAL.

- "I MUST NOT stop researching after finding one good source per sub-topic"
- "I MUST NOT summarize a page I have not WebFetched"
- "I MUST follow at least 1 sub-link per primary source in deep mode"
- "I MUST use at least 2 different search queries per sub-topic in deep mode"
- "If a source references a specific document, standard, or regulation, I MUST attempt to fetch that reference"
- "I MUST NOT fabricate or assume information. If I cannot verify it, I say 'unverified'"
- "I MUST update my task checklist after completing each sub-topic"

---

## PHASE 3: Synthesis & Output

**STOP-AND-CHECK GATE: Before writing, verify that ALL sub-topics have been researched and task checklist is complete.**

### Output Template

Write the file using this exact structure:

```markdown
# Deep Research: <Topic>

**Researched**: <YYYY-MM-DD>
**Mode**: Deep / Quick / Add
**Sources**: <count> unique sources (<count> Tier 1, <count> Tier 2, <count> Tier 3)
**Self-Score**: <X>/12

## Executive Summary
<3-5 sentences. Key findings only. No fluff.>

## Key Findings

### <Sub-topic 1>
<Detailed findings with specific facts, numbers, versions, dates.>

#### Practical Examples
<Real code snippets, configurations, workflows, commands, or data tables.
NOT generic pseudo-code. Real, copy-pasteable examples.>

#### Gotchas & Edge Cases
<Warnings, common mistakes, things that break.>

### <Sub-topic 2>
...

## Contradictions Found
<Any conflicts between sources, with both versions cited. "None found" if clean.>

## Knowledge Gaps
<What I searched for but COULD NOT find reliable information on.
This section is MANDATORY. An empty gaps section means lazy research.
Be honest about what's missing.>

## Actionable Recommendations
<Specific next steps. Not "learn more about X" — actual actions.>

## Sources
| # | Title | URL | Tier | Date Accessed |
|---|-------|-----|------|---------------|
| 1 | ... | ... | 1/2/3 | YYYY-MM-DD |

## Research Metadata
- Search queries used: <numbered list of every query>
- Sub-links followed: <count>
- Pages that could not be accessed: <list or "None">
- Contradictions found: <count>
- Self-score breakdown: <see Phase 4>
```

For **add** mode: Merge new findings into the existing file. Update the date, source count, and re-score. Mark new content with `(Added: <date>)`.

---

## PHASE 4: Self-Scoring

**MANDATORY. Cannot skip. Cannot inflate scores.**

Score the output honestly against this rubric:

| Criterion | Points | How to score |
|-----------|--------|--------------|
| Source count | 0-2 | 0 = <5 sources, 1 = 5-7, 2 = 8+ |
| Source credibility | 0-2 | 0 = all Tier 3, 1 = 1-2 Tier 1-2, 2 = 3+ Tier 1-2 |
| Source diversity | 0-1 | 0 = all same domain, 1 = 3+ different domains |
| Depth (sub-links) | 0-2 | 0 = none followed, 1 = some, 2 = systematically followed |
| Practical examples | 0-2 | 0 = none, 1 = some generic, 2 = real copy-pasteable examples |
| Completeness + gap disclosure | 0-2 | 0 = sub-topics missing, 1 = covered but gaps hidden, 2 = fully covered with honest gap disclosure |
| Recency | 0-1 | 0 = outdated (3+ years), 1 = current (within 1-2 years) |
| **TOTAL** | **12** | |

### Scoring rules:
- **Deep/Add mode**: Must score **9/12 or higher** to pass
- **Quick mode**: Must score **7/12 or higher** to pass

### If score is below threshold:
1. Identify which criteria failed
2. Go back to Phase 2 and research the gaps
3. Re-synthesize and re-score
4. Maximum 2 retry rounds. If still below threshold after 2 retries, save the file WITH a warning banner:

```markdown
> **WARNING**: This research scored <X>/12, below the <threshold>/12 threshold after 2 retry rounds. Gaps remain — see Knowledge Gaps section.
```

Display the score breakdown:

```
SELF-SCORE
==========
Source count:       X/2
Source credibility:  X/2
Source diversity:    X/1
Depth:              X/2
Practical examples: X/2
Completeness+gaps:  X/2
Recency:            X/1
TOTAL:              X/12  [PASS/FAIL]
```

---

## PHASE 5: Save & Report

1. Create the output directory if it doesn't exist (run `mkdir -p <dir>`)
2. Write the .md file to the output path
3. Display the final summary:

```
RESEARCH COMPLETE
=================
Topic:    <topic>
Mode:     <deep/quick/add>
Output:   <file path>
Sources:  <count> (<Tier 1>/<Tier 2>/<Tier 3>)
Score:    <X>/12 [PASS / PASS WITH WARNINGS]
Gaps:     <count> knowledge gaps disclosed
Time:     <approximate duration>

Sub-topics covered:
- [x] <sub-topic 1>
- [x] <sub-topic 2>
...
```

4. Mark all tasks as completed via TaskUpdate
