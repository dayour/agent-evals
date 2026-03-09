---
layout: home
title: Agent Evals – Copilot Studio Edition
nav_order: 1
---

# Agent Evals – Copilot Studio Edition

Welcome to the documentation for **Agent Evals – Copilot Studio Edition**, a fork of [OpenAI's frontier-evals](https://github.com/openai/evals) benchmarks adapted to evaluate AI agents built with **Microsoft Copilot Studio**.

---

## What Is This?

This repository provides rigorous, reproducible evaluation frameworks for measuring the quality, reliability, and capability of AI agents. While the upstream project targets OpenAI frontier models, this fork extends the evaluation harness to:

- **Support Copilot Studio agents** as first-class evaluation targets via the DirectLine API.
- **Adapt established benchmarks** (PaperBench, SWE-Lancer, EVMbench) for the Copilot Studio execution environment.
- **Define evaluation standards** for enterprise AI agents built on the Power Platform.

---

## Available Benchmarks

| Benchmark | Description | Copilot Studio Support |
|-----------|-------------|------------------------|
| [PaperBench](./evaluation-standards#paperbench) | End-to-end replication of state-of-the-art AI research papers | Planned |
| [SWE-Lancer](./evaluation-standards#swelancer) | Real freelance software-engineering tasks with end-to-end tests | Planned |
| [EVMbench](./evaluation-standards#evmbench) | Smart-contract security audit tasks | Planned |

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/dayour/agent-evals.git
cd agent-evals

# Install uv (once)
curl -Lsf https://astral.sh/uv/install.sh | sh

# Set up a specific eval, e.g. PaperBench
cd project/paperbench
uv sync
```

See [Getting Started](./getting-started) for full instructions and [Copilot Studio Integration](./copilot-studio-integration) to configure your agent as an evaluation target.

---

## Contributing

We welcome contributions! Please read the [contribution guidelines](https://github.com/dayour/agent-evals/blob/main/README.md#contributing) in the repository README and open an issue or pull request.

---

## License

This project is licensed under the [MIT License](https://github.com/dayour/agent-evals/blob/main/LICENSE.md). It is a fork of OpenAI's `evals` repository; OpenAI's original work remains subject to their licensing terms.
