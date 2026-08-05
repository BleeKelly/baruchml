# BaruchML specification

The normative specification for BaruchML. Released as `baruchml` and versioned
independently of BaruchAPI (the Python package in [`../python`](../python)).

Tags for this artifact are prefixed `baruchml-v*`; the Python package uses `baruch-v*`.
`publish.yml` keys off that prefix, so a specification release never triggers a PyPI upload.

`version.txt` and `CHANGELOG.md` are owned by Release Please — do not edit them by hand.
Changes here use the `spec` commit scope:

```
feat(spec): add windowed aggregation
feat(spec)!: change default null placement in sort
```

Documentation versions on Read the Docs track this specification, not the library.
