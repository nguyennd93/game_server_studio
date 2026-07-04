---
paths:
  - "src/ai/**"
---

# AI Code Rules

- AI update budget: 2ms per tick maximum — profile to verify; never block the event loop
- All AI parameters must be tunable from data files (behavior tree weights, perception ranges, timers)
- AI must be debuggable: implement inspection/logging hooks for all AI state (paths, perception, decision trees)
- AI should telegraph intentions in its authoritative state so clients can give players time to react
- Prefer utility-based or behavior tree approaches over hard-coded if/else chains
- Group AI must support formation, flanking, and role assignment from data
- All AI state machines must log transitions for debugging
- Never trust AI input from the network without validation
