# Contributor Guide

You can contribute without a GPU or access to a training cluster. Choose the
path that matches what you want to do.

## Documentation and code

Use the [documentation and code procedure](code-and-docs.md) to choose the
right repository, make a focused change, run its checks, and open a signed-off
pull request.

## Corpus work on a local machine

Use the [local corpus walkthrough](local-corpus.md) to try ingestion with a
small text file, local index, and local lookaside. It requires no cloud account
and must not be submitted as a public index contribution.

## Publish a corpus contribution

Publishing requires a manifest-backed handoff, a `waldo-index` fork, and the
writable S3 lookaside supplied by the index maintainers.

1. [Install WALDO](01-install.md)
2. [Prepare a contributor checkout](02-checkout.md)
3. [Configure publication](03-publication.md)
4. [Prepare the ingestion input](04-input.md)
5. [Dry-run the contribution](05-dry-run.md)
6. [Ingest](06-ingest.md)
7. [Review and commit](07-review.md)
8. [Update an existing corpus](08-update.md)

## Training work

Use the [Training Quickstart](../training/README.md) to forecast, train,
inspect, and export models. Reference composes and their evaluation procedures
live in the WALDO repository.

> Process only material you are authorized to use. Record source and license
> evidence accurately. Hashes prove identity, not legal rights.
