# Agent Skills Repository Instructions

This repository publishes reusable [Agent Skills](https://agentskills.io) for the `3ware` GitHub organisation. Skills encode conventions that compatible coding agents can install and apply to supported tasks. Changes should remain focused, portable and consistent with the skill format.

## Tech stack

- Markdown Agent Skills with YAML frontmatter, validated against the agentskills.io specification.
- `mise` for pinned development tools.
- [Trunk](https://trunk.io) Code Quality (CLI 1.25.0), configured with the `skills-ref` linter for `SKILL.md` files.
- GitHub Actions for CI and release automation.
- APM manifests for consuming and installing skills.
- `.github/README.md` documents repository usage, configuration and maintenance.

## Guidelines

- Keep each skill focused on one coherent set of conventions or workflows.
- Use YAML frontmatter to define `name`, `description`, `license` and, when required, `compatibility`.
- Make routing and activation conditions clear in the skill description and any introductory routing table.
- Keep `SKILL.md` as the entry point; place deeper, narrowly scoped material in `references/`.
- Use relative links for references and assets within a skill.
- Prefer concise, actionable rules and examples over broad introductory prose.
- Keep instructions independent of a particular agent implementation unless a skill explicitly declares compatibility.
- Use British English spelling and grammar.
- Follow `.editorconfig`: 2-space indentation, LF line endings and a final newline.
- Keep `.github/README.md` in sync when adding or materially changing a skill or its installation instructions.

### Code Ownership

- CODEOWNERS assigns `@3ware/repo-maintainers` by default, with explicit exceptions for paths without a designated owner.
- Keep the paths without a designated code owner in CODEOWNERS and the PR Check `path-filters` list in sync - with the exception of `.github/workflows/pull-request-ci.yaml`.

### Linting and Formatting

- Run `trunk check` to validate Agent Skills changes. Use `trunk fmt` to apply configured formatting when needed. The trunk executable is at `.trunk/tools/trunk` if it is not on `PATH`; Trunk is not installed via `mise`.
- Keep repo-specific linter configs in `.trunk/configs/`, rather than the repository root.
- For linters shared by Trunk and CodeRabbit, keep CodeRabbit’s tool disabled where Trunk owns the corresponding check.

## Project structure

- `skills/<skill-name>/SKILL.md`: the entry point and primary instructions for a skill.
- `skills/<skill-name>/references/`: optional supporting documentation loaded for detailed or routing-specific guidance.
- `.github/README.md`: repository overview, installation, usage and maintenance instructions.
- `.trunk/trunk.yaml`: defines the `skills-ref` validation linter.
- `mise.toml`: pins development tools and installs `skills-ref`.
- `.github/workflows/`: pull-request checks, release automation and scheduled maintenance.

## Resources

- [Agent Skills specification](https://agentskills.io)
- [APM installation format](https://github.com/microsoft/apm)
