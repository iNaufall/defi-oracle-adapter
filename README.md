# Solidity Security Pattern MCP

[![iNaufall/defi-oracle-adapter MCP server](https://glama.ai/mcp/servers/iNaufall/defi-oracle-adapter/badges/score.svg)](https://glama.ai/mcp/servers/iNaufall/defi-oracle-adapter)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Dataset: CC0](https://img.shields.io/badge/dataset-CC0-green.svg)](vulnerability-acceptance-rates.json)

A lean, local-first **Model Context Protocol (MCP)** server and **CC0 dataset** for smart contract security research, focused on reproducible Solidity vulnerability acceptance-rate data and offline verification tools.

> **Status:** Active refactoring toward `v1.0.0` (2026-12-30 to 2027-05-30).  
> This repository is transitioning away from a third-party hosted endpoint to a clean, self-contained, local-first toolkit. See [ROADMAP.md](ROADMAP.md) for the milestone plan.

## What's Inside

- **Standalone CC0 dataset** — [`vulnerability-acceptance-rates.json`](vulnerability-acceptance-rates.json): 13 vulnerability categories across 38 exact-reconciled audit contests (35 Sherlock, 3 Code4rena; 9,200 total findings, 4,011 accepted). Zero API keys, zero network calls.
- **MCP server** — [`index.mjs`](index.mjs): exposes `list_vulnerability_patterns` (free, local), plus legacy `scan_contract` and `get_scan_report` tools currently being refactored (see Known Issues below).
- **Offline verification tooling** — [`tools/`](tools/): manifest hash verifier, checker self-test harness, and index consistency checks.

## Quick Start

Requires **Node.js 22+**.

```bash
git clone https://github.com/iNaufall/defi-oracle-adapter.git
cd defi-oracle-adapter
npm install
```

Verify the offline index consistency check without installing dependencies:

```bash
node tools/ranges-check.mjs
```

Download the standalone CC0 dataset directly:

```bash
curl -sO https://raw.githubusercontent.com/iNaufall/defi-oracle-adapter/main/vulnerability-acceptance-rates.json
```

## MCP Tools (Current)

| Tool | Mode | Description |
| :--- | :--- | :--- |
| `list_vulnerability_patterns` | Local / Free | Historical acceptance rates filtered by protocol type (`DEX`, `LENDING`, `BRIDGE`, `GOVERNANCE`, `STAKING`, `DERIVATIVES`, `GENERAL`). |
| `scan_contract` | Legacy remote | Currently references an upstream endpoint pending removal/abstraction. |
| `get_scan_report` | Legacy remote | Polls a job status from the legacy endpoint pending removal/abstraction. |

## Known Issues (Refactoring Backlog)

These items were documented during the 2026-12-30 baseline audit and will be resolved in small, reviewable pull requests:

1. [`index.mjs`](index.mjs) still contains legacy third-party endpoint/email/repo strings and duplicates stats instead of reading `vulnerability-acceptance-rates.json`.
2. `DERIVATIVES` is listed in the tool schema enum in [`index.mjs`](index.mjs) but missing from `ilmPatterns()`, causing a silent fallback to `GENERAL`.
3. Server version (`1.0.0`) does not match `package.json` (`1.2.3`), and `examples_accepted` contains repeated entries across categories.
4. No GitHub Actions CI workflow is configured yet.
5. `tools/verify-manifests.test.mjs` flags 4 hash mismatches in archived HTML files under `results/2026-10-25-v31/`.

Track progress in [ROADMAP.md](ROADMAP.md).

## Documentation

- [ROADMAP.md](ROADMAP.md) — 5-month plan toward frozen `v1.0.0`
- [METHODOLOGY.md](METHODOLOGY.md) — dataset reconciliation rules and limitations
- [BENCHMARK.md](BENCHMARK.md) — historical comparison notes
- [CONTRIBUTING.md](CONTRIBUTING.md) — PR workflow and scope guidelines
- [SECURITY.md](SECURITY.md) — private vulnerability reporting
- [ERRATA.md](ERRATA.md) — historical corrections log

## Attribution & License

- **Code:** MIT License — Copyright (c) 2026 iNaufall (see [LICENSE](LICENSE)).
- **Dataset (`vulnerability-acceptance-rates.json`):** CC0 1.0 public domain.
- **Upstream origin:** Initial research artifacts, measurement rules, and baseline MCP scaffolding originated from [`holistis/bug-bounty-intelligence-mcp`](https://github.com/holistis/bug-bounty-intelligence-mcp) (MIT). This repository is maintained independently by `iNaufall` and is **not** an official payment endpoint or hosted service for that upstream project. Do not send funds to any address mentioned in archived files.
