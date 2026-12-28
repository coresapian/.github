# Agents

## Project overview for agents

This repository is the organization-level `.github` repository for the coresapian GitHub organization. It provides default community health files for repositories in the organization and the organization profile content.

- Community health files at the repository root are `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODEOWNERS`, and `PULL_REQUEST_TEMPLATE.md`, with issue templates under `ISSUE_TEMPLATE/`.
- `profile/README.md` is the organization profile shown on the organization page. It is a regular file in this repository and holds the short profile banner with the organization motto.
- `README.md` at the repository root is this repository's own readme (the full Edda text). It is not the organization profile; GitHub renders `profile/README.md` for the organization page, not the root readme.
- No application source code, package manifest, build configuration, or GitHub Actions workflow is present in this repository.

## Build, test, and verification commands

- No build system is configured.
- No automated test suite is configured.
- No linter is configured.
- No formatter is configured.
- No type checker is configured.
- Run `git diff --check` to detect whitespace errors in a pending change.

## Repository structure

- `ISSUE_TEMPLATE/` contains `bug_report.md`, `feature_request.md`, and `config.yml`. The configuration disables blank issues and links security reports to `SECURITY.md`.
- `docs/` contains `DOCUMENTATION_RULES.md`, the documentation governance ruleset for the repository.
- `profile/` contains `profile/README.md`, the short organization profile banner file shown on the organization page. It must remain a regular file: a symbolic link whose target is outside this repository does not resolve on GitHub and leaves the organization profile blank.
- `README.md` at the repository root is this repository's own readme.
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODEOWNERS`, and `PULL_REQUEST_TEMPLATE.md` at the repository root are the organization default community health files.
- `.gitignore` excludes macOS artifacts and credential files (`.env`, `.env.*`, `*.pem`, `*.key`).

## Code style and conventions

- Documentation files use Markdown. The issue template configuration under `ISSUE_TEMPLATE/` uses YAML.
- `CONTRIBUTING.md` gives per-language style guidance for organization repositories, including `ruff` for Python and Prettier and ESLint for TypeScript and JavaScript.
- `CONTRIBUTING.md` states that commit messages in organization repositories use Conventional Commits.
- Documentation tone, structure, and linking MUST follow `docs/DOCUMENTATION_RULES.md`.

## Boundaries and prohibitions

- Agents MUST comply with `./docs/DOCUMENTATION_RULES.md`.
- Agents MUST NOT commit secrets, credentials, or tokens. `CONTRIBUTING.md` states this prohibition, and `.gitignore` excludes credential files.
- Agents MUST NOT add personal names, personal infrastructure references, informal status records, or agent-requester collaboration history to repository documentation.
- Agents MUST NOT modify the upstream text of `CODE_OF_CONDUCT.md` in substance, except for the company contact channel stated in that file.

## Authoritative documentation references

- [Documentation rules](./docs/DOCUMENTATION_RULES.md)
- [Repository readme](./README.md)
- [Repository changelog](./CHANGELOG.md)
- [Contributing guide](./CONTRIBUTING.md)
- [Security policy](./SECURITY.md)
- [Code of conduct](./CODE_OF_CONDUCT.md)
