# LMADF

The Lean Multi-Agent Development Framework (LMADF) is an instruction-only AI agent skill for organizing larger software projects. It gives a project owner a practical way to define founder, manager, and developer responsibilities; split work into authorized phases; preserve decisions and evidence; and coordinate coding agents across sessions.

This repository contains the skill, not an application project. The skill is designed for Codex, GitHub Copilot, and other tools that support the open Agent Skills format. It does not create agents, enforce permissions, provision infrastructure, or deploy software; the host tool and project owner remain responsible for those actions.

## Install

Install the `lmadf` directory in a skills location supported by your coding agent:

- **Codex:** For a project, copy it to `.agents/skills/lmadf/`. For a personal skill, use `%USERPROFILE%\.agents\skills\lmadf\` on Windows or `~/.agents/skills/lmadf/` on macOS/Linux.
- **GitHub Copilot:** Project skills can use `.agents/skills/lmadf/` or `.github/skills/lmadf/`. Personal skill locations vary by Copilot surface; check the current Copilot documentation.
- **Other agents:** Use the skill directory supported by that tool. The format is documented at [agentskills.io](https://agentskills.io/specification).

Then ask the coding agent to use the **LMADF** skill for the project. Adapt its roles, state store, and workflow to the project rather than adopting every artifact by default.

## References

- [Agent Skills specification](https://agentskills.io/specification)
- [Codex skills documentation](https://developers.openai.com/codex/skills/)
- [GitHub Copilot agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)

## License

This skill is available under the MIT License. See [LICENSE](LICENSE).
