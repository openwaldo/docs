# Review and commit

```
git -C /path/to/waldo-index status --short
git -C /path/to/waldo-index diff --check
git -C /path/to/waldo-index diff
waldo index verify community/example --offline
```

Review source facts, license assertions, mappings, totals, object URLs, sizes,
and SHA-256 values. Confirm that no credentials or machine-local paths entered
the index.

Stage only the paths reported by WALDO, then sign off the commit:

```
git -C /path/to/waldo-index add index.yaml community/index.yaml community/example
git -C /path/to/waldo-index commit -s -m "Add example corpus"
git -C /path/to/waldo-index push -u fork HEAD
```

After the branch is clean and published, verify the objects:

```
waldo index verify community/example --objects
waldo index audit community/example
```

Open a pull request from the contributed branch.
