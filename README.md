# LMADF: Multi-Agent AI Coding Skill for Codex, GitHub Copilot, Claude Code, Cursor, Antigravity, Gemini CLI, and Xcode

The **Lean Multi-Agent Development Framework (LMADF)** is a portable, instruction-only AI agent skill for planning and coordinating larger software projects with **OpenAI Codex**, **GitHub Copilot**, **Claude Code**, **Cursor**, **Google Antigravity**, **Gemini CLI**, and other coding agents that support the open Agent Skills format. It helps project owners organize agentic software development with clear roles, scoped ownership, approval-based phases, persistent project state, evidence-based reviews, and recoverable handoffs.

This repository contains the reusable skill only—not a sample application or a complete project workspace.

## Who LMADF is for

LMADF is intended for founders, technical leads, and teams using one or more AI coding agents on a substantial project. It is especially useful when work spans multiple modules, contributors, sessions, or implementation phases and needs clear approval, handoff, and verification.

For a small, single-agent task, use the parts that help and skip unnecessary management files or tooling.

## What the skill helps with

- Define project-owner, manager, and developer-agent responsibilities.
- Break approved outcomes into cohesive phases with clear scope and acceptance evidence.
- Coordinate parallel or sequential coding work without losing decisions between sessions.
- Track project state, dependencies, handoffs, and blockers using lightweight artifacts.
- Review implementation and validation claims without overstating what was verified.
- Recover safely from interruptions while preserving existing work.

## How it works

The project owner supplies the vision and approves material decisions. A project manager coordinates architecture, ownership, phases, dependencies, and review. Developer agents work within approved scopes and report implementation evidence. The exact team, tools, state store, and workflow are adapted to each project's size and environment.

LMADF is a methodology, not an autonomous orchestration service. It does not create agents, enforce filesystem permissions, provision infrastructure, or deploy software. Those capabilities depend on the host platform and project setup.

## Supported agents and environments

The following tools document support for Agent Skills or the open Agent Skills format:

- **OpenAI Codex**
- **GitHub Copilot**
- **Claude Code**
- **Cursor**
- **Google Antigravity**
- **Gemini CLI**

**Apple Xcode** supports coding agents and MCP integrations. Apple's documentation does not currently establish direct `SKILL.md` loading, so use LMADF in Xcode through a connected agent that supports Agent Skills, or provide it as project guidance.

## Install

Install the `lmadf` skill directory in a location supported by your coding agent:

- **Codex:** For a project, copy it to `.agents/skills/lmadf/`. For a personal skill, use `%USERPROFILE%\.agents\skills\lmadf\` on Windows or `~/.agents/skills/lmadf/` on macOS/Linux.
- **GitHub Copilot:** Project skills can use `.agents/skills/lmadf/` or `.github/skills/lmadf/`. Personal skill locations vary by Copilot surface; check the current Copilot documentation.
- **Claude Code:** For a project, use `.claude/skills/lmadf/`.
- **Cursor and Google Antigravity:** Use `.agents/skills/lmadf/` for project-level skills.
- **Gemini CLI:** Use `.agents/skills/lmadf/` or `.gemini/skills/lmadf/`.
- **Xcode:** Provide the skill to a connected Agent Skills-compatible agent or include it as project guidance; direct native loading is not verified.
- **Other agents:** Use the skill directory supported by that tool. The format is documented at [agentskills.io](https://agentskills.io/specification).

Then ask your coding agent to use the **LMADF** skill to organize the project. Adapt its roles, state store, and workflow to the project rather than adopting every artifact by default.

## References

- [Agent Skills specification](https://agentskills.io/specification)
- [Codex skills documentation](https://developers.openai.com/codex/skills/)
- [GitHub Copilot agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Cursor agent skills](https://cursor.com/docs/context/skills)
- [Google Antigravity agent skills](https://antigravity.google/docs/skills)
- [Gemini CLI Agent Skills](https://geminicli.com/docs/cli/skills/)
- [Apple Xcode coding agents](https://developer.apple.com/xcode/)

## Search terms

AI coding agent skill, multi-agent software development, agentic coding workflow, AI project management, phase-based development, Codex skill, GitHub Copilot skill, Claude Code skill, Cursor skill, Google Antigravity skill, Gemini CLI skill, Xcode coding agents, cross-agent coordination.

## License

This skill is available under the MIT License. See [LICENSE](LICENSE).
