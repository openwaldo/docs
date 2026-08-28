# Update an existing corpus

An update is a complete authoritative rebuild, not an append:

```
waldo index ingest /path/to/new-handoff community/example --update --dry-run
waldo index ingest /path/to/new-handoff community/example --update
```

Review, verify, stage, and sign off the resulting index changes exactly as for
a new contribution.
