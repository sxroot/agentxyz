# LMADF 2.0 — State and Communication

## Canonical records
Use a small canonical store for live status and durable files for instructions and evidence. Logical entities may include agents, ownership, phases, tasks, dependencies, messages, decisions, approvals, artifacts, validation runs, activity events, and releases. Keep application data separate from development-management data.

Use stable IDs such as AGT-UI-01, PHS-UI-001, TSK-014, DEP-008, MSG-021, DEC-003, APR-004, ART-012, VAL-019, and REL-002. Never reuse retired IDs.

## Work states
- PENDING — assigned or planned, not eligible to start.
- READY — prerequisites and approvals satisfied.
- IN_PROGRESS — authorized work underway.
- BLOCKED — progress prevented; record cause, owner, and dependency.
- COMPLETED — developer reports implementation complete.
- NEEDS_VERIFICATION — independent review pending or uncertainty found.
- VERIFIED — independent reviewer checked evidence against acceptance.
- ACCEPTED — Founder accepted a milestone when required.
- CANCELLED — authorized cancellation; preserve history.

Message receipt (UNREAD / ACKNOWLEDGED) is separate from resolution (OPEN / IN_PROGRESS / RESOLVED / BLOCKED / SUPERSEDED). Acknowledging a message is not accepting an assignment. Validation outcomes are PASSED, FAILED, BLOCKED, SKIPPED, or NOT_RUN; never treat the latter three as passed.

## Authority and audit
Manager owns assignments, phase readiness, reassignment, cancellation, and verification. Developers start only authorized READY work, update their own progress, report blockers, and mark their implementation COMPLETED. Reviewers act only within delegated authority. Founder owns material approvals and product acceptance.

Validate identity, ownership, transitions, and required evidence. Make state updates and audit insertion atomic where supported. Use transactions, uniqueness constraints, and idempotency. Preserve event history. Back up state consistently; do not merge divergent SQLite files or commit live WAL files. A caller-supplied --agent argument is not authentication; enforce identity in a trusted runtime if required.

## Guest-room protocol
Each recipient has a distinct room for messages from each sender. Example:
.workspace/agents/B/guest-rooms/U/MSG-021.md

Messages should include ID, sender, recipient, related task/phase/contract, message type, observed fact or question, evidence/reproduction, requested action, and resolution state. Keep them concise (about 5–15 lines). Store the body once and reference it from the state store. A guest-room message is coordination, not authority to edit another agent's files or accept new work.

## Handoff
A valid handoff states:
1. Assignment and actual completion.
2. Changed files and commit/checkpoint.
3. Tests run and exact outcomes.
4. Untested work and blockers.
5. Changed assumptions or decisions.
6. Dependencies now unblocked.
7. Next action and its owner.

Receipt is separate from accepting or starting work.

## Agent memory
Keep one concise current MEMORY.md per agent (often 20–60 lines): active assignment reference, approved decisions, relevant paths/contracts, blockers, last good commit/checkpoint, validation evidence, and recovery instructions. Query live status from the state store rather than duplicating it. Archive history without making it mandatory startup reading.

## Mandatory Agent Dispatch
Every Manager report ends with Agent Dispatch and includes every active agent, even idle agents.

| Agent | Assignment | State | Next action | Dependency | Action owner |
|---|---|---|---|---|---|
| Agent U | PHS-U-003 | READY | Start approved UI milestone | API contract verified | Agent U |
| Agent B | PHS-B-004 | BLOCKED | Resolve schema mapping | DEC-006 | Founder |
| Agent Q | None | IDLE | Await assignment | None | Manager M |

Include counts for pending, ready, in-progress, blocked, completed, needs-verification, and verified when canonical state supports them. If counts cannot be read, say so rather than estimating. If nobody is authorized to act, state that clearly.
