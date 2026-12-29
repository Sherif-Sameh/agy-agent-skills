---
name: hf-cli-download
description: "Download Hugging Face (HF) Hub models and datasets into the repository using `hf download`. Use when fetching a model, dataset, subfolder, or specific files from the Hub into `models/` or `datasets/`. Do not use for read-only Hub inspection (use `hf-cli-query`), uploading/syncing, Spaces/buckets, or Python loaders (`from_pretrained`, `load_dataset`)."
---
# HF CLI Download

Download models and datasets from the Hugging Face (HF) Hub into the repository root using `hf download`.

- Use `hf download` with `--local-dir` only. Do not use `hf cp`, `--cache-dir`, or cache-only downloads.
- Always target the repository root:
  - Datasets: `datasets/<repo_id>` (e.g. `datasets/owner/repo`) with `--repo-type dataset`
  - Models: `models/<repo_id>` (e.g. `models/owner/repo`)
- Always run `--dry-run` and obtain explicit user confirmation before every actual download.
- Run bare `hf` commands in a terminal. Never guess flags; run `hf download --help` if uncertain.

## Workflow

1. Resolve the repository root, repo type (`model` or `dataset`), `<repo_id>`, optional `--revision`, and any file/glob filters. If available files are unknown, inspect them first with `hf-cli-query` (`hf models ls <repo_id> --tree -h` or `hf datasets ls <repo_id> --tree -h`).
2. Run a dry run with the exact destination path:
   ```bash
   hf download <repo_id> [FILENAMES...] [--repo-type dataset] --local-dir <repo-root>/<datasets|models>/<repo_id> --dry-run
   ```
3. Present the dry-run file count, total size, and target `--local-dir` to the user and wait for explicit confirmation.
4. Once confirmed, run the exact same command without `--dry-run`.

## Key Flags and Rules

- `--repo-type dataset` (alias `--type`): required for datasets unless using an `hf://datasets/...` URI; defaults to `model`.
- `--local-dir PATH`: required; cannot be combined with `--cache-dir`.
- `--revision REV`: branch, tag, or commit hash.
- Partial downloads:
  - Positional `FILENAMES...` (e.g. `config.json tokenizer.json`) fetch exact files and ignore `--include`/`--exclude`.
  - A trailing-slash subfolder (e.g. `data/`) fetches that subtree recursively; cannot be combined with `--include`/`--exclude` (use `--include "data/*"` with `--exclude` instead).
  - `--include GLOB` / `--exclude GLOB` (repeatable) filter files when no `FILENAMES` are given.
- `hf://` URIs (e.g. `hf://datasets/owner/repo@rev/path`) encode type, revision, and optional path; cannot combine with `--repo-type`, `--revision`, or positional `FILENAMES`.
- `--force-download`: re-download even if files already exist locally.
- `--max-workers N`: concurrent download workers (default `8`).

## Examples

```bash
# Dry run a filtered model download (re-run without --dry-run after confirmation)
hf download Qwen/Qwen3-0.6B --include "*.safetensors" --include "*.json" --local-dir models/Qwen/Qwen3-0.6B --dry-run

# Download specific files from a model
hf download meta-llama/Llama-3.2-1B-Instruct config.json tokenizer.json --local-dir models/meta-llama/Llama-3.2-1B-Instruct

# Download a dataset subfolder
hf download HuggingFaceFW/fineweb sample/10BT/ --repo-type dataset --local-dir datasets/HuggingFaceFW/fineweb
```

## Auth

On `401`/`403` or gated/private repos, check `hf auth whoami`. If logged out or missing access, ask the user to run `hf auth login` or set `HF_TOKEN` (and accept gated repo terms on the Hub if required); never request or embed raw tokens in commands.

## Response

Report:
- Local destination path (`models/...` or `datasets/...`)
- Repo ID (and revision if specified)
- Files downloaded (or file count for multi-file downloads)
