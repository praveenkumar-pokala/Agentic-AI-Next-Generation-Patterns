# Counterfactual Planner (What-if Simulation Before Acting)

## One-line idea
The agent simulates the downstream consequences of different actions, then chooses the least risky / highest value branch.

## Why this matters
In production you cannot YOLO decisions.
You can't 'just try' a hotel that violates policy for the CFO.

A counterfactual planner:
- enumerates candidate actions
- simulates likely outcomes with a world model or rules
- picks the action with best score across cost / safety / satisfaction

That is enterprise-safe autonomy.

## Core loop / flow
def simulate_paths(options, environment_model):
    scored = []
    for opt in options:
        outcome = environment_model.predict(opt)
        scored.append((opt, outcome.score, outcome.explanation))
    return max(scored, key=lambda x: x[1])

## Demo storyline
Scenario:
Options: Hotel A, B, C.
Sim model scores each along safety, commute time, budget compliance.
Agent returns: 'Choose Hotel B. Hotel A fails cost policy. Hotel C fails security after 9pm.'

Teach this line: 'We didn't guess. We ran a mental simulation first.'

## Hidden risks / failure modes to teach
- A bad world model gives confident nonsense.
- The simulation must surface uncertainty ('low data for after-11pm safety score').

## How this fits enterprise AI strategy
This is mandatory for finance moves, security actions, compliance-sensitive ops, etc.

---

### How to present this module live
1. Walk through the README and force the room to think about risk, not hype.
2. Open the notebook in this folder.
3. Run cells top-to-bottom while narrating.
4. Pause after the "risk" section. Let leadership react.
5. Close with: "This is architecture, not prompt engineering."

---
MIT License for educational and internal demo use.
