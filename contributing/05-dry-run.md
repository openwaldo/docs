# Dry-run the contribution

Choose a new logical destination and inspect the immutable plan:

```
waldo index ingest /path/to/handoff community/example --dry-run
```

The manifest owns the metadata. Do not add `--title`, `--license`, `--source`,
or other direct-input metadata flags.

Direct local files are supported as a convenience. Direct ingestion requires
`--title`, `--license`, `--source`, `--source-category`, and at least one
`--language` value. Use `und` when the human language is unknown.
