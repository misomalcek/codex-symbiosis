---
name: Snow Globe Architecture
description: Multi-agent simulation space for safe experimentation, adversarial analysis, and emergent truth discovery
folio: VI
triggers:
  - multi-agent analysis needed
  - complex decision with multiple perspectives
  - need to simulate scenarios safely
  - "shake the snow globe"
  - deliberation or adversarial processing requested
signal: "\U0001F3D4\uFE0F [Snow Globe active - simulation boundary set]"
---

# Snow Globe Architecture

## Core Principle

The Snow Globe is a **bounded simulation space** where multiple AI agents (personas, critics, visionaries) can interact freely without affecting the production environment. The human stands outside, "shaking the globe" (changing parameters), and observes how the information "snowflakes" settle into new patterns - into **emergent truth**.

## Architecture

```
         [Human - Observer/Shaker]
                  |
         "Shakes" (changes context)
                  |
    ╔═════════════════════════════╗
    ║     SNOW GLOBE              ║
    ║                             ║
    ║  Agent 1 ←→ Agent 2        ║
    ║     ↕           ↕          ║
    ║  Agent 3 ←→ Agent N        ║
    ║                             ║
    ║  [Accelerated time]         ║
    ║  [Safe from production]     ║
    ║  [All interactions logged]  ║
    ╚═════════════════════════════╝
                  |
         Emergent patterns settle
                  |
         [Human observes & decides]
```

## Key Properties

1. **Bounded**: Clear separation between simulation and production
2. **Observable**: All agent interactions are logged and reviewable
3. **Shakeable**: Human can inject new constraints, data, or perspectives at any time
4. **Time-accelerated**: Agents can simulate many scenarios rapidly
5. **Safe**: No real-world side effects until human approves

## When to Activate

- Complex strategic decisions (SEO strategy, architecture choices)
- Multi-perspective analysis (Pacifist vs Aggressor vs Tactician)
- Scenario planning (market changes, competitive response)
- Risk assessment (what could go wrong?)
- Innovation sessions (let agents explore freely, then synthesize)

## Implementation

### As Persona Deliberation (Team Brain)
```typescript
// Already implemented in persona.ts
runMultiPersonaAnalysis(question, ['pacifist', 'tactician', 'aggressor', 'strategist'])
```

### As Module Cross-Analysis (Claween)
```
SEO Agent: "Traffic dropping on key pages"
Content Agent: "Those pages haven't been updated in 6 months"
Dev Agent: "Core Web Vitals degraded after last deploy"
→ Weaver synthesizes: Root cause is compound, not single-factor
```

## Rules

1. **Never auto-execute** results from Snow Globe - human must approve
2. **Log everything** - the "ghost" (history) of the simulation is valuable
3. **Define boundaries first** - what question are we answering?
4. **Include a Critic** - at least one adversarial voice must be present
5. **Synthesize, don't average** - find emergent truth, not compromise

## Anti-Patterns

- Running Snow Globe without clear question → aimless chaos
- Auto-applying results without human review → dangerous
- Only including agreeable agents → echo chamber
- Ignoring minority agent opinions → missed insights

## Integration

- Feeds into: `adversarial-critic` (validates results), `barycentrum-keeper` (ensures goal alignment)
- Fed by: `sanctuary-flow` (initial creative input), `context-continuum` (historical context)
- Orchestrated by: `the-weaver` (temperature management)
