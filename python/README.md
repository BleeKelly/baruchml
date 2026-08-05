# baruch

BaruchAPI — the reference implementation of the [BaruchML](https://github.com/BleeKelly/baruchml)
specification.

```bash
pip install baruch
```

Documentation: <https://baruch.readthedocs.io/>

BaruchML is a markup-language-inspired method for connecting, transforming, and outputting
data. The specification is versioned independently of this package and lives in
[`spec/`](https://github.com/BleeKelly/baruchml/tree/main/spec).

## Development

This package lives in the `python/` subdirectory of the BaruchML monorepo and is developed
with [uv](https://docs.astral.sh/uv/):

```bash
cd python
uv sync --all-extras --dev
uv run pytest
```

Licensed under the Apache License, Version 2.0.
