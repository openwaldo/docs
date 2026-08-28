# Training Quickstart

This guide trains a model from a reproducible compose and shows the main
inspection and export commands.

> Training uses real compute and can download substantial data. Run the
> forecast first.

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

## Check the machine and corpus

A fresh installation has no configured index. WALDO automatically uses its
managed, read-only public index.

```
waldo status
waldo index show core/common-pile/public-domain-review
waldo index verify core/common-pile/public-domain-review
```

`waldo status` reports the training backend available on the current machine.
The default `model.backend` value is `auto`; it never silently selects the fake
test backend.

## Forecast a compose

A compose is the reproducible training contract. It declares the architecture,
tokenizer, ordered stages, corpus selections, filters, objective, and training
parameters. Machine-local backend and storage choices do not belong in it.

The WALDO repository includes reviewed examples under `composes/`. Start with
the canary compose from the repository root:

```
waldo model forecast ./composes/0000-canary.yaml
```

The forecast is read-only. Review the selected corpora, memory estimate,
backend readiness, and expected runtime before continuing.

The complete compose contract is maintained with the source in
[MODEL-COMPOSE.md](https://github.com/openwaldo/waldo/blob/main/docs/MODEL-COMPOSE.md).

## Train and inspect

```
waldo model train canary ./composes/0000-canary.yaml
waldo model summary canary
waldo model bom canary ./canary-bom.json
```

Add `--audit` to this training command when WALDO must also verify shard
structure, embedded attestations, and declared totals before launch.

WALDO validates the complete compose before training. It records the resolved
corpus BOM, immutable plan, run state, observations, checkpoints, evaluation,
and output hashes. An interrupted run can continue from verified state:

```
waldo model continue canary
```

## Direct corpus training

For a small experiment, initialize an architecture and train directly from
reviewed index paths:

```
waldo model init experiment --preset 10m
waldo model forecast core/common-pile/public-domain-review
waldo model train experiment core/common-pile/public-domain-review --epochs 1
```

An omitted corpus selection means the entire resolved index. Prefer an explicit
selection.

## Export corpus material

Export canonical Parquet with its OpenWALDO BOM:

```
waldo index export core/common-pile/public-domain-review ./corpus-export
waldo index bom ./corpus-export
waldo index verify ./corpus-export
```

Export JSONL or select material by asserted license:

```
waldo index export core --format jsonl ./corpus-jsonl
waldo index export core \
  --license 'CC0-*' \
  --license 'CC-BY-*' \
  --exclude-license 'CC-BY-NC-*' \
  ./license-reviewed-corpus
```

Exclusions take precedence over inclusions. A recorded license assertion is
reviewable provenance, not a legal conclusion.

Training reads index selections rather than export directories. To constrain a
training run by license, inspect the selected corpora and name only approved
paths or use compose record filters.

## Generate and export a model

After a complete real training run:

```
waldo model chat canary
```

Model release export requires provider disclosure facts. Configure a provider
profile, then choose one output format:

```
waldo config set disclosure.provider ./provider.json
waldo model export canary ./canary-hf --format huggingface
```

Available formats are `waldo`, `huggingface`, `mlx`, `gguf`, and `ollama`.
Every package contains `BOM.json` and `EU-BOM.json`. Use
`--allow-incomplete` only for a clearly marked development disclosure draft.

The complete release contract is maintained in
[MODEL-EXPORTS.md](https://github.com/openwaldo/waldo/blob/main/docs/MODEL-EXPORTS.md).
