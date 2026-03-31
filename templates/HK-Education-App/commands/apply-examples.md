---
description: Browse and apply patterns, skills, commands, agents, and rules from the everything-claude-code repository into this project. Adapts examples to fit HK Education App conventions.
---

# /apply-examples — Import Patterns from everything-claude-code

Browse the everything-claude-code repository and apply useful patterns, skills, commands, agents, hooks, or rules to this project.

## Usage

```
/apply-examples                          # Interactive — browse and pick
/apply-examples <category>               # Browse specific category
/apply-examples <category> <name>        # Apply specific item
```

## Categories

$ARGUMENTS

| Category | Source Path | Description |
|----------|-----------|-------------|
| `skills` | `/home/user/everything-claude-code/skills/` | 51 skills (frontend, backend, security, testing, etc.) |
| `commands` | `/home/user/everything-claude-code/commands/` | 33 commands (build-fix, orchestrate, tdd, etc.) |
| `agents` | `/home/user/everything-claude-code/.agents/skills/` | 11 agent definitions |
| `rules` | `/home/user/everything-claude-code/rules/` | Coding standards, patterns |
| `hooks` | `/home/user/everything-claude-code/hooks/` | Pre/Post tool hooks |
| `all` | (all above) | Browse everything |

---

## Workflow

### Step 1: Discover

Read the source directory for the requested category:

```
# If no category specified, list all categories with counts:
skills/  → 51 items
commands/ → 33 items
agents/  → 11 items
rules/   → varies
hooks/   → varies

# If category specified, list items with descriptions:
skills/frontend-patterns  → React, Next.js, state management patterns
skills/tdd-workflow       → Test-driven development workflow
skills/search-first       → Research-before-coding workflow
...
```

### Step 2: Evaluate

For each candidate, assess fit for this project:

| Factor | Check |
|--------|-------|
| **Tech match** | Does it apply to Next.js 16 / TypeScript / Tailwind / React? |
| **Domain fit** | Is it useful for a static bilingual education app? |
| **Overlap** | Do we already have something similar in `.claude/`? |
| **Complexity** | Is it worth the added configuration? |

Score each: `HIGH FIT` / `MEDIUM FIT` / `LOW FIT` / `NO FIT`

### Step 3: Adapt

When applying an example, **always adapt it** to this project's conventions:

1. **Replace generic references** with HK Education App specifics:
   - `npm run build` → already correct
   - `pytest` → not applicable (no Python)
   - `market`, `user`, etc. → replace with `school`, `deadline`, `phase`

2. **Add bilingual context** where relevant:
   - Content patterns should mention EN + ZH requirement
   - Component patterns should show `title`/`titleZh` convention

3. **Respect project structure**:
   - Commands → `.claude/commands/`
   - Skills → `.claude/skills/`
   - Agents → `.claude/agents/`
   - Rules → `.claude/rules/`
   - Hooks → `.claude/settings.json` + `scripts/hooks/`

4. **Strip irrelevant parts**:
   - Remove Python/Go/Java/Django/Spring references
   - Remove API/database patterns (we use static data)
   - Remove deployment/CI patterns unless requested

### Step 4: Apply

1. Read the source file from everything-claude-code
2. Adapt content per Step 3 rules
3. Write adapted file to appropriate `.claude/` location
4. If it's a hook, update `.claude/settings.json`
5. Report what was applied and what was changed

### Step 5: Verify

After applying:
- If it's a hook → test it triggers correctly
- If it's a command → confirm it appears in available commands
- If it's a skill → confirm content is project-relevant
- If it's a rule → check it doesn't conflict with existing rules

---

## Recommended Examples for This Project

### High Priority (apply these first)

| Source | Target | Why |
|--------|--------|-----|
| `skills/frontend-patterns` | `.claude/skills/frontend-patterns/SKILL.md` | React component patterns, hooks, performance |
| `skills/verification-loop` | `.claude/skills/verification/SKILL.md` | Systematic verification after changes |
| `skills/search-first` | `.claude/skills/search-first/SKILL.md` | Research before building new features |
| `commands/build-fix` | `.claude/commands/build-fix.md` | Incremental build error fixing |
| `commands/tdd` | `.claude/commands/tdd.md` | Test-driven development workflow |
| `commands/refactor-clean` | `.claude/commands/refactor-clean.md` | Safe refactoring with verification |

### Medium Priority

| Source | Target | Why |
|--------|--------|-----|
| `skills/coding-standards` | `.claude/skills/coding-standards/SKILL.md` | TypeScript coding standards |
| `skills/e2e-testing` | `.claude/skills/e2e-testing/SKILL.md` | End-to-end testing patterns |
| `commands/checkpoint` | `.claude/commands/checkpoint.md` | Save progress checkpoints |
| `commands/update-docs` | `.claude/commands/update-docs.md` | Keep docs in sync with code |
| `skills/strategic-compact` | `.claude/skills/strategic-compact/SKILL.md` | Better context management |

### Low Priority / Skip

| Source | Reason to skip |
|--------|---------------|
| `skills/django-*` | Python/Django — not applicable |
| `skills/golang-*` | Go — not applicable |
| `skills/springboot-*` | Java/Spring — not applicable |
| `skills/swift-*` | Swift — not applicable |
| `skills/cpp-*` | C++ — not applicable |
| `skills/clickhouse-io` | Database — not applicable |
| `skills/database-migrations` | Database — not applicable |
| `commands/go-*` | Go — not applicable |
| `commands/python-review` | Python — not applicable |
| `commands/pm2` | Process manager — not applicable for static site |

---

## Example: Applying frontend-patterns

```
/apply-examples skills frontend-patterns
```

Would:
1. Read `/home/user/everything-claude-code/skills/frontend-patterns/SKILL.md`
2. Adapt: Remove generic market/API examples, add HK education context
3. Add Next.js 16 App Router specifics (Server Components, `"use client"`, `params` as Promise)
4. Add bilingual component conventions
5. Write to `.claude/skills/frontend-patterns/SKILL.md`
6. Report changes

## Example: Applying all high-priority items

```
/apply-examples all --priority high
```

Would iterate through the "High Priority" table above, applying each adapted item.

---

## Adaptation Template

When adapting any example, use this mental template:

```
ORIGINAL: [everything-claude-code version]
├── Generic language/framework → Next.js 16 + TypeScript 5.9 + Tailwind 4.2
├── Generic data patterns     → Static TypeScript data layer (no APIs)
├── Generic component names   → School, Deadline, Phase, Document
├── Generic content           → Bilingual EN + ZH with Zh suffix convention
├── Generic deployment        → Static export / Vercel
└── ADAPTED: [HK Education App version]
```

## Anti-patterns

- **Don't copy verbatim** — always adapt to project conventions
- **Don't add Python/Go/Java patterns** — this is a TypeScript-only project
- **Don't add API/database patterns** — this is a static site
- **Don't duplicate existing tools** — check `.claude/` before adding
- **Don't add all 51 skills** — only add what's actually useful
