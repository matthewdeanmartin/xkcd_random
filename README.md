# xkcd random four

A deliberately predictable Python `random`-style module inspired by [xkcd #221, “Random Number”](https://xkcd.com/221/). The default core returns `4` for random bits and `2/3` for the core floating point draw. Methods built on those values can return other results.

Install the **`xkcd-random-four`** distribution and import **`xkcd_random`**:

```console
python -m pip install xkcd-random-four
```

```python
import xkcd_random as random

print(random.randint(0, 100))  # 4
```

The predictable default is for jokes and experiments. It is unsuitable for security, fair sampling, and simulations that need independent draws. The package is not a guaranteed drop-in replacement for every use of Python's `random` module.

## Choose a core

To use operating system entropy through this module, create a generator with `SystemCore`:

```python
import xkcd_random

rng = xkcd_random.Random(core=xkcd_random.SystemCore())
print(rng.randint(0, 100))
```

You can also set `RANDOM_BACKEND=system` before importing `xkcd_random` to select that core for module-level calls. For security-sensitive tokens and keys, use Python's standard [`secrets` module](https://docs.python.org/3/library/secrets.html) directly.

## Learn more

- [Homepage](https://matthewdeanmartin.github.io/xkcd_random/)
- [User guide (source)](docs/index.md)
- [Read the Docs](https://xkcd-random.readthedocs.io/en/latest/)
- [Source and issue tracker](https://github.com/matthewdeanmartin/xkcd_random)
- [PyPI](https://pypi.org/project/xkcd-random-four/)
- [Changelog](CHANGELOG.md)

## Provenance and license

The idea comes from [xkcd comic 221 by Randall Munroe](https://xkcd.com/221/). This package is an independent adaptation of that idea; it does not include the comic artwork. Portions of the implementation adapt Python's `random` module. See [LICENSE](LICENSE) and the source comments for licensing and provenance.
