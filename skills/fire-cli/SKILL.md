---
name: fire-cli
description: Build Python CLIs with the fire library for automatic positional/named argument parsing and --help pages. Use when creating a new Python CLI, converting a script into a CLI, or asked to use fire. Do not use if the project already uses or explicitly requests argparse, click, or typer.
disable-model-invocation: true
---
# Fire CLI

Use `fire` to turn Python functions, dicts, or classes into CLIs with minimal boilerplate.

Pass an explicit target to `fire.Fire(...)` (a function, dict of subcommands, or class). Do not call bare `fire.Fire()`, which exposes all module globals and imports.

## Rules

- Docstrings drive `--help`: Always write a Google-style docstring on exposed callables. Fire parses the summary/description and `Args:` entries directly into `--help`; without a docstring, `--help` only lists bare parameter names.
- Arguments: Parameters without defaults are required (accepted positionally or as `--name=value` / `--name value`). Parameters with defaults become optional flags (`--flag=value`, or `--flag` / `--noflag` for `bool`). Underscores automatically accept hyphenated flags (`dry_run` → `--dry-run`).
- Return values: Fire prints non-`None` return values to stdout; return `None` when the function already handles its own output.
- Multiple commands: Pass a dict (`fire.Fire({"build": build, "clean": clean})`) or a class/instance to expose subcommands.

## Example

```python
import fire


def greet(name: str, count: int = 1, loud: bool = False) -> None:
    """Print a greeting to the terminal.

    Args:
        name: Recipient of the greeting.
        count: Number of times to repeat the greeting.
        loud: Print the greeting in uppercase.
    """
    message = f"Hello, {name}!"
    if loud:
        message = message.upper()
    for _ in range(count):
        print(message)


if __name__ == "__main__":
    fire.Fire(greet)
```

Usage:

```bash
python greet.py Alice                 # Positional arg
python greet.py --name=Alice --loud   # Named args / boolean flag
python greet.py Alice --count 3       # Mixed positional + flag
python greet.py --help                # Help generated from docstring
```
