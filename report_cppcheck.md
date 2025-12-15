# Report from Cppcheck

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `containerOutOfBounds` | 2 |
| `resourceLeak`         | 7 |
| total                  | 9 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`PWGDQ`](#pwgdq) | 2 | 0.0392 |
| [`PWGUD`](#pwgud) | 7 | 0.169 |
| total             | 9 | 0.0115 |

## Issues

### PWGDQ

#### `PWGDQ/Tasks/dqEfficiency.cxx`

```text
PWGDQ/Tasks/dqEfficiency.cxx:1207:44: error: Out of bounds access in expression 'trackGlobalIndexes.at(0)' because 'trackGlobalIndexes' is empty. [containerOutOfBounds]
```

#### `PWGDQ/Tasks/tableReader.cxx`

```text
PWGDQ/Tasks/tableReader.cxx:1969:44: error: Out of bounds access in expression 'trackGlobalIndexes.at(0)' because 'trackGlobalIndexes' is empty. [containerOutOfBounds]
```

### PWGUD

#### `PWGUD/Core/UDGoodRunSelector.cxx`

```text
PWGUD/Core/UDGoodRunSelector.cxx:122:5: error: Resource leak: fjson [resourceLeak]
PWGUD/Core/UDGoodRunSelector.cxx:132:5: error: Resource leak: fjson [resourceLeak]
PWGUD/Core/UDGoodRunSelector.cxx:138:5: error: Resource leak: fjson [resourceLeak]
```

#### `PWGUD/Core/decayTree.cxx`

```text
PWGUD/Core/decayTree.cxx:252:5: error: Resource leak: fjson [resourceLeak]
PWGUD/Core/decayTree.cxx:259:5: error: Resource leak: fjson [resourceLeak]
PWGUD/Core/decayTree.cxx:275:5: error: Resource leak: fjson [resourceLeak]
PWGUD/Core/decayTree.cxx:279:5: error: Resource leak: fjson [resourceLeak]
```
