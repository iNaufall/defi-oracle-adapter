# Contributing

Thanks for helping improve **defi-oracle-adapter** (local-first Solidity Security Pattern MCP & CC0 dataset).

## Workflow

1. Create a focused feature branch from `main` (e.g., `fix/derivatives-pattern-map`).
2. Keep pull requests **small, readable, and single-purpose** — avoid bundling unrelated edits.
3. Run the relevant checks locally before opening a PR:
   ```bash
   node tools/ranges-check.mjs
   node --test tools/*.test.mjs
   ```
4. Include a short PR description covering what changed, why, and how you verified it.

## Scope & Principles

- **Local-first by default:** prefer zero-dependency, offline-verifiable tooling over hardcoded remote endpoints.
- **Single source of truth:** load dataset values directly from [`vulnerability-acceptance-rates.json`](vulnerability-acceptance-rates.json) instead of duplicating tables.
- **Concise code:** favor small, well-tested ESM modules over large monolithic files.
- **No unverified claims:** document limitations plainly and record data corrections in [`ERRATA.md`](ERRATA.md).

## Reporting Issues

- Bugs and feature requests: open a GitHub issue with reproduction steps.
- Security vulnerabilities: follow [`SECURITY.md`](SECURITY.md) for private reporting.
