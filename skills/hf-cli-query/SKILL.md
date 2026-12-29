---
name: hf-cli-query
description: "Query Hugging Face (HF) Hub models and datasets via the `hf` CLI (`hf models`, `hf datasets`). Use when searching or listing Hub models/datasets, inspecting repo metadata, reading model/dataset cards, listing remote files, or checking dataset benchmark leaderboards. Do not use for downloading files (use `hf-cli-download`), uploading/managing Hub repos, Spaces, Jobs, or buckets, or writing Python library code."
---
# HF CLI Query

Read-only inspection of Hugging Face (HF) Hub models and datasets using the `hf` CLI.

- Read-only: never download files (use `hf-cli-download`) or modify Hub resources.
- Run bare `hf` commands in a terminal. Never guess flags; run `hf <subcommand> --help` if uncertain (on `ls`, `-h` means `--human-readable`, not `--help`).

## Commands

### Search Hub or list repo files (`hf models ls`, `hf datasets ls`)

Two mutually exclusive modes — do not combine Hub-search flags with repo-file flags:

- **Hub search** (omit `REPO_ID`):
  - Shared: `--search TEXT`, `--author TEXT`, `--filter TAG` (repeatable), `--sort [created_at|downloads|last_modified|likes|trending_score]`, `--limit N` (default `30`), `--expand FIELDS`.
  - Model-only: `--pipeline-tag TAG`, `--gated` / `--no-gated`, `--apps APP` (repeatable, e.g. `llama.cpp`, `ollama`, `vllm`), `--num-parameters RANGE` (e.g. `min:1B,max:8B`), `--inference-provider PROVIDER` (repeatable), `--warm` (cannot combine with `--inference-provider`).
- **Repo file listing** (pass `REPO_ID`):
  - `-R`/`--recursive`, `--tree`, `-h`/`--human-readable`, `--revision REV`.

### Repo metadata (`hf models info REPO_ID`, `hf datasets info REPO_ID`)

- `--revision REV`: branch, tag, or commit hash.
- `--expand FIELDS`: comma-separated properties to return (only `id` + listed fields).
  - Common: `downloads,likes,tags,gated,lastModified,usedStorage,siblings,cardData`
  - Models: `pipeline_tag,library_name,safetensors,gguf,config,transformersInfo`

### Model or dataset card (`hf models card REPO_ID`, `hf datasets card REPO_ID`)

- `--metadata` (YAML metadata only) or `--text` (README body only) — mutually exclusive.
- `--offset N`, `--max-chars N` (default `20000`; `0` prints the full card).

### Benchmark leaderboard (`hf datasets leaderboard DATASET_ID`)

- Lists ranked model scores (`rank`, `model_id`, `value`, `source`).
- `--limit N` (default `20`).
- Discover available leaderboards with `hf datasets ls --filter benchmark:official`.

## Examples

```bash
hf models ls --pipeline-tag text-generation --num-parameters min:1B,max:4B --no-gated --sort downloads --limit 10
hf models info Qwen/Qwen3-0.6B --expand downloads,gated,safetensors,usedStorage --json
hf models ls Qwen/Qwen3-0.6B --tree -h
hf datasets card HuggingFaceFW/fineweb --metadata --json
hf datasets leaderboard SWE-bench/SWE-bench_Verified --limit 10
```

## Output and Auth

- Formatting (all commands): `--json` (pipe to `jq` to filter fields), `-q`/`--quiet` (one ID per line), `--format [auto|human|agent|json|quiet]`, `--no-truncate`. `Hint:` lines print to stderr.
- Auth: on `401`/`403` or gated/private repos, check `hf auth whoami`. If logged out or lacking access, ask the user to run `hf auth login` or set `HF_TOKEN`; never request or embed raw tokens in commands.
