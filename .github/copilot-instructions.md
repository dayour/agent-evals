# GitHub Copilot Instructions

## Repository Overview

This is a fork of OpenAI's `agent-evals` repository, adapted to evaluate **AI agents built with Microsoft Copilot Studio**. It provides evaluation frameworks for measuring agent quality, reliability, and capability across real-world task benchmarks.

## Key Principles

- **Minimal-change PRs**: Make surgical, focused changes. Avoid refactoring unrelated code.
- **Eval integrity**: Never modify ground-truth data, expected outputs, or scoring rubrics without explicit approval.
- **Copilot Studio compatibility**: All new evals should support Copilot Studio agents as first-class targets in addition to existing OpenAI model targets.
- **Python style**: Follow Ruff and Black formatting rules defined in `pyproject.toml`. Run `uv run ruff check --fix` before committing.

## Project Layout

```
.
├── .github/                   # GitHub Actions, Copilot config, templates
├── docs/                      # GitHub Pages documentation (deployed to GitHub.io)
├── project/
│   ├── common/                # Shared libraries (nanoeval, alcatraz, etc.)
│   ├── evmbench/              # Smart-contract security eval
│   ├── paperbench/            # AI-paper replication eval
│   └── swelancer/             # Real freelance software-engineering tasks eval
└── pyproject.toml             # Shared Ruff / Black config
```

## Development Workflow

1. **Activate environment** – each project uses `uv`:
   ```bash
   cd project/<eval-name>
   uv sync
   ```
2. **Lint** – `uv run ruff check --fix && uv run mypy <package>`
3. **Test** – `uv run pytest -n auto -vrs`
4. **Docs** – edit Markdown files under `docs/`. GitHub Pages auto-deploys from the `docs/` folder on `main`.

## Adding a New Eval

1. Create a directory under `project/` with its own `pyproject.toml` and `uv.lock`.
2. Implement a `nanoeval`-compatible task class (see `project/common/nanoeval/`).
3. Add a `scripts/` directory documenting how to run the eval.
4. Register a CI lint workflow in `.github/workflows/`.
5. Add a documentation page under `docs/` describing the eval and how to use it with Copilot Studio.

## Copilot Studio Integration

- Agent targets are configured in `project/<eval>/scripts/run_eval.py` using the `COPILOT_STUDIO_AGENT_URL` and `COPILOT_STUDIO_API_KEY` environment variables.
- Use the `compatibility_api` adapter (`project/common/compatibility_api/`) to route requests to Copilot Studio DirectLine endpoints.
- Keep secrets out of code – use environment variables or GitHub Actions secrets.

## Code Style

- Python ≥ 3.11, type-annotated, no `Any` without a comment.
- Use `uv` for dependency management. Do **not** use `pip install` directly.
- Commit messages: short imperative sentence (e.g. `Add Copilot Studio adapter for SWE-Lancer`).
- No print statements in library code – use `logging`.
