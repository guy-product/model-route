# model-route

[![CI](https://github.com/guy-product/model-route/actions/workflows/ci.yml/badge.svg)](https://github.com/guy-product/model-route/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A Claude Code mod that picks a model for the PM tasks Claude hands to a subagent: Haiku for lookups, Sonnet for drafts, Opus for reviews and decisions.

- **Decides fast.** Keywords pick the type of task in under 2 ms, and a short model call reads the brief only when no keyword matches
- **Lets you choose.** There are seven kinds of task, and you set the model for each
- **Leaves your picks alone.** A model you or an agent already named never changes

## See it

```text
"where is the strategy deck"               lookup    haiku
"summarize the customer call"              recap     sonnet
"find the doc and review it for gaps"      review    opus
```

## Try it

```bash
claude plugin install model-route --marketplace guy-product/model-route
```

## More

[Install](docs/install.md) · [The task types](docs/task-types.md) · [How it works](docs/how-it-works.md) · [Options](docs/options.md) · [Trust and tests](docs/trust.md) · [Similar tools](docs/similar-tools.md)

MIT license ([LICENSE](LICENSE)).
