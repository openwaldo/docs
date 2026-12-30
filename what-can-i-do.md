# What can I do with my hardware?

You do not need a training cluster to contribute to OpenWALDO. Start with the
row that best describes the machine you already have.

| Hardware | Good starting work |
| --- | --- |
| Any laptop or desktop | Improve documentation, reproduce issues, review source and license evidence, prepare manifests, dry-run ingestion, and process small corpora. |
| Apple Silicon Mac | Do everything above and learn the training workflow with MLX and a small compose. Measured reference: rung 0001 (10.7M params, 81.9M tokens) completes on a 64 GB M1 Max with the built-in MLX backend at roughly 47K tokens/second, 4.5 GiB estimated (forecast), 1.93 GiB measured peak, held-out loss within 1% of the published run. |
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

On macOS, the MLX worker resolves `python3` from your PATH. If your system
python is not the interpreter that has MLX installed, `status` will detect MLX
and report READY, but training fails with `ModuleNotFoundError: No module named
'mlx'`. Put the interpreter that has MLX first on PATH before running a
compose: `export PATH=/path/to/python-with-mlx/bin:$PATH`. If WALDO can't import MLX, activate the environment where you installed it and run `waldo status` again. Use the same shell for training.

The reference composes teach and test the training process. They are not model
quality promises, and a forecast that fits in memory may still take longer or
cost more than you want.

## Choose the next step

- [Contribute documentation, code, or corpus work](contributing/README.md)
- [Learn model training](training/README.md)
- [Read the developer contracts](https://github.com/openwaldo/waldo/tree/main/docs)
