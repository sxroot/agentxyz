# LMADF 2.0 — Operating Playbook

Load this reference when initializing or coordinating a substantial project. Keep the main SKILL.md as the entry point and load only relevant sections.

## 1. Choose the smallest useful model

| Project shape | Recommended coordination |
|---|---|
| Small, single-module change | One agent, short task brief, Git diff, relevant tests |
| Medium project / several modules | Manager, scoped agents, ownership map, phase queue, shared contracts, handoffs |
| Large / long-running project | Manager, domain agents, independent QA/integration, canonical state, decision log, dependency graph, staged releases |
| Distributed / concurrent team | Isolated worktrees or branches, authenticated central state, integration owner, explicit commit handoffs |

Do not add a database, dashboard, CLI, repository, or more agents simply because the framework describes them.

## 2. Evidence-led project intake

Manager inspects:
- Product brief, current requirements, and approved decisions.
- Repository roots, branches, commit SHAs, Git status, remotes, and uncommitted changes.
- Relevant folder tree, entry points, manifests, lockfiles, runtime versions, build scripts, and test commands.
- API routes, schemas, database models, migrations, jobs, and external integrations.
- Public frontend, admin UI, backend services, and shared packages as distinct surfaces.
- Deployment configuration, environment-variable names (never secret values), storage, uploads, and media URL conventions.
- Production behavior only when access is authorized and necessary.

### Source-of-truth register

| Domain | Candidate source | Authority | Evidence / commit | Known drift | Owner |
|---|---|---|---|---|---|
| Public frontend | Repository or folder | Confirmed / provisional | Branch and SHA | Differences | Agent |
| Admin UI | Repository or folder | Confirmed / provisional | Branch and SHA | Differences | Agent |
| API/backend | Repository or folder | Confirmed / provisional | Branch and SHA | Differences | Agent |
| Database schema | Migrations and schema snapshot | Confirmed / provisional | Migration version | Unmapped fields | Agent |
| Media/uploads | Storage and URL mapping | Confirmed / provisional | Sample paths | Missing files | Agent |
| Production | Read-only observation | Reference unless approved | Date and evidence | Manual changes | Manager |

Do not mark a source confirmed because its folder name looks correct. Inspect manifests, entry points, imports, routes, and runtime behavior. If a local app is running, establish which source root serves it before treating its UI as the intended baseline.

If two source packages have different purposes, keep them separate in the intake record. A new public UI and a legacy backend may be separate deliverables until an integration phase. Never silently replace the requested UI with an older or unrelated frontend.

### Evidence labels

- **CONFIRMED:** Directly supported by repository, runtime, or owner evidence.
- **PROVISIONAL:** Best current interpretation, still requiring validation.
- **UNKNOWN:** Evidence is missing.
- **CONFLICT:** Sources disagree and authority is unresolved.
- **APPROVED DECISION:** Founder explicitly chose a direction.

Never turn UNKNOWN, PROVISIONAL, or CONFLICT into a fact in an implementation prompt.

## 3. Requirement-to-work traceability

Use this chain:

**Requirement → decision (if needed) → phase → task → owner → dependency → acceptance criteria → validation evidence → verification.**

Manager preserves original intent, distinguishes explicit requirements from assumptions, identifies affected user journeys/modules/data/integrations, and asks the Founder only about material ambiguity or trade-offs. Brainstorming is not an approved feature.

## 4. Team and ownership design

| Role | Typical ownership | Typical exclusions |
|---|---|---|
| Frontend / UI | Public pages, components, styling, browser interactions | API internals, DB migrations, production configuration |
| Backend / API | Server routes, services, validation, API contracts | Unapproved public UI redesign |
| Database / migration | Schema mapping, migration scripts, data reconciliation | Unrelated UI or business-rule changes |
| Integrations / AI | External APIs, webhooks, AI orchestration, retries | Unrelated core UI/backend changes |
| QA / reviewer | Test strategy, reproduction, regression checks, evidence | Editing implementation under review unless reassigned |
| DevOps / release | CI, deployment, environment, observability, rollback | Production actions without approval |

Small projects may combine roles; large projects may split them. Every file/module has one accountable owner. Each agent receives a stable ID, allowed and forbidden paths, shared-file rules, contracts, dependencies, active phase, verification expectations, communication route, and stop conditions.

## 5. Contract-first parallel work

Before dependent agents work in parallel, define relevant:
- API request/response shapes and error behavior.
- Shared types and validation rules.
- Database fields, nullability, defaults, ownership, and migration order.
- Event/webhook payloads, retries, idempotency, and failure behavior.
- Frontend loading, empty, success, and error states.
- Asset naming, upload ownership, storage path, and public URL behavior.

A contract change identifies affected consumers, owner, compatibility impact, and coordinated updates. Manager updates dependencies and notifies agents. No agent guesses an undocumented contract.

## 6. Phase lifecycle

DRAFT → PENDING_APPROVAL → READY → IN_PROGRESS → COMPLETED → NEEDS_VERIFICATION → VERIFIED → ACCEPTED (when Founder acceptance is required).

BLOCKED and CANCELLED are valid side states. Not every project needs every label. Do not collapse developer completion, technical verification, and Founder acceptance into one status.

A phase groups related tasks. Finish its authorized milestones before requesting the next phase, unless a blocker or approval gate requires stopping.

## 7. Integration workflow

Manager or Integrator:
1. Confirms each contributing agent's base commit and changed paths.
2. Checks contracts and dependencies against the current plan.
3. Integrates in dependency order, not merely completion order.
4. Reviews conflicts semantically, including behavior and data meaning.
5. Runs combined build and relevant integration/regression tests.
6. Checks source, generated assets, configuration, and data boundaries.
7. Records integrated commit and evidence.
8. Reassigns defects with reproducible reports.
9. Updates source-of-truth register and project map if architecture changed.

A successful merge or file copy alone is not integration completion.

## 8. Decision log

For each material decision record: ID/date, question, options, evidence/constraints, chosen option and reason, decision owner, explicit approval state, affected modules/agents/contracts/phases, and revisit condition. Do not overwrite old decisions; supersede them with a linked new record.

## 9. Manager operating loop

At session start:
1. Read project entry point and master plan.
2. Query current phase/task state and recent activity.
3. Check new or unresolved guest-room messages.
4. Inspect changed paths and evidence relevant to the active phase.
5. Reconcile reported status against code, commits, tests, and handoffs.
6. Resolve dependency conflicts and determine what is READY.
7. Assign the next cohesive phase or request Founder approval.
8. Update dispatch and decision log.

At session end, separate verified from unverified work, record blockers/owners, update dependencies/messages, and state exactly which agent must act next. Include every active agent in Agent Dispatch, including idle agents. Manual sessions do not run automatically.

## 10. Replacement-agent handover

Provide only:
1. Shared entry instructions.
2. Role instructions and write scope.
3. Current assignment and acceptance criteria.
4. Relevant project map and contracts.
5. Current memory and unresolved messages.
6. Git branch, base commit, current diff, and checkpoint.
7. Required test commands and environment constraints.

Do not require the replacement to read the entire chat archive or every historical report.
