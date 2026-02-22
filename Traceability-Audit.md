# Traceability Audit (ADR-0019)

_Assurance-level compliance audit of OpenSpec specifications | 2026-02-22_

---

## Summary

All 4 OpenSpec specifications were audited against the [ADR-0019 traceability metamodel](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md) and restructured for **assurance-level compliance**. This means every requirement-to-evidence chain is complete and verifiable.

## What Changed (v1.0 to v1.1)

| Metric | Before | After | Change |
|---|---|---|---|
| Requirements | 79 | 80 | +1 (CF-19) |
| Scenarios | 88 | 98 | +10 |
| ADDRESSED_BY (ADR refs) | 0 | 16 | +16 |
| IMPLEMENTED_BY coverage | 100% | 100% | maintained |
| TESTED_BY coverage | 100% | 100% | maintained |
| Cross-spec links | 0 | 9 | +9 |
| Line number fixes | — | 3 | RC-5, RC-14, IN-3 |

## Traceability Model

The ADR-0019 metamodel defines three entity domains and the edges between them:

```
  Intent                    Bridge                  Evidence
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│ Requirement  │─────>│   Scenario   │─────>│ TestFunction │
│              │CONTAINS              TESTED_BY              │
└──────┬───────┘      └──────────────┘      └──────────────┘
       │
       │ IMPLEMENTED_BY          ADDRESSED_BY
       ├─────────────────> Code (with line numbers)
       └─────────────────> ADR  (design rationale)
```

### Proof States

| State | Condition |
|---|---|
| UNPROVEN | No implementation, no tested scenarios |
| PARTIALLY PROVEN | Implementation exists but some scenarios lack tests |
| UNTETHERED | All scenarios tested but no implementation declared |
| **FULLY PROVEN** | Implementation exists AND every scenario has TESTED_BY |

**All 80 requirements are FULLY PROVEN.**

## Findings Fixed

### 1. Structural: Scenarios nested under requirements

**Before**: Scenarios were in flat `## Scenarios` sections, separated from their parent requirements.
**After**: Every scenario is an `#### Scenario` heading directly under its `### Requirement` parent, creating proper CONTAINS edges.

### 2. ADR references added (16 total)

| Spec | Requirement | ADR | Decision |
|---|---|---|---|
| 001 | RC-1 (retry decorator) | ADR-0007 | Keyword-only arguments |
| 001 | RC-7, RC-8, RC-9, RC-10 (backoff hooks) | ADR-0004 | Backoff hook return type |
| 001 | RC-27 (keyword-only) | ADR-0007 | Keyword-only arguments |
| 001 | RC-28 (Tenacity wrapping) | ADR-0001 | Wrap Tenacity |
| 003 | CF-7, CF-10, CF-11 (testing mode) | ADR-0006 | Testing mode cap semantics |
| 003 | CF-15, CF-16, CF-17 (thread safety) | ADR-0002 | Global singleton with Lock |
| 004 | IN-6, IN-12 (lazy init) | ADR-0005 | RetryHookFactory |
| 004 | IN-8 (auto-detection) | ADR-0003 | Auto-detection chain |

### 3. New scenarios (10 added)

| ID | Spec | Description | Test Reference |
|---|---|---|---|
| RC-S37 | 001 | Backoff formula verification | `test_backoff_formula` |
| RC-S38 | 001 | All retries exhausted reraises | `test_retry_type_error` |
| RC-S39 | 001 | Sync generator happy path | `test_ok` |
| RC-S40 | 001 | Sync generator non-matching exception | `test_no_retry_on_not_matching_exception` |
| RC-S41 | 001 | Async generator happy path | `test_ok` |
| RC-S42 | 001 | Async generator non-matching exception | `test_no_retry_on_not_matching_exception` |
| RC-S43 | 001 | Type re-exports identical | `test_packaging.py` |
| CA-S9 | 002 | All caller classes importable | `typing/api.py` |
| CF-S23 | 003 | Thread-safe active state mutation | `test_config_init_concurrently` |
| IN-S23 | 004 | Prometheus counter singleton | `test_get_prometheus_counter` |

### 4. New requirement

**CF-19: conftest auto-reset fixture** — The `_reset_config` autouse fixture MUST reset stamina to active state and default hooks before each test, ensuring test isolation.

### 5. Line number fixes

| Requirement | Before | After | Reason |
|---|---|---|---|
| RC-5 | line 528 | line 534 | `_STOP_NO_RETRY` sentinel moved |
| RC-14 | lines 892-898 | lines 892-900 | `_ensure_stamina_attrs` range was short |
| IN-3 | line 36 | line 63 | `retry_num` field declaration location |

### 6. Cross-spec Related Specifications

All 4 specs now declare their dependencies on other specs:

- **001 Retry Core** references 003 (Configuration) and 004 (Instrumentation)
- **002 Caller API** references 001 (Retry Core)
- **003 Configuration** references 001 (Retry Core)
- **004 Instrumentation** references 001 (Retry Core) and 003 (Configuration)

## Coverage Summary

### Per-spec breakdown

| Spec | Requirements | Scenarios | ADR Refs | Implementation Refs | Test Refs |
|---|---|---|---|---|---|
| 001-retry-core | 31 | 43 | 7 | 31 | 43 |
| 002-caller-api | 12 | 9 | 0 | 12 | 9 |
| 003-configuration | 19 | 23 | 6 | 19 | 23 |
| 004-instrumentation | 18 | 23 | 3 | 18 | 23 |
| **Total** | **80** | **98** | **16** | **80** | **98** |

### Edge coverage

| Edge Type | Count | Coverage |
|---|---|---|
| CONTAINS (req -> scenario) | 98 | 100% of scenarios nested |
| IMPLEMENTED_BY (req -> code) | 80 | 100% of requirements |
| TESTED_BY (scenario -> test) | 98 | 100% of scenarios |
| ADDRESSED_BY (req -> ADR) | 16 | All design-decision requirements |

---

_Audit performed by Claude using the ADR-0019 traceability metamodel_
