---
name: hf-cli
description: >
  Hugging Face Hub CLI (`hf`) for downloading, uploading, and managing
  repositories, models, datasets, and Spaces on the Hugging Face Hub.
---

The Hugging Face Hub CLI tool `hf` is available. IMPORTANT: The `hf` command replaces the deprecated `huggingface_cli` command.

Use `hf --help` to view available functions. Note that auth commands are now all under `hf auth` e.g. `hf auth whoami`.

## Quick Reference

| Command | Purpose |
|---------|---------|
| `hf auth login` | Authenticate with your HF token |
| `hf auth whoami` | Check current login status |
| `hf download <repo>` | Download files from the Hub |
| `hf upload <repo> <path>` | Upload files to the Hub |
| `hf models ls` | List/search models |
| `hf datasets ls` | List/search datasets |
| `hf spaces ls` | List/search Spaces |
| `hf cache ls` | Manage local cache |
| `hf jobs run` | Run compute jobs on HF infrastructure |

## Installation

**Standalone (Recommended):**
```bash
# macOS/Linux
curl -LsSf https://hf.co/cli/install.sh | bash

# Windows
powershell -ExecutionPolicy ByPass -c "irm https://hf.co/cli/install.ps1 | iex"
```

**With uv:**
```bash
uvx hf auth login
uvx hf download
```

**With pip:**
```bash
pip install -U "huggingface_hub"
```

## For AI Agents

Install skills for your agent:
```bash
# For Codex, Cursor, OpenCode, Pi and other agents
hf skills add

# Including Claude Code
hf skills add --claude
```

## Key Commands

- `hf download <repo> [files...]` — Download specific files or entire repos
- `hf upload <repo> <local_path> [remote_path]` — Upload files/folders
- `hf models info <repo>` — Get model metadata
- `hf datasets sql "<query>"` — Run SQL on dataset parquet files
- `hf jobs run <image> <command>` — Run compute jobs (GPU/CPU)
- `hf buckets sync <local> <remote>` — Sync directories with buckets

For full documentation, see: https://huggingface.co/docs/huggingface_hub/guides/cli
