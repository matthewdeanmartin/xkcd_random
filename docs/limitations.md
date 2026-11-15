# Limitations and provenance

- The default core is deterministic and unsuitable for cryptography, games of chance, unbiased sampling, or simulations needing independent draws.
- `XKCDCore.random()` returns `2/3`; `XKCDCore.getrandbits(k)` returns `4`. Other API methods transform those values and may return something else. The package is not guaranteed to be a perfect drop-in replacement for every use of the standard library's `random` module.
- This project adapts portions of Python's `random` module. Consult the [repository license](https://github.com/matthewdeanmartin/xkcd_random/blob/main/LICENSE) and source comments for licensing and provenance.
- The concept comes from [xkcd #221, “Random Number” by Randall Munroe](https://xkcd.com/221/). The comic and its artwork belong to their original creator; this package is an independent adaptation of the idea.
