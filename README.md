# Agent Evals – Copilot Studio Edition

> **This is a fork of [OpenAI's frontier-evals](https://github.com/openai/evals) benchmarks, adapted to evaluate AI agents built with [Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/).**

[![Deploy GitHub Pages](https://github.com/dayour/agent-evals/actions/workflows/pages.yml/badge.svg)](https://github.com/dayour/agent-evals/actions/workflows/pages.yml)

📖 **[Full documentation on GitHub Pages](https://dayour.github.io/agent-evals)**

---

## What Is This?

This repository provides rigorous, reproducible evaluation frameworks for measuring the quality, reliability, and capability of AI agents. The original benchmarks target OpenAI frontier models; this fork extends the evaluation harness to support **Copilot Studio agents** as first-class evaluation targets via the DirectLine API.

### Benchmarks

| Benchmark | Description | Paper / Blog |
|-----------|-------------|--------------|
| [PaperBench](./project/paperbench) | End-to-end replication of state-of-the-art AI papers | [Paper](https://arxiv.org/abs/2504.01848) · [Blog](https://openai.com/index/paperbench) |
| [SWE-Lancer](./project/swelancer) | Real freelance software engineering tasks with end-to-end tests | [Paper](https://arxiv.org/abs/2502.12115) · [Blog](https://openai.com/index/swe-lancer) |
| [EVMbench](./project/evmbench) | Smart contract security tasks | [Paper](https://cdn.openai.com/evmbench/evmbench.pdf) · [Blog](https://openai.com/index/introducing-evmbench/) |

---

## Usage

### Requirements

We manage environments with [`uv`](https://github.com/astral-sh/uv). Install `uv` once, then run `uv sync` inside the project of interest to create its virtual environment from the checked-in `uv.lock`.

### Running Evals

Each eval directory documents how to reproduce runs, configure models, and interpret results. Start with the suite `README.md`, then consult any scripts under `scripts/` or `runtime_*/` directories for orchestration details. When in doubt:

1. `cd` into the eval directory.
2. `uv sync` to install dependencies.
3. Follow the local instructions in the `README.md`.

### Evaluating a Copilot Studio Agent

Set the following environment variables to target a Copilot Studio agent:

```bash
export COPILOT_STUDIO_AGENT_URL="https://directline.botframework.com/v3/directline"
export COPILOT_STUDIO_API_KEY="<your-direct-line-secret>"
```

See [docs/copilot-studio-integration.md](./docs/copilot-studio-integration.md) for the full integration guide.

---

## Contributing

### Layout

```
.
├── .github/
│   ├── copilot-instructions.md  # GitHub Copilot repo-level instructions
│   ├── CODEOWNERS               # Code review assignments
│   ├── PULL_REQUEST_TEMPLATE.md # PR checklist
│   └── ISSUE_TEMPLATE/          # Bug report & feature request templates
├── docs/                        # GitHub Pages documentation (GitHub.io)
├── pyproject.toml               # Shared tooling configuration (Ruff, Black, etc.)
└── project/
    ├── common/                  # Shared libraries (nanoeval, alcatraz, etc.)
    ├── evmbench/                # EVMBench eval
    ├── paperbench/              # PaperBench eval
    └── swelancer/               # SWE-Lancer eval
```

Each eval directory is its own isolated project with a `README.md`, `pyproject.toml` and `uv.lock`.

### Development Workflow

- Create or activate the environment for the project you are working on with `uv`. Example for PaperBench:
  - `cd project/paperbench`
  - `uv sync`
  - `uv run pytest`
- Code style and linting use Ruff (with autofix profiles in `pyproject.toml` and `project/common/tooling/ruff_autofix_minimal.toml`) and Black. Run `uv run ruff check --fix` or use the provided Poe/`make` tasks where available.
- Shared utilities live under `project/common`; changes there may affect multiple evals. Bump the relevant editable dependencies if you create new shared subpackages.
- Documentation lives in `docs/` and is automatically deployed to GitHub Pages when changes are merged to `main`.

### GitHub Copilot

This repository ships with a `.github/copilot-instructions.md` file that gives GitHub Copilot context about the project layout, coding conventions, and Copilot Studio integration patterns. Copilot-powered suggestions will automatically follow these guidelines.
