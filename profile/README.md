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
| [cassette-fetch](https://github.com/vovanmix-oss/cassette-fetch) | [npm](https://www.npmjs.com/package/cassette-fetch) | Zero-dependency universal `globalThis.fetch` HTTP, Server-Sent Events (SSE), MCP Streamable-HTTP, and NDJSON VCR cassette recorder, OPSEC secret sanitizer, and offline test replayer |
| [pytest-sse-cassette](https://github.com/vovanmix-oss/pytest-sse-cassette) | [PyPI](https://pypi.org/project/pytest-sse-cassette/) | Deterministic `httpx` sync & async Server-Sent Events (SSE), MCP Streamable-HTTP, and NDJSON VCR cassette recorder, OPSEC secret redactor, and `pytest` plugin fixing `vcrpy#989` streaming hangs |
| [sarif-baseline](https://github.com/vovanmix-oss/sarif-baseline) | [npm](https://www.npmjs.com/package/sarif-baseline) + GitHub Action | Git-diff line-shift-invariant OASIS SARIF 2.1.0 pull-request regression gate, expiring `.sarif-baseline.json` waivers, and sticky PR comments built on `ci-report-kit` |
| [prek-lint](https://github.com/vovanmix-oss/prek-lint) | [PyPI](https://pypi.org/project/prek-lint/) + pre-commit + GitHub Action | Zero-dependency supply-chain & OPSEC linter for `.pre-commit-config.yaml` and `prek.toml` (`PKL001`–`PKL006`) with pre-commit hook, GitHub Action, and OASIS SARIF 2.1.0 output |

## 2. Typed Financial, Market-Data & SEC Regulatory Primitives

| Repository | Registry | Purpose |
| :--- | :--- | :--- |
| [robinhood-nodets](https://github.com/vovanmix-oss/robinhood-nodets) | [npm](https://www.npmjs.com/package/robinhood-nodets) | Typed Node.js & TypeScript client library for Robinhood equities, options, crypto, fundamentals, quotes, and portfolio workflows |
| [edgar-xbrl](https://github.com/vovanmix-oss/edgar-xbrl) | [npm](https://www.npmjs.com/package/edgar-xbrl) | Zero-dependency TypeScript SEC EDGAR client, point-in-time restatement-safe US-GAAP/IFRS `companyfacts` normalizer (standalone Q4 & TTM), Inline XBRL, Form 4, and 13F-HR parser |
| [trading-sessions](https://github.com/vovanmix-oss/trading-sessions) | [npm](https://www.npmjs.com/package/trading-sessions) | Zero-dependency TypeScript global exchange trading sessions, holidays, early closes, lunch breaks, and T+1/T+2 settlement engine across 10 global MICs |
| [pydantic-money](https://github.com/vovanmix-oss/pydantic-money) | [PyPI](https://pypi.org/project/pydantic-money/) | Zero-float-bug immutable ISO-4217 `Decimal` `Money` value type (including `XCG`) with Largest-Remainder penny allocation (Foemmel's Conundrum) and native Pydantic v2 validation & OpenAPI JSON Schema support |
| [cashflow-math](https://github.com/vovanmix-oss/cashflow-math) | [npm](https://www.npmjs.com/package/cashflow-math) | Zero-dependency TypeScript guaranteed-convergent `XIRR`/`XNPV`/`IRR`/`MIRR`/`PMT`/`RATE` solver and quantitative portfolio risk analytics (`TWRR`, `Sharpe`, `Sortino`, `Calmar`, `MaxDrawdown`, `Ulcer`, `VaR`/`CVaR`, `Beta`/`Alpha`) |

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
| [fetch-sse-kit](https://github.com/vovanmix-oss/fetch-sse-kit) | [npm](https://www.npmjs.com/package/fetch-sse-kit) | Zero-dependency universal `POST`/`GET` `fetch` Server-Sent Events (SSE) & MCP Streamable-HTTP client with `AsyncGenerator` streaming, drop-in `@microsoft/fetch-event-source` compatibility, `Last-Event-ID` resumption, and leak-free `AbortController` teardown |
| [ndjson-kit](https://github.com/vovanmix-oss/ndjson-kit) | [npm](https://www.npmjs.com/package/ndjson-kit) | Zero-dependency universal WHATWG & Node.js streaming NDJSON / JSON Lines parser, serializer, and `fetch` helper fixing `null`-value stream truncation (`ndjson#6`) with pre-allocation `maxLineBytes` DoS protection |
| [sqlitedict-async](https://github.com/vovanmix-oss/sqlitedict-async) | [PyPI](https://pypi.org/project/sqlitedict-async/) | Zero-dependency stdlib `sqlite3` WAL-mode sync & `asyncio` persistent JSON-safe key-value dictionary with multi-table connection sharing, zero `pickle` RCE surface, and transactional `revert_to(tx_id)` checkpoints |
