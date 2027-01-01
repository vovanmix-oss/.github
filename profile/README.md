# vovanmix-oss

Zero-dependency, deterministic TypeScript and Python developer primitives built for AI coding agents, CI security gates, and quantitative finance. Every library ships strict types, reproducible test suites, `llms.txt` agent references, and machine-readable CLI contracts (`--json` and explicit exit codes).

## AI Agent & MCP Tooling

- **[mcp-session-map](https://github.com/vovanmix-oss/mcp-session-map)** (`npm`): Zero-dependency MCP Streamable HTTP session store, resumability log, and SSE event replay engine.
- **[mcp-schema-budget](https://github.com/vovanmix-oss/mcp-schema-budget)** (`npm`): Measure, lint, and budget MCP tool-definition JSON Schemas before they bloat model context windows.
- **[vitest-mcp-conformance](https://github.com/vovanmix-oss/vitest-mcp-conformance)** (`npm`): Vitest conformance and protocol test harness for Model Context Protocol servers.
- **[agentvcr](https://github.com/vovanmix-oss/agentvcr)** (`npm`): Deterministic record/replay VCR for LLM, MCP, and tool-calling HTTP workflows with secret redaction.
- **[agent-config-guard](https://github.com/vovanmix-oss/agent-config-guard)** (`npm`): Static security linter for MCP server configs, Claude/Cursor agent rules, and credential leaks with SARIF output.
- **[otel-scrub](https://github.com/vovanmix-oss/otel-scrub)** (`npm`): Zero-dependency OpenTelemetry span and log PII/secret redactor for AI agent telemetry.
- **[genaitrace](https://github.com/vovanmix-oss/genaitrace)** (`PyPI`): Lightweight OpenTelemetry GenAI semantic-convention tracer and PII scrubber for Python LLM pipelines.
- **[procbox](https://github.com/vovanmix-oss/procbox)** (`npm: procbox-js`): Bounded-output subprocess runner with timeout enforcement, process-tree cleanup, and environment filtering.
- **[cassette-fetch](https://github.com/vovanmix-oss/cassette-fetch)** (`npm`): Native Fetch API HTTP cassette recorder and deterministic replay middleware.
- **[fetch-sse-kit](https://github.com/vovanmix-oss/fetch-sse-kit)** (`npm`): Spec-compliant Server-Sent Events parser, encoder, and reconnect client for native `fetch`.
- **[ndjson-kit](https://github.com/vovanmix-oss/ndjson-kit)** (`npm`): Streaming NDJSON parser, serializer, and Web Streams transform utilities.
- **[pytest-sse-cassette](https://github.com/vovanmix-oss/pytest-sse-cassette)** (`PyPI`): Pytest fixture for recording and deterministically replaying Server-Sent Events (SSE) streams.

## CI, SARIF & Security Gates

- **[sarif-baseline](https://github.com/vovanmix-oss/sarif-baseline)** (`npm`): Fingerprint, baseline, and diff OASIS SARIF 2.1.0 security reports so CI fails only on new findings.
- **[sarifkit](https://github.com/vovanmix-oss/sarifkit)** (`PyPI: sarifkit-py`): Zero-dependency Python OASIS SARIF 2.1.0 parser, merger, fingerprinter, baseline differ, and Markdown renderer.
- **[eslint-sarif-next](https://github.com/vovanmix-oss/eslint-sarif-next)** (`npm`): Modern ESLint 9+ flat-config formatter emitting OASIS SARIF 2.1.0 for GitHub Code Scanning.
- **[ci-report-kit](https://github.com/vovanmix-oss/ci-report-kit)** (`npm`): Zero-dependency parser, converter, and GitHub Step Summary renderer for JUnit XML, CTRF, SARIF, and LCOV.
- **[pytest-ctrf-report](https://github.com/vovanmix-oss/pytest-ctrf-report)** (`PyPI`): Pytest plugin and CLI emitting CTRF v0.0.4, drop-in `pytest-json-report` v1 JSON, and SARIF 2.1.0 failure diagnostics.
- **[lockguard-ci](https://github.com/vovanmix-oss/lockguard-ci)** (`npm`): Zero-dependency lockfile supply-chain diff and integrity gate for `package-lock.json`, `pnpm-lock.yaml`, and `yarn.lock`.
- **[prek-lint](https://github.com/vovanmix-oss/prek-lint)** (`PyPI`): Fast static linter and validator for `.pre-commit-config.yaml` and `prek` hook configurations.
- **[har-kit](https://github.com/vovanmix-oss/har-kit)** (`npm`): HAR 1.2 sanitizer, secret redactor, diffing utility, and replay extractor.
- **[sqlitedict-async](https://github.com/vovanmix-oss/sqlitedict-async)** (`PyPI`): Zero-dependency async-compatible persistent SQLite key-value dictionary for Python.

## Quant & Finance Primitives

- **[edgar-xbrl](https://github.com/vovanmix-oss/edgar-xbrl)** (`npm`): Zero-dependency SEC EDGAR XBRL facts normalizer, deterministic Q4/TTM derivation engine, and Form 4 / 13F / iXBRL XML parser.
- **[cashflow-math](https://github.com/vovanmix-oss/cashflow-math)** (`npm`): Zero-dependency financial math library for XIRR, XNPV, IRR, MIRR, PMT, amortization, TWRR, Sharpe, Sortino, drawdown, VaR/CVaR, and Beta/Alpha.
- **[pydantic-money](https://github.com/vovanmix-oss/pydantic-money)** (`PyPI`): Exact `Decimal` ISO-4217 `Money` value object with native Pydantic v2 validation, JSON Schema, and largest-remainder allocation.
- **[trading-sessions](https://github.com/vovanmix-oss/trading-sessions)** (`npm`): Global exchange trading calendar (`XNYS`, `XNAS`, `XCBO`, `XCME`, `XTSE`, `XLON`, `XETR`, `XPAR`, `XTKS`, `XHKG`), early closes, DST UTC windows, and T+1/T+2 settlement.
- **[robinhood-nodets](https://github.com/vovanmix-oss/robinhood-nodets)** (`npm`): Typed TypeScript client for the Robinhood API.
