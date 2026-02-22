# Stamina: Investment Due Diligence Summary

_Review date: 2026-02-22 | Analyzed with [code-analyzer](https://github.com/LAB271/code-analyzer)_

---

**Stamina is a clean, well-built, single-purpose library that does one thing — retry logic — and does it right.**

The architecture is textbook. There are zero circular dependencies. The dependency surface is minimal: two runtime libraries, three optional integrations. The code is layered correctly — stable foundations at the bottom, swappable backends at the top. The public API is tight: 23 symbols, clearly organized. Complexity is concentrated where it belongs — in the retry dispatch engine — and nowhere else.

**The only real risk is the bus.** One person wrote this. One person maintains it. One person understands it. Hynek Schlawack is the author of virtually every line across all 49 files. Four contributors show up in git history, but the meaningful commits are all his. If he walks away, you're reading the code yourself. The good news: at ~400 lines of core logic, that's a weekend, not a quarter.

**The automated risk tools flagged it as "high risk" — ignore that.** The thresholds were designed for enterprise codebases, not focused libraries. Flagging a retry library's central module as a "god module" is like flagging a knife for being too sharp. That's the point.

**Bottom line: adopt with confidence, monitor the maintainer.** The code quality justifies trust. The single-contributor profile justifies a contingency plan — either a fork strategy or ensuring your team can read 400 lines of Python if the day comes.

---

## Key Metrics

| Metric | Value |
|---|---|
| Core LOC | ~400 |
| Total files | 49 |
| Python modules | 21 (10 production, 11 test) |
| Public API symbols | 23 |
| Runtime dependencies | 2 (tenacity, sniffio) |
| Optional dependencies | 3 (structlog, prometheus_client, logging) |
| Circular dependencies | 0 |
| Bus factor | 1 (all modules) |
| Primary contributor | Hynek Schlawack |
| Max cyclomatic complexity | 13 (`retry()` decorator) |

## Architecture

```
src/stamina/
├── __init__.py              → Public API facade (12 re-exports)
├── _config.py               → Config + testing mode  [fan_in=3, stable]
├── _core.py                 → Retry engine            [fan_in=1, CC=13]
├── typing.py                → Type re-exports
└── instrumentation/
    ├── __init__.py           → Instrumentation facade (11 re-exports)
    ├── _data.py              → RetryDetails, RetryHook protocol [fan_in=6, most stable]
    ├── _hooks.py             → Hook registry           [fan_in=2]
    ├── _logging.py           → Stdlib logging hook      [leaf]
    ├── _prometheus.py        → Prometheus counter hook   [leaf]
    └── _structlog.py         → Structlog hook            [leaf]
```

## Risk Dimensions

| Dimension | Score | Level | Assessment |
|---|---|---|---|
| Technology | 0.80 | critical | False positive — minimal deps is a strength |
| Architecture | 0.75 | high | False positive — clean layering, zero cycles |
| Complexity | 0.39 | medium | Fair — inherent dispatch complexity in `retry()` |
| Knowledge | 0.69 | high | Legitimate — single-contributor risk |
| Operational | 0.50 | medium | Fair — solid CI/CD, single-maintainer ops |

---

_Analysis by Claude using [code-analyzer](https://github.com/LAB271/code-analyzer) MCP server_
