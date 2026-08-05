# Contributing to Baruch

The full guide lives at <https://baruch.readthedocs.io/en/latest/contributing/> (source:
[`docs/contributing.md`](docs/contributing.md)). The essentials:

**Toolchain** — [uv](https://docs.astral.sh/uv/), everywhere. The Python package is in
`python/`, not at the repository root.

```bash
cd python
uv sync --all-extras --dev
uv run pytest
uv run ruff check --fix . && uv run ruff format .
uv run mypy
```

**Commits** — Conventional Commits are required; Release Please derives versions from them.
The repo squash-merges, so **your PR title becomes the commit message** and CI validates it.

```
<type>[(<scope>)][!]: <description>
```

Types: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`,
`test`. Scopes: `python`, `spec`, `deps`.

```
feat(python): add duckdb backend
feat(spec)!: change default null placement in sort
chore(deps): bump pyarrow
```

**Rules that trip people up**

- Never commit directly to `main` — everything goes through a PR.
- Never hand-edit `CHANGELOG.md` or a version field; Release Please owns both.
- Commit the updated `python/uv.lock` whenever dependencies change.
- Bug fixes land with a regression test in the same commit.
- Ruff is the only linter and formatter. Do not add black, isort, flake8, or pydocstyle.
