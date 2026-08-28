# Train directly from a corpus

For a small experiment, initialize an architecture and train directly from
reviewed index paths:

```
waldo model init experiment --preset 10m
waldo model forecast core/common-pile/public-domain-review
waldo model train experiment core/common-pile/public-domain-review --epochs 1
```

An omitted corpus selection means the entire resolved index. Prefer an
explicit selection.
