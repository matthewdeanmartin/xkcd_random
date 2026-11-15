# Usage

Install the distribution `xkcd-random-four`; import it as `xkcd_random`.

## Predictable default

```python
import xkcd_random as random

print(random.randint(0, 100))  # 4
print(random.getrandbits(8))   # 4
```

The default `XKCDCore` returns `4` from `getrandbits(k)` and `2/3` from `random()`. These are core values; methods such as `choice`, `shuffle`, and distribution generators process them further. Do not assume every method returns four.

## Opt into operating system entropy

```python
import xkcd_random

rng = xkcd_random.Random(core=xkcd_random.SystemCore())
print(rng.randint(0, 100))
```

Alternatively, set `RANDOM_BACKEND=system` **before importing** `xkcd_random` to select the system core for the module-level generator. The accepted names are `system`, `secrets`, or `os`; `xkcd` selects the predictable core.

```python
import os

os.environ["RANDOM_BACKEND"] = "system"
import xkcd_random as random

print(random.randint(0, 100))
```

For security-sensitive tokens and keys, use Python's standard [`secrets` module](https://docs.python.org/3/library/secrets.html) directly.
