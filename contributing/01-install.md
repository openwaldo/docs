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
