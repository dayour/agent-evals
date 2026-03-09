---
layout: page
title: Evaluation Standards
nav_order: 3
---

# Evaluation Standards

This page describes how evaluations are structured, scored, and reported in this repository—and how those standards have been adapted for **Copilot Studio agents**.

---

## Core Principles

1. **Reproducibility** – every eval run is deterministic given the same model, prompts, and data. Random seeds are fixed; non-determinism is documented.
2. **Ground-truth integrity** – expected outputs and scoring rubrics are never changed without a tracked, reviewed PR.
3. **Separation of concerns** – the eval harness is model-agnostic; adapters translate agent responses into the format the harness expects.
4. **Transparency** – scores are reported with confidence intervals and metadata (model version, date, environment).

---

## Benchmark Descriptions

### PaperBench {#paperbench}

Measures an agent's ability to replicate experiments from state-of-the-art AI research papers end-to-end.

- **Task type**: Long-horizon code generation + experiment execution
- **Scoring**: Automated comparison of reproduced results against reference outputs
- **Copilot Studio notes**: The agent must be capable of multi-turn conversations and file I/O. Planned support via the `nanoeval` adapter.

> 📄 [Original paper](https://arxiv.org/abs/2504.01848) | [OpenAI blog](https://openai.com/index/paperbench)

---

### SWE-Lancer {#swelancer}

Real freelance software-engineering tasks sourced from Upwork, verified with end-to-end tests.

- **Task type**: Code generation, bug fixing, feature implementation
- **Scoring**: Pass/fail based on hidden test suites
- **Copilot Studio notes**: Requires the agent to read, write, and execute code. Planned support once a secure code-execution sandbox is available in Copilot Studio.

> 📄 [Original paper](https://arxiv.org/abs/2502.12115) | [OpenAI blog](https://openai.com/index/swe-lancer)

---

### EVMbench {#evmbench}

Smart-contract security audit tasks covering vulnerability detection, exploit writing, and patch validation.

- **Task type**: Security analysis, Solidity code review
- **Scoring**: Graded findings compared against a gold-standard audit report
- **Copilot Studio notes**: Well-suited for Copilot Studio agents augmented with custom connectors to static-analysis tools (e.g., Slither, Mythril).

> 📄 [EVMbench paper](https://cdn.openai.com/evmbench/evmbench.pdf) | [OpenAI blog](https://openai.com/index/introducing-evmbench/)

---

## Scoring Framework

| Term | Definition |
|------|-----------|
| **Task** | A single, self-contained problem instance |
| **Episode** | One complete agent attempt at a task |
| **Score** | A numeric value in \[0, 1\] returned by the grader |
| **Pass rate** | Fraction of tasks where score ≥ threshold |
| **Benchmark score** | Weighted aggregate of pass rates across task categories |

Graders live in `project/<eval>/graders/` and implement the `Grader` protocol from `project/common/nanoeval`.

---

## Adapting Standards for Copilot Studio

When running an eval against a Copilot Studio agent, the following adjustments apply:

| Standard eval assumption | Copilot Studio adaptation |
|--------------------------|--------------------------|
| Model API is stateless | Conversations are stateful; a new DirectLine conversation is created per episode |
| Unlimited context window | Copilot Studio agents may have shorter context; chunking helpers are provided |
| JSON-mode output | Agent responses are plain text; a structured-extraction post-processor is applied |
| Low latency | DirectLine round-trips add ~1–3 s; timeouts are adjusted accordingly |

See [Copilot Studio Integration](./copilot-studio-integration) for implementation details.

---

## Adding a New Eval

1. Create `project/<eval-name>/` with `pyproject.toml` and `uv.lock`.
2. Implement a `nanoeval`-compatible `Task` class.
3. Write a grader that returns a score in \[0, 1\].
4. Add CI lint/test workflows under `.github/workflows/`.
5. Document the eval in `docs/` with a new Markdown page.
6. Update the benchmark table above.
