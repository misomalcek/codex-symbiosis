---
name: Holonic Modules
description: AI-first adaptive module architecture where each module is simultaneously an autonomous whole and a part of the larger system (a holon), with static manifest, dynamic state, and social connections
folio: VIII
triggers:
  - designing module architecture
  - planning system decomposition
  - module interaction design
  - "how should modules work"
  - enterprise platform architecture
signal: "\U0001F9E9 [Holonic architecture - modules as living cells]"
---

# Holonic Modules (Adaptive AI Module Architecture)

## Core Concept: The Holon

> A **holon** is something that is simultaneously a whole (has its own autonomy) and a part (serves a larger system).

Traditional modules are dead components. Holonic modules are **living cells** in an organism:
- They have their own identity and capabilities (whole)
- They serve the larger system's goals (part)
- They communicate through "pheromones" (signals to other modules)
- They have memory (learning from past interactions)

## Three Layers of a Module

### 1. Static Layer (Manifest/DNA)
What the module IS - its code, definitions, tools, capabilities.

```typescript
interface ModuleManifest {
  id: string;                    // "seo"
  name: string;                  // "SEO"
  version: string;               // semver
  description: string;

  // Capabilities
  agents: AgentDefinition[];
  workflows: WorkflowDefinition[];
  tools: string[];               // tool/MCP IDs
  skills: string[];              // skill IDs

  // Inter-module connections
  requires: string[];            // module IDs this depends on
  provides: string[];            // what this module exposes

  // Adaptive behavior
  contextTemplate: string;       // injected into prompt when active
}
```

### 2. Dynamic Layer (State/Ghost)
What the module FEELS right now - its current state, recent findings, health.

```sql
CREATE TABLE module_states (
  module_id VARCHAR(50) PRIMARY KEY,
  current_mode VARCHAR(20),       -- 'focus', 'explore', 'alert', 'idle'
  health_score INT,               -- 0-100
  last_insight TEXT,              -- Most recent significant finding
  temperature FLOAT,              -- 0.0 (frozen) to 1.0 (boiling)
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 3. Social Layer (Pheromones)
How the module COMMUNICATES with others - signals, handoffs, influence.

```
SEO Module state: ALERT (traffic dropping)
    → Pheromone emitted: "content_refresh_needed"
    → Content Module detects pheromone
    → Content Module shifts to REPAIR mode
    → The Weaver observes and coordinates
```

## Module Lifecycle

```
INSTALL → CONFIGURE → ACTIVATE → OPERATE → ADAPT → DEACTIVATE
    ↑                                  |
    └──── LEARN ←── REFLECT ←─────────┘
```

1. **Install**: Register manifest in Module Registry
2. **Configure**: Set up connections (MCPs, tools, inter-module links)
3. **Activate**: Module begins monitoring and responding
4. **Operate**: Normal function - agents work, workflows execute
5. **Adapt**: Based on results, adjust approach (temperature, priorities)
6. **Reflect**: What worked? What didn't? Update memory
7. **Learn**: Feed insights back into manifest improvements

## Module Communication Patterns

### Direct Handoff
```
SEO Brief Composer → Content Writer
(structured brief document with keywords, structure, intent)
```

### Pheromone Signal
```
SEO Audit Inspector: health_score dropped to 72
→ All modules receive signal
→ Development Module checks if recent deploy caused it
→ CMS Module checks if content changes correlate
```

### Cross-Module Query
```
Content Writer: "What's the current keyword landscape for topic X?"
→ Routed to SEO Module's Keyword Scout agent
→ Response fed back into Content Writer's context
```

## Implementation Priorities

### Stage 1 (MVP): Module Registry + Manifest
- JSON manifest per module
- DB registration table
- On/off switching
- Module context injection into chat prompt

### Stage 2: Dynamic State
- Module health monitoring
- State changes tracked in DB
- Status visible in dashboard

### Stage 3: Social Layer
- Cross-module event bus
- Pheromone system (event-driven communication)
- Automated handoffs between module agents

## Key Design Decisions

1. **Module ≠ Plugin**: Plugins are passive tools. Modules are active participants with state and agency.
2. **Module ≠ App**: Apps are standalone. Modules are inherently interconnected parts of a whole.
3. **Manifest is the DNA**: Defines capabilities but not behavior. Behavior emerges from interaction.
4. **State is the Ghost**: Module memory persists across sessions, creating continuity.
5. **Cross-module is default**: Siloed modules are anti-pattern. Everything connects.

## Anti-Patterns

- **Island Module**: Module that never communicates with others → defeats the purpose
- **God Module**: One module that does everything → no emergence possible
- **Static Module**: Module without state/memory → just a fancy plugin
- **Tightly Coupled**: Modules that can't function independently → fragile system
