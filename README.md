# harmony-marketplace

Claude Code marketplace listing for [**harmony**](https://github.com/fmogensen/harmony) — declarative config for Claude Code.

This repo exists for one reason: Claude Code's marketplace system requires a separate "listing" repo distinct from the plugin source repo. The actual plugin code lives at [fmogensen/harmony](https://github.com/fmogensen/harmony).

## Install

```sh
claude plugin marketplace add fmogensen/harmony-marketplace
claude plugin install harmony@harmony-marketplace
```

Then restart Claude Code and run `harmony init` (or see [the harmony README](https://github.com/fmogensen/harmony#readme) for the full quick-start).

## License

MIT — same as the plugin it lists.
