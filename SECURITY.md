# Security Policy

The Agent XYZ project takes security reports seriously. This policy explains which versions are considered for security fixes and how to report a suspected vulnerability responsibly.

## Supported versions

| Version | Security support |
|---|---|
| Latest released version | Supported |
| Current `main` branch | Supported for fixes under active development |
| Older releases | Best effort; upgrade to the latest release before requesting a fix |

Security fixes are prioritized for the latest release. A fix may be released as a patch update or included in the next planned release.

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues, discussions, pull requests, or social media.**

Use GitHub's private vulnerability reporting flow:

1. Open the repository's **Security** tab.
2. Choose **Report a vulnerability** if that option is available.
3. Provide a concise description, affected version or commit, impact, and safe reproduction details.
4. Include a proof of concept only when it is necessary and safe to do so.

If private vulnerability reporting is not available, contact the repository owner privately through:

- https://github.com/sxroot

Do not include secrets, real user data, or credentials in a report. Redact sensitive values and use synthetic examples where possible.

## What to include

A useful report may include:

- Affected version, commit, file, or workflow.
- The security impact and conditions required to trigger it.
- Reproduction steps or a minimal proof of concept.
- Logs or screenshots with secrets and personal data removed.
- Any known mitigation or workaround.

Reports about unsafe defaults, instruction injection, privilege assumptions, data exposure, or misleading security guidance in the LMADF skill are relevant when they create a plausible security risk for users of the project.

## Response and disclosure

The maintainers aim to:

- Acknowledge a report within **5 business days** where reasonably possible.
- Provide a status update at least every **10 business days** while an investigation remains active.
- Assess severity, affected versions, and practical impact.
- Coordinate a fix or mitigation and a responsible disclosure timeline with the reporter.

These are response targets, not guaranteed service-level commitments. Complex reports may require additional investigation.

Please allow maintainers a reasonable opportunity to investigate and prepare a fix before public disclosure. Coordinated disclosure timing will be discussed with the reporter. The project does not currently promise a bug bounty.

## Scope

Examples of potentially in-scope issues:

- A vulnerability in files or scripts distributed by this repository.
- Instructions that create a credible and unintended security exposure when followed as documented.
- Accidental publication of credentials or other sensitive information in the repository.
- A security-relevant flaw in an example, template, or workflow maintained by this project.

Examples generally outside this repository's scope:

- Vulnerabilities in third-party AI products, editors, hosting providers, or GitHub itself. Report those to the relevant vendor.
- Issues requiring access to systems or data that the reporter does not own or have permission to test.
- General feature requests or ordinary bugs without a security impact.

## Safe research

Only test systems and data that you own or are explicitly authorized to assess. Avoid actions that disrupt services, access other users' data, modify or delete production data, or create unnecessary risk. Stop testing if sensitive information is exposed and report it privately.

Thank you for helping keep Agent XYZ and its users safer.
