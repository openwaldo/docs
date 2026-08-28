# Forecast a compose

A compose is the reproducible training contract. It declares the architecture,
tokenizer, ordered stages, corpus selections, filters, objective, and training
parameters. Machine-local backend and storage choices do not belong in it.

From the WALDO repository root, forecast the included canary compose:

```
waldo model forecast ./composes/0000-canary.yaml
```

The forecast is read-only. Review the selected corpora, memory estimate,
backend readiness, and expected runtime before continuing.

See the complete
[compose contract](https://github.com/openwaldo/waldo/blob/main/docs/MODEL-COMPOSE.md).
