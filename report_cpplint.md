# Report from cpplint

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `readability/casting` | 2 |
| `runtime/int`         | 1 |
| total                 | 3 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`PWGLF`](#pwglf)         | 1 | 0.00357 |
| [`Tutorials`](#tutorials) | 2 | 0.165 |
| total                     | 3 | 0.00262 |

## Issues

### PWGLF

#### `PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:584:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

### Tutorials

#### `Tutorials/ML/benchmarkOnnxModel.cxx`

```text
Tutorials/ML/benchmarkOnnxModel.cxx:206:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
Tutorials/ML/benchmarkOnnxModel.cxx:301:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```
