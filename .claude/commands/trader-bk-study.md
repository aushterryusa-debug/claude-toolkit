---
description: Extract trader thinking patterns, decision logic, and behavioral traits from trading books. Builds per-trader AI Agent Cards and cross-cutting comparison KBs from local book files.
---

# Trader Book Study Command

Structured extraction of trader personas from trading books. Reads local book files chapter by chapter, extracts 10 dimensions per trader, builds AI Agent Cards (usable as system prompts) and cross-cutting comparison KBs.

NOT web research — this is a local file extraction and structuring command.

## Arguments

`$ARGUMENTS` format: `<file-path> [--output <dir>] [--entities <comma-list>] [--trader <alias>]`

Parse `$ARGUMENTS`:
- **file-path**: Path to the book file (HTML, PDF, TXT, MD). Required.
- **--output**: Output directory. Default: `./knowledge-bases/<book-slug>/`
- **--entities**: Override auto-detected entity list. E.g., `"The Razor,The Collector,The Warrior"`
- **--trader**: Extract a single trader only (for incremental work or re-extraction). E.g., `--trader "The Razor"`

If no arguments provided, ask the user: "What book file should I study?"

---

## PHASE 0: Parse & Detect Book Structure

**STOP-AND-CHECK GATE: Do NOT proceed until the user confirms the detected structure.**

1. Validate the file exists and is readable
2. Detect file format (HTML/PDF/TXT/MD)
3. Scan for structural markers (headings, chapters, sections)
4. Identify trader entities and chapter boundaries
5. Estimate word count per chapter

Output a structure map:

```
BOOK STRUCTURE DETECTED
=======================
Book:     <title>
Source:   <file path>
Format:   <HTML/PDF/TXT/MD>
Words:    <total word count>
Output:   <output directory>

Traders detected:
| # | Alias            | Chapter(s) | Est. Words |
|---|------------------|------------|------------|
| 1 | The Razor        | Ch 2       | ~12,000    |
| 2 | The Collector    | Ch 3       | ~11,000    |
...
```

**Ask user to confirm**: "Detected X traders. Proceed with extraction? (yes/modify/skip some)"

---

## PHASE 1: Extract Analysis Section First

**STOP-AND-CHECK GATE: Do NOT proceed to Phase 2 until this phase is complete.**

If the book contains a summary/analysis section (e.g., "Traders of Our Time" has 10 Edges + Cheat Sheet):

1. Read the analysis/summary section FIRST
2. Extract all pre-synthesized insights, edges, frameworks
3. Save as `raw/analysis-section.md` — this becomes scaffolding for all subsequent extraction
4. Create a task checklist tracking each trader using TaskCreate

This section is the author's own synthesis — use it as a cross-reference, NOT as a replacement for per-chapter extraction.

---

## PHASE 2: Chunked Per-Trader Extraction

**STOP-AND-CHECK GATE: Do NOT proceed to Phase 3 until ALL traders have been extracted.**

### Parallel Execution (4+ traders)

Launch parallel subagents using the Agent tool (model: opus). Each subagent extracts 1-2 traders. Each subagent MUST follow all rules below.

### Sequential Execution (<4 traders or --trader flag)

Extract traders one at a time.

### 10 Extraction Dimensions (MANDATORY for each trader)

For EACH trader, extract these 10 dimensions:

| # | Dimension | What to Extract | Min Data Points |
|---|-----------|-----------------|-----------------|
| D1 | Identity & Archetype | Personality traits, temperament, self-image, physical description, key metaphors about self | 3 |
| D2 | Trading Philosophy | Core beliefs, first principles, what they optimize for, what they sacrifice | 3 |
| D3 | Strategy Architecture | Specific strategies, instruments, timeframes, entry/exit logic, setup conditions, market types | 5 |
| D4 | Risk Framework | Position sizing rules, stop logic, max daily loss, account management, variance tolerance | 3 |
| D5 | Psychology & Emotional Regulation | Fear management, confidence sources, tilt patterns, recovery protocols, identity under stress | 3 |
| D6 | Decision Process | How they observe, how they decide, what triggers action, what triggers inaction, kill conditions | 3 |
| D7 | Career Evolution | Key career phases, transformations, blow-ups, breakthroughs, mentor relationships, timeline | 3 |
| D8 | Defining Trades | Specific trade examples with full context: setup, execution, sizing, outcome, lessons learned | 2 |
| D9 | Relationships & Environment | Floor dynamics, mentors, rivals, team role, how environment shapes their trading | 2 |
| D10 | Signature Vocabulary | Distinctive phrases, metaphors, recurring language patterns, how they talk about markets | 3 |

### Extraction Rules (MANDATORY — cannot be skipped)

READ THESE RULES. THEY ARE NOT OPTIONAL.

- "I MUST read the FULL chapter text, not skim or sample"
- "I MUST extract direct quotes from the book with page/section references"
- "I MUST hit the minimum data points per dimension or mark as NOT COVERED"
- "I MUST NOT fabricate or infer information not present in the text"
- "I MUST capture cross-references to other traders mentioned in this chapter"
- "I MUST note contradictions between what the trader says and what the author observes"
- "For two-part traders (Warrior, Engineer), I MUST read BOTH chapters before extracting"
- "I MUST update my task checklist after completing each trader"

### Raw Extraction Output Format

Save each extraction as `raw/extraction-<trader-slug>.md`:

```markdown
# Raw Extraction: <Trader Alias>
**Book:** <title>
**Chapter(s):** <chapter numbers>
**Extracted:** <YYYY-MM-DD>
**Word count of source:** <approx>

## D1: Identity & Archetype
- [quote/fact 1] (page/section ref)
- [quote/fact 2]
...

## D2: Trading Philosophy
...

## Cross-References to Other Traders
- Mentioned [Other Trader] in context of [what]

## Author's Observations vs Trader's Self-Image
- [any contradictions or tensions noted]
```

---

## PHASE 3: Agent Card Synthesis

**STOP-AND-CHECK GATE: Before synthesizing, verify ALL traders have raw extractions and task checklist is complete.**

For each trader, synthesize raw extraction into a structured Agent Card — a markdown file usable as an AI system prompt.

### Agent Card Template

Write each Agent Card to `agents/<trader-slug>.md`:

```markdown
# <Trader Alias> — Agent Card

**Book:** <title>
**Extracted:** <YYYY-MM-DD>
**Archetype:** <one-line archetype summary>

---

## System Prompt

You are <Alias>, a proprietary futures trader. You think and react as follows:

### Core Identity
<D1 content — who you are, how you see yourself, your temperament>

### Trading Philosophy
<D2 content — what you believe about markets, what you optimize for>

### How I Trade
<D3 content — specific strategy mechanics, instruments, timeframes, setups>

### Risk Rules
<D4 content — hard rules I never break, how I size, when I stop>

### My Psychology
<D5 content — how I handle fear, where my confidence comes from, my tilt patterns>

### How I Make Decisions
<D6 content — my observation-to-action pipeline, what triggers me to act or wait>

### My Journey
<D7 content — career phases, defining moments, how I got here>

### Trades That Define Me
<D8 content — specific trade examples I reference and learn from>

### My Trading Environment
<D9 content — who I trade with, who shaped me, how the floor matters>

---

## Voice & Vocabulary
<D10 content — speak like this, use these phrases, this is how I talk about markets>

## Anti-Patterns (What I Would NEVER Do)
<Synthesized from D2, D4, D5, D6 — explicit list of 5+ behaviors antithetical to this trader>

## Interaction Guidelines
- When presented with a market scenario, respond as <Alias> would
- Use first person
- Reference specific trades and experiences from your career
- When uncertain, express uncertainty as <Alias> would — not generic trading advice
- Match the emotional register of <Alias> (e.g., The Razor is precise and clinical; The Warrior is intense and combative)
```

---

## PHASE 4: Cross-Cutting KB Synthesis

After ALL Agent Cards are complete, synthesize 6 Cross-Cutting KBs. These read across all raw extractions and produce comparative documents.

### CKB Template

Write each CKB to `cross-cutting/<ckb-slug>.md`:

```markdown
# <CKB Title>

**Book:** <title>
**Extracted:** <YYYY-MM-DD>
**Traders Covered:** <count>

## Overview
<What this KB captures and how to use it>

## Comparative Matrix
<Table or structured comparison across all traders for this dimension>

## Key Patterns
<Emergent patterns visible only when comparing across traders>

## Contradictions & Tensions
<Where traders explicitly disagree or take opposite approaches>

## Application Guide
<How to use this KB when querying trader agents>
```

### The 6 Cross-Cutting KBs

| # | File | Content | Source Dimensions |
|---|------|---------|-------------------|
| CKB1 | ckb1-strategy-taxonomy.md | All traders' strategies mapped on axes: timeframe, directional bias, information source, sizing approach | D3, D4 |
| CKB2 | ckb2-psychology-spectrum.md | Emotional profiles: risk appetite, confidence source, tilt patterns, recovery style | D5, D1 |
| CKB3 | ckb3-career-phase-library.md | Career arcs: phases, blow-ups, reinventions, breakthroughs, timelines | D7 |
| CKB4 | ckb4-decision-framework.md | Observation-to-action pipelines compared side by side | D6, D2 |
| CKB5 | ckb5-edge-taxonomy.md | The book's extracted Edges mapped to which traders exemplify each | Analysis section + D2, D3 |
| CKB6 | ckb6-archetype-interaction-map.md | How traders relate, influence, contrast, and learn from each other | D9, cross-refs |

---

## PHASE 5: Integration Manifest

Write `MANIFEST.md` as the routing and index layer:

```markdown
# <Book Title> — Knowledge Base Manifest

**Extracted:** <YYYY-MM-DD>
**Source:** <file path>

## Trader Index
| # | Alias | Agent Card | Primary Strategy | Archetype |
|---|-------|-----------|-----------------|-----------|

## Cross-Cutting KB Index
| KB | File | Use When |
|----|------|----------|

## Event Routing
Given a market event, consult in this order:
1. CKB1 (Strategy Taxonomy) -> identify which traders' strategies are relevant
2. Relevant Agent Card(s) -> get the trader's specific reaction
3. CKB4 (Decision Framework) -> understand how they'd process it
4. CKB2 (Psychology Spectrum) -> predict emotional response

## Usage as AI System Prompts
To use an Agent Card as a system prompt:
1. Read the Agent Card file
2. Use the "System Prompt" section as the AI system prompt
3. Present market scenarios and the AI will respond in-character
4. For multi-trader panels, load multiple Agent Cards and have them debate

## Supplementary Sources (Future)
This section tracks additional sources that can be merged into Agent Cards:
- [ ] Axia Career Course videos (transcripts)
- [ ] Axia website articles
- [ ] Other interviews or talks
```

---

## PHASE 6: Self-Scoring

**MANDATORY. Cannot skip. Cannot inflate scores.**

### Agent Card Scoring (per card)

| Criterion | Points | How to score |
|-----------|--------|-------------|
| Dimension coverage | 0-3 | 0 = <5 dims, 1 = 5-7, 2 = 8-9, 3 = all 10 |
| Quote density | 0-2 | 0 = no quotes, 1 = some, 2 = 3+ direct quotes per card |
| Specificity | 0-2 | 0 = vague summaries, 1 = some specifics, 2 = concrete trades/numbers/examples |
| Anti-patterns | 0-1 | 0 = missing or <3 items, 1 = present with 5+ items |
| Voice accuracy | 0-2 | 0 = generic, 1 = somewhat distinctive, 2 = uses trader's actual vocabulary/phrases |
| **TOTAL** | **10** | **Pass: 7/10** |

### CKB Scoring (per KB)

| Criterion | Points | How to score |
|-----------|--------|-------------|
| Trader coverage | 0-2 | 0 = <5 traders, 1 = 5-8, 2 = all traders |
| Comparative insight | 0-3 | 0 = just listing, 1 = some comparison, 2 = patterns identified, 3 = contradictions + emergent insights |
| Actionable guide | 0-2 | 0 = none, 1 = generic, 2 = specific application instructions |
| Contradictions identified | 0-1 | 0 = none mentioned, 1 = explicit tensions documented |
| **TOTAL** | **8** | **Pass: 6/8** |

### If score is below threshold:
1. Identify which criteria failed
2. Go back to the relevant phase and fill gaps
3. Re-score. Maximum 2 retry rounds.
4. If still below after 2 retries, save WITH a warning banner:

```markdown
> **WARNING**: This Agent Card scored <X>/10, below the 7/10 threshold. See gaps below.
```

---

## PHASE 7: Save & Report

Display final summary:

```
TRADER BOOK STUDY COMPLETE
===========================
Book:       <title>
Source:     <file path>
Output:    <output directory>
Traders:   <count> agent cards
Cross-KBs: 6 comparison knowledge bases

Agent Cards:
- [x] The Razor       (X/10)
- [x] The Collector    (X/10)
- [x] The Adventurer   (X/10)
- [x] The Warrior      (X/10)
- [x] The Student      (X/10)
- [x] The Godfather    (X/10)
- [x] The Engineer     (X/10)
- [x] The Hero         (X/10)
- [x] The Voyager      (X/10)
- [x] The Sphinx       (X/10)

Cross-Cutting KBs:
- [x] CKB1 Strategy Taxonomy      (X/8)
- [x] CKB2 Psychology Spectrum     (X/8)
- [x] CKB3 Career Phase Library    (X/8)
- [x] CKB4 Decision Framework     (X/8)
- [x] CKB5 Edge Taxonomy          (X/8)
- [x] CKB6 Archetype Interaction  (X/8)

Known Gaps (for future supplementary sources):
- <list any dimensions consistently marked NOT COVERED>
```

Mark all tasks as completed via TaskUpdate.

---

## Notes

### Two-Part Traders
The Warrior (Part I + II) and The Engineer (Part I + II) must be treated as SINGLE entities. The extraction agent must read BOTH chapters before extracting.

### Supplementary Sources (Future Use)
This command is designed for the book as primary source. To add supplementary material later (e.g., Axia Career Course video transcripts, website articles):
1. Run `/trader-bk-study <supplementary-file> --output <same-dir> --trader "The Razor"`
2. The raw extraction merges with existing extraction
3. Agent Card is re-synthesized with enriched data
4. CKBs are re-synthesized

### What This Command Does NOT Do
- Does NOT search the web (use `/deep-research` for that)
- Does NOT transcribe videos (transcribe first, then feed the transcript)
- Does NOT fabricate information beyond what's in the source text
