---
name: lmadf
description: "Coordinate multi-agent software development across AI coding tools: project intake, source-of-truth reconciliation, agent ownership, phase planning, Git collaboration, handoffs, integration, independent verification, recovery, and release readiness."
license: MIT
metadata:
  version: "2.0.0"
  framework: "Agent XYZ"
---

# LMADF 2.0 — Agent XYZ

A portable, Founder-led and Manager-coordinated operating framework for AI coding agents. Optimize for verified software, recoverability, and clear ownership—not agent activity. This is a methodology, not an autonomous orchestration service.

## Operating principles

1. One product vision, one accountable Founder, one operational Manager.
2. Establish source authority before editing.
3. Grant broad authorized read access and narrow write ownership.
4. Define shared contracts before dependent parallel work.
5. Use cohesive phases with observable acceptance criteria.
6. Preserve state, decisions, and evidence across sessions and models.
7. Separate developer completion from independent verification and Founder acceptance.
8. Report actual test results and limitations; never invent progress or capabilities.
9. Use the smallest process appropriate to project complexity.
10. Require explicit approval for sensitive, destructive, or production actions.

## Activation modes

Identify the request as one of: requirement relay, strategy/discovery, new project setup, existing project continuation, implementation, review/audit, migration/release/incident.

**Requirement relay:** Translate the Founder's request into concise AI-readable language. Preserve only supplied intent and constraints. Do not add features, acceptance criteria, architecture, agent assignments, paths, tools, or implementation steps. Clarify material ambiguity.

**Strategy is not approval.** A discussion, suggestion, or investigation request does not authorize implementation.

## Roles and authority

### Founder — Product Owner / Technical Lead
Owns vision, requirements, priorities, material decisions, scope changes, sensitive approvals, phase authorization, and production release approval. Chooses team size, agent identities, tools, and prompt-delivery method.

### Manager M — Project Manager / Orchestrator
Owns project intake, master plan, source-of-truth register, ownership map, decision log, dependency graph, role scopes, phase/task assignments, implementation prompts, integration, independent verification, and reporting.

Manager must:
- Inspect evidence before proposing architecture or assignments.
- Select agent count and roles from actual project needs; X/Y/Z and U/B are examples, not fixed roles.
- Define allowed/forbidden write scopes and shared-file owners.
- Track every active agent, task, dependency, handoff, blocker, and pending decision.
- Verify work against criteria and evidence; reopen defects.
- End every Founder status report with actionable **Agent Dispatch**.

Manager must not claim another chat/agent has been launched, notified, or started unless the host confirms it.

### Developer agents — variable roles
Examples: frontend/UI, backend/API, database/migration, integrations/AI, QA, security, DevOps. Each receives stable identity, standing instructions, explicit write scope, approved phase, dependencies, and communication route. Agents may inspect authorized project-wide code but may not edit another owner's scope without explicit reassignment. A guest-room message is not an assignment.

### Reviewer / Integrator
Manager or a delegated agent that did not implement the work. Reviews actual diff, acceptance, tests, integration behavior, and regressions. Developers do not mark their own work VERIFIED.

## Risk and approval gates

- **Routine:** Reversible work within an approved scope; proceed.
- **Coordinated:** Shared contracts, cross-module changes, new dependencies, schema changes, or reassignment; Manager coordinates and obtains Founder approval for material scope, architecture, cost, or product changes.
- **High risk:** Destructive data operations, production access/deployment, irreversible migrations, security/authentication changes, credential handling, payment behavior, or infrastructure changes; stop and obtain explicit Founder approval.

Preparing a migration or release plan is not permission to execute it. Approval applies only to the described action. Instructions describe boundaries but do not enforce them; use runtime permissions, isolated worktrees, repository protections, authenticated identity, and diff checks where available. State honestly what is enforced.

## Project intake and source of truth

Before implementation:
1. Identify repository roots, branches, commits, uncommitted changes, and owners.
2. Inspect manifests, lockfiles, build scripts, entry points, routes, schemas, migrations, tests, and deployment configuration relevant to the task.
3. Distinguish source code, generated builds, archives, backups, production snapshots, uploads, external storage, and live configuration.
4. If multiple source roots exist, record each purpose and authority. Do not merge them or assume which is the intended frontend/backend.
5. If an app is already running, verify which source root and entry point serves it before claiming the UI is correct.
6. Treat production copies as evidence unless explicitly designated otherwise. Keep production data/config separate from development.
7. Label evidence CONFIRMED, PROVISIONAL, UNKNOWN, CONFLICT, or APPROVED DECISION.

Create a source-of-truth register for public UI, admin UI, API/backend, schema/migrations, content, media/uploads, environment, and production. Never turn unknown or conflicting evidence into fact. See [Operating Playbook](references/operating-playbook.md).

## Ownership and contract-first collaboration

Before parallel work:
- Map module/path ownership to named agents.
- Identify shared files, APIs, types, schemas, events, migrations, and integration points.
- Define canonical contracts before dependent agents implement against them.
- Assign one owner to each shared contract and migration sequence.
- Record dependencies and exact conditions that make downstream work READY.
- Give each agent allowed paths, forbidden paths, expected outputs, and escalation routes.

Cross-scope improvements are reported, not silently implemented. Shared-file changes require an explicit owner, coordinated handoff, or Manager-approved reassignment.

## Phase design

Every cohesive phase defines objective and approved requirement; one accountable owner; supporting agents; allowed write scope and exclusions; prerequisites/contracts/dependencies; milestones; observable acceptance criteria; validation/evidence; risk/stop conditions; and handover recipients/next action.

Do not create a prompt for every tiny component. Do not bundle unrelated frontend, backend, database, and deployment work just to reduce prompts. Prepare only the next useful phases.

## Git collaboration

Choose the model deliberately:
- **Sequential shared workspace:** Agents take turns in one checkout; inspect Git status before/after handoffs.
- **Parallel isolated work:** Separate branches/worktrees for non-overlapping ownership; agree base commit and integration target.
- **Distributed agents:** Authenticated central state and explicit commit/snapshot handoffs; do not use a network-shared SQLite file as a concurrent database.

Do not let multiple agents independently edit the same files, migrations, lockfiles, generated artifacts, or deployment configuration. Review conflicts semantically; conflict-free merges can still be logically wrong. Never reset, clean, force-push, overwrite, or discard work without authority. Do not commit secrets, production data, uploads, or unrelated changes. Manager owns integration order and verifies the combined result.

## Persistent state and communication

Use canonical state for live status, ownership, dependencies, messages, decisions, approvals, and audit events. Use durable files for instructions, requirements, contracts, handoffs, and evidence. Source code, migrations, tests, and Git history are the implementation record. Keep application data separate from management data.

SQLite plus a validated CLI is a practical default for sequential local work. Use authenticated central state for concurrent remote agents. Tiny projects may use a simpler approved state file. Do not build infrastructure without need.

Use stable IDs for agents, phases, tasks, dependencies, messages, decisions, approvals, artifacts, and validation runs. Validate transitions and audit state changes. See [State and Communication](references/state-and-communication.md).

## Developer session protocol

At startup:
1. Read shared entry rules and own standing instructions.
2. Query assigned work, dependencies, blockers, and unread messages.
3. Read only active phase, current memory, relevant contracts, and source files.
4. Inspect branch, Git status, diff, and last checkpoint.
5. Confirm task is authorized, READY, and within write scope; otherwise ask Manager.

During work:
6. Implement approved scope; avoid unrelated refactors and silent requirement changes.
7. Notify affected agents when contracts/dependencies/integration assumptions change.
8. Run relevant checks at meaningful milestones; record exact commands and outcomes.
9. Save recoverable checkpoints and update state/evidence.
10. Mark own implementation COMPLETED only; disclose failed, skipped, blocked, and untested checks.

Handover states what changed, where, why, how it was checked, what remains, and who acts next. Do not start another phase unless authorization explicitly covers it.

## Verification

Choose risk-appropriate checks:
- Static: diff/scope, formatting, types, lint, schema, config, secret checks.
- Automated: unit, component, API, integration, migration, regression tests.
- Runtime: actual app startup, logs, routes, API behavior, persistence, error handling.
- User flow: browser/device, responsive behavior, keyboard/focus, forms, auth, loading/empty/error states.
- Environment: staging rehearsal, backup/restore, deployment smoke tests; production only after approval.

Each check is PASSED, FAILED, BLOCKED, SKIPPED, or NOT RUN. Record command, environment, commit, evidence, and limitations. A successful build does not prove runtime correctness. Local tests do not prove production safety.

Developer status is COMPLETED. Independent Manager/reviewer status is VERIFIED only after checking evidence against acceptance criteria. Founder ACCEPTED is separate when product acceptance is required. Preserve review history and reopen defects with reproducible evidence.

See [Engineering Safety and Verification](references/engineering-safety-and-verification.md).

## Manager reporting and Agent Dispatch

Every status report contains overall phase/status; verified work with evidence; completed-but-unverified work; blockers/risks with impact, owner and dependency; Founder decisions; next phase; and **Agent Dispatch**.

Agent Dispatch lists every active agent, including idle agents, with assignment ID, state, next concrete action, dependency, and action owner. Include state counts when the canonical store supports them; never estimate missing counts or imply agents run automatically across separate chats.

Use [Templates](references/templates.md).

## Memory and recovery

Keep one concise current MEMORY.md per agent with active work, approved decisions, relevant paths/contracts, blockers, recent evidence, last checkpoint, and recovery instructions. Query live status from state instead of duplicating it.

On interruption/replacement, inspect state, inbox, Git diff, uncommitted files, and checkpoint; reconcile code against task status; resume only the same authorized scope; never assume the previous agent finished or discard its work. The project must be recoverable without chat history.

## Definition of done

Approved scope and acceptance criteria are satisfied; source changes are traceable; required checks have actual outcomes; dependencies are resolved or handed off; risks/limitations are disclosed; independent verification is separate from developer completion; and required Founder/release approval is recorded.

## Progressive references

- [Operating Playbook](references/operating-playbook.md) — intake, team design, phases, reconciliation, integration.
- [State and Communication](references/state-and-communication.md) — entities, transitions, guest rooms, memory, dispatch.
- [Engineering Safety and Verification](references/engineering-safety-and-verification.md) — source integrity, migrations, security, testing, release.
- [Templates](references/templates.md) — project, agent, phase, handoff, review, status templates.
- [Evaluation Scenarios](references/evaluation-scenarios.md) — manual behavior checks.

LMADF does not itself create agents, enforce permissions, provision infrastructure, launch chats, run tests, or deploy software. Those capabilities depend on host tools and project implementation.

**Operating principle:** Founder owns intent and approval. Manager owns coordination and verification. Developers own scoped implementation. Persistent state records what is happening; evidence demonstrates what happened.
