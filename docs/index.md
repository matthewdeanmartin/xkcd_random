# xkcd random four

`xkcd-random-four` is a Python module inspired by [xkcd #221, “Random Number”](https://xkcd.com/221/). Its default entropy core is deliberately predictable. It is a joke library with an opt-in system entropy core, not a source of fair random values by default.

```console
python -m pip install xkcd-random-four
```

```python
import xkcd_random as random

assert random.randint(0, 100) == 4
```

The distribution methods transform core values, so they do not all return `4`. See [usage](usage.md) for core selection and [limitations and provenance](limitations.md) before relying on any behavior.

[Homepage](https://matthewdeanmartin.github.io/xkcd_random/) · [Source](https://github.com/matthewdeanmartin/xkcd_random) · [PyPI](https://pypi.org/project/xkcd-random-four/)
