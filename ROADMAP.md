# Roadmap (2026-12-30 → 2027-05-30)

A focused 5-month engineering plan to turn `defi-oracle-adapter` into a clean, self-contained, local-first Solidity Security Pattern MCP server and dataset—frozen at `v1.0.0` at the end of May 2027.

Every milestone is delivered via small, single-purpose pull requests with concise code and automated checks.

## Phase 1 — Foundation & Hygiene (Dec 30, 2026 – Jan 31, 2027)

- [x] Rebrand `README.md`, `CITATION.cff`, and `CONTRIBUTING.md` with honest upstream attribution and remove third-party payment/endpoint claims.
- [ ] Add GitHub Actions CI running Node 22 checks (`tools/ranges-check.mjs` and unit tests) on every PR.
- [ ] Remove stray root artifacts (`fix.py`) and tighten `.gitignore`.
- [ ] Clean remaining third-party references in `index.mjs` and test fixtures (`test/stub-api.mjs`, `test/x402-challenge.test.mjs`).
- [ ] Resolve or document the 4 archived HTML hash mismatches reported by `tools/verify-manifests.test.mjs` and clarify CLI usage of `tests/ossr-001-finding-id-membership.test.mjs`.

## Phase 2 — Lean Local-First Core (Feb 2027)

- [ ] Load pattern data directly from `vulnerability-acceptance-rates.json` as the single source of truth (remove duplicated table in `index.mjs`).
- [ ] Fix `DERIVATIVES` protocol mapping and deduplicate pattern examples.
- [ ] Sync MCP server version from `package.json` dynamically.
- [ ] Make optional remote scanning configurable via environment variable (off by default; zero hardcoded third-party hosts).
- [ ] Add concise local MCP tools: `search_patterns`, `get_pattern_stats`, and `list_vulnerability_patterns`.

## Phase 3 — Developer Experience & Tooling (Mar 2027)

- [ ] Add minimal CLI mode (`npx` / `node bin`) to query acceptance rates directly from the terminal as JSON or table.
- [ ] Add JSON Schema validation for `vulnerability-acceptance-rates.json`.
- [ ] Provide ready-to-paste configs for Claude Desktop, Claude Code, Cursor, and VS Code.
- [ ] Add compact `examples/` demonstrating offline integration in Node.js and Python.
- [ ] Cut `v0.5.0` pre-release.

## Phase 4 — Quality, Hardening & Docs (Apr 2027)

- [ ] Expand unit and edge-case test coverage (invalid inputs, unknown protocol types, malformed JSON, stdio transport).
- [ ] Add input validation, strict error messages, and dependency audit check.
- [ ] Reorganize archived research docs cleanly (without breaking existing links).
- [ ] Verify reproducible offline checks (`tools/checker-selftest.mjs`, `tools/verify-manifests.mjs`, `tools/ranges-check.mjs`).
- [ ] Cut `v0.9.0` release candidate.

## Phase 5 — `v1.0.0` Finalization & Freeze (May 2027)

- [ ] Finalize public MCP tool schemas and CLI flags (semver guarantee).
- [ ] Publish complete `CHANGELOG.md` and concise architecture overview.
- [ ] Verify clean install from scratch, Docker build, and all CI badges green.
- [ ] Tag and publish **`v1.0.0`**, then transition repository to stable / maintenance-only mode (2027-05-30).
