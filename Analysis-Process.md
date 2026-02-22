# Analysis Process

_How this due diligence review was produced_

---

## Overview

This review was produced using a structured, repeatable process combining automated code analysis with LLM-driven specification reverse-engineering. The goal is to assess a codebase as if evaluating it for adoption, acquisition, or long-term dependency — not just code quality, but maintainability, knowledge risk, and architectural soundness.

## Tools

| Tool | Role |
|---|---|
| [code-analyzer](https://github.com/LAB271/code-analyzer) | MCP server for static analysis: parsing, graph metrics, temporal analysis, risk scoring, due diligence |
| Claude (Opus) | LLM for reading source/tests/docs, reverse-engineering specs, writing ADRs, interpreting metrics |
| Git history | Temporal data source: commit frequency, contributor counts, churn rates, bus factor |

## Process Steps

### Step 1: Parse and explore the codebase

Parse the project directory into a code graph using `parse_directory`. This produces entities (modules, functions, classes) and relationships (imports, calls, inheritance). Run `get_summary` for a quick overview.

**Output**: Entity counts, language breakdown, top-complexity functions, dependency structure.

### Step 2: Read all source, tests, and documentation

Before any specification work, read every production module, every test file, all documentation, and configuration files. This builds a comprehensive understanding that no automated tool can replace.

**Key files for stamina**: 10 production modules (1,434 LOC), 9 test files (including typing stubs), 8 documentation files, conftest fixtures.

### Step 3: Reverse-engineer formal specifications

Write OpenSpec specifications covering all behavioral domains:

1. **Identify domains** — group related functionality into cohesive specs
2. **Extract requirements** — read source code for MUST/SHOULD/MAY behaviors, using RFC 2119 keywords
3. **Write scenarios** — create Given-When-Then scenarios traced to specific test functions
4. **Add traceability** — link every requirement to implementation files (with line numbers) and every scenario to test functions

**Output for stamina**: 4 specs, 80 requirements, 98 scenarios, all traced (v1.1 after traceability audit).

### Step 4: Document architectural decisions (ADRs)

Identify non-obvious design decisions by looking for:
- **Wrapping patterns** — why wrap library X instead of building from scratch?
- **Global state choices** — singleton vs injection vs thread-local?
- **API design choices** — keyword-only? overloaded parameters? dual-use return values?
- **Performance choices** — lazy initialization? deferred imports?
- **Extension patterns** — protocols vs base classes? factories vs direct construction?

Each ADR documents Context, Decision, Consequences (benefits + trade-offs), and Evidence (source file references).

**Output for stamina**: 7 ADRs covering Tenacity wrapping, global config, auto-detection, backoff hooks, lazy initialization, testing mode, keyword-only arguments.

### Step 5: Catalog design patterns

Identify well-implemented standard patterns and document them with code excerpts, explaining why each works well in context.

**Output for stamina**: 6 patterns documented (Null Object, Protocol Extension, Lazy Factory, Piggyback State, Context Manager as Return Value, Decorator with Type Detection).

### Step 6: Run automated analysis pipeline

Execute the full analysis pipeline:

1. **`run_temporal_analysis`** — Git history: commit counts, contributor counts, churn rates, bus factor per module
2. **`run_risk_assessment`** — Combines cyclomatic complexity with temporal metrics for per-entity risk scores
3. **`run_due_diligence`** — 5-dimension scoring (technology, architecture, complexity, knowledge, operational) with findings and COCOMO effort estimates

Pass the specs and ADR directories to `run_due_diligence` for drift validation.

### Step 7: Critically evaluate results

**This is the most important step.** Automated metrics produce false positives, especially for:

- **Focused libraries** — a single-module library will always score high on "knowledge concentration"
- **Single-maintainer OSS** — bus factor = 1 is structural, not a defect
- **Closures and inner functions** — instability metrics are meaningless for non-module entities
- **Minimal dependency surfaces** — fewer deps is a strength, not a technology risk

Review every "critical" and "high" finding. Classify each as:
- **Legitimate** — actionable concern (e.g., bus factor = 1)
- **False positive** — metric artifact (e.g., closure instability)
- **Context-dependent** — true for enterprise, irrelevant for library (e.g., technology score)

### Step 8: Traceability audit (ADR-0019)

Validate all specs against the ADR-0019 traceability metamodel for assurance-level compliance:

1. **Structural check** — Every scenario must be nested under its parent requirement (CONTAINS edge), not in a flat section
2. **IMPLEMENTED_BY coverage** — Every requirement must reference implementation files with line numbers
3. **TESTED_BY coverage** — Every scenario must reference specific test functions
4. **ADDRESSED_BY edges** — Requirements involving design decisions must link to their ADRs
5. **Cross-spec traceability** — Specs must declare Related Specifications for inter-domain dependencies
6. **Gap coverage** — Requirements without scenarios must have new scenarios written

**Output for stamina**: 10 new scenarios added, 1 new requirement (CF-19), 16 ADR references added, 3 line number inaccuracies fixed. Final: 80 requirements, 98 scenarios, 100% coverage on all edge types.

### Step 9: Write recommendations

Even for a well-built codebase, provide actionable recommendations:
- **Risk mitigation** — fork readiness, dependency pinning
- **Testing practices** — using the library's own testing mode
- **Monitoring** — what to watch on upgrades
- **Contributing** — how to reduce identified risks through upstream participation

## Reproducibility

This entire process can be re-run:

```bash
# 1. Parse
code-analyzer parse_directory --path /path/to/stamina

# 2. Analyze
code-analyzer run_temporal_analysis
code-analyzer run_risk_assessment
code-analyzer run_due_diligence \
  --spec_dir .openspec/specs \
  --adr_dir .openspec/adr \
  --report_dir report/

# 3. Review specs and reports
ls .openspec/specs/*/spec.md    # 4 specs
ls .openspec/adr/*.md           # 7 ADRs
ls report/                      # DD reports
```

The specifications in `.openspec/` are committed to the repository, making them available for future re-analysis and for onboarding new contributors.

---

_Process documented by Claude using [code-analyzer](https://github.com/LAB271/code-analyzer) MCP server_
