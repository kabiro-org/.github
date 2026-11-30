# Contributing to Kabiro

Thank you for your interest in contributing to **Kabiro**!

## Ways to Contribute

- Report bugs and share reproducible environment details
- Propose enhancements or architecture improvements in [GitHub Discussions](https://github.com/kabiro-org/kabiro/discussions)
- Submit pull requests with clean, well-tested changes
- Improve documentation, Helm operational guides, and translations

## Developer Certificate of Origin (DCO)

All commits must include a `Signed-off-by` trailer certifying that you have the right to submit the work under the Apache-2.0 license:

```sh
git commit -s -m "Describe your change"
```

## Local Setup & Verification

Kabiro uses [mise](https://mise.jdx.dev) for pinned toolchains (`bun`, `node`, `go`, `helm`, `kubeconform`, `kubectl`):

```sh
mise install
mise exec -- bun install --frozen-lockfile
mise exec -- bun run check:docs
mise exec -- bun run db:check && mise exec -- bun run zero:check
mise exec -- bun run format:check && mise exec -- bun run lint && mise exec -- bun run typecheck
mise exec -- bun run test:unit
```

See `README.md` in `kabiro-org/kabiro` for full integration, browser, Connector, and Helm verification lanes.
