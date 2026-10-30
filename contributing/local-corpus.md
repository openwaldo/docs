# Try corpus ingestion locally

This walkthrough runs on an ordinary laptop or desktop. It uses a tiny text
file, a local index, and a `file://` lookaside. No GPU or cloud account is
required.

Install WALDO first, then run the following commands from a disposable working
directory.

## Create the input and index

```
mkdir -p ./waldo-local
printf 'OpenWALDO local ingestion example.\n' > ./waldo-local/example.txt
waldo index init ./waldo-local/index
```

The example text is created by you for this exercise. The command below records
it as `CC0-1.0`; use only a license you are entitled to assert for your own
material.

## Inspect the ingestion plan

Dry-run ingestion probes the input and builds the immutable plan without
publishing objects or changing the index:

```
waldo index ingest ./waldo-local/example.txt \
  ./waldo-local/index/community/local-example \
  --title 'Local ingestion example' \
  --license CC0-1.0 \
  --source https://example.invalid/openwaldo-local-example \
  --source-category public-dataset \
  --language en \
  --dry-run
```

## Run local ingestion

Check whether you already have a publication lookaside configured:

```
waldo config get lookaside
```

Record that value if it is set. Then select a local lookaside and run the same
ingestion without `--dry-run`:

```
waldo config set lookaside "file://$PWD/waldo-local/lookaside"
waldo index ingest ./waldo-local/example.txt \
  ./waldo-local/index/community/local-example \
  --title 'Local ingestion example' \
  --license CC0-1.0 \
  --source https://example.invalid/openwaldo-local-example \
  --source-category public-dataset \
  --language en
```

WALDO converts the record to canonical Parquet, audits it, publishes it to the
local lookaside, and writes the corpus metadata into the local index.

## Inspect the result

Use explicit filesystem paths so WALDO reads this local index without treating
it as the configured contributor checkout:

```
waldo index show ./waldo-local/index/community/local-example
waldo index verify ./waldo-local/index/community/local-example --objects
waldo index bom ./waldo-local/index/community/local-example
```

If the lookaside was previously unset, restore the default:

```
waldo config unset lookaside
```

If it was set, restore the recorded value instead. The `waldo-local` directory
can be removed when you no longer need the exercise.

## Prepare a real contribution

This exercise uses direct-file metadata for brevity. A reproducible public
contribution instead starts with a manifest-backed raw directory and publishes
to the maintainers' S3 lookaside. Continue with the [corpus publication
procedure](README.md#publish-a-corpus-contribution).
