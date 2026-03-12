---
layout: page
title: Getting Started
nav_order: 2
---

# Getting Started

This guide walks you through setting up the repository and running your first evaluation.

---

## Prerequisites

| Requirement | Minimum version | Notes |
|-------------|-----------------|-------|
| Python | 3.11 | Required by all evals |
| [uv](https://github.com/astral-sh/uv) | latest | Dependency & virtual-env manager |
| Docker | 24.x | Required by PaperBench |
| Git LFS | 3.x | Required for large data files |

Install `uv` with:

```bash
curl -Lsf https://astral.sh/uv/install.sh | sh
```

Install Git LFS with:

```bash
git lfs install
```

---

## Clone & Bootstrap

```bash
git clone https://github.com/dayour/agent-evals.git
cd agent-evals
git lfs pull   # fetch large data files (if needed)
```

---

## Running an Eval

Each eval is an isolated Python project under `project/`. Pick the one you want:

### PaperBench

```bash
cd project/paperbench
uv sync
uv run pytest -n auto -vrs        # run unit tests
# See project/paperbench/README.md for full eval instructions
```

### SWE-Lancer

```bash
cd project/swelancer
uv sync
# See project/swelancer/README.md for full eval instructions
```

### EVMbench

```bash
cd project/evmbench
uv sync
# See project/evmbench/README.md for full eval instructions
```

---

## Evaluating a Copilot Studio Agent

To target a **Copilot Studio** agent instead of an OpenAI model, set these environment variables before running any eval:

```bash
export COPILOT_STUDIO_AGENT_URL="https://directline.botframework.com/v3/directline/..."
export COPILOT_STUDIO_API_KEY="<your-direct-line-secret>"
```

Then follow the [Copilot Studio Integration](./copilot-studio-integration) guide to configure the adapter.

---

## Development Workflow

```bash
# Lint (from repo root or project directory)
uv run ruff check --fix

# Type-check (from a project directory)
uv run mypy <package-name>

# Run tests
uv run pytest -n auto -vrs
```

Pre-commit hooks are configured in `.pre-commit-config.yaml`. Install them with:

```bash
pip install pre-commit
pre-commit install
```

---

## Next Steps

- [Evaluation Standards](./evaluation-standards) – understand how benchmarks are scored
- [Copilot Studio Integration](./copilot-studio-integration) – connect your agent
