# Quality Guard

An AI-powered GitHub Action that reviews pull requests. Provider-agnostic —
plug in **any** LLM you have an API key for.

On every PR event Quality Guard:

1. Pulls the diff + metadata via the GitHub API.
2. Sends a focused summary to your chosen LLM.
3. Posts a single sticky comment on the PR with findings grouped by severity
   (high / medium / low) and category (security / logic / style / documentation).

Re-runs edit the same comment instead of stacking new ones.

---

## Setup

### 1. Add your provider's API key as a repo secret

In your repository: **Settings → Secrets and variables → Actions → New repository secret**.

| Name           | Value                                                       |
| -------------- | ----------------------------------------------------------- |
| `LLM_API_KEY`  | Your provider's key (Anthropic / OpenAI / OpenRouter / ...) |

The built-in `GITHUB_TOKEN` is provided automatically — no extra setup needed
as long as your workflow grants `pull-requests: write`.

### 2. Add the workflow

Create `.github/workflows/quality-guard.yml`:

```yaml
name: Quality Guard

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: your-org/quality-guard@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          api-key: ${{ secrets.LLM_API_KEY }}
```

`actions/checkout@v4` is required so the action can read your
`.github/guard_config.yaml` from the workspace.

### 3. (Optional) Pick a provider / tune the review

Drop `.github/guard_config.yaml` in your repo. Minimum config (uses Claude):

```yaml
llm:
  provider: anthropic
  model: claude-opus-4-7
```

Or use OpenAI:

```yaml
llm:
  provider: openai
  model: gpt-4o
```

Or any OpenAI-compatible endpoint (Groq, Together, OpenRouter, Azure, Ollama,
vLLM, LM Studio, Gemini's OpenAI endpoint, ...):

```yaml
llm:
  provider: openai_compatible
  base_url: https://api.groq.com/openai/v1
  model: llama-3.1-70b-versatile
```

Full annotated example with more providers and review tuning options:
[`examples/guard_config.yaml`](examples/guard_config.yaml).

---

## Supported providers

| Provider           | `provider` value     | `base_url`                                                    | Notes                              |
| ------------------ | -------------------- | ------------------------------------------------------------- | ---------------------------------- |
| Anthropic          | `anthropic`          | _(omit)_                                                      | Native API, prompt caching enabled |
| OpenAI             | `openai`             | _(omit)_                                                      | Native API                         |
| Azure OpenAI       | `openai_compatible`  | `https://YOUR.openai.azure.com/openai/deployments/YOUR-DEPLOY`| Model name = deployment name       |
| Groq               | `openai_compatible`  | `https://api.groq.com/openai/v1`                              | Very fast, free tier               |
| Together AI        | `openai_compatible`  | `https://api.together.xyz/v1`                                 |                                    |
| OpenRouter         | `openai_compatible`  | `https://openrouter.ai/api/v1`                                | Routes to many models, one key     |
| Mistral            | `openai_compatible`  | `https://api.mistral.ai/v1`                                   |                                    |
| Gemini (compat)    | `openai_compatible`  | `https://generativelanguage.googleapis.com/v1beta/openai`     | Google's OpenAI compatibility shim |
| Ollama (self-host) | `openai_compatible`  | `http://your-host:11434/v1`                                   | Runner must be able to reach it    |
| vLLM / LM Studio   | `openai_compatible`  | `http://your-host:PORT/v1`                                    | Same shape as OpenAI               |

To add a provider with a non-OpenAI-shaped API, subclass `LLMProvider` in
[`src/providers.py`](src/providers.py) and register it in `_PROVIDERS`.

---

## Inputs

| Input          | Required | Default                          | Description                                                     |
| -------------- | -------- | -------------------------------- | --------------------------------------------------------------- |
| `github-token` | yes      | —                                | Token with `pull-requests: write`                               |
| `api-key`      | yes      | —                                | Provider API key (always use a secret)                          |
| `provider`     | no       | _(from config or `anthropic`)_   | `anthropic` / `openai` / `openai_compatible`                    |
| `model`        | no       | _(from config or `claude-opus-4-7`)_ | Model ID — meaning depends on provider                      |
| `base-url`     | no       | _(from config)_                  | Required for OpenAI-compatible endpoints                        |
| `config-path`  | no       | `.github/guard_config.yaml`      | Path to the config file in your repo                            |

Workflow inputs override config-file values when non-empty.

---

## Architecture

```
src/
├── main.py        # entry point: wires fetch → analyze → report
├── config.py      # YAML config loader, env-var overrides
├── providers.py   # LLM provider abstraction (Anthropic, OpenAI-compat)
├── fetch_diff.py  # GitHub API → PullRequestDiff dataclass
├── analyzer.py    # prompt construction + provider call + JSON parsing
└── reporter.py    # renders Markdown body, edits or creates sticky comment
```

Each module has a single responsibility. Swapping vendors only touches
`providers.py`; everything else is provider-agnostic.

---

## Security

- API keys are read only from environment variables and are never logged.
- Exception messages strip stack traces to avoid surfacing frame locals.
- The LLM only receives the diff hunks, not full file contents or repo
  history.
- Large diffs are truncated to `max_diff_chars` to bound token spend.
- Binary files and lock files are skipped by default.

---

## Local development & testing

Install dev dependencies and run the unit suite:

```bash
pip install -r requirements.txt
pip install pytest
python -m pytest tests/ -v
```

Run the action end-to-end against a real PR from your laptop:

```bash
export GITHUB_TOKEN=ghp_xxx
export LLM_API_KEY=sk-ant-xxx          # or your provider key
export PR_NUMBER=123
export REPO_OWNER=your-org
export REPO_NAME=your-repo
# Optional overrides:
export GUARD_PROVIDER=anthropic
export GUARD_MODEL=claude-opus-4-7
export GUARD_BASE_URL=
export GUARD_CONFIG_PATH=.github/guard_config.yaml

python src/main.py
```

---

## License

MIT.
