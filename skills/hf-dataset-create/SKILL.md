---
name: hf-dataset-create
description: "Create text-based Hugging Face (HF) `Dataset` or `IterableDataset` objects from Python objects or raw files (`.txt`, `.md`), save to disk/Parquet, and upload to the HF Hub via `push_to_hub()`. Do not use for non-text modalities, Hub downloads (`hf-cli-download`), Hub queries (`hf-cli-query`), CLI uploads (`hf upload`), or loading Hub datasets only."
---
# HF Dataset Create

- Use Python APIs only (`push_to_hub()`); never use CLI upload commands or ask for/embed raw Hub tokens.
- Verify locally, save locally first, and get explicit confirmation of `repo_id`, visibility (`private=True`/`False`), splits/config, and optional `README.md` before pushing.

## Required Clarifications

Before writing code, clarify any missing:
- Type (`Dataset` vs `IterableDataset`), splits/configs (`*DatasetDict`, `config_name`), and flexible schema (keep metadata columns alongside `text`).
- Local path/format (`save_to_disk` or `to_parquet` for `Dataset`/`DatasetDict`; `to_parquet` for `IterableDataset`/`IterableDatasetDict`).
- If uploading: `repo_id`, `private` (`True`/`False`), and whether to generate a Dataset Card.

## Workflow

1. Resolve missing clarifications above.
2. Write a script using the constructors below, then verify locally (`ds[:3]` or `list(ds.take(3))`) and save locally.
3. For Hub uploads: check `huggingface_hub.whoami()` (prompt for `HF_TOKEN` or `hf auth login` on auth failure), confirm target details, optionally push `README.md` first, then call `push_to_hub()`.

## Creation

All four Python constructors work directly on both `Dataset` and `IterableDataset`:

- `from_generator(gen, gen_kwargs=...)` — preferred for raw files or large corpora; pass a path list in `gen_kwargs` to shard `IterableDataset`.
- `from_dict`, `from_list`, `from_pandas` — in-memory constructors (primarily `Dataset`).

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
ds.save_to_disk("artifacts/my_dataset")  # Dataset / DatasetDict; reload with load_from_disk
for split_name, split_ds in splits.items():
    split_ds.to_parquet(f"artifacts/my_dataset/{split_name}.parquet")
stream_ds.to_parquet("artifacts/my_dataset/train.parquet")
```

## Upload to Hub

`push_to_hub()` accepts `repo_id`, `private` (initial creation only), `split` (single dataset only), `config_name` (defaults `"default"`):

```python
splits.push_to_hub("owner/my-dataset", private=True)
train_ds.push_to_hub("owner/my-dataset", config_name="en", split="train", private=False)
```

### Optional Dataset Card (`README.md`)

Create the repo with target visibility and push the card before `push_to_hub()` so YAML metadata merges cleanly:

```python
from huggingface_hub import DatasetCard, DatasetCardData, HfApi

HfApi().create_repo("owner/my-dataset", repo_type="dataset", private=True, exist_ok=True)
card_data = DatasetCardData(language="en", license="mit", task_categories=["text-generation"], pretty_name="My Dataset")
DatasetCard.from_template(card_data, pretty_name=card_data.pretty_name).push_to_hub("owner/my-dataset")
```

## Response

Report script path (if created), dataset type/schema/splits, local save path/format, and Hub `repo_id`/visibility/card status (if uploaded).
