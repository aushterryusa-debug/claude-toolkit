---
description: Restate requirements, assess risks, and create step-by-step implementation plan. WAIT for user CONFIRM before touching any code.
---

# Plan Command

This command invokes the **planner** agent to create a comprehensive implementation plan before writing any code.

## What This Command Does

1. **Restate Requirements** - Clarify what needs to be built
2. **Map to Components** - Identify which parts of AMG-AI-Agent.html are affected:
   - FUND_DATA (embedded data)
   - PE_TOOLS (13 tool implementations)
   - TOOL_DECLARATIONS (Gemini function calling schemas)
   - AGENT_LANG (bilingual strings)
   - SYSTEM_PROMPT (agent persona)
   - UI (HTML structure, CSS)
   - PDF (jsPDF templates)
3. **Identify Risks** - PE accuracy, i18n completeness, XSS, CDN deps
4. **Create Step Plan** - Break down implementation into phases
5. **Wait for Confirmation** - MUST receive user approval before proceeding

## When to Use

Use `/plan` when:
- Adding new PE tools (beyond current 13)
- Implementing or modifying bilingual support
- Adding PDF generation templates
- Making changes to waterfall/financial calculations
- Changing the agent architecture
- Requirements are unclear or ambiguous

## How It Works

The planner agent will:

1. **Analyze the request** and restate requirements in clear terms
2. **Map to affected sections** of AMG-AI-Agent.html
3. **Break down into phases** with specific, actionable steps
4. **Check PE accuracy** — flag if financial calculations are involved
5. **Check i18n impact** — list new strings needed in both EN and ZH
6. **Assess risks** and potential blockers
7. **Present the plan** and WAIT for your explicit confirmation

**CRITICAL**: The planner agent will **NOT** write any code until you explicitly confirm.

## Integration with Other Commands

After planning:
- Use `/build-fix` if build errors occur during implementation
- Use `/code-review` to review completed implementation (13 tools, security, PE accuracy, bilingual)
- Use `/verify` to run full verification (HTML, tools, security, PE data, bilingual, PDF)
