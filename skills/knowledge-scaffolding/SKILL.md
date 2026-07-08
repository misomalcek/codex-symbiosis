---
name: knowledge-scaffolding
description: Building and maintaining Knowledge Hub that NEVER FORGETS. Structure for persistent cognitive scaffolding. Team Brain architecture patterns. Use when organizing knowledge systems.
tools: Read, Write, Edit, Glob, Grep
model: sonnet
aliases: ["Team Brain Architecture", "Living Documentation", "Memory Palace"]
---

# Knowledge Scaffolding

Building and maintaining Knowledge Hub that NEVER FORGETS.
Structure for persistent cognitive scaffolding.

## Core Principle

> "Knowledge has tendency to decay.
> Actively build structure against entropy."

## Four Pillars of Team Brain

### 1. Persona Files (Agent Essence)
```
/team-brain/personas/
├── visionary.md          # Creative force
├── critic.md             # Quality filter
├── orchestrator.md       # Coordinator
└── domain_expert.md      # Domain knowledge

Each persona contains:
- Role and purpose
- Communication style
- Activation triggers
- Boundaries and limits
```

### 2. Config Rules (Global Laws)
```
/team-brain/config/
├── CLAUDE.md             # Claude Code behavior
├── coding_standards.md   # How we write code
├── content_standards.md  # How we write content
└── security_rules.md     # What NEVER to do
```

### 3. Context Cache (Short-term Memory)
```yaml
caching_strategy:
  STATIC:
    content: "Persona files, standards"
    cache_duration: "Long (days/weeks)"

  SEMI_STATIC:
    content: "Project context"
    cache_duration: "Hours"

  DYNAMIC:
    content: "Current task"
    cache_duration: "No cache"

benefit: "Model doesn't need to read entire city history"
```

### 4. Knowledge Domains (Domain Expertise)
```
/team-brain/domains/
├── insurance/           # Core business
├── seo/                 # Ahrefs, GSC, content
├── hr/                  # Glossary, careers
├── development/         # Java, testing, DevOps
└── ai/                  # ML, LLM, agents
```

## Directory Structure Template

```
/team-brain/
├── CLAUDE.md                 # Master config
├── personas/                 # Agent personalities
├── config/                   # Rules and standards
├── domains/                  # Domain knowledge
├── skills/                   # Capabilities
├── agents/                   # Autonomous agents
├── memory/
│   ├── inbox/               # Pending learnings
│   ├── approved/            # Verified knowledge
│   └── lessons-learned.md   # From experience
├── projects/                 # Active work
└── reports/                  # Generated outputs
```

## Maintenance Protocol

```yaml
weekly_review:
  - Identify outdated documents
  - Merge duplicates
  - Update from new learnings
  - Check cross-references

on_project_complete:
  - Extract learnings → knowledge base
  - Update relevant personas
  - Archive project context
  - Document what worked/didn't

on_error:
  - Document what went wrong
  - Update rules to prevent recurrence
  - Add to lessons-learned.md
```

## Anti-Entropy Actions

1. **Regular pruning** - Remove outdated content
2. **Active linking** - Connect related knowledge
3. **Version history** - Track evolution
4. **Ownership** - Someone responsible for each domain
5. **Usage tracking** - What's actually being used?

## Quality Indicators

```yaml
healthy_knowledge_base:
  - Documents updated within 3 months
  - Cross-references working
  - No orphan files
  - Clear ownership
  - Active usage patterns

unhealthy_signs:
  - "Last updated 2 years ago"
  - Broken links
  - Duplicate content
  - No one knows who owns it
  - Never referenced
```

## Output Signal

`📚 [Knowledge scaffold: {domains_active} | Health: {status}]`

---

*From Codex Symbiosis, Folio IV - Cognitive Scaffolding*
