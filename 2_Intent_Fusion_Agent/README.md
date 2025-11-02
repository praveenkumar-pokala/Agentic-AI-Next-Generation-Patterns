# Intent Fusion Agent (Multi-Intent Decomposition and Merge)

## One-line idea
Instead of forcing the query into one bucket, the agent explodes it into sub-intents, solves each with the best specialist, and merges results with policy.

## Why this matters
Real queries are composite.
"Book my hotel near Hitech City and confirm it meets reimbursement policy" is BOTH Travel and Expense.
Routers that force 'pick one team' silently drop half the problem.
That creates compliance risk and user distrust.

Intent Fusion fixes this by:
- decomposing the query into multiple intents
- running them in parallel
- merging the answers (including conflicts)

## Core loop / flow
def intent_fusion_agent(query):
    intents = decompose_into_intents(query)  # e.g. ['travel_booking','expense_policy']
    partial = {}
    for intent in intents:
        partial[intent] = call_specialist(intent, query)
    merged = merge_results(partial)
    return merged

## Demo storyline
1. Decompose: TravelBooking + ExpensePolicy.
2. Travel suggests 'Hotel A near Hitech City'.
3. ExpensePolicy flags that Hotel A is above nightly cap unless VP approval.
4. Final answer to user: 'Book Hotel A, but you'll need VP approval because it's ₹5400/night.'

Leadership takeaway: you are solving compliance proactively.

## Hidden risks / failure modes to teach
- Decomposition might miss a hidden intent (like Security).
- Merge must respect authority (Finance > Travel).

## How this fits enterprise AI strategy
This is how enterprise copilots handle requests that touch cost, policy, safety, and operations at once.

---

### How to present this module live
1. Walk through the README and force the room to think about risk, not hype.
2. Open the notebook in this folder.
3. Run cells top-to-bottom while narrating.
4. Pause after the "risk" section. Let leadership react.
5. Close with: "This is architecture, not prompt engineering."

---
MIT License for educational and internal demo use.
