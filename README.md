# stake-engine-md-doc

An unofficial markdown mirror of the [Stake Engine](https://stake-engine.com/docs) developer documentation.

## Why this repo exists

The official Stake Engine documentation at `https://stake-engine.com/docs` is rendered as a client-side single-page application. The HTML returned by a plain HTTP request (`curl`, `wget`, `fetch`, etc.) contains no documentation content — only the JavaScript shell that loads it in the browser.

This makes the docs effectively unreachable for:

- LLM agents and coding assistants that fetch pages over HTTP
- Offline reading and full-text search (`grep`, `ripgrep`, IDE search)
- Scripts, scrapers, and any non-browser tooling
- People with flaky connections or strict network policies

This repository republishes the same content as plain markdown so anyone — humans or machines — can read, search, diff, fork, and link to it with standard tools.

## What's in here

64 markdown files covering the full documentation tree as of the import date noted in [`INDEX.md`](./INDEX.md):

- **Getting Started** — overview, RGS details, wallet endpoints, RGS example
- **Front End** — PixiJS/Svelte framework, dependencies, file structure, events, UI
- **Math** — Python SDK, game state structure, source files, calculations, optimization
- **Approval Guidelines** — submission checklist, jurisdiction & quality requirements, replay/tile requirements, math verification
- **Legal** — privacy policy, terms

Start with [`INDEX.md`](./INDEX.md) for the full table of contents, or jump straight into [`introduction.md`](./introduction.md).

## Source and freshness

- **Source:** <https://stake-engine.com/docs>
- **Imported on:** 2026-04-21

The upstream docs change over time. This repo is a snapshot, not a live mirror — verify against the official site if accuracy is critical for your use case.

## Disclaimer

This is an **unofficial** archive maintained for accessibility purposes. All documentation content is the property of its original authors and is reproduced here under fair use for the benefit of developers building on Stake Engine. If you represent Stake Engine and would like changes made, please open an issue.

## Contributing

Pull requests are welcome — particularly:

- Re-imports that refresh content from the upstream docs
- Fixes for broken internal links or formatting
- Restoration of images / diagrams that were referenced in the original HTML

## License

The mirrored documentation content remains under its original copyright. The structure of this repository (the index, scripts, README) is released into the public domain.
