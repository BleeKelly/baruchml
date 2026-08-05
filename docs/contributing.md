# Contributing

## Toolchain

[uv](https://docs.astral.sh/uv/) manages environments and dependencies everywhere, including
CI. Do not introduce pip, poetry, pipenv, or conda.

The Python package lives in `python/`, not at the repository root.

```bash
cd python
uv sync --all-extras --dev     # install
uv run pytest                  # test
uv run ruff check --fix .      # lint
uv run ruff format .           # format
uv run mypy                    # type-check
```

`python/uv.lock` is committed. CI runs `uv lock --check` and fails if it is stale — after
changing dependencies, commit the updated lockfile.

Supported Python versions are 3.10 through 3.13.

### Pre-commit

```bash
uv tool install pre-commit
pre-commit install
```

Pre-commit is a convenience, not a substitute for CI. Every check it runs also runs in CI.

## Linting and formatting

Ruff is the only linter and the only formatter. Black, isort, flake8, and pydocstyle are
deliberately absent — Ruff replaces all of them, and adding them back would leave the repo
with two of each.

Every `# noqa` needs a specific rule code and a trailing comment explaining why. A bare
`# noqa` will not be accepted.

## Tests

- Test layout mirrors source layout: `src/baruch/foo/bar.py` → `tests/foo/test_bar.py`.
- The conformance suite lives outside `python/` and is data, not code. Adding a case must
  never require editing Python, and every case runs against every registered backend.
- `filterwarnings = ["error"]` is deliberate. Fix warnings; do not add blanket ignores.
- Bug fixes land with a regression test in the same commit.
- Mark expensive tests `@pytest.mark.slow`; they are skipped on PRs and run nightly and on
  `main`.

Coverage is tracked but there is no fixed percentage gate. The rule is a ratchet: coverage
may not drop more than 0.5% against the base branch.

## Commits and pull requests

Conventional Commits are **required** — Release Please derives versions from them. The repo
squash-merges, so the **pull request title becomes the commit message** and is validated by
CI.

```
<type>[(<scope>)][!]: <description>
```

Types: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`,
`test`. Scopes: `python`, `spec`, `deps`.

```
feat(python): add duckdb backend
fix(python): correct null ordering in sort
feat(spec)!: change default null placement in sort
docs: fix typo in readme
chore(deps): bump pyarrow
```

`feat` bumps the minor, `fix` bumps the patch, and `!` or a `BREAKING CHANGE:` footer bumps
the major — except pre-1.0, where breaking changes bump the minor.

A commit touching both `spec/` and `python/` should generally be split. If it genuinely
cannot be, scope it to the one whose changelog readers most need to see it.

Never commit directly to `main`, and never edit `CHANGELOG.md` or a version field by hand —
Release Please owns both.

## Releases

Release Please opens a release PR per artifact. Merging it tags:

- `baruch-v*` → publishes BaruchAPI to PyPI via Trusted Publishing (`publish.yml`).
- `baruchml-v*` → releases the specification; never touches PyPI.

Publishing only ever happens from CI. There is no PyPI token in this repository, and there
must not be one.

## Documentation

The site is mkdocs-material, hosted on Read the Docs, built from `mkdocs.yml` at the
repository root. There is no Node toolchain.

```bash
uv venv
uv pip install -r docs/requirements.txt ./python
.venv/bin/mkdocs serve
```

`docs/requirements.txt` is exactly pinned so old versions keep building. `strict: true` is
on: a broken internal link fails the build.
