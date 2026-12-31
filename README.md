# xie-huifcr-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m xie_huifcr_kit.cli --help
```

```python
from xie_huifcr_kit.core import XieHuifcrTool

tool = XieHuifcrTool()
print(tool)
```

## Layout

```
xie_huifcr_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 xie-huifcr
