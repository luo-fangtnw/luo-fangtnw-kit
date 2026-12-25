# luo-fangtnw-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m luo_fangtnw_kit.cli --help
```

```python
from luo_fangtnw_kit.core import LuoFangtnwTool

tool = LuoFangtnwTool()
print(tool)
```

## Layout

```
luo_fangtnw_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 luo-fangtnw
