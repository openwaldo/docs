# Export corpus material

Export canonical Parquet with its OpenWALDO BOM:

```
waldo index export core/common-pile/public-domain-review ./corpus-export
waldo index bom ./corpus-export
waldo index verify ./corpus-export
```

Export JSONL:

```
waldo index export core --format jsonl ./corpus-jsonl
```

Select material by asserted license:

```
waldo index export core \
  --license 'CC0-*' \
  --license 'CC-BY-*' \
  --exclude-license 'CC-BY-NC-*' \
  ./license-reviewed-corpus
```

Exclusions take precedence over inclusions. A recorded license assertion is
reviewable provenance, not a legal conclusion.

Training reads index selections rather than export directories. To constrain
training by license, name only approved index paths or use compose record
filters.
