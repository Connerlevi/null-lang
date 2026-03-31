# Null — Benchmark Results

**Date:** March 2026
**Status:** Phase 2 complete

---

## Token Compression

**Methodology:** 75 hand-written task pairs across 16 categories. Each task implemented in both Null and Python (production-quality: descriptive names, type hints, docstrings). Tokens counted using three tokenizers: cl100k (GPT-4), o200k (GPT-4o-mini), p50k (Codex).

| Baseline | Reduction |
|----------|-----------|
| Production Python (descriptive names, type hints, docstrings) | **48%** |
| Minimal Python (terse, no extras) | ~0% (at parity) |

**Note:** The production baseline is the relevant comparison for business purposes — real-world AI-generated code includes names, types, and documentation. Against artificially stripped-down Python, Null is at size parity but still produces better code quality.

### By category (vs production Python)

| Category | Tasks | Reduction |
|----------|-------|-----------|
| Data structures | 1 | 72.0% |
| Arithmetic | 4 | 67.6% |
| Builtin-heavy | 10 | 65.1% |
| Iteration | 4 | 62.1% |
| Data transform | 5 | 56.2% |
| Error handling | 2 | 55.4% |
| CRUD | 11 | 52.7% |
| Composition | 2 | 52.5% |
| Let-binding | 1 | 53.4% |
| Workflow | 5 | 44.8% |
| Branching | 5 | 44.6% |
| String | 10 | 42.0% |
| Conditionals | 3 | 41.3% |
| Constraints | 6 | 38.0% |
| Pattern-matching | 1 | 34.9% |
| Validation | 5 | 32.8% |

---

## Zero-Shot Emission

**Methodology:** 50 tasks across 10 categories. Each model given the Null grammar specification as a system prompt, asked to emit Null for a natural-language task description. No fine-tuning, no few-shot examples.

| Model | Parse rate | Valid Python |
|-------|-----------|-------------|
| Claude Sonnet 4 | 92% | 92% |
| GPT-4o | 94% | 90% |

---

## pass@1 Correctness

**Methodology:** 40 tasks across 8 categories. Two conditions: (A) AI emits Null, rendered to Python, tested; (B) AI emits Python directly, tested. Same model (Claude Sonnet 4), same tasks, same test cases.

### Latest results (Run 6, March 31 2026)

| Metric | Null Pipeline | Direct Python | Delta |
|--------|--------------|---------------|-------|
| **pass@1 correctness** | **39/40 (97.5%)** | **39/40 (97.5%)** | 0 |
| Syntax valid | 40/40 (100%) | 40/40 (100%) | 0 |
| Total output tokens | 862 | 1,071 | **19.5% reduction** |

### Quality progression over 6 rounds

| Round | Null pass@1 | Direct Python | Key changes |
|-------|------------|---------------|-------------|
| Run 1 | 55% (22/40) | ~100% | Baseline |
| Run 2 | 67.5% (27/40) | ~100% | Grammar refinement |
| Run 3 | 70% (28/40) | ~100% | Pipe methods, sort handling |
| Run 4 | 80% (32/40) | ~100% | v0.3 builtins |
| Run 5 | 92.5% (37/40) | 100% | Renderer + parser fixes, system prompt v2 |
| **Run 6** | **97.5% (39/40)** | **97.5% (39/40)** | Fold rendering, trap-as-get, prompt examples |

Every improvement came from tightening the representation and toolchain — not from changing the model. The model was the same across all six rounds.

In Run 6, Direct Python failed one task (truncate) that Null got correct — the constrained format guided the model to the right algorithm.

### By category (Run 6)

| Category | Tasks | Null pass@1 | Python pass@1 |
|----------|-------|-------------|---------------|
| arithmetic | 8 | 8/8 | 8/8 |
| conditionals | 5 | 5/5 | 5/5 |
| collections | 8 | 8/8 | 8/8 |
| string | 5 | 5/5 | 4/5 |
| error-handling | 3 | 3/3 | 3/3 |
| data-transform | 5 | 4/5 | 5/5 |
| composition | 3 | 3/3 | 3/3 |
| let-binding | 3 | 3/3 | 3/3 |

---

## Structured Output

**Methodology:** 50 tasks emitted via Claude tool_use with a JSON AST schema. The model emits a structured JSON representation of the Null program instead of free-text S-expressions.

| Metric | Result |
|--------|--------|
| Structural validity | **100%** |
| Valid Python after rendering | **96%** |
| Token overhead vs free-text | ~17x (JSON is verbose) |

Structured output eliminates all parse failures but is too expensive for production. The production path is grammar-constrained S-expression decoding.

---

## Deterministic Rendering

**252 tests** across 5 test suites verify that the renderer produces correct, deterministic Python:

- Lexer: 50 tests
- Parser: 85 tests
- Golden fixtures: 30 tests
- Renderer: 54 tests (including regression tests for 8 edge cases)
- End-to-end: 33 tests (renders Null to Python, executes via python3, verifies output)

Same Null input always produces byte-identical Python output.
