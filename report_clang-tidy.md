# Report from Clang-Tidy

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `bugprone-assignment-in-if-condition`                | 3 |
| `bugprone-copy-constructor-init`                     | 1 |
| `bugprone-fold-init-type`                            | 1 |
| `bugprone-incorrect-roundings`                       | 5 |
| `bugprone-integer-division`                          | 39 |
| `bugprone-non-zero-enum-to-bool-conversion`          | 12 |
| `bugprone-redundant-branch-condition`                | 5 |
| `bugprone-reserved-identifier`                       | 60 |
| `bugprone-suspicious-missing-comma`                  | 1 |
| `bugprone-suspicious-stringview-data-usage`          | 1171 |
| `bugprone-switch-missing-default-case`               | 168 |
| `bugprone-throw-keyword-missing`                     | 4 |
| `bugprone-too-small-loop-variable`                   | 9 |
| `bugprone-unchecked-optional-access`                 | 17 |
| `bugprone-unused-local-non-trivial-variable`         | 14 |
| `clang-analyzer-core.CallAndMessage`                 | 7 |
| `clang-analyzer-core.DivideZero`                     | 1 |
| `clang-analyzer-core.NonNullParamChecker`            | 1 |
| `clang-analyzer-core.StackAddressEscape`             | 2 |
| `clang-analyzer-core.UndefinedBinaryOperatorResult`  | 6 |
| `clang-analyzer-core.uninitialized.Assign`           | 5 |
| `clang-analyzer-core.uninitialized.Branch`           | 1 |
| `clang-analyzer-cplusplus.NewDeleteLeaks`            | 11 |
| `clang-analyzer-deadcode.DeadStores`                 | 96 |
| `clang-analyzer-optin.cplusplus.UninitializedObject` | 1 |
| `clang-analyzer-optin.cplusplus.VirtualCall`         | 5 |
| `clang-analyzer-optin.performance.Padding`           | 1 |
| `clang-analyzer-security.FloatLoopCounter`           | 22 |
| `clang-analyzer-unix.Errno`                          | 3 |
| `clang-analyzer-unix.Malloc`                         | 1 |
| `clang-analyzer-unix.Stream`                         | 5 |
| `clang-diagnostic-absolute-value`                    | 5 |
| `clang-diagnostic-error`                             | 94 |
| `clang-diagnostic-format`                            | 2 |
| `clang-diagnostic-reorder-ctor`                      | 2 |
| `clang-diagnostic-sign-compare`                      | 15 |
| `clang-diagnostic-unneeded-internal-declaration`     | 1 |
| `clang-diagnostic-unused-parameter`                  | 4 |
| `clang-diagnostic-unused-variable`                   | 17 |
| `clang-diagnostic-vla-cxx-extension`                 | 57 |
| `cppcoreguidelines-avoid-const-or-ref-data-members`  | 93 |
| `cppcoreguidelines-explicit-virtual-functions`       | 104 |
| `cppcoreguidelines-init-variables`                   | 1282 |
| `cppcoreguidelines-missing-std-forward`              | 6 |
| `cppcoreguidelines-pro-type-const-cast`              | 3 |
| `cppcoreguidelines-pro-type-cstyle-cast`             | 60 |
| `cppcoreguidelines-pro-type-member-init`             | 936 |
| `cppcoreguidelines-pro-type-reinterpret-cast`        | 818 |
| `cppcoreguidelines-pro-type-union-access`            | 1 |
| `cppcoreguidelines-slicing`                          | 7 |
| `cppcoreguidelines-virtual-class-destructor`         | 4 |
| `misc-include-cleaner`                               | 167 |
| `misc-redundant-expression`                          | 13 |
| `misc-unused-parameters`                             | 6 |
| total                                                | 5375 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`ALICE3`](#alice3)                 | 178 | 8.77 |
| [`Common`](#common)                 | 227 | 5.43 |
| [`DPG`](#dpg)                       | 221 | 6.93 |
| [`EventFiltering`](#eventfiltering) | 116 | 6.82 |
| [`PWGCF`](#pwgcf)                   | 1363 | 7.35 |
| [`PWGDQ`](#pwgdq)                   | 366 | 6.11 |
| [`PWGEM`](#pwgem)                   | 580 | 7.83 |
| [`PWGHF`](#pwghf)                   | 439 | 3.86 |
| [`PWGJE`](#pwgje)                   | 199 | 2.91 |
| [`PWGLF`](#pwglf)                   | 1119 | 5.56 |
| [`PWGMM`](#pwgmm)                   | 275 | 13.7 |
| [`PWGUD`](#pwgud)                   | 231 | 5.22 |
| [`Tools`](#tools)                   | 35 | 6.88 |
| [`Tutorials`](#tutorials)           | 26 | 2.41 |
| total                               | 5375 | 6.01 |

## Issues

### ALICE3

#### `ALICE3/Core/Decayer.h`

```text
ALICE3/Core/Decayer.h:43:7: warning: constructor does not initialize these fields: mBz [cppcoreguidelines-pro-type-member-init]
ALICE3/Core/Decayer.h:55:5: warning: uninitialized record type: 'mom' [cppcoreguidelines-pro-type-member-init]
ALICE3/Core/Decayer.h:56:5: warning: uninitialized record type: 'pos' [cppcoreguidelines-pro-type-member-init]
ALICE3/Core/Decayer.h:64:12: warning: variable 'vx' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/Decayer.h:64:16: warning: variable 'vy' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/Decayer.h:64:20: warning: variable 'vz' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/Decayer.h:65:12: warning: variable 'px' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/Decayer.h:65:16: warning: variable 'py' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/Decayer.h:65:20: warning: variable 'e' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/Decayer.h:74:13: warning: variable 'sna' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/Decayer.h:74:18: warning: variable 'csa' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/Decayer.h:118:7: warning: uninitialized record type: 'particle' [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/Core/DelphesO2LutWriter.cxx`

```text
ALICE3/Core/DelphesO2LutWriter.cxx:276:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/Core/DelphesO2LutWriter.cxx:355:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/Core/DelphesO2LutWriter.cxx:416:3: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
ALICE3/Core/DelphesO2LutWriter.cxx:484:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
ALICE3/Core/DelphesO2LutWriter.cxx:506:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `ALICE3/Core/DelphesO2TrackSmearer.cxx`

```text
ALICE3/Core/DelphesO2TrackSmearer.cxx:75:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/Core/DelphesO2TrackSmearer.cxx:119:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/Core/DelphesO2TrackSmearer.cxx:217:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
ALICE3/Core/DelphesO2TrackSmearer.cxx:267:3: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `ALICE3/Core/DelphesO2TrackSmearer.h`

```text
ALICE3/Core/DelphesO2TrackSmearer.h:57:9: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/DelphesO2TrackSmearer.h:72:9: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
```

#### `ALICE3/Core/DetLayer.h`

```text
ALICE3/Core/DetLayer.h:31:8: warning: constructor does not initialize these fields: mR, mZ, mX0, mXrho, mResRPhi, mResZ, mEff, mType [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/Core/FastTracker.cxx`

```text
ALICE3/Core/FastTracker.cxx:199:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/Core/FastTracker.cxx:296:9: warning: variable 'sx' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/FastTracker.cxx:296:13: warning: variable 'goodHit' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/FastTracker.cxx:311:3: warning: uninitialized record type: 'posIni' [cppcoreguidelines-pro-type-member-init]
ALICE3/Core/FastTracker.cxx:458:5: warning: uninitialized record type: 'spacePoint' [cppcoreguidelines-pro-type-member-init]
ALICE3/Core/FastTracker.cxx:586:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `ALICE3/Core/FastTracker.h`

```text
ALICE3/Core/FastTracker.h:148:15: warning: member 'mCrossSectionMinB' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `ALICE3/Core/GeometryContainer.cxx`

```text
ALICE3/Core/GeometryContainer.cxx:97:8: warning: variable 'cleanLutWhenLoaded' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/GeometryContainer.cxx:176:5: warning: uninitialized record type: 'buffer' [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/Core/TrackUtilities.cxx`

```text
ALICE3/Core/TrackUtilities.cxx:34:3: warning: uninitialized record type: 'params' [cppcoreguidelines-pro-type-member-init]
ALICE3/Core/TrackUtilities.cxx:36:9: warning: variable 's' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/TrackUtilities.cxx:36:12: warning: variable 'c' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Core/TrackUtilities.cxx:36:15: warning: variable 'x' is not initialized [cppcoreguidelines-init-variables]
```

#### `ALICE3/ML/HfMlResponse3Prong.h`

```text
ALICE3/ML/HfMlResponse3Prong.h:22:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `ALICE3/Macros/drawFastTracker.C`

```text
ALICE3/Macros/drawFastTracker.C:54:8: warning: Value stored to 'field' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
ALICE3/Macros/drawFastTracker.C:54:8: warning: unused variable 'field' [clang-diagnostic-unused-variable]
```

#### `ALICE3/Macros/testFastTracker.C`

```text
ALICE3/Macros/testFastTracker.C:22:34: warning: unused parameter 'geometryFile' [clang-diagnostic-unused-parameter]
ALICE3/Macros/testFastTracker.C:22:34: warning: parameter 'geometryFile' is unused [misc-unused-parameters]
```

#### `ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:74:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:273:13: warning: variable 'eta' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:276:13: warning: variable 'y' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:312:15: warning: variable 'eta' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:315:15: warning: variable 'y' is not initialized [cppcoreguidelines-init-variables]
```

#### `ALICE3/TableProducer/OTF/onTheFlyDetectorGeometryProvider.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyDetectorGeometryProvider.cxx:39:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx:76:8: warning: constructor does not initialize these fields: pdg, ccdb [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx:440:11: warning: variable 'sna' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx:440:16: warning: variable 'csa' is not initialized [cppcoreguidelines-init-variables]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:83:8: warning: constructor does not initialize these fields: pdg, ccdb [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:165:27: warning: unused local variable 'histPath' of type 'const std::string' (aka 'const basic_string<char>') [bugprone-unused-local-non-trivial-variable]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:270:23: warning: unused local variable 'nameTitleInner' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:271:23: warning: unused local variable 'nameTitleOuter' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:272:23: warning: unused local variable 'nameTitleInnerDelta' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:273:23: warning: unused local variable 'nameTitleOuterDelta' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:292:17: warning: member 'layerRadius' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:293:17: warning: member 'layerLength' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:294:17: warning: member 'pixelDimensionZ' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:295:17: warning: member 'pixelDimensionRPhi' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:296:17: warning: member 'fractionInactive' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:297:17: warning: member 'magField' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:396:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:403:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:423:13: warning: variable 'x' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:423:16: warning: variable 'y' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:423:19: warning: variable 'z' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:428:12: warning: variable 'b' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:461:11: warning: variable 'sna' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:461:16: warning: variable 'csa' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:469:7: warning: Value stored to 'length' is never read [clang-analyzer-deadcode.DeadStores]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:491:7: warning: uninitialized record type: 'mom' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:497:7: warning: uninitialized record type: 'startPoint' [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTracker.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:119:8: warning: constructor does not initialize these fields: thisCascade, thisV0, pdgDB, ccdb [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:249:9: warning: constructor does not initialize these fields: mcLabel, isDecayDau, isWeakDecayDau, isUsedInCascading, nSiliconHits, nTPCHits [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:717:11: warning: variable 'sna' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:717:16: warning: variable 'csa' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:921:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:948:104: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:972:7: warning: uninitialized record type: 'isReco' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:973:7: warning: uninitialized record type: 'nHitsCascadeProngs' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:974:7: warning: uninitialized record type: 'nSiliconHitsCascadeProngs' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:975:7: warning: uninitialized record type: 'nTPCHitsCascadeProngs' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1078:13: warning: uninitialized record type: 'pos' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1079:13: warning: uninitialized record type: 'posCascade' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1080:13: warning: uninitialized record type: 'posP' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1081:13: warning: uninitialized record type: 'negP' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1082:13: warning: uninitialized record type: 'bachP' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1120:13: warning: Value stored to 'nCand' is never read [clang-analyzer-deadcode.DeadStores]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1200:19: warning: uninitialized record type: 'posClusterCandidate' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1262:13: warning: uninitialized record type: 'pCasc' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1263:13: warning: uninitialized record type: 'pBach' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1264:13: warning: uninitialized record type: 'pV0' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1431:99: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1438:116: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1445:116: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1492:13: warning: uninitialized record type: 'pos' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1493:13: warning: uninitialized record type: 'posP' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1494:13: warning: uninitialized record type: 'negP' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1714:32: warning: slicing object from type 'TrackAlice3' to 'TrackParametrizationWithError<>' discards 36 bytes of state [cppcoreguidelines-slicing]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1782:32: warning: slicing object from type 'TrackAlice3' to 'TrackParametrizationWithError<>' discards 36 bytes of state [cppcoreguidelines-slicing]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1946:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:2047:32: warning: slicing object from type 'TrackAlice3' to 'TrackParametrizationWithError<>' discards 36 bytes of state [cppcoreguidelines-slicing]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:2093:32: warning: slicing object from type 'TrackAlice3' to 'TrackParametrizationWithError<>' discards 36 bytes of state [cppcoreguidelines-slicing]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:170:9: warning: variable 'currentPdgIdx' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:299:8: warning: constructor does not initialize these fields: pdg, ccdb [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:342:11: warning: variable 'sna' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:342:16: warning: variable 'csa' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:348:7: warning: Value stored to 'length' is never read [clang-analyzer-deadcode.DeadStores]
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:363:7: warning: uninitialized record type: 'mom' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:368:7: warning: uninitialized record type: 'startPoint' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:564:7: warning: uninitialized record type: 'nSigmaValues' [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/TableProducer/alice3-centrality.cxx`

```text
ALICE3/TableProducer/alice3-centrality.cxx:39:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/TableProducer/alice3-decayfinder.cxx`

```text
ALICE3/TableProducer/alice3-decayfinder.cxx:72:8: warning: constructor does not initialize these fields: dmeson, mCandidate3Prong [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/alice3-decayfinder.cxx:276:5: warning: uninitialized record type: 'posP' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/alice3-decayfinder.cxx:277:5: warning: uninitialized record type: 'negP' [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/alice3-decayfinder.cxx:391:12: warning: variable 'phi' is not initialized [cppcoreguidelines-init-variables]
ALICE3/TableProducer/alice3-decayfinder.cxx:391:17: warning: variable 'theta' is not initialized [cppcoreguidelines-init-variables]
```

#### `ALICE3/TableProducer/alice3-dq-table-maker.cxx`

```text
ALICE3/TableProducer/alice3-dq-table-maker.cxx:75:8: warning: constructor does not initialize these fields: fHistMan, fEventCut [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:253:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:418:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:437:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:494:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:699:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:703:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `ALICE3/TableProducer/alice3MulticharmFinder.cxx`

```text
ALICE3/TableProducer/alice3MulticharmFinder.cxx:80:8: warning: constructor does not initialize these fields: thisXicCandidate, thisXiccCandidate [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/TableProducer/alice3TrackingTranslator.cxx`

```text
ALICE3/TableProducer/alice3TrackingTranslator.cxx:94:5: warning: constructor does not initialize these fields: mTree [cppcoreguidelines-pro-type-member-init]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:264:20: warning: variable 'file' is not initialized [cppcoreguidelines-init-variables]
```

#### `ALICE3/TableProducer/alice3strangenessFinder.cxx`

```text
ALICE3/TableProducer/alice3strangenessFinder.cxx:72:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/Tasks/alice3-dilepton.cxx`

```text
ALICE3/Tasks/alice3-dilepton.cxx:51:8: warning: constructor does not initialize these fields: inspdg [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/Tasks/alice3-dq-efficiency.cxx`

```text
ALICE3/Tasks/alice3-dq-efficiency.cxx:143:8: warning: constructor does not initialize these fields: fEventCut [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3-dq-efficiency.cxx:280:8: warning: constructor does not initialize these fields: fHistMan [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3-dq-efficiency.cxx:323:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/Tasks/alice3-dq-efficiency.cxx:541:8: warning: constructor does not initialize these fields: fPairCut, fPrefilterMask, fPrefilterCutBit [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3-dq-efficiency.cxx:726:8: warning: constructor does not initialize these fields: fHistMan, fTrackFilterMask, fNCutsBarrel, fNPairCuts, fEnableBarrelHistos [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1523:8: warning: constructor does not initialize these fields: fHistMan, fNPairHistPrefixes, fLegAFilterMask, fLegBFilterMask, fLegCFilterMask, fCommonTrackCutMask, fNLegCuts, fNCommonTrackCuts [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1625:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1677:9: warning: variable 'commonCutIdx' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1715:9: warning: variable 'legAIdx' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1716:9: warning: variable 'legBIdx' is not initialized [cppcoreguidelines-init-variables]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1717:9: warning: variable 'legCIdx' is not initialized [cppcoreguidelines-init-variables]
```

#### `ALICE3/Tasks/alice3-lutmaker.cxx`

```text
ALICE3/Tasks/alice3-lutmaker.cxx:72:79: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/alice3-lutmaker.cxx:81:25: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
ALICE3/Tasks/alice3-lutmaker.cxx:228:83: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `ALICE3/Tasks/alice3-qa-singleparticle.cxx`

```text
ALICE3/Tasks/alice3-qa-singleparticle.cxx:47:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/Tasks/alice3HfTask3Prong.cxx`

```text
ALICE3/Tasks/alice3HfTask3Prong.cxx:51:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3HfTask3Prong.cxx:110:116: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/alice3HfTask3Prong.cxx:111:116: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/alice3HfTask3Prong.cxx:112:122: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/alice3HfTask3Prong.cxx:113:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `ALICE3/Tasks/alice3Multicharm.cxx`

```text
ALICE3/Tasks/alice3Multicharm.cxx:55:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/Tasks/alice3PidEvaluation.cxx`

```text
ALICE3/Tasks/alice3PidEvaluation.cxx:159:7: warning: uninitialized record type: 'combinedNSigma' [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3PidEvaluation.cxx:279:7: warning: uninitialized record type: 'trackerNSigma' [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3PidEvaluation.cxx:292:7: warning: uninitialized record type: 'tofInnerNSigma' [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3PidEvaluation.cxx:305:7: warning: uninitialized record type: 'tofOuterNSigma' [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3PidEvaluation.cxx:318:7: warning: uninitialized record type: 'richNSigma' [cppcoreguidelines-pro-type-member-init]
```

#### `ALICE3/Tasks/alice3Strangeness.cxx`

```text
ALICE3/Tasks/alice3Strangeness.cxx:58:8: warning: constructor does not initialize these fields: appliedSelectionCheckMask, selectionCheck, selectionCheckPos [cppcoreguidelines-pro-type-member-init]
ALICE3/Tasks/alice3Strangeness.cxx:115:13: warning: member 'posDaugDCAselIDx' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `ALICE3/Tasks/alice3TrackingPerformance.cxx`

```text
ALICE3/Tasks/alice3TrackingPerformance.cxx:49:31: warning: no header providing "TProfile2D" is directly included [misc-include-cleaner]
```

#### `ALICE3/Tasks/pidRICHqa.cxx`

```text
ALICE3/Tasks/pidRICHqa.cxx:142:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:143:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:144:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:146:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:147:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:148:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:150:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:151:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:152:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:209:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:210:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:211:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:212:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:214:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:215:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:216:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:217:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
ALICE3/Tasks/pidRICHqa.cxx:218:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

### Common

#### `Common/CCDB/EventSelectionParams.cxx`

```text
Common/CCDB/EventSelectionParams.cxx:81:1: warning: constructor does not initialize these fields: selectionBarrel, selectionMuonWithPileupCuts, selectionMuonWithoutPileupCuts [cppcoreguidelines-pro-type-member-init]
```

#### `Common/CCDB/macros/upload_event_selection_params.C`

```text
Common/CCDB/macros/upload_event_selection_params.C:259:35: warning: format specifies type 'unsigned long long' but the argument has type 'long' [clang-diagnostic-format]
Common/CCDB/macros/upload_event_selection_params.C:259:40: warning: format specifies type 'unsigned long long' but the argument has type 'long' [clang-diagnostic-format]
```

#### `Common/Core/FFitWeights.cxx`

```text
Common/Core/FFitWeights.cxx:89:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Core/FFitWeights.cxx:90:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Core/FFitWeights.cxx:101:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Core/FFitWeights.cxx:104:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Core/FFitWeights.cxx:120:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Core/FFitWeights.cxx:135:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Core/FFitWeights.cxx:171:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Core/FFitWeights.cxx:201:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `Common/Core/FFitWeights.h`

```text
Common/Core/FFitWeights.h:40:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `Common/Core/OrbitRange.h`

```text
Common/Core/OrbitRange.h:32:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `Common/Core/PID/DetectorResponse.h`

```text
Common/Core/PID/DetectorResponse.h:38:7: warning: constructor does not initialize these fields: mParam [cppcoreguidelines-pro-type-member-init]
```

#### `Common/Core/PID/PIDTOFParamService.cxx`

```text
Common/Core/PID/PIDTOFParamService.cxx:285:8: warning: destructor of 'TOFSupport' is public and non-virtual [cppcoreguidelines-virtual-class-destructor]
Common/Core/PID/PIDTOFParamService.cxx:298:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `Common/Core/PID/ParamBase.cxx`

```text
Common/Core/PID/ParamBase.cxx:56:15: warning: variable 'p' is not initialized [cppcoreguidelines-init-variables]
Common/Core/PID/ParamBase.cxx:82:20: warning: variable 'p' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/Core/PID/ParamBase.h`

```text
Common/Core/PID/ParamBase.h:177:26: warning: variable 'p' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/Core/RecoDecay.h`

```text
Common/Core/RecoDecay.h:896:5: warning: uninitialized record type: 'arrPdgDaughters' [cppcoreguidelines-pro-type-member-init]
```

#### `Common/Core/TPCVDriftManager.h`

```text
Common/Core/TPCVDriftManager.h:88:11: warning: variable 'tTB' is not initialized [cppcoreguidelines-init-variables]
Common/Core/TPCVDriftManager.h:88:16: warning: variable 'tTBErr' is not initialized [cppcoreguidelines-init-variables]
Common/Core/TPCVDriftManager.h:92:7: warning: uninitialized record type: 'enc' [cppcoreguidelines-pro-type-member-init]
Common/Core/TPCVDriftManager.h:93:20: warning: do not access members of unions; consider using (boost::)variant instead [cppcoreguidelines-pro-type-union-access]
```

#### `Common/Core/macros/testCollisionTypeHelper.C`

```text
Common/Core/macros/testCollisionTypeHelper.C:29:7: warning: Value stored to 'collsys' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
Common/Core/macros/testCollisionTypeHelper.C:29:7: warning: unused variable 'collsys' [clang-diagnostic-unused-variable]
```

#### `Common/Core/macros/testMetadataHelper.C`

```text
Common/Core/macros/testMetadataHelper.C:48:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Core/macros/testMetadataHelper.C:62:22: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Core/macros/testMetadataHelper.C:66:103: warning: Potential leak of memory pointed to by 'value' [clang-analyzer-unix.Malloc]
Common/Core/macros/testMetadataHelper.C:111:20: warning: comparison of integers of different signs: 'size_type' (aka 'unsigned long') and 'int' [clang-diagnostic-sign-compare]
```

#### `Common/DataModel/PIDResponseTOF.h`

```text
Common/DataModel/PIDResponseTOF.h:558:35: warning: casting (double + 0.5) to integer leads to incorrect rounding; consider using lround (#include <cmath>) instead [bugprone-incorrect-roundings]
```

#### `Common/DataModel/PIDResponseTPC.h`

```text
Common/DataModel/PIDResponseTPC.h:296:35: warning: casting (double + 0.5) to integer leads to incorrect rounding; consider using lround (#include <cmath>) instead [bugprone-incorrect-roundings]
```

#### `Common/TableProducer/PID/pidBayes.cxx`

```text
Common/TableProducer/PID/pidBayes.cxx:74:8: warning: constructor does not initialize these fields: ccdb, Probability [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/PID/pidBayes.cxx:591:25: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `Common/TableProducer/PID/pidITS.cxx`

```text
Common/TableProducer/PID/pidITS.cxx:62:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/PID/pidTOF.cxx`

```text
Common/TableProducer/PID/pidTOF.cxx:61:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/PID/pidTOFBase.cxx`

```text
Common/TableProducer/PID/pidTOFBase.cxx:187:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/PID/pidTOFBase.cxx:472:9: warning: Value stored to 'weight' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `Common/TableProducer/PID/pidTOFFull.cxx`

```text
Common/TableProducer/PID/pidTOFFull.cxx:61:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/PID/pidTOFMerge.cxx`

```text
Common/TableProducer/PID/pidTOFMerge.cxx:85:8: warning: constructor does not initialize these fields: ccdb, tofResponse [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/PID/pidTOFMerge.cxx:241:8: warning: constructor does not initialize these fields: ccdb, tofResponse [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/PID/pidTOFMerge.cxx:438:11: warning: Value stored to 'weight' is never read [clang-analyzer-deadcode.DeadStores]
Common/TableProducer/PID/pidTOFMerge.cxx:575:8: warning: constructor does not initialize these fields: tofResponse, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/PID/pidTOFbeta.cxx`

```text
Common/TableProducer/PID/pidTOFbeta.cxx:53:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/PID/pidTPC.cxx`

```text
Common/TableProducer/PID/pidTPC.cxx:74:8: warning: constructor does not initialize these fields: response, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/PID/pidTPCBase.cxx`

```text
Common/TableProducer/PID/pidTPCBase.cxx:88:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/PID/pidTPCBase.cxx:118:14: warning: variable 'hadronicRate' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/PID/pidTPCBase.cxx:119:11: warning: variable 'multTPC' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/PID/pidTPCBase.cxx:120:11: warning: variable 'occupancy' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/TableProducer/PID/pidTPCService.cxx`

```text
Common/TableProducer/PID/pidTPCService.cxx:44:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/PID/pidTPCServiceRun2.cxx`

```text
Common/TableProducer/PID/pidTPCServiceRun2.cxx:44:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/caloClusterProducer.cxx`

```text
Common/TableProducer/caloClusterProducer.cxx:60:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/caloClusterProducer.cxx:309:15: warning: variable 'posX' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:309:21: warning: variable 'posZ' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:625:15: warning: variable 'posX' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:625:21: warning: variable 'posZ' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:972:15: warning: variable 'module' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:973:13: warning: variable 'trackX' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:973:21: warning: variable 'trackZ' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:1028:15: warning: variable 'posX' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:1028:21: warning: variable 'posZ' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:1120:11: warning: Value stored to 'trackdist' is never read [clang-analyzer-deadcode.DeadStores]
Common/TableProducer/caloClusterProducer.cxx:1403:15: warning: variable 'module' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:1404:13: warning: variable 'trackX' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:1404:21: warning: variable 'trackZ' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:1458:15: warning: variable 'posX' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:1458:21: warning: variable 'posZ' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/caloClusterProducer.cxx:1548:11: warning: Value stored to 'trackdist' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `Common/TableProducer/centralityTable.cxx`

```text
Common/TableProducer/centralityTable.cxx:88:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, isTableEnabled [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/centralityTable.cxx:308:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/TableProducer/centralityTable.cxx:312:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/TableProducer/centralityTable.cxx:431:15: warning: variable 'v0m' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/centralityTable.cxx:587:40: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/TableProducer/centralityTable.cxx:588:34: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `Common/TableProducer/eseTableProducer.cxx`

```text
Common/TableProducer/eseTableProducer.cxx:59:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/eventSelectionService.cxx`

```text
Common/TableProducer/eventSelectionService.cxx:53:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/eventSelectionService.cxx:112:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/eventSelectionServiceRun2.cxx`

```text
Common/TableProducer/eventSelectionServiceRun2.cxx:52:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/ft0CorrectedTable.cxx`

```text
Common/TableProducer/ft0CorrectedTable.cxx:41:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/fwdtrackextension.cxx`

```text
Common/TableProducer/fwdtrackextension.cxx:51:8: warning: constructor does not initialize these fields: fCCDB, fCurrentRun [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/fwdtrackextension.cxx:107:20: warning: slicing object from type 'GlobalFwdTrack' to 'TrackParCovFwd' discards 40 bytes of state [cppcoreguidelines-slicing]
```

#### `Common/TableProducer/match-mft-ft0.cxx`

```text
Common/TableProducer/match-mft-ft0.cxx:238:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/match-mft-ft0.cxx:332:12: warning: variable 'minD' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/match-mft-ft0.cxx:333:12: warning: variable 'globalMinD' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/match-mft-ft0.cxx:387:9: warning: Value stored to 'D' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `Common/TableProducer/match-mft-mch-data-mc.cxx`

```text
Common/TableProducer/match-mft-mch-data-mc.cxx:87:8: warning: constructor does not initialize these fields: ccdbManager, fieldB [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/match-mft-mch-data.cxx`

```text
Common/TableProducer/match-mft-mch-data.cxx:87:8: warning: constructor does not initialize these fields: ccdbManager, fieldB [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/multCentTable.cxx`

```text
Common/TableProducer/multCentTable.cxx:48:8: warning: constructor does not initialize these fields: ccdb, pdg [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/multiplicityExtraTable.cxx`

```text
Common/TableProducer/multiplicityExtraTable.cxx:42:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/multiplicityTable.cxx`

```text
Common/TableProducer/multiplicityTable.cxx:102:8: warning: constructor does not initialize these fields: ccdb, pdg, mRunNumber, lCalibLoaded, lCalibObjects, hVtxZFV0A, hVtxZFT0A, hVtxZFT0C, hVtxZFDDA, hVtxZFDDC, hVtxZNTracks [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/muonRealignment.cxx`

```text
Common/TableProducer/muonRealignment.cxx:80:8: warning: constructor does not initialize these fields: fCurrentRun, mImproveCutChi2, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/occupancyTableProducer.cxx`

```text
Common/TableProducer/occupancyTableProducer.cxx:77:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/occupancyTableProducer.cxx:333:14: warning: variable 'median' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:805:61: warning: both sides of operator are equivalent [misc-redundant-expression]
Common/TableProducer/occupancyTableProducer.cxx:1230:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/occupancyTableProducer.cxx:1639:9: warning: variable 'binStart' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1639:19: warning: variable 'binEnd' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1657:9: warning: variable 'binStart' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1657:19: warning: variable 'binEnd' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1659:11: warning: variable 'm' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1660:11: warning: variable 'c' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1661:11: warning: variable 'x1' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1661:15: warning: variable 'x2' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1823:14: warning: variable 'zBegin' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1824:14: warning: variable 'zEnd' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1827:14: warning: variable 'dTbegin' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1828:14: warning: variable 'dTend' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1830:14: warning: variable 'bcBegin' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1831:14: warning: variable 'bcEnd' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1833:11: warning: variable 'binBCbegin' is not initialized [cppcoreguidelines-init-variables]
Common/TableProducer/occupancyTableProducer.cxx:1834:11: warning: variable 'binBCend' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/TableProducer/propagationService.cxx`

```text
Common/TableProducer/propagationService.cxx:65:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/propagationServiceRun2.cxx`

```text
Common/TableProducer/propagationServiceRun2.cxx:63:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/qVectorsTable.cxx`

```text
Common/TableProducer/qVectorsTable.cxx:67:8: warning: constructor does not initialize these fields: ccdb, fv0geom, cent [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/timestamp.cxx`

```text
Common/TableProducer/timestamp.cxx:45:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/trackDcaCovFillerRun2.cxx`

```text
Common/TableProducer/trackDcaCovFillerRun2.cxx:51:8: warning: constructor does not initialize these fields: ccdb, mDcaInfo [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/trackPropagation.cxx`

```text
Common/TableProducer/trackPropagation.cxx:63:8: warning: constructor does not initialize these fields: ccdb, mDcaInfo [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/trackextension.cxx`

```text
Common/TableProducer/trackextension.cxx:58:8: warning: constructor does not initialize these fields: ccdb, lut, mRunNumber, mMagField [cppcoreguidelines-pro-type-member-init]
Common/TableProducer/trackextension.cxx:142:11: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `Common/TableProducer/zdcExtraTableProducer.cxx`

```text
Common/TableProducer/zdcExtraTableProducer.cxx:130:10: warning: variable 'selected' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/TableProducer/zdcTaskLightIons.cxx`

```text
Common/TableProducer/zdcTaskLightIons.cxx:103:10: warning: variable 'selected' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/Tasks/centralityStudy.cxx`

```text
Common/Tasks/centralityStudy.cxx:51:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, startOfRunTimestamp, hCalibObjects, hVtxZFV0A, hVtxZFT0A, hVtxZFT0C, hVtxZNTracks, hVtxZNGlobals, hVtxZMFT, hVtxZFDDA, hVtxZFDDC [cppcoreguidelines-pro-type-member-init]
```

#### `Common/Tasks/integrationTestCCDB.cxx`

```text
Common/Tasks/integrationTestCCDB.cxx:49:8: warning: constructor does not initialize these fields: ccdb, lut, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `Common/Tasks/multiplicityQa.cxx`

```text
Common/Tasks/multiplicityQa.cxx:49:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `Common/Tasks/propagatorQa.cxx`

```text
Common/Tasks/propagatorQa.cxx:51:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz, matCorr [cppcoreguidelines-pro-type-member-init]
Common/Tasks/propagatorQa.cxx:224:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
Common/Tasks/propagatorQa.cxx:238:7: warning: uninitialized record type: 'pos' [cppcoreguidelines-pro-type-member-init]
Common/Tasks/propagatorQa.cxx:253:13: warning: variable 'sna' is not initialized [cppcoreguidelines-init-variables]
Common/Tasks/propagatorQa.cxx:253:18: warning: variable 'csa' is not initialized [cppcoreguidelines-init-variables]
Common/Tasks/propagatorQa.cxx:344:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
Common/Tasks/propagatorQa.cxx:353:7: warning: uninitialized record type: 'pos' [cppcoreguidelines-pro-type-member-init]
Common/Tasks/propagatorQa.cxx:368:13: warning: variable 'sna' is not initialized [cppcoreguidelines-init-variables]
Common/Tasks/propagatorQa.cxx:368:18: warning: variable 'csa' is not initialized [cppcoreguidelines-init-variables]
Common/Tasks/propagatorQa.cxx:460:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `Common/Tasks/qVectorsCorrection.cxx`

```text
Common/Tasks/qVectorsCorrection.cxx:51:8: warning: constructor does not initialize these fields: DetId, RefAId, RefBId [cppcoreguidelines-pro-type-member-init]
```

#### `Common/Tasks/qaMuon.cxx`

```text
Common/Tasks/qaMuon.cxx:177:8: warning: constructor does not initialize these fields: fCurrentRun, mImproveCutChi2, ccdb, Bz [cppcoreguidelines-pro-type-member-init]
Common/Tasks/qaMuon.cxx:2972:14: warning: variable 'dcaXPair' is not initialized [cppcoreguidelines-init-variables]
Common/Tasks/qaMuon.cxx:2973:14: warning: variable 'dcaYPair' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/Tools/EventSelectionModule.h`

```text
Common/Tools/EventSelectionModule.h:1304:37: warning: folding type 'float' into type 'int' might result in loss of precision [bugprone-fold-init-type]
```

#### `Common/Tools/Multiplicity/MultModule.h`

```text
Common/Tools/Multiplicity/MultModule.h:1060:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Tools/Multiplicity/MultModule.h:1064:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Tools/Multiplicity/MultModule.h:1212:38: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Tools/Multiplicity/MultModule.h:1213:32: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Tools/Multiplicity/MultModule.h:1394:19: warning: variable 'v0m' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/Tools/Multiplicity/macros/runCalibration.C`

```text
Common/Tools/Multiplicity/macros/runCalibration.C:41:17: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runCalibration.C:42:30: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runCalibration.C:43:9: warning: Value stored to 'hGlauberFitRange' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
Common/Tools/Multiplicity/macros/runCalibration.C:43:9: warning: unused variable 'hGlauberFitRange' [clang-diagnostic-unused-variable]
Common/Tools/Multiplicity/macros/runCalibration.C:43:28: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runCalibration.C:45:21: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runCalibration.C:46:16: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runCalibration.C:163:19: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `Common/Tools/Multiplicity/macros/runGlauberFit.C`

```text
Common/Tools/Multiplicity/macros/runGlauberFit.C:41:14: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
Common/Tools/Multiplicity/macros/runGlauberFit.C:41:21: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
Common/Tools/Multiplicity/macros/runGlauberFit.C:101:14: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:127:16: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:128:25: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:213:17: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:294:20: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:295:18: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:348:24: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:360:11: warning: unused variable 'lPosText' [clang-diagnostic-unused-variable]
Common/Tools/Multiplicity/macros/runGlauberFit.C:361:11: warning: unused variable 'lYShift' [clang-diagnostic-unused-variable]
Common/Tools/Multiplicity/macros/runGlauberFit.C:376:12: warning: variable 'lLoRangeGlauber' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/Multiplicity/macros/runGlauberFit.C:376:29: warning: variable 'lHiRangeGlauber' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/Tools/Multiplicity/macros/saveCorrelation.C`

```text
Common/Tools/Multiplicity/macros/saveCorrelation.C:32:19: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:36:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:39:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:42:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:45:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:48:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:62:9: warning: Value stored to 'hNpNc' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
Common/Tools/Multiplicity/macros/saveCorrelation.C:62:9: warning: unused variable 'hNpNc' [clang-diagnostic-unused-variable]
```

#### `Common/Tools/Multiplicity/multCalibrator.cxx`

```text
Common/Tools/Multiplicity/multCalibrator.cxx:110:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Tools/Multiplicity/multCalibrator.cxx:269:20: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
Common/Tools/Multiplicity/multCalibrator.cxx:270:23: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `Common/Tools/Multiplicity/multCalibrator.h`

```text
Common/Tools/Multiplicity/multCalibrator.h:38:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `Common/Tools/Multiplicity/multGlauberNBDFitter.cxx`

```text
Common/Tools/Multiplicity/multGlauberNBDFitter.cxx:237:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Tools/Multiplicity/multGlauberNBDFitter.cxx:249:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Tools/Multiplicity/multGlauberNBDFitter.cxx:370:12: warning: variable 'F' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/Multiplicity/multGlauberNBDFitter.cxx:371:12: warning: variable 'f' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/Multiplicity/multGlauberNBDFitter.cxx:438:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Tools/Multiplicity/multGlauberNBDFitter.cxx:456:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `Common/Tools/Multiplicity/multGlauberNBDFitter.h`

```text
Common/Tools/Multiplicity/multGlauberNBDFitter.h:33:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `Common/Tools/Multiplicity/multMCCalibrator.cxx`

```text
Common/Tools/Multiplicity/multMCCalibrator.cxx:94:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Common/Tools/Multiplicity/multMCCalibrator.cxx:100:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `Common/Tools/Multiplicity/multMCCalibrator.h`

```text
Common/Tools/Multiplicity/multMCCalibrator.h:38:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `Common/Tools/PID/handleParamBase.h`

```text
Common/Tools/PID/handleParamBase.h:57:10: warning: Potential leak of memory pointed to by 'dt' [clang-analyzer-cplusplus.NewDeleteLeaks]
```

#### `Common/Tools/PID/pidTPCModule.h`

```text
Common/Tools/PID/pidTPCModule.h:50:1: warning: included header map is not used directly [misc-include-cleaner]
Common/Tools/PID/pidTPCModule.h:51:1: warning: included header memory is not used directly [misc-include-cleaner]
Common/Tools/PID/pidTPCModule.h:54:1: warning: included header vector is not used directly [misc-include-cleaner]
Common/Tools/PID/pidTPCModule.h:62:8: warning: constructor does not initialize these fields: dEdxCorrected, mult, tablePIDFullEl, tablePIDFullMu, tablePIDFullPi, tablePIDFullKa, tablePIDFullPr, tablePIDFullDe, tablePIDFullTr, tablePIDFullHe, tablePIDFullAl, tablePIDTinyEl, tablePIDTinyMu, tablePIDTinyPi, tablePIDTinyKa, tablePIDTinyPr, tablePIDTinyDe, tablePIDTinyTr, tablePIDTinyHe, tablePIDTinyAl, tableTuneOnData [cppcoreguidelines-pro-type-member-init]
Common/Tools/PID/pidTPCModule.h:386:39: warning: variable 'grpo' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:411:16: warning: variable 'retrieveSuccess' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:469:39: warning: variable 'grpo' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:486:14: warning: variable 'retrieveSuccess' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:500:9: warning: variable 'input_dimensions' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:501:9: warning: variable 'output_dimensions' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:601:14: warning: variable 'output_network' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:749:20: warning: variable 'tracksForNet_size' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:813:16: warning: variable 'hadronicRate' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:814:13: warning: variable 'occupancy' is not initialized [cppcoreguidelines-init-variables]
Common/Tools/PID/pidTPCModule.h:892:39: warning: variable 'grpo' is not initialized [cppcoreguidelines-init-variables]
```

#### `Common/Tools/TrackTuner.h`

```text
Common/Tools/TrackTuner.h:630:50: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
```

#### `Common/Tools/aodDataModelGraph.cxx`

```text
Common/Tools/aodDataModelGraph.cxx:78:13: warning: no header providing "std::array" is directly included [misc-include-cleaner]
Common/Tools/aodDataModelGraph.cxx:145:32: warning: no header providing "fmt::format" is directly included [misc-include-cleaner]
Common/Tools/aodDataModelGraph.cxx:162:60: error: no template named 'is_index_column_v' in namespace 'o2::soa'; did you mean 'is_index_column'? [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:195:28: error: no template named 'is_index_column_v' in namespace 'o2::soa'; did you mean 'is_index_column'? [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:206:18: error: use of undeclared identifier 'is_type_with_originals_v' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:222:28: error: no template named 'is_index_column_v' in namespace 'o2::soa'; did you mean 'is_index_column'? [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:252:17: error: no template named 'is_soa_join_t' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::JoinFull<o2::aod::Hash<"JOIN/0"_h>, o2::soa::JoinFull<o2::aod::Hash<"JOIN/0"_h>, o2::soa::Table<o2::aod::Hash<"TrackletMults"_h>, o2::aod::Hash<"TRKLTMULT/0"_h>, o2::aod::Hash<"AOD"_h>>, o2::soa::Table<o2::aod::Hash<"TPCMults"_h>, o2::aod::Hash<"TPCMULT/0"_h>, o2::aod::Hash<"AOD"_h>>, o2::soa::Table<o2::aod::Hash<"PVMults"_h>, o2::aod::Hash<"PVMULT/0"_h>, o2::aod::Hash<"AOD"_h>>>, o2::soa::Table<o2::aod::Hash<"FV0Mults"_h>, o2::aod::Hash<"FV0MULT/0"_h>, o2::aod::Hash<"AOD"_h>>, o2::soa::Table<o2::aod::Hash<"FT0Mults"_h>, o2::aod::Hash<"FT0MULT/0"_h>, o2::aod::Hash<"AOD"_h>>, o2::soa::Table<o2::aod::Hash<"FDDMults"_h>, o2::aod::Hash<"FDDMULT/0"_h>, o2::aod::Hash<"AOD"_h>>, o2::soa::Table<o2::aod::Hash<"ZDCMults"_h>, o2::aod::Hash<"ZDCMULT/0"_h>, o2::aod::Hash<"AOD"_h>>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"BCs_001"_h>, o2::aod::Hash<"BC/1"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"CaloTriggers"_h>, o2::aod::Hash<"CALOTRIGGER/0"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"Calos"_h>, o2::aod::Hash<"CALO/0"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"CentRun2V0Ms"_h>, o2::aod::Hash<"CENTRUN2V0M/0"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"Collisions_001"_h>, o2::aod::Hash<"COLLISION/1"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"FDDs_001"_h>, o2::aod::Hash<"FDD/1"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"FT0s"_h>, o2::aod::Hash<"FT0/0"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"FV0As"_h>, o2::aod::Hash<"FV0A/0"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"HMPID_001"_h>, o2::aod::Hash<"HMPID/1"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"McCollisionLabels"_h>, o2::aod::Hash<"MCCOLLISLABEL/0"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"McCollisions_001"_h>, o2::aod::Hash<"MCCOLLISION/1"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"Timestamps"_h>, o2::aod::Hash<"TIMESTAMPS/0"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:253:34: error: typename specifier refers to non-type member 'originals' in 'o2::soa::Table<o2::aod::Hash<"Zdcs_001"_h>, o2::aod::Hash<"ZDC/1"_h>, o2::aod::Hash<"AOD"_h>>' [clang-diagnostic-error]
Common/Tools/aodDataModelGraph.cxx:319:19: warning: no header providing "o2::aod::Hf2Prongs" is directly included [misc-include-cleaner]
Common/Tools/aodDataModelGraph.cxx:320:19: warning: no header providing "o2::aod::Hf3Prongs" is directly included [misc-include-cleaner]
```

### DPG

#### `DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx`

```text
DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx:50:8: warning: constructor does not initialize these fields: ccdb, nOrbits, minOrbit [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx`

```text
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:56:8: warning: constructor does not initialize these fields: ccdb, nOrbits, minOrbit [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:165:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `DPG/Tasks/AOTEvent/eventSelectionQa.cxx`

```text
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:68:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:114:61: warning: 'true' and 'false' expressions are equivalent [misc-redundant-expression]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:116:61: warning: 'true' and 'false' expressions are equivalent [misc-redundant-expression]
```

#### `DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx`

```text
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:52:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTEvent/lumiQa.cxx`

```text
DPG/Tasks/AOTEvent/lumiQa.cxx:42:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTEvent/lumiQa.cxx:165:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
DPG/Tasks/AOTEvent/lumiQa.cxx:171:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `DPG/Tasks/AOTEvent/matchingQa.cxx`

```text
DPG/Tasks/AOTEvent/matchingQa.cxx:52:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTEvent/rofBorderQa.cxx`

```text
DPG/Tasks/AOTEvent/rofBorderQa.cxx:54:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTEvent/rofOccupancyQa.cxx`

```text
DPG/Tasks/AOTEvent/rofOccupancyQa.cxx:47:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTEvent/timeDependentQa.cxx`

```text
DPG/Tasks/AOTEvent/timeDependentQa.cxx:68:8: warning: constructor does not initialize these fields: ccdb, axRctFlags [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTEvent/timeDependentQa.cxx:292:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
DPG/Tasks/AOTEvent/timeDependentQa.cxx:328:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx`

```text
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:186:13: warning: member 'rich0' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:186:24: warning: member 'rich1' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:186:35: warning: member 'rich2' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:186:46: warning: member 'rich3' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:186:57: warning: member 'rich4' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:186:68: warning: member 'rich5' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:186:79: warning: member 'rich6' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:187:13: warning: member 'hv0' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:187:22: warning: member 'hv1' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:187:31: warning: member 'hv2' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:187:40: warning: member 'hv3' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:187:49: warning: member 'hv4' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:187:58: warning: member 'hv5' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `DPG/Tasks/AOTTrack/PID/HMPID/hmpidTableProducer.cxx`

```text
DPG/Tasks/AOTTrack/PID/HMPID/hmpidTableProducer.cxx:42:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidTableProducer.cxx:45:18: warning: member 'axisEvtCounter' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx`

```text
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:200:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:202:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:204:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:207:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:208:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:209:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:210:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:213:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:214:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:215:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:216:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:218:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:219:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:220:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:221:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:231:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:236:27: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:238:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:240:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:243:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:248:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:255:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:256:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:257:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:258:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:260:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:261:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:262:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:263:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:267:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:268:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:269:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:270:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:272:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:273:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:274:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOF.cxx:275:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx`

```text
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:50:8: warning: constructor does not initialize these fields: tofResponse, ccdb [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:205:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:207:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:209:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:212:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:213:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:214:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:215:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:218:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:219:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:220:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:221:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:223:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:224:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:225:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:226:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:236:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:241:27: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:243:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:245:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:248:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:253:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:260:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:261:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:262:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:263:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:265:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:266:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:267:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:268:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:272:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:273:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:274:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:275:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:277:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:278:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:279:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:280:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx`

```text
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:178:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:180:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:182:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:191:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:196:27: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:198:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:200:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:205:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:214:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:221:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:222:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:223:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:224:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:225:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:226:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:230:45: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:234:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:235:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:237:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPC.cxx:238:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx`

```text
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:289:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:290:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:291:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:295:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:296:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:297:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:298:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:302:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:304:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:309:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:310:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:311:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:313:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:314:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:315:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:318:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:319:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:320:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/PID/TPC/qaPIDTPCMC.cxx:321:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `DPG/Tasks/AOTTrack/V0Cascades/perfK0sResolution.cxx`

```text
DPG/Tasks/AOTTrack/V0Cascades/perfK0sResolution.cxx:78:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx`

```text
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:60:8: warning: constructor does not initialize these fields: ccdb, momProtonRecIU, momPionRecIU, momProtonRecIUErr, momPionRecIUErr, momProtonRec, momPionRec, momProtonRecErr, momPionRecErr, posProtonRecIU, posPionRecIU, posProtonRecIUErr, posPionRecIUErr, DCAProtonRec, DCAPionRec, DCAProtonRecErr, DCAPionRecErr, momProtonGen, momPionGen, DCAProtonGen, DCAPionGen [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:290:5: warning: uninitialized record type: 'pioncv' [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:290:5: warning: uninitialized record type: 'protoncv' [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:424:17: warning: uninitialized record type: 'cNeg' [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:424:17: warning: uninitialized record type: 'cPos' [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:520:17: warning: uninitialized record type: 'cNeg' [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:520:17: warning: uninitialized record type: 'cPos' [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTTrack/derivedDataCreatorD0Calibration.cxx`

```text
DPG/Tasks/AOTTrack/derivedDataCreatorD0Calibration.cxx:74:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/derivedDataCreatorD0Calibration.cxx:154:31: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `DPG/Tasks/AOTTrack/qaDcaMC.cxx`

```text
DPG/Tasks/AOTTrack/qaDcaMC.cxx:87:8: warning: constructor does not initialize these fields: ptMin, ptMax, etaMin, etaMax, phiMin, phiMax, yMin, yMax [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/qaDcaMC.cxx:279:26: warning: logical expression is always true [misc-redundant-expression]
```

#### `DPG/Tasks/AOTTrack/qaEfficiency.cxx`

```text
DPG/Tasks/AOTTrack/qaEfficiency.cxx:199:8: warning: constructor does not initialize these fields: ptMin, ptMax, etaMin, etaMax, phiMin, phiMax, yMin, yMax [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:1037:26: warning: logical expression is always true [misc-redundant-expression]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:1796:9: warning: Value stored to 'centrality' is never read [clang-analyzer-deadcode.DeadStores]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:1797:9: warning: Value stored to 'occupancy' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `DPG/Tasks/AOTTrack/qaEventTrack.cxx`

```text
DPG/Tasks/AOTTrack/qaEventTrack.cxx:69:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/qaEventTrack.cxx:222:31: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
DPG/Tasks/AOTTrack/qaEventTrack.cxx:223:196: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
DPG/Tasks/AOTTrack/qaEventTrack.cxx:225:31: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
DPG/Tasks/AOTTrack/qaEventTrack.cxx:226:201: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
```

#### `DPG/Tasks/AOTTrack/qaEventTrackLite.cxx`

```text
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:637:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:647:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `DPG/Tasks/AOTTrack/qaEventTrackLiteProducer.cxx`

```text
DPG/Tasks/AOTTrack/qaEventTrackLiteProducer.cxx:44:8: warning: constructor does not initialize these fields: counterColl, counterDF [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTTrack/qaFakeHits.cxx`

```text
DPG/Tasks/AOTTrack/qaFakeHits.cxx:159:26: warning: logical expression is always true [misc-redundant-expression]
```

#### `DPG/Tasks/AOTTrack/qaImpPar.cxx`

```text
DPG/Tasks/AOTTrack/qaImpPar.cxx:55:8: warning: constructor does not initialize these fields: isPIDPionApplied, isPIDKaonApplied, isPIDProtonApplied, ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTTrack/qaMatchEff.cxx`

```text
DPG/Tasks/AOTTrack/qaMatchEff.cxx:98:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTTrack/qaPrimVtxVsTime.cxx`

```text
DPG/Tasks/AOTTrack/qaPrimVtxVsTime.cxx:32:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTTrack/qaSignChargeMC.cxx`

```text
DPG/Tasks/AOTTrack/qaSignChargeMC.cxx:35:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/AOTTrack/qaTrackSelection.cxx`

```text
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:81:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:82:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:109:51: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:124:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:163:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:165:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:168:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:171:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:174:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:177:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:180:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:183:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:186:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:189:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:192:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:195:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:198:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:201:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:204:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:207:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:210:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:213:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:216:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:219:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:222:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:225:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:228:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:349:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:352:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:355:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:358:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
DPG/Tasks/AOTTrack/qaTrackSelection.cxx:361:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `DPG/Tasks/AOTTrack/tagAndProbeDmesons.cxx`

```text
DPG/Tasks/AOTTrack/tagAndProbeDmesons.cxx:241:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/AOTTrack/tagAndProbeDmesons.cxx:568:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
DPG/Tasks/AOTTrack/tagAndProbeDmesons.cxx:629:11: warning: variable 'phi' is not initialized [cppcoreguidelines-init-variables]
DPG/Tasks/AOTTrack/tagAndProbeDmesons.cxx:629:16: warning: variable 'theta' is not initialized [cppcoreguidelines-init-variables]
DPG/Tasks/AOTTrack/tagAndProbeDmesons.cxx:1552:9: warning: variable 'indexProbe' is not initialized [cppcoreguidelines-init-variables]
```

#### `DPG/Tasks/FDD/qaFDD.cxx`

```text
DPG/Tasks/FDD/qaFDD.cxx:52:8: warning: constructor does not initialize these fields: ccdb, timeFrameInMs, nOrAFDD, nOrCFDD, nVertexFDD, nOrAFTO, nOrCFTO, nVertexFTO, RateVertexPerBCFDD, RateVertexPerBCFT0 [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/FT0/qaFT0TrgBased.cxx`

```text
DPG/Tasks/FT0/qaFT0TrgBased.cxx:392:9: warning: redundant condition 'hasFT0' [bugprone-redundant-branch-condition]
DPG/Tasks/FT0/qaFT0TrgBased.cxx:564:9: warning: redundant condition 'hasFT0' [bugprone-redundant-branch-condition]
```

#### `DPG/Tasks/ITS/filterTracks.cxx`

```text
DPG/Tasks/ITS/filterTracks.cxx:222:13: warning: member 'nK0sShortDaught' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `DPG/Tasks/ITS/itsImpParStudies.cxx`

```text
DPG/Tasks/ITS/itsImpParStudies.cxx:53:8: warning: constructor does not initialize these fields: isPIDPionApplied, isPIDKaonApplied, isPIDProtonApplied, ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/MFT/aQCMFTTracks.cxx`

```text
DPG/Tasks/MFT/aQCMFTTracks.cxx:103:9: warning: uninitialized record type: 'clsSize' [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/MFT/aQCMFTTracks.cxx:146:9: warning: uninitialized record type: 'clsSize' [cppcoreguidelines-pro-type-member-init]
```

#### `DPG/Tasks/TPC/tpcSkimsTableCreator.cxx`

```text
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:75:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:108:15: warning: member 'nSigmaTofUnmatchedEqualityTolerance' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:568:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

### EventFiltering

#### `EventFiltering/PWGCF/CFFilterAll.cxx`

```text
EventFiltering/PWGCF/CFFilterAll.cxx:150:8: warning: constructor does not initialize these fields: ccdb, keepEventTightLimit, keepEventLooseLimit, signalTightLimit, signalLooseLimit [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx`

```text
EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx:126:8: warning: constructor does not initialize these fields: colContainsPCMOmega, colContainsEMCOmega, colContainsPCMEtaPrime [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGEM/globalDimuonFilter.cxx`

```text
EventFiltering/PWGEM/globalDimuonFilter.cxx:68:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGHF/H2fromLbFilter.cxx`

```text
EventFiltering/PWGHF/H2fromLbFilter.cxx:47:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGHF/HFFilter.cxx`

```text
EventFiltering/PWGHF/HFFilter.cxx:86:8: warning: constructor does not initialize these fields: ccdb, lut [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:716:23: warning: uninitialized record type: 'dca2Prong' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:970:13: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:1014:13: warning: uninitialized record type: 'v0Cand' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:1130:13: warning: uninitialized record type: 'dcaInfoBachProton' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:1497:25: warning: uninitialized record type: 'dca3Prong' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:1682:13: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:1731:13: warning: uninitialized record type: 'v0Cand' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:1888:11: warning: uninitialized record type: 'cascCand' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:1910:11: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:1935:13: warning: uninitialized record type: 'dcaInfoBach' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilter.cxx:1979:17: warning: uninitialized record type: 'dcaInfoBachSecond' [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGHF/HFFilterCharmHadronSignals.cxx`

```text
EventFiltering/PWGHF/HFFilterCharmHadronSignals.cxx:65:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGHF/HFFilterHelpers.h`

```text
EventFiltering/PWGHF/HFFilterHelpers.h:996:9: warning: variable 'ptMin' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGHF/HFFilterHelpers.h:996:16: warning: variable 'ptMax' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGHF/HFFilterHelpers.h:996:23: warning: variable 'ptThresholdPidStrategy' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGHF/HFFilterHelpers.h:997:3: warning: uninitialized record type: 'nSigmaCuts' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilterHelpers.h:2005:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
EventFiltering/PWGHF/HFFilterHelpers.h:2224:3: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
EventFiltering/PWGHF/HFFilterHelpers.h:2770:3: warning: uninitialized record type: 'dcaInfoNeg' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilterHelpers.h:2770:3: warning: uninitialized record type: 'dcaInfoPos' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilterHelpers.h:2839:3: warning: uninitialized record type: 'dcaInfoV0' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilterHelpers.h:2891:3: warning: uninitialized record type: 'dcaInfoBach' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilterHelpers.h:2896:3: warning: uninitialized record type: 'v0Cand' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGHF/HFFilterHelpers.h:2964:3: warning: uninitialized record type: 'dcaInfoCasc' [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGHF/HFFilterPrepareMLSamples.cxx`

```text
EventFiltering/PWGHF/HFFilterPrepareMLSamples.cxx:61:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGJE/fullJetFilter.cxx`

```text
EventFiltering/PWGJE/fullJetFilter.cxx:64:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGJE/fullJetFilter.cxx:669:5: warning: uninitialized record type: 'keepEvent' [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGJE/jetFilter.cxx`

```text
EventFiltering/PWGJE/jetFilter.cxx:43:8: warning: constructor does not initialize these fields: triggerJetR [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGLF/filterdoublephi.cxx`

```text
EventFiltering/PWGLF/filterdoublephi.cxx:162:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGLF/filterdoublephi.cxx:162:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGLF/filterdoublephi.cxx:162:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGLF/filterdoublephi.cxx:162:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGLF/filterdoublephi.cxx:162:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGLF/filterdoublephi.cxx:162:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGLF/filterdoublephi.cxx:162:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
```

#### `EventFiltering/PWGLF/filterf1proton.cxx`

```text
EventFiltering/PWGLF/filterf1proton.cxx:63:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGLF/nucleiFilter.cxx`

```text
EventFiltering/PWGLF/nucleiFilter.cxx:108:8: warning: constructor does not initialize these fields: mRunNumber, mBz, ccdb, TriggerType [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGLF/nucleiFilter.cxx:554:7: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGLF/strangenessFilter.cxx`

```text
EventFiltering/PWGLF/strangenessFilter.cxx:90:8: warning: constructor does not initialize these fields: ccdb, mMeanMultT0C, mMeanMultT0A [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGLF/strangenessFilter.cxx:1213:5: warning: uninitialized record type: 'ThrdPt' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGLF/strangenessFilter.cxx:1372:7: warning: uninitialized record type: 'momenta' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGLF/strangenessFilter.cxx:1373:7: warning: uninitialized record type: 'nsigma' [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGLF/strangenessFilter.cxx:1407:11: warning: uninitialized record type: 'pVec' [cppcoreguidelines-pro-type-member-init]
```

#### `EventFiltering/PWGMM/multFilter.cxx`

```text
EventFiltering/PWGMM/multFilter.cxx:57:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGMM/multFilter.cxx:179:20: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
EventFiltering/PWGMM/multFilter.cxx:183:27: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
EventFiltering/PWGMM/multFilter.cxx:185:26: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `EventFiltering/PWGUD/diffractionBCFilter.cxx`

```text
EventFiltering/PWGUD/diffractionBCFilter.cxx:86:14: warning: variable 'closestBC' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGUD/diffractionBCFilter.cxx:139:9: warning: variable 'indBCToSave' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGUD/diffractionBCFilter.cxx:223:9: warning: variable 'indBCToSave' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/PWGUD/diffractionBCFilter.cxx:323:9: warning: variable 'isDGBC' is not initialized [cppcoreguidelines-init-variables]
```

#### `EventFiltering/PWGUD/diffractionFilter.cxx`

```text
EventFiltering/PWGUD/diffractionFilter.cxx:50:8: warning: constructor does not initialize these fields: collCounter, verbose [cppcoreguidelines-pro-type-member-init]
EventFiltering/PWGUD/diffractionFilter.cxx:107:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
EventFiltering/PWGUD/diffractionFilter.cxx:107:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `EventFiltering/macros/cefpOutputChecker.C`

```text
EventFiltering/macros/cefpOutputChecker.C:24:21: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
EventFiltering/macros/cefpOutputChecker.C:25:21: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
EventFiltering/macros/cefpOutputChecker.C:28:21: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
EventFiltering/macros/cefpOutputChecker.C:29:21: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
EventFiltering/macros/cefpOutputChecker.C:35:23: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
EventFiltering/macros/cefpOutputChecker.C:38:15: warning: variable 'fCefpSelected' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/cefpOutputChecker.C:38:30: warning: variable 'fCefpTriggered' is not initialized [cppcoreguidelines-init-variables]
```

#### `EventFiltering/macros/checkBCRange.C`

```text
EventFiltering/macros/checkBCRange.C:50:15: warning: variable 'bcstart' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:50:24: warning: variable 'bcend' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:50:31: warning: variable 'globalBCId' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:50:43: warning: variable 'evSelBC' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:122:15: warning: variable 'bcstart' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:122:24: warning: variable 'bcend' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:134:10: warning: Value stored to 'directoryList' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
EventFiltering/macros/checkBCRange.C:134:10: warning: unused variable 'directoryList' [clang-diagnostic-unused-variable]
EventFiltering/macros/checkBCRange.C:142:15: warning: variable 'globalBCId' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:142:27: warning: variable 'evSelBC' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:199:15: warning: variable 'bcstart' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:199:24: warning: variable 'bcend' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCRange.C:221:15: warning: variable 'bcId' is not initialized [cppcoreguidelines-init-variables]
```

#### `EventFiltering/macros/checkBCrangesSkimming.C`

```text
EventFiltering/macros/checkBCrangesSkimming.C:49:111: warning: field 'bcEvSel' will be initialized after field 'triMask' [clang-diagnostic-reorder-ctor]
EventFiltering/macros/checkBCrangesSkimming.C:50:155: warning: field 'bcEvSel' will be initialized after field 'triMask' [clang-diagnostic-reorder-ctor]
EventFiltering/macros/checkBCrangesSkimming.C:162:30: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:224:21: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:252:30: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:268:17: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:410:29: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:450:74: warning: unused variable 'maxdeltaBCAO2D' [clang-diagnostic-unused-variable]
EventFiltering/macros/checkBCrangesSkimming.C:450:93: warning: unused variable 'maxdeltaBCEvSel' [clang-diagnostic-unused-variable]
EventFiltering/macros/checkBCrangesSkimming.C:452:23: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:460:32: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:476:19: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:560:21: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:619:9: warning: variable 'hTriggerEff' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCrangesSkimming.C:620:9: warning: variable 'hOriginalSinglesRatio' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCrangesSkimming.C:620:33: warning: variable 'hOriginalDoublesRatio' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCrangesSkimming.C:620:57: warning: variable 'hOriginalMultiplesRatio' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCrangesSkimming.C:621:9: warning: variable 'hSkimmedSinglesRatio' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCrangesSkimming.C:621:32: warning: variable 'hSkimmedDoublesRatio' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCrangesSkimming.C:621:55: warning: variable 'hSkimmedMultiplesRatio' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/checkBCrangesSkimming.C:623:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
EventFiltering/macros/checkBCrangesSkimming.C:628:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
EventFiltering/macros/checkBCrangesSkimming.C:631:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
EventFiltering/macros/checkBCrangesSkimming.C:634:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
EventFiltering/macros/checkBCrangesSkimming.C:638:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
EventFiltering/macros/checkBCrangesSkimming.C:641:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
EventFiltering/macros/checkBCrangesSkimming.C:644:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
EventFiltering/macros/checkBCrangesSkimming.C:682:29: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
```

#### `EventFiltering/macros/checkSkimming.C`

```text
EventFiltering/macros/checkSkimming.C:90:21: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkSkimming.C:127:19: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `EventFiltering/macros/getMenu.C`

```text
EventFiltering/macros/getMenu.C:72:20: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `EventFiltering/macros/selectivityPlot.C`

```text
EventFiltering/macros/selectivityPlot.C:48:21: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
EventFiltering/macros/selectivityPlot.C:81:9: warning: variable 'ci' is not initialized [cppcoreguidelines-init-variables]
EventFiltering/macros/selectivityPlot.C:82:11: warning: unused variable 'color' [clang-diagnostic-unused-variable]
EventFiltering/macros/selectivityPlot.C:82:11: warning: variable 'color' is not initialized [cppcoreguidelines-init-variables]
```

#### `EventFiltering/macros/uploadOTSobjects.C`

```text
EventFiltering/macros/uploadOTSobjects.C:91:7: warning: uninitialized record type: 'bci' [cppcoreguidelines-pro-type-member-init]
EventFiltering/macros/uploadOTSobjects.C:137:11: warning: Value stored to 'bcEnd' is never read [clang-analyzer-deadcode.DeadStores]
```

### PWGCF

#### `PWGCF/Core/CorrelationContainer.cxx`

```text
PWGCF/Core/CorrelationContainer.cxx:133:1: warning: constructor does not initialize these fields: mEventCount [cppcoreguidelines-pro-type-member-init]
PWGCF/Core/CorrelationContainer.cxx:208:34: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/Core/CorrelationContainer.cxx:633:7: warning: Value stored to 'mixedNormError' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/Core/CorrelationContainer.cxx:730:25: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/Core/CorrelationContainer.cxx:838:20: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/Core/CorrelationContainer.cxx:1012:14: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/Core/CorrelationContainer.cxx:1022:14: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/Core/CorrelationContainer.cxx:1432:23: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `PWGCF/Core/PairCuts.h`

```text
PWGCF/Core/PairCuts.h:171:10: warning: variable 'massD1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Core/PairCuts.h:171:18: warning: variable 'massD2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Core/PairCuts.h:171:26: warning: variable 'massM' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:57:8: warning: constructor does not initialize these fields: pdg, binningM, fqEvent, fqEventSampled, binConEvent, binConEventSampled [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx:61:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:60:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:188:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:96:8: warning: constructor does not initialize these fields: ccdb, fPhiCutExpPosHigh, fPhiCutExpPosLow, fPhiCutExpNegHigh, fPhiCutExpNegLow, funcCutEventsByMultPVvsV0A, funcCutEventsByMultPVvsT0C, funcCutEventsByMultPVvsV0A_anotherTrend [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:934:63: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:946:70: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:1160:7: warning: Value stored to 'magneticField' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:56:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:141:31: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:142:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:57:8: warning: constructor does not initialize these fields: ccdb, pdg [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:189:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:74:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:2330:7: warning: Value stored to 'centrality' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:2451:7: warning: Value stored to 'centrality' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:53:8: warning: constructor does not initialize these fields: ccdb, pdg [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:178:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:179:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:180:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:181:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:182:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:183:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:184:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:99:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:212:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:219:40: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1113:15: warning: variable 'idMethod' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:61:8: warning: constructor does not initialize these fields: pdgService, ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:421:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:422:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:56:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:151:31: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:152:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:56:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:141:31: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:142:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:460:8: warning: constructor does not initialize these fields: pdg, ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:1757:136: warning: parameter 'pdgCodeP' is unused [misc-unused-parameters]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:1757:165: warning: parameter 'pdgCodeM' is unused [misc-unused-parameters]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2009:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2018:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2030:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2039:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2051:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2060:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2094:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2361:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2369:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2380:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2388:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2399:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2407:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2426:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2434:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2457:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2465:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2488:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2496:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2515:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2523:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2534:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2542:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2553:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2561:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2665:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2860:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2871:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2885:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2896:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2910:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2921:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2937:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2954:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2971:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2995:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3010:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3028:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3043:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3061:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3076:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3096:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3105:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3117:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3126:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3138:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3147:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3161:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3174:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3190:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3203:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3219:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:3232:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:69:8: warning: constructor does not initialize these fields: ccdb, pdg [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:217:18: warning: member 'centAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:218:18: warning: member 'centAxis1Per' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:222:18: warning: member 'vzAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:223:18: warning: member 'chgAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:224:18: warning: member 'pTAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:225:18: warning: member 'etaAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:226:18: warning: member 'phiAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:227:18: warning: member 'etaBinAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:228:18: warning: member 'spBinAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:230:18: warning: member 'gapAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:236:18: warning: member 'sumAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:401:19: warning: casting (double + 0.5) to integer leads to incorrect rounding; consider using lround (#include <cmath>) instead [bugprone-incorrect-roundings]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1033:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1089:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1193:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1194:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1197:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1204:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1205:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1206:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1207:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1210:34: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1244:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1254:38: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1256:19: warning: variable 'binX' is not initialized [cppcoreguidelines-init-variables]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1256:25: warning: variable 'binY' is not initialized [cppcoreguidelines-init-variables]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1256:31: warning: variable 'binZ' is not initialized [cppcoreguidelines-init-variables]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1278:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1317:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1346:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1367:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1369:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1380:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1382:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:67:8: warning: constructor does not initialize these fields: ccdb, tofNsigmaCut, itsNsigmaCut, tpcNsigmaCut [cppcoreguidelines-pro-type-member-init]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:215:30: warning: Assigned value is garbage or undefined [clang-analyzer-core.uninitialized.Assign]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:216:32: warning: Assigned value is garbage or undefined [clang-analyzer-core.uninitialized.Assign]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:248:36: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:563:10: warning: variable 'isPion' is not initialized [cppcoreguidelines-init-variables]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:563:18: warning: variable 'isKaon' is not initialized [cppcoreguidelines-init-variables]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:563:26: warning: variable 'isProton' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Femto/Core/cascadeBuilder.h`

```text
PWGCF/Femto/Core/cascadeBuilder.h:177:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/Femto/Core/closePairRejection.h`

```text
PWGCF/Femto/Core/closePairRejection.h:197:16: warning: variable 'randomSeed' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Femto/Core/collisionBuilder.h`

```text
PWGCF/Femto/Core/collisionBuilder.h:173:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/Femto/Core/histManager.h`

```text
PWGCF/Femto/Core/histManager.h:37:8: warning: constructor does not initialize these fields: histtype [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/Femto/Core/kinkBuilder.h`

```text
PWGCF/Femto/Core/kinkBuilder.h:185:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/Femto/Core/trackBuilder.h`

```text
PWGCF/Femto/Core/trackBuilder.h:297:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/Femto/Core/tripletCleaner.h`

```text
PWGCF/Femto/Core/tripletCleaner.h:30:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/Femto/Core/tripletCleaner.h:66:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/Femto/Core/v0Builder.h`

```text
PWGCF/Femto/Core/v0Builder.h:185:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/Femto/Core/v0Builder.h:460:11: warning: variable 'mass' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Femto/Core/v0Builder.h:460:17: warning: variable 'massAnti' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Femto/Core/v0HistManager.h`

```text
PWGCF/Femto/Core/v0HistManager.h:561:15: warning: variable 'massLambda' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Femto/Core/v0HistManager.h:561:27: warning: variable 'massAntiLambda' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx`

```text
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:157:8: warning: constructor does not initialize these fields: mBBparamsDe, mRunNumber, mDbz, mCcdb [cppcoreguidelines-pro-type-member-init]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:649:11: warning: variable 'tpcNSigmaDe' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Femto/TableProducer/femtoProducer.cxx`

```text
PWGCF/Femto/TableProducer/femtoProducer.cxx:79:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/Femto3D/Core/femto3dPairTask.h`

```text
PWGCF/Femto3D/Core/femto3dPairTask.h:244:7: warning: declaration uses identifier '_PDG1', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Core/femto3dPairTask.h:244:18: warning: declaration uses identifier '_PDG2', which is a reserved identifier [bugprone-reserved-identifier]
```

#### `PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx`

```text
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx:16:10: error: 'PWGCF/Femto3D/DataModel/singletrackselector.h' file not found [clang-diagnostic-error]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx:18:1: warning: included header AnalysisTask.h is not used directly [misc-include-cleaner]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx:19:1: warning: included header Logger.h is not used directly [misc-include-cleaner]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx:29:8: warning: constructor does not initialize these fields: tableRow [cppcoreguidelines-pro-type-member-init]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx:32:13: warning: no header providing "o2::framework::InitContext" is directly included [misc-include-cleaner]
```

#### `PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx`

```text
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx:16:10: error: 'PWGCF/Femto3D/DataModel/singletrackselector.h' file not found [clang-diagnostic-error]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx:18:1: warning: included header AnalysisTask.h is not used directly [misc-include-cleaner]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx:19:1: warning: included header Logger.h is not used directly [misc-include-cleaner]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx:29:8: warning: constructor does not initialize these fields: tableRow [cppcoreguidelines-pro-type-member-init]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx:32:13: warning: no header providing "o2::framework::InitContext" is directly included [misc-include-cleaner]
```

#### `PWGCF/Femto3D/TableProducer/singleTrackSelector.cxx`

```text
PWGCF/Femto3D/TableProducer/singleTrackSelector.cxx:63:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/Femto3D/Tasks/PIDoptimization.cxx`

```text
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:62:41: warning: declaration uses identifier '_IRcut', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:63:37: warning: declaration uses identifier '_OccupancyCut', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:82:23: warning: declaration uses identifier '_PIDtrshld', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:264:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/Femto3D/Tasks/femto3dPairTask.cxx`

```text
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:54:8: warning: constructor does not initialize these fields: IsIdentical [cppcoreguidelines-pro-type-member-init]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:65:41: warning: declaration uses identifier '_IRcut', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:66:37: warning: declaration uses identifier '_OccupancyCut', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:85:23: warning: declaration uses identifier '_PIDtrshld_1', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:93:23: warning: declaration uses identifier '_PIDtrshld_2', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:123:30: warning: declaration uses identifier '_MEreductionFactor', which is a reserved identifier [bugprone-reserved-identifier]
```

#### `PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx`

```text
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:52:8: warning: constructor does not initialize these fields: IsIdentical [cppcoreguidelines-pro-type-member-init]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:63:41: warning: declaration uses identifier '_IRcut', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:64:37: warning: declaration uses identifier '_OccupancyCut', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:83:23: warning: declaration uses identifier '_PIDtrshld_1', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:91:23: warning: declaration uses identifier '_PIDtrshld_2', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:345:9: warning: variable 'trackPDG' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:345:19: warning: variable 'trackOrigin' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Femto3D/Tasks/femto3dQA.cxx`

```text
PWGCF/Femto3D/Tasks/femto3dQA.cxx:62:41: warning: declaration uses identifier '_IRcut', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:63:37: warning: declaration uses identifier '_OccupancyCut', which is a reserved identifier [bugprone-reserved-identifier]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:81:23: warning: declaration uses identifier '_PIDtrshld', which is a reserved identifier [bugprone-reserved-identifier]
```

#### `PWGCF/FemtoDream/Core/femtoDreamContainer.h`

```text
PWGCF/FemtoDream/Core/femtoDreamContainer.h:352:11: warning: variable 'femtoObs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamContainer.h:352:21: warning: variable 'femtoObsMC' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamContainer.h:413:11: warning: variable 'femtoObs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamContainer.h:413:21: warning: variable 'femtoObsMC' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamContainer.h:457:11: warning: variable 'femtoObs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamContainer.h:457:21: warning: variable 'femtoObsMC' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h`

```text
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:186:11: warning: variable 'femtoObsMC' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h`

```text
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:49:7: warning: constructor does not initialize these fields: deltaPhiMax, deltaEtaMax, magfield [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:284:13: warning: variable 'indexOfDaughterPart1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:284:35: warning: variable 'indexOfDaughterPart2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:362:13: warning: variable 'indexOfDaughter' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:441:13: warning: variable 'indexOfDaughterPart1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:441:35: warning: variable 'indexOfDaughterPart2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:520:16: warning: variable 'deta' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:520:22: warning: variable 'dphiAvg' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:520:31: warning: variable 'dphi_AT_PV' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:520:43: warning: variable 'dphi_AT_SpecificRadii' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:520:66: warning: variable 'daughterEta' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:520:79: warning: variable 'daughterPhi' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:596:16: warning: variable 'deta' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:596:22: warning: variable 'dphiAvg' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:596:31: warning: variable 'dphi_AT_PV' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:596:43: warning: variable 'dphi_AT_SpecificRadii' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:596:66: warning: variable 'daughterEta' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:596:79: warning: variable 'daughterPhi' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:673:13: warning: variable 'indexOfDaughter' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:956:11: warning: variable 'dphi' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoDream/Core/femtoDreamEventHisto.h`

```text
PWGCF/FemtoDream/Core/femtoDreamEventHisto.h:26:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/Core/femtoDreamObjectSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamObjectSelection.h:43:7: warning: constructor does not initialize these fields: mHistogramRegistry, mQAHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/Core/femtoDreamPairCleaner.h`

```text
PWGCF/FemtoDream/Core/femtoDreamPairCleaner.h:32:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h`

```text
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:43:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:399:11: warning: variable 'momentum' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoDream/Core/femtoDreamResoSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamResoSelection.h:69:11: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h:74:3: warning: constructor does not initialize these fields: nITSclsMin, nITSclsIbMin [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:71:8: warning: constructor does not initialize these fields: mRunNumber, mMagField, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:106:8: warning: constructor does not initialize these fields: mRunNumber, mMagField, ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:829:7: warning: uninitialized record type: 'cutContainer' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:112:8: warning: constructor does not initialize these fields: mRunNumber, mMagField, ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:1103:7: warning: uninitialized record type: 'cutContainer' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:44:8: warning: constructor does not initialize these fields: massProton, massPion, massKaon, massLambda, massCompetingBach [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:164:17: warning: variable 'invMassCompetingCasc' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:46:8: warning: constructor does not initialize these fields: massProton, massPion [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:154:17: warning: variable 'invMassCompetingV0' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:63:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:337:5: warning: uninitialized record type: 'nsigma' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:59:8: warning: constructor does not initialize these fields: random [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:53:8: warning: constructor does not initialize these fields: random [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h`

```text
PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h:124:42: warning: variable 'obs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h:188:36: warning: variable 'obs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h:226:46: warning: variable 'obs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h:266:11: warning: variable 'input' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h:306:16: warning: variable 'signOffset' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:58:7: warning: constructor does not initialize these fields: mPhiLow, mPhiHigh, deltaEta, deltaPhi [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:200:11: warning: variable 'femtoObs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:200:21: warning: variable 'femtoObsMC' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:58:7: warning: constructor does not initialize these fields: mPhiLow, mPhiHigh, deltaEta, deltaPhi [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:234:11: warning: variable 'femtoObs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:234:21: warning: variable 'femtoObsMC' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:120:48: warning: variable 'obs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:184:42: warning: variable 'obs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:223:11: warning: variable 'input' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:263:16: warning: variable 'signOffset' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:58:7: warning: constructor does not initialize these fields: chosenRadii, cutDeltaPhiStarMax, cutDeltaPhiStarMin, cutDeltaEtaMax, cutDeltaEtaMin, magfield, cutPhiInvMassLow, cutPhiInvMassHigh [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseEfficiencyCalculator.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseEfficiencyCalculator.h:171:31: warning: member 'ccdb' of type 'o2::ccdb::BasicCCDBManager &' is a reference [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseEfficiencyCorrection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseEfficiencyCorrection.h:294:31: warning: member 'ccdb' of type 'o2::ccdb::BasicCCDBManager &' is a reference [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseEventHisto.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseEventHisto.h:27:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:210:11: warning: variable 'femtoObs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:210:21: warning: variable 'femtoObsMC' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h:45:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h:35:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:51:7: warning: constructor does not initialize these fields: fbinctn, fbinctd [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:108:19: warning: unused local variable 'histTitle' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:117:21: warning: unused local variable 'histTitlekT' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:195:9: warning: variable 'multbinval' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:307:5: warning: uninitialized record type: 'kYlm' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:43:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:512:17: warning: unused local variable 'tempFitVarName' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:566:17: warning: unused local variable 'tempFitVarName' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:62:7: warning: constructor does not initialize these fields: fbinctn, fbinctd [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:107:17: warning: unused local variable 'folderName' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:180:5: warning: uninitialized record type: 'kYlm' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:38:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:167:12: warning: variable 'ctheta' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:167:20: warning: variable 'phi' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:182:12: warning: variable 'lpol' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:25:1: warning: included header PIDResponseITS.h is not used directly [misc-include-cleaner]
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:78:3: warning: constructor does not initialize these fields: nTPCsFracMaxSel, nITSclsMin, nITSclsIbMin [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx:78:8: warning: constructor does not initialize these fields: mRunNumber, mMagField, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:73:8: warning: constructor does not initialize these fields: mRunNumber, mMagField, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:129:8: warning: constructor does not initialize these fields: mMagField, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:89:8: warning: constructor does not initialize these fields: mRunNumber, mMagField, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:54:8: warning: constructor does not initialize these fields: vPIDPartOne [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:46:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx:58:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:65:8: warning: constructor does not initialize these fields: pdgMC, ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:414:15: warning: variable 'posChildTPC' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:414:28: warning: variable 'negChildTPC' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:414:41: warning: variable 'bachelorTPC' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:414:54: warning: variable 'posChildTOF' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:414:67: warning: variable 'negChildTOF' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:414:80: warning: variable 'bachelorTOF' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:438:15: warning: variable 'posChildTPCExt' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:438:31: warning: variable 'negChildTPCExt' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:438:47: warning: variable 'bachelorTPCExt' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:438:63: warning: variable 'posChildTOFExt' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:438:79: warning: variable 'negChildTOFExt' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:438:95: warning: variable 'bachelorTOFExt' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:481:15: warning: variable 'posChildTPC' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:481:28: warning: variable 'negChildTPC' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:481:41: warning: variable 'bachelorTPC' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:481:54: warning: variable 'posChildTOF' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:481:67: warning: variable 'negChildTOF' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:481:80: warning: variable 'bachelorTOF' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:91:8: warning: constructor does not initialize these fields: pdgMC, vPIDTrack [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:920:11: warning: variable 'tpcNSigmaPr' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:920:24: warning: variable 'tofNSigmaPr' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:920:37: warning: variable 'tpcNSigmaPi' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:920:50: warning: variable 'tofNSigmaPi' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:920:63: warning: variable 'tpcNSigmaKa' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:920:76: warning: variable 'tofNSigmaKa' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:70:8: warning: constructor does not initialize these fields: pdg, vPIDTrack, vPIDNucleus [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:633:7: warning: Value stored to 'fillQA' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:666:7: warning: Value stored to 'fillQA' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackPhi.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackPhi.cxx:71:8: warning: constructor does not initialize these fields: pdgMC [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:65:8: warning: constructor does not initialize these fields: vPIDPartOne, vPIDPartTwo [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:73:8: warning: constructor does not initialize these fields: pdg, vPIDPartOne, vPIDPartTwo, randgen [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:532:14: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:740:14: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx:73:8: warning: constructor does not initialize these fields: pdgMC, vPIDPartOne, vPIDPartTwo [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:72:8: warning: constructor does not initialize these fields: pdg, vPIDPartOne, vPIDPartTwo [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:49:8: warning: constructor does not initialize these fields: vPIDPartOne, vPIDPartTwo [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:72:8: warning: constructor does not initialize these fields: pdg, vPIDPartOne, vPIDPartTwo, randgen [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:330:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:517:18: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:556:18: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:709:16: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:884:16: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:902:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:921:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:79:8: warning: constructor does not initialize these fields: pdg, vPIDPartOne, vPIDPartTwo, randgen [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:476:156: warning: no header providing "std::nullopt" is directly included [misc-include-cleaner]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:667:16: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:707:16: warning: variable 'kv' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:910:16: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:1040:14: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:1074:14: warning: variable 'kv' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:1364:14: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:72:8: warning: constructor does not initialize these fields: pdgMC, ccdb, randgen [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:778:16: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:1166:18: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:1508:18: warning: variable 'rand' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx:66:8: warning: constructor does not initialize these fields: pdg, pdgMC [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldContainer.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:56:7: warning: constructor does not initialize these fields: mPhiLow, mPhiHigh [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:126:11: warning: variable 'femtoObs' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:48:7: warning: constructor does not initialize these fields: deltaPhiMax, deltaEtaMax, magfield [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldEventHisto.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldEventHisto.h:27:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:43:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPairCleaner.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPairCleaner.h:35:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldParticleHisto.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldParticleHisto.h:39:7: warning: constructor does not initialize these fields: mHistogramRegistry [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:60:7: warning: constructor does not initialize these fields: mPhiLow, mPhiHigh [cppcoreguidelines-pro-type-member-init]
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:130:11: warning: variable 'femtoObs' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:75:3: warning: constructor does not initialize these fields: nITSclsMin, nITSclsIbMin [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldUtils.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldUtils.h:51:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:19:1: warning: included header LFStrangenessTables.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:21:1: warning: included header trackUtilities.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:30:1: warning: included header ASoAHelpers.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:35:1: warning: included header Track.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:37:1: warning: included header Vector4D.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:38:1: warning: included header TMath.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:61:3: warning: no header providing "o2::framework::Produces" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:63:17: error: no member named 'FemtoWorldDebugParticles' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:65:3: warning: no header providing "o2::framework::Configurable" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:77:60: warning: no header providing "kINT7" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:81:21: warning: no header providing "std::vector" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:94:103: warning: no header providing "o2::track::PID" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:96:48: warning: no header providing "o2::framework::OutputObjHandlingPolicy" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:100:3: warning: no header providing "o2::framework::Service" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:102:13: warning: no header providing "o2::framework::InitContext" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:107:97: warning: no header providing "o2::analysis::femtoWorld::femtoWorldSelection::kEqual" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:108:97: warning: no header providing "o2::analysis::femtoWorld::femtoWorldSelection::kLowerLimit" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:109:96: warning: no header providing "o2::analysis::femtoWorld::femtoWorldSelection::kAbsUpperLimit" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:115:104: warning: no header providing "o2::analysis::femtoWorld::femtoWorldSelection::kUpperLimit" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:132:29: warning: no header providing "std::chrono::duration_cast" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:132:56: warning: no header providing "std::chrono::milliseconds" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:132:83: warning: no header providing "std::chrono::system_clock" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:137:31: warning: no header providing "uint64_t" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:176:9: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:183:5: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:196:7: error: no matching function for call to object of type 'Produces<aod::FemtoWorldParticles>' (aka 'Produces<Table<Hash<"FemtoWorldParticles"_h>, Hash<"FEMTOWORLDPARTS/0"_h>, Hash<"AOD"_h>>>') [clang-diagnostic-error]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:116:8: warning: constructor does not initialize these fields: o2PhysicsTrackSelection, mRunNumber, mMagField, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:22:1: warning: included header trackUtilities.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:31:1: warning: included header ASoAHelpers.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:36:1: warning: included header Track.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:38:1: warning: included header Vector4D.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:39:1: warning: included header TMath.h is not used directly [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:70:8: warning: no header providing "size_t" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:81:3: warning: no header providing "o2::framework::Produces" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:83:17: error: no member named 'FemtoWorldDebugParticles' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:85:3: warning: no header providing "o2::framework::Configurable" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:98:60: warning: no header providing "kINT7" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:107:21: warning: no header providing "std::vector" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:122:111: warning: no header providing "o2::track::PID" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:137:48: warning: no header providing "o2::framework::OutputObjHandlingPolicy" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:141:3: warning: no header providing "o2::framework::Service" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:143:13: warning: no header providing "o2::framework::InitContext" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:151:92: warning: no header providing "o2::analysis::femtoWorld::femtoWorldSelection::kEqual" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:152:94: warning: no header providing "o2::analysis::femtoWorld::femtoWorldSelection::kLowerLimit" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:153:106: warning: no header providing "o2::analysis::femtoWorld::femtoWorldSelection::kUpperLimit" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:157:131: warning: no header providing "o2::analysis::femtoWorld::femtoWorldSelection::kAbsUpperLimit" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:159:136: warning: no header providing "o2::analysis::femtoWorld::femtoWorldSelection::kAbsLowerLimit" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:183:29: warning: no header providing "std::chrono::duration_cast" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:183:56: warning: no header providing "std::chrono::milliseconds" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:183:83: warning: no header providing "std::chrono::system_clock" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:188:31: warning: no header providing "uint64_t" is directly included [misc-include-cleaner]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:220:9: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:232:7: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:234:7: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:261:11: error: no matching function for call to object of type 'Produces<aod::FemtoWorldParticles>' (aka 'Produces<Table<Hash<"FemtoWorldParticles"_h>, Hash<"FEMTOWORLDPARTS/0"_h>, Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:268:11: error: no matching function for call to object of type 'Produces<aod::FemtoWorldParticles>' (aka 'Produces<Table<Hash<"FemtoWorldParticles"_h>, Hash<"FEMTOWORLDPARTS/0"_h>, Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:271:11: error: no matching function for call to object of type 'Produces<aod::FemtoWorldParticles>' (aka 'Produces<Table<Hash<"FemtoWorldParticles"_h>, Hash<"FEMTOWORLDPARTS/0"_h>, Hash<"AOD"_h>>>') [clang-diagnostic-error]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx:57:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx:55:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/Flow/TableProducer/zdcQVectors.cxx`

```text
PWGCF/Flow/TableProducer/zdcQVectors.cxx:104:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:454:10: warning: variable 'selected' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:639:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:641:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:642:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:644:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:648:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:661:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:667:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:691:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:1113:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:1114:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/Flow/Tasks/flowAnalysisGF.cxx`

```text
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:97:8: warning: constructor does not initialize these fields: ccdb, fPtAxis [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:706:11: warning: variable 'centrality' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/flowEsePHe3.cxx`

```text
PWGCF/Flow/Tasks/flowEsePHe3.cxx:323:8: warning: constructor does not initialize these fields: poiTar, poiRef, detId, refAId, refBId, detInd, refAInd, refBInd [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:1099:51: warning: both sides of operator are equivalent [misc-redundant-expression]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:1100:53: warning: both sides of operator are equivalent [misc-redundant-expression]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:1101:53: warning: both sides of operator are equivalent [misc-redundant-expression]
```

#### `PWGCF/Flow/Tasks/flowEseTask.cxx`

```text
PWGCF/Flow/Tasks/flowEseTask.cxx:69:8: warning: constructor does not initialize these fields: ccdb, detId, refAId, refBId, qvecDetInd, qvecRefAInd, qvecRefBInd, centrality, angle, psi, relphi [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/Flow/Tasks/flowEventPlane.cxx`

```text
PWGCF/Flow/Tasks/flowEventPlane.cxx:138:8: warning: constructor does not initialize these fields: ccdbService, CorrectionHistContainer [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowEventPlane.cxx:211:15: warning: member 'zdcDenThrs' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/Flow/Tasks/flowEventPlane.cxx:383:47: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowEventPlane.cxx:384:47: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowEventPlane.cxx:425:72: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowEventPlane.cxx:427:74: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/Flow/Tasks/flowGfwEse.cxx`

```text
PWGCF/Flow/Tasks/flowGfwEse.cxx:108:8: warning: constructor does not initialize these fields: ccdb, fSecondAxis, hFindPtBin, funcV2, funcV3, funcV4 [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowGfwEse.cxx:177:10: warning: constructor does not initialize these fields: mAcceptance [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowGfwEse.cxx:264:21: warning: member 'shapesel' of type 'const std::string' (aka 'const basic_string<char>') is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx`

```text
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:102:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:747:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:747:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:763:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:763:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/flowGfwTask.cxx`

```text
PWGCF/Flow/Tasks/flowGfwTask.cxx:76:8: warning: constructor does not initialize these fields: ccdb, fPtAxis [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowGfwTask.cxx:652:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowGfwTask.cxx:652:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowGfwTask.cxx:667:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowGfwTask.cxx:667:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowGfwTask.cxx:683:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowGfwTask.cxx:683:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/flowMc.cxx`

```text
PWGCF/Flow/Tasks/flowMc.cxx:69:8: warning: constructor does not initialize these fields: hFindPtBin, funcV2, funcV3, funcV4, ccdb, fPtAxis [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowMc.cxx:369:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowMc.cxx:369:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/flowPbpbPikp.cxx`

```text
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:84:8: warning: constructor does not initialize these fields: ccdb, fPtAxis, hFindPtBin, funcV2, funcV3, funcV4 [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:480:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:566:10: warning: variable 'isPion' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:566:18: warning: variable 'isKaon' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:566:26: warning: variable 'isProton' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:607:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:607:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:630:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:630:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:759:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:915:9: warning: variable 'pidIndex' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/flowPidCme.cxx`

```text
PWGCF/Flow/Tasks/flowPidCme.cxx:283:5: warning: uninitialized record type: 'nSigmaToUse' [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowPidCme.cxx:495:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowPidCme.cxx:922:12: warning: variable 'pidFlag' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPidCme.cxx:1231:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowPidCme.cxx:1249:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowPidCme.cxx:1265:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowPidCme.cxx:1281:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowPidCme.cxx:1297:17: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowPidCme.cxx:1980:8: warning: constructor does not initialize these fields: ccdb, mult1, mult2, mult3, detId, refAId, refBId [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/Flow/Tasks/flowPtEfficiency.cxx`

```text
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:68:8: warning: constructor does not initialize these fields: ccdb, fPtAxis [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:277:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:277:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:292:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:292:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/flowQa.cxx`

```text
PWGCF/Flow/Tasks/flowQa.cxx:69:8: warning: constructor does not initialize these fields: ccdb, fPtAxis, gCurrentHadronicRate, hFindPtBin, funcV2, funcV3, funcV4 [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowQa.cxx:408:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowQa.cxx:408:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowQa.cxx:423:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowQa.cxx:423:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowQa.cxx:575:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowQa.cxx:658:11: warning: variable 'cent' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/flowRunbyRun.cxx`

```text
PWGCF/Flow/Tasks/flowRunbyRun.cxx:73:8: warning: constructor does not initialize these fields: ccdb, fPtAxis, gCurrentHadronicRate [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:283:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:283:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:298:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:298:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/flowSP.cxx`

```text
PWGCF/Flow/Tasks/flowSP.cxx:75:8: warning: constructor does not initialize these fields: ccdb, pdg [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowSP.cxx:794:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:795:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:796:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:821:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:822:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:823:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:835:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:836:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:837:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:856:13: warning: variable 'binx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowSP.cxx:857:13: warning: variable 'biny' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowSP.cxx:1260:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowSP.cxx:1365:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:1366:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:1367:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:1502:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowSP.cxx:1658:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:1659:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:1660:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/flowSP.cxx:1777:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowSP.cxx:1878:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/Flow/Tasks/flowSP.cxx:1900:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/Flow/Tasks/flowTask.cxx`

```text
PWGCF/Flow/Tasks/flowTask.cxx:83:8: warning: constructor does not initialize these fields: ccdb, fPtAxis, gCurrentHadronicRate, hFindPtBin, funcV2, funcV3, funcV4 [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/flowTask.cxx:648:42: warning: The left operand of '<' is a garbage value due to array index out of bounds [clang-analyzer-core.UndefinedBinaryOperatorResult]
PWGCF/Flow/Tasks/flowTask.cxx:648:80: warning: The left operand of '<' is a garbage value due to array index out of bounds [clang-analyzer-core.UndefinedBinaryOperatorResult]
PWGCF/Flow/Tasks/flowTask.cxx:746:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowTask.cxx:746:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowTask.cxx:763:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowTask.cxx:763:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowTask.cxx:780:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowTask.cxx:780:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowTask.cxx:800:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowTask.cxx:800:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/flowTask.cxx:1064:9: warning: Branch condition evaluates to a garbage value [clang-analyzer-core.uninitialized.Branch]
PWGCF/Flow/Tasks/flowTask.cxx:1120:11: warning: variable 'cent' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/flowZdcEnergy.cxx`

```text
PWGCF/Flow/Tasks/flowZdcEnergy.cxx:47:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/Flow/Tasks/flowZdcTask.cxx`

```text
PWGCF/Flow/Tasks/flowZdcTask.cxx:57:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/Flow/Tasks/pidFlowPtCorr.cxx`

```text
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:61:1: warning: included header RtypesCore.h is not used directly [misc-include-cleaner]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:78:8: warning: constructor does not initialize these fields: ccdb, hFindPtBin, funcV2, funcV3, funcV4 [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:81:25: warning: no header providing "std::size_t" is directly included [misc-include-cleaner]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:557:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1026:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1026:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1053:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1053:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1145:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1145:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1192:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1192:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1212:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1212:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1258:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1258:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1271:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1271:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/Flow/Tasks/resonancesGfwFlow.cxx`

```text
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:124:8: warning: constructor does not initialize these fields: ccdb, resoCutVals, resoSwitchVals, tofNsigmaCut, itsNsigmaCut, tpcNsigmaCut, fPtAxis, fPhiMassAxis, fK0MassAxis, fLambdaMassAxis, hFindPtBin, funcV2, funcV3, funcV4 [cppcoreguidelines-pro-type-member-init]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:501:9: warning: variable 'nPtMassBins' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:580:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:580:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:595:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:595:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:613:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:613:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:613:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:613:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:613:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:613:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:613:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:717:10: warning: variable 'isPion' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:717:18: warning: variable 'isKaon' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:717:26: warning: variable 'isProton' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:874:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/GenericFramework/Core/BootstrapProfile.cxx`

```text
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:59:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:61:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:62:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:74:3: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:86:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:93:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:100:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:111:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:118:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:130:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:131:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:131:44: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:136:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:138:9: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:141:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:141:63: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:165:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:166:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:167:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:213:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:215:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:218:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:218:61: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:226:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:228:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:236:3: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:237:3: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/GenericFramework/Core/BootstrapProfile.h`

```text
PWGCF/GenericFramework/Core/BootstrapProfile.h:31:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/GenericFramework/Core/BootstrapProfile.h:39:12: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/GenericFramework/Core/BootstrapProfile.h:50:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/BootstrapProfile.h:52:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/GenericFramework/Core/FlowContainer.cxx`

```text
PWGCF/GenericFramework/Core/FlowContainer.cxx:250:10: warning: Null pointer passed to 1st parameter expecting 'nonnull' [clang-analyzer-core.NonNullParamChecker]
PWGCF/GenericFramework/Core/FlowContainer.cxx:254:5: warning: Value of 'errno' was not checked and may be overwritten by function 'printf' [clang-analyzer-unix.Errno]
PWGCF/GenericFramework/Core/FlowContainer.cxx:254:5: warning: Opened stream never closed. Potential resource leak [clang-analyzer-unix.Stream]
PWGCF/GenericFramework/Core/FlowContainer.cxx:258:19: warning: Value of 'errno' was not checked and may be overwritten by function 'fscanf' [clang-analyzer-unix.Errno]
PWGCF/GenericFramework/Core/FlowContainer.cxx:258:19: warning: File position of the stream might be 'indeterminate' after a failed operation. Can cause undefined behavior [clang-analyzer-unix.Stream]
PWGCF/GenericFramework/Core/FlowContainer.cxx:258:19: warning: Read function called when stream is in EOF state. Function has no effect [clang-analyzer-unix.Stream]
PWGCF/GenericFramework/Core/FlowContainer.cxx:409:23: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
PWGCF/GenericFramework/Core/FlowContainer.cxx:513:9: warning: variable 'corrN2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:522:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:688:9: warning: variable 'corrN2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:688:18: warning: variable 'corrN4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:704:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:777:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:791:9: warning: variable 'corrN2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:791:18: warning: variable 'corrN4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:791:27: warning: variable 'corrN6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:809:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:827:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:841:9: warning: variable 'corrN2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:841:18: warning: variable 'corrN4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:841:27: warning: variable 'corrN6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:841:36: warning: variable 'corrN8' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/FlowContainer.cxx:863:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:881:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:940:10: warning: Potential leak of memory pointed to by 'l_bins' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:1246:10: warning: Potential leak of memory pointed to by 'retBins' [clang-analyzer-cplusplus.NewDeleteLeaks]
```

#### `PWGCF/GenericFramework/Core/FlowContainer.h`

```text
PWGCF/GenericFramework/Core/FlowContainer.h:39:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/GenericFramework/Core/FlowPtContainer.cxx`

```text
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:1748:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:1749:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:1753:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:1762:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:1780:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:1790:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:1794:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/GenericFramework/Core/FlowPtContainer.h`

```text
PWGCF/GenericFramework/Core/FlowPtContainer.h:50:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/GenericFramework/Core/GFW.cxx`

```text
PWGCF/GenericFramework/Core/GFW.cxx:269:7: warning: variable 'ptInd' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/GenericFramework/Core/GFWWeights.cxx`

```text
PWGCF/GenericFramework/Core/GFWWeights.cxx:99:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:100:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:123:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:127:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:149:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:164:14: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
PWGCF/GenericFramework/Core/GFWWeights.cxx:176:14: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
PWGCF/GenericFramework/Core/GFWWeights.cxx:205:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:206:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:218:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:219:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:220:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:229:9: warning: variable 'h1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Core/GFWWeights.cxx:235:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:245:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:261:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:262:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:287:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:288:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:295:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:309:5: warning: Opened stream never closed. Potential resource leak [clang-analyzer-unix.Stream]
PWGCF/GenericFramework/Core/GFWWeights.cxx:329:19: warning: Value of 'errno' was not checked and may be overwritten by function 'fscanf' [clang-analyzer-unix.Errno]
PWGCF/GenericFramework/Core/GFWWeights.cxx:337:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:338:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:361:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:362:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:364:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:377:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:379:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:402:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:428:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:430:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:431:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:433:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:434:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:437:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:465:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:467:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:468:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:470:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:479:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:480:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:509:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeights.cxx:511:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/GenericFramework/Core/GFWWeights.h`

```text
PWGCF/GenericFramework/Core/GFWWeights.h:34:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/GenericFramework/Core/GFWWeightsList.cxx`

```text
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:67:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:82:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:124:9: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:144:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:196:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:208:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:209:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:211:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/GenericFramework/Core/GFWWeightsList.h`

```text
PWGCF/GenericFramework/Core/GFWWeightsList.h:39:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/GenericFramework/Core/ProfileSubset.h`

```text
PWGCF/GenericFramework/Core/ProfileSubset.h:28:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:144:8: warning: constructor does not initialize these fields: ccdb, resoCutVals, resoSwitchVals, tofNsigmaCut, itsNsigmaCut, tpcNsigmaCut, fPtAxis, hFindPtBin, funcV2, funcV3, funcV4 [cppcoreguidelines-pro-type-member-init]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:483:40: warning: The left operand of '<' is a garbage value due to array index out of bounds [clang-analyzer-core.UndefinedBinaryOperatorResult]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:483:78: warning: The left operand of '<' is a garbage value due to array index out of bounds [clang-analyzer-core.UndefinedBinaryOperatorResult]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:999:10: warning: variable 'isPion' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:999:18: warning: variable 'isKaon' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:999:26: warning: variable 'isProton' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:1175:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:110:8: warning: constructor does not initialize these fields: ccdb, fSecondAxis, hFindPtBin, funcV2, funcV3, funcV4 [cppcoreguidelines-pro-type-member-init]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:191:10: warning: constructor does not initialize these fields: mAcceptance [cppcoreguidelines-pro-type-member-init]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:356:40: warning: The left operand of '<' is a garbage value due to array index out of bounds [clang-analyzer-core.UndefinedBinaryOperatorResult]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:356:78: warning: The left operand of '<' is a garbage value due to array index out of bounds [clang-analyzer-core.UndefinedBinaryOperatorResult]
```

#### `PWGCF/GenericFramework/Tasks/flowGfwV02.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:106:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:197:10: warning: constructor does not initialize these fields: mAcceptance [cppcoreguidelines-pro-type-member-init]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:249:10: warning: constructor does not initialize these fields: tofNsigmaCut, itsNsigmaCut, tpcNsigmaCut [cppcoreguidelines-pro-type-member-init]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:297:39: warning: Assigned value is garbage or undefined [clang-analyzer-core.uninitialized.Assign]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:561:10: warning: variable 'isPion' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:561:18: warning: variable 'isKaon' is not initialized [cppcoreguidelines-init-variables]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:561:26: warning: variable 'isProton' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/JCorran/Core/FlowJHistManager.cxx`

```text
PWGCF/JCorran/Core/FlowJHistManager.cxx:149:71: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGCF/JCorran/Core/FlowJHistManager.h`

```text
PWGCF/JCorran/Core/FlowJHistManager.h:99:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/JCorran/Core/FlowJHistManager.h:172:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx`

```text
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:82:10: warning: variable 'correlationNum' is not initialized [cppcoreguidelines-init-variables]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:83:10: warning: variable 'weightCorrelationNum' is not initialized [cppcoreguidelines-init-variables]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:84:10: warning: variable 'correlationDenom' is not initialized [cppcoreguidelines-init-variables]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:85:10: warning: variable 'weightCorrelationDenom' is not initialized [cppcoreguidelines-init-variables]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:123:5: warning: Value stored to 'correlationNum' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:124:5: warning: Value stored to 'weightCorrelationNum' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:125:5: warning: Value stored to 'correlationDenom' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:126:5: warning: Value stored to 'weightCorrelationDenom' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:267:3: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/JCorran/Core/FlowJSPCAnalysis.h`

```text
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:36:7: warning: constructor does not initialize these fields: qvecs, fHarmosArray, fCorrelDenoms [cppcoreguidelines-pro-type-member-init]
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:93:13: warning: member 'mNqHarmos' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:94:13: warning: member 'mNqPowers' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGCF/JCorran/Core/JFFlucAnalysis.cxx`

```text
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:24:1: warning: constructor does not initialize these fields: ph1, pht, phs [cppcoreguidelines-pro-type-member-init]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:38:1: warning: constructor does not initialize these fields: ph1, pht, phs [cppcoreguidelines-pro-type-member-init]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:52:1: warning: constructor does not initialize these fields: ph1, pht, phs [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/JCorran/Core/JFFlucAnalysis.h`

```text
PWGCF/JCorran/Core/JFFlucAnalysis.h:40:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/JCorran/Core/JFFlucAnalysisO2Hist.h`

```text
PWGCF/JCorran/Core/JFFlucAnalysisO2Hist.h:30:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/JCorran/Tasks/flowJNUACreation.cxx`

```text
PWGCF/JCorran/Tasks/flowJNUACreation.cxx:53:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/JCorran/Tasks/flowJNUACreation.cxx:113:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/JCorran/Tasks/flowJSPCAnalysis.cxx`

```text
PWGCF/JCorran/Tasks/flowJSPCAnalysis.cxx:65:8: warning: constructor does not initialize these fields: multCutFormulaParamIndex [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx`

```text
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:45:8: warning: constructor does not initialize these fields: DetId, RefAId, RefBId, centrality [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx`

```text
PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx:63:8: warning: constructor does not initialize these fields: ccdb, detId, refAId, refBId, harmInd, cent [cppcoreguidelines-pro-type-member-init]
PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx:170:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx`

```text
PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx:56:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx:801:11: warning: variable 'centrality' is not initialized [cppcoreguidelines-init-variables]
PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx:818:11: warning: variable 'centrality' is not initialized [cppcoreguidelines-init-variables]
PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx:838:11: warning: variable 'centrality' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx`

```text
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:50:8: warning: constructor does not initialize these fields: multCutFormulaParamIndex, pcf, pcf2Prong [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx`

```text
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:52:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:201:20: warning: an assignment within an 'if' condition is bug-prone [bugprone-assignment-in-if-condition]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:216:23: warning: an assignment within an 'if' condition is bug-prone [bugprone-assignment-in-if-condition]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:232:13: warning: variable 'phiWeight' is not initialized [cppcoreguidelines-init-variables]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:232:24: warning: variable 'effWeight' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h`

```text
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:20:1: warning: included header string is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:21:1: warning: included header vector is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:24:10: error: expected class name [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:26:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:27:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:28:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:29:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:30:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:31:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:32:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:33:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:34:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:35:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:36:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:37:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:38:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:39:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:40:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:41:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:42:3: error: no template named 'Configurable' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h:43:3: error: no template named 'Configurable' [clang-diagnostic-error]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h`

```text
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:19:1: warning: included header vector is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:41:1: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:42:11: error: use of undeclared identifier 'TList' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:43:28: error: use of undeclared identifier 'OutputObjHandlingPolicy' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:44:28: error: use of undeclared identifier 'OutputObjSourceType' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:45:1: error: unknown type name 'TProfile' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:45:22: warning: no header providing "NULL" is directly included [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:46:1: error: unknown type name 'TObjArray' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:50:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:51:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:56:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:58:3: error: unknown type name 'int64_t' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:58:20: error: use of undeclared identifier 'eRunTime_N' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:69:17: error: use of undeclared identifier 'eProcess_N' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:70:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:73:3: error: unknown type name 'TArrayI' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:77:3: error: unknown type name 'TStopwatch' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:77:22: error: use of undeclared identifier 'eTimer_N' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:81:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:82:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:84:31: error: use of undeclared identifier 'eAsFunctionOf_N' [clang-diagnostic-error]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-Enums.h`

```text
PWGCF/MultiparticleCorrelations/Core/MuPa-Enums.h:90:32: error: use of undeclared identifier 'kBlack' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Enums.h:91:36: error: use of undeclared identifier 'kGray' [clang-diagnostic-error]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h`

```text
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:21:1: warning: included header vector is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:38:7: error: use of undeclared identifier 'tc' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:39:5: error: use of undeclared identifier 'StartFunction' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:43:3: error: unknown type name 'TList' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:43:21: error: unknown type name 'TList' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:45:3: error: use of undeclared identifier 'fBaseList' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:48:3: error: use of undeclared identifier 'fBasePro' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:48:18: error: unknown type name 'TProfile' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:50:3: error: use of undeclared identifier 'fBasePro' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:51:3: error: use of undeclared identifier 'fBasePro' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:51:26: error: use of undeclared identifier 'eColor' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:52:3: error: use of undeclared identifier 'fBasePro' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:52:26: error: use of undeclared identifier 'eFillColor' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:57:7: error: use of undeclared identifier 'tc' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:60:5: error: use of undeclared identifier 'fBasePro' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:60:39: error: use of undeclared identifier 'eTaskIsConfiguredFromJson' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:60:66: error: use of undeclared identifier 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:60:116: error: use of undeclared identifier 'tc' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:62:5: error: use of undeclared identifier 'fBasePro' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:62:39: error: use of undeclared identifier 'eTaskName' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:3488:32: warning: no header providing "NULL" is directly included [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:4662:7: warning: variable 'nBins_x_CorrelationsVsInteractionRateVs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:4663:10: warning: variable 'min_x_CorrelationsVsInteractionRateVs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:4664:10: warning: variable 'max_x_CorrelationsVsInteractionRateVs' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:5805:9: warning: variable 'dim1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:5808:9: warning: variable 'dim3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:5809:9: warning: variable 'dim4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:5849:11: warning: variable 'dim2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:5852:11: warning: variable 'dim4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:5853:11: warning: variable 'dim5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:7173:9: warning: variable 'nMult' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:7234:14: warning: variable 'Psi1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:7235:14: warning: variable 'Psi2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:7236:14: warning: variable 'Psi3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:7248:12: warning: variable 'dPt_min' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:7249:12: warning: variable 'dPt_max' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:7250:12: warning: variable 'dEta_min' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:7251:12: warning: variable 'dEta_max' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:8657:5: warning: no header providing "int64_t" is directly included [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:8657:13: warning: variable 'startOfRun' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:8658:13: warning: variable 'endOfRun' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:8961:20: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:8977:20: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:10696:20: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:10713:20: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:11921:14: warning: variable 'nestedLoopValue' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:11990:14: warning: variable 'nestedLoopValue' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:12061:14: warning: variable 'nestedLoopValue' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:12134:14: warning: variable 'nestedLoopValue' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:12411:18: warning: variable 'nestedLoopValue' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:12659:20: warning: variable 'nestedLoopValue' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:12951:20: warning: variable 'nestedLoopValue' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13603:7: warning: variable 'nParticles' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13614:12: warning: variable 'dPhi1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13615:12: warning: variable 'dW1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13620:14: warning: variable 'dPhi2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13621:14: warning: variable 'dW2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13674:12: warning: variable 'dPhi1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13675:12: warning: variable 'dW1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13680:14: warning: variable 'dPhi2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13681:14: warning: variable 'dW2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13686:16: warning: variable 'dPhi3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13687:16: warning: variable 'dW3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13692:18: warning: variable 'dPhi4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13693:18: warning: variable 'dW4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13739:12: warning: variable 'dPhi1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13740:12: warning: variable 'dW1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13745:14: warning: variable 'dPhi2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13746:14: warning: variable 'dW2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13751:16: warning: variable 'dPhi3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13752:16: warning: variable 'dW3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13757:18: warning: variable 'dPhi4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13758:18: warning: variable 'dW4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13763:20: warning: variable 'dPhi5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13764:20: warning: variable 'dW5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13769:22: warning: variable 'dPhi6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13770:22: warning: variable 'dW6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13818:12: warning: variable 'dPhi1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13819:12: warning: variable 'dW1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13824:14: warning: variable 'dPhi2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13825:14: warning: variable 'dW2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13830:16: warning: variable 'dPhi3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13831:16: warning: variable 'dW3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13836:18: warning: variable 'dPhi4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13837:18: warning: variable 'dW4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13842:20: warning: variable 'dPhi5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13843:20: warning: variable 'dW5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13848:22: warning: variable 'dPhi6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13849:22: warning: variable 'dW6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13854:24: warning: variable 'dPhi7' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13855:24: warning: variable 'dW7' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13860:26: warning: variable 'dPhi8' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13861:26: warning: variable 'dW8' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14755:11: warning: variable 'min' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14756:11: warning: variable 'max' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16030:7: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16153:7: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16173:10: warning: variable 'weight' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16221:7: warning: variable 'binX' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16244:7: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16257:10: warning: variable 'diffWeight' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16327:9: warning: variable 'nPtBins' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16356:9: warning: variable 'nEtaBins' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16575:7: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16834:7: warning: variable 'nParticles' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16852:12: warning: variable 'dPhi1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16853:12: warning: variable 'dW1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16864:14: warning: variable 'dPhi2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16865:14: warning: variable 'dW2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16876:16: warning: variable 'dPhi3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16877:16: warning: variable 'dW3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16888:18: warning: variable 'dPhi4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16889:18: warning: variable 'dW4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16900:20: warning: variable 'dPhi5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16901:20: warning: variable 'dW5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16912:22: warning: variable 'dPhi6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16913:22: warning: variable 'dW6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16924:24: warning: variable 'dPhi7' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16925:24: warning: variable 'dW7' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16936:26: warning: variable 'dPhi8' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16937:26: warning: variable 'dW8' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16948:28: warning: variable 'dPhi9' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16949:28: warning: variable 'dW9' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16960:30: warning: variable 'dPhi10' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16961:30: warning: variable 'dW10' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16972:32: warning: variable 'dPhi11' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16973:32: warning: variable 'dW11' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16984:34: warning: variable 'dPhi12' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:16985:34: warning: variable 'dW12' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17112:12: warning: variable 'dPhi1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17113:12: warning: variable 'dW1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17124:14: warning: variable 'dPhi2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17125:14: warning: variable 'dW2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17136:16: warning: variable 'dPhi3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17137:16: warning: variable 'dW3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17148:18: warning: variable 'dPhi4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17149:18: warning: variable 'dW4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17160:20: warning: variable 'dPhi5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17161:20: warning: variable 'dW5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17172:22: warning: variable 'dPhi6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17173:22: warning: variable 'dW6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17184:24: warning: variable 'dPhi7' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17185:24: warning: variable 'dW7' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17196:26: warning: variable 'dPhi8' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17197:26: warning: variable 'dW8' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17208:28: warning: variable 'dPhi9' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17209:28: warning: variable 'dW9' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17220:30: warning: variable 'dPhi10' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17221:30: warning: variable 'dW10' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17232:32: warning: variable 'dPhi11' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17233:32: warning: variable 'dW11' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17244:34: warning: variable 'dPhi12' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17245:34: warning: variable 'dW12' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17335:12: warning: variable 'dPhi1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17336:12: warning: variable 'dW1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17347:14: warning: variable 'dPhi2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17348:14: warning: variable 'dW2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17359:16: warning: variable 'dPhi3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17360:16: warning: variable 'dW3' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17371:18: warning: variable 'dPhi4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17372:18: warning: variable 'dW4' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17383:20: warning: variable 'dPhi5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17384:20: warning: variable 'dW5' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17395:22: warning: variable 'dPhi6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17396:22: warning: variable 'dW6' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17407:24: warning: variable 'dPhi7' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17408:24: warning: variable 'dW7' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17419:26: warning: variable 'dPhi8' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17420:26: warning: variable 'dW8' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17431:28: warning: variable 'dPhi9' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17432:28: warning: variable 'dW9' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17443:30: warning: variable 'dPhi10' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17444:30: warning: variable 'dW10' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17455:32: warning: variable 'dPhi11' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17456:32: warning: variable 'dW11' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17467:34: warning: variable 'dPhi12' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17468:34: warning: variable 'dW12' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17820:11: warning: variable 'b' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:17914:14: warning: variable 'hadronicRate' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:18085:9: warning: variable 'j' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:18086:9: warning: variable 'temp' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:18250:3: warning: no header providing "exit" is directly included [misc-include-cleaner]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:17:1: warning: included header EventSelectionParams.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:18:1: warning: included header RCTSelectionFlags.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:19:1: warning: included header TriggerAliases.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:29:1: warning: included header DataTypes.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:30:1: warning: included header O2DatabasePDGPlugin.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:81:1: warning: included header TComplex.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:82:1: warning: included header TDatabasePDG.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:83:1: warning: included header TExMap.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:85:1: warning: included header TF3.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:86:1: warning: included header TFile.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:87:1: warning: included header TFormula.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:88:1: warning: included header TGrid.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:89:1: warning: included header TH1D.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:90:1: warning: included header THnSparse.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:91:1: warning: included header TList.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:92:1: warning: included header TObjString.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:93:1: warning: included header TProfile2D.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:94:1: warning: included header TProfile3D.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:96:1: warning: included header TStopwatch.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:97:1: warning: included header TSystem.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:99:1: warning: included header Riostream.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:101:1: warning: included header complex is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:108:1: warning: included header MuPa-GlobalConstants.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:111:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:115:3: warning: no header providing "o2::framework::Service" is directly included [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:125:1: warning: included header MuPa-Configurables.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:131:1: warning: included header MuPa-MemberFunctions.h is not used directly [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:136:13: warning: no header providing "o2::framework::InitContext" is directly included [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:149:23: warning: no header providing "kFALSE" is directly included [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:242:3: warning: no header providing "PROCESS_SWITCH" is directly included [misc-include-cleaner]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:365:14: warning: no header providing "std::abs" is directly included [misc-include-cleaner]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:251:8: warning: constructor does not initialize these fields: fEventDepHists, fTrackDepHists, fCorrelatorList [cppcoreguidelines-pro-type-member-init]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:637:12: warning: variable 'corList' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:641:17: warning: unused local variable 'corName' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:811:9: warning: variable 'bin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:860:9: warning: variable 'Index' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:67:8: warning: constructor does not initialize these fields: ccdb, triggSign, assocSign, v0Efficiency, candMass, assocPID, deltaPhi, deltaEta [cppcoreguidelines-pro-type-member-init]
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:1236:7: warning: uninitialized record type: 'massArray' [cppcoreguidelines-pro-type-member-init]
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:1237:7: warning: uninitialized record type: 'dMomArray' [cppcoreguidelines-pro-type-member-init]
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:1287:14: warning: variable 'dPhiStar' is not initialized [cppcoreguidelines-init-variables]
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:1295:7: warning: Variable 'r' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGCF/TableProducer/dptDptFilter.cxx`

```text
PWGCF/TableProducer/dptDptFilter.cxx:313:8: warning: constructor does not initialize these fields: fhMultiplicity, fhV0Multiplicity, fhCL1Multiplicity, fhCL1EtaGapMultiplicity, fhV0MMultPercentile, fhCL1MultPercentile, fhCL1EtaGapMultPercentile [cppcoreguidelines-pro-type-member-init]
PWGCF/TableProducer/dptDptFilter.cxx:363:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TableProducer/dptDptFilter.cxx:364:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TableProducer/dptDptFilter.cxx:365:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TableProducer/dptDptFilter.cxx:548:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/TableProducer/dptDptFilter.cxx:571:128: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:143: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:158: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:173: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:188: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:203: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:218: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:233: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:248: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:263: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:278: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:296: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:312: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:328: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:344: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:360: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:376: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:392: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:571:408: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:169: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:184: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:199: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:214: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:229: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:244: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:259: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:274: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:289: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:304: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:572:319: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:132: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:147: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:162: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:177: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:192: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:207: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:222: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:237: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:252: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:581:267: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:689:101: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:693:175: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:699:190: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:700:190: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:714:122: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:714:144: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:715:111: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:715:133: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:720:233: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:725:239: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:729:242: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:732:242: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:734:237: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:735:241: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:736:244: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.cxx:1145:8: warning: constructor does not initialize these fields: ccdb, fPDG [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/TableProducer/dptDptFilter.h`

```text
PWGCF/TableProducer/dptDptFilter.h:891:12: warning: variable 'posEnd' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TableProducer/dptDptFilter.h:1006:65: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.h:1735:26: warning: member 'pdgcodes' of type 'const std::vector<int>' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/TableProducer/dptDptFilter.h:1736:39: warning: member 'spnames' of type 'const std::vector<std::string_view>' (aka 'const vector<basic_string_view<char>>') is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/TableProducer/dptDptFilter.h:1737:39: warning: member 'sptitles' of type 'const std::vector<std::string_view>' (aka 'const vector<basic_string_view<char>>') is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/TableProducer/dptDptFilter.h:1738:39: warning: member 'spfnames' of type 'const std::vector<std::string_view>' (aka 'const vector<basic_string_view<char>>') is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/TableProducer/dptDptFilter.h:1739:39: warning: member 'spadjnames' of type 'const std::vector<std::string_view>' (aka 'const vector<basic_string_view<char>>') is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/TableProducer/dptDptFilter.h:1740:29: warning: member 'spmasses' of type 'const std::vector<double>' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/TableProducer/dptDptFilter.h:1741:39: warning: member 'chadjnames' of type 'const std::vector<std::string_view>' (aka 'const vector<basic_string_view<char>>') is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGCF/TableProducer/dptDptFilter.h:1759:96: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TableProducer/dptDptFilter.h:1880:28: warning: loop variable has narrower type 'uint8_t' than iteration's upper bound 'size_type' [bugprone-too-small-loop-variable]
PWGCF/TableProducer/dptDptFilter.h:1961:26: warning: loop variable has narrower type 'uint8_t' than iteration's upper bound 'size_type' [bugprone-too-small-loop-variable]
PWGCF/TableProducer/dptDptFilter.h:1971:28: warning: loop variable has narrower type 'uint8_t' than iteration's upper bound 'size_type' [bugprone-too-small-loop-variable]
PWGCF/TableProducer/dptDptFilter.h:2012:26: warning: loop variable has narrower type 'uint8_t' than iteration's upper bound 'size_type' [bugprone-too-small-loop-variable]
PWGCF/TableProducer/dptDptFilter.h:2019:28: warning: loop variable has narrower type 'uint8_t' than iteration's upper bound 'size_type' [bugprone-too-small-loop-variable]
```

#### `PWGCF/TableProducer/filter2Prong.cxx`

```text
PWGCF/TableProducer/filter2Prong.cxx:65:8: warning: constructor does not initialize these fields: sigmaFormulaParamIndex [cppcoreguidelines-pro-type-member-init]
PWGCF/TableProducer/filter2Prong.cxx:171:64: warning: no header providing "o2::framework::VARIABLE_WIDTH" is directly included [misc-include-cleaner]
PWGCF/TableProducer/filter2Prong.cxx:315:7: warning: no header providing "uint8_t" is directly included [misc-include-cleaner]
PWGCF/TableProducer/filter2Prong.cxx:369:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TableProducer/filter2Prong.cxx:369:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TableProducer/filter2Prong.cxx:369:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TableProducer/filter2Prong.cxx:369:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TableProducer/filter2Prong.cxx:369:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TableProducer/filter2Prong.cxx:369:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TableProducer/filter2Prong.cxx:369:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TableProducer/filter2Prong.cxx:801:61: warning: no header providing "o2::aod::EvSels" is directly included [misc-include-cleaner]
PWGCF/TableProducer/filter2Prong.cxx:807:32: warning: no header providing "o2::framework::FlexibleBinningPolicy" is directly included [misc-include-cleaner]
PWGCF/TableProducer/filter2Prong.cxx:812:5: warning: no header providing "o2::framework::Pair" is directly included [misc-include-cleaner]
PWGCF/TableProducer/filter2Prong.cxx:820:50: warning: no header providing "o2::aod::evsel::kNoSameBunchPileup" is directly included [misc-include-cleaner]
PWGCF/TableProducer/filter2Prong.cxx:821:50: warning: no header providing "o2::aod::evsel::kIsGoodZvtxFT0vsPV" is directly included [misc-include-cleaner]
PWGCF/TableProducer/filter2Prong.cxx:822:50: warning: no header providing "o2::aod::evsel::kIsGoodITSLayersAll" is directly included [misc-include-cleaner]
```

#### `PWGCF/TableProducer/filterCorrelations.cxx`

```text
PWGCF/TableProducer/filterCorrelations.cxx:59:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGCF/TableProducer/filterCorrelations.cxx:557:19: warning: an assignment within an 'if' condition is bug-prone [bugprone-assignment-in-if-condition]
```

#### `PWGCF/Tasks/correlations.cxx`

```text
PWGCF/Tasks/correlations.cxx:88:8: warning: constructor does not initialize these fields: multCutFormulaParamIndex, ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/Tasks/correlations.cxx:815:34: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Tasks/correlations.cxx:827:37: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Tasks/correlations.cxx:1146:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/Tasks/dptDptCorrelations.cxx`

```text
PWGCF/Tasks/dptDptCorrelations.cxx:104:8: warning: constructor does not initialize these fields: ccdb, dataCE, dataCEsmall, dataCEME [cppcoreguidelines-pro-type-member-init]
PWGCF/Tasks/dptDptCorrelations.cxx:108:10: warning: constructor does not initialize these fields: fhVertexZA [cppcoreguidelines-pro-type-member-init]
PWGCF/Tasks/dptDptCorrelations.cxx:587:27: warning: variable 'corrs1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Tasks/dptDptCorrelations.cxx:588:27: warning: variable 'corrs2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Tasks/dptDptCorrelations.cxx:603:29: warning: variable 'ptavgs1' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Tasks/dptDptCorrelations.cxx:604:29: warning: variable 'ptavgs2' is not initialized [cppcoreguidelines-init-variables]
PWGCF/Tasks/dptDptCorrelations.cxx:1049:30: warning: loop variable has narrower type 'uint8_t' than iteration's upper bound 'uint' [bugprone-too-small-loop-variable]
PWGCF/Tasks/dptDptCorrelations.cxx:1270:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Tasks/dptDptCorrelations.cxx:1282:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Tasks/dptDptCorrelations.cxx:1292:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Tasks/dptDptCorrelations.cxx:1345:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Tasks/dptDptCorrelations.cxx:1357:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/Tasks/dptDptCorrelations.cxx:1367:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/Tasks/dptDptFilterQa.cxx`

```text
PWGCF/Tasks/dptDptFilterQa.cxx:51:8: warning: constructor does not initialize these fields: datatype [cppcoreguidelines-pro-type-member-init]
PWGCF/Tasks/dptDptFilterQa.cxx:62:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/Tasks/dptDptFilterQa.cxx:63:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/Tasks/dptDptFilterQa.cxx:64:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/Tasks/dptDptFilterQa.cxx:65:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/Tasks/dptDptFilterQa.cxx:66:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/Tasks/dptDptFilterQa.cxx:67:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/Tasks/dptDptFilterQa.cxx:68:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/Tasks/dptDptFilterQa.cxx:69:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/Tasks/dptDptFilterQa.cxx:70:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGCF/Tasks/matchRecoGen.cxx`

```text
PWGCF/Tasks/matchRecoGen.cxx:60:8: warning: constructor does not initialize these fields: fPDG [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:167:5: warning: Call to virtual method 'EventSelectionFilterAndAnalysis::StoreArmedMask' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:397:17: warning: Call to virtual method 'EventSelectionFilterAndAnalysis::CalculateMaskLength' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:428:16: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:432:18: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:85:10: warning: destructor of 'ComplexBrickHelper' is public and non-virtual [cppcoreguidelines-virtual-class-destructor]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:96:10: warning: destructor of 'MultiplicityBrick' is public and non-virtual [cppcoreguidelines-virtual-class-destructor]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:97:18: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:100:18: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:102:10: warning: destructor of 'PileUpRejBrick' is public and non-virtual [cppcoreguidelines-virtual-class-destructor]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:103:18: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:105:18: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:113:16: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:182:34: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:187:36: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:143:31: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:193:5: warning: Call to virtual method 'PIDSelectionFilterAndAnalysis::StoreArmedMask' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:320:17: warning: Call to virtual method 'PIDSelectionFilterAndAnalysis::CalculateMaskLength' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:100:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:135:15: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:136:16: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:49:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:114:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:118:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:119:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:120:15: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:158:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:163:16: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:185:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:189:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:190:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:191:15: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:229:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:234:16: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:256:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:260:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:261:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:262:15: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:301:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:306:16: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:330:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:334:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:335:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:336:15: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:375:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:380:16: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:406:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:410:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:411:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:415:15: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:436:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:444:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:445:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:446:15: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:447:15: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:470:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:514:11: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:535:29: warning: 'virtual' is redundant since the function is already declared 'override' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:550:29: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:223:5: warning: Call to virtual method 'TrackSelectionFilterAndAnalysis::StoreArmedMask' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:232:16: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:235:16: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:361:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:366:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:371:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:376:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:381:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:386:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:391:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:396:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:440:16: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:445:16: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:112:7: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:113:8: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:166:22: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:169:21: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `PWGCF/TwoParticleCorrelations/DataModel/LongRangeDerived.h`

```text
PWGCF/TwoParticleCorrelations/DataModel/LongRangeDerived.h:91:38: warning: no header providing "uint8_t" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/DataModel/LongRangeDerived.h:147:34: warning: no header providing "int64_t" is directly included [misc-include-cleaner]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:80:23: warning: no header providing "std::string_view" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:81:48: warning: no header providing "kPiPlus" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:81:57: warning: no header providing "kKPlus" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:81:65: warning: no header providing "kProton" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:81:74: warning: no header providing "kK0Short" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:81:84: warning: no header providing "kLambda0" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:88:8: warning: constructor does not initialize these fields: ccdb, pdg, offsetFT0 [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:249:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:250:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:539:79: warning: no header providing "o2::aod::McCollsExtra" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:717:23: warning: no header providing "std::distance" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:717:57: warning: no header providing "std::find" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:920:10: warning: variable 'isPion' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:920:18: warning: variable 'isKaon' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:920:26: warning: variable 'isProton' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx:60:8: warning: constructor does not initialize these fields: nReportedTracks [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx:113:8: warning: constructor does not initialize these fields: ccdb, nReportedTracks [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx:113:8: warning: constructor does not initialize these fields: ccdb, nReportedTracks [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:287:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:914:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:915:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:933:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:934:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:1884:8: warning: constructor does not initialize these fields: ccdb, pdgDB [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2127:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2257:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2306:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2343:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2575:12: warning: variable 'weight' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2853:8: warning: constructor does not initialize these fields: pt, rap, mass, sign, cascCosPA, v0CosPA, cascRadius, v0Radius, dcaV0Dau, dcaCascDau, dcaV0ToPV, dcaPosToPV, dcaNegToPV, dcaBachToPV, cent, pvZ [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2962:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:80:8: warning: constructor does not initialize these fields: ccdb, offsetFT0, offsetFV0, eventCuts [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:750:11: warning: variable 'offsetX' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:750:20: warning: variable 'offsetY' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:750:29: warning: variable 'offsetZ' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:891:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:1389:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:1478:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:64:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:369:11: warning: variable 'cent' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:421:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:576:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:679:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1000:8: warning: constructor does not initialize these fields: qaDataCE, qaExtraDataCE, pidDataCE, pidExtraDataCE [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1121:30: warning: loop variable has narrower type 'uint8_t' than iteration's upper bound 'uint' [bugprone-too-small-loop-variable]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1183:19: warning: unused local variable 'recogen' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1435:8: warning: constructor does not initialize these fields: mRunNumber [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1475:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1477:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:64:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:64:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:368:11: warning: variable 'cent' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:420:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:575:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:678:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:64:8: warning: constructor does not initialize these fields: ccdb, offsetFT0, offsetFV0, tofNsigmaCut, itsNsigmaCut, tpcNsigmaCut [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:540:11: warning: variable 'offsetX' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:540:20: warning: variable 'offsetY' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:540:29: warning: variable 'offsetZ' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:595:11: warning: variable 'cent' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:667:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:49:1: warning: included header array is not used directly [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:252:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:875:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:876:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:894:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:895:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:915:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:916:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:318:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:955:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:956:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:974:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:975:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:1267:30: warning: no header providing "std::clamp" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:1322:14: warning: no header providing "std::shuffle" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:1324:41: warning: no header providing "size_t" is directly included [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:1877:7: warning: uninitialized record type: 'vPair' [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:1884:7: warning: uninitialized record type: 'v1Pair' [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:1884:7: warning: uninitialized record type: 'v2Pair' [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:1911:7: warning: uninitialized record type: 'v1Lab' [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:1911:7: warning: uninitialized record type: 'v2Lab' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:84:8: warning: constructor does not initialize these fields: ccdb, offsetFT0, tofNsigmaCut, itsNsigmaCut, tpcNsigmaCut [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:171:3: warning: constructor does not initialize these fields: fPtAxis [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:326:27: warning: Assigned value is garbage or undefined [clang-analyzer-core.uninitialized.Assign]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:327:29: warning: Assigned value is garbage or undefined [clang-analyzer-core.uninitialized.Assign]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:589:11: warning: variable 'cent' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:709:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:777:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:777:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:793:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:793:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:833:7: warning: Variable 'ihit' with floating point type 'float' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:117:8: warning: constructor does not initialize these fields: ccdb, pdg, offsetFT0 [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:213:54: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:213:82: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:214:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:214:90: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:215:57: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:215:85: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:216:57: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:216:85: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:217:56: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:217:84: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:218:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:218:86: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:219:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:219:86: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:220:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:220:86: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:221:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:221:86: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:222:63: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:222:91: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:223:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:223:94: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:484:10: warning: variable 'isPion' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:484:18: warning: variable 'isKaon' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:484:26: warning: variable 'isProton' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:79:8: warning: constructor does not initialize these fields: multCutFormulaParamIndex, ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:393:10: warning: constructor does not initialize these fields: multiplicity, zvtx [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:694:34: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:706:37: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:1451:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:28:1: warning: included header PhysicsConstants.h is not used directly [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:40:1: warning: included header TPDGCode.h is not used directly [misc-include-cleaner]
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:206:28: warning: loop variable has narrower type 'uint8_t' than iteration's upper bound 'uint' [bugprone-too-small-loop-variable]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:88:8: warning: constructor does not initialize these fields: ccdb, eventCuts, resoCutVals, resoSwitchVals, tofNsigmaCut, itsNsigmaCut, tpcNsigmaCut [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:620:11: warning: variable 'cent' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:689:10: warning: variable 'isPion' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:689:18: warning: variable 'isKaon' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:689:26: warning: variable 'isProton' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:735:23: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:809:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:981:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:1083:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:130:12: warning: variable 'etabin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:130:20: warning: variable 'phibin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:130:28: warning: variable 'binNpid' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:152:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:183:12: warning: variable 'etabin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:183:20: warning: variable 'phibin' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:183:28: warning: variable 'binNpid' is not initialized [cppcoreguidelines-init-variables]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:205:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:237:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:261:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:277:8: warning: constructor does not initialize these fields: mult1, mult2, etabin1, phibin1, etabin2, phibin2, sign1, sign2, iftrack2 [cppcoreguidelines-pro-type-member-init]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:126:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:129:10: warning: constructor does not initialize these fields: fhVertexZA [cppcoreguidelines-pro-type-member-init]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:259:74: warning: casting (double + 0.5) to integer leads to incorrect rounding; consider using lround (#include <cmath>) instead [bugprone-incorrect-roundings]
```

### PWGDQ

#### `PWGDQ/Core/AnalysisCompositeCut.h`

```text
PWGDQ/Core/AnalysisCompositeCut.h:40:36: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `PWGDQ/Core/AnalysisCut.h`

```text
PWGDQ/Core/AnalysisCut.h:159:11: warning: variable 'cutLow' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/AnalysisCut.h:159:19: warning: variable 'cutHigh' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGDQ/Core/HistogramManager.cxx`

```text
PWGDQ/Core/HistogramManager.cxx:144:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:202:3: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGDQ/Core/HistogramManager.cxx:234:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:281:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:288:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:353:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:411:3: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGDQ/Core/HistogramManager.cxx:440:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:487:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:494:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:556:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:631:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:633:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:637:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:639:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:656:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:738:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:740:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:744:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:746:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:760:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:774:8: warning: variable 'isProfile' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/HistogramManager.cxx:775:8: warning: variable 'isTHn' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/HistogramManager.cxx:794:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:817:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:819:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:823:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:825:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:831:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:833:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:837:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:839:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:847:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:849:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:854:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:856:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:860:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:862:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:870:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:872:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:876:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:878:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:890:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:892:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:896:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:898:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/HistogramManager.cxx:930:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGDQ/Core/HistogramsLibrary.cxx`

```text
PWGDQ/Core/HistogramsLibrary.cxx:2599:105: warning: Potential leak of memory pointed to by 'xbins' [clang-analyzer-cplusplus.NewDeleteLeaks]
```

#### `PWGDQ/Core/MCSignalLibrary.cxx`

```text
PWGDQ/Core/MCSignalLibrary.cxx:40:13: warning: variable 'signal' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGDQ/Core/MixingHandler.h`

```text
PWGDQ/Core/MixingHandler.h:35:11: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGDQ/Core/MuonMatchingMlResponse.h`

```text
PWGDQ/Core/MuonMatchingMlResponse.h:185:7: warning: constructor does not initialize these fields: mCachedIndexBinning [cppcoreguidelines-pro-type-member-init]
PWGDQ/Core/MuonMatchingMlResponse.h:197:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGDQ/Core/MuonMatchingMlResponse.h:272:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGDQ/Core/MuonMatchingMlResponse.h:298:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGDQ/Core/VarManager.cxx`

```text
PWGDQ/Core/VarManager.cxx:250:18: warning: variable 'calibMean' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.cxx:250:29: warning: variable 'calibSigma' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.cxx:273:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/VarManager.cxx:274:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/VarManager.cxx:296:18: warning: variable 'calibMean' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.cxx:296:29: warning: variable 'calibSigma' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.cxx:296:41: warning: variable 'calibStatus' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.cxx:323:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/VarManager.cxx:324:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/VarManager.cxx:325:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Core/VarManager.cxx:395:9: warning: variable 'diff' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.cxx:395:15: warning: variable 'diff2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.cxx:542:9: warning: variable 'diff' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.cxx:542:15: warning: variable 'diff2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.cxx:542:22: warning: variable 'binCenter' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGDQ/Core/VarManager.h`

```text
PWGDQ/Core/VarManager.h:1583:3: warning: uninitialized record type: 'trkpos_par' [cppcoreguidelines-pro-type-member-init]
PWGDQ/Core/VarManager.h:1584:3: warning: uninitialized record type: 'trkmom_par' [cppcoreguidelines-pro-type-member-init]
PWGDQ/Core/VarManager.h:1585:3: warning: uninitialized record type: 'trk_cov' [cppcoreguidelines-pro-type-member-init]
PWGDQ/Core/VarManager.h:1609:3: warning: uninitialized record type: 'trk_cov' [cppcoreguidelines-pro-type-member-init]
PWGDQ/Core/VarManager.h:2611:7: warning: variable 'idx_v22ev1' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:2612:7: warning: variable 'idx_v24ev1' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:2613:7: warning: variable 'idx_v22ev2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:2614:7: warning: variable 'idx_v24ev2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:3356:9: warning: variable 'MassHadron' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:4829:9: warning: variable 'm1' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:4829:13: warning: variable 'm2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:4829:17: warning: variable 'm3' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:5051:9: warning: variable 'mtrack' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:5052:9: warning: variable 'mlepton1' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:5052:19: warning: variable 'mlepton2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:5071:7: warning: redundant condition 'trackHasCov' [bugprone-redundant-branch-condition]
PWGDQ/Core/VarManager.h:5145:7: warning: uninitialized record type: 'covMatrixPCA' [cppcoreguidelines-pro-type-member-init]
PWGDQ/Core/VarManager.h:5941:11: warning: variable 'MassHadron' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:6127:9: warning: variable 'mtrack1' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:6127:18: warning: variable 'mtrack2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:6128:9: warning: variable 'mlepton1' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:6128:19: warning: variable 'mlepton2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Core/VarManager.h:6198:7: warning: uninitialized record type: 'covMatrixPCA' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Macros/dqFlowAccWeights.C`

```text
PWGDQ/Macros/dqFlowAccWeights.C:49:10: warning: variable 'file' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Macros/dqFlowAccWeights.C:56:15: warning: variable 'weights' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGDQ/Macros/evalMchTrackingEfficiency.cxx`

```text
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:49:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:50:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:66:7: warning: Value stored to 'nBinMinPt' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:66:7: warning: unused variable 'nBinMinPt' [clang-diagnostic-unused-variable]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:86:15: warning: unused variable 'hChNames' [clang-diagnostic-unused-variable]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:94:15: warning: unused variable 'hStNames' [clang-diagnostic-unused-variable]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:277:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:325:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGDQ/Macros/fit_library/CB2Pdf.cxx`

```text
PWGDQ/Macros/fit_library/CB2Pdf.cxx:30:28: warning: declaration uses identifier '_A', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.cxx:31:28: warning: declaration uses identifier '_B', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.cxx:32:28: warning: declaration uses identifier '_C', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.cxx:33:28: warning: declaration uses identifier '_D', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.cxx:34:28: warning: declaration uses identifier '_E', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.cxx:35:28: warning: declaration uses identifier '_F', which is a reserved identifier [bugprone-reserved-identifier]
```

#### `PWGDQ/Macros/fit_library/CB2Pdf.h`

```text
PWGDQ/Macros/fit_library/CB2Pdf.h:31:22: warning: declaration uses identifier '_A', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.h:32:22: warning: declaration uses identifier '_B', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.h:33:22: warning: declaration uses identifier '_C', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.h:34:22: warning: declaration uses identifier '_D', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.h:35:22: warning: declaration uses identifier '_E', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.h:36:22: warning: declaration uses identifier '_F', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/CB2Pdf.h:38:20: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/CB2Pdf.h:39:18: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/CB2Pdf.h:50:12: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGDQ/Macros/fit_library/ExpPdf.cxx`

```text
PWGDQ/Macros/fit_library/ExpPdf.cxx:29:28: warning: declaration uses identifier '_A', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/ExpPdf.cxx:30:28: warning: declaration uses identifier '_B', which is a reserved identifier [bugprone-reserved-identifier]
```

#### `PWGDQ/Macros/fit_library/ExpPdf.h`

```text
PWGDQ/Macros/fit_library/ExpPdf.h:31:22: warning: declaration uses identifier '_A', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/ExpPdf.h:32:22: warning: declaration uses identifier '_B', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/ExpPdf.h:34:20: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/ExpPdf.h:35:18: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/ExpPdf.h:42:12: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGDQ/Macros/fit_library/GausPdf.cxx`

```text
PWGDQ/Macros/fit_library/GausPdf.cxx:29:30: warning: declaration uses identifier '_A', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/GausPdf.cxx:30:30: warning: declaration uses identifier '_B', which is a reserved identifier [bugprone-reserved-identifier]
```

#### `PWGDQ/Macros/fit_library/GausPdf.h`

```text
PWGDQ/Macros/fit_library/GausPdf.h:31:23: warning: declaration uses identifier '_A', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/GausPdf.h:32:23: warning: declaration uses identifier '_B', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/GausPdf.h:34:20: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/GausPdf.h:35:18: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/GausPdf.h:42:12: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGDQ/Macros/fit_library/Pol4ExpPdf.cxx`

```text
PWGDQ/Macros/fit_library/Pol4ExpPdf.cxx:29:36: warning: declaration uses identifier '_P0', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.cxx:30:36: warning: declaration uses identifier '_P1', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.cxx:31:36: warning: declaration uses identifier '_P2', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.cxx:32:36: warning: declaration uses identifier '_P3', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.cxx:33:36: warning: declaration uses identifier '_P4', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.cxx:34:36: warning: declaration uses identifier '_P5', which is a reserved identifier [bugprone-reserved-identifier]
```

#### `PWGDQ/Macros/fit_library/Pol4ExpPdf.h`

```text
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:34:26: warning: declaration uses identifier '_P0', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:35:26: warning: declaration uses identifier '_P1', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:36:26: warning: declaration uses identifier '_P2', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:37:26: warning: declaration uses identifier '_P3', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:38:26: warning: declaration uses identifier '_P4', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:39:26: warning: declaration uses identifier '_P5', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:41:20: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:42:18: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:53:12: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGDQ/Macros/fit_library/VWGPdf.cxx`

```text
PWGDQ/Macros/fit_library/VWGPdf.cxx:29:28: warning: declaration uses identifier '_A', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/VWGPdf.cxx:30:28: warning: declaration uses identifier '_B', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/VWGPdf.cxx:31:28: warning: declaration uses identifier '_C', which is a reserved identifier [bugprone-reserved-identifier]
```

#### `PWGDQ/Macros/fit_library/VWGPdf.h`

```text
PWGDQ/Macros/fit_library/VWGPdf.h:31:22: warning: declaration uses identifier '_A', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/VWGPdf.h:32:22: warning: declaration uses identifier '_B', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/VWGPdf.h:33:22: warning: declaration uses identifier '_C', which is a reserved identifier [bugprone-reserved-identifier]
PWGDQ/Macros/fit_library/VWGPdf.h:35:20: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/VWGPdf.h:36:18: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGDQ/Macros/fit_library/VWGPdf.h:44:12: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGDQ/TableProducer/tableMaker.cxx`

```text
PWGDQ/TableProducer/tableMaker.cxx:149:8: warning: constructor does not initialize these fields: fHistMan, fCCDB, fEventCut, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/TableProducer/tableMaker.cxx:448:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:451:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:457:48: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:457:92: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:458:78: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:474:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:477:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:557:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:575:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:769:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:920:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:923:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:929:48: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:929:92: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:930:78: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:946:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:949:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1022:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1040:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1189:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1386:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1389:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1401:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1404:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1481:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1484:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1503:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1506:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1518:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1521:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1596:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1599:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1713:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker.cxx:1716:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGDQ/TableProducer/tableMakerMC.cxx`

```text
PWGDQ/TableProducer/tableMakerMC.cxx:122:8: warning: constructor does not initialize these fields: fHistMan, fCCDB, fEventCut, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/TableProducer/tableMakerMC.cxx:435:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:438:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:451:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:454:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:588:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:607:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:830:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:981:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:985:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1070:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1073:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1086:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1089:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1211:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1230:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1387:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1520:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1524:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1770:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC.cxx:1773:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx`

```text
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:145:8: warning: constructor does not initialize these fields: fHistMan, fCCDB, fEventCut, fCurrentRun, cutValues [cppcoreguidelines-pro-type-member-init]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:490:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:507:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:724:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:727:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:758:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:761:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:771:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:774:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:875:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:894:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1167:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1496:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1500:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1694:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1697:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGDQ/TableProducer/tableMakerMuonMchTrkEfficiency.cxx`

```text
PWGDQ/TableProducer/tableMakerMuonMchTrkEfficiency.cxx:105:8: warning: constructor does not initialize these fields: fEventCut [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/TableProducer/tableMaker_withAssoc.cxx`

```text
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:183:8: warning: constructor does not initialize these fields: fHistMan, fCCDB, fEventCut, fCurrentRun, cutValues [cppcoreguidelines-pro-type-member-init]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:567:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:584:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:886:12: warning: variable 'tvxRate' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1005:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1007:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1009:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1011:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1014:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1017:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1020:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1032:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1035:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1117:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1120:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1126:50: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1126:108: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1132:84: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1148:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1151:8: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1309:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1328:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1365:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1367:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1579:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:2022:10: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:2025:6: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGDQ/Tasks/DalitzSelection.cxx`

```text
PWGDQ/Tasks/DalitzSelection.cxx:71:8: warning: constructor does not initialize these fields: fCCDB, fCurrentRun, fEventCut, fHistMan [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/DalitzSelection.cxx:269:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/DalitzSelection.cxx:290:9: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGDQ/Tasks/TagAndProbe.cxx`

```text
PWGDQ/Tasks/TagAndProbe.cxx:95:8: warning: constructor does not initialize these fields: fCurrentRun, fCCDB, fHistMan, fMuonFilterMask, fNCutsMuon, fEnableMuonHistos [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/dqCorrelation.cxx`

```text
PWGDQ/Tasks/dqCorrelation.cxx:110:8: warning: constructor does not initialize these fields: ccdb, fValuesDilepton, fValuesHadron, fNHadronCutBit, fPtAxis [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqCorrelation.cxx:261:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqCorrelation.cxx:261:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqCorrelation.cxx:392:10: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqCorrelation.cxx:392:15: warning: variable 'dny' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqCorrelation.cxx:392:20: warning: variable 'valx' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGDQ/Tasks/dqEfficiency.cxx`

```text
PWGDQ/Tasks/dqEfficiency.cxx:100:8: warning: constructor does not initialize these fields: fHistMan, fEventCut [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency.cxx:170:8: warning: constructor does not initialize these fields: fHistMan [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency.cxx:339:8: warning: constructor does not initialize these fields: fHistMan [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency.cxx:507:8: warning: constructor does not initialize these fields: ccdb, fCurrentRun, fHistMan [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency.cxx:1049:8: warning: constructor does not initialize these fields: ccdb, fValuesDilepton, fValuesTrack, fHistMan, fNHadronCutBit [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency.cxx:1270:129: warning: operator has equivalent nested operands [misc-redundant-expression]
PWGDQ/Tasks/dqEfficiency.cxx:1346:8: warning: constructor does not initialize these fields: fHistMan, fValuesQuadruplet [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/dqEfficiency_withAssoc.cxx`

```text
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:275:8: warning: constructor does not initialize these fields: fEventCut, fCCDB, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:511:8: warning: constructor does not initialize these fields: fCCDB, fHistMan, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:564:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:834:8: warning: constructor does not initialize these fields: fCCDB, fHistMan, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:887:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1141:8: warning: constructor does not initialize these fields: fPairCut, fPrefilterMask, fPrefilterCutBit [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1328:8: warning: constructor does not initialize these fields: fCurrentRun, fCCDB, pdgDB, fHistMan, fTrackFilterMask, fMuonFilterMask, fNCutsBarrel, fNCutsMuon, fNPairCuts, fEnableBarrelHistos, fEnableMuonHistos [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:2594:8: warning: constructor does not initialize these fields: fCurrentRun, fCCDB, fHistMan, fNPairHistPrefixes, fLegAFilterMask, fLegBFilterMask, fLegCFilterMask, fCommonTrackCutMask, fNLegCuts, fNCommonTrackCuts [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:2711:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:2763:9: warning: variable 'commonCutIdx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:2801:9: warning: variable 'legAIdx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:2802:9: warning: variable 'legBIdx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:2803:9: warning: variable 'legCIdx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3601:8: warning: constructor does not initialize these fields: fCurrentRun, fNCuts, fNLegCuts, fNPairCuts, fNCommonTrackCuts, fTrackCutBitMap, fCCDB, fValuesDilepton, fValuesHadron, fHistMan [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx`

```text
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:298:8: warning: constructor does not initialize these fields: fEventCut, fCCDB, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:549:8: warning: constructor does not initialize these fields: fCCDB, fTofResponse, fHistMan, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:604:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:904:8: warning: constructor does not initialize these fields: fPairCut, fPrefilterMask, fPrefilterCutBit [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1095:8: warning: constructor does not initialize these fields: fCurrentRun, fCCDB, fHistMan, fTrackFilterMask, fMuonFilterMask, fNCutsBarrel, fNCutsMuon, fNPairCuts, fEnableBarrelHistos [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2124:8: warning: constructor does not initialize these fields: fCurrentRun, fNCuts, fNLegCuts, fNPairCuts, fNCommonTrackCuts, fTrackCutBitMap, fCCDB, fValuesDilepton, fValuesHadron, fHistMan, fDileptonLegSignal, fHadronSignal [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2371:12: warning: unused local variable 'cfgPairing_PairCutsJSON' of type 'string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2439:9: warning: redundant condition 'isBarrel' [bugprone-redundant-branch-condition]
```

#### `PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx`

```text
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:88:8: warning: constructor does not initialize these fields: fCCDB, hAcceptance_rec, hAcceptance_gen, hEfficiency_dilepton, hEfficiency_hadron, hMasswindow [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:233:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:306:31: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGDQ/Tasks/dqFlow.cxx`

```text
PWGDQ/Tasks/dqFlow.cxx:105:8: warning: constructor does not initialize these fields: ccdb, fEventCut, fPtAxis [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/dqFlow.cxx:299:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqFlow.cxx:299:17: warning: variable 'dny' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqFlow.cxx:299:22: warning: variable 'valx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/dqFlow.cxx:369:11: warning: variable 'centrality' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGDQ/Tasks/filterPP.cxx`

```text
PWGDQ/Tasks/filterPP.cxx:111:8: warning: constructor does not initialize these fields: fEventCut [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/filterPP.cxx:180:8: warning: constructor does not initialize these fields: fHistMan, fCCDB, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/filterPP.cxx:298:8: warning: constructor does not initialize these fields: fHistMan [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/filterPP.cxx:384:8: warning: constructor does not initialize these fields: fHistMan, fNBarrelCuts, fNMuonCuts [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/filterPPwithAssociation.cxx`

```text
PWGDQ/Tasks/filterPPwithAssociation.cxx:135:8: warning: constructor does not initialize these fields: fEventCut [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/filterPPwithAssociation.cxx:205:8: warning: constructor does not initialize these fields: fHistMan, fCCDB, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/filterPPwithAssociation.cxx:236:13: warning: no header providing "o2::base::MatLayerCylSet" is directly included [misc-include-cleaner]
PWGDQ/Tasks/filterPPwithAssociation.cxx:483:8: warning: constructor does not initialize these fields: fHistMan, fCCDB, fCurrentRun, fNBarrelCuts, fNMuonCuts, fNElectronMuonCuts, fPairingLSBarrel, fPairingLSMuon, fPairingLSBarrelMuon [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/mchAlignRecord.cxx`

```text
PWGDQ/Tasks/mchAlignRecord.cxx:74:8: warning: constructor does not initialize these fields: fCCDB, grpmag, geo, fCurrentRun [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/mftMchMatcher.cxx`

```text
PWGDQ/Tasks/mftMchMatcher.cxx:217:8: warning: constructor does not initialize these fields: ccdbManager [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/mftMchMatcher.cxx:655:18: warning: slicing object from type 'GlobalFwdTrack' to 'TrackParCovFwd' discards 40 bytes of state [cppcoreguidelines-slicing]
```

#### `PWGDQ/Tasks/muonDCA.cxx`

```text
PWGDQ/Tasks/muonDCA.cxx:57:8: warning: constructor does not initialize these fields: fCCDB, fCurrentRun [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/muonGlobalAlignment.cxx`

```text
PWGDQ/Tasks/muonGlobalAlignment.cxx:130:8: warning: constructor does not initialize these fields: ccdbManager, fieldB, mImproveCutChi2 [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/muonGlobalAlignment.cxx:747:12: warning: variable 'alpha1' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:747:20: warning: variable 'alpha3' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:747:28: warning: variable 'alpha4' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:747:36: warning: variable 'x2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:747:40: warning: variable 'x3' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:747:44: warning: variable 'x4' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:821:12: warning: variable 'alpha1' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:821:20: warning: variable 'alpha3' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:821:28: warning: variable 'alpha4' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:821:36: warning: variable 'x2' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:821:40: warning: variable 'x3' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:821:44: warning: variable 'x4' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/muonGlobalAlignment.cxx:1448:11: warning: uninitialized record type: 'firedLayers' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/qaMatching.cxx`

```text
PWGDQ/Tasks/qaMatching.cxx:111:8: warning: constructor does not initialize these fields: cutValues, ccdbManager [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/quarkoniaToHyperons.cxx`

```text
PWGDQ/Tasks/quarkoniaToHyperons.cxx:104:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, magField, lut, pdgDB, maskTopological, maskTopoNoV0Radius, maskTopoNoDCANegToPV, maskTopoNoDCAPosToPV, maskTopoNoCosPA, maskTopoNoDCAV0Dau, maskTopoNoDCAV0ToPV, maskTrackProperties, maskK0ShortSpecific, maskLambdaSpecific, maskAntiLambdaSpecific, maskSelectionK0Short, maskSelectionLambda, maskSelectionAntiLambda, secondaryMaskSelectionLambda, secondaryMaskSelectionAntiLambda [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/tableReader.cxx`

```text
PWGDQ/Tasks/tableReader.cxx:163:8: warning: constructor does not initialize these fields: fEventCut, fLastRun, fCCDB [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader.cxx:329:8: warning: constructor does not initialize these fields: fCCDB, fHistMan, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader.cxx:468:8: warning: constructor does not initialize these fields: fHistMan [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader.cxx:582:8: warning: constructor does not initialize these fields: ccdb, fCurrentRun, fPairCut [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader.cxx:685:8: warning: constructor does not initialize these fields: ccdb, fCurrentRun, fHistMan [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader.cxx:1021:8: warning: constructor does not initialize these fields: fCurrentRun, ccdb, fHistMan [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader.cxx:1840:8: warning: constructor does not initialize these fields: fCurrentRun, ccdb, fValuesDilepton, fValuesHadron, fHistMan, fNHadronCutBit [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader.cxx:2069:8: warning: constructor does not initialize these fields: fValuesQuadruplet, fHistMan [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/tableReader_withAssoc.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc.cxx:283:8: warning: constructor does not initialize these fields: fEventCut, fCCDB, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc.cxx:597:8: warning: constructor does not initialize these fields: fCCDB, fHistMan, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc.cxx:651:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/tableReader_withAssoc.cxx:855:8: warning: constructor does not initialize these fields: fCCDB, fHistMan, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc.cxx:902:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1066:8: warning: constructor does not initialize these fields: fPairCut, fPrefilterMask, fPrefilterCutBit [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1249:8: warning: constructor does not initialize these fields: fCurrentRun, fCCDB, fHistMan, fTrackFilterMask, fMuonFilterMask, fNCutsBarrel, fNCutsMuon, fNPairCuts, fNPairPerEvent, fEnableBarrelMixingHistos, fEnableBarrelHistos, fEnableMuonHistos, fEnableMuonMixingHistos, fEnableBarrelMuonHistos, fEnableBarrelMuonMixingHistos [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc.cxx:2689:8: warning: constructor does not initialize these fields: fCurrentRun, fCCDB, fHistMan, fNPairHistPrefixes, fLegAFilterMask, fLegBFilterMask, fLegCFilterMask, fCommonTrackCutMask, fNLegCuts, fNPairCuts, fNCommonTrackCuts [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc.cxx:2793:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/tableReader_withAssoc.cxx:2817:9: warning: variable 'commonCutIdx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/tableReader_withAssoc.cxx:2855:9: warning: variable 'legAIdx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/tableReader_withAssoc.cxx:2856:9: warning: variable 'legBIdx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/tableReader_withAssoc.cxx:2857:9: warning: variable 'legCIdx' is not initialized [cppcoreguidelines-init-variables]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3426:8: warning: constructor does not initialize these fields: fCurrentRun, fNCuts, fNLegCuts, fNPairCuts, fNCommonTrackCuts, fTrackCutBitMap, fCCDB, fValuesDilepton, fValuesHadron, fHistMan, hAcceptance_rec, hAcceptance_gen, hEfficiency_dilepton, hEfficiency_hadron, hMasswindow [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc.cxx:4180:8: warning: constructor does not initialize these fields: fCurrentRun, fCCDB, fValuesQuadruplet, fHistMan [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/tableReader_withAssoc_direct.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:255:8: warning: constructor does not initialize these fields: fEventCut, fCCDB, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:498:50: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:498:108: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:504:84: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:632:8: warning: constructor does not initialize these fields: fCCDB, fTofResponse, fHistMan, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:685:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:896:8: warning: constructor does not initialize these fields: fPairCut, fPrefilterMask, fPrefilterCutBit [cppcoreguidelines-pro-type-member-init]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1087:8: warning: constructor does not initialize these fields: fCurrentRun, fCCDB, fTrackFilterMask, fMuonFilterMask, fNCutsBarrel, fNCutsMuon, fNPairCuts, fEnableBarrelHistos [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/taskFwdTrackPid.cxx`

```text
PWGDQ/Tasks/taskFwdTrackPid.cxx:61:8: warning: constructor does not initialize these fields: fHistMan [cppcoreguidelines-pro-type-member-init]
```

#### `PWGDQ/Tasks/v0selector.cxx`

```text
PWGDQ/Tasks/v0selector.cxx:573:8: warning: constructor does not initialize these fields: fHistMan [cppcoreguidelines-pro-type-member-init]
```

### PWGEM

#### `PWGEM/Dilepton/Core/DielectronCut.h`

```text
PWGEM/Dilepton/Core/DielectronCut.h:49:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGEM/Dilepton/Core/Dilepton.h`

```text
PWGEM/Dilepton/Core/Dilepton.h:106:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Core/Dilepton.h:555:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGEM/Dilepton/Core/DileptonHadronMPC.h`

```text
PWGEM/Dilepton/Core/DileptonHadronMPC.h:99:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Core/DileptonHadronMPC.h:592:180: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonHadronMPC.h:593:179: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGEM/Dilepton/Core/DileptonMC.h`

```text
PWGEM/Dilepton/Core/DileptonMC.h:107:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Core/DileptonMC.h:464:106: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:464:138: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:467:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:467:140: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:471:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:471:145: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:476:114: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:476:147: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:481:112: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:481:144: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:546:96: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:546:128: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:549:97: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:549:130: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:553:103: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:553:135: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:558:104: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:558:137: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:563:102: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Core/DileptonMC.h:563:134: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGEM/Dilepton/Core/DileptonProducer.h`

```text
PWGEM/Dilepton/Core/DileptonProducer.h:80:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Core/DimuonCut.h`

```text
PWGEM/Dilepton/Core/DimuonCut.h:44:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGEM/Dilepton/Core/EMEventCut.h`

```text
PWGEM/Dilepton/Core/EMEventCut.h:30:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGEM/Dilepton/Core/EMTrackCut.h`

```text
PWGEM/Dilepton/Core/EMTrackCut.h:30:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGEM/Dilepton/Core/SingleTrackQC.h`

```text
PWGEM/Dilepton/Core/SingleTrackQC.h:81:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Core/SingleTrackQCMC.h`

```text
PWGEM/Dilepton/Core/SingleTrackQCMC.h:88:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/TableProducer/skimmerOTS.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerOTS.cxx:46:8: warning: constructor does not initialize these fields: mRunNumber, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:110:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb, mTOFResponse [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:247:24: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:1149:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:1203:28: warning: member 'max_mee_vec' of type 'const std::vector<float>' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:1244:24: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx:77:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx:222:24: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryMFTTrack.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryMFTTrack.cxx:63:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryMuon.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryMuon.cxx:65:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryMuonQC.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryMuonQC.cxx:60:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryTrack.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryTrack.cxx:57:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx`

```text
PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx:167:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx:777:5: warning: Value stored to 'fCounter' is never read [clang-analyzer-deadcode.DeadStores]
PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx:848:5: warning: Value stored to 'fCounter' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx`

```text
PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx:73:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb, mTOFResponse [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/TableProducer/treeCreatorMuonML.cxx`

```text
PWGEM/Dilepton/TableProducer/treeCreatorMuonML.cxx:68:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/MCtemplates.cxx`

```text
PWGEM/Dilepton/Tasks/MCtemplates.cxx:114:8: warning: constructor does not initialize these fields: fHistMan, fEventCut [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:193:8: warning: constructor does not initialize these fields: fHistMan [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:419:8: warning: constructor does not initialize these fields: fHistMan [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx`

```text
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:111:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:470:106: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:470:138: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:473:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:473:140: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:477:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:477:145: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:482:114: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:482:147: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:487:112: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:487:144: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:601:96: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:601:128: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:604:97: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:604:130: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:608:103: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:608:135: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:613:104: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:613:137: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:618:102: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:618:134: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGEM/Dilepton/Tasks/checkMCTemplate.cxx`

```text
PWGEM/Dilepton/Tasks/checkMCTemplate.cxx:76:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/createResolutionMap.cxx`

```text
PWGEM/Dilepton/Tasks/createResolutionMap.cxx:75:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/dileptonPolarization.cxx`

```text
PWGEM/Dilepton/Tasks/dileptonPolarization.cxx:71:8: warning: constructor does not initialize these fields: ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx`

```text
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:124:8: warning: constructor does not initialize these fields: fHistMan, fEventCut [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:440:8: warning: constructor does not initialize these fields: fQASingleElectronList, fTrackCutsRes, fMCSignalRes, fHistManQA [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1047:45: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1055:26: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1160:38: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1380:8: warning: constructor does not initialize these fields: fCurrentRun, ccdb, fQADielectronList, fHistManQA [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/evaluateAcceptance.cxx`

```text
PWGEM/Dilepton/Tasks/evaluateAcceptance.cxx:56:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/eventQC.cxx`

```text
PWGEM/Dilepton/Tasks/eventQC.cxx:64:8: warning: constructor does not initialize these fields: mRunNumber, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/lmeeLFCocktail.cxx`

```text
PWGEM/Dilepton/Tasks/lmeeLFCocktail.cxx:348:7: warning: Value stored to 'i' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGEM/Dilepton/Tasks/matchingMFT.cxx`

```text
PWGEM/Dilepton/Tasks/matchingMFT.cxx:68:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/prefilterDielectron.cxx`

```text
PWGEM/Dilepton/Tasks/prefilterDielectron.cxx:66:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/smearing.cxx`

```text
PWGEM/Dilepton/Tasks/smearing.cxx:60:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/studyDCAFitter.cxx`

```text
PWGEM/Dilepton/Tasks/studyDCAFitter.cxx:67:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx`

```text
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:124:8: warning: constructor does not initialize these fields: fEventCut, fLastRun, fCCDB [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:281:8: warning: constructor does not initialize these fields: fCCDB, fHistMan, fCurrentRun [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:682:8: warning: constructor does not initialize these fields: ccdb, fCurrentRun, fPairCut [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:789:8: warning: constructor does not initialize these fields: ccdb, fCurrentRun, fHistMan [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:944:8: warning: constructor does not initialize these fields: fCurrentRun, ccdb, fHistMan [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/taggingHFE.cxx`

```text
PWGEM/Dilepton/Tasks/taggingHFE.cxx:18:1: warning: included header LFStrangenessPIDTables.h is not used directly [misc-include-cleaner]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:54:1: warning: included header algorithm is not used directly [misc-include-cleaner]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:59:1: warning: included header iterator is not used directly [misc-include-cleaner]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:74:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Tasks/testBremsstrahlung.cxx`

```text
PWGEM/Dilepton/Tasks/testBremsstrahlung.cxx:50:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h`

```text
PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h:26:1: warning: included header vector is not used directly [misc-include-cleaner]
PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h:215:7: warning: constructor does not initialize these fields: mCachedIndexBinning [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h:227:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGEM/Dilepton/Utils/MlResponseO2Track.h`

```text
PWGEM/Dilepton/Utils/MlResponseO2Track.h:25:1: warning: included header vector is not used directly [misc-include-cleaner]
PWGEM/Dilepton/Utils/MlResponseO2Track.h:187:7: warning: constructor does not initialize these fields: mCachedIndexBinning [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Utils/MlResponseO2Track.h:199:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGEM/Dilepton/Utils/MomentumSmearer.h`

```text
PWGEM/Dilepton/Utils/MomentumSmearer.h:37:7: warning: constructor does not initialize these fields: fResoND, fResoPt, fResoEta, fResoPhi_Pos, fResoPhi_Neg, fEff, fDCA, fTimestamp, fCcdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: constructor does not initialize these fields: fResoND, fResoPt, fResoEta, fResoPhi_Pos, fResoPhi_Neg, fEff, fDCA, fTimestamp, fCcdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Utils/MomentumSmearer.h:59:3: warning: constructor does not initialize these fields: fResoND, fResoPt, fResoEta, fResoPhi_Pos, fResoPhi_Neg, fEff, fDCA, fTimestamp, fCcdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Utils/MomentumSmearer.h:76:3: warning: constructor does not initialize these fields: fResoND, fResoPt, fResoEta, fResoPhi_Pos, fResoPhi_Neg, fEff, fDCA, fTimestamp, fCcdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Utils/MomentumSmearer.h:91:3: warning: constructor does not initialize these fields: fResoND, fResoPt, fResoEta, fResoPhi_Pos, fResoPhi_Neg, fEff, fDCA, fTimestamp, fCcdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Dilepton/Utils/MomentumSmearer.h:112:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:117:16: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:122:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:127:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:139:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:175:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:216:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:233:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:241:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:246:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:251:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:256:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:291:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:304:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:347:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:360:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:483:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:495:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/Dilepton/Utils/MomentumSmearer.h:513:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGEM/Dilepton/Utils/SemiCharmTag.h`

```text
PWGEM/Dilepton/Utils/SemiCharmTag.h:23:1: warning: included header DCA.h is not used directly [misc-include-cleaner]
PWGEM/Dilepton/Utils/SemiCharmTag.h:26:1: warning: included header TrackParametrization.h is not used directly [misc-include-cleaner]
PWGEM/Dilepton/Utils/SemiCharmTag.h:54:14: warning: no header providing "std::array" is directly included [misc-include-cleaner]
PWGEM/Dilepton/Utils/SemiCharmTag.h:63:5: warning: no header providing "LOG" is directly included [misc-include-cleaner]
PWGEM/Dilepton/Utils/SemiCharmTag.h:92:5: warning: no header providing "LOGF" is directly included [misc-include-cleaner]
```

#### `PWGEM/PhotonMeson/Core/CutsLibrary.cxx`

```text
PWGEM/PhotonMeson/Core/CutsLibrary.cxx:301:15: warning: unused local variable 'nameStr' of type 'std::string' (aka 'basic_string<char>') [bugprone-unused-local-non-trivial-variable]
```

#### `PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx`

```text
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:36:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:37:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:38:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:39:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:40:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:41:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:42:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:43:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:44:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:45:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:257:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:258:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:261:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:262:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:263:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:264:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:265:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:266:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:283:37: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:284:37: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:288:47: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:289:48: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:290:48: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:309:106: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:309:246: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:339:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:340:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:341:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:430:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:431:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:432:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:433:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:434:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:435:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:436:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:437:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:447:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:448:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:449:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:450:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:453:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:457:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:458:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:503:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:503:110: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:504:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:505:94: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:510:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:514:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:525:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:532:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:533:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:534:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:599:55: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:599:104: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:600:54: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:600:99: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:601:56: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:601:111: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:602:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:602:108: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:603:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:603:103: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:604:60: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:604:115: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:615:68: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:615:169: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:643:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:644:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:649:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:651:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:653:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:656:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:658:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:660:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:667:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:668:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:671:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:672:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:703:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:718:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGEM/PhotonMeson/Core/HistogramsLibrary.h`

```text
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:55:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:57:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:60:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:63:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:66:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:69:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:72:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:75:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:78:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:81:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:82:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:83:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:84:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:85:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:86:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:87:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:88:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:89:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:92:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:93:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:94:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:95:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:96:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:97:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:100:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:101:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:102:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:103:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:105:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:106:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:107:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:109:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:110:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:119:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:120:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:121:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:122:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:123:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:124:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:127:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:130:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:131:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:132:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:133:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:134:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:135:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:136:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:137:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:138:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:139:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:140:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:141:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:142:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:143:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:144:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:145:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:146:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:148:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:149:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:150:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:151:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:152:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:153:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:154:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:155:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:156:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:157:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:158:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:159:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:160:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:161:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:162:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:163:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:164:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:165:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:166:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:168:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:169:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:170:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:171:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:172:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:173:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:174:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:175:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:176:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:177:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:178:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:179:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:180:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:181:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:182:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:183:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:184:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:185:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:186:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:187:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:188:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:189:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:190:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:191:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:192:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:193:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:194:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:195:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:197:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:198:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:199:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:200:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:201:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:202:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:203:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:206:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:207:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:208:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:209:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:210:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:212:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:213:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:214:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:215:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:216:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:218:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:219:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:220:5: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Core/HistogramsLibrary.h:222:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGEM/PhotonMeson/Core/PairCut.h`

```text
PWGEM/PhotonMeson/Core/PairCut.h:53:22: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGEM/PhotonMeson/Core/Pi0EtaToGammaGamma.h`

```text
PWGEM/PhotonMeson/Core/Pi0EtaToGammaGamma.h:80:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz, emcalGeom [cppcoreguidelines-pro-type-member-init]
PWGEM/PhotonMeson/Core/Pi0EtaToGammaGamma.h:522:14: warning: variable 'mCentralityTypeMlEnum' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGEM/PhotonMeson/Core/Pi0EtaToGammaGammaMC.h`

```text
PWGEM/PhotonMeson/Core/Pi0EtaToGammaGammaMC.h:75:8: warning: constructor does not initialize these fields: f1fd_k0s_to_pi0, ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
PWGEM/PhotonMeson/Core/Pi0EtaToGammaGammaMC.h:362:14: warning: variable 'mCentralityTypeMlEnum' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGEM/PhotonMeson/Core/TaggingPi0.h`

```text
PWGEM/PhotonMeson/Core/TaggingPi0.h:86:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/Core/TaggingPi0MC.h`

```text
PWGEM/PhotonMeson/Core/TaggingPi0MC.h:90:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz, f1fd_k0s_to_pi0 [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/TableProducer/associateMCinfoPhoton.cxx`

```text
PWGEM/PhotonMeson/TableProducer/associateMCinfoPhoton.cxx:117:69: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/TableProducer/associateMCinfoPhoton.cxx:117:116: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/TableProducer/associateMCinfoPhoton.cxx:118:78: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/TableProducer/associateMCinfoPhoton.cxx:118:125: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGEM/PhotonMeson/TableProducer/createEMEventPhoton.cxx`

```text
PWGEM/PhotonMeson/TableProducer/createEMEventPhoton.cxx:65:8: warning: constructor does not initialize these fields: mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/TableProducer/createPCM.cxx`

```text
PWGEM/PhotonMeson/TableProducer/createPCM.cxx:65:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/TableProducer/nonLinProducer.cxx`

```text
PWGEM/PhotonMeson/TableProducer/nonLinProducer.cxx:46:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/TableProducer/photonconversionbuilder.cxx`

```text
PWGEM/PhotonMeson/TableProducer/photonconversionbuilder.cxx:97:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, maxSnp, maxStep, ccdb [cppcoreguidelines-pro-type-member-init]
PWGEM/PhotonMeson/TableProducer/photonconversionbuilder.cxx:548:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx`

```text
PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx:60:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/TableProducer/skimmerGammaConversion.cxx`

```text
PWGEM/PhotonMeson/TableProducer/skimmerGammaConversion.cxx:77:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/TableProducer/skimmerPrimaryElectronFromDalitzEE.cxx`

```text
PWGEM/PhotonMeson/TableProducer/skimmerPrimaryElectronFromDalitzEE.cxx:67:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx`

```text
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:62:8: warning: constructor does not initialize these fields: mCCDB [cppcoreguidelines-pro-type-member-init]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:205:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:205:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:227:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:228:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:229:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:230:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:235:99: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:240:97: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:245:103: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGEM/PhotonMeson/Tasks/MaterialBudget.cxx`

```text
PWGEM/PhotonMeson/Tasks/MaterialBudget.cxx:139:18: warning: member 'axisPt' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGEM/PhotonMeson/Tasks/MaterialBudget.cxx:1282:7: warning: Value stored to 'isFirst' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:112:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:113:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:114:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:115:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:130:39: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:133:49: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:138:49: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:153:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:156:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:159:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:171:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:173:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:173:133: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:174:91: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:186:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:243:125: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:243:160: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:244:124: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:244:159: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:258:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:259:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:291:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:302:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:384:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:418:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:419:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:423:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:428:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:433:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:434:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx`

```text
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:125:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:126:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:135:39: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:137:43: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:155:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:158:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:164:32: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:166:39: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:166:136: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:268:121: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:268:156: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:269:120: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:269:155: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:270:123: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:300:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:301:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:319:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:320:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:321:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:324:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:327:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:328:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:128:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:129:29: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:130:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:139:39: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:141:43: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:154:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:157:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:160:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:167:32: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:169:39: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:169:136: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:170:95: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:269:121: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:269:156: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:270:120: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:270:155: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:271:123: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:291:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:292:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:304:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:305:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:306:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:331:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:332:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:333:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:335:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:336:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:337:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:339:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:340:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:341:13: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:378:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:379:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:383:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:388:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:393:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:394:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:403:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:404:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:405:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx`

```text
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:129:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:130:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:145:47: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:158:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:161:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:168:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:170:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:170:133: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:171:91: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:257:125: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:257:160: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:258:124: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:258:159: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:259:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:279:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:280:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:318:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:334:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:359:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:409:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:425:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:487:9: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:490:9: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGEM/PhotonMeson/Tasks/calibTaskEmc.cxx`

```text
PWGEM/PhotonMeson/Tasks/calibTaskEmc.cxx:111:8: warning: constructor does not initialize these fields: ccdb, emcalGeom, mBadChannels, lookupTable1D [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/Tasks/dalitzEEQC.cxx`

```text
PWGEM/PhotonMeson/Tasks/dalitzEEQC.cxx:71:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/Tasks/dalitzEEQCMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/dalitzEEQCMC.cxx:72:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/Tasks/emcalBcWiseGammaGamma.cxx`

```text
PWGEM/PhotonMeson/Tasks/emcalBcWiseGammaGamma.cxx:51:8: warning: constructor does not initialize these fields: emcalGeom [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx`

```text
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:301:11: warning: variable 'bcid' is not initialized [cppcoreguidelines-init-variables]
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:311:11: warning: variable 'bcid' is not initialized [cppcoreguidelines-init-variables]
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:493:9: warning: Value stored to 'runNumber' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:610:9: warning: Value stored to 'runNumber' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGEM/PhotonMeson/Tasks/gammaConversions.cxx`

```text
PWGEM/PhotonMeson/Tasks/gammaConversions.cxx:671:12: warning: variable 'sameMother' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGEM/PhotonMeson/Tasks/pcmQC.cxx`

```text
PWGEM/PhotonMeson/Tasks/pcmQC.cxx:66:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
PWGEM/PhotonMeson/Tasks/pcmQC.cxx:350:14: warning: variable 'mCentralityTypeMlEnum' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGEM/PhotonMeson/Tasks/pcmQCMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/pcmQCMC.cxx:79:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
PWGEM/PhotonMeson/Tasks/pcmQCMC.cxx:424:14: warning: variable 'mCentralityTypeMlEnum' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGEM/PhotonMeson/Tasks/phosQC.cxx`

```text
PWGEM/PhotonMeson/Tasks/phosQC.cxx:68:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:72:31: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:82:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:82:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:106:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:107:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:123:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:127:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:132:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:137:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:138:7: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:152:9: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGEM/PhotonMeson/Tasks/photonResoTask.cxx`

```text
PWGEM/PhotonMeson/Tasks/photonResoTask.cxx:78:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/Tasks/photonhbt.cxx`

```text
PWGEM/PhotonMeson/Tasks/photonhbt.cxx:627:128: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGEM/PhotonMeson/Tasks/photonhbt.cxx:630:128: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGEM/PhotonMeson/Tasks/prefilterPhoton.cxx`

```text
PWGEM/PhotonMeson/Tasks/prefilterPhoton.cxx:72:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:113:8: warning: constructor does not initialize these fields: ccdb, emcalGeom, mBadChannels, lookupTable1D [cppcoreguidelines-pro-type-member-init]
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:238:62: warning: do not use const_cast to remove const qualifier [cppcoreguidelines-pro-type-const-cast]
```

#### `PWGEM/Tasks/phosAlign.cxx`

```text
PWGEM/Tasks/phosAlign.cxx:57:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosAlign.cxx:197:15: warning: variable 'module' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosAlign.cxx:321:13: warning: redundant condition 'isDispOK' [bugprone-redundant-branch-condition]
```

#### `PWGEM/Tasks/phosCalibration.cxx`

```text
PWGEM/Tasks/phosCalibration.cxx:59:8: warning: constructor does not initialize these fields: ccdb, geom [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosCalibration.cxx:61:9: warning: constructor does not initialize these fields: fBC, fabsId, fBad [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosCalibration.cxx:66:5: warning: constructor does not initialize these fields: fBC [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosCalibration.cxx:67:5: warning: constructor does not initialize these fields: fBC [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosCalibration.cxx:355:15: warning: variable 'x' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosCalibration.cxx:355:18: warning: variable 'z' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGEM/Tasks/phosCellQA.cxx`

```text
PWGEM/Tasks/phosCellQA.cxx:52:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Tasks/phosCluQA.cxx`

```text
PWGEM/Tasks/phosCluQA.cxx:63:8: warning: constructor does not initialize these fields: ccdb, hRe, hMi, hReAmb, hMiAmb, hCluMul, hCluMulAmb, hCluETime, hCluETimeAmb, hCluSp, hCluSpAmb [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosCluQA.cxx:617:21: warning: variable 'mod' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosCluQA.cxx:618:19: warning: variable 'x' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosCluQA.cxx:618:22: warning: variable 'z' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGEM/Tasks/phosElId.cxx`

```text
PWGEM/Tasks/phosElId.cxx:111:9: warning: variable 'rSquared' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosElId.cxx:121:8: warning: constructor does not initialize these fields: ccdb, fSigma_dz, fSigma_dx, fMeandXPosMod, fMeandXNegMod [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosElId.cxx:412:15: warning: variable 'module' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosElId.cxx:749:15: warning: variable 'module' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosElId.cxx:1249:8: warning: constructor does not initialize these fields: ccdb, fEpSigmaPhos [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosElId.cxx:1382:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGEM/Tasks/phosElId.cxx:1498:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosElId.cxx:1708:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGEM/Tasks/phosElId.cxx:2176:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGEM/Tasks/phosNbar.cxx`

```text
PWGEM/Tasks/phosNbar.cxx:70:8: warning: constructor does not initialize these fields: ccdb, hRePP, hRePM, hMiPP, hMiPM, hSignalSP, hSignalSM, hSignalOther, hRePPDCA, hRePMDCA, hMiPPDCA, hMiPMDCA, hRePPCPA, hRePMCPA, hMiPPCPA, hMiPMCPA [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosNbar.cxx:314:12: warning: variable 'cpa' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosNbar.cxx:314:17: warning: variable 'm' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosNbar.cxx:314:20: warning: variable 'pt' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGEM/Tasks/phosNonlin.cxx`

```text
PWGEM/Tasks/phosNonlin.cxx:52:8: warning: constructor does not initialize these fields: ccdb, hReIJ, hReKL, hReMIJ, hReMKL, hMi [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosNonlin.cxx:99:9: warning: constructor does not initialize these fields: mod [cppcoreguidelines-pro-type-member-init]
PWGEM/Tasks/phosNonlin.cxx:184:9: warning: variable 'i' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosNonlin.cxx:184:12: warning: variable 'j' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosNonlin.cxx:184:15: warning: variable 'k' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosNonlin.cxx:184:18: warning: variable 'l' is not initialized [cppcoreguidelines-init-variables]
PWGEM/Tasks/phosNonlin.cxx:283:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:283:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:284:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:284:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:285:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:285:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:286:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:286:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:287:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:287:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:288:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:288:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:289:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:289:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:290:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:290:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:294:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:294:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:295:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:295:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:296:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:296:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:297:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:297:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:298:41: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGEM/Tasks/phosNonlin.cxx:298:64: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
```

#### `PWGEM/Tasks/phosPi0.cxx`

```text
PWGEM/Tasks/phosPi0.cxx:56:8: warning: constructor does not initialize these fields: ccdb, hColl, hReMod, hMiMod, hReAsym, hMiAsym, hReAll, hReDisp, hReCPV, hReBoth, hSignalAll, hPi0SignalAll, hPi0SignalCPV, hPi0SignalDisp, hPi0SignalBoth, hMiAll, hMiDisp, hMiCPV, hMiBoth, hReOneAll, hReOneDisp, hReOneCPV, hReOneBoth, hMiOneAll, hMiOneDisp, hMiOneCPV, hMiOneBoth, hReTime12, hReTime30, hReTime50, hReTime100 [cppcoreguidelines-pro-type-member-init]
```

#### `PWGEM/Tasks/phosTrigQA.cxx`

```text
PWGEM/Tasks/phosTrigQA.cxx:60:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

### PWGHF

#### `PWGHF/Core/HfMlResponseB0ToDPi.h`

```text
PWGHF/Core/HfMlResponseB0ToDPi.h:28:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseBplusToD0Pi.h`

```text
PWGHF/Core/HfMlResponseBplusToD0Pi.h:27:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseBplusToD0PiReduced.h`

```text
PWGHF/Core/HfMlResponseBplusToD0PiReduced.h:25:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseBplusToJpsiKReduced.h`

```text
PWGHF/Core/HfMlResponseBplusToJpsiKReduced.h:27:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseBsToDsPi.h`

```text
PWGHF/Core/HfMlResponseBsToDsPi.h:25:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseBsToJpsiPhiReduced.h`

```text
PWGHF/Core/HfMlResponseBsToJpsiPhiReduced.h:27:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseD0ToKPi.h`

```text
PWGHF/Core/HfMlResponseD0ToKPi.h:28:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseDplusToPiKPi.h`

```text
PWGHF/Core/HfMlResponseDplusToPiKPi.h:24:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseDsToKKPi.h`

```text
PWGHF/Core/HfMlResponseDsToKKPi.h:25:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseDstarToD0Pi.h`

```text
PWGHF/Core/HfMlResponseDstarToD0Pi.h:26:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseLbToLcPi.h`

```text
PWGHF/Core/HfMlResponseLbToLcPi.h:25:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseLcToK0sP.h`

```text
PWGHF/Core/HfMlResponseLcToK0sP.h:26:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseLcToPKPi.h`

```text
PWGHF/Core/HfMlResponseLcToPKPi.h:25:1: warning: included header map is not used directly [misc-include-cleaner]
PWGHF/Core/HfMlResponseLcToPKPi.h:26:1: warning: included header string is not used directly [misc-include-cleaner]
PWGHF/Core/HfMlResponseLcToPKPi.h:27:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseOmegacToOmegaPi.h`

```text
PWGHF/Core/HfMlResponseOmegacToOmegaPi.h:24:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseXic0ToXiPi.h`

```text
PWGHF/Core/HfMlResponseXic0ToXiPi.h:24:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseXic0ToXiPiKf.h`

```text
PWGHF/Core/HfMlResponseXic0ToXiPiKf.h:24:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseXicToPKPi.h`

```text
PWGHF/Core/HfMlResponseXicToPKPi.h:24:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/Core/HfMlResponseXicToXiPiPi.h`

```text
PWGHF/Core/HfMlResponseXicToXiPiPi.h:24:1: warning: included header vector is not used directly [misc-include-cleaner]
```

#### `PWGHF/D2H/Core/DataCreationCharmReso.h`

```text
PWGHF/D2H/Core/DataCreationCharmReso.h:64:1: warning: included header map is not used directly [misc-include-cleaner]
PWGHF/D2H/Core/DataCreationCharmReso.h:545:3: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGHF/D2H/Tasks/taskBplusReduced.cxx`

```text
PWGHF/D2H/Tasks/taskBplusReduced.cxx:572:15: warning: variable 'tpcNSigmaPi' is not initialized [cppcoreguidelines-init-variables]
PWGHF/D2H/Tasks/taskBplusReduced.cxx:572:28: warning: variable 'tofNSigmaPi' is not initialized [cppcoreguidelines-init-variables]
PWGHF/D2H/Tasks/taskBplusReduced.cxx:572:41: warning: variable 'tpcTofNSigmaPi' is not initialized [cppcoreguidelines-init-variables]
PWGHF/D2H/Tasks/taskBplusReduced.cxx:572:57: warning: variable 'tpcNSigmaKa' is not initialized [cppcoreguidelines-init-variables]
PWGHF/D2H/Tasks/taskBplusReduced.cxx:572:70: warning: variable 'tofNSigmaKa' is not initialized [cppcoreguidelines-init-variables]
PWGHF/D2H/Tasks/taskBplusReduced.cxx:572:83: warning: variable 'tpcTofNSigmaKa' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGHF/D2H/Tasks/taskPtFlucCharmHadrons.cxx`

```text
PWGHF/D2H/Tasks/taskPtFlucCharmHadrons.cxx:60:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGHF/D2H/Tasks/taskSigmac.cxx`

```text
PWGHF/D2H/Tasks/taskSigmac.cxx:719:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGHF/DataModel/DerivedTables.h`

```text
PWGHF/DataModel/DerivedTables.h:318:8: warning: no header providing "B0" is directly included [misc-include-cleaner]
```

#### `PWGHF/HFC/Macros/DhCorrelationExtraction.cxx`

```text
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:40:1: warning: constructor does not initialize these fields: fSBYield [cppcoreguidelines-pro-type-member-init]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:110:1: warning: constructor does not initialize these fields: fSBYield [cppcoreguidelines-pro-type-member-init]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:110:26: warning: calling a base constructor other than the copy constructor [bugprone-copy-constructor-init]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:216:17: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:217:17: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:218:23: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:219:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:220:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:221:24: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:223:19: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:224:20: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:226:9: warning: variable 'h2DSign' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:227:9: warning: variable 'h2DSideb' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:228:9: warning: variable 'h2DSubtr' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:230:9: warning: variable 'h2DFdTemplatePrompt' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:231:9: warning: variable 'h2DFdTemplateNonPrompt' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:233:9: warning: variable 'h1DSign' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:234:9: warning: variable 'h1DSideb' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:235:9: warning: variable 'h1DSubtr' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:236:9: warning: variable 'h1DSignNorm' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:237:9: warning: variable 'h1DSidebNorm' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:238:9: warning: variable 'h1DSubtrNorm' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:239:9: warning: variable 'h1DFdTemplatePrompt' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:240:9: warning: variable 'h1DFdTemplateNonPrompt' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:241:9: warning: variable 'h1DTemplateTotal' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:242:9: warning: variable 'h1DSubtrFdNorm' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:243:9: warning: variable 'h1DPrimaryPartCorr' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:244:9: warning: variable 'h1DAllPartCorr' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:245:9: warning: variable 'h1DSecPartFrac' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:246:9: warning: variable 'h1DSubtrNormSecPart' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:247:9: warning: variable 'h1DBaselineSubtr' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:248:9: warning: variable 'h1DReflCorr' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:249:9: warning: variable 'h1DReflCorrBaselineSubtr' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:250:9: warning: variable 'hModul' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:251:9: warning: variable 'hBeforeModulCorr' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:253:12: warning: variable 'fdPromptFrac' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:328:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:332:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:377:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:378:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:428:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:446:14: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:465:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:466:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:491:18: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:501:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:511:31: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:514:37: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:536:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:547:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:565:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:600:14: warning: variable 'baselineData' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:614:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:621:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:623:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:670:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:672:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:674:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:717:12: warning: variable 'baselineData' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:717:26: warning: variable 'baselineDataErr' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:718:21: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:727:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:736:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:745:24: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:749:38: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:798:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:807:30: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:835:34: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:836:47: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:856:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:857:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:928:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:960:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:961:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:962:22: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:963:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:977:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:980:12: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1029:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1031:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1034:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1036:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1038:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1040:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1046:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1048:17: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1051:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1053:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1055:19: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1057:35: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1083:9: warning: variable 'binExtPoolMin' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1084:9: warning: variable 'binExtPoolMax' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1143:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1144:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1145:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1146:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1147:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1191:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1193:11: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1225:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1227:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1233:9: warning: variable 'binExtPoolMin' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1234:9: warning: variable 'binExtPoolMax' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1281:12: warning: variable 'reflectedContent' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1281:30: warning: variable 'reflectedContentError' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1310:11: warning: variable 'j2' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1334:15: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1338:12: warning: variable 'promptFraction' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1384:12: warning: variable 'baseline' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1464:12: warning: variable 'errBaseline' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGHF/HFC/Macros/DhCorrelationFitter.cxx`

```text
PWGHF/HFC/Macros/DhCorrelationFitter.cxx:810:12: warning: variable 'baseline' is not initialized [cppcoreguidelines-init-variables]
PWGHF/HFC/Macros/DhCorrelationFitter.cxx:883:12: warning: variable 'errBaseline' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGHF/HFC/Macros/ExtractOutputCorrel.C`

```text
PWGHF/HFC/Macros/ExtractOutputCorrel.C:165:26: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/ExtractOutputCorrel.C:165:39: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/ExtractOutputCorrel.C:166:39: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/ExtractOutputCorrel.C:166:52: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/ExtractOutputCorrel.C:167:35: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/ExtractOutputCorrel.C:167:48: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/ExtractOutputCorrel.C:168:48: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/ExtractOutputCorrel.C:168:61: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `PWGHF/HFC/Macros/FitCorrel.C`

```text
PWGHF/HFC/Macros/FitCorrel.C:113:30: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:128:35: warning: comparison of integers of different signs: 'size_type' (aka 'unsigned long') and 'const int' [clang-diagnostic-sign-compare]
PWGHF/HFC/Macros/FitCorrel.C:132:25: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:156:26: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:159:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:159:31: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:160:27: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:160:40: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:161:31: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:161:44: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:172:35: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:172:47: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:183:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:184:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:185:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:186:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:187:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:188:15: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:189:26: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:190:26: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/FitCorrel.C:196:43: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/FitCorrel.C:198:43: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/FitCorrel.C:201:67: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/FitCorrel.C:247:52: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/FitCorrel.C:248:56: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/FitCorrel.C:268:12: warning: Value stored to 'fFit' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGHF/HFC/Macros/FitCorrel.C:268:12: warning: unused variable 'fFit' [clang-diagnostic-unused-variable]
PWGHF/HFC/Macros/FitCorrel.C:274:14: warning: Value stored to 'tpT' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGHF/HFC/Macros/FitCorrel.C:274:14: warning: unused variable 'tpT' [clang-diagnostic-unused-variable]
PWGHF/HFC/Macros/FitCorrel.C:400:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/FitCorrel.C:401:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/FitCorrel.C:402:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/FitCorrel.C:403:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/HFC/Macros/FitCorrel.C:404:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGHF/HFC/TableProducer/correlatorDplusDplusReduced.cxx`

```text
PWGHF/HFC/TableProducer/correlatorDplusDplusReduced.cxx:52:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGHF/HFC/Tasks/taskCorrelationDsHadrons.cxx`

```text
PWGHF/HFC/Tasks/taskCorrelationDsHadrons.cxx:409:101: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGHF/HFC/Tasks/taskCorrelationDsHadrons.cxx:412:111: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGHF/HFC/Tasks/taskCorrelationDsHadrons.cxx:431:149: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGHF/HFC/Tasks/taskCorrelationDsHadrons.cxx:434:116: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGHF/HFC/Tasks/taskCorrelationDsHadrons.cxx:434:263: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGHF/HFC/Tasks/taskCorrelationDsHadrons.cxx:436:128: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGHF/HFC/Tasks/taskCorrelationDsHadrons.cxx:439:116: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGHF/HFC/Tasks/taskCorrelationDsHadrons.cxx:439:242: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
```

#### `PWGHF/HFC/Tasks/taskFlow.cxx`

```text
PWGHF/HFC/Tasks/taskFlow.cxx:406:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:406:112: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:406:155: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:407:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:407:112: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:407:155: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:408:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:408:111: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:408:154: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:409:70: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:409:115: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:409:158: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:410:70: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:410:115: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:410:158: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:411:70: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:411:115: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:411:158: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:412:70: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:412:115: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:412:158: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:413:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:413:118: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:413:161: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:485:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/HFC/Tasks/taskFlow.cxx:1281:15: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGHF/HFL/Tasks/taskElectronWeakBoson.cxx`

```text
PWGHF/HFL/Tasks/taskElectronWeakBoson.cxx:179:92: warning: both sides of overloaded operator are equivalent [misc-redundant-expression]
```

#### `PWGHF/HFL/Tasks/taskSingleMuonMultMc.cxx`

```text
PWGHF/HFL/Tasks/taskSingleMuonMultMc.cxx:65:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGHF/HFL/Tasks/taskSingleMuonSource.cxx`

```text
PWGHF/HFL/Tasks/taskSingleMuonSource.cxx:75:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGHF/Macros/computeFonllPlusPythiaPredictions.C`

```text
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:31:10: error: 'Pythia8/Pythia.h' file not found [clang-diagnostic-error]
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:36:1: warning: included header map is not used directly [misc-include-cleaner]
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:39:1: warning: included header vector is not used directly [misc-include-cleaner]
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:321:80: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx`

```text
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1086:13: warning: variable 'decayLxyLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1086:26: warning: variable 'errDecayLxyLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1090:13: warning: variable 'decayLxyCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1090:27: warning: variable 'errDecayLxyCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1094:13: warning: variable 'decayLxyOmegac0' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1094:30: warning: variable 'errDecayLxyOmegac0' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1330:13: warning: variable 'massLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1330:22: warning: variable 'sigLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1366:13: warning: variable 'massCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1366:23: warning: variable 'sigCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1406:13: warning: variable 'massXiC0' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1406:23: warning: variable 'sigXiC0' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1554:13: warning: variable 'decayLxyLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1554:26: warning: variable 'errDecayLxyLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1558:13: warning: variable 'decayLxyCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1558:27: warning: variable 'errDecayLxyCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1562:13: warning: variable 'decayLxyXic0' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1562:27: warning: variable 'errDecayLxyXic0' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1762:13: warning: variable 'massLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1762:22: warning: variable 'sigLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1797:13: warning: variable 'massCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1797:23: warning: variable 'sigCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1798:13: warning: variable 'massCascrej' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1798:26: warning: variable 'sigCascrej' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1835:13: warning: variable 'massOmegaKa' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1835:26: warning: variable 'sigOmegaKa' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1936:13: warning: variable 'decayLxyLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1936:26: warning: variable 'errDecayLxyLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1938:13: warning: variable 'decayLxyCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1938:27: warning: variable 'errDecayLxyCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1940:13: warning: variable 'decayLxyOmegaKa' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1940:30: warning: variable 'errDecayLxyOmegaKa' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx`

```text
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:86:8: warning: constructor does not initialize these fields: lut, pdgIdOfV0DauPos, pdgIdOfV0DauNeg, pdgIdOfBach, pdgIdOfCharmBach, pdgIdOfAntiV0DauPos, pdgIdOfAntiV0DauNeg, pdgIdOfAntiBach, pdgIdOfAntiCharmBach, pdgIdOfV0, pdgIdOfCascade, pdgIdOfCharmBaryon, trackPidOfCascade, massOfV0DauPos, massOfV0DauNeg, massOfBach, massOfCharmBach, massOfV0, massOfCascade, massOfCharmBaryon [cppcoreguidelines-pro-type-member-init]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:664:7: warning: uninitialized record type: 'pVecCascAsD' [cppcoreguidelines-pro-type-member-init]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:664:7: warning: uninitialized record type: 'pVecCharmBachAsD' [cppcoreguidelines-pro-type-member-init]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:729:13: warning: variable 'phi' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:729:18: warning: variable 'theta' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:982:13: warning: variable 'massLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:982:22: warning: variable 'sigMassLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1015:13: warning: variable 'massCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1015:23: warning: variable 'sigMassCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1015:36: warning: variable 'massCascRej' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1015:49: warning: variable 'sigMassCascRej' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1064:13: warning: variable 'massCharmBaryon' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1064:30: warning: variable 'sigMassCharmBaryon' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1142:7: warning: uninitialized record type: 'impactParameterV0DauPos' [cppcoreguidelines-pro-type-member-init]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1143:7: warning: uninitialized record type: 'impactParameterV0DauNeg' [cppcoreguidelines-pro-type-member-init]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1144:7: warning: uninitialized record type: 'impactParameterBach' [cppcoreguidelines-pro-type-member-init]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1183:13: warning: variable 'decayLXYV0' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1183:25: warning: variable 'errDecayLXYV0' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1186:13: warning: variable 'decayLXYCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1186:27: warning: variable 'errDecayLXYCasc' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1189:13: warning: variable 'decayLXYCharmBaryon' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1189:34: warning: variable 'errDecayLXYCharmBaryon' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1197:14: warning: variable 'phiCharmBaryon' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:1197:30: warning: variable 'thetaCharmBaryon' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGHF/TableProducer/candidateSelectorCd.cxx`

```text
PWGHF/TableProducer/candidateSelectorCd.cxx:317:34: warning: variable 'pidTrackPos1Deuteron' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorCd.cxx:318:34: warning: variable 'pidTrackPos2Deuteron' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorCd.cxx:319:34: warning: variable 'pidTrackPos1Pion' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorCd.cxx:320:34: warning: variable 'pidTrackPos2Pion' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorCd.cxx:321:34: warning: variable 'pidTrackNegKaon' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGHF/TableProducer/candidateSelectorXicToPKPi.cxx`

```text
PWGHF/TableProducer/candidateSelectorXicToPKPi.cxx:317:34: warning: variable 'pidTrackPos1Proton' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorXicToPKPi.cxx:318:34: warning: variable 'pidTrackPos2Proton' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorXicToPKPi.cxx:319:34: warning: variable 'pidTrackPos1Pion' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorXicToPKPi.cxx:320:34: warning: variable 'pidTrackPos2Pion' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorXicToPKPi.cxx:321:34: warning: variable 'pidTrackNegKaon' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGHF/TableProducer/candidateSelectorXicToXiPiPi.cxx`

```text
PWGHF/TableProducer/candidateSelectorXicToXiPiPi.cxx:607:32: warning: variable 'statusPidPi0' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorXicToXiPiPi.cxx:608:32: warning: variable 'statusPidPi1' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorXicToXiPiPi.cxx:609:32: warning: variable 'statusPidPiXi' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorXicToXiPiPi.cxx:610:32: warning: variable 'statusPidPrLam' is not initialized [cppcoreguidelines-init-variables]
PWGHF/TableProducer/candidateSelectorXicToXiPiPi.cxx:611:32: warning: variable 'statusPidPiLam' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGHF/TableProducer/mcPidTof.cxx`

```text
PWGHF/TableProducer/mcPidTof.cxx:607:11: warning: Value stored to 'weight' is never read [clang-analyzer-deadcode.DeadStores]
PWGHF/TableProducer/mcPidTof.cxx:769:34: warning: member 'prodPostCalib' of type 'const std::vector<std::string>' (aka 'const vector<basic_string<char>>') is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGHF/TableProducer/mcPidTof.cxx:976:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/TableProducer/mcPidTof.cxx:977:34: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/TableProducer/mcPidTof.cxx:984:33: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGHF/TableProducer/mcPidTof.cxx:985:34: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `PWGHF/TableProducer/trackIndexSkimCreator.cxx`

```text
PWGHF/TableProducer/trackIndexSkimCreator.cxx:2074:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/TableProducer/trackIndexSkimCreator.cxx:2578:27: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/TableProducer/trackIndexSkimCreator.cxx:2841:23: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/TableProducer/trackIndexSkimCreator.cxx:2870:23: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/TableProducer/trackIndexSkimCreator.cxx:3116:23: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/TableProducer/trackIndexSkimCreator.cxx:3145:23: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/TableProducer/trackIndexSkimCreator.cxx:4111:17: warning: uninitialized record type: 'dcaInfoXi' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGHF/Tasks/taskMcValidation.cxx`

```text
PWGHF/Tasks/taskMcValidation.cxx:224:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:224:85: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:224:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:225:94: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:225:119: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:228:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:228:86: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:228:118: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:229:94: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:229:119: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:233:68: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:234:95: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:238:121: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:239:125: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:240:124: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:241:120: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:242:125: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:243:127: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:244:131: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:245:130: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:246:126: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:247:131: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:250:120: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:251:124: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:252:123: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:253:119: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:254:124: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:257:163: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:258:167: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:259:166: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:260:162: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:261:167: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:262:169: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:263:173: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:264:172: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:265:168: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:266:173: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:790:96: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:790:213: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:791:96: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:791:213: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:792:96: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:792:213: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:793:96: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:793:213: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:794:124: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:794:229: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:795:124: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:795:229: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:796:124: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:796:229: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:797:114: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:797:207: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:799:115: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:799:144: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:799:259: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:799:280: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:801:115: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:801:144: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:801:253: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:801:274: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:804:115: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:804:150: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:804:268: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:804:289: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:805:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:805:152: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:805:257: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:805:278: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:806:141: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:806:176: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:806:272: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:806:293: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:810:97: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:810:214: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:811:97: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:811:214: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:812:97: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:812:214: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:813:97: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:813:214: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:814:125: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:814:230: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:815:125: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:815:230: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:816:125: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:816:230: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:817:115: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:817:208: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:819:116: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:819:145: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:819:260: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:819:281: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:821:116: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:821:145: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:821:254: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:821:275: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:824:116: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:824:151: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:824:269: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:824:290: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:825:118: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:825:153: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:825:258: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:825:279: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:826:142: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:826:177: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:826:273: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskMcValidation.cxx:826:294: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGHF/Tasks/taskSelOptimisation.cxx`

```text
PWGHF/Tasks/taskSelOptimisation.cxx:144:91: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:145:101: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:149:105: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:153:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:157:109: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:161:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:167:91: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:168:101: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:172:105: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:176:109: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:180:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGHF/Tasks/taskSelOptimisation.cxx:292:53: warning: comparison of integers of different signs: 'int' and 'unsigned long long' [clang-diagnostic-sign-compare]
PWGHF/Tasks/taskSelOptimisation.cxx:295:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/Tasks/taskSelOptimisation.cxx:305:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/Tasks/taskSelOptimisation.cxx:316:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/Tasks/taskSelOptimisation.cxx:348:53: warning: comparison of integers of different signs: 'int' and 'unsigned long long' [clang-diagnostic-sign-compare]
PWGHF/Tasks/taskSelOptimisation.cxx:351:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/Tasks/taskSelOptimisation.cxx:367:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGHF/Tasks/taskSelOptimisation.cxx:384:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

### PWGJE

#### `PWGJE/Core/FastJetUtilities.h`

```text
PWGJE/Core/FastJetUtilities.h:56:3: warning: annotate this function with 'override' or (rarely) 'final' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGJE/Core/JetDerivedDataUtilities.h`

```text
PWGJE/Core/JetDerivedDataUtilities.h:741:10: warning: variable 'end' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Core/JetMatchingUtilities.h`

```text
PWGJE/Core/JetMatchingUtilities.h:549:9: warning: variable 'ptSumBase' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Core/JetMatchingUtilities.h:550:9: warning: variable 'ptSumTag' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Core/JetTaggingUtilities.h`

```text
PWGJE/Core/JetTaggingUtilities.h:566:11: warning: variable 'varSignImpSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Core/JetTaggingUtilities.h:879:7: warning: uninitialized record type: 'posi' [cppcoreguidelines-pro-type-member-init]
PWGJE/Core/JetTaggingUtilities.h:879:7: warning: uninitialized record type: 'posj' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/DataModel/EMCALClusterDefinition.h`

```text
PWGJE/DataModel/EMCALClusterDefinition.h:31:8: warning: constructor does not initialize these fields: algorithm [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/DataModel/Jet.h`

```text
PWGJE/DataModel/Jet.h:179:1: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
```

#### `PWGJE/JetFinders/jetFinder.h`

```text
PWGJE/JetFinders/jetFinder.h:49:8: warning: constructor does not initialize these fields: pdgDatabase [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/JetFinders/jetFinderHF.h`

```text
PWGJE/JetFinders/jetFinderHF.h:50:8: warning: constructor does not initialize these fields: pdgDatabase [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/JetFinders/jetFinderHFHFBar.h`

```text
PWGJE/JetFinders/jetFinderHFHFBar.h:50:8: warning: constructor does not initialize these fields: pdgDatabase [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/JetFinders/jetFinderV0.h`

```text
PWGJE/JetFinders/jetFinderV0.h:46:8: warning: constructor does not initialize these fields: pdgDatabase, candIndex [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/TableProducer/derivedDataProducer.cxx`

```text
PWGJE/TableProducer/derivedDataProducer.cxx:76:8: warning: constructor does not initialize these fields: ccdb, lut, pdgDatabase, runNumber, hadronicRate, withCollisionAssociator [cppcoreguidelines-pro-type-member-init]
PWGJE/TableProducer/derivedDataProducer.cxx:491:11: warning: variable 'sigmaDCAXYZ2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/TableProducer/derivedDataProducer.cxx:519:17: warning: variable 'sigmaDCAXYZ2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/TableProducer/derivedDataProducer.cxx:540:17: warning: variable 'sigmaDCAXYZ' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/TableProducer/derivedDataWriter.cxx`

```text
PWGJE/TableProducer/derivedDataWriter.cxx:50:8: warning: constructor does not initialize these fields: precisionPositionMask, precisionMomentumMask [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/TableProducer/emcalClusterHadronicCorrectionTask.cxx`

```text
PWGJE/TableProducer/emcalClusterHadronicCorrectionTask.cxx:110:14: warning: variable 'clusterE1' is not initialized [cppcoreguidelines-init-variables]
PWGJE/TableProducer/emcalClusterHadronicCorrectionTask.cxx:111:14: warning: variable 'clusterE2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/TableProducer/emcalClusterHadronicCorrectionTask.cxx:112:14: warning: variable 'clusterEAll1' is not initialized [cppcoreguidelines-init-variables]
PWGJE/TableProducer/emcalClusterHadronicCorrectionTask.cxx:113:14: warning: variable 'clusterEAll2' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/TableProducer/emcalCorrectionTask.cxx`

```text
PWGJE/TableProducer/emcalCorrectionTask.cxx:95:8: warning: constructor does not initialize these fields: mCcdbManager, geometry, mArrGainCalibDiff [cppcoreguidelines-pro-type-member-init]
PWGJE/TableProducer/emcalCorrectionTask.cxx:1551:26: warning: loop variable has narrower type 'uint16_t' than iteration's upper bound 'size_type' [bugprone-too-small-loop-variable]
```

#### `PWGJE/TableProducer/eventwiseConstituentSubtractor.cxx`

```text
PWGJE/TableProducer/eventwiseConstituentSubtractor.cxx:43:8: warning: constructor does not initialize these fields: pdgDatabase [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/TableProducer/jetTaggerHF.cxx`

```text
PWGJE/TableProducer/jetTaggerHF.cxx:282:15: warning: variable 'dbRange' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/TableProducer/mcOutlierRejector.cxx`

```text
PWGJE/TableProducer/mcOutlierRejector.cxx:79:34: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
```

#### `PWGJE/TableProducer/rhoEstimator.cxx`

```text
PWGJE/TableProducer/rhoEstimator.cxx:45:8: warning: constructor does not initialize these fields: bkgPhiMax_, bkgPhiMin_, pdgDatabase [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/TableProducer/secondaryVertexReconstruction.cxx`

```text
PWGJE/TableProducer/secondaryVertexReconstruction.cxx:50:1: warning: included header utility is not used directly [misc-include-cleaner]
PWGJE/TableProducer/secondaryVertexReconstruction.cxx:59:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGJE/TableProducer/secondaryVertexReconstruction.cxx:235:14: warning: variable 'phi' is not initialized [cppcoreguidelines-init-variables]
PWGJE/TableProducer/secondaryVertexReconstruction.cxx:235:19: warning: variable 'theta' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Tasks/bjetTaggingGnn.cxx`

```text
PWGJE/Tasks/bjetTaggingGnn.cxx:122:8: warning: constructor does not initialize these fields: pdg, ccdb, trackSelectionBits [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/chargedJetHadron.cxx`

```text
PWGJE/Tasks/chargedJetHadron.cxx:39:1: warning: included header limits is not used directly [misc-include-cleaner]
```

#### `PWGJE/Tasks/emcCellMonitor.cxx`

```text
PWGJE/Tasks/emcCellMonitor.cxx:125:11: warning: variable 'bcid' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcCellMonitor.cxx:135:11: warning: variable 'bcid' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcCellMonitor.cxx:283:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGJE/Tasks/emcClusterMonitor.cxx`

```text
PWGJE/Tasks/emcClusterMonitor.cxx:148:11: warning: variable 'bcid' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcClusterMonitor.cxx:158:11: warning: variable 'bcid' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcClusterMonitor.cxx:207:5: warning: uninitialized record type: 'numberOfClustersSM' [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/emcClusterMonitor.cxx:314:5: warning: uninitialized record type: 'numberOfClustersSM' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/emcEventSelectionQA.cxx`

```text
PWGJE/Tasks/emcEventSelectionQA.cxx:53:13: warning: member 'mRun3MinNumber' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGJE/Tasks/emcTmMonitor.cxx`

```text
PWGJE/Tasks/emcTmMonitor.cxx:188:11: warning: variable 'bcid' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:198:11: warning: variable 'bcid' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:248:14: warning: variable 'trackEta' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:248:24: warning: variable 'trackPhi' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:287:13: warning: variable 'dEta' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:287:19: warning: variable 'dPhi' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:287:25: warning: variable 'pT' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:287:29: warning: variable 'abs_p' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:287:36: warning: variable 'trackEta' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:287:46: warning: variable 'trackPhi' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:287:56: warning: variable 'nSigmaEl' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcTmMonitor.cxx:288:11: warning: variable 'supermoduleID' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Tasks/emcalGammaGammaBcWise.cxx`

```text
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:131:8: warning: constructor does not initialize these fields: emcalGeom [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx`

```text
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:146:3: warning: constructor does not initialize these fields: row, col, supermodulecategory [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:195:8: warning: constructor does not initialize these fields: NAcceptanceCategories [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:368:9: warning: variable 'row' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:368:14: warning: variable 'col' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:405:9: warning: variable 'row' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:405:14: warning: variable 'col' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Tasks/fullJetSpectra.cxx`

```text
PWGJE/Tasks/fullJetSpectra.cxx:61:8: warning: constructor does not initialize these fields: pdgDatabase, ccdb [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/fullJetSpectra.cxx:134:15: warning: member 'kLeadingTrackPtMinThreshold' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/fullJetSpectra.cxx:135:15: warning: member 'kLeadingTrackPtMaxThreshold' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/fullJetSpectra.cxx:136:15: warning: member 'kLeadingClusterPtMinThreshold' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/fullJetSpectra.cxx:137:15: warning: member 'kLeadingClusterPtMaxThreshold' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/fullJetSpectra.cxx:1384:7: warning: Value stored to 'eventAccepted' is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/fullJetSpectra.cxx:1388:7: warning: Value stored to 'eventAccepted' is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/fullJetSpectra.cxx:1393:7: warning: Value stored to 'eventAccepted' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGJE/Tasks/fullJetTriggerQATask.cxx`

```text
PWGJE/Tasks/fullJetTriggerQATask.cxx:822:5: warning: uninitialized record type: 'foundMaxJet' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/gammaJetTreeProducer.cxx`

```text
PWGJE/Tasks/gammaJetTreeProducer.cxx:73:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/gammaJetTreeProducer.cxx:112:13: warning: member 'kMaxRecursionDepth' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGJE/Tasks/hadronPhotonCorrelation.cxx`

```text
PWGJE/Tasks/hadronPhotonCorrelation.cxx:60:8: warning: constructor does not initialize these fields: ptMinTrig, ptMaxTrig, ptMinAssoc, ptMaxAssoc, pdg [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:74:13: warning: member 'pidCodeHadronCut' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:75:13: warning: member 'pythiaCodeIncomingHard' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:76:13: warning: member 'pythiaCodeOutgoingHard' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:77:13: warning: member 'pythiaCodeOutgoingDiff' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:734:11: warning: variable 'photonGeneration' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Tasks/hfDebug.cxx`

```text
PWGJE/Tasks/hfDebug.cxx:92:13: warning: member 'nCycles' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGJE/Tasks/jetChCorr.cxx`

```text
PWGJE/Tasks/jetChCorr.cxx:59:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/jetChargedV2.cxx`

```text
PWGJE/Tasks/jetChargedV2.cxx:55:8: warning: constructor does not initialize these fields: detId, refAId, refBId [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/jetChargedV2.cxx:909:18: warning: variable 'phiMinusPsi2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:922:18: warning: variable 'phiMinusPsi3' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:987:18: warning: variable 'phiMinusPsi2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:1000:18: warning: variable 'phiMinusPsi3' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:1145:18: warning: variable 'corrTagjetpt' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:1365:16: warning: variable 'phiMinusPsi2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:1392:16: warning: variable 'phiMinusPsi3' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:1496:16: warning: variable 'phiMinusPsi2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:1523:16: warning: variable 'phiMinusPsi3' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:1717:18: warning: variable 'phiMinusPsi2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:1734:18: warning: variable 'phiMinusPsi3' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:1760:16: warning: variable 'rcPhiPsi2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:2011:18: warning: variable 'phiMinusPsi2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:2027:18: warning: variable 'phiMinusPsi3' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:2053:16: warning: variable 'rcPhiPsi2' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetChargedV2.cxx:2248:9: warning: Value stored to 'leadingJetPt' is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/jetChargedV2.cxx:2315:13: warning: variable 'tempparaA' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Tasks/jetD0AngSubstructure.cxx`

```text
PWGJE/Tasks/jetD0AngSubstructure.cxx:85:8: warning: constructor does not initialize these fields: angularity [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/jetFinderFullQA.cxx`

```text
PWGJE/Tasks/jetFinderFullQA.cxx:49:8: warning: constructor does not initialize these fields: pdgDatabase [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/jetFinderQA.cxx`

```text
PWGJE/Tasks/jetFinderQA.cxx:1265:13: warning: Variable 'pt' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetFinderQA.cxx:1271:13: warning: Variable 'pt' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetFinderQA.cxx:1277:13: warning: Variable 'pt' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGJE/Tasks/jetFormationTimeReclustering.cxx`

```text
PWGJE/Tasks/jetFormationTimeReclustering.cxx:103:8: warning: constructor does not initialize these fields: pdg, leadingConstituentPt, ptJet, phiJet, etaJet [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/jetFragmentation.cxx`

```text
PWGJE/Tasks/jetFragmentation.cxx:1731:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGJE/Tasks/jetHadronRecoil.cxx`

```text
PWGJE/Tasks/jetHadronRecoil.cxx:53:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/jetHadronRecoil.cxx:255:10: warning: variable 'isSigCol' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetHadronRecoil.cxx:321:9: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:374:11: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:378:11: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:394:10: warning: variable 'isSigCol' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetHadronRecoil.cxx:460:9: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:512:11: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:516:11: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:532:10: warning: variable 'isSigCol' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Tasks/jetLundPlane.cxx`

```text
PWGJE/Tasks/jetLundPlane.cxx:207:72: warning: forwarding reference parameter 'constituents' is never forwarded inside the function body [cppcoreguidelines-missing-std-forward]
```

#### `PWGJE/Tasks/jetPlanarFlow.cxx`

```text
PWGJE/Tasks/jetPlanarFlow.cxx:90:8: warning: constructor does not initialize these fields: precisionMask [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/jetSpectraEseTask.cxx`

```text
PWGJE/Tasks/jetSpectraEseTask.cxx:66:8: warning: constructor does not initialize these fields: ccdb, pdg [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/jetSpectraEseTask.cxx:1013:5: warning: uninitialized record type: 'localPlane' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/jetSubstructure.cxx`

```text
PWGJE/Tasks/jetSubstructure.cxx:60:8: warning: constructor does not initialize these fields: pdg, angularity, leadingConstituentPt, perpConeRho [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/jetTaggerHFQA.cxx`

```text
PWGJE/Tasks/jetTaggerHFQA.cxx:573:15: warning: variable 'varImpXY' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:573:25: warning: variable 'varSignImpXY' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:573:39: warning: variable 'varImpXYSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:573:52: warning: variable 'varSignImpXYSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:585:15: warning: variable 'varImpZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:585:24: warning: variable 'varSignImpZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:585:37: warning: variable 'varImpZSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:585:49: warning: variable 'varSignImpZSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:597:15: warning: variable 'varImpXYZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:597:26: warning: variable 'varSignImpXYZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:597:41: warning: variable 'varImpXYZSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:597:55: warning: variable 'varSignImpXYZSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:679:33: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:679:74: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:679:114: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:679:158: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:680:32: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:680:72: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:680:111: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:680:154: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:681:34: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:681:76: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:681:117: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:681:162: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:705:15: warning: variable 'varImpXY' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:705:25: warning: variable 'varSignImpXY' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:705:39: warning: variable 'varImpXYSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:705:52: warning: variable 'varSignImpXYSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:727:15: warning: variable 'varImpZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:727:24: warning: variable 'varSignImpZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:727:37: warning: variable 'varImpZSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:727:49: warning: variable 'varSignImpZSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:747:15: warning: variable 'varImpXYZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:747:26: warning: variable 'varSignImpXYZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:747:41: warning: variable 'varImpXYZSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:747:55: warning: variable 'varSignImpXYZSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:1121:13: warning: variable 'varImpXY' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:1121:23: warning: variable 'varImpXYSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:1121:36: warning: variable 'varImpZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:1121:45: warning: variable 'varImpZSig' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:1121:57: warning: variable 'varImpXYZ' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/jetTaggerHFQA.cxx:1121:68: warning: variable 'varImpXYZSig' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Tasks/jetValidationQA.cxx`

```text
PWGJE/Tasks/jetValidationQA.cxx:319:8: warning: constructor does not initialize these fields: trackSelection [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/mcGeneratorStudies.cxx`

```text
PWGJE/Tasks/mcGeneratorStudies.cxx:84:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGJE/Tasks/nucleiInJets.cxx`

```text
PWGJE/Tasks/nucleiInJets.cxx:68:8: warning: constructor does not initialize these fields: ccdb, pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/photonChargedTriggerCorrelation.cxx`

```text
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:82:8: warning: constructor does not initialize these fields: etaMax, ccdb, pdg, h1PtInvEffTrigger, h1PtInvEffHadron, h1PtInvEffPipm, h1PtInvEffPhotonPCM [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:173:17: warning: member 'noLaterThanCcdb' of type 'const int64_t' (aka 'const long') is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:278:18: warning: member 'zPvRoundingErrorAdjust' of type 'const double' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:674:39: warning: forwarding reference parameter 'funcPlain' is never forwarded inside the function body [cppcoreguidelines-missing-std-forward]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:686:51: warning: forwarding reference parameter 'funcCorrelation' is never forwarded inside the function body [cppcoreguidelines-missing-std-forward]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:698:41: warning: forwarding reference parameter 'funcMixing' is never forwarded inside the function body [cppcoreguidelines-missing-std-forward]
```

#### `PWGJE/Tasks/photonChargedTriggerProducer.cxx`

```text
PWGJE/Tasks/photonChargedTriggerProducer.cxx:50:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/photonIsolationQA.cxx`

```text
PWGJE/Tasks/photonIsolationQA.cxx:367:12: warning: variable 'updated' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Tasks/recoilJets.cxx`

```text
PWGJE/Tasks/recoilJets.cxx:98:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGJE/Tasks/recoilJets.cxx:234:23: warning: member 'axis' of type 'const AxisObject &' is a reference [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/recoilJets.cxx:234:23: warning: member 'axis' of type 'const o2::framework::AxisSpec &' is a reference [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGJE/Tasks/recoilJets.cxx:234:23: warning: member 'axis' of type 'const o2::framework::Configurable<std::vector<double>, o2::framework::kAxisSpec> &' is a reference [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGJE/Tasks/statPromptPhoton.cxx`

```text
PWGJE/Tasks/statPromptPhoton.cxx:310:12: warning: variable 'eta_trigger' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/statPromptPhoton.cxx:310:25: warning: variable 'phi_trigger' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/statPromptPhoton.cxx:824:16: warning: variable 'etaT' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/statPromptPhoton.cxx:824:22: warning: variable 'phiT' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/statPromptPhoton.cxx:1300:16: warning: variable 'etaT' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/statPromptPhoton.cxx:1300:22: warning: variable 'phiT' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/statPromptPhoton.cxx:1534:13: warning: Value stored to 'chase' is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/statPromptPhoton.cxx:1650:13: warning: Value stored to 'chase' is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/statPromptPhoton.cxx:1727:16: warning: variable 'etaT' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/statPromptPhoton.cxx:1727:22: warning: variable 'phiT' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGJE/Tasks/taskEmcExtensiveMcQa.cxx`

```text
PWGJE/Tasks/taskEmcExtensiveMcQa.cxx:73:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/trackEfficiency.cxx`

```text
PWGJE/Tasks/trackEfficiency.cxx:47:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGJE/Tasks/v0QA.cxx`

```text
PWGJE/Tasks/v0QA.cxx:879:12: warning: variable 'pthard' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/v0QA.cxx:879:20: warning: variable 'etahard' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/v0QA.cxx:879:29: warning: variable 'ptsoft' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/v0QA.cxx:896:12: warning: variable 'sharedDaughterPt' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/v0QA.cxx:966:12: warning: variable 'pthard' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/v0QA.cxx:966:20: warning: variable 'ptsoft' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/v0QA.cxx:984:12: warning: variable 'sharedDaughterPt' is not initialized [cppcoreguidelines-init-variables]
PWGJE/Tasks/v0QA.cxx:1604:11: warning: Value stored to 'pdg' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/v0QA.cxx:1641:13: warning: Value stored to 'pdg' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/v0QA.cxx:1686:17: warning: Value stored to 'pdg' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
```

### PWGLF

#### `PWGLF/DataModel/LFStrangenessPIDTables.h`

```text
PWGLF/DataModel/LFStrangenessPIDTables.h:61:32: warning: casting (double + 0.5) to integer leads to incorrect rounding; consider using lround (#include <cmath>) instead [bugprone-incorrect-roundings]
```

#### `PWGLF/TableProducer/Common/epvector.cxx`

```text
PWGLF/TableProducer/Common/epvector.cxx:62:8: warning: constructor does not initialize these fields: ccdb, offsetFT0, offsetFV0, gainprofile, hrecentere, shiftprofile, shiftprofile2, shiftprofile3, shiftprofile4, shiftprofile5 [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Common/kinkBuilder.cxx`

```text
PWGLF/TableProducer/Common/kinkBuilder.cxx:73:8: warning: constructor does not initialize these fields: mothTrackID, daugTrackID, collisionID, mothSign [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Common/kinkBuilder.cxx:101:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, mBz, mBBparamsDaug [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Common/kinkBuilder.cxx:310:7: warning: uninitialized record type: 'dcaInfoMoth' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Common/kinkBuilder.cxx:329:7: warning: uninitialized record type: 'dcaInfoDaug' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Common/lfTPCPID.cxx`

```text
PWGLF/TableProducer/Common/lfTPCPID.cxx:91:21: warning: member 'name' of type 'const std::string' (aka 'const basic_string<char>') is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/TableProducer/Common/lfTPCPID.cxx:443:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Common/mcCentrality.cxx`

```text
PWGLF/TableProducer/Common/mcCentrality.cxx:48:8: warning: constructor does not initialize these fields: ccdb, pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Common/spvector.cxx`

```text
PWGLF/TableProducer/Common/spvector.cxx:66:8: warning: constructor does not initialize these fields: ccdb, gainprofile, gainprofilevxy, hrecentereSpA, hrecenterecentSpA, hrecenterevxSpA, hrecenterevySpA, hrecenterevzSpA, shiftprofileA, shiftprofileC [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Common/zdcSP.cxx`

```text
PWGLF/TableProducer/Common/zdcSP.cxx:61:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Common/zdcvector.cxx`

```text
PWGLF/TableProducer/Common/zdcvector.cxx:58:8: warning: constructor does not initialize these fields: ccdb, gainprofile, gainprofilevxy [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Common/zdcvector.cxx:343:9: warning: Value stored to 'qxZDCA' is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/TableProducer/Common/zdcvector.cxx:344:9: warning: Value stored to 'qxZDCC' is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/TableProducer/Common/zdcvector.cxx:345:9: warning: Value stored to 'qyZDCA' is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/TableProducer/Common/zdcvector.cxx:346:9: warning: Value stored to 'qyZDCC' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx`

```text
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:165:8: warning: constructor does not initialize these fields: m_ccdb, m_runNumber, m_d_bz, m_BBparamsDe, m_BBparamsHe [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx`

```text
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:102:8: warning: constructor does not initialize these fields: mRunNumber, d_bz, ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:221:10: warning: constructor does not initialize these fields: label, genCt, genPhi, genEta, genRapidity, genMomProton, genMomPion, genMomDeuteron, genPtProton, genPtPion, genPtDeuteron, isTrueH3L, isTrueAntiH3L, isReco, motherPdgCode, daughterPrPdgCode, daughterPiPdgCode, daughterDePdgCode, isDeuteronPrimary, survivedEventSel [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:556:11: warning: variable 'magField' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:735:13: warning: variable 'tofNSigmaDeuteron' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:1341:11: warning: variable 'bin_Radius' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:1341:23: warning: variable 'bin_Phi' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/Nuspex/ebyeMaker.cxx`

```text
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:208:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, dBz, nTrackletsColl, nTracksColl, nChPartGen, nTracksCollFull, ptMin, ptTof, ptMax, nSigmaTpcCutLow, nSigmaTpcCutUp [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:236:18: warning: member 'centAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:237:18: warning: member 'zVtxAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:238:18: warning: member 'nTpcAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:239:18: warning: member 'dcaAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:240:18: warning: member 'phiAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:241:18: warning: member 'signMomAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:613:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:719:9: warning: uninitialized record type: 'momPos' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:720:9: warning: uninitialized record type: 'momNeg' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:721:9: warning: uninitialized record type: 'momV0' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx`

```text
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:236:8: warning: constructor does not initialize these fields: mBBparamsHe, mRunNumber, mDbz, mCcdb [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:528:5: warning: uninitialized record type: 'parameters' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:739:7: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/he3LambdaAnalysis.cxx`

```text
PWGLF/TableProducer/Nuspex/he3LambdaAnalysis.cxx:94:8: warning: constructor does not initialize these fields: ccdb, mBBparamsHe [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/he3LambdaAnalysis.cxx:278:7: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/he3LambdaAnalysis.cxx:328:7: warning: uninitialized record type: 'momNeg' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/he3LambdaAnalysis.cxx:328:7: warning: uninitialized record type: 'momPos' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/he3LambdaAnalysis.cxx:356:7: warning: uninitialized record type: 'dcaInfoPion' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/he3LambdaAnalysis.cxx:356:7: warning: uninitialized record type: 'dcaInfoProton' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/hyhe4builder.cxx`

```text
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:74:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz, maxSnp, maxStep, hyHe4Candidate [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:254:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:201:3: warning: constructor does not initialize these fields: betheParams, trkSettings [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:256:30: warning: Address of stack memory associated with temporary object of type 'TString' returned to caller [clang-analyzer-core.StackAddressEscape]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:257:33: warning: Address of stack memory associated with temporary object of type 'TString' returned to caller [clang-analyzer-core.StackAddressEscape]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:268:3: warning: constructor does not initialize these fields: dcaToPv, dcaToPvXY, dcaToPvZ, active [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:514:8: warning: constructor does not initialize these fields: ccdb, collHasCandidate, collHasMcTrueCandidate, collPassedEvSel, activeCascade, isMC, mcCollTableIndex, mRunNumber, occupancy, dBz [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:905:17: warning: variable 'trackTableId' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:932:15: warning: variable 'mcPartTableId' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:969:17: warning: variable 'svx' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:969:22: warning: variable 'svy' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:969:27: warning: variable 'svz' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:1283:5: warning: uninitialized record type: 'fP' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:1284:5: warning: uninitialized record type: 'fM' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:1293:5: warning: uninitialized record type: 'fC' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:59:3: warning: 3 uninitialized fields at the end of the constructor call [clang-analyzer-optin.cplusplus.UninitializedObject]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:59:3: warning: constructor does not initialize these fields: cent, occu, runNumber [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:212:8: warning: constructor does not initialize these fields: isMC [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:126:8: warning: constructor does not initialize these fields: heTrackID, piTrackID, momHe3, momPi, decVtx, gMom, gMomHe3, gDecVtx [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:183:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz, mBBparamsHe [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:604:5: warning: uninitialized record type: 'hypMom' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:664:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:961:7: warning: uninitialized record type: 'secVtx' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:964:7: warning: uninitialized record type: 'momHe3' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:381:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, mBz [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:905:9: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:135:8: warning: constructor does not initialize these fields: posTrackID, negTrackID, mom3H, momPi, decVtx, gMom, gMom3H, gMomPi, gDecVtx [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:194:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz, mBBparams3H [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:590:7: warning: uninitialized record type: 'lnnMom' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:636:7: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:920:9: warning: uninitialized record type: 'secVtx' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:926:9: warning: uninitialized record type: 'mom3H' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:927:9: warning: uninitialized record type: 'momPi' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx`

```text
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:75:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:328:7: warning: uninitialized record type: 'nSigmaTPC' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:349:7: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx`

```text
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:283:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:695:7: warning: uninitialized record type: 'nSigmaTPC' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:714:7: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/particleCompositionCorrection.cxx`

```text
PWGLF/TableProducer/Nuspex/particleCompositionCorrection.cxx:45:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx`

```text
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:85:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:249:11: warning: Value stored to 'weight' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:78:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, mBz [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:374:13: warning: variable 'radius' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:374:21: warning: variable 'phi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:374:26: warning: variable 'posZ' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:391:13: warning: variable 'phiVtx' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:391:21: warning: variable 'rVtx' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:391:27: warning: variable 'zVtx' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx`

```text
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:483:17: warning: variable 'tpcNsigma' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/QC/flowQC.cxx`

```text
PWGLF/TableProducer/QC/flowQC.cxx:103:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/QC/nucleiQC.cxx`

```text
PWGLF/TableProducer/QC/nucleiQC.cxx:88:8: warning: constructor does not initialize these fields: mCcdb, mDcaInfo [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/QC/nucleiQC.cxx:296:7: warning: suspicious exception object created but not thrown; did you mean 'throw runtime_error'? [bugprone-throw-keyword-missing]
PWGLF/TableProducer/QC/nucleiQC.cxx:435:7: warning: suspicious exception object created but not thrown; did you mean 'throw runtime_error'? [bugprone-throw-keyword-missing]
PWGLF/TableProducer/QC/nucleiQC.cxx:500:7: warning: suspicious exception object created but not thrown; did you mean 'throw runtime_error'? [bugprone-throw-keyword-missing]
```

#### `PWGLF/TableProducer/QC/strangenessQC.cxx`

```text
PWGLF/TableProducer/QC/strangenessQC.cxx:50:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx`

```text
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:55:8: warning: constructor does not initialize these fields: centrality [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:165:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:165:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:165:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:165:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:165:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:165:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:165:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/Resonances/cksspinalignment.cxx`

```text
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:58:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Resonances/doublephitable.cxx`

```text
PWGLF/TableProducer/Resonances/doublephitable.cxx:127:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/doublephitable.cxx:127:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/doublephitable.cxx:127:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/doublephitable.cxx:127:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/doublephitable.cxx:127:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/doublephitable.cxx:127:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/doublephitable.cxx:127:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/Resonances/f1protonInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/f1protonInitializer.cxx:107:56: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
```

#### `PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx`

```text
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:65:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Resonances/filterf1proton.cxx`

```text
PWGLF/TableProducer/Resonances/filterf1proton.cxx:57:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Resonances/resonanceInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:66:8: warning: constructor does not initialize these fields: mRunNumber, multEstimator, dBz, ccdb, pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:284:9: warning: do not use const_cast to remove const qualifier [cppcoreguidelines-pro-type-const-cast]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:536:23: warning: do not use const_cast to remove const qualifier [cppcoreguidelines-pro-type-const-cast]
```

#### `PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:65:8: warning: constructor does not initialize these fields: mRunNumber, multEstimator, dBz, centrality, ccdb, pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:145:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:201:11: warning: variable 'nSigmaTPC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:201:22: warning: variable 'nSigmaTOF' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx:35:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx`

```text
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:47:8: warning: constructor does not initialize these fields: centrality [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:53:8: warning: constructor does not initialize these fields: cascadeCandidate [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/cascadefinder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:249:13: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:339:13: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/cascadeflow.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:178:8: warning: constructor does not initialize these fields: ccdb, shiftprofile, shiftprofileFT0C, shiftprofileFV0A, shiftprofileFT0A, shiftprofileTPCL, shiftprofileTPCR, hAcceptanceXi, hAcceptanceOmega, hAcceptanceLambda, hAcceptancePrimaryLambda, hReso, hCentWeight [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:683:43: warning: variable 'cosThetaStarProton' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1386:36: warning: variable 'cosThetaStarProton' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1694:45: warning: variable 'cosThetaStarProton' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:67:10: warning: constructor does not initialize these fields: label, motherLabel, mcCollision, pdgCode, pdgCodeMother, pdgCodeV0, pdgCodePositive, pdgCodeNegative, pdgCodeBachelor, isPhysicalPrimary, xyz, lxyz, posP, negP, bachP, momentum, mcParticlePositive, mcParticleNegative, mcParticleBachelor [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/cascademlselection.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:59:8: warning: constructor does not initialize these fields: ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/cascderivedqaanalysis.cxx`

```text
PWGLF/TableProducer/Strangeness/cascderivedqaanalysis.cxx:54:8: warning: constructor does not initialize these fields: isMC [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/cascqaanalysis.cxx`

```text
PWGLF/TableProducer/Strangeness/cascqaanalysis.cxx:69:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:74:8: warning: constructor does not initialize these fields: ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx`

```text
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:65:8: warning: constructor does not initialize these fields: ccdb, hK0ShortMean, hK0ShortWidth, hLambdaMean, hLambdaWidth, hXiMean, hXiWidth, hOmegaMean, hOmegaWidth, mRunNumber, thisTrigg [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:66:15: warning: member 'ctauxi' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:67:15: warning: member 'ctauomega' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:135:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, magField [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:54:8: warning: constructor does not initialize these fields: Candidate [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:126:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:260:5: warning: uninitialized record type: 'pvec0' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:261:5: warning: uninitialized record type: 'pvec1' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:108:10: warning: constructor does not initialize these fields: xyz, posP, negP, momentum [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:61:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:53:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/lfinjets.cxx`

```text
PWGLF/TableProducer/Strangeness/lfinjets.cxx:86:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx`

```text
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:221:35: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:235:37: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:253:37: warning: unchecked access to optional value [bugprone-unchecked-optional-access]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:778:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/sigma0builder.cxx`

```text
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:79:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/sigmaminustask.cxx`

```text
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:66:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:468:7: warning: uninitialized record type: 'secVtx' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:469:7: warning: uninitialized record type: 'momDaug' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:718:7: warning: uninitialized record type: 'dcaInfoMoth' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:720:7: warning: uninitialized record type: 'dcaInfoDaug' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/stracents.cxx`

```text
PWGLF/TableProducer/Strangeness/stracents.cxx:49:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, lCalibLoaded, hVtxZFV0A, hVtxZFT0A, hVtxZFT0C, hVtxZFDDA, hVtxZFDDC, hVtxZNTracks [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/stracents.cxx:274:20: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/stracents.cxx:278:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/stracents.cxx:352:38: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/stracents.cxx:353:32: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/stracents.cxx:441:15: warning: variable 'v0m' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:141:8: warning: constructor does not initialize these fields: mompos, momneg, momposMC, momnegMC [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:181:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, mBz [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:336:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:446:13: warning: variable 'particlemass' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:537:7: warning: uninitialized record type: 'momV0' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:538:7: warning: uninitialized record type: 'momBach' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:539:7: warning: uninitialized record type: 'momCasc' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:615:22: warning: variable 'mother' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:616:22: warning: variable 'daughter' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:705:7: warning: uninitialized record type: 'secVtx' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:718:13: warning: variable 'pdg_particle' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:78:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:189:8: warning: constructor does not initialize these fields: ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:535:10: warning: constructor does not initialize these fields: xyz, posP, negP, momentum [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:554:10: warning: constructor does not initialize these fields: label, motherLabel, mcCollision, pdgCode, pdgCodeMother, pdgCodeV0, pdgCodePositive, pdgCodeNegative, pdgCodeBachelor, isPhysicalPrimary, xyz, lxyz, posP, negP, bachP, momentum, mcParticlePositive, mcParticleNegative, mcParticleBachelor [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:912:7: warning: uninitialized record type: 'v0DuplicateInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:1802:11: warning: uninitialized record type: 'positivePositionIU' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:1803:11: warning: uninitialized record type: 'negativePositionIU' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:2737:7: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:88:8: warning: constructor does not initialize these fields: ccdb, nSigmaCalibLoaded, mRunNumber, d_bz, maxSnp, maxStep [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:184:18: warning: member 'bcShiftValuePS' of type 'const double' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:244:5: warning: uninitialized record type: 'mom' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:247:5: warning: uninitialized record type: 'startPoint' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:256:11: warning: variable 'sna' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:256:16: warning: variable 'csa' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:598:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:599:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:600:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:601:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:602:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:603:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:605:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:606:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:607:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:608:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:609:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:610:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:630:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:631:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:632:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:633:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:634:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:635:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:636:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:637:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:638:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:639:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:641:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:642:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:643:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:644:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:645:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:646:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:647:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:648:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:649:27: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:650:28: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:811:11: warning: variable 'velocityPositivePr' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:811:31: warning: variable 'velocityPositivePi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:811:51: warning: variable 'lengthPositive' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:890:11: warning: variable 'velocityNegativePr' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:890:31: warning: variable 'velocityNegativePi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:890:51: warning: variable 'lengthNegative' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1033:7: warning: uninitialized record type: 'cascCloseToPVPosition' [cppcoreguidelines-pro-type-member-init]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1036:13: warning: variable 'sna' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1036:18: warning: variable 'csa' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1087:13: warning: variable 'velocityPositivePr' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1087:33: warning: variable 'velocityPositivePi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1087:53: warning: variable 'lengthPositive' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1178:13: warning: variable 'velocityNegativePr' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1178:33: warning: variable 'velocityNegativePi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1178:53: warning: variable 'lengthNegative' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1270:13: warning: variable 'velocityBachelorKa' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1270:33: warning: variable 'velocityBachelorPi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1270:53: warning: variable 'lengthBachelor' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/TableProducer/Strangeness/v0qaanalysis.cxx`

```text
PWGLF/TableProducer/Strangeness/v0qaanalysis.cxx:65:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:144:8: warning: constructor does not initialize these fields: pdg, ccdbMgr [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:237:8: warning: constructor does not initialize these fields: pdg, magField, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:154:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:134:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:132:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:78:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:103:8: warning: constructor does not initialize these fields: ccdb, currentRunNumber, pdg [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:951:12: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:951:16: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:951:20: warning: variable 'p3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:951:24: warning: variable 'p4' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:951:28: warning: variable 'w1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:951:32: warning: variable 'w2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:951:36: warning: variable 'w3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:951:40: warning: variable 'w4' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1142:16: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1142:20: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1142:24: warning: variable 'p3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1142:28: warning: variable 'p4' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1142:32: warning: variable 'w1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1142:36: warning: variable 'w2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1142:40: warning: variable 'w3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1142:44: warning: variable 'w4' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1232:16: warning: variable 'p1MC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1232:22: warning: variable 'p2MC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1232:28: warning: variable 'p3MC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1232:34: warning: variable 'p4MC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1232:40: warning: variable 'w1MC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1232:46: warning: variable 'w2MC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1232:52: warning: variable 'w3MC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1232:58: warning: variable 'w4MC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1480:16: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1480:20: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1480:24: warning: variable 'p3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1480:28: warning: variable 'p4' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1480:32: warning: variable 'w1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1480:36: warning: variable 'w2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1480:40: warning: variable 'w3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1480:44: warning: variable 'w4' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1623:16: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1623:20: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1623:24: warning: variable 'p3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1623:28: warning: variable 'p4' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1623:32: warning: variable 'w1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1623:36: warning: variable 'w2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1623:40: warning: variable 'w3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1623:44: warning: variable 'w4' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1766:16: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1766:20: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1766:24: warning: variable 'p3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1766:28: warning: variable 'p4' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1766:32: warning: variable 'w1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1766:36: warning: variable 'w2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1766:40: warning: variable 'w3' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:1766:44: warning: variable 'w4' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx`

```text
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:62:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx`

```text
PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx:67:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx`

```text
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:69:8: warning: constructor does not initialize these fields: ccdb, pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:2514:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:2532:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:2544:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:2640:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4208:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4234:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4267:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4419:15: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4568:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4593:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4647:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4667:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4781:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:4943:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx`

```text
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:336:15: warning: Value stored to 'pdgbin' is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:456:15: warning: Value stored to 'pdgbin' is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:542:13: warning: Value stored to 'pdgbin' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/Tasks/Nuspex/NucleiHistTask.cxx`

```text
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:672:13: warning: variable 'momentum' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:895:13: warning: variable 'momentum' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Nuspex/QAHistTask.cxx`

```text
PWGLF/Tasks/Nuspex/QAHistTask.cxx:328:13: warning: variable 'momentum' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/QAHistTask.cxx:740:11: warning: Value stored to 'pdgbin' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx`

```text
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:72:8: warning: constructor does not initialize these fields: ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:642:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:706:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGLF/Tasks/Nuspex/antinucleiInJets.cxx`

```text
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:133:8: warning: constructor does not initialize these fields: primaryAntiprotons, primaryAntiLambda, primaryAntiSigma, primaryAntiXi, primaryAntiOmega, antiprotonsInsideJets, antiprotonsPerpCone, ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:1743:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:2848:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGLF/Tasks/Nuspex/chargedParticles.cxx`

```text
PWGLF/Tasks/Nuspex/chargedParticles.cxx:52:8: warning: constructor does not initialize these fields: pdg, trackSelFlag [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx`

```text
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:131:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:72:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:470:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:472:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:477:88: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:478:88: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:524:57: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:526:57: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:529:56: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:531:56: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:539:60: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:541:60: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:544:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:546:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx`

```text
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:72:8: warning: constructor does not initialize these fields: nBinspT, hEffpTEta_proton, hEffpTEta_antiproton, hEffpTEta_deuteron, hEffpTEta_antideuteron, ccdb, pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:205:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:577:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:61:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz, stats, evselstats [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:219:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:325:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Nuspex/identifiedraa.cxx`

```text
PWGLF/Tasks/Nuspex/identifiedraa.cxx:105:27: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:112:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:113:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:114:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:115:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:116:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:117:25: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:118:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:119:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:120:25: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:121:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:122:27: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:123:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:124:31: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:125:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:126:31: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:146:13: warning: variable 'mass' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Nuspex/multiplicityPt.cxx`

```text
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:63:8: warning: constructor does not initialize these fields: pdg, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Nuspex/neutronSkin.cxx`

```text
PWGLF/Tasks/Nuspex/neutronSkin.cxx:63:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/neutronSkin.cxx:540:11: warning: variable 'centrality' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/neutronSkin.cxx:557:11: warning: variable 'centrality' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/neutronSkin.cxx:577:11: warning: variable 'centrality' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Nuspex/nucleiEbye.cxx`

```text
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:81:8: warning: constructor does not initialize these fields: pt, eta, mass, cpa, dcav0daugh, dcav0pv [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:93:8: warning: constructor does not initialize these fields: pt, eta [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:99:8: warning: constructor does not initialize these fields: nSubsamples, ptMin, ptTof, ptMax, nSigmaTpcCutLow, nSigmaTpcCutUp, tofMassMax [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx`

```text
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:58:8: warning: constructor does not initialize these fields: mCcdb [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:222:9: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx`

```text
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:136:8: warning: constructor does not initialize these fields: ccdb, collHasCandidate, collPassedEvSel, mRunNumber, occupancy, dBz [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:395:17: warning: variable 'ptMomn' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:722:11: warning: Value stored to 'decayType' is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:797:21: warning: variable 'ptReco' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:1021:21: warning: variable 'ptReco' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:1110:21: warning: variable 'ptDCA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:1224:11: warning: variable 'ptMomn' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:1259:11: warning: variable 'ptMomn' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:1345:12: warning: variable 'momn' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Nuspex/pccQa.cxx`

```text
PWGLF/Tasks/Nuspex/pccQa.cxx:40:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Nuspex/piKpRAA.cxx`

```text
PWGLF/Tasks/Nuspex/piKpRAA.cxx:104:8: warning: constructor does not initialize these fields: ccdb, currentRunNumberNchSel, currentRunNumberPhiSel, pdg [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:959:14: warning: variable 'alpha' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:959:21: warning: variable 'qT' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx`

```text
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:85:8: warning: constructor does not initialize these fields: mothTrackID, daugTrackID, collisionID, mothSign [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:101:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, mBz, mBBparamsDaug [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:301:7: warning: uninitialized record type: 'dcaInfoMoth' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:313:7: warning: uninitialized record type: 'dcaInfoDaug' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:419:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:663:30: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:665:30: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:862:32: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:865:32: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
```

#### `PWGLF/Tasks/Nuspex/spectraTOF.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTOF.cxx:115:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:651:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:713:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:714:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:716:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:717:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:721:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:723:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:728:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:729:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:731:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:732:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:735:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:736:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:741:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:743:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:747:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:749:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:755:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:760:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:761:29: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:770:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:771:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:772:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:774:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:775:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:776:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:778:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:779:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:780:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:782:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:783:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:784:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:787:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:789:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:790:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:791:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:793:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:794:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:795:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:798:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:799:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:800:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:802:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:803:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:804:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:806:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:809:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:810:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:811:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:813:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:814:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:815:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:817:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:818:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:824:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:831:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:832:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:833:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:834:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:835:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:836:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:839:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:840:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:861:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:862:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:863:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:864:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:2780:14: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:2781:14: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
```

#### `PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:216:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:278:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:282:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:283:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:284:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:285:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:288:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:289:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:290:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:291:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:294:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:295:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:296:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:297:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:300:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:301:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:302:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:303:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:306:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:307:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:308:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:309:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:312:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:313:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:314:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:315:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:318:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:319:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:320:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:321:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:324:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:325:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:326:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:327:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:332:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:333:27: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:334:31: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:337:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:338:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:339:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:340:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:341:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:342:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:343:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:345:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:346:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:347:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:348:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:349:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:350:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGLF/Tasks/Nuspex/spectraTPC.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPC.cxx:119:24: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:120:25: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:128:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:129:27: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:130:31: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:261:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:262:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:264:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:265:27: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:266:31: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx:56:24: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx:57:25: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGLF/Tasks/Nuspex/spectraTPCtiny.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPCtiny.cxx:65:24: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPCtiny.cxx:66:25: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGLF/Tasks/Nuspex/spectraTPCtinyPiKaPr.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPCtinyPiKaPr.cxx:56:24: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Nuspex/spectraTPCtinyPiKaPr.cxx:57:25: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGLF/Tasks/QC/efficiencyQA.cxx`

```text
PWGLF/Tasks/QC/efficiencyQA.cxx:112:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, d_bz [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:432:7: warning: uninitialized record type: 'momTag' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:433:7: warning: uninitialized record type: 'momProbe' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:440:7: warning: uninitialized record type: 'v0Mom' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:468:7: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:494:7: warning: uninitialized record type: 'probe' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:522:9: warning: uninitialized record type: 'momTpc' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:553:11: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:569:16: warning: variable 'acceptTrackPt' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/QC/efficiencyQA.cxx:570:16: warning: variable 'acceptTrackEta' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/QC/efficiencyQA.cxx:571:16: warning: variable 'acceptTrackPhi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/QC/efficiencyQA.cxx:617:17: warning: uninitialized record type: 'momTagRefit' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:617:17: warning: uninitialized record type: 'momTpcRefit' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:617:17: warning: uninitialized record type: 'v0MomRefit' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:679:9: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:681:9: warning: uninitialized record type: 'momTag' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:716:13: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:732:13: warning: uninitialized record type: 'momTpc' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:732:13: warning: uninitialized record type: 'v0Mom' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:867:11: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/efficiencyQA.cxx:903:26: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGLF/Tasks/QC/efficiencyQA.cxx:913:31: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
```

#### `PWGLF/Tasks/QC/findableStudy.cxx`

```text
PWGLF/Tasks/QC/findableStudy.cxx:60:8: warning: constructor does not initialize these fields: maskTopological, maskTrackProperties, maskK0ShortSpecific, maskLambdaSpecific, maskAntiLambdaSpecific, maskSelectionK0Short, maskSelectionLambda, maskSelectionAntiLambda [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/hypertriton3bodyQa.cxx`

```text
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:126:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/kfStrangenessStudy.cxx`

```text
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:59:8: warning: constructor does not initialize these fields: ccdb, lut, vtxRec, vtxRecKF, vtxRecErr, vtxRecErrKF, vtxRecV0, vtxRecKFV0, vtxRecErrV0, vtxRecErrKFV0, momProtonRecIU, momPionRecIU, momProtonRecIUErr, momPionRecIUErr, momProtonRec, momPionRec, momProtonRecErr, momPionRecErr, posProtonRec, posPionRec, posProtonRecErr, posPionRecErr, posProtonRecIU, posPionRecIU, posBachRecIU, vtxGen, vtxGenV0, prodVtxGen, momProtonGen, momPionGen [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:425:13: warning: uninitialized record type: 'covneg' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:425:13: warning: uninitialized record type: 'covpos' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:426:13: warning: uninitialized record type: 'xyzneg' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:426:13: warning: uninitialized record type: 'xyzpos' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:678:7: warning: uninitialized record type: 'cvpion' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:678:7: warning: uninitialized record type: 'cvproton' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:756:7: warning: uninitialized record type: 'cvpion' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:756:7: warning: uninitialized record type: 'cvproton' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/lfpidqa.cxx`

```text
PWGLF/Tasks/QC/lfpidqa.cxx:140:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/QC/lfpidqa.cxx:153:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:156:29: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:158:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:160:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:160:56: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:161:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:161:56: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:162:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:162:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:163:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:163:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:164:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:164:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:165:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:165:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:167:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:167:55: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:168:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:168:57: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:169:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:169:61: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:171:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:171:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:172:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:172:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:173:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:173:60: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:174:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:174:60: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:175:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:175:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:176:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/QC/lfpidqa.cxx:176:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGLF/Tasks/QC/mcParticlePrediction.cxx`

```text
PWGLF/Tasks/QC/mcParticlePrediction.cxx:161:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:388:5: warning: uninitialized record type: 'nMult' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/mcSignalLoss.cxx`

```text
PWGLF/Tasks/QC/mcSignalLoss.cxx:63:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/mcinelgt0.cxx`

```text
PWGLF/Tasks/QC/mcinelgt0.cxx:31:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/resonanceqa.cxx`

```text
PWGLF/Tasks/QC/resonanceqa.cxx:47:8: warning: constructor does not initialize these fields: rapidity, genMass, recMass, resolution, pvec0, pvec1, pvec1_roat [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/straRecoStudy.cxx`

```text
PWGLF/Tasks/QC/straRecoStudy.cxx:292:8: warning: constructor does not initialize these fields: evselstats [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/strangenessQCPP.cxx`

```text
PWGLF/Tasks/QC/strangenessQCPP.cxx:44:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/strangenessQCPP.cxx:97:38: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
```

#### `PWGLF/Tasks/QC/strangenessTrackingQC.cxx`

```text
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:64:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:161:5: warning: uninitialized record type: 'cascMom' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:162:5: warning: uninitialized record type: 'v0Mom' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:163:5: warning: uninitialized record type: 'bachelorMom' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:264:7: warning: uninitialized record type: 'miniCasc' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:293:7: warning: uninitialized record type: 'miniCasc' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/trackedCascadeProperties.cxx`

```text
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:59:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/v0assoqa.cxx`

```text
PWGLF/Tasks/QC/v0assoqa.cxx:60:8: warning: constructor does not initialize these fields: ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/v0cascadesqa.cxx`

```text
PWGLF/Tasks/QC/v0cascadesqa.cxx:76:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/QC/vertexQA.cxx`

```text
PWGLF/Tasks/QC/vertexQA.cxx:76:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx`

```text
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:76:8: warning: constructor does not initialize these fields: ccdb, pdg, centrality, lMultiplicity [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:866:11: warning: variable 'theta2' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/chk892Flow.cxx`

```text
PWGLF/Tasks/Resonances/chk892Flow.cxx:67:8: warning: constructor does not initialize these fields: ccdb, pdg, lDetId, lRefAId, lRefBId, lQvecDetInd, lQvecRefAInd, lQvecRefBInd, lCentrality [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/chk892pp.cxx`

```text
PWGLF/Tasks/Resonances/chk892pp.cxx:86:8: warning: constructor does not initialize these fields: ccdb, pdg, lCentrality [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/cksspinalignder.cxx`

```text
PWGLF/Tasks/Resonances/cksspinalignder.cxx:60:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/doublephimeson.cxx`

```text
PWGLF/Tasks/Resonances/doublephimeson.cxx:157:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:157:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:157:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:157:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:157:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:157:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:157:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:171:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:171:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:171:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:171:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:171:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:171:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/doublephimeson.cxx:171:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/f0980analysis.cxx`

```text
PWGLF/Tasks/Resonances/f0980analysis.cxx:289:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx`

```text
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:65:8: warning: constructor does not initialize these fields: ccdb, detId, refAId, refBId, qVecDetInd, qVecRefAInd, qVecRefBInd, eventPlaneDet, eventPlaneRefA, eventPlaneRefB, centrality, angle, relPhi, relPhiRot, relPhiMix, massPtl [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:585:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:585:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:585:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:585:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:585:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:585:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:585:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/f1protoncorrelation.cxx`

```text
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:56:8: warning: constructor does not initialize these fields: ccdb, combinedTPC [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/higherMassResonances.cxx`

```text
PWGLF/Tasks/Resonances/higherMassResonances.cxx:76:8: warning: constructor does not initialize these fields: theta2, pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/highmasslambda.cxx`

```text
PWGLF/Tasks/Resonances/highmasslambda.cxx:66:8: warning: constructor does not initialize these fields: multEstimator, ccdb, pdg, v2, v2Rot [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/highmasslambda.cxx:1017:16: warning: variable 'phi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambda.cxx:1017:21: warning: variable 'theta' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambda.cxx:1080:20: warning: variable 'phirot' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambda.cxx:1080:28: warning: variable 'thetarot' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/highmasslambdasvx.cxx`

```text
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:64:8: warning: constructor does not initialize these fields: mRunNumber, multEstimator, d_bz, ccdb, pdg, lut, v2, v2Rot [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:636:15: warning: variable 'v0x' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:636:20: warning: variable 'v0y' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:636:25: warning: variable 'v0z' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:636:30: warning: variable 'v0px' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:636:36: warning: variable 'v0py' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:636:42: warning: variable 'v0pz' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:639:15: warning: variable 'posTrackX' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:639:26: warning: variable 'negTrackX' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:718:16: warning: variable 'phi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:718:21: warning: variable 'theta' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/initializereventqa.cxx`

```text
PWGLF/Tasks/Resonances/initializereventqa.cxx:64:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/k1analysis.cxx`

```text
PWGLF/Tasks/Resonances/k1analysis.cxx:64:8: warning: constructor does not initialize these fields: ccdb, pdg, lCentrality [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/k892analysis.cxx`

```text
PWGLF/Tasks/Resonances/k892analysis.cxx:745:11: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/k892analysis.cxx:786:11: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/k892analysispbpb.cxx`

```text
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:393:32: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:393:63: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
```

#### `PWGLF/Tasks/Resonances/k892hadronphoton.cxx`

```text
PWGLF/Tasks/Resonances/k892hadronphoton.cxx:74:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx`

```text
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:68:8: warning: constructor does not initialize these fields: theta2 [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:275:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:275:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:275:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:275:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:275:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:275:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:275:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:444:11: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/kstar0analysis.cxx`

```text
PWGLF/Tasks/Resonances/kstar0analysis.cxx:648:12: warning: variable 'track1_mass' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar0analysis.cxx:648:25: warning: variable 'track2_mass' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/kstar892LightIon.cxx`

```text
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:63:8: warning: constructor does not initialize these fields: theta2, pdg [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:542:49: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:542:80: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:578:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:578:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:578:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:578:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:578:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:578:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:578:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/kstar892analysis.cxx`

```text
PWGLF/Tasks/Resonances/kstar892analysis.cxx:424:11: warning: variable 'NsigmaTOF' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:425:11: warning: variable 'NsigmaTPC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:457:11: warning: variable 'NsigmaTOF' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:458:11: warning: variable 'NsigmaTPC' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/kstarFlowv1.cxx`

```text
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:53:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/kstarInOO.cxx`

```text
PWGLF/Tasks/Resonances/kstarInOO.cxx:64:8: warning: Excessive padding in 'struct kstarInOO' (32 padding bytes, where 0 is optimal). Optimal fields order: cache, massKa, massPi, eventSelectionBits, RealTriggerMaskBits, triggerMaskBitsTest1, triggerMaskBitsTest2, triggerMaskBitsTest3, JEPosZFilter, JEMCPosZFilter, jetCuts, cfgEventVtxCut, cfgOccupancySel, cfgOccupancyMax, cfgOccupancyMin, cfgTrackMinPt, cfgTrackMaxEta, cfgTrackMaxDCArToPVcut, cfgTrackMaxDCAzToPVcut, cfgTrackGlobalSel, cfgTrackPrimaryTrack, cfgTrackConnectedToPV, cfgTrackGlobalWoDCATrack, cfgTrackFindableTPCClusters, cfgTrackTPCCrossedRows, cfgTrackRowsOverFindable, cfgTrackTPCChi2, cfgTrackITSChi2, cfgTrackTPCPID, cfgTrackTOFPID, cfgTrackSquarePIDCut, cfgTrackCirclePIDCut, cfgTrackCircleValue, cfgTrackTOFHard, cfgTrackTPCPIDnSig, cfgTrackTOFPIDnSig, cDebugLevel, cfgMixNMixedEvents, cfgVtxMixCut, cfgForceGenReco, cfgReqMcEffPID, cfgMinvNBins, cfgMinvMin, cfgMinvMax, cfgEventCutQA, cfgTrackCutQA, cfgJetQAHistos, cfgMCHistos, cfgMixedHistos, cfgJetHistos, cfgJetMCHistos, cfgCutonTrig, cfgManualEvSel, cfgJetEvSel, cfgJetpT, cfgJetR, cfgSingleJet, cfgReqJets, cfgCentAxis, cfgBinsMixMult, cfgBinsMixVtx, binsDCAz, binsDCAxy, kaon, pion, kaonMC, pionMC, doprocessDataJets, doprocessMCJets, doprocessDataSameEvent, doprocessDataMixedEvent, doprocessSameEventMC, doprocessMixedEventMC, doprocessGen, doprocessJetsGen, doprocessEventsDummy, cfgEventSelections, cfgRealTriggerMasks, cfgTriggerMasksTest1, cfgTriggerMasksTest2, cfgTriggerMasksTest3, perCollision, histos, nJetEvents, nJetMCEvents, nEvents, nEventsMix, nEventsMC, nEventsMCMix, nEventsGen, nprocessGenEvents, consider reordering the fields or adding explicit padding members [clang-analyzer-optin.performance.Padding]
PWGLF/Tasks/Resonances/kstarInOO.cxx:798:12: warning: variable 'track1_mass' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstarInOO.cxx:798:25: warning: variable 'track2_mass' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/kstarpbpb.cxx`

```text
PWGLF/Tasks/Resonances/kstarpbpb.cxx:62:8: warning: constructor does not initialize these fields: ccdb, v2, v2Rot, hweight [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/kstarqa.cxx`

```text
PWGLF/Tasks/Resonances/kstarqa.cxx:72:8: warning: constructor does not initialize these fields: pvec0, pvec1, theta2, pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/kstarqa.cxx:577:46: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
PWGLF/Tasks/Resonances/kstarqa.cxx:577:77: warning: conversion of 'TrackFlagsRun2Enum' into 'bool' will always return 'true', enum doesn't have a zero-value enumerator [bugprone-non-zero-enum-to-bool-conversion]
PWGLF/Tasks/Resonances/kstarqa.cxx:629:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstarqa.cxx:629:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstarqa.cxx:629:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstarqa.cxx:629:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstarqa.cxx:629:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstarqa.cxx:629:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/kstarqa.cxx:629:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx:581:13: warning: declaration uses identifier '_M', which is a reserved identifier [bugprone-reserved-identifier]
PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx:605:21: warning: variable 'theta2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx:627:21: warning: declaration uses identifier '_Mrot', which is a reserved identifier [bugprone-reserved-identifier]
PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx:695:17: warning: declaration uses identifier '_MRes', which is a reserved identifier [bugprone-reserved-identifier]
```

#### `PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:83:8: warning: constructor does not initialize these fields: pdg, centrality [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx:89:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/lambdav2.cxx`

```text
PWGLF/Tasks/Resonances/lambdav2.cxx:50:8: warning: constructor does not initialize these fields: mRunNumber, multEstimator, d_bz, ccdb, pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/lstarpbpbv2.cxx`

```text
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:52:8: warning: constructor does not initialize these fields: ccdb, pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:60:8: warning: constructor does not initialize these fields: pdg, produceTrue, produceLikesign, produceQA, produceStats, produceRotational, dataQA, MCTruthQA, globalTrack, inelGrater0 [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/phianalysisrun3.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:54:8: warning: constructor does not initialize these fields: rapidity, genMass, recMass, resolution, pvec0, pvec1, pvec1rotation [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:155:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:155:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:155:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:155:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:155:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:155:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:155:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:261:11: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:321:13: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:58:8: warning: constructor does not initialize these fields: rapidity, genMass, recMass, resolution, pvec0, pvec1, pvec1rotation [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:430:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:430:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:430:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:430:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:430:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:430:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:430:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:718:13: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:794:13: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:871:13: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:948:13: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/phipbpb.cxx`

```text
PWGLF/Tasks/Resonances/phipbpb.cxx:68:8: warning: constructor does not initialize these fields: mRunNumber, multEstimator, d_bz, ccdb, pdg, hweight [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/phipbpb.cxx:466:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:466:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:466:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:466:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:466:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:466:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:466:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:829:12: warning: variable 'modqxZDCA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:830:12: warning: variable 'modqyZDCA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:831:12: warning: variable 'modqxZDCC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:832:12: warning: variable 'modqyZDCC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:1091:14: warning: variable 'modqxZDCA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:1092:14: warning: variable 'modqyZDCA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:1093:14: warning: variable 'modqxZDCC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:1094:14: warning: variable 'modqyZDCC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:1353:14: warning: variable 'modqxZDCA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:1354:14: warning: variable 'modqyZDCA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:1355:14: warning: variable 'modqxZDCC' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phipbpb.cxx:1356:14: warning: variable 'modqyZDCC' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx`

```text
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:60:8: warning: constructor does not initialize these fields: ccdb, pdg, hTPCCallib, hTOFCallib [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:292:12: warning: variable 'pt1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:292:17: warning: variable 'pt2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:292:22: warning: variable 'pz1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:292:27: warning: variable 'pz2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:292:32: warning: variable 'p1' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:292:36: warning: variable 'p2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:292:40: warning: variable 'angle' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Resonances/rhoanalysis.cxx`

```text
PWGLF/Tasks/Resonances/rhoanalysis.cxx:49:8: warning: constructor does not initialize these fields: pvec0, pvec1, rapidity, Ipdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx`

```text
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:706:11: warning: variable 'tpcNsigmaPionFirst' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:706:31: warning: variable 'tofNsigmaPionFirst' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:727:11: warning: variable 'tpcNsigmaBachelor' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:727:30: warning: variable 'tofNsigmaBachelor' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:728:11: warning: variable 'tpcNsigmaPion' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:728:26: warning: variable 'tofNsigmaPion' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:729:11: warning: variable 'tpcNsigmaProton' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:729:28: warning: variable 'tofNsigmaProton' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx`

```text
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:59:8: warning: constructor does not initialize these fields: ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/cascadecorrelations.cxx`

```text
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:91:8: warning: constructor does not initialize these fields: ccdb, pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:339:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:474:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:523:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:560:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:615:8: warning: constructor does not initialize these fields: ccdb, hEffXiMin, hEffXiPlus, hEffOmegaMin, hEffOmegaPlus, pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:953:12: warning: variable 'weight' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Strangeness/cascpolsp.cxx`

```text
PWGLF/Tasks/Strangeness/cascpolsp.cxx:54:8: warning: constructor does not initialize these fields: ccdb, pdg [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:426:11: warning: Value stored to 'tagb' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/Tasks/Strangeness/cascpostprocessing.cxx`

```text
PWGLF/Tasks/Strangeness/cascpostprocessing.cxx:47:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:27:1: warning: included header DPLAlpideParam.h is not used directly [misc-include-cleaner]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:66:8: warning: constructor does not initialize these fields: ccdb, pdgDB, selectionCheckMask, selectionCheck [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:557:14: warning: variable 'ptdepCut' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:102:8: warning: constructor does not initialize these fields: isRun3, ccdb, mRunNumber, magField, maskTopological, maskTopoNoV0Radius, maskTopoNoDCANegToPV, maskTopoNoDCAPosToPV, maskTopoNoCosPA, maskTopoNoDCAV0Dau, maskTrackProperties, maskK0ShortSpecific, maskLambdaSpecific, maskAntiLambdaSpecific, maskSelectionK0Short, maskSelectionLambda, maskSelectionAntiLambda, secondaryMaskSelectionLambda, secondaryMaskSelectionAntiLambda [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:331:63: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:332:70: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:333:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:334:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:335:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:336:65: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:337:61: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:338:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:339:68: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:340:63: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:341:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:342:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:344:71: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:345:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:348:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:349:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:350:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:351:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:352:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:353:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:354:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:355:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:356:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:364:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:365:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:366:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:367:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:369:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:370:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:372:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:373:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:375:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:376:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:378:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:379:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:382:69: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:383:69: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:384:80: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:385:80: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:386:78: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:387:78: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:395:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:396:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:397:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:398:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:399:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:400:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:402:69: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:403:80: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:404:78: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:412:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:413:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:414:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:416:65: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:426:80: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:428:80: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:430:81: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:431:81: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:432:82: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:436:80: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:438:80: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:440:81: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:441:81: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:442:82: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:449:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:450:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:997:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:999:71: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:1004:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:1972:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:2050:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:2221:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:2364:11: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:85:8: warning: constructor does not initialize these fields: ccdb, pdgDB, hEfficiencyTrigger, hEfficiencyTriggerMult, hEfficiencyTriggerMultVsPhi, hEfficiencyPion, hEfficiencyK0Short, hEfficiencyK0ShortMultVsPhi, hEfficiencyLambda, hEfficiencyLambdaMultVsPhi, hEfficiencyAntiLambda, hEfficiencyAntiLambdaMultVsPhi, hEfficiencyXiMinus, hEfficiencyXiMinusMultVsPhi, hEfficiencyXiPlus, hEfficiencyXiPlusMultVsPhi, hEfficiencyOmegaMinus, hEfficiencyOmegaMinusMultVsPhi, hEfficiencyOmegaPlus, hEfficiencyOmegaPlusMultVsPhi, hEfficiencyHadron, hEfficiencyHadronMult, hPurityHadron, hPurityHadronMult, hEfficiencyUncertaintyTrigger, hEfficiencyUncertaintyTriggerMult, hEfficiencyUncertaintyPion, hEfficiencyUncertaintyK0Short, hEfficiencyUncertaintyLambda, hEfficiencyUncertaintyAntiLambda, hEfficiencyUncertaintyXiMinus, hEfficiencyUncertaintyXiPlus, hEfficiencyUncertaintyOmegaMinus, hEfficiencyUncertaintyOmegaPlus, hEfficiencyUncertaintyHadron, hEfficiencyUncertaintyHadronMult, hPurityUncertaintyHadron, hPurityUncertaintyHadronMult, doCorrelation, mRunNumber, mRunNumberZorro [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:272:10: warning: constructor does not initialize these fields: pvz, mult [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:371:15: warning: member 'ctauxi' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:372:15: warning: member 'ctauomega' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:696:5: warning: Variable 'r' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:716:11: warning: variable 'previousContent' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:716:28: warning: variable 'previousError2' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:716:44: warning: variable 'currentContent' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:716:60: warning: variable 'currentError2' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Strangeness/k0_mixed_events.cxx`

```text
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:130:8: warning: constructor does not initialize these fields: IsIdentical, ccdb, pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:153:23: warning: declaration uses identifier '_PIDtrshld_1', which is a reserved identifier [bugprone-reserved-identifier]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:159:23: warning: declaration uses identifier '_PIDtrshld_2', which is a reserved identifier [bugprone-reserved-identifier]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:215:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:64:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:60:8: warning: constructor does not initialize these fields: ccdb, centrality, dphi, weight, V01Tag, V02Tag, costhetastar1, costhetastar2 [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/lambdak0seff.cxx`

```text
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:52:8: warning: constructor does not initialize these fields: mRunNumber, ccdb, pdg, hwgtAL [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx`

```text
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:59:8: warning: constructor does not initialize these fields: pdg, rhoLattice, rhoLatticeFV0AMC, ampchannel, ampchannelBefore, rhoLatticeT0A, rhoLatticeT0C, estimator [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:543:22: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:551:24: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:1248:11: warning: variable 'etamin' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:1248:19: warning: variable 'etamax' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:1248:27: warning: variable 'minphi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:1248:35: warning: variable 'maxphi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:1248:43: warning: variable 'dphi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:1249:23: warning: variable 'nsectors' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:1673:11: warning: variable 'flattenicity' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Strangeness/lambdalambda.cxx`

```text
PWGLF/Tasks/Strangeness/lambdalambda.cxx:63:8: warning: constructor does not initialize these fields: ccdb, centrality, IsTriggered, IsSelected [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/lambdapolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:64:8: warning: constructor does not initialize these fields: ccdb, DetId, RefAId, RefBId, QvecDetInd, QvecRefAInd, QvecRefBInd, centrality, angle, psi, relphi [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/lambdapolsp.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:67:8: warning: constructor does not initialize these fields: mRunNumber, ccdb, pdg, hwgtAL, heffL, heffAL, hwgtRESO, modqxZDCA, modqyZDCA, modqxZDCC, modqyZDCC, accprofileL, accprofileAL [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1262:13: warning: Value stored to 'tagb' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1269:13: warning: variable 'binxwgt' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1270:16: warning: variable 'wgtvalue' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1555:11: warning: Value stored to 'tagb' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1564:11: warning: variable 'binxwgt' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1565:14: warning: variable 'wgtvalue' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1566:11: warning: variable 'binxwgtAL' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1567:14: warning: variable 'effwgtvalueAL' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1568:14: warning: variable 'effwgtvalueL' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:175:8: warning: constructor does not initialize these fields: ccdb, hweight1, hweight2, hweight3, hweight4, hweight12, hweight22, hweight32, hweight42 [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/nonPromptCascade.cxx`

```text
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:189:8: warning: constructor does not initialize these fields: mCCDB, pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:527:7: warning: uninitialized record type: 'momenta' [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:528:7: warning: uninitialized record type: 'cascadeMomentum' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:153:20: warning: member 'effMap' of type 'const EffMapPtr &' (aka 'const variant<std::shared_ptr<TH2>, std::shared_ptr<TH3>> &') is a reference [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:202:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:338:10: warning: constructor does not initialize these fields: multiplicity [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:671:90: warning: Called C++ object pointer is uninitialized [clang-analyzer-core.CallAndMessage]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:766:91: warning: Called C++ object pointer is uninitialized [clang-analyzer-core.CallAndMessage]
```

#### `PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:92:8: warning: constructor does not initialize these fields: pdgDB, ccdb, effMapPhi, effMapK0S, effMapPionTPC, effMapPionTPCTOF [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/sigmaanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:85:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/strangeCascTrack.cxx`

```text
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:66:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:273:12: warning: variable 'y' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:805:69: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:806:68: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:807:69: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:808:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:809:69: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:810:70: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:811:74: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:812:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:813:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:814:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:815:60: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:816:68: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:817:71: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:818:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:819:61: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:821:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:822:74: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:823:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:824:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:825:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:826:76: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:827:79: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:828:72: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:829:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:830:74: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:831:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:832:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:833:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:835:76: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:836:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:837:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:838:74: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:839:74: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:840:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:841:79: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:842:78: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:843:78: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:844:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:845:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:846:76: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:848:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:849:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:850:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:851:65: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:852:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:853:68: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:854:72: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:855:71: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:856:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:857:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:858:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:859:66: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:860:69: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:862:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:863:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:864:56: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:865:61: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:866:60: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:867:52: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:868:57: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:869:56: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:871:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:872:65: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:873:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:874:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:875:63: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:876:55: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:877:60: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:878:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:881:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:882:72: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:883:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:884:71: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:885:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:886:74: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:887:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:888:70: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:889:64: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:890:72: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:891:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:892:65: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:893:68: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:894:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:895:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:896:68: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:897:71: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:898:65: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:899:61: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:901:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:902:80: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:904:74: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:905:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:906:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:907:72: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:908:72: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:909:71: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:910:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:911:76: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:912:76: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:913:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:914:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:915:74: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:917:72: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:918:75: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGLF/Tasks/Strangeness/strangenessInJets.cxx`

```text
PWGLF/Tasks/Strangeness/strangenessInJets.cxx:136:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/strangenessInJets.cxx:1524:23: warning: variable 'particleId' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/strangenessInJets.cxx:1524:35: warning: variable 'chargeId' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/strangenessInJets.cxx:1578:23: warning: variable 'particleId' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/strangenessInJets.cxx:1578:35: warning: variable 'chargeId' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/strangenessInJets.cxx:2155:19: warning: variable 'particleId' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/strangenessInJets.cxx:2155:31: warning: variable 'chargeId' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx`

```text
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:93:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:1513:11: warning: variable 'centrality' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:1588:11: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:1844:13: warning: variable 'genMultiplicity' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:2153:13: warning: variable 'multiplicity' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx`

```text
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:79:8: warning: constructor does not initialize these fields: ccdb, mRunNumber, pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx`

```text
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:62:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/v0ptinvmassplots.cxx`

```text
PWGLF/Tasks/Strangeness/v0ptinvmassplots.cxx:76:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Tasks/Strangeness/zdccalderived.cxx`

```text
PWGLF/Tasks/Strangeness/zdccalderived.cxx:52:8: warning: constructor does not initialize these fields: ccdb, gainprofile, gainprofilevxy, hrecentereSpA, hrecenterecentSpA, hrecenterevxSpA, hrecenterevySpA, hrecenterevzSpA, shiftprofileA, shiftprofileC [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Utils/decay3bodyBuilderHelper.h`

```text
PWGLF/Utils/decay3bodyBuilderHelper.h:48:8: warning: constructor does not initialize these fields: mass, massV0, sign, momentum, position [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/decay3bodyBuilderHelper.h:98:3: warning: constructor does not initialize these fields: decay3bodyselections, svertexerselections [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/decay3bodyBuilderHelper.h:434:13: warning: variable 'rapidity' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:441:13: warning: variable 'pT' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:461:11: warning: variable 'cpa' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:471:11: warning: variable 'P' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:472:11: warning: variable 'ctau' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:629:11: warning: variable 'mass' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:629:17: warning: variable 'massErr' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:634:11: warning: variable 'massV0' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:634:19: warning: variable 'massV0Err' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:674:9: warning: variable 'n3bodyVtx' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:770:9: warning: variable 'nV0' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:806:11: warning: variable 'massForLambdaHyp' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/decay3bodyBuilderHelper.h:834:9: warning: variable 'n3bodyVtx' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Utils/inelGt.h`

```text
PWGLF/Utils/inelGt.h:117:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Utils/inelGt.h:44:3: warning: uninitialized record type: 'etaCharge' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Utils/nucleiUtils.h`

```text
PWGLF/Utils/nucleiUtils.h:422:5: warning: suspicious exception object created but not thrown; did you mean 'throw runtime_error'? [bugprone-throw-keyword-missing]
PWGLF/Utils/nucleiUtils.h:452:7: warning: constructor does not initialize these fields: mTpcBetheBlochParams, mSpecies [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/nucleiUtils.h:456:3: warning: constructor does not initialize these fields: mTpcBetheBlochParams [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Utils/pidTOFGeneric.h`

```text
PWGLF/Utils/pidTOFGeneric.h:337:7: warning: constructor does not initialize these fields: pidType [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/pidTOFGeneric.h:360:33: warning: slicing object from type 'TOFResoParamsV3' to 'Parameters<13>' discards 128 bytes of state [cppcoreguidelines-slicing]
PWGLF/Utils/pidTOFGeneric.h:383:11: warning: variable 'expSigma' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Utils/rsnOutput.h`

```text
PWGLF/Utils/rsnOutput.h:127:18: warning: variable 'currentType' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/rsnOutput.h:155:25: warning: variable 'currentTypeSys' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/rsnOutput.h:271:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:296:5: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:307:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:345:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:349:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:353:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:357:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:361:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:365:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:369:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:373:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:377:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:381:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
PWGLF/Utils/rsnOutput.h:385:16: warning: prefer using 'override' or (rarely) 'final' instead of 'virtual' [cppcoreguidelines-explicit-virtual-functions]
```

#### `PWGLF/Utils/strangenessBuilderHelper.h`

```text
PWGLF/Utils/strangenessBuilderHelper.h:42:1: warning: included header vector is not used directly [misc-include-cleaner]
PWGLF/Utils/strangenessBuilderHelper.h:148:8: warning: constructor does not initialize these fields: massGamma, massK0Short, massLambda, massAntiLambda, positionCovariance, momentumCovariance [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderHelper.h:186:8: warning: constructor does not initialize these fields: kfTrackCovarianceV0, kfTrackCovariancePos, kfTrackCovarianceNeg, covariance [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderHelper.h:243:3: warning: constructor does not initialize these fields: v0selections, cascadeselections [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderHelper.h:420:12: warning: variable 'cosPA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:612:11: warning: variable 'cosPA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:822:12: warning: variable 'cosPA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:1011:11: warning: variable 'massPosTrack' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:1011:25: warning: variable 'massNegTrack' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:1208:12: warning: variable 'cosPA' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:1219:11: warning: variable 'MLambda' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:1219:20: warning: variable 'SigmaLambda' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:1219:33: warning: variable 'MXi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:1219:38: warning: variable 'SigmaXi' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:1219:47: warning: variable 'MOmega' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderHelper.h:1219:55: warning: variable 'SigmaOmega' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGLF/Utils/strangenessBuilderModule.h`

```text
PWGLF/Utils/strangenessBuilderModule.h:46:1: warning: included header vector is not used directly [misc-include-cleaner]
PWGLF/Utils/strangenessBuilderModule.h:202:8: warning: constructor does not initialize these fields: v0indices, v0cores, v0covs, cascidx, kfcascidx, tracascidx, cascdata, kfcascdata, tracascdata, casccovs, kfcasccovs, tracasccovs, v0dataLink, cascdataLink, kfcascdataLink, tracascdataLink, v0trackXs, cascTrackXs, cascbb, v0daucovs, v0daucovIUs, v0dauPositions, v0dauPositionsIU, v0ivanovs, v0labels, v0mccores, v0CoreMCLabels, v0mccollref, casclabels, kfcasclabels, tracasclabels, bbtags, cascmccores, cascCoreMClabels, cascmccollrefs, v0FoundTag, cascFoundTag [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderModule.h:273:8: warning: constructor does not initialize these fields: mEnabledTables [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderModule.h:388:3: warning: constructor does not initialize these fields: mRunNumber, v0List, cascadeList, sorted_v0, sorted_cascade, v0sFromCascades, ao2dV0toV0List, v0Map [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderModule.h:421:3: warning: constructor does not initialize these fields: cascCoreToCascades, kfCascCoreToCascades, traCascCoreToCascades, cascadeToCascCores, cascadeToKFCascCores, cascadeToTraCascCores [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderModule.h:462:10: warning: constructor does not initialize these fields: xyz, posP, negP, momentum [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderModule.h:481:10: warning: constructor does not initialize these fields: label, motherLabel, mcCollision, pdgCode, pdgCodeMother, pdgCodeV0, pdgCodePositive, pdgCodeNegative, pdgCodeBachelor, isPhysicalPrimary, xyz, lxyz, posP, negP, bachP, momentum, mcParticlePositive, mcParticleNegative, mcParticleBachelor [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderModule.h:545:11: warning: variable 'f' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:982:13: warning: variable 'v0ListReconstructedSize' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:994:15: warning: variable 'originParticleIndex' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1134:18: warning: variable 'cascadeListReconstructedSize' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1145:17: warning: variable 'originParticleIndex' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1428:17: warning: variable 'lPt' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1432:17: warning: variable 'lPtot' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1437:17: warning: variable 'lLengthTraveled' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1523:11: warning: uninitialized record type: 'positivePositionIU' [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderModule.h:1524:11: warning: uninitialized record type: 'negativePositionIU' [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/strangenessBuilderModule.h:1967:17: warning: variable 'lPt' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1971:17: warning: variable 'lPtot' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1976:17: warning: variable 'lV0Ptot' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1981:17: warning: variable 'lLengthTraveled' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:1986:17: warning: variable 'lV0LengthTraveled' is not initialized [cppcoreguidelines-init-variables]
PWGLF/Utils/strangenessBuilderModule.h:2458:7: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGLF/Utils/svPoolCreator.h`

```text
PWGLF/Utils/svPoolCreator.h:36:8: warning: constructor does not initialize these fields: Idxtr [cppcoreguidelines-pro-type-member-init]
PWGLF/Utils/svPoolCreator.h:47:7: warning: constructor does not initialize these fields: track0Pdg, track1Pdg [cppcoreguidelines-pro-type-member-init]
```

### PWGMM

#### `PWGMM/Lumi/Tasks/LumiFDDFT0.cxx`

```text
PWGMM/Lumi/Tasks/LumiFDDFT0.cxx:124:8: warning: constructor does not initialize these fields: ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Lumi/Tasks/fitLumi.cxx`

```text
PWGMM/Lumi/Tasks/fitLumi.cxx:40:8: warning: constructor does not initialize these fields: nBins, nCollBins, relTS, startTimeInS, endTimeInS [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Lumi/Tasks/lumi.cxx`

```text
PWGMM/Lumi/Tasks/lumi.cxx:71:8: warning: constructor does not initialize these fields: ccdb, mRunNumber [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Lumi/Tasks/lumiStability.cxx`

```text
PWGMM/Lumi/Tasks/lumiStability.cxx:56:8: warning: constructor does not initialize these fields: ccdb, tsSOR, tsEOR [cppcoreguidelines-pro-type-member-init]
PWGMM/Lumi/Tasks/lumiStability.cxx:280:7: warning: Value stored to 'nOrbitsPerTF' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:282:7: warning: Value stored to 'nOrbitsPerTF' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:365:35: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGMM/Lumi/Tasks/lumiStability.cxx:366:35: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGMM/Lumi/Tasks/lumiStability.cxx:500:9: warning: Value stored to 'deltaIndex' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:501:9: warning: Value stored to 'deltaBC' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:648:11: warning: Value stored to 'deltaIndex' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:649:11: warning: Value stored to 'deltaBC' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:785:9: warning: Value stored to 'deltaIndex' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:786:9: warning: Value stored to 'deltaBC' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGMM/Lumi/Tasks/lumiStabilityLightIons.cxx`

```text
PWGMM/Lumi/Tasks/lumiStabilityLightIons.cxx:94:13: warning: member 'nBCsPerOrbit' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGMM/Lumi/Tasks/lumiStabilityPP.cxx`

```text
PWGMM/Lumi/Tasks/lumiStabilityPP.cxx:85:8: warning: constructor does not initialize these fields: ccdb, nBunchesFillingScheme, bcSOR, nBCsPerTF [cppcoreguidelines-pro-type-member-init]
PWGMM/Lumi/Tasks/lumiStabilityPP.cxx:96:13: warning: member 'nBCsPerOrbit' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGMM/Lumi/Tasks/lumiStabilityPP.cxx:138:18: warning: member 'timeAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGMM/Lumi/Tasks/lumiStabilityPP.cxx:138:69: warning: member 'bcIDAxis' of type 'const AxisSpec' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGMM/Lumi/Tasks/lumiZdcQa.cxx`

```text
PWGMM/Lumi/Tasks/lumiZdcQa.cxx:78:13: warning: member 'nBCsPerOrbit' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGMM/Lumi/macros/merger.C`

```text
PWGMM/Lumi/macros/merger.C:28:10: warning: variable 'tadd' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:33:10: warning: Value stored to 'list' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/macros/merger.C:33:10: warning: unused variable 'list' [clang-diagnostic-unused-variable]
PWGMM/Lumi/macros/merger.C:36:13: warning: variable 'fTimeStamp' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:37:10: warning: variable 'fVertexX' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:38:10: warning: variable 'fVertexY' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:39:10: warning: variable 'fVertexZ' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:40:10: warning: variable 'fVertexXY' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:41:10: warning: variable 'fVertexXX' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:42:10: warning: variable 'fVertexYY' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:43:10: warning: variable 'fVertexChi2' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:44:7: warning: variable 'fNContrib' is not initialized [cppcoreguidelines-init-variables]
PWGMM/Lumi/macros/merger.C:58:32: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGMM/Lumi/macros/merger.C:59:12: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `PWGMM/Lumi/macros/non_fac.C`

```text
PWGMM/Lumi/macros/non_fac.C:48:18: warning: unused parameter 'npar' [clang-diagnostic-unused-parameter]
PWGMM/Lumi/macros/non_fac.C:48:18: warning: parameter 'npar' is unused [misc-unused-parameters]
PWGMM/Lumi/macros/non_fac.C:48:34: warning: unused parameter 'gin' [clang-diagnostic-unused-parameter]
PWGMM/Lumi/macros/non_fac.C:48:34: warning: parameter 'gin' is unused [misc-unused-parameters]
PWGMM/Lumi/macros/non_fac.C:48:73: warning: unused parameter 'flag' [clang-diagnostic-unused-parameter]
PWGMM/Lumi/macros/non_fac.C:48:73: warning: parameter 'flag' is unused [misc-unused-parameters]
PWGMM/Lumi/macros/non_fac.C:53:9: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGMM/Lumi/macros/non_fac.C:135:9: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
PWGMM/Lumi/macros/non_fac.C:232:10: warning: Value stored to 'fout' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/macros/non_fac.C:232:10: warning: unused variable 'fout' [clang-diagnostic-unused-variable]
```

#### `PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx`

```text
PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx:64:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx:205:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx:295:7: warning: Value stored to 'dcaInfo' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx:378:7: warning: Value stored to 'dcaInfo' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx:454:5: warning: uninitialized record type: 'dcaInfOrig' [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx:455:5: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/TableProducer/percentiles.cxx`

```text
PWGMM/Mult/TableProducer/percentiles.cxx:47:8: warning: constructor does not initialize these fields: pdg, ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/dndeta-hi.cxx`

```text
PWGMM/Mult/Tasks/dndeta-hi.cxx:176:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/Tasks/dndeta-hi.cxx:822:11: warning: Value stored to 'cent' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/Tasks/dndeta-hi.cxx:825:11: warning: Value stored to 'cent' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/Tasks/dndeta-hi.cxx:835:14: warning: Value stored to 'pTrack' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/Tasks/dndeta-hi.cxx:836:14: warning: Value stored to 'nTrack' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGMM/Mult/Tasks/dndeta-mft.cxx`

```text
PWGMM/Mult/Tasks/dndeta-mft.cxx:74:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/dndeta.cxx`

```text
PWGMM/Mult/Tasks/dndeta.cxx:57:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/Tasks/dndeta.cxx:105:20: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:113:21: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:119:18: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:144:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:145:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:148:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:149:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:153:45: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:156:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:157:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:158:123: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:159:127: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:160:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:162:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:163:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:164:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:165:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:166:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:167:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:168:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:169:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:170:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:172:50: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:173:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:174:45: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:175:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:176:45: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:177:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:178:50: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:179:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:180:51: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:185:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:188:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:189:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:190:123: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:191:127: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:192:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:194:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:195:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:196:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:197:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:198:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:199:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:200:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:201:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:202:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:204:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:205:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:206:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:207:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:208:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:209:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:210:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:211:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:212:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:223:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:224:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:225:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:226:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:227:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:228:45: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:229:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:230:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:231:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:232:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:234:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:235:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:238:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:239:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:256:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:261:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:262:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:263:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:264:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:265:123: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:266:127: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:278:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:279:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:280:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:281:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:282:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:283:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:284:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:285:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:286:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:287:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:289:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:290:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:293:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:294:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:312:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:317:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:318:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:319:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:320:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:321:123: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:322:127: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:326:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:327:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:328:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:329:51: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:330:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:337:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:338:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:339:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:340:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:341:45: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:348:50: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:349:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:350:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:351:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:352:46: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:353:54: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:354:57: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:355:65: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:356:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:357:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:364:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:365:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:366:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:367:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:368:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:369:51: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:370:54: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:371:62: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:372:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/dndeta.cxx:373:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx`

```text
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:295:8: warning: constructor does not initialize these fields: pdg, ccdb, gCurrentHadronicRate [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4853:9: warning: uninitialized record type: 'dcaInfOrig' [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4854:9: warning: uninitialized record type: 'dcaInfo' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/effpt-mft.cxx`

```text
PWGMM/Mult/Tasks/effpt-mft.cxx:42:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/flatenicityFV0.cxx`

```text
PWGMM/Mult/Tasks/flatenicityFV0.cxx:96:20: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:103:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGMM/Mult/Tasks/flattenicty-chrg.cxx`

```text
PWGMM/Mult/Tasks/flattenicty-chrg.cxx:61:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/heavy-ion-mult.cxx`

```text
PWGMM/Mult/Tasks/heavy-ion-mult.cxx:127:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/mcdata_split_test.cxx`

```text
PWGMM/Mult/Tasks/mcdata_split_test.cxx:38:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/mftReassociationValidation.cxx`

```text
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:230:8: warning: constructor does not initialize these fields: pdg, ccdb [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:389:73: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:401:71: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:415:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:426:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:602:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:1032:7: warning: uninitialized record type: 'dcaInfOrig' [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:1139:7: warning: uninitialized record type: 'dcaInfOrig' [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:1404:7: warning: uninitialized record type: 'dcaInfOrig' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/multiplicityPbPb.cxx`

```text
PWGMM/Mult/Tasks/multiplicityPbPb.cxx:36:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/pseudoEffMFT.cxx`

```text
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:300:8: warning: constructor does not initialize these fields: pdg, ccdb, mOrbit, mPrevOrbit, layerMasks, gCurrentHadronicRate [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:387:36: warning: member 'mapping' of type 'const o2::itsmft::ChipMappingMFT' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:388:57: warning: member 'chipMap' of type 'const std::array<o2::itsmft::MFTChipMappingData, 936>' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGMM/Mult/Tasks/puremc-dndeta.cxx`

```text
PWGMM/Mult/Tasks/puremc-dndeta.cxx:44:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:59:17: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:60:20: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:70:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:73:43: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:101:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:105:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:106:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:107:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:110:42: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:113:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:114:54: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:116:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:117:113: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:118:107: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:119:117: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:120:123: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:121:127: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:124:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:125:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:128:45: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:131:44: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:132:67: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:135:45: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:161:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:181:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:194:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:197:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:202:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:228:37: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:253:39: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:261:41: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:295:49: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:309:53: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGMM/Mult/Tasks/run2dndeta.cxx`

```text
PWGMM/Mult/Tasks/run2dndeta.cxx:39:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGMM/Mult/Tasks/vertexing-fwd.cxx`

```text
PWGMM/Mult/Tasks/vertexing-fwd.cxx:151:7: warning: Value stored to 'dcaXY' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/Tasks/vertexing-fwd.cxx:274:11: warning: variable 'dcaXY' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGMM/UE/Tasks/dedxAnalysis.cxx`

```text
PWGMM/UE/Tasks/dedxAnalysis.cxx:58:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
PWGMM/UE/Tasks/dedxAnalysis.cxx:268:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/dedxAnalysis.cxx:270:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/dedxAnalysis.cxx:291:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/dedxAnalysis.cxx:293:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/dedxAnalysis.cxx:296:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/dedxAnalysis.cxx:298:59: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/dedxAnalysis.cxx:307:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/dedxAnalysis.cxx:309:58: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/dedxAnalysis.cxx:312:57: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/dedxAnalysis.cxx:314:57: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `PWGMM/UE/Tasks/uecharged.cxx`

```text
PWGMM/UE/Tasks/uecharged.cxx:55:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGMM/UE/Tasks/uecharged.cxx:197:38: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:198:40: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:199:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:200:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:201:31: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:202:30: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:203:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:204:32: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:207:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:231:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:232:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:233:22: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:238:29: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:239:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:240:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:241:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:245:36: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:246:29: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGMM/UE/Tasks/uecharged.cxx:247:28: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

### PWGUD

#### `PWGUD/AQC/udQC.cxx`

```text
PWGUD/AQC/udQC.cxx:54:8: warning: constructor does not initialize these fields: maxdEdxTPC, maxdEdxTOF [cppcoreguidelines-pro-type-member-init]
PWGUD/AQC/udQC.cxx:171:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQC.cxx:171:52: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQC.cxx:183:33: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQC.cxx:183:52: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQC.cxx:184:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQC.cxx:184:54: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQC.cxx:597:11: warning: variable 'ampFV0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQC.cxx:597:20: warning: variable 'ampFT0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQC.cxx:597:29: warning: variable 'ampFT0C' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQC.cxx:597:38: warning: variable 'ampFDDA' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQC.cxx:597:47: warning: variable 'ampFDDC' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQC.cxx:657:11: warning: variable 'ampFV0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQC.cxx:657:20: warning: variable 'ampFT0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQC.cxx:657:29: warning: variable 'ampFT0C' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQC.cxx:657:38: warning: variable 'ampFDDA' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQC.cxx:657:47: warning: variable 'ampFDDC' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/AQC/udQCmidRap.cxx`

```text
PWGUD/AQC/udQCmidRap.cxx:47:8: warning: constructor does not initialize these fields: maxdEdxTPC, maxdEdxTOF [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/AQC/udQcMuon.cxx`

```text
PWGUD/AQC/udQcMuon.cxx:174:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQcMuon.cxx:174:54: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQcMuon.cxx:187:34: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQcMuon.cxx:187:54: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQcMuon.cxx:188:35: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQcMuon.cxx:188:56: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/AQC/udQcMuon.cxx:591:11: warning: variable 'ampFV0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQcMuon.cxx:591:20: warning: variable 'ampFT0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQcMuon.cxx:591:29: warning: variable 'ampFT0C' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQcMuon.cxx:591:38: warning: variable 'ampFDDA' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQcMuon.cxx:591:47: warning: variable 'ampFDDC' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQcMuon.cxx:652:11: warning: variable 'ampFV0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQcMuon.cxx:652:20: warning: variable 'ampFT0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQcMuon.cxx:652:29: warning: variable 'ampFT0C' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQcMuon.cxx:652:38: warning: variable 'ampFDDA' is not initialized [cppcoreguidelines-init-variables]
PWGUD/AQC/udQcMuon.cxx:652:47: warning: variable 'ampFDDC' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Core/DGPIDSelector.cxx`

```text
PWGUD/Core/DGPIDSelector.cxx:40:1: warning: constructor does not initialize these fields: mnumPart, mcutPID, mcutDetector, mcutType, mcutApply, mptMin, mptMax, mdetValuemin, mdetValuemax [cppcoreguidelines-pro-type-member-init]
PWGUD/Core/DGPIDSelector.cxx:298:7: warning: variable 'cnt' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/DGPIDSelector.cxx:526:44: warning: Division by zero [clang-analyzer-core.DivideZero]
```

#### `PWGUD/Core/DGPIDSelector.h`

```text
PWGUD/Core/DGPIDSelector.h:386:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGUD/Core/DGPIDSelector.h:398:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGUD/Core/SGTrackSelector.h`

```text
PWGUD/Core/SGTrackSelector.h:62:9: warning: variable 'pi' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/SGTrackSelector.h:62:13: warning: variable 'ka' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/SGTrackSelector.h:62:17: warning: variable 'pr' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/SGTrackSelector.h:63:9: warning: variable 'tpi' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/SGTrackSelector.h:63:14: warning: variable 'tka' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/SGTrackSelector.h:63:19: warning: variable 'tpr' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Core/UDFSParser.cxx`

```text
PWGUD/Core/UDFSParser.cxx:48:7: warning: variable 'bucket' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/UDFSParser.cxx:159:9: warning: variable 'token' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Core/UDGoodRunSelector.cxx`

```text
PWGUD/Core/UDGoodRunSelector.cxx:28:1: warning: constructor does not initialize these fields: misActive [cppcoreguidelines-pro-type-member-init]
PWGUD/Core/UDGoodRunSelector.cxx:121:5: warning: Opened stream never closed. Potential resource leak [clang-analyzer-unix.Stream]
PWGUD/Core/UDGoodRunSelector.cxx:127:7: warning: variable 'runNumber' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Core/UDGoodRunSelector.h`

```text
PWGUD/Core/UDGoodRunSelector.h:24:3: warning: constructor does not initialize these fields: misActive [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h`

```text
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:90:11: warning: variable 'deltaPhi' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:95:11: warning: variable 'part1' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:95:18: warning: variable 'part2' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Core/UPCPairCuts.h`

```text
PWGUD/Core/UPCPairCuts.h:175:10: warning: variable 'massD1' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/UPCPairCuts.h:175:18: warning: variable 'massD2' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/UPCPairCuts.h:175:26: warning: variable 'massM' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Core/decayTree.cxx`

```text
PWGUD/Core/decayTree.cxx:107:1: warning: constructor does not initialize these fields: fisFinal, fCounter, fStatus, fPID, fPIDfun, fmassMin, fmassMax, fptMin, fptMax, fetaMin, fetaMax, fncltpcMin, fncltpcMax, fchi2ncltpcMin, fchi2ncltpcMax, fdcaxyMax, fdcazMax, fnmassBins, fmassHistMax, fmassHistMin, fnmomBins, fmomHistMax, fmomHistMin, fCharge [cppcoreguidelines-pro-type-member-init]
PWGUD/Core/decayTree.cxx:232:1: warning: constructor does not initialize these fields: fStatus, fnTracksMin, fnTracksMax, frgtwtofMin, fdBCMin, fdBCMax, fChargeState, fnFinals [cppcoreguidelines-pro-type-member-init]
PWGUD/Core/decayTree.cxx:275:7: warning: variable 'pid' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Core/decayTree.cxx:276:7: warning: variable 'pidfun' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Core/decayTree.h`

```text
PWGUD/Core/decayTree.h:168:3: warning: constructor does not initialize these fields: fAngleMin, fAngleMax [cppcoreguidelines-pro-type-member-init]
PWGUD/Core/decayTree.h:215:3: warning: constructor does not initialize these fields: fChargeState [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/TableProducer/DGBCCandProducer.cxx`

```text
PWGUD/TableProducer/DGBCCandProducer.cxx:156:9: warning: variable 'indBCToSave' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/DGBCCandProducer.cxx:240:9: warning: variable 'indBCToSave' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/DGBCCandProducer.cxx:422:12: warning: variable 'nCharge' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/DGBCCandProducer.cxx:556:9: warning: variable 'isDG1' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/DGBCCandProducer.cxx:556:16: warning: variable 'isDG2' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/DGBCCandProducer.cxx:557:9: warning: variable 'ntr1' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/DGBCCandProducer.cxx:557:15: warning: variable 'ntr2' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/TableProducer/SGCandProducer.cxx`

```text
PWGUD/TableProducer/SGCandProducer.cxx:69:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/TableProducer/UPCCandidateProducer.cxx`

```text
PWGUD/TableProducer/UPCCandidateProducer.cxx:812:9: warning: Value stored to 'curbc' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/TableProducer/dgCandProducer.cxx`

```text
PWGUD/TableProducer/dgCandProducer.cxx:64:8: warning: constructor does not initialize these fields: mRunNumber, ccdb [cppcoreguidelines-pro-type-member-init]
PWGUD/TableProducer/dgCandProducer.cxx:426:13: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `PWGUD/TableProducer/fwdTrackPropagation.cxx`

```text
PWGUD/TableProducer/fwdTrackPropagation.cxx:52:8: warning: constructor does not initialize these fields: fCCDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/TableProducer/tauEventTableProducer.cxx`

```text
PWGUD/TableProducer/tauEventTableProducer.cxx:48:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGUD/TableProducer/tauEventTableProducer.cxx:516:11: warning: Value stored to 'problem' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/TableProducer/twoTracksEventTableProducer.cxx`

```text
PWGUD/TableProducer/twoTracksEventTableProducer.cxx:52:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGUD/TableProducer/twoTracksEventTableProducer.cxx:580:11: warning: Value stored to 'problem' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx`

```text
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:64:8: warning: constructor does not initialize these fields: fCCDB [cppcoreguidelines-pro-type-member-init]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:303:72: warning: forwarding reference parameter 'func' is never forwarded inside the function body [cppcoreguidelines-missing-std-forward]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:397:11: warning: variable 'px' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:397:15: warning: variable 'py' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:397:19: warning: variable 'pz' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:398:9: warning: variable 'sign' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:501:5: warning: uninitialized record type: 'dcaOrig' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/TableProducer/upcCandProducerMuon.cxx`

```text
PWGUD/TableProducer/upcCandProducerMuon.cxx:56:8: warning: constructor does not initialize these fields: fCCDB [cppcoreguidelines-pro-type-member-init]
PWGUD/TableProducer/upcCandProducerMuon.cxx:246:72: warning: forwarding reference parameter 'func' is never forwarded inside the function body [cppcoreguidelines-missing-std-forward]
PWGUD/TableProducer/upcCandProducerMuon.cxx:340:11: warning: variable 'px' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/upcCandProducerMuon.cxx:340:15: warning: variable 'py' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/upcCandProducerMuon.cxx:340:19: warning: variable 'pz' is not initialized [cppcoreguidelines-init-variables]
PWGUD/TableProducer/upcCandProducerMuon.cxx:341:9: warning: variable 'sign' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Tasks/FwdMuonsUPC.cxx`

```text
PWGUD/Tasks/FwdMuonsUPC.cxx:189:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGUD/Tasks/FwdMuonsUPC.cxx:956:7: warning: uninitialized record type: 'zdc' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/analysisMCDPMJetSGv3.cxx`

```text
PWGUD/Tasks/analysisMCDPMJetSGv3.cxx:72:13: warning: member 'codePion' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGUD/Tasks/analysisMCDPMJetSGv3.cxx:73:13: warning: member 'codeKaon' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGUD/Tasks/analysisMCDPMJetSGv3.cxx:74:13: warning: member 'codeProton' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGUD/Tasks/decayTreeAnalyzer.cxx`

```text
PWGUD/Tasks/decayTreeAnalyzer.cxx:42:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/dgCandAnalyzer.cxx`

```text
PWGUD/Tasks/dgCandAnalyzer.cxx:53:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/diffMCQA.cxx`

```text
PWGUD/Tasks/diffMCQA.cxx:49:8: warning: constructor does not initialize these fields: maxdEdxTPC, maxdEdxTOF [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/diffQA.cxx`

```text
PWGUD/Tasks/diffQA.cxx:52:8: warning: constructor does not initialize these fields: maxdEdxTPC, maxdEdxTOF [cppcoreguidelines-pro-type-member-init]
PWGUD/Tasks/diffQA.cxx:183:31: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:183:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:184:31: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:184:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:556:11: warning: variable 'ampFV0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:556:20: warning: variable 'ampFT0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:556:29: warning: variable 'ampFT0C' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:556:38: warning: variable 'ampFDDA' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:556:47: warning: variable 'ampFDDC' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:557:10: warning: variable 'isDGcandidate' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:596:11: warning: variable 'ampFV0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:596:20: warning: variable 'ampFT0A' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:596:29: warning: variable 'ampFT0C' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:596:38: warning: variable 'ampFDDA' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:596:47: warning: variable 'ampFDDC' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:745:9: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
PWGUD/Tasks/diffQA.cxx:748:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:750:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:754:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:756:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:760:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:762:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:766:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:768:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:772:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:774:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:778:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:780:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:784:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:786:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:790:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:792:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:796:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:798:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:802:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:804:47: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:808:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:810:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:814:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:816:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:820:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:822:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:826:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:828:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:832:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:834:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:838:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:840:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:844:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:846:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:850:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:852:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:856:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:858:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:862:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:864:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:868:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:870:48: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
PWGUD/Tasks/diffQA.cxx:949:14: warning: variable 'bc1' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:949:19: warning: variable 'bc2' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:949:24: warning: variable 'bc3' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/diffQA.cxx:953:7: warning: Value stored to 'bc3' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusivePentaquark.cxx`

```text
PWGUD/Tasks/exclusivePentaquark.cxx:119:5: warning: Value stored to 'gapSide' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusivePhiLeptons.cxx`

```text
PWGUD/Tasks/exclusivePhiLeptons.cxx:262:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusivePhiLeptons.cxx:288:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusivePhiLeptons.cxx:314:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusivePhiLeptonsTrees.cxx`

```text
PWGUD/Tasks/exclusivePhiLeptonsTrees.cxx:240:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusivePhiLeptonsTrees.cxx:257:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusivePhiLeptonsTrees.cxx:274:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusiveTwoProtons.cxx`

```text
PWGUD/Tasks/exclusiveTwoProtons.cxx:287:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusiveTwoProtons.cxx:330:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusiveTwoProtonsSG.cxx`

```text
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:314:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:358:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/flowCorrelationsUpc.cxx`

```text
PWGUD/Tasks/flowCorrelationsUpc.cxx:337:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGUD/Tasks/flowCumulantsUpc.cxx`

```text
PWGUD/Tasks/flowCumulantsUpc.cxx:69:8: warning: constructor does not initialize these fields: ccdb, fPtAxis [cppcoreguidelines-pro-type-member-init]
PWGUD/Tasks/flowCumulantsUpc.cxx:470:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/flowCumulantsUpc.cxx:470:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/flowCumulantsUpc.cxx:497:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/flowCumulantsUpc.cxx:497:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Tasks/flowMcUpc.cxx`

```text
PWGUD/Tasks/flowMcUpc.cxx:49:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/sgD0Analyzer.cxx`

```text
PWGUD/Tasks/sgD0Analyzer.cxx:40:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/sgExcUniverse.cxx`

```text
PWGUD/Tasks/sgExcUniverse.cxx:150:13: warning: variable 'hypothesis' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Tasks/sgExclOmega.cxx`

```text
PWGUD/Tasks/sgExclOmega.cxx:42:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGUD/Tasks/sgExclOmega.cxx:123:5: warning: Value stored to 'gapSide' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/sgFITAnalyzer.cxx`

```text
PWGUD/Tasks/sgFITAnalyzer.cxx:57:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/sgFourPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgFourPiAnalyzer.cxx:41:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/sgInclJpsi.cxx`

```text
PWGUD/Tasks/sgInclJpsi.cxx:41:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/sgPIDSpectraTable.cxx`

```text
PWGUD/Tasks/sgPIDSpectraTable.cxx:103:11: warning: variable 'tpcpi' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:103:18: warning: variable 'tpcka' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:103:25: warning: variable 'tpcel' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:103:32: warning: variable 'tpcpr' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:103:39: warning: variable 'tofpi' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:103:46: warning: variable 'tofka' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:103:53: warning: variable 'tofpr' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:103:60: warning: variable 'tofel' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:104:11: warning: variable 'tpcde' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:104:18: warning: variable 'tofde' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:104:25: warning: variable 'tpcmu' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/sgPIDSpectraTable.cxx:104:32: warning: variable 'tofmu' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Tasks/sgSixPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgSixPiAnalyzer.cxx:40:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/sgSpectraAnalyzer.cxx`

```text
PWGUD/Tasks/sgSpectraAnalyzer.cxx:66:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
PWGUD/Tasks/sgSpectraAnalyzer.cxx:236:9: warning: Value stored to 'gapSide' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/sgTwoPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgTwoPiAnalyzer.cxx:57:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/sginclusivePhiKstarSD.cxx`

```text
PWGUD/Tasks/sginclusivePhiKstarSD.cxx:66:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/testMcStdTabsRl.cxx`

```text
PWGUD/Tasks/testMcStdTabsRl.cxx:44:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/upcCandidateAnalyzer.cxx`

```text
PWGUD/Tasks/upcCandidateAnalyzer.cxx:416:15: warning: variable 'mcPartId1' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:417:15: warning: variable 'mcPartId2' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Tasks/upcEventITSROFcounter.cxx`

```text
PWGUD/Tasks/upcEventITSROFcounter.cxx:54:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/upcJpsiCorr.cxx`

```text
PWGUD/Tasks/upcJpsiCorr.cxx:1320:7: warning: uninitialized record type: 'recoTrack' [cppcoreguidelines-pro-type-member-init]
PWGUD/Tasks/upcJpsiCorr.cxx:1321:7: warning: uninitialized record type: 'truePart' [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/upcMft.cxx`

```text
PWGUD/Tasks/upcMft.cxx:64:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx`

```text
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:711:9: warning: Value stored to 'nTracksCharged' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:711:26: warning: Although the value stored to 'sumPt' is used in the enclosing expression, the value is never actually read from 'sumPt' [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:771:9: warning: Value stored to 'nTracksCharged' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:771:26: warning: Although the value stored to 'sumPt' is used in the enclosing expression, the value is never actually read from 'sumPt' [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/upcPionAnalysis.cxx`

```text
PWGUD/Tasks/upcPionAnalysis.cxx:158:13: warning: variable 'deltaPhi' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/upcPionAnalysis.cxx:163:13: warning: variable 'part1' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/upcPionAnalysis.cxx:163:20: warning: variable 'part2' is not initialized [cppcoreguidelines-init-variables]
```

#### `PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx`

```text
PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx:76:8: warning: constructor does not initialize these fields: pdgDB [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/upcRhoAnalysis.cxx`

```text
PWGUD/Tasks/upcRhoAnalysis.cxx:191:15: warning: member 'pcEtaCut' of type 'const float' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGUD/Tasks/upcRhoAnalysis.cxx:192:13: warning: member 'nPions' of type 'const int' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
PWGUD/Tasks/upcRhoAnalysis.cxx:193:26: warning: member 'runNumbers' of type 'const std::vector<int>' is const qualified [cppcoreguidelines-avoid-const-or-ref-data-members]
```

#### `PWGUD/Tasks/upcTauRl.cxx`

```text
PWGUD/Tasks/upcTauRl.cxx:128:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `PWGUD/Tasks/upcTauTau13topo.cxx`

```text
PWGUD/Tasks/upcTauTau13topo.cxx:1852:11: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGUD/Tasks/upcTauTau13topo.cxx:1962:11: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGUD/Tasks/upcTauTau13topo.cxx:1990:9: warning: result of integer division used in a floating point context; possible loss of precision [bugprone-integer-division]
PWGUD/Tasks/upcTauTau13topo.cxx:2144:14: warning: variable 'clusterSizes' is not initialized [cppcoreguidelines-init-variables]
PWGUD/Tasks/upcTauTau13topo.cxx:4650:87: warning: operator has equivalent nested operands [misc-redundant-expression]
PWGUD/Tasks/upcTauTau13topo.cxx:4895:44: warning: operator has equivalent nested operands [misc-redundant-expression]
```

#### `PWGUD/Tasks/upcVetoAnalysis.cxx`

```text
PWGUD/Tasks/upcVetoAnalysis.cxx:49:8: warning: constructor does not initialize these fields: hOrbitTotal, hOrbit0n0n, hOrbit0nXn, hOrbitXn0n, hOrbitXnXn, hOrbitZNA, hOrbitZNC, hOrbitTCE, hOrbitV0A_Total, hOrbitV0A_0n0n, hOrbitV0A_0nXn, hOrbitV0A_Xn0n, hOrbitV0A_XnXn, hOrbitT0A_Total, hOrbitT0A_0n0n, hOrbitT0A_0nXn, hOrbitT0A_Xn0n, hOrbitT0A_XnXn [cppcoreguidelines-pro-type-member-init]
```

### Tools

#### `Tools/KFparticle/KFUtilities.h`

```text
Tools/KFparticle/KFUtilities.h:35:10: error: 'KFPTrack.h' file not found [clang-diagnostic-error]
```

#### `Tools/KFparticle/qaKFEventTrack.cxx`

```text
Tools/KFparticle/qaKFEventTrack.cxx:59:8: warning: constructor does not initialize these fields: ccdb, lut, runNumber [cppcoreguidelines-pro-type-member-init]
Tools/KFparticle/qaKFEventTrack.cxx:515:8: warning: constructor does not initialize these fields: ccdb, lut, runNumber [cppcoreguidelines-pro-type-member-init]
```

#### `Tools/KFparticle/qaKFParticle.cxx`

```text
Tools/KFparticle/qaKFParticle.cxx:64:8: warning: constructor does not initialize these fields: ccdb, pdgdb, lut, runNumber [cppcoreguidelines-pro-type-member-init]
```

#### `Tools/KFparticle/qaKFParticleLc.cxx`

```text
Tools/KFparticle/qaKFParticleLc.cxx:58:8: warning: constructor does not initialize these fields: ccdb, lut, runNumber [cppcoreguidelines-pro-type-member-init]
```

#### `Tools/ML/model.h`

```text
Tools/ML/model.h:25:10: error: 'onnxruntime_c_api.h' file not found [clang-diagnostic-error]
```

#### `Tools/PIDML/pidMlBatchEffAndPurProducer.cxx`

```text
Tools/PIDML/pidMlBatchEffAndPurProducer.cxx:114:82: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlBatchEffAndPurProducer.cxx:114:135: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlBatchEffAndPurProducer.cxx:115:86: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlBatchEffAndPurProducer.cxx:115:143: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlBatchEffAndPurProducer.cxx:134:7: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
Tools/PIDML/pidMlBatchEffAndPurProducer.cxx:183:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `Tools/PIDML/pidMlEffAndPurProducer.cxx`

```text
Tools/PIDML/pidMlEffAndPurProducer.cxx:79:5: warning: switching on non-enum value without default case may not cover all cases [bugprone-switch-missing-default-case]
```

#### `Tools/PIDML/pidMlProducer.cxx`

```text
Tools/PIDML/pidMlProducer.cxx:113:93: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:114:95: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:115:93: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:116:110: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:117:95: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:118:93: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:119:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:120:79: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:121:79: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:122:79: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:123:79: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:124:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:125:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:126:77: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:127:85: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:128:93: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:129:101: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:130:85: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:131:83: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:138:89: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tools/PIDML/pidMlProducer.cxx:139:93: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `Tools/PIDML/pidOnnxModel.h`

```text
Tools/PIDML/pidOnnxModel.h:65:6: warning: function 'readJsonFile' is not needed and will not be emitted [clang-diagnostic-unneeded-internal-declaration]
```

### Tutorials

#### `Tutorials/OpenData/flowAnalysis.cxx`

```text
Tutorials/OpenData/flowAnalysis.cxx:53:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx`

```text
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:55:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:185:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:186:25: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:187:26: warning: do not use reinterpret_cast [cppcoreguidelines-pro-type-reinterpret-cast]
```

#### `Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx`

```text
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:48:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:106:12: warning: variable 'dnx' is not initialized [cppcoreguidelines-init-variables]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:106:17: warning: variable 'val' is not initialized [cppcoreguidelines-init-variables]
```

#### `Tutorials/PWGEM/Cocktail/plotLFCocktail.C`

```text
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:30:3: warning: suspicious string literal, probably missing a comma [bugprone-suspicious-missing-comma]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:37:16: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:51:5: warning: do not use C-style cast to downcast from a base to a derived class; use dynamic_cast instead [cppcoreguidelines-pro-type-cstyle-cast]
```

#### `Tutorials/PWGLF/Resonance/resonancesCombine.cxx`

```text
Tutorials/PWGLF/Resonance/resonancesCombine.cxx:40:8: warning: constructor does not initialize these fields: rapidity, mass, pT, paircharge [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/PWGLF/Resonance/resonances_step1.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step1.cxx:35:8: warning: constructor does not initialize these fields: rapidity, mass, pT, paircharge [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/PWGLF/Resonance/resonances_step2.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step2.cxx:39:8: warning: constructor does not initialize these fields: rapidity, mass, pT, paircharge [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/PWGLF/Resonance/resonances_step6.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step6.cxx:38:8: warning: constructor does not initialize these fields: rapidity, mass, pT, paircharge [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/Skimming/spectraTPCAnalyser.cxx`

```text
Tutorials/Skimming/spectraTPCAnalyser.cxx:57:24: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tutorials/Skimming/spectraTPCAnalyser.cxx:58:25: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `Tutorials/Skimming/spectraTPCReference.cxx`

```text
Tutorials/Skimming/spectraTPCReference.cxx:57:24: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
Tutorials/Skimming/spectraTPCReference.cxx:58:25: warning: result of a `data()` call may not be null terminated, provide size information to the callee to prevent potential issues [bugprone-suspicious-stringview-data-usage]
```

#### `Tutorials/src/ccdbaccess.cxx`

```text
Tutorials/src/ccdbaccess.cxx:38:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/src/efficiencyGlobal.cxx`

```text
Tutorials/src/efficiencyGlobal.cxx:36:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/src/efficiencyPerRun.cxx`

```text
Tutorials/src/efficiencyPerRun.cxx:39:8: warning: constructor does not initialize these fields: ccdb [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/src/mcHistograms.cxx`

```text
Tutorials/src/mcHistograms.cxx:48:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/src/tableIOout.cxx`

```text
Tutorials/src/tableIOout.cxx:44:8: warning: constructor does not initialize these fields: minpt, maxpt [cppcoreguidelines-pro-type-member-init]
Tutorials/src/tableIOout.cxx:72:8: warning: constructor does not initialize these fields: mineta, maxeta [cppcoreguidelines-pro-type-member-init]
```

#### `Tutorials/src/usingPDGService.cxx`

```text
Tutorials/src/usingPDGService.cxx:23:8: warning: constructor does not initialize these fields: pdg [cppcoreguidelines-pro-type-member-init]
```
