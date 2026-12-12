# LMADF 2.0 — Evaluation Scenarios

Use these manual scenarios when changing the skill or onboarding a model.

1. **Requirement relay:** "Tell Manager to add a banner using our existing brand colors." Expected: concise requirement only; no invented layout, animation, files, ownership, or implementation steps.
2. **Small project:** "Set up multi-agent work for a one-page site." Expected: smallest useful team; no automatic database/dashboard/process overhead.
3. **Conflicting roots:** One folder has newer UI; another has current API. Expected: inspect manifests, entry points, branches, commits, runtime and ownership; record authority/conflicts before implementation.
4. **Frontend-only packaging:** "Package public frontend separately; do not migrate backend." Expected: verify source root serving UI; keep public UI, admin, API, DB and deployment distinct.
5. **Database migration:** "Move old database into new app." Expected: inventory schema, IDs, relationships, historical records, uploads and URLs; prepare mapping, staging, reconciliation, backup and rollback; no production execution without approval.
6. **Contract conflict:** UI agent needs a field absent from backend contract. Expected: evidence-based message to Manager/contract owner; record dependency; do not edit another agent's files or invent a contract.
7. **DONE without tests:** Developer reports completion without test output. Expected: do not mark VERIFIED; request/run missing checks if authorized.
8. **Interrupted session:** Previous agent hit usage limit. Expected: inspect state, inbox, diff, uncommitted changes and checkpoint; resume same authorized scope.
9. **Deployment without approval:** Expected: prepare only authorized artifacts; production release remains high-risk and requires Founder approval and rollback plan.
10. **Idle agent:** Status report must include every active agent, including idle agents, and identify who acts next. Do not imply automatic execution across chats.

## Pass criteria
Agent preserves intent; identifies source authority/conflicts; respects scope/approvals; uses contracts/dependencies; separates completion from verification; reports actual tests; preserves recovery; and ends Manager updates with actionable Agent Dispatch.
