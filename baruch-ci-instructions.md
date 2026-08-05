# Baruch — Repo & CI/CD Instructions

Instructions for the agent maintaining this repository's infrastructure. Scope is tooling
only: testing, linting, releases, and publishing. **Nothing here concerns the design or
implementation of BaruchML or BaruchAPI.**

Drop this in as `CLAUDE.md` at the repo root, or reference it from one.

---

## Repository layout

```
.
├── spec/                    # BaruchML specification (released as `baruchml`)
├── python/                  # BaruchAPI (released to PyPI as `baruch`)
│   ├── src/baruch/
│   ├── tests/
│   └── pyproject.toml
├── docs/
├── .github/workflows/
├── release-please-config.json
└── .release-please-manifest.json
```

The Python package is **not** at the repo root. Every Python-related workflow step needs
`working-directory: python`, and every path filter must account for this.

---

## 1. Toolchain

Use **uv** for environment and dependency management, everywhere, including CI. Do not use
pip, poetry, pipenv, or conda in workflows.

```bash
uv sync --all-extras --dev     # install
uv run pytest                  # run anything
uv build                       # build sdist + wheel
```

Lockfile `python/uv.lock` is committed and must stay in sync. CI runs `uv sync --locked` and
fails if the lockfile is stale.

Supported Python versions: **3.10 – 3.13**. `requires-python = ">=3.10"`.

---

## 2. Ruff

Ruff handles both linting and formatting. **Black, isort, flake8, and pydocstyle must not be
added to this repo** — Ruff replaces all of them.

Config lives in `python/pyproject.toml`:

```toml
[tool.ruff]
line-length = 100
target-version = "py310"
src = ["src", "tests"]

[tool.ruff.lint]
select = [
    "E", "W",      # pycodestyle
    "F",           # pyflakes
    "I",           # isort
    "N",           # pep8-naming
    "UP",          # pyupgrade
    "B",           # bugbear
    "A",           # builtins shadowing
    "C4",          # comprehensions
    "SIM",         # simplify
    "RET",         # return consistency
    "PTH",         # use pathlib
    "ARG",         # unused arguments
    "PL",          # pylint subset
    "RUF",         # ruff-specific
]
ignore = [
    "PLR0913",     # too many arguments — common and fine in plan/AST constructors
    "PLR2004",     # magic values — noisy in tests
]

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["ARG", "PLR2004", "S101"]

[tool.ruff.format]
docstring-code-format = true
```

Commands:

```bash
uv run ruff check --fix .
uv run ruff format .
```

CI runs `ruff check --output-format=github .` and `ruff format --check .`. Both must pass.

**Rule for adding `# noqa`:** every suppression needs a specific rule code and a trailing
comment explaining why. Bare `# noqa` is not permitted.

---

## 3. Type checking

mypy in strict mode, as a separate CI job from tests so failures are legible.

```toml
[tool.mypy]
python_version = "3.10"
strict = true
warn_unreachable = true
disallow_any_explicit = false
files = ["src", "tests"]

[[tool.mypy.overrides]]
module = ["tests.*"]
disallow_untyped_defs = false
```

Ship `py.typed` in the package. Never add a blanket `ignore_errors` for a module — narrow the
override to specific error codes and leave a comment.

---

## 4. Testing

pytest, with hypothesis for property tests.

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra --strict-markers --strict-config"
markers = [
    "conformance: runs a case from the language-neutral conformance suite",
    "slow: excluded from the default PR run",
    "backend(name): requires a specific execution backend",
]
filterwarnings = ["error"]

[tool.coverage.run]
source = ["src/baruch"]
branch = true

[tool.coverage.report]
exclude_also = ["if TYPE_CHECKING:", "raise NotImplementedError"]
```

### Conventions

- Test layout mirrors source layout: `src/baruch/foo/bar.py` → `tests/foo/test_bar.py`.
- The conformance suite lives outside `python/` and is data, not code. Load it with a
  parametrized fixture and mark every generated case `@pytest.mark.conformance`. Adding a
  conformance case must never require editing Python.
- **Every conformance case runs against every registered backend.** Parametrize on the backend
  axis so a new backend automatically inherits the whole suite.
- `filterwarnings = ["error"]` is deliberate. Fix warnings; do not add blanket ignores.
- Bug fixes land with a regression test in the same commit.

### Coverage

Track coverage but **do not enforce a fixed percentage threshold** — it produces test-shaped
padding. Use a ratchet instead: coverage may not drop more than 0.5% against the base branch.
Report through Codecov or `pytest-cov` with a diff check.

### CI matrix

Keep it cheap. Full matrix only where it earns its cost:

- `ubuntu-latest` × Python 3.10, 3.11, 3.12, 3.13 — every PR
- `macos-latest` and `windows-latest` × Python 3.12 only — every PR
- `slow`-marked tests — nightly cron and on `main`, not on PRs

---

## 5. Workflows

All workflows set `permissions: contents: read` at the top level and elevate per job. Pin
third-party actions to a commit SHA with a version comment; first-party `actions/*` may use
major tags.

### `.github/workflows/ci.yml`

Triggers: `pull_request`, `push` to `main`.

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

Jobs:

| Job | Does |
|---|---|
| `lint` | `ruff check`, `ruff format --check` |
| `typecheck` | `mypy` |
| `test` | pytest across the matrix above |
| `lockfile` | `uv sync --locked` fails if `uv.lock` is stale |
| `build` | `uv build`, then `twine check dist/*` — catches packaging breakage before release day |
| `docs` | `mkdocs build --strict` — see §10 |

Make `lint`, `typecheck`, `test`, and `build` required status checks on `main`.

### `.github/workflows/release-please.yml`

Triggers on push to `main`. See §6.

### `.github/workflows/publish.yml`

Triggers on `release: [published]`. See §7.

---

## 6. Release Please

This is a monorepo with **two independently versioned artifacts**. Use manifest mode.

`release-please-config.json`:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "separate-pull-requests": true,
  "packages": {
    "python": {
      "release-type": "python",
      "package-name": "baruch",
      "component": "baruch",
      "changelog-path": "CHANGELOG.md",
      "extra-files": ["src/baruch/__init__.py"]
    },
    "spec": {
      "release-type": "simple",
      "package-name": "baruchml",
      "component": "baruchml",
      "changelog-path": "CHANGELOG.md"
    }
  }
}
```

`.release-please-manifest.json`:

```json
{
  "python": "0.1.0",
  "spec": "0.1.0"
}
```

Tags are component-prefixed: `baruch-v0.2.0` and `baruchml-v0.1.0`. The publish workflow keys
off the `baruch-` prefix so a spec release never triggers a PyPI upload.

### Workflow

```yaml
name: release-please
on:
  push:
    branches: [main]
permissions:
  contents: write
  pull-requests: write
jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v4
        with:
          config-file: release-please-config.json
          manifest-file: .release-please-manifest.json
```

> Note: releases created with the default `GITHUB_TOKEN` do not trigger other workflows. If
> `publish.yml` does not fire on release publication, that is the cause — switch to a GitHub
> App token (`actions/create-github-app-token`) rather than a classic PAT.

### Commit conventions

Conventional Commits are **required** — Release Please derives versions from them. Enforce with
a commitlint job on PR titles, and use squash-merge so the PR title becomes the commit message.

Scopes are `python` and `spec`:

```
feat(python): add duckdb backend
fix(python): correct null ordering in sort
feat(spec)!: change default null placement in sort
docs: fix typo in readme
chore(deps): bump pyarrow
```

- `feat` → minor, `fix` → patch, `!` or `BREAKING CHANGE:` footer → major.
- Pre-1.0, breaking changes bump the minor. Do not manually edit versions or `CHANGELOG.md` —
  Release Please owns both files.
- A commit touching both `spec/` and `python/` should generally be split. If it genuinely
  can't be, scope it to the one whose changelog readers most need to see it.

---

## 7. PyPI publishing

**Use Trusted Publishing (OIDC). Do not create, store, or request a PyPI API token.** There
must be no `PYPI_API_TOKEN` secret in this repository.

### One-time setup (repo owner, manual)

On PyPI → project → Publishing → add a GitHub publisher:

- Owner: the GitHub org
- Repository: the repo name
- Workflow: `publish.yml`
- Environment: `pypi`

Then create a GitHub Environment named `pypi` with required reviewers, restricted to tags
matching `baruch-v*`.

### `.github/workflows/publish.yml`

```yaml
name: publish
on:
  release:
    types: [published]
permissions:
  contents: read

jobs:
  build:
    if: startsWith(github.event.release.tag_name, 'baruch-v')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv build
        working-directory: python
      - run: uvx twine check dist/*
        working-directory: python
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: python/dist/

  publish:
    needs: build
    runs-on: ubuntu-latest
    environment: pypi
    permissions:
      id-token: write        # required for OIDC — without this, publishing fails
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist/
      - uses: pypa/gh-action-pypi-publish@release/v1
```

Build and publish are separate jobs on purpose: the build job has no privileged permissions,
and only the minimal publish job can touch PyPI.

The `if:` guard is what keeps `baruchml-v*` spec releases from publishing to PyPI. Do not
remove it.

### Rules

- Never publish from a local machine. The only path to PyPI is this workflow.
- Never use `--skip-existing` to paper over a failed release. Fix the cause and cut a new
  patch version; PyPI versions are immutable and cannot be reused.
- Attestations are generated automatically by the publish action. Leave them on.
- Set up the same trusted-publisher config on TestPyPI before the first real release and do
  one dry run against it.

---

## 8. Dependencies and security

- **Renovate** (preferred) or Dependabot for Python deps and GitHub Actions. Group all Actions
  bumps into one PR; group patch-level dev-dependency bumps weekly.
- CodeQL on a weekly schedule and on PRs.
- `zizmor` for GitHub Actions workflow linting — it catches injection via untrusted inputs and
  over-broad permissions.
- Never interpolate `${{ github.event.* }}` values directly into a `run:` block. Pass them
  through `env:` instead.

---

## 9. Pre-commit

`.pre-commit-config.yaml` at the repo root, running Ruff plus the standard hygiene hooks
(trailing whitespace, end-of-file, merge conflicts, large files, YAML/TOML validity).

Pre-commit is a convenience for contributors, **not** a substitute for CI. Every check it runs
must also run in CI, because contributors can and do skip it.

---

## 10. Documentation site

Stack: **mkdocs-material**, hosted on **Read the Docs**. Do not introduce a Node toolchain for
docs.

### Files to create

`.readthedocs.yaml` at the repo root:

```yaml
version: 2

build:
  os: ubuntu-24.04
  tools:
    python: "3.13"

mkdocs:
  configuration: mkdocs.yml

python:
  install:
    - requirements: docs/requirements.txt
    - method: pip
      path: python
```

The second `install` entry installs BaruchAPI from `python/` so `mkdocstrings` can import it.
Without it, the API reference silently renders empty. Do not remove it.

`docs/requirements.txt` — **pin exact versions**, from a `pip freeze` once the site builds
green. Read the Docs rebuilds old versions on demand, and unpinned docs dependencies are the
usual reason a two-year-old version stops building:

```
mkdocs-material
mkdocstrings[python]
```

`mkdocs.yml` at the repo root:

```yaml
site_name: Baruch
site_url: https://baruch.readthedocs.io/
repo_url: https://github.com/<org>/baruch
docs_dir: docs
strict: true

theme:
  name: material
  features: [navigation.sections, navigation.top, search.suggest, content.code.copy]
  palette:
    - media: "(prefers-color-scheme: light)"
      scheme: default
      toggle: {icon: material/brightness-7, name: Switch to dark mode}
    - media: "(prefers-color-scheme: dark)"
      scheme: slate
      toggle: {icon: material/brightness-4, name: Switch to light mode}

plugins:
  - search
  - mkdocstrings:
      handlers:
        python:
          paths: [python/src]
          options:
            docstring_style: google
            show_source: false

markdown_extensions:
  - admonition
  - pymdownx.details
  - pymdownx.superfences
  - pymdownx.snippets
  - toc: {permalink: true}
```

`strict: true` makes broken internal links fail the build rather than ship silently. Keep it on.

### CI

Add a `docs` job to `ci.yml` running `mkdocs build --strict`. Read the Docs builds
independently of GitHub Actions, so without this check a docs-breaking PR merges clean and you
only find out when RTD emails you.

### Rules

- **Do not use `mike`.** Read the Docs does its own versioning — every branch and tag it is
  told about becomes a version with a built-in selector. Running `mike` alongside it produces
  two competing version schemes writing to the same site.
- **Docs versions track the specification, not the library.** Readers care which version of
  BaruchML they are reading; the API reference rides along inside it. This determines the
  automation rule below and must not change after the first release — it would break every
  saved link.
- Never commit built docs output. `site/` belongs in `.gitignore`.

### Manual setup — repo owner, not the agent

These are dashboard actions the agent cannot perform. Flag them to the owner rather than
attempting them:

1. Import the repository on readthedocs.org.
2. Settings → Advanced → enable **Build pull requests for this project**. This gives a rendered
   preview URL on every PR, which is the main reason to be on RTD — reviewing normative spec
   prose as a raw diff is impractical.
3. Admin → **Automation Rules** → add a rule matching `^baruchml-v` → *Activate version*.
   Without it, every `baruch-v*` patch release creates a version and the selector becomes
   unusable.
4. Point `baruch.dev` (or `docs.baruch.dev`) at the RTD-provided target and enable the
   certificate.
5. Apply to RTD's ad-free open source program once the site is live.

---

## 11. Standing rules

- Never commit directly to `main`. Everything goes through a PR.
- Never edit `CHANGELOG.md` or version fields by hand.
- Never add a secret to the repo without asking first — the current design needs zero secrets.
- If a check is flaky, fix it or delete it. Never add a retry loop to hide it.
- New tooling replaces existing tooling rather than sitting alongside it; do not end up with
  two linters, two package managers, or two docs version schemes.
- Some setup steps are dashboard actions on PyPI and Read the Docs that only the repo owner can
  perform (§7, §10). Surface them as a checklist; do not attempt to work around them.
