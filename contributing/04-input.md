# Prepare the ingestion input

The canonical input is a directory with `manifest.json` at its root. The
manifest records corpus and source facts, input mapping, artifact evidence,
and the exact recursive raw tree.

Use the maintained OpenWALDO fetcher or another acquisition tool that produces
the same contract. WALDO does not execute fetchers or converters.

Read the exact schema before preparing a handoff:

- [Ingestion contract](https://github.com/openwaldo/waldo/blob/main/docs/INGESTION.md)
- [Manifest contract](https://github.com/openwaldo/waldo/blob/main/docs/INGESTION-MANIFEST.md)
