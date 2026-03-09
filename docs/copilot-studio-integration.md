---
layout: page
title: Copilot Studio Integration
nav_order: 4
---

# Copilot Studio Integration

This page explains how to connect a **Microsoft Copilot Studio** agent to the evaluation harness so it can be measured against the same benchmarks as other AI models.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│  Eval Harness (nanoeval)                                 │
│  ┌────────────┐    task     ┌───────────────────────┐   │
│  │ Task       │ ──────────► │ Agent Adapter         │   │
│  │ (PaperBench│             │ (compatibility_api)   │   │
│  │  SWELancer │ ◄────────── │                       │   │
│  │  EVMbench) │  response   │  DirectLine Client    │   │
│  └────────────┘             └───────────┬───────────┘   │
└──────────────────────────────────────── │ ───────────────┘
                                          │  HTTPS
                              ┌───────────▼───────────┐
                              │  Copilot Studio Agent  │
                              │  (DirectLine API)      │
                              └───────────────────────┘
```

The **`compatibility_api`** adapter (`project/common/compatibility_api/`) translates `nanoeval` task prompts into DirectLine messages and parses agent replies back into the eval harness's expected format.

---

## Prerequisites

1. A published **Copilot Studio** agent with the **DirectLine channel** enabled.
2. A **DirectLine secret** (or token) from the Copilot Studio portal.
3. Python ≥ 3.11 and `uv` installed (see [Getting Started](./getting-started)).

---

## Configuration

Set the following environment variables before running any eval:

```bash
# Required
export COPILOT_STUDIO_AGENT_URL="https://directline.botframework.com/v3/directline"
export COPILOT_STUDIO_API_KEY="<your-direct-line-secret>"

# Optional overrides
export COPILOT_STUDIO_LOCALE="en-US"          # default: en-US
export COPILOT_STUDIO_TIMEOUT_SECONDS="30"    # default: 30
export COPILOT_STUDIO_MAX_TURNS="20"          # default: 20
```

You can also store these in a `.env` file at the repo root (it is `.gitignore`d):

```ini
# .env  – never commit this file
COPILOT_STUDIO_AGENT_URL=https://directline.botframework.com/v3/directline
COPILOT_STUDIO_API_KEY=<secret>
```

---

## Running an Eval Against Your Agent

### EVMbench (example)

```bash
cd project/evmbench
uv sync

# Run the eval, targeting your Copilot Studio agent
uv run python scripts/run_eval.py \
  --agent copilot_studio \
  --audit 2024-01-canto
```

### PaperBench (example)

```bash
cd project/paperbench
uv sync

uv run python scripts/run_paperbench.py \
  --agent copilot_studio \
  --paper lca-on-the-line
```

---

## How the Adapter Works

The `compatibility_api` adapter wraps the DirectLine REST API:

1. **Start conversation** – `POST /conversations` to obtain a `conversationId` and `token`.
2. **Send activity** – `POST /conversations/{id}/activities` with a `message` activity containing the task prompt.
3. **Poll for reply** – `GET /conversations/{id}/activities?watermark={n}` until the agent replies or the timeout is reached.
4. **Extract text** – the adapter strips channel metadata and returns the agent's plain-text reply to the harness.

For multi-turn tasks, the same `conversationId` is reused throughout the episode; a new conversation is started for each new episode.

---

## Limitations & Known Issues

| Limitation | Impact | Workaround |
|-----------|--------|-----------|
| No native JSON mode | Structured graders may fail | Post-processing extraction layer applied automatically |
| Rate limits on DirectLine | Long eval runs may be throttled | Add `--concurrency 1` flag or request a higher tier |
| Context window varies by agent configuration | Long-context tasks may be truncated | Use `--max_tokens` to cap task prompt length |
| Code execution not natively supported | SWE-Lancer requires a sandbox | Use a custom connector with Azure Container Instances |

---

## Security Considerations

- **Never commit** `COPILOT_STUDIO_API_KEY` to source control. Use GitHub Actions secrets or a `.env` file.
- DirectLine secrets have broad access; prefer short-lived **tokens** for CI/CD pipelines.
- All eval data sent to your agent is subject to your tenant's data-residency and privacy policies.

---

## Troubleshooting

**Agent does not respond within timeout**  
Increase `COPILOT_STUDIO_TIMEOUT_SECONDS` or check that the agent is published and the DirectLine channel is enabled.

**`401 Unauthorized`**  
Verify that `COPILOT_STUDIO_API_KEY` is set correctly and has not expired.

**Garbled or empty responses**  
Ensure the agent's greeting message does not interfere with the first task prompt. Set `COPILOT_STUDIO_SKIP_GREETING=true` to discard the first bot activity.

---

## Further Reading

- [Microsoft DirectLine API reference](https://learn.microsoft.com/en-us/azure/bot-service/rest-api/bot-framework-rest-direct-line-3-0-concepts)
- [Copilot Studio documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- [nanoeval framework](../project/common/nanoeval/README.md)
