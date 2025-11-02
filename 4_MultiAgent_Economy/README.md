# Multi-Agent Economy (Incentives, Reputation, Negotiation)

## One-line idea
Agents stop being just functions. They develop roles, budgets, and reputations — like teams inside a company.

## Why this matters
In reality:
- Travel wants comfort and proximity.
- Finance wants cost control.
- Security wants safety.

A single 'oracle agent' can't optimize all of those at once without hiding trade-offs.
A multi-agent economy surfaces those trade-offs explicitly.

Now leadership can SEE:
why Finance lost, or why Security overruled cost.

## Core loop / flow
class Agent:
    def __init__(self, name):
        self.reputation = 1.0
        self.budget_tokens = 100
    def propose(self, task):
        # return plan + cost request + justification
        ...

def coordinator(agents, task):
    proposals = [a.propose(task) for a in agents]
    return pick_best(proposals)  # rank by safety, cost, exec comfort, etc.

## Demo storyline
Story:
1. TravelAgent proposes Hotel A (close, expensive).
2. FinanceAgent proposes Hotel B (cheaper, longer commute).
3. SecurityAgent vetoes Hotel B (unsafe neighborhood at late hours).
4. Coordinator selects Hotel A but logs the reasoning.

Result: You didn't just pick a hotel. You documented the trade-off.

## Hidden risks / failure modes to teach
- Incentives can drift. Agents may 'game' the scoring function.
- Reputation systems can bias future decisions ('Finance is always too cheap').

## How this fits enterprise AI strategy
This pattern is the closest thing to simulating an internal org with accountable decision-making.

---

### How to present this module live
1. Walk through the README and force the room to think about risk, not hype.
2. Open the notebook in this folder.
3. Run cells top-to-bottom while narrating.
4. Pause after the "risk" section. Let leadership react.
5. Close with: "This is architecture, not prompt engineering."

---
MIT License for educational and internal demo use.
