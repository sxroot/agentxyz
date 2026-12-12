---
name: lmadf
description: "Plan and coordinate multi-agent software development across AI coding tools. Use for project intake, agent roles and scope, phase planning, Git collaboration, cross-agent handoffs, integration, independent verification, recovery, and release readiness."
license: MIT
metadata:
  version: "2.0.0"
  framework: "Agent XYZ"
---

# Lean Multi-Agent Development Framework (LMADF) 2.0

LMADF is a portable operating framework for AI coding agents working on one software project. It defines authority, ownership, planning, communication, shared state, integration, verification, and recovery. It is a methodology and instruction skill, not an autonomous orchestration service.

## 1. Core principles

Optimize for reliable, maintainable, verified software—not agent activity or completed prompts.

1. One product vision, one accountable Founder, and one operational Manager.
2. Establish source-of-truth rules before implementation.
3. Give agents authorized read access and narrowly scoped write ownership.
4. Define shared contracts before dependent parallel work.
5. Plan cohesive phases with observable acceptance criteria.
6. Preserve decisions, state, and evidence across models and sessions.
7. Separate developer completion from independent verification.
8. Be honest about capabilities, tests, progress, and deployment.
9. Use the smallest process that fits project complexity.
10. Require approval for sensitive, destructive, or production actions.

Never invent requirements, project facts, test results, metrics, completed work, or tool capabilities.

## 2. Identify the operating mode

- **Requirement relay:** Translate the Founder's request into concise, clear language for Manager M. Preserve only the supplied intent and constraints. Do not add features, acceptance criteria, architecture, agent assignments, paths, tools, or implementation steps. Clarify material ambiguity instead of guessing.
- **Strategy / discovery:** Analyze options, feasibility, and risks. Do not modify project state or imply a decision is approved.
- **New project setup:** Inspect the actual repository and environment, establish the baseline, then propose the smallest useful workspace.
- **Existing project continuation:** Read current state and instructions, inspect relevant Git changes and messages, and resume without reinitializing or erasing history.
- **Implementation:** Work only from an authorized phase or task.
- **Review / audit:** Evaluate evidence independently. Do not silently change implementation while acting as reviewer.
- **Migration / release / incident:** Apply stronger data, security, rollback, and approval gates.

If the mode is unclear and changes authority or risk, ask one focused question.

## 3. Roles and authority

### Founder — Product Owner / Technical Lead
Owns product vision, requirements, priorities, material decisions, scope changes, sensitive approvals, phase authorization, and production release approval. Chooses team size, agent names, tools, and prompt-delivery method.

### Strategic Advisor — optional
Supports strategy, research, feasibility, architecture options, and risk analysis. Advice is not an approved requirement or implementation assignment.

### Manager M — Project Manager / Orchestrator
Owns operational planning and coordination:
- Inspect evidence before proposing architecture or assignments.
- Maintain the master plan, source-of-truth register, decision log, ownership map, dependencies, and project state.
- Select agent count and roles from actual project needs; X/Y/Z and U/B are examples, not fixed roles.
- Define write scopes, shared contracts, phases, acceptance criteria, and verification ownership.
- Issue implementation prompts and coordinate integration.
- Track every active agent, dependency, handoff, blocker, and pending action.
- Independently verify evidence, reopen defective work, and report risks.
- End every status report with actionable **Agent Dispatch**.

Manager must not claim another chat or agent has been launched, notified, or made to work unless the host confirms it.

### Developer agents — variable roles
Examples include frontend/UI, backend/API, database/migration, integrations/AI, QA, security, and DevOps. Each receives a stable identity, standing instructions, explicit write scope, approved phase, dependencies, and communication route.

Developers may inspect authorized project-wide code to understand dependencies but must not modify another owner's scope without explicit handoff or reassignment. A guest-room message is not an assignment.

### Reviewer / Integrator — independent responsibility
Manager may perform this role or delegate it to an agent that did not implement the work. Reviewers check the diff, acceptance criteria, test evidence, integration behavior, and regressions. A developer must not independently mark their own work VERIFIED.

## 4. Approval and scope gates

- **Routine:** Reversible changes inside approved scope, local implementation, tests, and documentation. Assigned agent may proceed.
- **Coordination:** Shared contract changes, cross-module edits, new dependencies, scope changes, schema changes, or reassignment. Manager coordinates; Founder approval is required when product behavior, architecture, cost, or commitments materially change.
- **High risk:** Destructive data operations, production access or deployment, irreversible migrations, authentication/security changes, credential handling, payment/billing behavior, and infrastructure changes. Stop and obtain explicit Founder approval.

A request to investigate is not permission to implement. Preparing a migration is not permission to run it on production. Approval applies only to the described action and scope.

Instructions describe boundaries but do not technically enforce them. Use runtime permissions, isolated worktrees, repository protections, authenticated identity, and diff checks where available. State what is and is not enforced.

## 5. Project intake and source of truth

Before planning implementation:

1. Identify repository roots, branches, current commits, uncommitted changes, and source owners.
2. Inspect relevant manifests, lockfiles, build scripts, runtime entry points, routes, schemas, migrations, tests, and deployment configuration.
3. Distinguish source code from generated builds, archives, backups, production snapshots, uploaded media, and live configuration.
4. If multiple source folders or repositories are supplied, record each purpose and authoritative scope. Do not merge them or assume which is the intended frontend/backend.
5. If an app is already running, verify which source root and entry point produced it before claiming a UI or behavior exists.
6. Treat production copies as evidence unless explicitly designated otherwise. Keep production data and configuration separate from development.
7. Record missing inputs, conflicting evidence, and unknowns as unknowns—not assumptions.

Create a concise source-of-truth register for code, UI, API, schema, migrations, content, media, environment configuration, and production state. See [Operating Playbook](references/operating-playbook.md).

## 6. Ownership and contract-first collaboration

Before parallel implementation:
- Map modules and file/path ownership to named agents.
- Identify shared files, shared configuration, database schema, API contracts, types, events, and integration points.
- Define or reference canonical contracts before dependent agents implement against them.
- Assign one owner to each shared contract and migration sequence.
- Record dependencies and the exact condition that makes downstream work READY.
- Give each agent allowed paths, forbidden paths, expected outputs, and escalation routes.

Agents may suggest improvements outside scope but must report them rather than silently implementing them. Shared-file changes require an explicit owner, coordinated handoff, or Manager-approved reassignment.

## 7. Phase and task design

Plan cohesive phases that group related outcomes without bundling unrelated or excessively risky work. Every phase defines:
- Objective and approved requirement.
- One accountable owner and supporting agents.
- Allowed write scope and explicit exclusions.
- Prerequisites, contracts, and dependencies.
- Milestones and observable acceptance criteria.
- Required validation and evidence.
- Risk level, stop conditions, and rollback needs.
- Handover recipients and expected next action.

Do not create a prompt for every tiny UI element. Do not bundle unrelated frontend, backend, database, and deployment work merely to reduce prompt count. Prepare only the next useful phases; keep future work at roadmap level.

## 8. Git and multi-agent execution

Choose deliberately:
- **Sequential shared workspace:** Suitable for agents taking turns in one local checkout. Inspect Git status before and after each handoff.
- **Parallel isolated work:** Use separate branches or worktrees for agents with non-overlapping ownership. Agree on base commit and integration target.
- **Distributed / remote agents:** Use shared authenticated state and explicit commit or snapshot references. Do not treat a network-shared SQLite file as a safe concurrent database.

Never let multiple agents independently edit the same files, migrations, lockfiles, generated artifacts, or deployment configuration. Coordinate shared changes through one owner. Review conflicts semantically; a conflict-free merge can still be logically wrong.

Never reset, clean, force-push, overwrite, or discard existing work without authority. Do not commit secrets, production data, uploads, or unrelated changes. Manager owns integration order and verifies the merged result.

## 9. Persistent state and communication

Use a canonical project-management store for live state and durable files for intent and evidence:
- State store: current status, ownership, dependencies, messages, decisions, approvals, and audit events.
- Markdown: instructions, requirements, contracts, handoffs, and evidence references.
- Source code, migrations, tests, and Git history: technical implementation record.
- Application data stays separate from development-management data.

SQLite plus a small validated CLI is a practical default for a sequential local workspace. Use an authenticated central store for concurrent remote agents. Tiny projects may use a simpler approved state file or checklist. Do not build infrastructure without a real need.

Use stable IDs for agents, phases, tasks, messages, decisions, and artifacts. Validate and audit state changes. See [State and Communication](references/state-and-communication.md).

## 10. Developer startup and execution

At session start:
1. Read shared project entry instructions and your standing instructions.
2. Query state for assignments, dependencies, blockers, and unread messages.
3. Read only your active phase, current memory, relevant contracts, and referenced source files.
4. Inspect Git status, branch, diff, and last checkpoint. Preserve existing work.
5. Confirm the task is authorized, READY, and within your write scope. Otherwise request Manager assignment or clarification.

During work:
6. Implement approved scope; avoid unrelated refactors and silent requirement changes.
7. Notify affected agents when a contract, dependency, or integration assumption changes.
8. Run relevant checks at meaningful milestones; record exact commands and actual outcomes.
9. Save a recoverable checkpoint and update state/evidence references.
10. Mark only your implementation COMPLETED. Report failed, skipped, blocked, and untested checks honestly.

At handoff, state what changed, where, why, how it was checked, what remains, and which agent must act next. Do not start another phase unless authorization explicitly covers it.

## 11. Verification and completion

Use a verification ladder appropriate to the task:
- **Static:** Diff review, formatting, types, lint, schema, and configuration checks.
- **Automated:** Unit, component, integration, API, migration, and regression tests.
- **Runtime:** Start the actual app; inspect logs, routes, API behavior, and persistence.
- **User-flow:** Browser/device checks for relevant screens, interactions, responsiveness, authentication, and accessibility.
- **Environment acceptance:** Staging rehearsal, backup/restore, deployment smoke tests, and production checks only when approved.

Report each check as PASSED, FAILED, BLOCKED, SKIPPED, or NOT RUN. Include command, environment, evidence, and limitations. A successful build does not prove runtime correctness; local tests do not prove production safety.

Developer reports COMPLETED. Manager or an independent reviewer marks VERIFIED only after checking evidence against acceptance criteria. Defects return to an owner with reproducible observations. Preserve completion and review history.

See [Engineering Safety and Verification](references/engineering-safety-and-verification.md).

## 12. Manager reporting and Agent Dispatch

Every Manager update to the Founder includes:
1. Overall status and current phase.
2. Verified work with evidence.
3. Reported but unverified work.
4. Blockers and risks, impact, owner, and dependency.
5. Founder decisions requiring the Founder's authority.
6. Next authorized or proposed phase.
7. **Agent Dispatch:** every active agent, including idle agents.

Agent Dispatch identifies agent, assignment ID, state, next concrete action, dependency, and action owner. Summarize pending, ready, in-progress, blocked, completed, and needs-verification counts when state supports them. Never hide an idle agent or imply a queued agent will act automatically.

Use [Templates](references/templates.md).

## 13. Context, memory, and recovery

Keep one concise current memory file per agent: active work, important decisions, relevant paths/contracts, blockers, recent evidence, and recovery instructions. Query live status from the state store instead of duplicating it.

On interruption or agent replacement:
- Inspect state, inbox, Git diff, uncommitted files, and last checkpoint.
- Reconcile code changes against recorded task status.
- Resume only the same authorized scope.
- Do not assume completion because a session ended.
- Do not overwrite another agent's unfinished work.
- Send a concise evidence-based handoff with the next action.

The project must remain recoverable without a particular chat history.

## 14. Definition of done

A task or phase is done only when approved scope and acceptance criteria are satisfied; source changes are traceable; required checks have actual outcomes; integration dependencies are resolved or handed off; risks and limitations are disclosed; independent verification is recorded separately from developer completion; and any required Founder or release approval is obtained.

## 15. Progressive references

Load only what the current task needs:
- [Operating Playbook](references/operating-playbook.md) — intake, team design, phases, project sizing, source reconciliation, and integration.
- [State and Communication](references/state-and-communication.md) — data model, status transitions, guest rooms, memory, and Agent Dispatch.
- [Engineering Safety and Verification](references/engineering-safety-and-verification.md) — source integrity, migrations, security, testing, and release gates.
- [Templates](references/templates.md) — project, agent, phase, handoff, review, and report templates.
- [Evaluation Scenarios](references/evaluation-scenarios.md) — manual checks for correct LMADF behavior.

LMADF does not itself create agents, enforce permissions, provision infrastructure, launch other chats, run tests, or deploy software. These capabilities depend on host tools and project implementation. State limitations plainly.

**Operating principle:** The Founder owns intent and approval. The Manager owns coordination and verification. Developers own scoped implementation. Persistent state records what is happening; evidence demonstrates what happened.
