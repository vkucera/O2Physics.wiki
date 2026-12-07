# Report from cpplint

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `readability/casting` | 44 |
| `runtime/int`         | 1 |
| total                 | 45 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`PWGLF`](#pwglf)         | 43 | 0.151 |
| [`Tutorials`](#tutorials) | 2 | 0.165 |
| total                     | 45 | 0.0385 |

## Issues

### PWGLF

#### `PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:584:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:520:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:595:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:597:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1005:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2136:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2191:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2196:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2355:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2363:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2490:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2540:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2568:  Using C-style cast.  Use static_cast<size_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2784:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2951:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2976:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3165:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3181:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3270:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3285:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3383:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3384:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3754:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3809:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3814:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3928:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3936:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4063:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4113:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4311:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4374:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4379:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4498:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4506:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4635:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4688:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4876:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4938:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4943:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:5056:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:5063:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:5191:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:5246:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

### Tutorials

#### `Tutorials/ML/benchmarkOnnxModel.cxx`

```text
Tutorials/ML/benchmarkOnnxModel.cxx:206:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
Tutorials/ML/benchmarkOnnxModel.cxx:301:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```
