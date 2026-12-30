# What can I do with my hardware?

You do not need a training cluster to contribute to OpenWALDO. Start with the
row that best describes the machine you already have.

| Hardware | Good starting work |
| --- | --- |
| Any laptop or desktop | Improve documentation, reproduce issues, review source and license evidence, prepare manifests, dry-run ingestion, and process small corpora. |
| Apple Silicon Mac | Do everything above and learn the training workflow with MLX and a small compose. |
| Linux system without a GPU | Do corpus and development work. PyTorch can train on the CPU, but even small runs may be slow. |
| Linux system with an AMD ROCm or NVIDIA CUDA GPU | Train and evaluate small models with PyTorch. The useful model size depends on accelerator memory and the training plan. |
| Multi-GPU NVIDIA system or cluster | Run larger TorchTitan training jobs after the compose fits the available memory and runtime budget. |

Corpus work does not require a GPU. Its main costs are storage, network
transfer, and I/O. These grow with the source material and with the canonical
Parquet output produced during ingestion.

Training cost depends on the complete compose, not only its parameter count.
Sequence length, batch size, optimizer state, token budget, and accelerator
memory all matter. Ask WALDO to evaluate the actual workload instead of relying
on a generic hardware table:

```
waldo status
waldo model forecast ./composes/0001-tiny-shakespeare/compose.yaml
waldo model forecast ./composes/0001-tiny-shakespeare/compose.yaml --compare-hosts
```

`waldo status` reports whether a real backend is available. On Apple Silicon,
WALDO uses MLX. On Linux, it can use PyTorch on CPU, NVIDIA CUDA, or AMD ROCm.
TorchTitan supports single-node and multi-node NVIDIA GPU training. WALDO never
silently substitutes simulated training for a real run.

The reference composes teach and test the training process. They are not model
quality promises, and a forecast that fits in memory may still take longer or
cost more than you want.

In [one Google Colab run](https://github.com/openwaldo/waldo/issues/67#issuecomment-8225672597),
training `0001-tiny-shakespeare` with PyTorch on a single NVIDIA Tesla T4
(15 GiB) took 46 minutes 43 seconds. This included all 5,000 steps,
evaluation, and checkpointing.

## Choose the next step

- [Contribute documentation, code, or corpus work](contributing/README.md)
- [Learn model training](training/README.md)
- [Read the developer contracts](https://github.com/openwaldo/waldo/tree/main/docs)
