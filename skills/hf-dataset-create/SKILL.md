---
name: hf-dataset-create
description: "Create text-based Hugging Face (HF) `Dataset` or `IterableDataset` objects from Python objects or raw files (`.txt`, `.md`), save to disk/Parquet, and upload to the HF Hub via `push_to_hub()`. Do not use for image/audio/video/document datasets, Hub downloads (`hf-cli-download`), Hub queries (`hf-cli-query`), CLI uploads (`hf upload`), or loading existing Hub datasets only."
---
# HF Dataset Create

- Text-based datasets only (no image, audio, video, or document modalities).
- Upload strictly via the Python API (`push_to_hub()`). Never use `hf upload` or other HF CLI upload commands.
- Always verify sample rows and schema locally, save a local copy first, and obtain explicit confirmation of `repo_id` and visibility (`private=True`/`False`) before running `push_to_hub()`.
- Never ask for or embed raw Hub tokens in code or commands.

## Required Clarifications

Clarify any missing items before writing or running code:

- Dataset type: `Dataset` (map-style, random access, memory-mapped) vs `IterableDataset` (streaming/lazy iteration).
- Schema & metadata: Preserve flexible columns matching the source data (e.g., `title`, `label`, `summary`, `source`, `id` alongside `text`); do not force a `text`-only schema unless no metadata exists.
- Splits & configs: Single dataset vs multi-split (`DatasetDict` / `IterableDatasetDict`, e.g., `train`/`validation`/`test`), and optional `config_name` (subset).
- Local save path & format: Destination path and format (`save_to_disk` or `to_parquet` for `Dataset`/`DatasetDict`; `to_parquet` only for `IterableDataset`/`IterableDatasetDict`).
- Hub upload (if uploading): Target `repo_id` (`<owner>/<dataset_name>`), visibility (`private=True` or `private=False`), and whether to create a Dataset Card (`README.md`).

## Workflow

1. Resolve any missing items from Required Clarifications.
2. Write a reproducible Python script (or snippet if requested) that parses the raw inputs and builds the `Dataset`/`IterableDataset` (or `*DatasetDict`).
3. Run and verify locally: print column names/features and sample rows (`ds[:3]` for `Dataset`; `list(ds.take(3))` for `IterableDataset`).
4. Save the dataset locally in the chosen format.
5. If uploading to the Hub:
   - Check auth via `huggingface_hub.whoami()` (uses `HF_TOKEN` or cached credentials); if unauthenticated or on `401`/`403`, ask the user to set `HF_TOKEN` or run `huggingface_hub.login()` / `hf auth login`.
   - Confirm the target `repo_id`, visibility, splits/config, and optional Dataset Card before pushing.
   - Push via `push_to_hub()`.

## Creation (Python Constructors)

All four Python constructors work directly on both `Dataset` and `IterableDataset`:

- `from_generator(gen, gen_kwargs=...)` — preferred for raw files or large corpora; streams without loading everything into memory. Passing a list of paths in `gen_kwargs` enables sharding for `IterableDataset`.
- `from_dict(mapping)` — column-oriented dict of lists (in-memory).
- `from_list(rows)` — row-oriented list of dicts (in-memory).
- `from_pandas(df)` — from a pandas `DataFrame` (in-memory).

```python
from pathlib import Path
from datasets import Dataset, DatasetDict, IterableDataset, IterableDatasetDict

def parse_docs(paths):
    for p in paths:
        path = Path(p)
        yield {"id": path.stem, "title": path.stem.replace("_", " "), "text": path.read_text(encoding="utf-8")}

paths = sorted(str(p) for p in Path("raw_docs").glob("*.md"))

train_ds = Dataset.from_generator(parse_docs, gen_kwargs={"paths": paths})
stream_ds = IterableDataset.from_generator(parse_docs, gen_kwargs={"paths": paths})

ds_dict_in = Dataset.from_dict({"text": ["..."], "label": [0], "source": ["doc1"]})
ds_list_in = Dataset.from_list([{"text": "...", "label": 0, "source": "doc1"}])

splits = DatasetDict({"train": train_ds, "test": train_ds})
stream_splits = IterableDatasetDict({"train": stream_ds, "test": stream_ds})
```

## Local Persistence

```python
ds.save_to_disk("artifacts/my_dataset")                  # Dataset / DatasetDict; reload with datasets.load_from_disk(...)
ds.to_parquet("artifacts/my_dataset/train.parquet")

# Multi-split Parquet export (DatasetDict or IterableDatasetDict)
for split_name, split_ds in splits.items():
    split_ds.to_parquet(f"artifacts/my_dataset/{split_name}.parquet")

stream_ds.to_parquet("artifacts/my_dataset/train.parquet")
```

## Upload to Hub

`push_to_hub()` works directly on `Dataset`, `DatasetDict`, `IterableDataset`, and `IterableDatasetDict`. Key parameters:

- `repo_id`: target repository ID (or `"<dataset_name>"` for the logged-in user's namespace).
- `private`: `True` or `False` (effective only on initial repo creation; ignored if the repo already exists).
- `split`: split name when pushing a single `Dataset`/`IterableDataset` (omit on `*DatasetDict`).
- `config_name`: subset/configuration name (defaults to `"default"`).

```python
splits.push_to_hub("owner/my-dataset", private=True)
train_ds.push_to_hub("owner/my-dataset", config_name="en", split="train", private=False)
```

### Optional Dataset Card (`README.md`)

Only when requested, create the repo with the target visibility and push the card before `ds.push_to_hub(...)` so `push_to_hub()` merges `dataset_info`/`configs` YAML into it:

```python
from huggingface_hub import DatasetCard, DatasetCardData, HfApi

HfApi().create_repo("owner/my-dataset", repo_type="dataset", private=True, exist_ok=True)
card_data = DatasetCardData(language="en", license="mit", task_categories=["text-generation"], pretty_name="My Dataset")
card = DatasetCard.from_template(card_data, pretty_name=card_data.pretty_name)
card.push_to_hub("owner/my-dataset")
# Then call splits.push_to_hub("owner/my-dataset", private=True)
```

## Response

Report:
- Script path (if created)
- Dataset type (`Dataset` or `IterableDataset`), columns/schema, and splits
- Local save path and format
- Hub `repo_id`, visibility (`private`/`public`), and whether a Dataset Card was pushed (if uploaded)
