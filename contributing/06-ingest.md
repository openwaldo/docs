# Ingest

Run the approved command without `--dry-run`:

```
waldo index ingest /path/to/handoff community/example
```

WALDO verifies the raw tree, converts records, applies privacy redaction,
deduplicates and packs canonical Parquet, audits every new shard, publishes and
verifies the objects, and applies the metadata contribution to the configured
index working tree.

WALDO does not commit or push.
