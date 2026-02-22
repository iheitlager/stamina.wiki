# Stamina: Investment Due Diligence Summary

_Review date: 2026-02-22 | Analyzed with [code-analyzer](https://github.com/LAB271/code-analyzer) | Specifications reverse-engineered with Claude_

---

**Stamina is a clean, well-built, single-purpose library that does one thing — retry logic — and does it right.**

The architecture is textbook. There are zero circular dependencies. The dependency surface is minimal: two runtime libraries, two optional integrations. The code is layered correctly — stable foundations at the bottom, swappable backends at the top. The public API is tight: 21 symbols, clearly organized. Complexity is concentrated where it belongs — in the retry dispatch engine — and nowhere else.

**The only real risk is the bus.** One person wrote this. One person maintains it. One person understands it. Hynek Schlawack is the author of virtually every line across all 52 project files. Four contributors show up in git history, but the meaningful commits are all his. If he walks away, you're reading the code yourself. The good news: at ~910 lines of core logic (1,434 total production), that's a weekend, not a quarter.

**The automated risk tools flagged it as "high risk" — ignore that.** The thresholds were designed for enterprise codebases, not focused libraries. Flagging a retry library's central module as a "god module" is like flagging a knife for being too sharp. That's the point.

**Bottom line: adopt with confidence, monitor the maintainer.** The code quality justifies trust. The single-contributor profile justifies a contingency plan — either a fork strategy or ensuring your team can read 910 lines of Python if the day comes.

---

## Key Metrics

| Metric | Value |
|---|---|
| Core LOC (`_core.py`) | 910 |
| Total production LOC | 1,434 (across 10 modules) |
| Total project files | 52 |
| Python modules | 19 (10 production, 9 test) |
| Public API symbols | 21 (12 top-level, 9 instrumentation) |
| Runtime dependencies | 2 (tenacity, sniffio) |
| Optional dependencies | 2 (structlog, prometheus_client) |
| Circular dependencies | 0 |
| Bus factor | 1 (all modules) |
| Primary contributor | Hynek Schlawack |
| Max cyclomatic complexity | 13 (`retry()` decorator) |

## Specifications & Documentation

| Artifact | Count | Description |
|---|---|---|
| OpenSpec specs | 4 | Retry Core, Caller API, Configuration, Instrumentation |
| Requirements | 80 | Formal MUST/SHOULD/MAY requirements traced to source |
| Scenarios | 98 | Given-When-Then scenarios traced to test functions |
| ADRs | 7 | Architectural Decision Records reverse-engineered from code |
| ADR references | 16 | ADDRESSED_BY edges from requirements to ADRs |
| Design patterns | 6 | Documented patterns (Null Object, Protocol Extension, etc.) |
| Traceability | 100% | All requirements have IMPLEMENTED_BY, all scenarios have TESTED_BY |

## Architecture

```
src/stamina/
├── __init__.py              → Public API facade (12 re-exports)
├── _config.py               → Config + testing mode  [fan_in=3, stable]
├── _core.py                 → Retry engine            [fan_in=1, CC=13]
├── typing.py                → Type re-exports
└── instrumentation/
    ├── __init__.py           → Instrumentation facade (9 re-exports)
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
| Architecture | 0.76 | high | False positive — clean layering, zero cycles |
| Complexity | 0.39 | medium | Fair — inherent dispatch complexity in `retry()` |
| Knowledge | 0.70 | high | Legitimate — single-contributor risk |
| Operational | 0.50 | medium | Fair — solid CI/CD, single-maintainer ops |

### False Positive Analysis

The overall due diligence score of **0.629 ("high")** is inflated by false positives:

- **48 of 134 findings are "critical"**, but most are instability scores on inner functions and closures (`sync_gen_inner`, `async_gen_inner`, `before_sleep`). These are leaf-node implementation details inside `retry()` — they should have high instability (high fan-out, zero fan-in). The analyzer treats closures the same as modules, producing noise.
- **Technology "critical"** is driven by thresholds designed for enterprise codebases. A focused library with 2 runtime dependencies is not a technology risk.
- **Bus factor = 1** is accurate but structural for single-maintainer OSS. This is the norm, not a defect.

**Adjusted assessment**: The real risk level is **low to medium**, with the only legitimate concern being knowledge concentration.

---

## Recommendations

### 1. Fork readiness plan (priority: medium)

The bus factor of 1 is the only real risk. Prepare a contingency:
- Maintain a private fork or mirror of the repository
- Document your team's dependency on stamina and the specific features you use
- Periodically verify that your usage stays within the well-tested paths (decorator, retry_context, caller API)

### 2. Pin and audit dependency versions (priority: low)

stamina wraps Tenacity as an internal detail. Tenacity upgrades could change internal behavior without stamina's public API changing. Pin `stamina` and `tenacity` versions together and test upgrades explicitly.

### 3. Consider contributing upstream (priority: low)

If your team relies on stamina, consider contributing tests or documentation upstream. This both reduces bus factor risk and builds familiarity with the codebase. The reverse-engineered specs in `.openspec/` provide a ready-made specification base for new contributors.

### 4. Use testing mode in CI (priority: low)

stamina's `set_testing(True)` eliminates backoff delays and caps retry attempts. Use it in your test suite to avoid slow, flaky tests:
```python
@pytest.fixture(autouse=True)
def _fast_retries():
    with stamina.set_testing(True, attempts=1):
        yield
```

### 5. Monitor the `_core.py` module (priority: informational)

At cyclomatic complexity 13, `retry()` is the most complex function. The 4-way callable type detection (sync/async/generator/async generator) is inherent complexity, not accidental. If stamina adds more callable types in the future, this module may benefit from extraction. For now, it's well-structured and manageable.

### 6. Custom backoff hooks — use with awareness (priority: informational)

The backoff hook design (ADR-0004) uses a "piggyback state" pattern that attaches custom backoff values to Tenacity's internal `RetryCallState` via `setattr`. This is acknowledged as "naughty" in the source code. It works today but could break if Tenacity introduces a conflicting attribute name. If you rely on custom backoff hooks heavily, add an integration test that validates the behavior on Tenacity upgrades.

---

_Analysis by Claude using [code-analyzer](https://github.com/LAB271/code-analyzer) MCP server_
