# Prepare a contributor checkout

The managed default index is read-only. Contributions require a separate,
writable checkout:

```
git clone https://github.com/openwaldo/waldo-index.git /path/to/waldo-index
git -C /path/to/waldo-index remote add fork \
  git@github.com:YOUR-ACCOUNT/waldo-index.git
waldo config set index /path/to/waldo-index
waldo index pull
```

Create a branch before ingestion:

```
git -C /path/to/waldo-index switch -c add-example-corpus
```
