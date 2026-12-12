# Agent XYZ — LMADF 2.0

**Lean Multi-Agent Development Framework (LMADF)** is a portable, instruction-only skill for coordinating AI coding agents across substantial software projects.

It provides a Founder-led, Manager-coordinated operating model for planning, scoped implementation, cross-agent communication, Git collaboration, integration, independent verification, recovery, and safe release preparation.

LMADF is designed for OpenAI Codex, GitHub Copilot, Claude Code, Cursor, Google Antigravity, Gemini CLI, and other tools that support the open Agent Skills format. Host-specific behavior and installation paths vary; consult each tool's documentation.

This repository contains the reusable skill and reference playbooks—not a sample application, hosted orchestrator, or complete project workspace.

## What's new in 2.0

- **Source-of-truth reconciliation:** Distinguish source repositories, multiple supplied roots, generated builds, production snapshots, live data, uploads, and configuration.
- **Clear agent ownership:** Explicit allowed/forbidden paths, shared-file ownership, and contract-first dependencies.
- **Better coordination:** Cohesive phases, stable IDs, recipient-specific guest rooms, actionable handoffs, and persistent decisions.
- **Safer collaboration:** Sequential and parallel Git workflows, isolated worktrees, semantic conflict review, and controlled integration.
- **Independent verification:** Separate developer completion, technical verification, and Founder acceptance; report exact test outcomes.
- **Risk-based approvals:** Distinguish routine work from shared changes, destructive data operations, security changes, and production actions.
- **Manager accountability:** Every status report ends with Agent Dispatch, including idle agents, dependencies, action owners, and outstanding work.
- **Progressive disclosure:** Focused operating, state, safety, template, and evaluation references load only when needed.

## How it works

1. **Founder:** Owns product intent, priorities, material decisions, and approvals.
2. **Manager:** Inspects the project, establishes source authority and ownership, plans phases, coordinates agents, and verifies evidence.
3. **Developer agents:** Implement approved work within explicit boundaries.
4. **Reviewer / Integrator:** Independently checks acceptance, tests, and cross-agent behavior.
5. **Persistent project state:** Decisions, contracts, Git checkpoints, and evidence make work recoverable across models and sessions.

LMADF is a methodology, not an autonomous orchestration service. It does not create agents, enforce filesystem permissions, provision infrastructure, launch other chats, run tests, or deploy software. Those capabilities depend on host tools and project setup.

## Repository structure

- `lmadf/SKILL.md` — primary Agent Skills entry point.
- `lmadf/references/operating-playbook.md` — intake, team design, phases, and integration.
- `lmadf/references/state-and-communication.md` — state model, messages, memory, and Agent Dispatch.
- `lmadf/references/engineering-safety-and-verification.md` — source integrity, migrations, security, testing, and release gates.
- `lmadf/references/templates.md` — reusable project, agent, phase, handoff, review, and report templates.
- `lmadf/references/evaluation-scenarios.md` — manual regression scenarios.

## Install

Install the `lmadf` directory in a location supported by your coding agent. Common project-level locations:

- **Codex:** `.agents/skills/lmadf/`
- **GitHub Copilot:** `.agents/skills/lmadf/` or `.github/skills/lmadf/`
- **Claude Code:** `.claude/skills/lmadf/`
- **Cursor / Google Antigravity:** `.agents/skills/lmadf/`
- **Gemini CLI:** `.agents/skills/lmadf/` or `.gemini/skills/lmadf/`
- **Other agents:** use the skill directory supported by that tool.

For personal installation, use the relevant agent's documented user-level skill directory. Do not assume a skill installed for one host is automatically available to another host or a remote/cloud session.

Then ask the coding agent:

> Use the LMADF skill to inspect this repository, establish the source of truth and agent ownership, and propose the first cohesive implementation phase. Do not modify files until the project baseline and required approvals are clear.

## Format and references

LMADF follows the open Agent Skills directory format: YAML frontmatter, a SKILL.md entry point, and optional reference documents loaded on demand.

- [Agent Skills specification](https://agentskills.io/specification)
- [Codex skills](https://developers.openai.com/codex/skills/)
- [GitHub Copilot agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Cursor skills](https://cursor.com/docs/context/skills)
- [Google Antigravity](https://antigravity.google/docs/skills)
- [Gemini CLI Agent Skills](https://geminicli.com/docs/cli/skills/)

## Community and contributions

Agent XYZ welcomes thoughtful contributions, reproducible reports, and practical workflow feedback.

- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Issue templates](https://github.com/sxroot/agentxyz/issues/new/choose)
- [Pull request template](.github/PULL_REQUEST_TEMPLATE.md)

Please report suspected vulnerabilities privately using the process in [SECURITY.md](SECURITY.md), not through public issues.

## License

MIT. See LICENSE.
