# Forecast a compose

A compose is the reproducible training contract. It declares the architecture,
tokenizer, ordered stages, corpus selections, filters, objective, and training
parameters. Machine-local backend and storage choices do not belong in it.

From the WALDO repository root, forecast the smallest reference compose:

```
waldo model forecast ./composes/0001-tiny-shakespeare/compose.yaml
```

The forecast is read-only. Review the selected corpora, memory estimate,
backend readiness, and expected runtime before continuing.

Compare the workload with the versioned hardware catalog when planning a
different machine:

```
waldo model forecast ./composes/0001-tiny-shakespeare/compose.yaml --compare-hosts
```

See the complete
[compose contract](https://github.com/openwaldo/waldo/blob/main/docs/MODEL-COMPOSE.md).
