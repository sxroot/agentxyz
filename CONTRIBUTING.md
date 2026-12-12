# Contributing to Agent XYZ

Thank you for considering a contribution to Agent XYZ.

Agent XYZ publishes LMADF, a portable, instruction-only framework for coordinating AI coding agents. Contributions should make the framework clearer, safer, more practical, and easier to evaluate across different tools.

Before participating, please read the [Code of Conduct](CODE_OF_CONDUCT.md).

## What you can contribute

Useful contributions include:

- Improvements to LMADF instructions and reference playbooks.
- Better examples, templates, and evaluation scenarios.
- Clarifications for project intake, source-of-truth reconciliation, ownership, handoffs, Git collaboration, verification, and release safety.
- Documentation, installation guidance, and compatibility corrections.
- Reproducible bug reports and carefully scoped feature proposals.

The repository is a skill and documentation project, not a hosted agent orchestrator. Do not describe a capability as automatic or enforced unless the repository actually implements and verifies it.

## Before making a change

For a substantial change, open an issue first using the relevant issue form. Explain the problem and intended outcome so maintainers can discuss scope and compatibility before implementation.

Small typo fixes and clearly scoped documentation corrections can be submitted directly as a pull request.

Check existing issues and pull requests to avoid duplicating work. If an issue is already assigned or actively being addressed, coordinate with the maintainers before starting parallel work.

## Contribution workflow

1. Fork the repository.
2. Create a focused branch from the latest `main` branch.
3. Make the smallest coherent change that addresses the issue.
4. Keep unrelated refactors and formatting churn out of the change.
5. Validate the changed files using the checks below.
6. Commit with a clear, descriptive message.
7. Open a pull request against `main` using the repository pull request template.
8. Respond constructively to review feedback and update the pull request.

Suggested branch prefixes:

- `docs/` — documentation or examples.
- `feat/` — a new capability or workflow in the skill.
- `fix/` — a correction to existing behavior or guidance.
- `test/` — evaluation scenarios or validation improvements.
- `chore/` — repository maintenance.

## LMADF contribution principles

Changes to the skill should preserve these project principles:

- **Founder authority:** product intent, material decisions, and sensitive approvals remain with the Founder.
- **Manager accountability:** the Manager coordinates work, tracks dependencies, integrates changes, and independently verifies evidence.
- **Scoped implementation:** developer agents work only within explicit ownership and approved scope.
- **Source integrity:** establish which source, branch, build, data, and configuration are authoritative before implementation.
- **Contract-first coordination:** define shared interfaces and dependencies before parallel work relies on them.
- **Evidence-based status:** distinguish reported completion from independent verification and acceptance.
- **Risk-based approval:** destructive, security-sensitive, irreversible, and production actions require explicit authorization.
- **Honest capability claims:** instructions do not themselves enforce filesystem permissions, launch agents, run tests, or deploy software. State what depends on the host environment.

Prefer portable, host-neutral instructions. When a tool-specific example is necessary, label the relevant host and avoid implying that the same behavior is available everywhere.

Keep progressive disclosure in mind: put essential activation and operating rules in `lmadf/SKILL.md`; place detailed procedures in the appropriate reference file and link to it.

## Working with AI agents

AI-assisted contributions are welcome. The person submitting a contribution is responsible for its correctness, licensing, security, and compliance with this repository's policies.

If AI agents materially contributed to a change, briefly describe their role in the pull request when it helps reviewers understand the work. Review generated content rather than treating it as verified. Check factual claims, commands, links, code, YAML, and security implications.

Do not paste private project data, credentials, access tokens, customer information, or confidential prompts into public issues or pull requests. Use synthetic examples and redact logs.

## Validation checklist

Choose checks appropriate to the change.

For documentation and skill edits:

- Run `git diff --check`.
- Verify Markdown headings, links, paths, and code fences.
- Confirm every reference linked from `lmadf/SKILL.md` exists.
- Check that examples do not contradict the skill's role boundaries or approval rules.
- Review the relevant scenarios in `lmadf/references/evaluation-scenarios.md`.

For Agent Skills changes:

- Check that `lmadf/SKILL.md` retains valid YAML frontmatter with the required `name` and `description` fields.
- Keep the skill name consistent with its directory name.
- Keep the description concise and focused on when the skill should be used.
- Verify that referenced files are available and that the entry point remains understandable on its own.
- Where available, run a validator compatible with the open Agent Skills format.

For GitHub issue forms, validate YAML syntax and confirm that field types, required values, and labels are supported by GitHub.

This repository does not currently require an application build or test suite for documentation-only changes. Do not claim tests were run if they were not.

## Pull request expectations

A good pull request:

- Has one clear purpose and a descriptive title.
- Links the related issue when one exists.
- Explains the problem, proposed change, and user impact.
- Identifies important behavior, compatibility, or policy changes.
- Lists the checks actually performed and their results.
- Notes anything not tested or still uncertain.
- Does not include secrets, generated noise, unrelated files, or unlicensed third-party material.

Maintainers may request changes, ask for evidence, or close a contribution that is out of scope, unsafe, or inconsistent with the project's direction.

## Security issues

Do not report vulnerabilities in public issues or pull requests. Follow the private reporting instructions in [SECURITY.md](SECURITY.md).

## License

By submitting a contribution, you agree that it may be distributed under the repository's [MIT License](LICENSE). You retain ownership of your contribution while granting the permissions described by that license.
