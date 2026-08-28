# Contributor Quickstart

This guide turns a manifest-backed raw directory into a reviewable
`waldo-index` contribution.

> Process only material you are authorized to use, and record source and
> license evidence accurately. Hashes prove identity, not legal rights.

## Install WALDO

WALDO requires Go 1.25 or newer.

```
git clone https://github.com/openwaldo/waldo.git
cd waldo
go build -o ./waldo ./cmd/waldo
sudo install -m 0755 ./waldo /usr/local/bin/waldo
waldo --version
```

When already running as root, omit `sudo`.

## Prepare a contributor checkout

The managed default index is read-only. Contributions require a separate,
writable checkout:

```
git clone https://github.com/openwaldo/waldo-index.git /path/to/waldo-index
git -C /path/to/waldo-index remote add fork \
  git@github.com:YOUR-ACCOUNT/waldo-index.git
waldo config set index /path/to/waldo-index
waldo index pull
```

Create a branch before ingestion:

```
git -C /path/to/waldo-index switch -c add-example-corpus
```

## Configure publication

Use the writable S3 lookaside supplied by the index maintainers:

```
waldo config set lookaside s3://BUCKET/PREFIX
waldo config set lookaside.region us-east-2
waldo lookaside login
waldo lookaside status
```

A `file://` lookaside is only for local testing. Do not commit local object
URLs to the public index.

## Prepare the ingestion input

The canonical input is a directory with `manifest.json` at its root. The
manifest records corpus and source facts, input mapping, artifact evidence,
and the exact recursive raw tree.

Use the maintained OpenWALDO fetcher or another acquisition tool that produces
the same contract. WALDO does not execute fetchers or converters.

Read the exact schema before preparing a handoff:

- [Ingestion contract](https://github.com/openwaldo/waldo/blob/main/docs/INGESTION.md)
- [Manifest contract](https://github.com/openwaldo/waldo/blob/main/docs/INGESTION-MANIFEST.md)

## Dry-run the contribution

Choose a new logical destination and inspect the immutable plan:

```
waldo index ingest /path/to/handoff community/example --dry-run
```

The manifest owns the metadata, so do not add `--title`, `--license`,
`--source`, or other direct-input metadata flags.

Direct local files are supported as a convenience. Direct ingestion requires
`--title`, `--license`, `--source`, `--source-category`, and at least one
`--language` value. Use `und` when the human language is unknown.

## Ingest

Run the approved command without `--dry-run`:

```
waldo index ingest /path/to/handoff community/example
```

WALDO verifies the raw tree, converts records, applies privacy redaction,
deduplicates and packs canonical Parquet, audits every new shard, publishes and
verifies the objects, and applies the metadata contribution to the configured
index working tree. It does not commit or push.

## Review and commit

```
git -C /path/to/waldo-index status --short
git -C /path/to/waldo-index diff --check
git -C /path/to/waldo-index diff
waldo index verify community/example --offline
```

Review source facts, license assertions, mappings, totals, object URLs, sizes,
and SHA-256 values. Confirm that no credentials or machine-local paths entered
the index.

Stage only the paths reported by WALDO, then sign off the commit:

```
git -C /path/to/waldo-index add index.yaml community/index.yaml community/example
git -C /path/to/waldo-index commit -s -m "Add example corpus"
git -C /path/to/waldo-index push -u fork HEAD
```

After the branch is clean and published, verify the objects:

```
waldo index verify community/example --objects
waldo index audit community/example
```

Open a pull request from the contributed branch.

## Update an existing corpus

An update is a complete authoritative rebuild, not an append:

```
waldo index ingest /path/to/new-handoff community/example --update --dry-run
waldo index ingest /path/to/new-handoff community/example --update
```

Review, verify, stage, and sign off the resulting index changes exactly as for
a new contribution.
