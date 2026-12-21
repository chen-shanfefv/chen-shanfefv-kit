# chen-shanfefv-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m chen_shanfefv_kit.cli --help
```

```python
from chen_shanfefv_kit.core import ChenShanfefvTool

tool = ChenShanfefvTool()
print(tool)
```

## Layout

```
chen_shanfefv_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 chen-shanfefv
