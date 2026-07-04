---
paths:
  - "src/gameplay/**"
---

# Server Game Logic Rules

Server game logic (`src/gameplay/**`) is authoritative: it runs the rules of the
game on the server, never trusting the client.

- ALL gameplay values MUST come from external config/data files, NEVER hardcoded
- Use the tick delta for ALL time-dependent calculations (tick-rate independence, deterministic simulation)
- NO direct references to transport/serialization code — use events for cross-system communication
- Every gameplay system must implement a clear interface
- State machines must have explicit transition tables with documented states
- Write unit tests for all gameplay logic — separate rules from I/O
- Document which design doc each feature implements in code comments
- No static singletons for game state — use dependency injection

## Examples

**Correct** (data-driven):

```typescript
const damage = config.getValue("combat", "base_damage", 10.0);
const step = stats.movementSpeed * deltaMs / 1000;
```

**Incorrect** (hardcoded):

```typescript
const damage = 25.0;   // VIOLATION: hardcoded gameplay value
const step = 5.0;      // VIOLATION: not from config, not scaled by tick delta
```
