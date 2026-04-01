# Null

**A machine-native representation for AI-generated code.**

AI generates 40%+ of all new code — in a format designed for human eyes, not machine efficiency. Every variable name, formatting choice, and style decision costs tokens, burns GPU cycles, fills context windows, and gives the model more chances to make mistakes.

Null is a compact, canonical representation that AI emits instead of Python. A deterministic renderer — not AI, just a simple translator — produces clean, readable Python instantly. The developer never sees Null. They ask for code, they get Python. The savings happen invisibly.

## Results

Stability-tested across 6 runs with identical configuration (Claude Sonnet 4, 40 tasks).

| Metric | Null | Direct Python |
|--------|------|---------------|
| **Average pass@1** | **98.3%** | **98.3%** |
| Range | 97.5% - 100% | 97.5% - 100% |
| Output token reduction | **28% fewer tokens** | -- |
| Compression vs production Python | **48%** | -- |
| Zero-shot emission validity | **92-94%** (Claude and GPT-4o) | -- |
| Deterministic rendering | **252 tests** | -- |

Null matches Direct Python on correctness while using 28% fewer output tokens. One run achieved 100% on both sides. No always-failing tasks.

### Quality progression

Every improvement came from tightening the representation, not changing the model:

| Round | Null pass@1 | Key change |
|-------|------------|------------|
| Baseline | 55% | -- |
| + Grammar refinement | 67.5% | Syntax optimization |
| + Targeted builtins | 80% | Concise vocabulary |
| + Renderer fixes | 92.5% | Toolchain maturation |
| + Builtin expansion | **98.3% avg** | transpose, chars, nested scoping |

The model was identical across all rounds. Quality improved by giving the AI less room to be wrong.

## How It Works

See **[HOW_IT_WORKS.md](HOW_IT_WORKS.md)** for a plain-language explanation with before/after examples.

**The short version:**

```
┌──────────┐       ┌──────────┐       ┌──────────┐
│  Prompt  │──AI──▶│   Null   │─────▶│  Python  │
│ (human)  │       │ (compact)│render │ (human)  │
└──────────┘       └──────────┘       └──────────┘
  You type           AI emits          You review
  English            ~50% fewer        readable code
                     tokens            (instantly)
```

1. You describe what you want in plain English.
2. The AI generates a Null program — compact, precise, no wasted tokens.
3. A deterministic renderer converts it to clean Python in milliseconds.

## Examples

The `examples/` directory contains sample Null programs showing the key constructs:

- Functions, conditionals, pattern matching
- Pipelines, error handling, data structures
- Each file includes the Null source and the Python it produces

## Why This Matters

Token waste is a single bottleneck at every level of AI infrastructure:

- **Cost**: ~48% of output tokens are formatting overhead
- **Power**: every token requires a GPU forward pass — half the compute demand is ceremony
- **Quality**: every token is a decision point where the model can choose wrong — fewer decisions = fewer mistakes
- **Context**: 80% of a Python codebase's tokens are formatting, not logic — halving that doubles what the AI can reason about

These aren't four problems. They're one problem at four levels. Null attacks all of them at the same layer.

## Status

Working prototype with validated thesis. Parser, renderer, CLI, VS Code extension, and benchmark suite are built and tested. Currently in early technical testing with design partners.

## Contact

Interested in Null for your AI coding tool, platform, or infrastructure? Reach out to discuss integration, pilot programs, or partnership.

## License

Benchmark results and documentation in this repository are provided for evaluation purposes. The Null representation, renderer, and toolchain are proprietary.
