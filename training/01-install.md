# Install WALDO

WALDO requires Go 1.25 or newer.

```
git clone https://github.com/openwaldo/waldo.git
cd waldo
go build -o ./waldo ./cmd/waldo
sudo install -m 0755 ./waldo /usr/local/bin/waldo
waldo --version
```

When already running as root, omit `sudo`.

## Check the machine and corpus

A fresh installation has no configured index. WALDO automatically uses its
managed, read-only public index.

```
waldo status
waldo index show core/common-pile/public-domain-review
waldo index verify core/common-pile/public-domain-review
```

`waldo status` reports the available training backend. The default
`model.backend` value is `auto`; it never silently selects the fake test
backend.
