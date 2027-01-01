# vovanmix-oss

Zero-dependency TypeScript and Python developer primitives for **AI agent engineering & MCP protocol conformance**, **deterministic CI & SARIF 2.1.0 security gates**, and **quantitative financial market data**.

Every library ships strict TypeScript/Python typing, zero heavy transitive dependencies, `llms.txt` agent manifests, deterministic `--json` CLI contracts with explicit exit codes (`0` / `1` / `2`), and one-command real-world verification suites (`npm run test:e2e` / `npm run verify:real`).

## Featured Flagships

| Flagship | Distribution | Real-World Problem Solved & Reproducible Proof |
| :--- | :--- | :--- |
| **[agentvcr](https://github.com/vovanmix-oss/agentvcr)** | [npm](https://www.npmjs.com/package/agentvcr) · Python SDK · GitHub Action (`@v1`) | Deterministic streaming SSE, multi-provider LLM semantic canonicalizer (survives Turn 2+ tool-call ID & timestamp drift), MCP `2025-11-25` `stdio` & Streamable HTTP VCR, and `CVE-2026-19897`-safe Polly.JS `.har` migrator. Verified across 8 live multi-process TCP/child-process scenarios (`npm run test:e2e`). |
| **[genaitrace](https://github.com/vovanmix-oss/genaitrace)** | [npm](https://www.npmjs.com/package/genaitrace) · Python SDK · GitHub Action (`@v1`) | Zero-Docker local OpenTelemetry `gen_ai.*` (binary OTLP/Protobuf+gzip & JSON) and OpenInference trace collector (`127.0.0.1:4318`), SQLite WAL+FTS5 store, offline HTML flamegraph viewer, and CI PR token/cost/tool-loop regression gate (`npm run test:e2e`). |
| **[agent-config-guard](https://github.com/vovanmix-oss/agent-config-guard)** | [npm](https://www.npmjs.com/package/agent-config-guard) · GitHub Action (`@v1`) | 14-rule static security, hook-injection, Trojan-Unicode (`U+E0000` / BiDi), and OPSEC scanner + safe auto-fixer for `.claude/`, `.codex/`, `.cursor/`, `AGENTS.md`, and `.mcp.json` emitting OASIS SARIF 2.1.0 (`npm run verify:real`). |
| **[mcp-schema-budget](https://github.com/vovanmix-oss/mcp-schema-budget)** | [npm](https://www.npmjs.com/package/mcp-schema-budget) · GitHub Action (`@v1`) | Cross-client MCP `tools/list` JSON Schema compiler auditor (`anthropic-claude`, `openai-strict`, `google-gemini`, `mcp-2026-core`), `@standard-schema/spec` v1 adapter, and `.mcp-budget.json` context-token lockfile CI gate (`npm run verify:real`). |
| **[vitest-mcp-conformance](https://github.com/vovanmix-oss/vitest-mcp-conformance)** | [npm](https://www.npmjs.com/package/vitest-mcp-conformance) · GitHub Action (`@v1`) | Dual-revision (`2025-11-25` stateful & `2026-07-28` stateless) MCP wire-protocol conformance runner across HTTP/SSE, `stdio`, and SDK `InMemoryTransport`, with loopback OAuth 2.1 DCR/PKCE `S256` mock server and redacted HAR traces (`npm run verify:real`). |
| **[edgar-xbrl](https://github.com/vovanmix-oss/edgar-xbrl)** | [npm](https://www.npmjs.com/package/edgar-xbrl) · CLI | SEC EDGAR Fair-Access client, point-in-time (`asOfDate`) US-GAAP/IFRS `companyfacts` normalizer (synthesizing 90-day Q2/Q3 YTD cash flows, standalone Q4, and TTM across non-December fiscal calendars), iXBRL, Form 4, and Form 13F-HR XML parser. Verified against authentic `AAPL`, `MSFT`, `NVDA`, and Berkshire 13F filings (`npm run verify:real`). |

## 1. AI Agent, MCP & LLM Observability Tooling

| Repository | Registry / Action | Purpose |
| :--- | :--- | :--- |
| [agentvcr](https://github.com/vovanmix-oss/agentvcr) | [npm](https://www.npmjs.com/package/agentvcr) · Python · Action | Streaming SSE, multi-provider LLM semantic canonicalizer, MCP `stdio` & HTTP VCR, cross-chunk secret scrubber, and Polly.JS `.har` migrator |
| [genaitrace](https://github.com/vovanmix-oss/genaitrace) | [npm](https://www.npmjs.com/package/genaitrace) · Python · Action | Local OTLP/Protobuf+JSON `gen_ai.*` & OpenInference trace collector, SQLite WAL+FTS5 store, HTML flamegraph analyzer, and CI token/cost regression gate |
| [mcp-schema-budget](https://github.com/vovanmix-oss/mcp-schema-budget) | [npm](https://www.npmjs.com/package/mcp-schema-budget) · Action | Deterministic MCP tool-schema cross-client compatibility validator (Claude, OpenAI Strict, Gemini), Standard Schema v1 adapter, and token-budget CI gate |
| [vitest-mcp-conformance](https://github.com/vovanmix-oss/vitest-mcp-conformance) | [npm](https://www.npmjs.com/package/vitest-mcp-conformance) · Action | Wire-level MCP `stdio` & Streamable HTTP conformance runner (`2025-11-25` & `2026-07-28`), OAuth 2.1 DCR/PKCE mock server, and Vitest matcher |
| [mcp-session-map](https://github.com/vovanmix-oss/mcp-session-map) | [npm](https://www.npmjs.com/package/mcp-session-map) | Stateless resumability `EventStore` and O(1) `sessionId <-> streamId` routing engine for `@modelcontextprotocol/sdk` Streamable HTTP across Memory, NDJSON WAL, and Redis/Valkey |
| [procbox](https://github.com/vovanmix-oss/procbox) | [npm (`procbox-js`)](https://www.npmjs.com/package/procbox-js) · Python | Zero-Docker OS-native subprocess confinement SDK (Linux Bubblewrap/Landlock + macOS Seatbelt + SSRF-blocking domain proxy) with zero working-tree dotfile leaks on `SIGKILL` |
| [otel-scrub](https://github.com/vovanmix-oss/otel-scrub) | [npm](https://www.npmjs.com/package/otel-scrub) · Python | Zero-dependency deterministic, reversible AES-256-GCM vault-backed PII and secret scrubber for LLM prompts, MCP payloads, and OpenTelemetry `gen_ai.*` traces |
| [cassette-fetch](https://github.com/vovanmix-oss/cassette-fetch) | [npm](https://www.npmjs.com/package/cassette-fetch) | Universal `globalThis.fetch` HTTP, Server-Sent Events (SSE), MCP Streamable-HTTP, and NDJSON VCR cassette recorder and secret sanitizer |
| [pytest-sse-cassette](https://github.com/vovanmix-oss/pytest-sse-cassette) | Python (`pytest`) | Deterministic `httpx` sync & async streaming SSE, MCP Streamable-HTTP, and NDJSON VCR cassette recorder and `pytest` plugin |
| [fetch-sse-kit](https://github.com/vovanmix-oss/fetch-sse-kit) | [npm](https://www.npmjs.com/package/fetch-sse-kit) | Universal `POST`/`GET` `fetch` Server-Sent Events & MCP Streamable-HTTP client with `AsyncGenerator` streaming, `Last-Event-ID` resumption, and `@microsoft/fetch-event-source` drop-in API |
| [ndjson-kit](https://github.com/vovanmix-oss/ndjson-kit) | [npm](https://www.npmjs.com/package/ndjson-kit) | Universal WHATWG & Node.js streaming NDJSON / JSON Lines parser, serializer, and `fetch` helper with pre-allocation `maxLineBytes` DoS protection |
| [sqlitedict-async](https://github.com/vovanmix-oss/sqlitedict-async) | [PyPI](https://pypi.org/project/sqlitedict-async/) | Zero-dependency stdlib `sqlite3` WAL-mode sync & `asyncio` persistent JSON-safe key-value dictionary with zero `pickle` surface and transactional `revert_to(tx_id)` checkpoints |

## 2. CI, SARIF & Supply-Chain Security Gates

| Repository | Registry / Action | Purpose |
| :--- | :--- | :--- |
| [agent-config-guard](https://github.com/vovanmix-oss/agent-config-guard) | [npm](https://www.npmjs.com/package/agent-config-guard) · Action | 14-rule static security, shell-hook injection, Trojan-Unicode, and OPSEC scanner + fixer for `.claude/`, `.codex/`, `.cursor/`, `AGENTS.md`, and `.mcp.json` |
| [ci-report-kit](https://github.com/vovanmix-oss/ci-report-kit) | [npm](https://www.npmjs.com/package/ci-report-kit) · Action | Zero-dependency OASIS SARIF 2.1.0 & JUnit XML 1.0 builder, validator, multi-shard merger, bidirectional converter, FNV-1a fingerprinter, and GitHub Actions annotator |
| [har-kit](https://github.com/vovanmix-oss/har-kit) | [npm](https://www.npmjs.com/package/har-kit) · Action | Zero-dependency W3C HAR 1.2 strict validator (`har-validator` replacement), structure-preserving base64/cookie/WebSocket secret redactor, and OPSEC sanitizer |
| [eslint-sarif-next](https://github.com/vovanmix-oss/eslint-sarif-next) | [npm](https://www.npmjs.com/package/eslint-sarif-next) · Action | Zero-`eslint`-dependency ESLint v9 & v10 flat-config SARIF 2.1.0 formatter and backpressure-safe 25k-finding streaming monorepo writer |
| [sarif-baseline](https://github.com/vovanmix-oss/sarif-baseline) | [npm](https://www.npmjs.com/package/sarif-baseline) · Action | Git-diff line-shift-invariant OASIS SARIF 2.1.0 pull-request regression gate, expiring `.sarif-baseline.json` waivers, and sticky PR summaries |
| [sarifkit](https://github.com/vovanmix-oss/sarifkit) | Python (`sarifkit-py`) | Zero-dependency typed Python 3.10+ OASIS SARIF 2.1.0 + Errata 01 SDK, validator, fingerprinter, multi-shard merger, git-diff baseline gate, and JUnit XML converter |
| [pytest-ctrf-report](https://github.com/vovanmix-oss/pytest-ctrf-report) | [PyPI](https://pypi.org/project/pytest-ctrf-report/) | Zero-dependency `pytest` 8/9+ plugin & CLI emitting CTRF v0.0.4 JSON, drop-in `pytest-json-report` v1 JSON, OASIS SARIF 2.1.0, and GitHub Step Summaries |
| [lockguard-ci](https://github.com/vovanmix-oss/lockguard-ci) | [npm](https://www.npmjs.com/package/lockguard-ci) · Action | Supply-chain lockfile CI gate for npm, pnpm, and bun enforcing publish-age cool-offs, postinstall script blocks, SHA-512 integrity, and typosquat checks |
| [prek-lint](https://github.com/vovanmix-oss/prek-lint) | [PyPI](https://pypi.org/project/prek-lint/) · Action | Zero-dependency supply-chain & OPSEC linter for `.pre-commit-config.yaml` and `prek.toml` (`PKL001`–`PKL006`) with pre-commit hook, GitHub Action, and SARIF 2.1.0 output |

## 3. Quantitative Finance & Regulatory Market Primitives

| Repository | Registry | Purpose |
| :--- | :--- | :--- |
| [edgar-xbrl](https://github.com/vovanmix-oss/edgar-xbrl) | [npm](https://www.npmjs.com/package/edgar-xbrl) | Zero-dependency SEC EDGAR client, point-in-time US-GAAP/IFRS `companyfacts` normalizer (Q2/Q3 YTD cash-flow subtraction, derived Q4 & TTM), iXBRL, Form 4, and 13F-HR XML parser |
| [cashflow-math](https://github.com/vovanmix-oss/cashflow-math) | [npm](https://www.npmjs.com/package/cashflow-math) | Safeguarded Newton + Brent-Dekker `XIRR`/`XNPV`/`IRR`/`MIRR`/`PMT`/`IPMT`/`PPMT`/`RATE` solver and quantitative portfolio risk analytics (`TWRR`, `CAGR`, `Sharpe`, `Sortino`, `Calmar`, `MaxDrawdown`, `Ulcer`, `VaR`/`CVaR`, `Beta`/`Alpha`) |
| [pydantic-money](https://github.com/vovanmix-oss/pydantic-money) | [PyPI](https://pypi.org/project/pydantic-money/) | Immutable 2026 ISO-4217 `Decimal` & minor-unit `Money` value type (including `XCG`) with Largest-Remainder penny allocation and native Pydantic v2 / OpenAPI hooks |
| [trading-sessions](https://github.com/vovanmix-oss/trading-sessions) | [npm](https://www.npmjs.com/package/trading-sessions) | Global stock exchange session, holiday, early-close, lunch-break, DST UTC window, and `T+1`/`T+2` settlement engine across `XNYS`, `XNAS`, `XCBO`, `XCME`, `XTSE`, `XLON`, `XETR`, `XPAR`, `XTKS`, and `XHKG` |
| [robinhood-nodets](https://github.com/vovanmix-oss/robinhood-nodets) | [npm](https://www.npmjs.com/package/robinhood-nodets) | Typed Node.js & TypeScript client library for Robinhood equities, options, crypto, fundamentals, quotes, and portfolio workflows |

## 4. Local Harnesses & Headless Services (Source)

| Repository | Status | Purpose |
| :--- | :--- | :--- |
| [pew](https://github.com/vovanmix-oss/pew) | Source | Trigger-agnostic minimal execution harness with filesystem-only state, cron scheduling, and adaptive heartbeat memory |
| [pika](https://github.com/vovanmix-oss/pika) | Source | Fail-closed, loopback-bound local GitHub Webhook daemon orchestrating isolated multi-role PR reviews and coding runs |
| [abyss](https://github.com/vovanmix-oss/abyss) | Source | Headless schema-less storage, semantic search, and immutable revert-ledger REST engine backed by PostgreSQL and pgvector |
| [watchtower](https://github.com/vovanmix-oss/watchtower) | Source | Headless website and endpoint change-monitoring daemon with SQLite blueprints, adaptive polling, ntfy alerts, and MCP server |
