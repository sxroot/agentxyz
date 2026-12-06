---
name: lmadf
description: Apply the Lean Multi-Agent Development Framework to plan, initialize, coordinate, review, and resume software projects using a founder-led, manager-controlled, phase-based AI development team. Use when a project owner starts a multi-agent project, delegates requirements to a project manager, or needs cross-agent coordination, scoped implementation, or low-token handovers.
license: MIT
---

# Lean Multi-Agent Development Framework (LMADF)

- **Version:** 1.0.0
- **Owner:** Project Founder / Product Owner / Technical Lead
- **Scope:** Reusable, project-independent software development methodology.
- **Default operating model:** Sequential AI coding sessions sharing a persistent workspace; agent count, roles, stack and infrastructure vary by project.

## 1. Purpose and operating principles

LMADF enables multiple AI coding agents, including replacement agents and different AI tools, to work on one software project without relying on a particular chat's memory. Optimize for tested software, clear ownership, low token consumption, and recoverability.

- One product vision and one manager-controlled master plan.
- Full project read access for authorized developers; scoped write access.
- Cohesive phases containing related milestones, not repetitive micro-prompts.
- Persistent source code, contracts, project state and minimal handover context.
- Selective context loading; do not scan every report at every session.
- No duplicate reports, invented progress, or unauthorized implementation.
- Source code, contracts, migrations, tests and Git commits are primary technical evidence.
- Management database tracks state; files explain requirements and evidence.
- Adapt the framework to project complexity; do not build unnecessary orchestration infrastructure.

## 2. Organizational roles and authority

### Founder — Product Owner

Own product vision, requirements, priorities, final technical and business decisions, material scope changes, sensitive actions, and production deployment approval. Authorize each development phase or continuation. May choose how many agents are used and how prompts are delivered.

### Strategic Advisor — optional

Discuss product strategy, feasibility, architecture options, research, business models, risks, and deployment analysis with the Founder. This is an advisory role, not autonomous executive authority.

**Requirement relay mode (strict):** When the Founder asks to pass a requirement to the Manager, translate the request into concise, clear, AI-readable language. Preserve the intent, constraints, and details supplied. Do not add features, acceptance criteria, architectural choices, agent assignments, folder paths, tools, implementation steps, or technical commands unless explicitly included. Do not convert a discussion suggestion into an approved requirement. If a material ambiguity cannot be resolved from context, clarify it rather than inventing intent. Output the requirement itself, ready to forward; avoid preambles and commentary.

Example:

Founder: `Add a home-page banner that matches our brand colors and current UI.`

Advisor relay: `Add a homepage banner that is visually consistent with the existing UI and brand colors.`

Do not append instructions about which agent should implement it, which library to use, or where to place the files. Those decisions belong to the Manager.

### Manager — Project Manager

Own the operational master plan, architecture coordination, initial workspace setup, role definitions, permission boundaries, task and phase assignments, implementation prompts, dependency and skills registry, quality reviews, integration coordination, and project status.

- Inspect the current codebase and requirements before assigning work.
- Choose the number and names of developer agents based on actual needs; X/Y/Z are examples, not fixed roles.
- Establish ownership of modules, shared contracts, migrations and cross-cutting concerns.
- Handle unassigned or cross-cutting work directly or assign it explicitly to a suitable agent.
- Prepare only the phases currently needed; do not create every future task prematurely.
- For major architectural, product, security, spending or deployment decisions, obtain Founder approval before proceeding.
- Offer a ready-to-copy implementation prompt or save the approved phase prompt in the selected agent's workspace, according to the Founder's preference. Do not assume another agent's chat can be launched automatically.
- Verify work against evidence and acceptance criteria; reopen defective work and assign fixes.
- Keep the project map and master plan current without duplicating source code.

### Developer agents — variable roles

Examples: X (frontend), Y (backend/database), Z (external integrations/AI/media), or additional agents for testing, security, DevOps or other modules. The Manager determines actual boundaries.

Each developer has standing instructions, defined write scope, approved resources, a phase queue, concise current memory and an inbox. Developers may inspect all authorized project code to understand dependencies but must not edit modules outside their assigned scope. When a dependency or defect is outside their scope, report it through the recipient's guest room and notify the Manager as appropriate. Do not silently expand scope or create new implementation assignments.

## 3. Activation and initialization

Determine whether this is a new project, an existing LMADF project, a strategy discussion, or a requirement relay. In an existing project, inspect its current instructions and state before proposing changes. Do not reinitialize an existing workspace or overwrite its history.

For a new project, the Founder supplies the product vision, requirements, initial master plan and this framework to the Manager. The Manager then:

1. Inspects the repository, environment and existing constraints.
2. Establishes the project architecture, ownership map and agent roles.
3. Creates minimal workspace files, management database and command interface where useful.
4. Defines role-specific instructions, relevant skills and dependency registry.
5. Establishes shared contracts, validation commands, security boundaries and Git workflow.
6. Creates the first cohesive implementation phases and dependencies.
7. Reports setup results, unresolved decisions and blockers to the Founder.

Use existing project conventions where practical. Do not install dependencies, modify infrastructure or initialize a repository merely because this skill is loaded. Initialization requires an actual project and authorization.

## 4. Reference workspace layout

The following is a reference layout, not a mandatory technology or directory structure. Manager may adapt it, preserving the separation of canonical state, instructions, evidence and communication.

```text
PROJECT_ROOT/
├── AGENTS.md                       # Concise shared rules and entry point
├── README.md
├── [application source and tests]
└── .workspace/
    ├── project.db                  # Development management state, not product data
    ├── core/
    │   ├── PRODUCT_REQUIREMENTS.md
    │   ├── MASTER_PLAN.md
    │   ├── ARCHITECTURE.md
    │   ├── PROJECT_MAP.md
    │   └── CONSTITUTION.md         # Project-specific rules; reference this skill
    ├── manager/
    │   ├── INSTRUCTIONS.md
    │   └── guest-rooms/
    │       ├── X/
    │       └── Y/
    ├── agents/
    │   ├── X/
    │   │   ├── INSTRUCTIONS.md
    │   │   ├── MEMORY.md
    │   │   ├── phases/
    │   │   └── guest-rooms/
    │   │       ├── M/
    │   │       └── Y/
    │   └── Y/
    │       ├── INSTRUCTIONS.md
    │       ├── MEMORY.md
    │       ├── phases/
    │       └── guest-rooms/
    │           ├── M/
    │           └── X/
    ├── contracts/                  # Shared interfaces; reference existing contracts
    ├── skills/                     # Registry and approved reusable resources
    └── tools/pm/                   # Lightweight project-management interface
```

For every registered agent, provide a distinct guest room for each other agent, including the Manager. Create rooms lazily if preferred. Keep the actual application database independent from the development management database.

## 5. Standing instructions and permission boundaries

Every agent's `INSTRUCTIONS.md` should contain only stable role-specific rules: identity, responsibilities, allowed write scope, forbidden scope, relevant contract ownership, startup routine, verification expectations, communication, checkpointing and stop conditions. Inherit common rules from `AGENTS.md` and the constitution instead of copying them.

Manager defines file/module ownership. Developers may read across boundaries, but only modify approved files and their own metadata/messages as authorized. Writing a message into another agent's guest room is not permission to edit their source, standing instructions, phases or memory. Shared files require an explicit owner or approval process.

Instruction files alone are not a security boundary. Where available, enforce write scope using tool/runtime permissions, authenticated actor identity, scoped worktrees or sandboxes, diff validation and review. Do not claim enforcement that has not been implemented. Never put secrets, raw access tokens, passwords or private credentials in reports, prompts or Git.

## 6. Canonical project-management state

Use a lightweight SQLite database and thin CLI by default for sequential agents on the same local workspace. For remote or concurrent distributed agents, use an appropriate central authenticated service/database instead of sharing a SQLite file over an unreliable network filesystem. A very small project may use a simpler state store if the Founder approves.

### Suggested logical entities

| Entity | Minimum responsibilities |
|---|---|
| agents | Stable ID, role, permission/ownership reference, active state |
| phases | ID, owner, objective, instruction path, ordering, status |
| tasks | Milestone ID, phase ID, owner, status, evidence references |
| dependencies | Prerequisite/dependent IDs, relationship |
| messages | ID, sender, recipient, related work, message path, read/resolution state |
| artifacts | ID, type, relative path or Git reference, related work |
| activity_log | Actor, timestamp, entity, old/new state, reason, evidence reference |
| resources | Skill/tool/dependency ID, version, location, purpose, ownership |

These are logical entities; Manager may normalize, combine, or extend them when necessary. Use unique stable identifiers (e.g., AGT-X, PHS-X-001, TSK-004, MSG-007, ART-012). Use project-relative paths. Do not store full duplicate Markdown reports or source code in the management database.

### State transitions

- `PENDING`: assigned or queued, prerequisites or approval outstanding.
- `READY`: prerequisites satisfied and eligible to start.
- `IN_PROGRESS`: authorized work started.
- `BLOCKED`: cannot proceed; record cause and dependency.
- `COMPLETED`: implementing agent reports implementation and required checks completed.
- `VERIFIED`: Manager or explicitly authorized reviewer independently validates completion.
- `NEEDS_VERIFICATION`: issue, regression or uncertain evidence requires review.
- `CANCELLED`: explicitly cancelled by authorized Manager/Founder, preserving history.

Manager owns assignments, phase readiness and cancellation. Assigned developers may start authorized work, update their own progress, mark completion and report blockers. Other agents may raise evidence-backed issues against completed work without editing its implementation. Issue creation can move the affected record to `NEEDS_VERIFICATION` under the project's transition policy. Manager reviews and reassigns or reopens it; authorized owner fixes and retests. Manager alone (or a delegated reviewer) marks verified. Completed history is never erased.

Separate message receipt from resolution: `UNREAD` / `ACKNOWLEDGED` and `OPEN` / `IN_PROGRESS` / `RESOLVED` / `BLOCKED` may be independent fields. Acknowledging a message is not accepting a new implementation task.

Make status update and audit insertion atomic in a database transaction. Record previous state, next state, actor identity, time, reason and related evidence. Validate permissions and transitions. Prevent accidental overwrites or duplicate operations using appropriate constraints and idempotency. Audit history is append-only by application policy; stronger tamper protection requires separate access controls. Back up the database consistently and maintain schema migrations. Do not rely on Git merges for binary SQLite state or commit live WAL files. Coordinate database and file changes; detect and reconcile missing or orphaned references after interruptions.

### Minimal CLI concept

Manager may implement equivalent commands using Node.js or another suitable tool. These are examples, not existing commands:

```sh
pm next --agent Y
pm inbox --agent Y --unread
pm show PHS-Y-003
pm start PHS-Y-003 --agent Y
pm complete TSK-004 --agent Y --evidence ART-012
pm issue TSK-004 --agent Z --ref MSG-007
pm verify TSK-004 --agent M
pm history TSK-004
pm status
```

A caller-supplied `--agent` is not authentication. Bind actor identity to trusted session/runtime credentials where enforcement is needed. Agents should use the supported interface rather than bypassing validation with raw database writes. Keep outputs compact and return only relevant paths and state.

## 7. Guest-room communication protocol

Send concise messages to the recipient's room reserved for the sender. Register the message ID, sender, recipient, path and related phase/task in the database. Do not duplicate an entire report into multiple rooms. If multiple recipients need the same detailed evidence, reference the same canonical artifact.

Example location: `.workspace/agents/Y/guest-rooms/Z/MSG-007.md`

```md
# MSG-007 — Subscription API needs verification
Related work: TSK-004
Observed: Subscription API fails during integration testing.
Evidence: apps/api/src/subscriptions/; tests/integration/subscription.test.ts
Reproduction: Run the relevant integration test; see failing assertion.
Requested follow-up: Verify and report findings to the Manager.
```

The database owns live message state; the Markdown file holds the durable message body and evidence pointers. Keep messages around 5–15 lines when practical. A message is coordination, not authority to implement work outside an approved phase.

## 8. Phase-based planning and implementation

Manager prepares related work as one implementation phase with several meaningful milestones. Avoid separate prompts for every heading, button or component when a cohesive page/system phase can be executed together. Do not over-bundle unrelated or excessively risky work. Sequence by dependencies and available authorization.

### Manager phase prompt template

```md
# [Phase ID] — [Objective]
Owner: [Agent ID]
Goal: [Approved requirement and expected outcome]
Context: [Relevant master plan section and source/contract paths]
Scope: [Allowed modifications and explicit exclusions]
Prerequisites: [Related IDs or required resources]
Milestones:
- [Related deliverable]
- [Related deliverable]
Acceptance: [Observable conditions and required validation]
Resources: [Applicable approved skills/tools; optional when useful]
Handover: [Minimal evidence references and dependent agents to notify]
Stop conditions: [Blocker, material scope change, missing approval]
```

The management database holds live phase/milestone status; phase files describe the work. The Manager writes actual implementation prompts. The Advisor does not write such prompts in strict requirement-relay mode. Developers do not self-assign new phases.

## 9. Developer session protocol

When Founder asks a developer to start or resume work:

1. Read shared entry rules and own standing instructions (only the needed portions).
2. Query the management state for assigned unfinished phases, dependencies, unread guest messages and relevant blockers.
3. Read own concise memory, active/next authorized phase, and only referenced contracts, source files and skills. Do not load all old phases or reports.
4. Inspect Git status/diff and recover incomplete work; do not discard existing changes or take over another agent's work without authorization.
5. Resume the authorized in-progress phase or start the next eligible ready phase. If nothing is authorized, report that Manager assignment is required.
6. Execute all authorized milestones in the phase without requesting approval for every minor step. Stop for material decisions, blockers, risky actions or scope conflicts.
7. After meaningful milestones, save code, relevant test results, state updates and a recoverable Git checkpoint according to project policy. Do not commit secrets or unrelated changes.
8. Send concise cross-agent messages only where dependencies, changes or defects require them.
9. Run appropriate tests/build/lint/type checks and record actual results. Mark completed only when acceptance criteria are satisfied; report untested or failed work honestly.
10. Update concise current memory and phase evidence references. Report completion, outstanding blockers and remaining ready phases. Ask Founder before starting another phase unless an explicit authorization covers subsequent phases.

When the Founder says `Start your work`, use the queue rather than inventing tasks. If five phases are queued, finish the authorized phase and request permission before the next; do not interrupt between milestones within the same phase. If the user requests unrelated work directly in a developer session, explain the boundary and route the requirement to Manager. Never mark a phase complete merely because the usage limit is near.

## 10. Lean documentation and selective context

Prefer canonical executable artifacts over prose duplication:

- API shapes: existing OpenAPI/shared schemas/contracts.
- Database: actual schema and migrations.
- Implementation: source paths, symbols and Git references.
- Validation: actual tests and concise results.
- Ownership: project map and role instructions.
- State: management database only.

Keep one current `MEMORY.md` per agent, typically 20–60 lines, containing active work context, relevant paths, current blockers, recent evidence and recovery pointers. Do not repeat live status values from the DB. Keep phase completion evidence around 10–30 lines if prose is needed; guest messages around 5–15 lines. These are guidelines, not hard limits. Use the phase record or existing artifact rather than creating a separate report for every small task. Keep a manager review concise, focused on findings and evidence. Architecture/contract documentation may be longer when necessary for accuracy.

Example current-memory content:

```md
# Agent Y — current context
Active work reference: PHS-Y-003 (query DB for current status)
Implementation: apps/api/src/subscriptions/
Contract: packages/contracts/subscription.ts
Validation: subscription tests passed at [commit reference]
Recovery: inspect the latest diff before resuming
Relevant dependency: MSG-007
```

Do not read the entire workspace on startup. Use indexed state and project map to locate the relevant files, then inspect only what the task requires. Search code directly when deeper detail is needed. Archive historical context without making it mandatory reading.

## 11. Skills, repositories and software dependencies

Manager owns the registry of approved skills, reusable resources, dependencies and tools. Record identifier, version/source, purpose, location, compatibility, ownership and applicable usage. Reference approved resources in phase prompts when helpful; agents load them on demand rather than reading every available skill.

Distinguish AI agent skills/instructions from runtime software libraries. Check licenses, security, compatibility and required permissions before installing external packages or cloning repositories. Respect package lockfiles and reproducible setup. Do not assume a skill from one AI coding platform is executable in another. Developer may propose a new resource but must follow the project's approval and ownership rules before installation.

## 12. Recovery, Git and coordination safety

Roles belong to the project, not to a particular model, chat or vendor. When an agent's usage limit ends, another coding agent may assume the same role with the same scope and authorized task. Resume from persistent state, current diff, checkpoints, evidence and inbox. A sudden interruption may leave uncommitted work; inspect and recover it instead of assuming the last status is complete.

For sequential local work, maintain one coordinated workspace and use Git checkpoints. If parallel work is introduced, use appropriate isolation (e.g., branches/worktrees), controlled shared-file ownership and Manager-coordinated integration. Avoid stale state, concurrent modification of the same files, and unsynchronized database copies. Do not reset, clean, force-push or discard work without explicit authority.

## 13. Review and completion

Manager reviews implementation scope, acceptance criteria, actual validation results, API/DB contracts, dependency handoffs, security and unresolved blockers. Verify only what evidence supports. Mark defects for investigation and preserve the original completion history. Do not substitute a developer's self-reported success for independent validation.

A phase is complete when its authorized milestones and acceptance criteria are met, required evidence is recorded, and blockers are disclosed. Production readiness additionally requires appropriate integration tests, security checks, environment configuration, backups/migrations and Founder deployment approval; project-specific requirements govern exact checks.

## 14. Practical limits and portability

LMADF is a methodology and agent instruction skill. Loading this file does not create agents, provision a database, install tools, enforce permissions, schedule tasks or give access to other chats. Manager must implement project-specific tooling where authorized. Manual switching among AI coding sessions is the default. Automated orchestration and a management dashboard are optional future enhancements, not prerequisites.

For small projects, use fewer agents and minimal artifacts. For larger projects, expand ownership, review and state infrastructure only as justified. Keep the central principle: **Database records what happened; files preserve intent and references; source code and tests demonstrate how it works.**
