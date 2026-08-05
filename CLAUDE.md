# CLAUDE.md

Infrastructure instructions for this repository — testing, linting, releases, publishing,
and docs. The authoritative text is in [`baruch-ci-instructions.md`](baruch-ci-instructions.md),
imported below. Read it before changing anything under `.github/`, `python/pyproject.toml`,
`mkdocs.yml`, or the Release Please configuration.

@baruch-ci-instructions.md

---

## Where things are

| Path | What |
|---|---|
| `spec/` | BaruchML specification — released as `baruchml`, tags `baruchml-v*` |
| `python/` | BaruchAPI — released to PyPI as `baruch`, tags `baruch-v*` |
| `docs/` + `mkdocs.yml` | Documentation site (mkdocs-material on Read the Docs) |
| `.github/workflows/` | CI, release, publish, security, PR-title gate |
| `release-please-config.json` | Manifest-mode config for both artifacts |

The Python package is **not** at the repo root. Every Python step needs
`working-directory: python`.

## Decisions made while implementing the instructions

These resolve points the instructions left open, or where following one rule required
bending another. Change them deliberately.

- **PR-title gate is implemented in bash, not commitlint.** commitlint needs a Node
  toolchain, which would give the repo a second package manager (§1, §11) for one regex.
  [`pr-title.yml`](.github/workflows/pr-title.yml) enforces the same thing, plus the
  `python`/`spec`/`deps` scope allowlist that commitlint would have needed config for.
- **Third-party actions are SHA-pinned with a version comment (§5)**, including in
  `publish.yml`, where the instructions' example used tags. `actions/*` keeps major tags.
- **Workflow-level `permissions: contents: read` everywhere, elevated per job (§5)** —
  including `release-please.yml`, whose example in the instructions elevated at the top level.
- **`lockfile` job runs `uv lock --check`** rather than `uv sync --locked`. Same gate,
  dedicated command, no venv build. Every other job still passes `--locked` to `uv sync`.
- **Coverage ratchet lives in `codecov.yml`** as `project.threshold: 0.5%`, with the patch
  status informational — no fixed percentage gate (§4).
- **Codecov uploads over OIDC** (`use_oidc: true`), keeping the zero-secrets rule (§11).
- **`slow` tests**: PRs run `-m "not slow"`; pushes to `main` run everything;
  `nightly.yml` runs the full suite on a cron across the whole matrix.
- **zizmor runs via `uvx zizmor@<version>`** rather than an action, so workflow linting uses
  the same toolchain as everything else. Renovate keeps the pin current via a custom manager.
- **Renovate, not Dependabot.** Only one of them, ever (§11).

## Not yet done — needs the repo owner

See the checklist in [`docs/contributing.md`](docs/contributing.md) and §7/§10 of the
instructions. In short: PyPI and TestPyPI trusted publishers, the `pypi` GitHub Environment,
Read the Docs import and automation rules, Codecov app, branch protection, and squash-merge.
These are dashboard actions. Do not try to work around them.
