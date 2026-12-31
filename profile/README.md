# vovanmix-oss

Zero-dependency developer CI security gates, Model Context Protocol (MCP) conformance & schema tooling, OS-native agent confinement runtimes, and typed financial market-data primitives.

Every published npm package in our CI and MCP suite ships with signed **SLSA Build Level 2 / Sigstore provenance** via GitHub Actions OIDC, zero heavy transitive bloat, and deterministic SARIF 2.1.0 / JUnit XML / JSON reporting.

## 1. Developer CI Gates, MCP Conformance & Supply-Chain Security

| Repository | Registry / Action | Purpose |
| :--- | :--- | :--- |
| [agent-config-guard](https://github.com/vovanmix-oss/agent-config-guard) | [npm](https://www.npmjs.com/package/agent-config-guard) + GitHub Action | 14-rule static security, hook-injection, Trojan-Unicode, and OPSEC scanner for `.claude/`, `.codex/`, `.cursor/`, `AGENTS.md`, and `.mcp.json` with SARIF 2.1.0 output |
| [mcp-schema-budget](https://github.com/vovanmix-oss/mcp-schema-budget) | [npm](https://www.npmjs.com/package/mcp-schema-budget) + GitHub Action | Deterministic MCP tool-schema cross-client compatibility validator (Claude, OpenAI Strict, Gemini), Standard Schema v1 adapter, and token-budget CI gate |
| [vitest-mcp-conformance](https://github.com/vovanmix-oss/vitest-mcp-conformance) | [npm](https://www.npmjs.com/package/vitest-mcp-conformance) + GitHub Action | Wire-level MCP stdio & Streamable HTTP protocol conformance runner, OAuth 2.1 DCR/PKCE mock server, sanitized HAR recorder, and Vitest matcher |
| [eslint-sarif-next](https://github.com/vovanmix-oss/eslint-sarif-next) | [npm](https://www.npmjs.com/package/eslint-sarif-next) + GitHub Action | Zero-`eslint`-dependency ESLint v9 & v10 flat-config SARIF 2.1.0 formatter and backpressure-safe streaming monorepo writer |
| [lockguard-ci](https://github.com/vovanmix-oss/lockguard-ci) | [npm](https://www.npmjs.com/package/lockguard-ci) + GitHub Action | Supply-chain lockfile CI gate for npm, pnpm, and bun enforcing package publish-age cool-offs, postinstall script blocks, SHA-512 integrity, and typosquat checks |
| [pytest-ctrf-report](https://github.com/vovanmix-oss/pytest-ctrf-report) | [PyPI](https://pypi.org/project/pytest-ctrf-report/) | Zero-dependency `pytest` 8/9+ plugin emitting CTRF v0.0.4 JSON, drop-in `pytest-json-report` v1 JSON, and OASIS SARIF 2.1.0 with `xdist` & `rerun` support |
| [sarifkit](https://github.com/vovanmix-oss/sarifkit) | [PyPI](https://pypi.org/project/sarifkit/) | Typed Python 3.10+ OASIS SARIF 2.1.0 + Errata 01 SDK, validator, fingerprinter, multi-shard merger, git-diff baseline gate, and JUnit XML converter |
| [ci-report-kit](https://github.com/vovanmix-oss/ci-report-kit) | [npm](https://www.npmjs.com/package/ci-report-kit) + GitHub Action | Zero-dependency OASIS SARIF 2.1.0 & JUnit XML builder, validator, multi-shard merger, FNV-1a fingerprinter, and GitHub Actions annotator |
| [har-kit](https://github.com/vovanmix-oss/har-kit) | [npm](https://www.npmjs.com/package/har-kit) + GitHub Action | Zero-dependency W3C HAR 1.2 strict validator, deterministic secret & OPSEC redactor, and browser trace sanitizer |

## 2. Typed Financial, Market-Data & SEC Regulatory Primitives

| Repository | Registry | Purpose |
| :--- | :--- | :--- |
| [robinhood-nodets](https://github.com/vovanmix-oss/robinhood-nodets) | [npm](https://www.npmjs.com/package/robinhood-nodets) | Typed Node.js & TypeScript client library for Robinhood equities, options, crypto, fundamentals, quotes, and portfolio workflows |
| [edgar-xbrl](https://github.com/vovanmix-oss/edgar-xbrl) | [npm](https://www.npmjs.com/package/edgar-xbrl) | Zero-dependency TypeScript SEC EDGAR client, point-in-time restatement-safe US-GAAP/IFRS `companyfacts` normalizer (standalone Q4 & TTM), Inline XBRL, Form 4, and 13F-HR parser |
| [trading-sessions](https://github.com/vovanmix-oss/trading-sessions) | [npm](https://www.npmjs.com/package/trading-sessions) | Zero-dependency TypeScript global exchange trading sessions, holidays, early closes, lunch breaks, and T+1/T+2 settlement engine across 10 global MICs |

## 3. Local-First Agent Runtimes, OS Confinement & Privacy State

| Repository | Registry | Purpose |
| :--- | :--- | :--- |
| [procbox](https://github.com/vovanmix-oss/procbox) | [PyPI](https://pypi.org/project/procbox/) / [npm](https://www.npmjs.com/package/procbox-js) | Zero-Docker OS-native subprocess confinement SDK (Linux Bubblewrap/Landlock + macOS Seatbelt + SSRF-blocking domain proxy) with zero working-tree dotfile leaks on `SIGKILL` |
| [otel-scrub](https://github.com/vovanmix-oss/otel-scrub) | [npm](https://www.npmjs.com/package/otel-scrub) / [PyPI](https://pypi.org/project/otel-scrub/) | Zero-dependency deterministic, reversible AES-256-GCM vault-backed PII and secret scrubber for LLM prompts, MCP payloads, and OpenTelemetry `gen_ai.*` traces |
| [mcp-session-map](https://github.com/vovanmix-oss/mcp-session-map) | [npm](https://www.npmjs.com/package/mcp-session-map) | Stateless resumability `EventStore` and O(1) `sessionId <-> streamId` routing engine for `@modelcontextprotocol/sdk` Streamable HTTP across Memory, NDJSON WAL, and Redis/Valkey |
| [pew](https://github.com/vovanmix-oss/pew) | Source | Trigger-agnostic minimal execution harness with filesystem-only state, cron scheduling, and adaptive heartbeat memory |
| [pika](https://github.com/vovanmix-oss/pika) | Source | Fail-closed, loopback-bound local GitHub Webhook daemon orchestrating isolated multi-role PR reviews and coding runs |
| [abyss](https://github.com/vovanmix-oss/abyss) | Source | Headless schema-less storage, semantic search, and immutable revert-ledger REST engine backed by PostgreSQL and pgvector |
| [watchtower](https://github.com/vovanmix-oss/watchtower) | Source | Headless website and endpoint change-monitoring daemon with SQLite blueprints, adaptive polling, ntfy alerts, and MCP server |
