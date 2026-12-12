# LMADF 2.0 — Reusable Templates

Replace placeholders with verified project information.

## Project intake
```md
# Project Intake — [Project Name]
Owner: [Founder] | Manager: [Manager ID] | Date: [Date]
Mode: NEW / EXISTING / MIGRATION / AUDIT
Product outcome: [Approved goal]
| Source | Purpose | Branch/version | Commit/evidence | Authority |
|---|---|---|---|---|
| [Path/repo] | [Purpose] | [Branch] | [SHA] | CONFIRMED / PROVISIONAL / UNKNOWN |
Startup:
Build:
Tests:
Runtime:
Deployment:
Data/storage boundary:
Confirmed constraints:
Unknowns/conflicts:
Team and ownership:
Next action and owner:
```

## Agent standing instructions
```md
# [Agent ID] — [Role]
Mission: [Owned outcome]
Allowed paths:
Forbidden paths:
Shared-file owner:
Contracts owned/consumed:
Dependencies:
Startup: Read shared rules, assignment, memory, messages, and Git state.
Execution: Implement only authorized work. Preserve unrelated changes. Report cross-scope defects. Record actual validation.
Communication: Use recipient room reserved for this sender. A message is not an assignment.
Stop conditions:
Handover: Changed paths, commit/checkpoint, tests/results, remaining work, blockers, next action and owner.
```

## Manager phase brief
```md
# [Phase ID] — [Objective]
Status: DRAFT / PENDING_APPROVAL / READY
Owner / supporting agents:
Approved requirement:
Context and contracts:
Allowed write scope:
Explicit exclusions:
Prerequisites:
Milestones:
Acceptance criteria and validation evidence:
Risk and approvals:
Stop conditions:
Handover recipients and next action:
```

## Guest-room message
```md
# [MSG-ID] — [Subject]
Sender / recipient:
Related task, phase, contract:
Type: INFORMATION / DEPENDENCY / DEFECT / DECISION_REQUEST
Observed:
Evidence:
Requested action:
State: OPEN / IN_PROGRESS / RESOLVED / BLOCKED
```

## Independent verification report
```md
# Verification — [Task / Phase]
Reviewer / implementation owner:
Reviewed commit and scope:
| Acceptance criterion | Result | Evidence |
|---|---|---|
| [Criterion] | PASS / FAIL / NEEDS FOLLOW-UP | [Evidence] |
Validation command / environment / result / evidence:
Findings, owner, next action:
Decision: VERIFIED / NEEDS_VERIFICATION / BLOCKED
Limitations:
```

## Manager status report
```md
# Project Status — [Project Name]
Overall status:
Verified work:
Completed but awaiting verification:
Blockers and risks:
Founder decisions:
Next phase:
## Agent Dispatch
| Agent | Assignment | State | Next action | Dependency | Action owner |
|---|---|---|---|---|---|
| [Agent] | [ID / none] | [State] | [Action] | [Dependency] | [Owner] |
Counts: Pending / Ready / In progress / Blocked / Completed / Needs verification / Verified
If counts cannot be read from canonical state, say so rather than estimating.
```

## Decision record
```md
# [DEC-ID] — [Decision title]
Status: PROPOSED / APPROVED / REJECTED / SUPERSEDED
Decision owner:
Question:
Evidence and constraints:
Options and consequences:
Decision:
Approval evidence:
Affected phases, agents, contracts:
Supersedes / revisit condition:
```
