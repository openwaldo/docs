# OpenWALDO quickstarts

This repository contains two user guides:

- [Training Quickstart](src/quickstarts/training.md)
- [Contributor Quickstart](src/quickstarts/contributing.md)

Programmatic contracts and developer requirements live with the WALDO source
under [`waldo/docs`](https://github.com/openwaldo/waldo/tree/main/docs).

## Build

```
make html
make pdf
make all
make serve
```

Outputs are written to:

- `output/html/quickstarts/training.html`
- `output/html/quickstarts/contributing.html`
- `output/pdf/openwaldo-training-quickstart.pdf`
- `output/pdf/openwaldo-contributor-quickstart.pdf`

Run `make check` for dependency-free content checks. Generated output and the
local PDF environment are not committed.

## Documentation rules

- Keep quickstarts short and runnable.
- Document only implemented behavior.
- Link to technical contracts instead of duplicating them.
- State side effects and safety boundaries plainly.
