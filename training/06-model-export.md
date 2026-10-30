# Generate and export a model

After a complete real training run:

```
waldo model chat tiny-shakespeare
```

Model release export requires provider disclosure facts:

```
waldo config set disclosure.provider ./provider.json
waldo model export tiny-shakespeare ./tiny-shakespeare-hf --format huggingface
```

Available formats are `waldo`, `huggingface`, `mlx`, `gguf`, and `ollama`.
Every package contains `BOM.json` and `EU-BOM.json`. Use
`--allow-incomplete` only for a clearly marked development disclosure draft.

See the complete
[model export contract](https://github.com/openwaldo/waldo/blob/main/docs/MODEL-EXPORTS.md).
