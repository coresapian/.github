# Reusable workflows

Shared GitHub Actions workflows for coresapian repositories. These are
`workflow_call`-only templates — they never run on their own in this repo
(see `self-check.yml`, which exercises them here).

## Available workflows

- `python-ci.yml` — ruff lint + format check, pytest. Inputs `python-version` (default `3.12`), `working-directory` (default `.`).
- `node-ci.yml` — install / lint / build / test for npm, yarn, pnpm, or bun. Inputs `node-version` (default `24`), `package-manager` (default `npm`), `working-directory`, and optional custom `install-cmd` / `lint-cmd` / `build-cmd` / `test-cmd`.
- `security-scan.yml` — pip-audit, npm audit, gitleaks (full history), and dependency review. Inputs `language` (`python`, `node`, or `both`, default `both`), `working-directory`, `python-version` (default `3.12`), `fail-on-vulnerability` (default `true`).

## Consuming these workflows — pin to a commit SHA

Do NOT reference these workflows via the floating `@main` tag:

```yaml
# DON'T — any push to main instantly changes every consumer's CI
uses: coresapian/.github/.github/workflows/python-ci.yml@main
```

Pin to the full commit SHA of a tagged release instead, and update the SHA
only via a reviewed PR after diffing the workflow change:

```yaml
# DO — reproducible, reviewable
uses: coresapian/.github/.github/workflows/python-ci.yml@<full-commit-sha> # v1.0.0
```

## Contributing

Changes to these workflows affect every consumer. All changes must go
through a pull request with review (see `CODEOWNERS`), and the
`self-check.yml` workflow must pass.
