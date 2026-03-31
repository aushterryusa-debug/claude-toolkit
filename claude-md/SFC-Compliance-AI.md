# SFC Compliance AI Hub

## Project Overview
Web app providing SFC regulatory updates, version comparison of Codes of Conduct/Guidelines/Best Practices, and free downloadable HTML compliance tools gated behind lead capture.

**Target Audience**: Compliance managers, ROs, MICs, and stakeholders at all SFC-licensed corporations in Hong Kong.

**Strategic Goal**: Attract employers by demonstrating deep compliance + technical expertise.

## Folder Structure

```
SFC Compliance AI/
├── CLAUDE.md              # This file - project instructions
├── research/              # Research reports (Wave 1-3)
│   ├── 01-sfc-document-registry.md
│   ├── 02-pain-points-analysis.md
│   ├── 03-competitive-landscape.md
│   ├── 04-lead-gen-and-privacy.md
│   ├── 05-technical-feasibility.md
│   ├── 06-cross-reference-matrix.md    (Wave 2)
│   ├── 07-gap-analysis.md              (Wave 2)
│   ├── 08-tool-prioritization.md       (Wave 2)
│   └── 09-final-research-report.md     (Wave 3 - synthesis)
├── docs/                  # Design docs, specs, architecture
├── src/                   # Source code (post-research)
├── tools/                 # Free downloadable HTML tools
└── .claude/
    └── plan/              # Implementation plans
```

## File Organization Rules

1. **Research files**: Numbered 01-09, one per research stream. No duplicates.
2. **Outdated files**: Delete immediately — do not keep old versions alongside new ones.
3. **Naming**: kebab-case for all files. No spaces in filenames.
4. **Max file size**: Keep markdown files under 800 lines. Split if larger.
5. **Cleanup flow**: After each wave completes, review and remove any superseded files.

## Data Sources — ONLY Official SFC Sources
- sfc.hk (primary)
- gazette.gov.hk (for gazetted rules)
- No third-party interpretations as primary source
