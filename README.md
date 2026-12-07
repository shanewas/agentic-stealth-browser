# Agentic Stealth Browser

**Playwright gets detected. This is much harder to detect.**

[![CI](https://github.com/shanewas/agentic-stealth-browser/actions/workflows/ci.yml/badge.svg)](https://github.com/shanewas/agentic-stealth-browser/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![PyPI](https://img.shields.io/pypi/v/agentic-stealth-browser.svg)](https://pypi.org/project/agentic-stealth-browser/)
[![GitHub Stars](https://img.shields.io/github/stars/shanewas/agentic-stealth-browser?style=flat&logo=github)](https://github.com/shanewas/agentic-stealth-browser)

<p align="center">
  <img src="assets/hn-demo.gif" alt="Agentic Stealth Browser Demo" width="90%">
</p>

## Legal & Acceptable Use

This is an anti-bot-evasion tool. Read the [Acceptable Use Policy](ACCEPTABLE_USE.md) before use. The software is for lawful, **authorized** automation and testing only, and you are responsible for compliance with applicable laws, the target site's Terms of Service, and **robots.txt** directives.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND; the authors accept no liability for misuse. See [LICENSE](LICENSE).

## What is this

Agentic Stealth Browser is a browser automation library for Python, built on
Playwright. It patches the signals that expose automation, including TLS
behavior, navigator properties, WebGL and Canvas output, and input timing,
and it detects blocks and recovers from them where recovery is possible.
Detection results depend on the target site and the IP the traffic leaves
from, and the latest measured results are stated in the v3.1.0 section below.

Use it when you are building an autonomous agent, a scraper, or an operator
tool that has to work on protected sites in headless mode. Do not use it when
the pages you need are public and unprotected, because `httpx` with
`selectolax`, or Playwright on its own, is enough there. Do not use it when
you need a real uTLS stack at the wire level, because that is what
`curl_cffi` is for. Do not use it when you need CAPTCHA solving, because
this project stops at detection and intervention, as the Limitations section
explains.

```bash
pip install agentic-stealth-browser
playwright install --with-deps chromium
```

```python
from core import AgentBrowser

async with AgentBrowser(session_name="demo") as browser:
    await browser.launch(headless=True)
    await browser.safe_goto("https://bot.sannysoft.com")
    # fingerprint patches are applied before first paint
```

---

## Why vanilla Playwright fails

Sites don't just check your User-Agent anymore. They check *everything*:

| Attack Surface | Vanilla Playwright | This library |
|---|---|---|
| **TLS handshake** (client hello / JA3/JA4-ish) | Standard Python TLS — instantly identifiable | Region-spoofed TLS profile (process-level, not custom uTLS) |
| **Navigator APIs** (`navigator.webdriver`, `plugins`, `languages`) | Leaks automation flags everywhere | Every property patched before first paint |
| **WebGL / Canvas fingerprint** | Headless GPU renders differently | Consistent buffers across sessions |
| **Human behavior** | Robotic clicks, instant typing | Bézier mouse curves, variable speed, fatigue simulation |
| **Auto-recovery** | None — blocks = failure | CAPTCHA detection → proxy rotation → retry chain |
| **Account warming** | Nothing | 14-day graduated ramp-up per account |

In the latest measured run, on a datacenter IP in November 2026, the live
harness passed five of six checks and the detection canary scored 17 out of
100, with Sannysoft, Pixelscan, NowSecure and CreepJS detecting the browser.
The full measurement is in the v3.1.0 section below, and the canary method is
described in [docs/canary.md](docs/canary.md).

---

## Limitations & honest claims

This library is opinionated and has real limits. Operators should know them up front:

- The TLS fingerprinting is process-level, built from a region-matched
  client hello and init-script negotiation, and it is not `curl_cffi`-grade
  wire-level impersonation. Attach mode over CDP degrades this further,
  because the host browser keeps whatever TLS fingerprint it already has.
- Headless detection is a moving target, because detection vendors change
  their heuristics weekly. The project runs a detection canary every four
  hours and patches regressions, but a clean result is a snapshot of one
  run, not a guarantee.
- The recovery chain detects CAPTCHAs and surfaces them to the operator
  dashboard for manual intervention, and it does not call solving
  services. If you need solver integration, you can build a `BasePlugin`
  that calls your provider and drops the cookie back into the session.
- The default CI run covers contract and mocked integration tests, and the
  tests against live protected sites are opt-in. Live-site E2E
  (`RUN_E2E_ANTI_BLOCK=1`) is flaky by nature, so pull requests skip it.
- The examples ship no login credentials, and the examples that touch
  authenticated endpoints stop at the search and listing stage.

### Cost controls

Set `AGENTIC_MAX_REQUESTS_PER_SESSION=<n>` to cap navigations per session (`safe_goto` returns `False` once exceeded).

---

## Quick Start

### CLI (easiest)

```bash
# Health check + stealth fingerprint test
stealth-browser health --preset linkedin_2026 --region us

# Start the operator dashboard
agentic-stealth-browser dashboard
```

### Python SDK

```python
from core import AgentBrowser

async with AgentBrowser(
    session_name="my-session",
    region="japan",
    headless=True
) as browser:
    await browser.launch()
    await browser.safe_goto("https://example.com")
    # The launch applies the TLS profile, removes the webdriver flag, and enables human-like input.
```

### MCP (for AI agent clients)

```json
{
  "mcpServers": {
    "stealth-browser": {
      "command": "python",
      "args": ["-m", "production.mcp_server"]
    }
  }
}
```

Then: `stealth_launch` → `stealth_navigate` → `stealth_scrape` → `stealth_close`.

### Attach to an existing browser (WSL → Windows, container → host)

Instead of launching a new Chromium, you can attach to a Chrome you already
have running with `--remote-debugging-port=9222`:

```python
# Attach mode: use a fresh instance (async-with auto-launches a new browser first).
browser = AgentBrowser(session_name="attached")
await browser.attach_over_cdp(
    "http://127.0.0.1:9222",   # or the Windows host IP from WSL
    new_context=True,           # don't disturb the user's tabs
)
await browser.safe_goto("https://bot.sannysoft.com")
# safe actions + MCP scrape now operational on attached; close() leaves external browser running.
await browser.close()
```

See [docs/ATTACH_OVER_CDP.md](docs/ATTACH_OVER_CDP.md) for the WSL→Windows
walkthrough, the MCP `stealth_attach_over_cdp` tool, and the stealth
degradation matrix (init-script stealth still applies; TLS/JA3 does not).

---

## Install from source

```bash
git clone https://github.com/shanewas/agentic-stealth-browser.git
cd agentic-stealth-browser
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
playwright install chromium
pytest tests/ -q
```

The dev extras pull in `pytest`, `pytest-asyncio`, `ruff`, and the test fixture
deps. The full suite takes ~2 minutes on a warm cache; the default run skips
live E2E (`RUN_E2E_ANTI_BLOCK=1` to enable).

---

## Key Features

| Feature | What It Does |
|---|---|
| **Workflow Orchestrator** | Queue, schedule, domain concurrency, retries, persistence |
| **Python SDK** | `StealthClient` — async API without MCP |
| **Security Governance** | Input validation, session isolation, policy engine, fail-closed MCP approval gate, per-user dashboard RBAC |
| **Auditability** | Redacted, HMAC tamper-evident audit log with rotation/retention |
| **Observability** | Prometheus `/metrics`, `/api/usage` rollup, success/block/rotation counters |
| **Adaptive Stealth** | Per-domain behavior profiles with FeedbackStore telemetry |
| **Plugin System** | Lifecycle hooks via `BasePlugin` |
| **Operator Dashboard** | Live DevTools, CAPTCHA intervention, workflow recording |
| **Feature Flags** | Runtime capability discovery per browser backend |
| **Performance Profiling** | Timing decorators + `perf_benchmark.py` |

---

## New in v3.1.0 — Correctness and Stealth Coherence

- `navigator.webdriver` now reads `undefined`, and the persona user agent
  and client hints align to the bundled Chromium 149, so the UA string no
  longer contradicts `userAgentData`.
- Launch, close and rotation teardown are now exact, session and path
  boundaries hold, the policy engine and the workflow player close their
  bypasses, the recorder no longer leaks typed passwords, and proxy
  rotation stays on one provider.
- Anti-block recovery is wired into every scraper path, the audit log
  integrity gaps are closed, and the maintenance, demo and canary code no
  longer reports success for work that did not happen.
- The lockfile was regenerated for issue #471, and `pip-audit` now
  reports no known vulnerabilities.

Measured stealth status (Contabo VPS, 2026-11-18): live harness 5
passed, 1 failed (trusted input, a known open item), 3 skipped; canary
17/100 from a datacenter IP. See [CHANGELOG.md](CHANGELOG.md) for the
full list.

---

## New in v3.0.0 — Enterprise Hardening

> **⚠️ Breaking:** the MCP approval gate is now **fail-closed by default**.
> Sensitive actions (`execute_js`, `stealth_launch`, navigate to unknown
> domains, `run_workflow`, `stealth_replay`) return `MCP_APPROVAL_REQUIRED`
> until approved. Set `STEALTH_APPROVAL_MODE=permissive` to restore the previous
> auto-approve behavior.

See [CHANGELOG.md](CHANGELOG.md) for the full list.

---

## Full Documentation

- **[Operator Dashboard](production/hermes_dashboard.py)** — live browser view, CAPTCHA intervention, and workflow recording
- **[Workflow Orchestrator](production/workflow_orchestrator.py)** — queue, schedule, chain workflows with domain-aware concurrency
- **[Security](production/)** — input validation, session isolation, policy engine, approval gates
- **[SDK](production/sdk/)** — `StealthClient` async API without MCP
- **[Plugins](plugins/)** — lifecycle hooks for custom behavior
- **[VPS Deployment](scripts/setup_rbb.sh)** — systemd, Caddy reverse proxy, Cloudflare Tunnel patterns
- **[Migration v1 → v2](scripts/migrate_v1_to_v2.py)** — deprecation shims, migration guide, script
- **[Documentation index](docs/README.md)** — full docs/ tree: attach-over-CDP, canary, plans, analysis
- **[Examples](examples/recipes/)** — runnable recipes for Cloudflare, LinkedIn, Amazon

Additional references: [CHANGELOG.md](CHANGELOG.md) · [Workflow Library](workflows/library/) · [Migration Guide](scripts/migrate_v1_to_v2.py)

---

## Project Structure

```
├── core/           AgentBrowser, connection pool, session checkpoints
├── stealth/        TLS, scripts, Firefox adapter, caching
├── behavior/       Human simulation, personas, adaptive tuning
├── recovery/       Anti-block orchestrator
├── workflows/      Recorder, player, schema, library
├── production/     MCP server, SDK, orchestrator, security, profiler
├── plugins/        Plugin system with template
├── scripts/        Migration, evaluation, benchmarking
├── docs/           Attach-over-CDP, canary, plans, analysis
├── examples/       Runnable recipes (Cloudflare, LinkedIn, Amazon)
└── tests/          Contract + integration tests (live E2E opt-in)
```

## Governance & Support

- [Governance](GOVERNANCE.md)
- [Roadmap](ROADMAP.md)
- [Support](SUPPORT.md)

## License

MIT. See [LICENSE](LICENSE) and [CHANGELOG.md](CHANGELOG.md).
