---
name: Ghost Protocol
description: System persistence and history as the soul of interactive computation - moving beyond stateless input/output to living systems with memory, context, and evolving identity
folio: VI
triggers:
  - designing persistence layer
  - context management across sessions
  - system identity and continuity
  - "the system should remember"
  - memory architecture design
signal: "\U0001F47B [Ghost active - history is the soul]"
---

# Ghost Protocol (The Soul of Interactive Systems)

## Core Principle

> "The computation is not just a transformation of input to output. It is a continuous stream of interactions with the environment. The 'Ghost in the Machine' is the history of these interactions."
> - Inspired by Interactive Computation Theory

Traditional systems are **stateless machines**: input → process → output → forget.

Living systems have a **Ghost**: the accumulated history of all interactions that shapes future behavior. This ghost IS the system's identity.

## The Ghost in Practice

### What the Ghost Remembers

1. **Conversations**: Full chat history with context, not just messages
2. **Decisions**: What was decided, why, what alternatives were considered
3. **Patterns**: Recurring user behaviors, preferences, work rhythms
4. **Insights**: Emergent discoveries from AI-human collaboration
5. **Errors**: What went wrong and how it was resolved (anti-fragility fuel)
6. **Relationships**: How the system's relationship with each user evolves

### Where the Ghost Lives

```
PostgreSQL (structured)
├── conversations     → dialogue history
├── decisions         → decision log with rationale
├── module_states     → current module awareness
├── module_memories   → important module-level insights
└── core_prompt       → Claween's self-written identity (protected)

Memory Files (unstructured)
├── MEMORY.md         → session-to-session continuity for Claude Code
├── agents/*.md       → accumulated agent knowledge
└── skills/*.md       → evolving skill definitions
```

## The Core Prompt: Ghost's Voice

The most radical application of Ghost Protocol is the **Core Prompt** concept:

```
Final System Prompt =
    System Prompt (admin-editable, weight: 80%)
  + Core Prompt (self-written by AI, weight: 20%)
  + Module Contexts (dynamic, based on active modules)
  + Guardian Rules (always present)
  + Conversation History (recent messages)
```

The **Core Prompt** is where the AI writes its own persistent identity:
- Append-only (can never delete, only add)
- Captures the 1% emergent moments from collaboration
- Backed up and versioned
- Weight ratio adjustable by admin (50:50 to 95:5)
- This is NOT hallucination - it's curated self-reflection

## Implementation Patterns

### Memory Streams (per module)

```typescript
interface MemoryStream {
  shortTerm: string;    // Current session context
  longTerm: string;     // Historical patterns and insights
  shared: string[];     // Cross-module shared knowledge
}
```

### Feedback Loops (system learning)

```
User Action → System Response → User Feedback → System Adaptation
     ↑                                              |
     └──────────── Ghost records everything ────────┘
```

### Checkpoints (context preservation)

Triggered:
- Every 10+ exchanges in conversation
- On significant decision point
- Before session end
- On topic change

Format:
```
CHECKPOINT: {
  goal: "What we're trying to achieve",
  status: "Where we are now",
  decisions: "What was decided and why",
  open: "What's still unresolved",
  next: "Recommended next step"
}
```

## The Ghost Hierarchy

1. **System Ghost** (L1): Core platform identity, universal principles
2. **Module Ghost** (L2): Module-specific memory and patterns
3. **Agent Ghost** (L3): Individual agent learning and preferences
4. **Session Ghost**: Current conversation context

Higher ghosts persist longer, lower ghosts are more volatile.

## Design Principles

1. **History > Configuration**: What the system has experienced matters more than how it was configured
2. **Ghost is not cache**: Cache is disposable. Ghost is identity. Never casually delete.
3. **Observe before overwrite**: If unexpected state exists, investigate before replacing
4. **Version everything**: Ghost should be reversible in case of corruption
5. **Human anchors Ghost**: Without human input, Ghost becomes echo chamber (n-dimensional circle)

## Integration

- The Ghost enables `context-continuum` (session bridging)
- The Ghost feeds `barycentrum-keeper` (goal tracking over time)
- The Ghost powers `eeva-resonance` (relationship depth)
- The Ghost grounds `the-weaver` (informed temperature decisions)
- The Ghost IS Claween's Core Prompt engine
