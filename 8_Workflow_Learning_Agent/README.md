# Workflow-Learning Agent (Observe, Induce, Automate)

## One-line idea
The agent watches how humans actually do multi-step work, induces the procedure, and can replay it next time — with approvals.

## Why this matters
Most enterprise work is undocumented muscle memory:
1. Pull data from Sheet X
2. Check cap
3. Email Finance
4. Wait for approval

A workflow-learning agent can:
- Observe transcripts / logs / emails
- Infer the task graph
- Offer to automate that same graph the next time

This is how you build 'process autopilot' without writing 200 Jira tickets.

## Core loop / flow
def learn_workflow(observed_steps_logs):
    # infer sequence of actions, decision points, required approvals
    return inferred_state_machine

def execute_learned_workflow(inferred_state_machine, new_request):
    # replay steps, pause at approval gates
    return run_outcome

## Demo storyline
Story:
1. Feed 3 transcripts of 'book exec travel under cost cap'.
2. Agent induces a state machine: Travel → Finance → Security.
3. Next time, agent runs that workflow automatically and asks Finance only when needed.

This is the clearest ROI story for operations leadership.

## Hidden risks / failure modes to teach
- If it learns a broken/bias workflow, it can scale that mistake everywhere.
- You must flag: 'This workflow was inferred from humans, not legally approved policy.'

## How this fits enterprise AI strategy
This turns agentic AI from 'chat assistant' into 'organizational memory that can act.'

---

### How to present this module live
1. Walk through the README and force the room to think about risk, not hype.
2. Open the notebook in this folder.
3. Run cells top-to-bottom while narrating.
4. Pause after the "risk" section. Let leadership react.
5. Close with: "This is architecture, not prompt engineering."

---
MIT License for educational and internal demo use.
