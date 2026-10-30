# Train and inspect

```
waldo model train tiny-shakespeare ./composes/0001-tiny-shakespeare/compose.yaml
waldo model summary tiny-shakespeare
waldo model bom tiny-shakespeare ./tiny-shakespeare-bom.json
```

Add `--audit` to the training command when WALDO must also verify shard
structure, embedded attestations, and declared totals before launch.

WALDO records the resolved corpus BOM, immutable plan, run state,
observations, checkpoints, evaluation, and output hashes.

Continue an interrupted run from verified state:

```
waldo model continue tiny-shakespeare
```
