# sun-bokus-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m sun_bokus_kit.cli --help
```

```python
from sun_bokus_kit.core import SunBokusTool

tool = SunBokusTool()
print(tool)
```

## Layout

```
sun_bokus_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 sun-bokus
