# Train and inspect

```
waldo model train canary ./composes/0000-canary.yaml
waldo model summary canary
waldo model bom canary ./canary-bom.json
```

Add `--audit` to the training command when WALDO must also verify shard
structure, embedded attestations, and declared totals before launch.

WALDO records the resolved corpus BOM, immutable plan, run state,
observations, checkpoints, evaluation, and output hashes.

Continue an interrupted run from verified state:

```
waldo model continue canary
```
