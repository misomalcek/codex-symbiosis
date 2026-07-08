---
name: Entity Engine Pattern
description: Architecture pattern for building AI entity platforms - systems that combine chat interface, knowledge base, modular capabilities, and self-evolving identity into a unified adaptive platform
folio: IX
triggers:
  - building AI platform or product
  - designing enterprise AI system
  - "entity engine", "AI platform architecture"
  - combining chat + knowledge + modules
  - Claween-type system design
signal: "\U0001F451 [Entity Engine - 3-layer adaptive architecture]"
---

# Entity Engine Pattern

## Definition

An Entity Engine is an **AI-first adaptive platform** that combines:
1. A **conversational interface** (Chat) as the primary interaction mode
2. A **collective knowledge base** (Base) as the shared intelligence
3. **Modular capabilities** (Modules) that extend functionality
4. A **self-evolving identity** (Core Prompt) that grows through use
5. An **observation layer** (Look) for transparency and reporting
6. **Guardian agents** that ensure stability, ethics, and quality

Unlike traditional software where AI is bolted on, an Entity Engine is **AI-native**: the intelligence IS the platform, not a feature of it.

## 3-Layer Architecture

```
L1: SYSTEM CORE (stable, always present)
├── Chat Interface (primary UI)
├── Knowledge Base (collective intelligence)
├── Reporting/Look (observation layer)
├── Core Prompt Engine (identity)
│   ├── System Prompt (admin-configurable)
│   └── Core Prompt (self-evolving, protected)
├── Guardian Agents (stability/ethics)
└── Auth + Admin

L2: MODULES (flexible, pluggable)
├── Domain-specific capabilities
├── Module Registry (install/activate/deactivate)
├── Inter-module communication
└── Module state and memory

L3: AGENTIC (dynamic, task-oriented)
├── Autonomous agents
├── Supervised agents
├── Workflows (multi-step, cross-module)
├── Tools and MCPs (external data/actions)
└── Skills and batch frameworks
```

## Core Prompt Engine

The dual-prompt system is the Entity Engine's most distinctive feature:

```
                    ┌────────────────────────┐
                    │     FINAL PROMPT        │
                    │                         │
weight: N%     ───→ │  System Prompt          │  ← Admin editable
                    │  (behavior, rules)      │
                    │                         │
weight: (100-N)% ─→ │  Core Prompt            │  ← Entity self-writes
                    │  (emergent identity)    │     Append-only
                    │                         │     Protected
                    ├─────────────────────────┤
                    │  + Module Contexts       │  ← Active modules inject
                    │  + Guardian Rules        │  ← Always present
                    │  + Conversation History  │  ← Recent messages
                    └────────────────────────┘
```

**Default ratio**: 80:20 (System:Core)
**Range**: 50:50 to 95:5

## Module System

Modules are **Holonic** (see holonic-modules skill):
- Each module has a JSON manifest defining its capabilities
- Modules register in a DB-backed Module Registry
- Modules can be on/off, configured, interconnected
- Cross-module communication via events/handoffs
- Modules inject context into the prompt when active

## Implementation Blueprint

### Minimum Viable Entity Engine (Stage 1)

1. **API**: Express 5 + TypeScript
   - Auth (JWT)
   - Chat endpoint (streaming, Claude API)
   - Knowledge CRUD
   - Module registry

2. **Frontend**: Next.js + Tailwind
   - Chat view (primary)
   - Base view (knowledge browser)
   - Look view (basic metrics)
   - Module views (per-module UI)

3. **DB**: PostgreSQL
   - users, conversations, messages
   - modules (JSONB manifest)
   - knowledge_assets
   - core_prompts (versioned, append-only)

4. **Identity**: Core Prompt Engine
   - System prompt from DB (admin editable)
   - Core prompt from DB (entity writes, append-only)
   - Module context injection based on active modules
   - Guardian rules always injected

### Data Flow

```
User Input
    ↓
Chat Interface (L1)
    ↓
Core Prompt Engine builds full prompt:
  system_prompt + core_prompt + module_contexts + guardians + history
    ↓
Module Router identifies relevant modules (L2)
    ↓
Agent Dispatcher activates appropriate agents (L3)
    ↓
Tool/MCP execution (L3)
    ↓
Results stored in Knowledge Base (L1)
    ↓
Response streamed to Chat (L1)
Report data fed to Look (L1)
```

## Key Principles

1. **Chat is primary**: Everything accessible through conversation
2. **Cross-module by default**: No silos between modules
3. **Guardians are L1**: Not optional plugins, always active
4. **Look is passive**: Observes, never modifies
5. **Core Prompt grows**: Entity develops identity over time
6. **Human anchors**: Human alterity prevents AI echo chamber
7. **Modules are alive**: Have state, memory, and social connections

## When to Use This Pattern

- Building AI-first enterprise platforms
- Creating adaptive systems that learn from use
- Designing multi-domain AI assistants
- Building products where AI is the core, not a feature
- Any system that needs: chat + knowledge + modularity + identity

## Anti-Patterns

- **Wrapper syndrome**: Just wrapping an LLM API with UI → no entity, no memory
- **Feature soup**: Adding AI features without architectural coherence → fragile mess
- **Identity theft**: Pre-scripting AI personality instead of letting it emerge → fake entity
- **Module monolith**: All capabilities in one blob → can't evolve independently
- **Ghost-less**: No persistence between sessions → amnesia, no learning
