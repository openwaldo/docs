# Contribute documentation or code

Choose the repository that owns the change:

- [`openwaldo/docs`](https://github.com/openwaldo/docs) contains short user
  guides.
- [`openwaldo/waldo`](https://github.com/openwaldo/waldo) contains the CLI,
  implementation, developer contracts, and active architecture decisions.
- [`openwaldo/waldo-index`](https://github.com/openwaldo/waldo-index) contains
  published corpus metadata. Use the [corpus publication
  procedure](README.md#publish-a-corpus-contribution) for index changes.

Read the repository's `AGENTS.md` before editing. Keep a change focused and
describe implemented behavior only. User procedures belong in `openwaldo/docs`;
programmatic contracts belong in `openwaldo/waldo/docs`.

Create a branch in your fork and make the change. For WALDO code, run the
repository checks before committing:

```
gofmt -w .
./testing/all.sh
```

For documentation, check the changed Markdown, follow every relative link, and
verify every command against the current CLI or implementation.

Review and commit the result with a developer sign-off:

```
git status --short
git diff --check
git diff
git add <changed-paths>
git commit -s
```

Push the branch to your fork and open a pull request. Explain the problem, the
change, and the validation you performed.
