# Report from Cppcheck

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `arrayIndexThenCheck`                | 1 |
| `assignBoolToFloat`                  | 5 |
| `badBitmaskCheck`                    | 4 |
| `bitwiseOnBoolean`                   | 12 |
| `constParameter`                     | 3 |
| `constParameterCallback`             | 2 |
| `constParameterPointer`              | 5 |
| `constParameterReference`            | 41 |
| `constVariable`                      | 27 |
| `constVariablePointer`               | 10 |
| `constVariableReference`             | 63 |
| `containerOutOfBounds`               | 9 |
| `cstyleCast`                         | 45 |
| `ctunullpointer`                     | 2 |
| `derefInvalidIteratorRedundantCheck` | 1 |
| `duplicateAssignExpression`          | 19 |
| `duplicateCondition`                 | 22 |
| `duplicateConditionalAssign`         | 1 |
| `duplicateExpression`                | 7 |
| `duplicateExpressionTernary`         | 2 |
| `identicalConditionAfterEarlyExit`   | 2 |
| `identicalInnerCondition`            | 1 |
| `internalAstError`                   | 1 |
| `iterateByValue`                     | 4 |
| `knownConditionTrueFalse`            | 193 |
| `knownEmptyContainer`                | 3 |
| `multiCondition`                     | 27 |
| `negativeContainerIndex`             | 3 |
| `noCopyConstructor`                  | 8 |
| `noExplicitConstructor`              | 8 |
| `noOperatorEq`                       | 7 |
| `nullPointer`                        | 7 |
| `nullPointerDefaultArg`              | 4 |
| `nullPointerRedundantCheck`          | 18 |
| `operatorEqVarError`                 | 4 |
| `passedByValue`                      | 28 |
| `postfixOperator`                    | 5 |
| `redundantAssignment`                | 34 |
| `redundantCondition`                 | 15 |
| `redundantInitialization`            | 12 |
| `returnByReference`                  | 32 |
| `selfAssignment`                     | 1 |
| `shadowArgument`                     | 3 |
| `shadowFunction`                     | 63 |
| `shadowMember`                       | 164 |
| `shadowVariable`                     | 90 |
| `shiftTooManyBitsSigned`             | 1 |
| `stlFindInsert`                      | 8 |
| `stlIfStrFind`                       | 1 |
| `stlcstrAssignment`                  | 8 |
| `truncLongCastAssignment`            | 7 |
| `uninitMemberVar`                    | 1 |
| `uninitMemberVarNoCtor`              | 34 |
| `uninitMemberVarPrivate`             | 12 |
| `unreachableCode`                    | 5 |
| `unusedPrivateFunction`              | 1 |
| `unusedStructMember`                 | 28 |
| `unusedVariable`                     | 20 |
| `useInitializationList`              | 3 |
| `uselessAssignmentArg`               | 1 |
| total                                | 1148 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`ALICE3`](#alice3)                 | 17 | 0.629 |
| [`Common`](#common)                 | 95 | 2.19 |
| [`DPG`](#dpg)                       | 42 | 1.18 |
| [`EventFiltering`](#eventfiltering) | 21 | 1.22 |
| [`PWGCF`](#pwgcf)                   | 211 | 0.744 |
| [`PWGDQ`](#pwgdq)                   | 46 | 0.634 |
| [`PWGEM`](#pwgem)                   | 88 | 0.937 |
| [`PWGHF`](#pwghf)                   | 33 | 0.244 |
| [`PWGJE`](#pwgje)                   | 51 | 0.509 |
| [`PWGLF`](#pwglf)                   | 272 | 0.936 |
| [`PWGMM`](#pwgmm)                   | 77 | 3.45 |
| [`PWGUD`](#pwgud)                   | 152 | 2.65 |
| [`Tools`](#tools)                   | 32 | 5.18 |
| [`Tutorials`](#tutorials)           | 11 | 0.908 |
| total                               | 1148 | 0.959 |

## Issues

### ALICE3

#### `ALICE3/Core/ConfigurationParser.cxx`

```text
ALICE3/Core/ConfigurationParser.cxx:72:11: performance: Inefficient usage of string::find() in condition; string::starts_with() could be faster. [stlIfStrFind]
```

#### `ALICE3/Core/GeometryContainer.h`

```text
ALICE3/Core/GeometryContainer.h:77:47: style: Argument 'cleanLutWhenLoaded' shadows outer function [shadowFunction]
```

#### `ALICE3/Core/OTFParticle.h`

```text
ALICE3/Core/OTFParticle.h:74:33: style: Argument 'collisionId' shadows outer function [shadowFunction]
ALICE3/Core/OTFParticle.h:78:38: style: Argument 'vt' shadows outer function [shadowFunction]
ALICE3/Core/OTFParticle.h:80:35: style: Argument 'decayRadius' shadows outer function [shadowFunction]
ALICE3/Core/OTFParticle.h:81:30: style: Argument 'vx' shadows outer function [shadowFunction]
ALICE3/Core/OTFParticle.h:81:46: style: Argument 'vy' shadows outer function [shadowFunction]
ALICE3/Core/OTFParticle.h:81:62: style: Argument 'vz' shadows outer function [shadowFunction]
ALICE3/Core/OTFParticle.h:87:31: style: Argument 'px' shadows outer function [shadowFunction]
ALICE3/Core/OTFParticle.h:87:47: style: Argument 'py' shadows outer function [shadowFunction]
ALICE3/Core/OTFParticle.h:87:63: style: Argument 'pz' shadows outer function [shadowFunction]
ALICE3/Core/OTFParticle.h:87:79: style: Argument 'e' shadows outer function [shadowFunction]
```

#### `ALICE3/Core/TrackUtilities.cxx`

```text
ALICE3/Core/TrackUtilities.cxx:34:74: style: Parameter 'o2track' can be declared as reference to const [constParameterReference]
```

#### `ALICE3/Tasks/alice3-lutmaker.cxx`

```text
ALICE3/Tasks/alice3-lutmaker.cxx:210:24: style: Condition 'i>=1' is always false [knownConditionTrueFalse]
ALICE3/Tasks/alice3-lutmaker.cxx:210:5: style: Statements following 'return' will never be executed. [unreachableCode]
```

#### `ALICE3/Tasks/alice3DqEfficiency.cxx`

```text
ALICE3/Tasks/alice3DqEfficiency.cxx:621:10: style: Local variable 'runPrefilter' shadows outer function [shadowFunction]
```

#### `ALICE3/Tasks/alice3PidEvaluation.cxx`

```text
ALICE3/Tasks/alice3PidEvaluation.cxx:253:64: style: Condition 'selectedHypothesis>=0' is always false [knownConditionTrueFalse]
```

### Common

#### `Common/CCDB/macros/upload_event_selection_params_run3.C`

```text
Common/CCDB/macros/upload_event_selection_params_run3.C:58:7: style: Condition 'uploadDefaultParameters' is always true [knownConditionTrueFalse]
```

#### `Common/CCDB/macros/upload_trigger_aliases.C`

```text
Common/CCDB/macros/upload_trigger_aliases.C:87:16: style: Variable 'al' can be declared as reference to const [constVariableReference]
```

#### `Common/Core/PID/PIDTOFParamService.h`

```text
Common/Core/PID/PIDTOFParamService.h:57:85: performance: Function parameter 'task' should be passed by const reference. [passedByValue]
Common/Core/PID/PIDTOFParamService.h:191:74: performance: Function parameter 'name' should be passed by const reference. [passedByValue]
Common/Core/PID/PIDTOFParamService.h:191:108: performance: Function parameter 'task' should be passed by const reference. [passedByValue]
```

#### `Common/Core/PID/ParamBase.h`

```text
Common/Core/PID/ParamBase.h:257:14: performance: Function 'GetParameters()' should return member 'mParameters' by const reference. [returnByReference]
Common/Core/PID/ParamBase.h:251:30: performance: Function parameter 'params' should be passed by const reference. [passedByValue]
```

#### `Common/Core/PID/TPCPIDResponse.h`

```text
Common/Core/PID/TPCPIDResponse.h:64:30: performance: Function 'GetBetheBlochParams()' should return member 'mBetheBlochParams' by const reference. [returnByReference]
Common/Core/PID/TPCPIDResponse.h:65:30: performance: Function 'GetResolutionParamsDefault()' should return member 'mResolutionParamsDefault' by const reference. [returnByReference]
Common/Core/PID/TPCPIDResponse.h:66:29: performance: Function 'GetResolutionParams()' should return member 'mResolutionParams' by const reference. [returnByReference]
```

#### `Common/Core/RecoDecay.h`

```text
Common/Core/RecoDecay.h:210:28: style: Argument 'y' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1341:22: style: Argument 'pt' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1341:31: style: Argument 'phi' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1350:22: style: Argument 'pt' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1350:31: style: Argument 'phi' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1359:22: style: Argument 'pt' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1359:31: style: Argument 'eta' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1368:21: style: Argument 'pt' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1368:30: style: Argument 'eta' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1378:21: style: Argument 'pt' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1378:30: style: Argument 'eta' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1388:21: style: Argument 'pt' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1388:30: style: Argument 'eta' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1400:27: style: Argument 'pt' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1400:36: style: Argument 'eta' shadows outer function [shadowFunction]
Common/Core/RecoDecay.h:1400:46: style: Argument 'phi' shadows outer function [shadowFunction]
```

#### `Common/Core/Zorro.h`

```text
Common/Core/Zorro.h:60:20: performance: Function 'getLastResult()' should return member 'mLastResult' by const reference. [returnByReference]
Common/Core/Zorro.h:61:20: performance: Function 'getTOIcounters()' should return member 'mTOIcounts' by const reference. [returnByReference]
Common/Core/Zorro.h:62:20: performance: Function 'getATcounters()' should return member 'mATcounts' by const reference. [returnByReference]
```

#### `Common/Core/ZorroSummary.cxx`

```text
Common/Core/ZorroSummary.cxx:42:11: style: Variable 'analysedToiCounters' can be declared as reference to const [constVariableReference]
Common/Core/ZorroSummary.cxx:37:11: style: Variable 'entry' can be declared as pointer to const [constVariablePointer]
```

#### `Common/TableProducer/eseTableProducer.cxx`

```text
Common/TableProducer/eseTableProducer.cxx:290:91: style: C-style pointer casting [cstyleCast]
```

#### `Common/TableProducer/match-mft-ft0.cxx`

```text
Common/TableProducer/match-mft-ft0.cxx:161:13: style: Variable 'minBCId' is reassigned a value before the old one has been used. [redundantAssignment]
```

#### `Common/TableProducer/match-mft-mch-data-mc.cxx`

```text
Common/TableProducer/match-mft-mch-data-mc.cxx:777:45: style: Unused variable: map_tagMatchingParams [unusedVariable]
```

#### `Common/TableProducer/match-mft-mch-data.cxx`

```text
Common/TableProducer/match-mft-mch-data.cxx:777:45: style: Unused variable: map_tagMatchingParams [unusedVariable]
```

#### `Common/TableProducer/occupancyTableProducer.cxx`

```text
Common/TableProducer/occupancyTableProducer.cxx:350:40: style: Argument 'nBCsPerTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:350:60: style: Argument 'bcSOR' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:364:40: style: Argument 'lastRun' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:364:58: style: Argument 'nBCsPerTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:364:78: style: Argument 'bcSOR' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:364:95: style: Argument 'time' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:364:110: style: Argument 'tfIdThis' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:364:125: style: Argument 'bcInTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1602:40: style: Argument 'nBCsPerTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1602:60: style: Argument 'bcSOR' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1616:40: style: Argument 'lastRun' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1616:58: style: Argument 'nBCsPerTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1616:78: style: Argument 'bcSOR' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1616:95: style: Argument 'time' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1616:110: style: Argument 'tfIdThis' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1616:125: style: Argument 'bcInTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1027:29: warning: Array index -1 is out of bounds. [negativeContainerIndex]
Common/TableProducer/occupancyTableProducer.cxx:1027:51: warning: Array index -1 is out of bounds. [negativeContainerIndex]
Common/TableProducer/occupancyTableProducer.cxx:1028:19: warning: Array index -1 is out of bounds. [negativeContainerIndex]
```

#### `Common/Tasks/qaMuon.cxx`

```text
Common/Tasks/qaMuon.cxx:3745:40: style: Expression is always false because 'else if' condition matches previous condition at line 3729. [multiCondition]
Common/Tasks/qaMuon.cxx:3816:40: style: Expression is always false because 'else if' condition matches previous condition at line 3800. [multiCondition]
Common/Tasks/qaMuon.cxx:1387:103: style: Argument 'fMatchingChi2MftMchUp' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1786:79: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1933:47: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1933:65: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1940:38: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1940:62: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1940:88: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1940:112: style: Argument 'fgValuesGlobal' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1940:145: style: Argument 'fgValuesCandidates' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2175:38: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2175:63: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2175:90: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2306:67: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2306:91: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2306:117: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2448:200: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2448:219: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2448:240: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2579:244: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2579:269: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2579:296: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2590:13: style: Variable 'fgValuesCollMatched' can be declared as reference to const [constVariableReference]
Common/Tasks/qaMuon.cxx:2651:13: style: Variable 'fgValuesCollMCH' can be declared as reference to const [constVariableReference]
```

#### `Common/Tasks/zdcExtraTableReader.cxx`

```text
Common/Tasks/zdcExtraTableReader.cxx:296:14: warning: Struct 'CalibStepData' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
Common/Tasks/zdcExtraTableReader.cxx:296:14: warning: Struct 'CalibStepData' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `Common/Tools/EventSelectionModule.h`

```text
Common/Tools/EventSelectionModule.h:1060:120: style: Parameter 'mapGlobalBcVtxZ' can be declared as reference to const [constParameterReference]
Common/Tools/EventSelectionModule.h:246:19: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
```

#### `Common/Tools/Multiplicity/MultModule.h`

```text
Common/Tools/Multiplicity/MultModule.h:1398:38: style: Parameter 'table' can be declared as reference to const [constParameterReference]
Common/Tools/Multiplicity/MultModule.h:1398:69: style: Parameter 'estimator' can be declared as reference to const [constParameterReference]
```

#### `Common/Tools/Multiplicity/macros/runCalibration.C`

```text
Common/Tools/Multiplicity/macros/runCalibration.C:43:26: style: Variable 'hGlauberFitRange' can be declared as pointer to const [constVariablePointer]
```

#### `Common/Tools/Multiplicity/macros/runGlauberFit.C`

```text
Common/Tools/Multiplicity/macros/runGlauberFit.C:287:20: style: Condition 'lAttempts<lMaxAttempts' is always true [knownConditionTrueFalse]
Common/Tools/Multiplicity/macros/runGlauberFit.C:103:34: warning: Either the condition '!file' is redundant or there is possible null pointer dereference: file. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:106:49: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:107:3: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:114:30: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:115:30: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:116:28: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:116:52: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
```

#### `Common/Tools/Multiplicity/macros/saveCorrelation.C`

```text
Common/Tools/Multiplicity/macros/saveCorrelation.C:63:9: style: Variable 'hNpNc' can be declared as pointer to const [constVariablePointer]
```

### DPG

#### `DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx`

```text
DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx:252:17: style: Local variable 'signedP' shadows outer variable [shadowVariable]
DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx:75:21: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
```

#### `DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx`

```text
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:134:21: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
```

#### `DPG/Tasks/AOTEvent/eventSelectionQa.cxx`

```text
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:104:69: style: Parameter 'bcs' can be declared as reference to const [constParameterReference]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:88:21: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:640:19: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
```

#### `DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx`

```text
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:800:43: style: inconclusive: Boolean expression 'pastActivityFT0' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:828:47: style: inconclusive: Boolean expression 'futureActivityFT0' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:828:67: style: inconclusive: Boolean expression 'futureActivityFDD' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:666:69: style: Parameter 'bcs' can be declared as reference to const [constParameterReference]
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:77:21: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
```

#### `DPG/Tasks/AOTEvent/macros/plotBcOccupancyQa.C`

```text
DPG/Tasks/AOTEvent/macros/plotBcOccupancyQa.C:293:11: style: Variable 'hAll' can be declared as pointer to const [constVariablePointer]
DPG/Tasks/AOTEvent/macros/plotBcOccupancyQa.C:297:13: style: Variable 'hPass' can be declared as pointer to const [constVariablePointer]
```

#### `DPG/Tasks/AOTEvent/macros/plotMcEventValidation.C`

```text
DPG/Tasks/AOTEvent/macros/plotMcEventValidation.C:415:14: style: Same expression on both sides of '&&' because 'reco' and 'gen' represent the same value. [knownConditionTrueFalse]
DPG/Tasks/AOTEvent/macros/plotMcEventValidation.C:190:9: style: Variable 'pPurityAssocVsNch' can be declared as pointer to const [constVariablePointer]
```

#### `DPG/Tasks/AOTEvent/matchingQa.cxx`

```text
DPG/Tasks/AOTEvent/matchingQa.cxx:204:69: style: Parameter 'bcs' can be declared as reference to const [constParameterReference]
```

#### `DPG/Tasks/AOTEvent/rofBorderQa.cxx`

```text
DPG/Tasks/AOTEvent/rofBorderQa.cxx:277:17: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
```

#### `DPG/Tasks/AOTEvent/timeDependentQa.cxx`

```text
DPG/Tasks/AOTEvent/timeDependentQa.cxx:248:21: style: Local variable 'nBCsPerOrbit' shadows outer member [shadowMember]
```

#### `DPG/Tasks/AOTTrack/MonitorFilterBit.cxx`

```text
DPG/Tasks/AOTTrack/MonitorFilterBit.cxx:242:16: style: Variable 'track' can be declared as reference to const [constVariableReference]
DPG/Tasks/AOTTrack/MonitorFilterBit.cxx:396:18: style: Variable 'iPart' can be declared as reference to const [constVariableReference]
```

#### `DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx`

```text
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:115:10: style: Variable 'mass' can be declared as const array [constVariable]
```

#### `DPG/Tasks/AOTTrack/derivedDataCreatorD0Calibration.cxx`

```text
DPG/Tasks/AOTTrack/derivedDataCreatorD0Calibration.cxx:122:9: warning: Member variable 'SelectedTrack::globalIndex' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/derivedDataCreatorD0Calibration.cxx:125:9: warning: Member variable 'SelectedTrack::pidPion' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/derivedDataCreatorD0Calibration.cxx:126:9: warning: Member variable 'SelectedTrack::pidKaon' has no initializer. [uninitMemberVarNoCtor]
```

#### `DPG/Tasks/AOTTrack/qaEventTrack.cxx`

```text
DPG/Tasks/AOTTrack/qaEventTrack.cxx:522:12: style: Local variable 'h1' shadows outer variable [shadowVariable]
DPG/Tasks/AOTTrack/qaEventTrack.cxx:549:12: style: Local variable 'h2' shadows outer variable [shadowVariable]
DPG/Tasks/AOTTrack/qaEventTrack.cxx:642:12: style: Local variable 'h1' shadows outer variable [shadowVariable]
DPG/Tasks/AOTTrack/qaEventTrack.cxx:669:12: style: Local variable 'h2' shadows outer variable [shadowVariable]
DPG/Tasks/AOTTrack/qaEventTrack.cxx:1602:30: portability: Shifting signed 32-bit value by 31 bits is implementation-defined behaviour [shiftTooManyBitsSigned]
```

#### `DPG/Tasks/AOTTrack/qaEventTrackLite.cxx`

```text
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:143:31: style: Parameter 'x' can be declared as pointer to const [constParameterPointer]
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:143:42: style: Parameter 'par' can be declared as pointer to const [constParameterPointer]
```

#### `DPG/Tasks/AOTTrack/qaImpPar.cxx`

```text
DPG/Tasks/AOTTrack/qaImpPar.cxx:310:107: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
DPG/Tasks/AOTTrack/qaImpPar.cxx:328:123: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
```

#### `DPG/Tasks/AOTTrack/qaMatchEff.cxx`

```text
DPG/Tasks/AOTTrack/qaMatchEff.cxx:1500:30: warning: Member variable 'qaMatchEff::itr_pdg' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaMatchEff.cxx:1640:19: style: Variable 'sayPrim' is reassigned a value before the old one has been used. [redundantAssignment]
DPG/Tasks/AOTTrack/qaMatchEff.cxx:282:107: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
```

#### `DPG/Tasks/FDD/qaFDD.cxx`

```text
DPG/Tasks/FDD/qaFDD.cxx:683:15: style: The if condition is the same as the previous if condition [duplicateCondition]
DPG/Tasks/FDD/qaFDD.cxx:686:15: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `DPG/Tasks/ITS/itsImpParStudies.cxx`

```text
DPG/Tasks/ITS/itsImpParStudies.cxx:493:15: style: Condition 'keepOnlyPhysPrimary' is always true [knownConditionTrueFalse]
DPG/Tasks/ITS/itsImpParStudies.cxx:255:107: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
DPG/Tasks/ITS/itsImpParStudies.cxx:273:123: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
```

#### `DPG/Tasks/TPC/tpcTreeCreatorLight.cxx`

```text
DPG/Tasks/TPC/tpcTreeCreatorLight.cxx:83:89: style: Argument 'dwnSmplFactor' shadows outer member [shadowMember]
```

### EventFiltering

#### `EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx`

```text
EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx:1186:62: style: Argument 'vGGs' shadows outer member [shadowMember]
EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx:1213:66: style: Argument 'vHNMs' shadows outer member [shadowMember]
```

#### `EventFiltering/PWGEM/globalDimuonFilter.cxx`

```text
EventFiltering/PWGEM/globalDimuonFilter.cxx:383:121: style: Parameter 'l' can be declared as reference to const [constParameterReference]
EventFiltering/PWGEM/globalDimuonFilter.cxx:383:162: style: Parameter 'r' can be declared as reference to const [constParameterReference]
```

#### `EventFiltering/PWGHF/HFFilter.cxx`

```text
EventFiltering/PWGHF/HFFilter.cxx:1663:26: style: Local variable 'whichSigmaC' shadows outer variable [shadowVariable]
```

#### `EventFiltering/PWGLF/filterf1proton.cxx`

```text
EventFiltering/PWGLF/filterf1proton.cxx:366:18: style: Expression is always true because 'else if' condition is opposite to previous condition at line 358. [multiCondition]
EventFiltering/PWGLF/filterf1proton.cxx:238:16: style: Local variable 'pT' shadows outer member [shadowMember]
EventFiltering/PWGLF/filterf1proton.cxx:386:17: style: Local variable 'pT' shadows outer member [shadowMember]
EventFiltering/PWGLF/filterf1proton.cxx:442:54: style: Argument 'ccdbApi' shadows outer member [shadowMember]
EventFiltering/PWGLF/filterf1proton.cxx:813:14: style: Local variable 'pT' shadows outer member [shadowMember]
EventFiltering/PWGLF/filterf1proton.cxx:832:16: style: Variable 'nTPCSigmaPos' can be declared as const array [constVariable]
EventFiltering/PWGLF/filterf1proton.cxx:833:16: style: Variable 'nTPCSigmaNeg' can be declared as const array [constVariable]
```

#### `EventFiltering/PWGLF/nucleiFilter.cxx`

```text
EventFiltering/PWGLF/nucleiFilter.cxx:299:5: warning: Member variable 'nucleiFilter::TriggerType' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGLF/nucleiFilter.cxx:434:13: style: Variable 'nSigmas' can be declared as const array [constVariable]
```

#### `EventFiltering/PWGLF/strangenessFilter.cxx`

```text
EventFiltering/PWGLF/strangenessFilter.cxx:803:18: style: Variable 'track' can be declared as reference to const [constVariableReference]
EventFiltering/PWGLF/strangenessFilter.cxx:753:15: style: Variable 'weigthsEta5' can be declared as const array [constVariable]
```

#### `EventFiltering/PWGMM/multFilter.cxx`

```text
EventFiltering/PWGMM/multFilter.cxx:265:14: style: Condition 'mRho>0' is always true [knownConditionTrueFalse]
EventFiltering/PWGMM/multFilter.cxx:246:30: style: Parameter 'signals' can be declared as const array [constParameter]
EventFiltering/PWGMM/multFilter.cxx:489:11: style: Variable 'weigthsEta5' can be declared as const array [constVariable]
EventFiltering/PWGMM/multFilter.cxx:502:11: style: Variable 'weigthsEta6' can be declared as const array [constVariable]
```

#### `EventFiltering/cefpTask.cxx`

```text
EventFiltering/cefpTask.cxx:72:32: style: Parameter 'config' can be declared as reference to const [constParameterReference]
```

### PWGCF

#### `PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2206:33: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2208:28: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2226:33: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2228:28: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:1856:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2006:11: style: Condition 'flagShowInfoFirstTrack' is always false [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2120:26: style: Condition 'occupancy>=250' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2172:30: style: Condition 'occupancy>=250' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:584:14: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:711:16: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
```

#### `PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:1380:11: style: Same expression used in consecutive assignments of 'fQ2122_20' and 'fQ1121_02'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:1410:11: style: Same expression used in consecutive assignments of 'fQ1133_30' and 'fQ1121_30'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:1436:11: style: Same expression used in consecutive assignments of 'fQ112122_110' and 'fQ1141_11'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:2310:11: style: Same expression used in consecutive assignments of 'fQ2122_20' and 'fQ1121_02'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:2340:11: style: Same expression used in consecutive assignments of 'fQ1133_30' and 'fQ1121_30'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:2366:11: style: Same expression used in consecutive assignments of 'fQ112122_110' and 'fQ1141_11'. [duplicateAssignExpression]
```

#### `PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:704:53: style: Argument 'ptHistogramAllchargeRec' shadows outer member [shadowMember]
```

#### `PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:1575:92: style: Argument 'recoV0s' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:1578:28: style: Argument 'k0sPosDauList' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:1578:49: style: Argument 'k0sNegDauList' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:1326:49: performance: Function parameter 'ParticleList' should be passed by const reference. [passedByValue]
```

#### `PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:1563:11: style: Same expression used in consecutive assignments of 'fQ2122_20' and 'fQ1121_02'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:1593:11: style: Same expression used in consecutive assignments of 'fQ1133_30' and 'fQ1121_30'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:1619:11: style: Same expression used in consecutive assignments of 'fQ112122_110' and 'fQ1141_11'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:2591:11: style: Same expression used in consecutive assignments of 'fQ2122_20' and 'fQ1121_02'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:2621:11: style: Same expression used in consecutive assignments of 'fQ1133_30' and 'fQ1121_30'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:2647:11: style: Same expression used in consecutive assignments of 'fQ112122_110' and 'fQ1141_11'. [duplicateAssignExpression]
```

#### `PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:1379:11: style: Same expression used in consecutive assignments of 'fQ2122_20' and 'fQ1121_02'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:1409:11: style: Same expression used in consecutive assignments of 'fQ1133_30' and 'fQ1121_30'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:1435:11: style: Same expression used in consecutive assignments of 'fQ112122_110' and 'fQ1141_11'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:2309:11: style: Same expression used in consecutive assignments of 'fQ2122_20' and 'fQ1121_02'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:2339:11: style: Same expression used in consecutive assignments of 'fQ1133_30' and 'fQ1121_30'. [duplicateAssignExpression]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:2365:11: style: Same expression used in consecutive assignments of 'fQ112122_110' and 'fQ1141_11'. [duplicateAssignExpression]
```

#### `PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:2266:18: error: Syntax Error: AST broken, 'if' doesn't have two operands. [internalAstError]
```

#### `PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx`

```text
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:936:16: style: Local variable 'processHyperPairs' shadows outer function [shadowFunction]
```

#### `PWGCF/Femto/Tasks/femtoPairEfficiency.cxx`

```text
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:326:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:327:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGCF/Femto3D/Core/femto3dPairTask.h`

```text
PWGCF/Femto3D/Core/femto3dPairTask.h:175:14: warning: Member variable 'FemtoPair::_magfield1' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:175:14: warning: Member variable 'FemtoPair::_magfield2' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:175:14: warning: Member variable 'FemtoPair::_pdg1' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:175:14: warning: Member variable 'FemtoPair::_pdg2' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:122:76: style: Parameter 'second4momentum' can be declared as reference to const [constParameterReference]
PWGCF/Femto3D/Core/femto3dPairTask.h:139:79: style: Parameter 'second4momentum' can be declared as reference to const [constParameterReference]
```

#### `PWGCF/FemtoDream/Core/femtoDreamCascadeSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamCascadeSelection.h:205:26: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
```

#### `PWGCF/FemtoDream/Core/femtoDreamCollisionSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamCollisionSelection.h:397:74: performance: Function parameter 'flat' should be passed by const reference. [passedByValue]
```

#### `PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h`

```text
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:193:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:194:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:195:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:196:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
```

#### `PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h`

```text
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:63:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:106:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:214:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:261:18: style: Redundant initialization for 'childIDs'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:455:22: style: Redundant initialization for 'childIDs'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:694:22: style: Unused variable: tmpIDtrack [unusedVariable]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:852:22: style: Unused variable: tmpIDtrack [unusedVariable]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:1014:22: style: Unused variable: tmpIDtrack [unusedVariable]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:1179:22: style: Unused variable: tmpIDtrack [unusedVariable]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:129:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:125:30: style: Unused variable: MatchedWorkflows [unusedVariable]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:353:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx:278:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:415:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:447:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:477:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:513:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:190:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:425:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:459:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:489:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:525:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:198:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:600:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:632:105: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:661:105: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:691:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:726:105: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:755:105: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:257:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:641:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:676:105: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:705:105: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:735:103: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:770:105: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:799:105: style: Condition 'magFieldTesla1!=magFieldTesla3' is always false [knownConditionTrueFalse]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:273:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h`

```text
PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h:266:24: style: Unused variable: out [unusedVariable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:146:36: style: Variable 'pidValues' can be declared as reference to const [constVariableReference]
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:152:36: style: Variable 'pidNsigmaValues' can be declared as reference to const [constVariableReference]
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:223:24: style: Unused variable: out [unusedVariable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseMath.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseMath.h:59:29: style: Local variable 'boostPRF' shadows outer function [shadowFunction]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h:106:16: style: Variable 'sel' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:187:10: warning: Member variable 'FemtoUniversePairAngularWithCentMultKt::kPhiLow' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:188:10: warning: Member variable 'FemtoUniversePairAngularWithCentMultKt::kPhiHigh' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:189:10: warning: Member variable 'FemtoUniversePairAngularWithCentMultKt::deltaEta' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:190:10: warning: Member variable 'FemtoUniversePairAngularWithCentMultKt::deltaPhi' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:67:18: style: Local variable 'i' shadows outer variable [shadowVariable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:113:32: style: Condition 'cent_mult_value>=centMultBins[0]' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:212:32: style: Condition 'cent_mult_value>=centMultBins[0]' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:65:18: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:83:18: style: Local variable 'i' shadows outer variable [shadowVariable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:60:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:77:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:152:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:512:17: style: Unused variable: tempFitVarName [unusedVariable]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:566:17: style: Unused variable: tempFitVarName [unusedVariable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:90:12: style: Local variable 'isSoftPion' shadows outer function [shadowFunction]
```

#### `PWGCF/FemtoUniverse/Core/femtoUtils.h`

```text
PWGCF/FemtoUniverse/Core/femtoUtils.h:46:108: warning: Either the condition 'it==vNsigma.end()' is redundant or there is possible dereference of an invalid iterator: it. [derefInvalidIteratorRedundantCheck]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:344:21: style: Redundant condition: ConfIsRun3. '!ConfIsRun3 || (ConfIsRun3 && ConfIsMC)' is equivalent to '!ConfIsRun3 || ConfIsMC' [redundantCondition]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:408:40: style: Condition 'cfgProcessKtMt3DCF' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:420:40: style: Condition 'cfgProcessKtMt3DCF' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:436:40: style: Condition 'cfgProcessKtMt3DCF' is always true [knownConditionTrueFalse]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:1405:27: style: Unused variable: f3d [unusedVariable]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h:538:41: style: Expression is always false because 'else if' condition matches previous condition at line 533. [multiCondition]
PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h:540:48: style: Expression is always false because 'else if' condition matches previous condition at line 535. [multiCondition]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:317:61: style: Parameter 'parts' can be declared as reference to const. However it seems that 'processSameEvent' is a callback function, if 'parts' is declared with const you might also need to cast function pointer(s). [constParameterCallback]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:364:62: style: Parameter 'parts' can be declared as reference to const. However it seems that 'processMixedEvent' is a callback function, if 'parts' is declared with const you might also need to cast function pointer(s). [constParameterCallback]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:213:9: style: Condition 'fNsigmaTPCTOF' is always true [knownConditionTrueFalse]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:237:22: style: Condition 'mom>=0.4' is always true [knownConditionTrueFalse]
```

#### `PWGCF/Flow/Tasks/flowAnalysisGF.cxx`

```text
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:386:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:388:102: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:395:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:563:16: style: Variable 'track' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/Flow/Tasks/flowEsePHe3.cxx`

```text
PWGCF/Flow/Tasks/flowEsePHe3.cxx:1099:51: style: Same expression on both sides of '-'. [duplicateExpression]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:1100:53: style: Same expression on both sides of '-'. [duplicateExpression]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:1101:53: style: Same expression on both sides of '-'. [duplicateExpression]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:118:9: style: struct member 'ESECandidate::q2Tar' is never used. [unusedStructMember]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:119:9: style: struct member 'ESECandidate::q2Ref' is never used. [unusedStructMember]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:120:9: style: struct member 'ESECandidate::q2FT0C' is never used. [unusedStructMember]
```

#### `PWGCF/Flow/Tasks/flowFlucGfwPp.cxx`

```text
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:308:30: warning: Member variable 'FlowFlucGfwPp::firstRunOfCurrentFill' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:692:128: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:1074:74: performance: Function parameter 'flat' should be passed by const reference. [passedByValue]
```

#### `PWGCF/Flow/Tasks/flowGfwEse.cxx`

```text
PWGCF/Flow/Tasks/flowGfwEse.cxx:243:30: warning: Member variable 'FlowGfwEse::firstRunOfCurrentFill' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwEse.cxx:614:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowGfwEse.cxx:1040:76: performance: Function parameter 'densitycorrections' should be passed by const reference. [passedByValue]
```

#### `PWGCF/Flow/Tasks/flowGfwTask.cxx`

```text
PWGCF/Flow/Tasks/flowGfwTask.cxx:816:11: style: Condition 'cfgEvSelkIsGoodITSLayersAll' is always true [knownConditionTrueFalse]
PWGCF/Flow/Tasks/flowGfwTask.cxx:713:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowGfwTask.cxx:722:93: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowGfwTask.cxx:730:98: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowGfwTask.cxx:1353:24: style: Local variable 'collision' shadows outer variable [shadowVariable]
```

#### `PWGCF/Flow/Tasks/flowPtEfficiency.cxx`

```text
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:464:17: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:535:17: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:329:97: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:346:95: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:363:95: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:372:95: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/Flow/Tasks/flowQa.cxx`

```text
PWGCF/Flow/Tasks/flowQa.cxx:788:11: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowQa.cxx:452:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowQa.cxx:461:98: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowQa.cxx:467:78: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowQa.cxx:467:109: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowQa.cxx:474:91: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/Flow/Tasks/flowRunbyRun.cxx`

```text
PWGCF/Flow/Tasks/flowRunbyRun.cxx:601:11: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:333:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:342:98: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:348:78: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:348:109: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:355:91: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/Flow/Tasks/pidFlowPtCorr.cxx`

```text
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:384:70: warning: inconclusive: Either the condition 'matching>=static_cast<int>(modes.size())' is redundant or 'matching' can have the value greater or equal to 5. Expression 'modes[matching]' causes access out of bounds. [containerOutOfBounds]
```

#### `PWGCF/Flow/Tasks/resonancesGfwFlow.cxx`

```text
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:766:94: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:768:103: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:772:98: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:774:107: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:778:95: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:780:104: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:784:100: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:786:109: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:790:95: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:792:104: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/GenericFramework/Core/BootstrapProfile.cxx`

```text
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:144:58: style: Either there is a missing override/final keyword, or the parameter 'binedges' can be declared as pointer to const [constParameterPointer]
```

#### `PWGCF/GenericFramework/Core/FlowContainer.cxx`

```text
PWGCF/GenericFramework/Core/FlowContainer.cxx:1218:54: style: Either there is a missing override/final keyword, or the parameter 'binedges' can be declared as pointer to const [constParameterPointer]
```

#### `PWGCF/GenericFramework/Core/GFWWeights.cxx`

```text
PWGCF/GenericFramework/Core/GFWWeights.cxx:145:47: style: Either there is a missing override/final keyword, or the parameter 'bins' can be declared as pointer to const [constParameterPointer]
```

#### `PWGCF/GenericFramework/Core/GFWWeightsList.cxx`

```text
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:159:14: style: Variable 'type' can be declared as reference to const [constVariableReference]
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:195:19: style: Variable 'lWeight' can be declared as pointer to const [constVariablePointer]
```

#### `PWGCF/GenericFramework/Core/GFWWeightsList.h`

```text
PWGCF/GenericFramework/Core/GFWWeightsList.h:51:16: style: Variable 'el' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:265:30: warning: Member variable 'FlowGfwLightIons::firstRunOfCurrentFill' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:397:58: style: Condition 'cfgUseNch' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:664:91: style: C-style pointer casting [cstyleCast]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:1162:76: performance: Function parameter 'densitycorrections' should be passed by const reference. [passedByValue]
```

#### `PWGCF/JCorran/Core/JEPFlowAnalysis.h`

```text
PWGCF/JCorran/Core/JEPFlowAnalysis.h:30:3: warning: Member variable 'JEPFlowAnalysis::mHistRegistry' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx`

```text
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:54:14: warning: Struct 'jflucAnalysisTask' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:54:14: warning: Struct 'jflucAnalysisTask' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx`

```text
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:89:14: warning: Struct 'JflucWeightsLoader' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:89:14: warning: Struct 'JflucWeightsLoader' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:827:46: performance: Function parameter 'AzimuthalAngles' should be passed by const reference. [passedByValue]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:827:83: performance: Function parameter 'Weights' should be passed by const reference. [passedByValue]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:770:16: style: Variable 'track' can be declared as reference to const [constVariableReference]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:641:17: style: Unused variable: corName [unusedVariable]
```

#### `PWGCF/TableProducer/dptDptFilter.h`

```text
PWGCF/TableProducer/dptDptFilter.h:1507:19: style: Condition 'trigsel' is always true [knownConditionTrueFalse]
PWGCF/TableProducer/dptDptFilter.h:1507:40: style: Condition 'occupancysel' is always true [knownConditionTrueFalse]
PWGCF/TableProducer/dptDptFilter.h:1507:67: style: Condition 'centmultsel' is always true [knownConditionTrueFalse]
PWGCF/TableProducer/dptDptFilter.h:1509:7: style: Condition 'accepted' is always false [knownConditionTrueFalse]
PWGCF/TableProducer/dptDptFilter.h:1335:83: style: Parameter 'centmult' can be declared as reference to const [constParameterReference]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:186:29: style: Condition 'atleastonealternative' is always false [knownConditionTrueFalse]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:193:23: style: Condition 'acceptcollision' is always true [knownConditionTrueFalse]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:197:23: style: Condition 'acceptcollision' is always true [knownConditionTrueFalse]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:230:23: style: Condition 'acceptcollision' is always true [knownConditionTrueFalse]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunExtraQc.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunExtraQc.cxx:60:237: performance: Searching before insertion is not necessary. Instead of 'gRunMapPvsTpcIwP[mRunNumber]=mHistos.add<TProfile3D>(TString::Format("Reco/%d_pVsTpcIwP",mRunNumber).Data(),";species;p (GeV/#it{c}); p_{tpciw} (GeV/#it{c})",{HistType::kTProfile3D,{{10,-0.5,9.5},qaPAxis,qaPAxis}}).get()' consider using 'gRunMapPvsTpcIwP.try_emplace(mRunNumber, mHistos.add<TProfile3D>(TString::Format("Reco/%d_pVsTpcIwP",mRunNumber).Data(),";species;p (GeV/#it{c}); p_{tpciw} (GeV/#it{c})",{HistType::kTProfile3D,{{10,-0.5,9.5},qaPAxis,qaPAxis}}).get());'. [stlFindInsert]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:427:91: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:434:97: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:1451:62: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:1462:63: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:1474:64: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:1486:64: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:780:102: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:787:108: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:792:109: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:613:22: style: Local variable 'axisFit' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:614:22: style: Local variable 'axisChID' shadows outer member [shadowMember]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:420:92: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:435:93: style: C-style pointer casting [cstyleCast]
```

### PWGDQ

#### `PWGDQ/Core/CutsLibrary.cxx`

```text
PWGDQ/Core/CutsLibrary.cxx:3885:15: style: Condition 'nameStr=="muonHighPtMatchingOnly2"' is always false [knownConditionTrueFalse]
PWGDQ/Core/CutsLibrary.cxx:3891:15: style: Condition 'nameStr=="muonHighPtMatchingOnly3"' is always false [knownConditionTrueFalse]
```

#### `PWGDQ/Core/DQMlResponse.h`

```text
PWGDQ/Core/DQMlResponse.h:109:33: style: Parameter 'type' can be declared as reference to const [constParameterReference]
```

#### `PWGDQ/Core/MCSignal.h`

```text
PWGDQ/Core/MCSignal.h:70:3: style: Class 'MCSignal' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGDQ/Core/MixingHandler.cxx`

```text
PWGDQ/Core/MixingHandler.cxx:45:14: style: Variable 'var' can be declared as reference to const [constVariableReference]
```

#### `PWGDQ/Core/MixingHandler.h`

```text
PWGDQ/Core/MixingHandler.h:160:18: style: Local variable 'event' shadows outer argument [shadowArgument]
```

#### `PWGDQ/TableProducer/globalTrackEstimator.cxx`

```text
PWGDQ/TableProducer/globalTrackEstimator.cxx:101:50: style: Condition '!isDummyEnabled' is always true [knownConditionTrueFalse]
```

#### `PWGDQ/TableProducer/tableMaker.cxx`

```text
PWGDQ/TableProducer/tableMaker.cxx:1315:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
```

#### `PWGDQ/TableProducer/tableMakerMC.cxx`

```text
PWGDQ/TableProducer/tableMakerMC.cxx:940:16: style: Local variable 'mcflags' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC.cxx:1479:16: style: Local variable 'mcflags' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC.cxx:1587:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC.cxx:1600:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC.cxx:1315:28: style: Unused variable: newMFTMatchIndex [unusedVariable]
```

#### `PWGDQ/TableProducer/tableMakerMuonMchTrkEfficiency.cxx`

```text
PWGDQ/TableProducer/tableMakerMuonMchTrkEfficiency.cxx:293:26: style: Variable 'isNChamberHit[i]' is reassigned a value before the old one has been used. [redundantAssignment]
PWGDQ/TableProducer/tableMakerMuonMchTrkEfficiency.cxx:251:12: style: Variable 'zposCh' can be declared as const array [constVariable]
```

#### `PWGDQ/Tasks/DalitzSelection.cxx`

```text
PWGDQ/Tasks/DalitzSelection.cxx:766:17: style: Condition 'fIsTagAndProbe' is always true [knownConditionTrueFalse]
```

#### `PWGDQ/Tasks/dqEfficiency.cxx`

```text
PWGDQ/Tasks/dqEfficiency.cxx:1214:44: warning: Out of bounds access in expression 'trackGlobalIndexes.at(0)' because 'trackGlobalIndexes' is empty. [containerOutOfBounds]
```

#### `PWGDQ/Tasks/dqEfficiency_withAssoc.cxx`

```text
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4800:31: warning: Possible null pointer dereference: cfgDileptonTrack_objArrayTrackCuts [nullPointer]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1371:10: style: Local variable 'runPrefilter' shadows outer function [shadowFunction]
```

#### `PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx`

```text
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2627:31: warning: Possible null pointer dereference: cfgDileptonTrack_objArrayTrackCuts [nullPointer]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1006:10: style: Local variable 'runPrefilter' shadows outer function [shadowFunction]
```

#### `PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx`

```text
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:618:21: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:769:27: style: Local variable 'isig' shadows outer variable [shadowVariable]
```

#### `PWGDQ/Tasks/dqFlow.cxx`

```text
PWGDQ/Tasks/dqFlow.cxx:280:95: style: C-style pointer casting [cstyleCast]
PWGDQ/Tasks/dqFlow.cxx:282:106: style: C-style pointer casting [cstyleCast]
PWGDQ/Tasks/dqFlow.cxx:290:95: style: C-style pointer casting [cstyleCast]
```

#### `PWGDQ/Tasks/quarkoniaToHyperons.cxx`

```text
PWGDQ/Tasks/quarkoniaToHyperons.cxx:470:49: style: Operator '|' with one operand equal to zero is redundant. [badBitmaskCheck]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:472:49: style: Operator '|' with one operand equal to zero is redundant. [badBitmaskCheck]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:1761:87: style: Argument 'selK0ShortIndices' shadows outer member [shadowMember]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:1761:124: style: Argument 'selLambdaIndices' shadows outer member [shadowMember]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:1761:160: style: Argument 'selAntiLambdaIndices' shadows outer member [shadowMember]
```

#### `PWGDQ/Tasks/tableReader.cxx`

```text
PWGDQ/Tasks/tableReader.cxx:1537:64: style: Condition 'fOutputMlPsi2ee.size()>0' is always false [knownConditionTrueFalse]
PWGDQ/Tasks/tableReader.cxx:1538:64: style: Condition 'fOutputMlPsi2ee.size()>1' is always false [knownConditionTrueFalse]
PWGDQ/Tasks/tableReader.cxx:1539:64: style: Condition 'fOutputMlPsi2ee.size()>2' is always false [knownConditionTrueFalse]
PWGDQ/Tasks/tableReader.cxx:2008:44: warning: Out of bounds access in expression 'trackGlobalIndexes.at(0)' because 'trackGlobalIndexes' is empty. [containerOutOfBounds]
```

#### `PWGDQ/Tasks/tableReader_withAssoc.h`

```text
PWGDQ/Tasks/tableReader_withAssoc.h:2382:55: style: Condition '!fOutputMlPsi2ee.empty()' is always false [knownConditionTrueFalse]
PWGDQ/Tasks/tableReader_withAssoc.h:2383:78: style: Condition 'fOutputMlPsi2ee.size()>1' is always false [knownConditionTrueFalse]
PWGDQ/Tasks/tableReader_withAssoc.h:2384:78: style: Condition 'fOutputMlPsi2ee.size()>2' is always false [knownConditionTrueFalse]
PWGDQ/Tasks/tableReader_withAssoc.h:4529:33: warning: Possible null pointer dereference: cfgDileptonTrack_objArrayTrackCuts [nullPointer]
PWGDQ/Tasks/tableReader_withAssoc.h:3183:61: style: Redundant assignment of 'VarManager::fgValues[VarManager::kNSelTracksForPairing]' to itself. [selfAssignment]
PWGDQ/Tasks/tableReader_withAssoc.h:1329:10: style: Local variable 'runPrefilter' shadows outer function [shadowFunction]
PWGDQ/Tasks/tableReader_withAssoc.h:5225:10: style: Local variable 'processKKPiPi' shadows outer function [shadowFunction]
PWGDQ/Tasks/tableReader_withAssoc.h:5228:10: style: Local variable 'processDummy' shadows outer function [shadowFunction]
PWGDQ/Tasks/tableReader_withAssoc.h:3118:15: style: Variable 'poolMasks' can be declared as reference to const [constVariableReference]
```

#### `PWGDQ/Tasks/tableReader_withAssoc_direct.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:946:10: style: Local variable 'runPrefilter' shadows outer function [shadowFunction]
```

#### `PWGDQ/Tasks/v0selector.cxx`

```text
PWGDQ/Tasks/v0selector.cxx:413:18: style: Condition 'v0id==kLambda' is always true [knownConditionTrueFalse]
```

### PWGEM

#### `PWGEM/Dilepton/Core/Dilepton.h`

```text
PWGEM/Dilepton/Core/Dilepton.h:597:12: warning: Struct 'Dilepton' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGEM/Dilepton/Core/Dilepton.h:597:12: warning: Struct 'Dilepton' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
PWGEM/Dilepton/Core/Dilepton.h:1649:33: style: Condition 'nuls>0||nlspp>0||nlsmm>0' is always true [knownConditionTrueFalse]
```

#### `PWGEM/Dilepton/Core/DileptonHadronMPC.h`

```text
PWGEM/Dilepton/Core/DileptonHadronMPC.h:496:12: warning: Struct 'DileptonHadronMPC' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGEM/Dilepton/Core/DileptonHadronMPC.h:496:12: warning: Struct 'DileptonHadronMPC' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGEM/Dilepton/Core/DileptonMC.h`

```text
PWGEM/Dilepton/Core/DileptonMC.h:2720:13: style: Variable 'centralities' can be declared as const array [constVariable]
```

#### `PWGEM/Dilepton/Core/DileptonMixingTest.h`

```text
PWGEM/Dilepton/Core/DileptonMixingTest.h:601:12: warning: Struct 'Dilepton' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGEM/Dilepton/Core/DileptonMixingTest.h:601:12: warning: Struct 'Dilepton' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
PWGEM/Dilepton/Core/DileptonMixingTest.h:1610:33: style: Condition 'nuls>0||nlspp>0||nlsmm>0' is always true [knownConditionTrueFalse]
```

#### `PWGEM/Dilepton/TableProducer/prefilterDielectron.cxx`

```text
PWGEM/Dilepton/TableProducer/prefilterDielectron.cxx:211:9: style: Condition 'grpo' is always false [knownConditionTrueFalse]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:371:43: style: Local variable 'cutsMl' shadows outer member [shadowMember]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:1463:43: style: Local variable 'cutsMl' shadows outer member [shadowMember]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:1040:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:1167:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:1300:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx:340:36: warning: Identical condition '!track.hasITS()', second condition is always false [identicalConditionAfterEarlyExit]
```

#### `PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx`

```text
PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx:971:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
```

#### `PWGEM/Dilepton/Tasks/MCtemplates.cxx`

```text
PWGEM/Dilepton/Tasks/MCtemplates.cxx:337:25: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:483:36: style: Local variable 'names' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:565:31: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:573:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:580:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
```

#### `PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx`

```text
PWGEM/Dilepton/Tasks/checkMCPairTemplate.cxx:3234:13: style: Variable 'centralities' can be declared as const array [constVariable]
```

#### `PWGEM/Dilepton/Tasks/checkMCTemplate.cxx`

```text
PWGEM/Dilepton/Tasks/checkMCTemplate.cxx:529:21: style: Redundant initialization for 'ptMatchedMCHMID'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGEM/Dilepton/Tasks/checkMCTemplate.cxx:530:22: style: Redundant initialization for 'etaMatchedMCHMID'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGEM/Dilepton/Tasks/createTTP.cxx`

```text
PWGEM/Dilepton/Tasks/createTTP.cxx:229:9: style: Condition 'grpo' is always false [knownConditionTrueFalse]
PWGEM/Dilepton/Tasks/createTTP.cxx:602:68: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:603:68: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:604:70: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:605:70: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:639:72: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:640:72: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:742:13: style: Variable 'centralities' can be declared as const array [constVariable]
```

#### `PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx`

```text
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:959:25: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1201:25: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1523:30: style: Unused variable: mcnamesreco [unusedVariable]
```

#### `PWGEM/Dilepton/Tasks/eventQC.cxx`

```text
PWGEM/Dilepton/Tasks/eventQC.cxx:701:16: style: Variable 'qvec' can be declared as reference to const [constVariableReference]
```

#### `PWGEM/Dilepton/Tasks/lmeeLFCocktail.cxx`

```text
PWGEM/Dilepton/Tasks/lmeeLFCocktail.cxx:433:22: style: Condition 's==kRec' is always true [knownConditionTrueFalse]
```

#### `PWGEM/Dilepton/Tasks/studyDCAFitter.cxx`

```text
PWGEM/Dilepton/Tasks/studyDCAFitter.cxx:200:9: style: Condition 'grpo' is always false [knownConditionTrueFalse]
```

#### `PWGEM/Dilepton/Tasks/taggingHFE.cxx`

```text
PWGEM/Dilepton/Tasks/taggingHFE.cxx:1215:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:2721:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
```

#### `PWGEM/Dilepton/Utils/EMTrack.h`

```text
PWGEM/Dilepton/Utils/EMTrack.h:131:5: performance: Variable 'fVPos' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
```

#### `PWGEM/Dilepton/Utils/EMTrackUtilities.h`

```text
PWGEM/Dilepton/Utils/EMTrackUtilities.h:171:120: style: Parameter 'l' can be declared as reference to const [constParameterReference]
PWGEM/Dilepton/Utils/EMTrackUtilities.h:171:161: style: Parameter 'r' can be declared as reference to const [constParameterReference]
PWGEM/Dilepton/Utils/EMTrackUtilities.h:190:120: style: Parameter 'l' can be declared as reference to const [constParameterReference]
PWGEM/Dilepton/Utils/EMTrackUtilities.h:190:161: style: Parameter 'r' can be declared as reference to const [constParameterReference]
```

#### `PWGEM/Dilepton/Utils/ElectronModule.h`

```text
PWGEM/Dilepton/Utils/ElectronModule.h:756:40: warning: Identical condition '!track.hasITS()', second condition is always false [identicalConditionAfterEarlyExit]
PWGEM/Dilepton/Utils/ElectronModule.h:1586:16: style: Local variable 'isPropOK' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Utils/ElectronModule.h:1639:32: style: Local variable 'mDcaInfoCov' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Utils/ElectronModule.h:588:68: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
```

#### `PWGEM/Dilepton/Utils/MCUtilities.h`

```text
PWGEM/Dilepton/Utils/MCUtilities.h:381:17: style: Condition 'motherid3!=motherid1' is always false [knownConditionTrueFalse]
PWGEM/Dilepton/Utils/MCUtilities.h:467:17: style: Condition 'motherid3!=motherid1' is always false [knownConditionTrueFalse]
PWGEM/Dilepton/Utils/MCUtilities.h:474:19: style: Condition 'mother3_pdg!=mother1_pdg' is always false [knownConditionTrueFalse]
PWGEM/Dilepton/Utils/MCUtilities.h:974:40: style: Condition 'id2>-1' is always true [knownConditionTrueFalse]
```

#### `PWGEM/Dilepton/Utils/MomentumSmearer.h`

```text
PWGEM/Dilepton/Utils/MomentumSmearer.h:136:21: warning: Either the condition '!fDCA' is redundant or there is possible null pointer dereference: fReso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:149:17: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:150:16: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:151:17: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:152:17: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:153:16: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:136:21: warning: Null pointer dereference: fReso [ctunullpointer]
PWGEM/Dilepton/Utils/MomentumSmearer.h:149:17: warning: Null pointer dereference: hs_reso [ctunullpointer]
```

#### `PWGEM/Dilepton/Utils/PairUtilities.h`

```text
PWGEM/Dilepton/Utils/PairUtilities.h:288:19: style: Redundant initialization for 'pos_x_ele'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx`

```text
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:615:15: style: Local variable 'hMvsPt' shadows outer variable [shadowVariable]
```

#### `PWGEM/PhotonMeson/TableProducer/skimmerPHOS.cxx`

```text
PWGEM/PhotonMeson/TableProducer/skimmerPHOS.cxx:62:9: style: Statements following 'continue' will never be executed. [unreachableCode]
PWGEM/PhotonMeson/TableProducer/skimmerPHOS.cxx:66:9: style: Statements following 'continue' will never be executed. [unreachableCode]
PWGEM/PhotonMeson/TableProducer/skimmerPHOS.cxx:70:9: style: Statements following 'continue' will never be executed. [unreachableCode]
```

#### `PWGEM/PhotonMeson/Tasks/emcalMcTask.cxx`

```text
PWGEM/PhotonMeson/Tasks/emcalMcTask.cxx:213:25: style: Redundant initialization for 'thnAxisCentOrMult'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGEM/PhotonMeson/Tasks/emcalPhotonMcTask.cxx`

```text
PWGEM/PhotonMeson/Tasks/emcalPhotonMcTask.cxx:416:25: style: Redundant initialization for 'thnAxisCentOrMult'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGEM/PhotonMeson/Tasks/photonResoTask.cxx`

```text
PWGEM/PhotonMeson/Tasks/photonResoTask.cxx:307:25: style: Redundant initialization for 'thnAxisCentOrMult'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGEM/PhotonMeson/Tasks/twoPhotonMcTask.cxx`

```text
PWGEM/PhotonMeson/Tasks/twoPhotonMcTask.cxx:452:25: style: Redundant initialization for 'thnAxisCentOrMult'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGEM/Tasks/phosAlign.cxx`

```text
PWGEM/Tasks/phosAlign.cxx:222:47: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGEM/Tasks/phosAlign.cxx:301:19: performance: Range variable 'pp' should be declared as const reference. [iterateByValue]
```

#### `PWGEM/Tasks/phosCalibration.cxx`

```text
PWGEM/Tasks/phosCalibration.cxx:381:15: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGEM/Tasks/phosCalibration.cxx:364:17: style: Variable 'el' can be declared as reference to const [constVariableReference]
```

#### `PWGEM/Tasks/phosElId.cxx`

```text
PWGEM/Tasks/phosElId.cxx:1171:32: style: Parameter 'mod' can be declared as reference to const [constParameterReference]
```

#### `PWGEM/Tasks/phosNbar.cxx`

```text
PWGEM/Tasks/phosNbar.cxx:495:21: style: Variable 'isColSelected' is reassigned a value before the old one has been used. [redundantAssignment]
PWGEM/Tasks/phosNbar.cxx:271:13: style: Statements following 'continue' will never be executed. [unreachableCode]
PWGEM/Tasks/phosNbar.cxx:741:26: style: Parameter 'n' can be declared as reference to const [constParameterReference]
PWGEM/Tasks/phosNbar.cxx:839:29: style: Parameter 'n' can be declared as reference to const [constParameterReference]
```

#### `PWGEM/Tasks/phosPi0.cxx`

```text
PWGEM/Tasks/phosPi0.cxx:694:9: style: Condition '!isSelected' is always false [knownConditionTrueFalse]
PWGEM/Tasks/phosPi0.cxx:449:24: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:522:16: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:631:18: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:747:16: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:777:18: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:824:25: style: Argument 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:840:82: style: Parameter 'q' can be declared as reference to const [constParameterReference]
```

### PWGHF

#### `PWGHF/D2H/TableProducer/candidateCreatorLbReduced.cxx`

```text
PWGHF/D2H/TableProducer/candidateCreatorLbReduced.cxx:115:59: style: Argument 'invMassWindowLcPiTolerance' shadows outer member [shadowMember]
```

#### `PWGHF/D2H/TableProducer/treeCreatorDstarSpinAlignMixing.cxx`

```text
PWGHF/D2H/TableProducer/treeCreatorDstarSpinAlignMixing.cxx:335:12: style: Redundant initialization for 'origin'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGHF/D2H/Tasks/taskBsReduced.cxx`

```text
PWGHF/D2H/Tasks/taskBsReduced.cxx:643:17: style: Local variable 'candidateMlScoreSig' shadows outer variable [shadowVariable]
```

#### `PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx`

```text
PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx:460:19: style: Condition 'DecayChannel::DstarK0s==DecayChannel::DstarK0s' is always true [knownConditionTrueFalse]
PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx:464:19: style: Condition 'DecayChannel::DplusK0s==DecayChannel::DplusK0s' is always true [knownConditionTrueFalse]
PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx:468:19: style: Condition 'DecayChannel::DplusLambda==DecayChannel::DplusLambda' is always true [knownConditionTrueFalse]
PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx:472:19: style: Condition 'DecayChannel::D0Lambda==DecayChannel::D0Lambda' is always true [knownConditionTrueFalse]
```

#### `PWGHF/D2H/Tasks/taskLbReduced.cxx`

```text
PWGHF/D2H/Tasks/taskLbReduced.cxx:531:25: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
```

#### `PWGHF/D2H/Tasks/taskNetCharmFluctuations.cxx`

```text
PWGHF/D2H/Tasks/taskNetCharmFluctuations.cxx:253:89: style: Parameter 'acceptedCands' can be declared as reference to const [constParameterReference]
PWGHF/D2H/Tasks/taskNetCharmFluctuations.cxx:295:92: style: Parameter 'acceptedCands' can be declared as reference to const [constParameterReference]
```

#### `PWGHF/HFC/Macros/DhCorrelationExtraction.cxx`

```text
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1085:33: warning: Possible null pointer dereference: hSparse [nullPointer]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1086:33: warning: Possible null pointer dereference: hSparse [nullPointer]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1087:32: warning: Possible null pointer dereference: hSparse [nullPointer]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:1088:32: warning: Possible null pointer dereference: hSparse [nullPointer]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:546:11: style: Local variable 'c1D' shadows outer variable [shadowVariable]
```

#### `PWGHF/HFC/Macros/DhCorrelationFitter.cxx`

```text
PWGHF/HFC/Macros/DhCorrelationFitter.cxx:126:12: warning: Class 'DhCorrelationFitter' has dynamic memory/resource allocation(s). The copy constructor is explicitly defaulted but the default copy constructor does not work well. It is recommended to define or delete the copy constructor. [noCopyConstructor]
```

#### `PWGHF/HFC/TableProducer/correlatorD0Hadrons.cxx`

```text
PWGHF/HFC/TableProducer/correlatorD0Hadrons.cxx:869:67: style: Condition '!isSoftPiD0' is always true [knownConditionTrueFalse]
PWGHF/HFC/TableProducer/correlatorD0Hadrons.cxx:872:70: style: Condition '!isSoftPiD0' is always true [knownConditionTrueFalse]
PWGHF/HFC/TableProducer/correlatorD0Hadrons.cxx:875:82: style: Condition '!isSoftPiD0' is always true [knownConditionTrueFalse]
PWGHF/HFC/TableProducer/correlatorD0Hadrons.cxx:879:76: style: Condition '!isSoftPiD0bar' is always true [knownConditionTrueFalse]
PWGHF/HFC/TableProducer/correlatorD0Hadrons.cxx:882:73: style: Condition '!isSoftPiD0bar' is always true [knownConditionTrueFalse]
PWGHF/HFC/TableProducer/correlatorD0Hadrons.cxx:885:88: style: Condition '!isSoftPiD0bar' is always true [knownConditionTrueFalse]
```

#### `PWGHF/HFL/Tasks/taskSingleMuonMultMc.cxx`

```text
PWGHF/HFL/Tasks/taskSingleMuonMultMc.cxx:470:20: style: Local variable 'pdg' shadows outer member [shadowMember]
PWGHF/HFL/Tasks/taskSingleMuonMultMc.cxx:508:12: style: Local variable 'charge' shadows outer member [shadowMember]
```

#### `PWGHF/TableProducer/candidateCreator3Prong.cxx`

```text
PWGHF/TableProducer/candidateCreator3Prong.cxx:1232:29: style: Condition 'flagChannelMain==0' is always true [knownConditionTrueFalse]
```

#### `PWGHF/TableProducer/candidateSelectorCd.cxx`

```text
PWGHF/TableProducer/candidateSelectorCd.cxx:341:50: style: Condition 'trackQualitySel' is always true [knownConditionTrueFalse]
PWGHF/TableProducer/candidateSelectorCd.cxx:344:50: style: Condition 'trackQualitySel' is always true [knownConditionTrueFalse]
```

#### `PWGHF/TableProducer/candidateSelectorDstarToD0Pi.cxx`

```text
PWGHF/TableProducer/candidateSelectorDstarToD0Pi.cxx:471:48: style: Condition 'topoDstar' is always true [knownConditionTrueFalse]
```

#### `PWGHF/TableProducer/candidateSelectorLcToK0sP.cxx`

```text
PWGHF/TableProducer/candidateSelectorLcToK0sP.cxx:242:79: style: Argument 'outputMl' shadows outer member [shadowMember]
```

#### `PWGHF/TableProducer/treeCreatorOmegacSt.cxx`

```text
PWGHF/TableProducer/treeCreatorOmegacSt.cxx:677:22: style: Local variable 'trackParCovCasc' shadows outer variable [shadowVariable]
PWGHF/TableProducer/treeCreatorOmegacSt.cxx:696:33: style: Local variable 'secondaryVertex' shadows outer variable [shadowVariable]
```

#### `PWGHF/TableProducer/treeCreatorTccToD0D0Pi.cxx`

```text
PWGHF/TableProducer/treeCreatorTccToD0D0Pi.cxx:344:61: style: Argument 'runNumber' shadows outer member [shadowMember]
```

#### `PWGHF/Utils/utilsMcGen.h`

```text
PWGHF/Utils/utilsMcGen.h:233:27: style: Condition 'flagChannelMain==0' is always true [knownConditionTrueFalse]
```

### PWGJE

#### `PWGJE/Core/JetBkgSubUtils.h`

```text
PWGJE/Core/JetBkgSubUtils.h:50:3: style: Class 'JetBkgSubUtils' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGJE/Core/emcalCrossTalkEmulation.cxx`

```text
PWGJE/Core/emcalCrossTalkEmulation.cxx:219:44: style: Array index 'iSM' is used before limits check. [arrayIndexThenCheck]
PWGJE/Core/emcalCrossTalkEmulation.cxx:232:11: style: Local variable 'iSM' shadows outer argument [shadowArgument]
```

#### `PWGJE/Core/emcalCrossTalkEmulation.h`

```text
PWGJE/Core/emcalCrossTalkEmulation.h:182:3: warning: Member variable 'EMCCrossTalk::mTCardCorrClusEnerConserv' is not initialized. [uninitMemberVarPrivate]
PWGJE/Core/emcalCrossTalkEmulation.h:196:3: warning: Member variable 'EMCCrossTalk::mRandomizeTCard' is not initialized. [uninitMemberVarPrivate]
PWGJE/Core/emcalCrossTalkEmulation.h:198:3: warning: Member variable 'EMCCrossTalk::mTCardCorrMinAmp' is not initialized. [uninitMemberVarPrivate]
PWGJE/Core/emcalCrossTalkEmulation.h:199:3: warning: Member variable 'EMCCrossTalk::mTCardCorrMinInduced' is not initialized. [uninitMemberVarPrivate]
PWGJE/Core/emcalCrossTalkEmulation.h:200:3: warning: Member variable 'EMCCrossTalk::mTCardCorrMaxInducedELeak' is not initialized. [uninitMemberVarPrivate]
PWGJE/Core/emcalCrossTalkEmulation.h:201:3: warning: Member variable 'EMCCrossTalk::mTCardCorrMaxInduced' is not initialized. [uninitMemberVarPrivate]
PWGJE/Core/emcalCrossTalkEmulation.h:207:3: warning: Member variable 'EMCCrossTalk::mGeometry' is not initialized. [uninitMemberVarPrivate]
PWGJE/Core/emcalCrossTalkEmulation.h:183:29: warning: Member variable 'EMCCrossTalk::mTCardCorrCellsEner' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Core/emcalCrossTalkEmulation.h:184:28: warning: Member variable 'EMCCrossTalk::mTCardCorrCellsNew' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Core/emcalCrossTalkEmulation.h:190:26: warning: Member variable 'EMCCrossTalk::mTCardCorrInduceEnerFracMax' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Core/emcalCrossTalkEmulation.h:191:26: warning: Member variable 'EMCCrossTalk::mTCardCorrInduceEnerFracMin' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Core/emcalCrossTalkEmulation.h:192:26: warning: Member variable 'EMCCrossTalk::mTCardCorrInduceEnerFracMinCentralEta' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Core/emcalCrossTalkEmulation.h:193:26: warning: Member variable 'EMCCrossTalk::mTCardCorrInduceEnerProb' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/JetFinders/jetFinderHF.h`

```text
PWGJE/JetFinders/jetFinderHF.h:252:131: style: Argument 'jetTypeParticleLevel' shadows outer member [shadowMember]
```

#### `PWGJE/JetFinders/jetFinderHFHFBar.h`

```text
PWGJE/JetFinders/jetFinderHFHFBar.h:255:154: style: Argument 'jetTypeParticleLevel' shadows outer member [shadowMember]
```

#### `PWGJE/JetFinders/jetFinderV0.h`

```text
PWGJE/JetFinders/jetFinderV0.h:218:86: style: Argument 'jetTypeParticleLevel' shadows outer member [shadowMember]
```

#### `PWGJE/TableProducer/emcalClusterHadronicCorrectionTask.cxx`

```text
PWGJE/TableProducer/emcalClusterHadronicCorrectionTask.cxx:251:13: style: Redundant initialization for 'corrE'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGJE/TableProducer/mcOutlierRejector.cxx`

```text
PWGJE/TableProducer/mcOutlierRejector.cxx:86:109: style: Condition 'selectionObjectPt>ptHatMax*ptHard' is always true [knownConditionTrueFalse]
```

#### `PWGJE/Tasks/dijetFinderQA.cxx`

```text
PWGJE/Tasks/dijetFinderQA.cxx:75:52: style: Argument 'registry' shadows outer member [shadowMember]
```

#### `PWGJE/Tasks/emcalGammaGammaBcWise.cxx`

```text
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:121:5: performance: Variable 'pMeson' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:78:38: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:79:23: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:83:7: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:105:14: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:108:49: style: Variable 'e' can be declared as reference to const [constVariableReference]
```

#### `PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx`

```text
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:179:5: performance: Variable 'pMeson' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
```

#### `PWGJE/Tasks/fullJetSpectra.cxx`

```text
PWGJE/Tasks/fullJetSpectra.cxx:172:52: style: Argument 'registry' shadows outer member [shadowMember]
```

#### `PWGJE/Tasks/hadronPhotonCorrelation.cxx`

```text
PWGJE/Tasks/hadronPhotonCorrelation.cxx:783:9: style: Local variable 'nHadrons' shadows outer member [shadowMember]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:822:9: style: Local variable 'nHadrons' shadows outer member [shadowMember]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:866:9: style: Local variable 'nHadrons' shadows outer member [shadowMember]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:341:27: style: struct member 'HasHasMcParticle::Value' is never used. [unusedStructMember]
```

#### `PWGJE/Tasks/jetChCorr.cxx`

```text
PWGJE/Tasks/jetChCorr.cxx:236:19: style: Local variable 'z' shadows outer variable [shadowVariable]
```

#### `PWGJE/Tasks/jetFinderQA.cxx`

```text
PWGJE/Tasks/jetFinderQA.cxx:403:16: style: Local variable 'trackEtaAxis' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetFinderQA.cxx:405:16: style: Local variable 'jetPtAxis' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetFinderQA.cxx:406:16: style: Local variable 'jetPtAxisRhoAreaSub' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetFinderQA.cxx:407:16: style: Local variable 'jetEtaAxis' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetFinderQA.cxx:901:68: style: Argument 'fillHistograms' shadows outer function [shadowFunction]
PWGJE/Tasks/jetFinderQA.cxx:1547:10: style: Local variable 'fillHistograms' shadows outer function [shadowFunction]
```

#### `PWGJE/Tasks/jetHadronRecoil.cxx`

```text
PWGJE/Tasks/jetHadronRecoil.cxx:224:50: style: Same expression on both sides of '||'. [duplicateExpression]
```

#### `PWGJE/Tasks/jetTaggerHFQA.cxx`

```text
PWGJE/Tasks/jetTaggerHFQA.cxx:659:9: style: Same expression used in consecutive assignments of 'varImpXY' and 'varSigmaImpXY'. [duplicateAssignExpression]
```

#### `PWGJE/Tasks/nucleiInJets.cxx`

```text
PWGJE/Tasks/nucleiInJets.cxx:2523:69: style: Condition 'leadingJetWithPtEtaPhi.size()>=3' is always true [knownConditionTrueFalse]
```

#### `PWGJE/Tasks/phiInJets.cxx`

```text
PWGJE/Tasks/phiInJets.cxx:1553:17: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGJE/Tasks/phiInJets.cxx:1083:26: style: Local variable 'lResonance' shadows outer variable [shadowVariable]
```

#### `PWGJE/Tasks/photonIsolationQA.cxx`

```text
PWGJE/Tasks/photonIsolationQA.cxx:265:24: style: Argument 'sum_Pt_tracks_in_cone' shadows outer function [shadowFunction]
```

#### `PWGJE/Tasks/statPromptPhoton.cxx`

```text
PWGJE/Tasks/statPromptPhoton.cxx:1090:36: style: Redundant condition: The condition 'std::fabs(mom1) > 0' is redundant since 'std::fabs(mom1) > 40' is sufficient. [redundantCondition]
PWGJE/Tasks/statPromptPhoton.cxx:954:45: style: Condition 'chargetrigger' is always false [knownConditionTrueFalse]
PWGJE/Tasks/statPromptPhoton.cxx:1460:18: style: Local variable 'pthadsum' shadows outer variable [shadowVariable]
```

#### `PWGJE/Tasks/v0QA.cxx`

```text
PWGJE/Tasks/v0QA.cxx:541:62: style: Argument 'eventSelectionBits' shadows outer member [shadowMember]
```

### PWGLF

#### `PWGLF/TableProducer/Common/kinkBuilder.cxx`

```text
PWGLF/TableProducer/Common/kinkBuilder.cxx:721:11: style: Variable 'kinkPool' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Common/kinkBuilder.cxx:813:11: style: Variable 'kinkPool' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Common/lfTPCPID.cxx`

```text
PWGLF/TableProducer/Common/lfTPCPID.cxx:394:86: warning: Either the condition '!h' is redundant or there is possible null pointer dereference: h. [nullPointerRedundantCheck]
PWGLF/TableProducer/Common/lfTPCPID.cxx:122:37: performance: Function parameter 'v' should be passed by const reference. [passedByValue]
```

#### `PWGLF/TableProducer/Common/spvector.cxx`

```text
PWGLF/TableProducer/Common/spvector.cxx:1167:47: style: Condition 'check==0' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Common/spvector.cxx:1171:57: style: Condition 'check==0' is always false [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Common/zdc2stagecalibration.cxx`

```text
PWGLF/TableProducer/Common/zdc2stagecalibration.cxx:790:9: style: Condition 'validBothCommon' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Common/zdc2stagecalibration.cxx:834:25: style: Condition '!validBothCommon' is always false [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx`

```text
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:561:11: style: Condition '!grpmag' is always false [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Nuspex/doubleOmegaTrackIndexSkimCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/doubleOmegaTrackIndexSkimCreator.cxx:236:14: style: Local variable 'species' shadows outer function [shadowFunction]
```

#### `PWGLF/TableProducer/Nuspex/doubleOmegaTreeCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/doubleOmegaTreeCreator.cxx:436:31: style: Argument 'nBins' shadows outer function [shadowFunction]
PWGLF/TableProducer/Nuspex/doubleOmegaTreeCreator.cxx:2096:15: style: Local variable 'nBins' shadows outer function [shadowFunction]
```

#### `PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx`

```text
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:713:18: style: Redundant initialization for 'parameters'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGLF/TableProducer/Nuspex/hyhe4builder.cxx`

```text
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:181:11: style: struct member 'Anonymous0::decayRadius' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:182:11: style: struct member 'Anonymous0::massHyHe4' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:183:11: style: struct member 'Anonymous0::massAntiHyHe4' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:247:20: performance: Function 'getV0daughters()' should return member 'v0DaughterVec' by const reference. [returnByReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:351:34: performance: Function parameter 'vtx' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:1164:138: performance: Function parameter 'trackIds' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:389:40: style: Parameter 'cand' can be declared as reference to const [constParameterReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:478:63: style: Parameter 'vecs' can be declared as reference to const [constParameterReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:1145:77: style: Parameter 'settings' can be declared as reference to const [constParameterReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:315:22: style: Variable 'daughter' can be declared as pointer to const [constVariableReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:826:23: style: Variable 'hyperNuc' can be declared as pointer to const [constVariablePointer]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:886:23: style: Variable 'hyperNuc' can be declared as pointer to const [constVariablePointer]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:467:8: style: struct member 'McCollInfo::hasRecoColl' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:469:8: style: struct member 'McCollInfo::hasRecoParticle' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:256:21: style: Condition 'isMC' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:280:21: style: Condition 'isMC' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:448:54: style: Parameter 'posVec' can be declared as reference to const [constParameterReference]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:62:90: style: struct member 'HyperNucleus::cpaSv' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:67:19: style: struct member 'HyperNucleus::mcTrueVtx' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:413:31: style: Unused variable: hypNucDaughter [unusedVariable]
```

#### `PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:826:32: style: Iterating over container 'hyperCandidates' that is always empty. [knownEmptyContainer]
```

#### `PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:587:13: style: Variable 'h3Rigidity' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:588:13: style: Variable 'piRigidity' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx`

```text
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:405:11: style: Variable 'mothVtx' can be declared as const array [constVariable]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:315:17: style: struct member 'Anonymous1::prefix' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx`

```text
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:695:11: style: Variable 'triplets' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:113:17: style: struct member 'Anonymous0::prefix' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:123:17: style: struct member 'Anonymous1::prefix' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:129:17: style: struct member 'Anonymous2::prefix' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:138:17: style: struct member 'Anonymous3::prefix' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:146:17: style: struct member 'Anonymous4::prefix' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:153:17: style: struct member 'Anonymous5::prefix' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:158:17: style: struct member 'Anonymous6::prefix' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:171:17: style: struct member 'Anonymous7::prefix' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:177:17: style: struct member 'Anonymous8::prefix' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/nucleiThreeBodyBuilder.cxx:184:17: style: struct member 'Anonymous9::prefix' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:368:18: style: Expression is always true because 'else if' condition is opposite to previous condition at line 365. [multiCondition]
```

#### `PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx`

```text
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:423:22: style: Local variable 'collision' shadows outer argument [shadowArgument]
```

#### `PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx`

```text
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:377:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:409:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:438:9: style: Condition 'keepEventDoubleHQ' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:438:40: style: Condition 'numberPhi>1' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:438:60: style: Condition 'numberLambda>0' is always true [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx`

```text
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:498:23: style: Condition 'i<360/0.1' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:213:16: style: Local variable 'pT' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:391:17: style: Local variable 'pT' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:447:54: style: Argument 'ccdbApi' shadows outer member [shadowMember]
```

#### `PWGLF/TableProducer/Resonances/filterf1proton.cxx`

```text
PWGLF/TableProducer/Resonances/filterf1proton.cxx:179:16: style: Local variable 'pT' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:322:17: style: Local variable 'pT' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:378:54: style: Argument 'ccdbApi' shadows outer member [shadowMember]
```

#### `PWGLF/TableProducer/Resonances/resonanceInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:651:23: style: Condition 'i<360/0.1' is always false [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:177:19: style: Local variable 'innerVector' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:183:24: style: Local variable 'tuple' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:332:19: style: Local variable 'innerVector' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:333:19: style: Local variable 'innerVectorCasc' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:339:24: style: Local variable 'tuple' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:359:24: style: Local variable 'tuple' shadows outer variable [shadowVariable]
```

#### `PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx`

```text
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:240:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:262:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:276:9: style: Condition 'keepEventLL' is always true [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:360:17: style: Local variable 'thisInfo' shadows outer member [shadowMember]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:410:24: style: Variable 'lPosMother' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:415:30: style: Variable 'lBachMother' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:453:24: style: Variable 'lPosMother' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:458:30: style: Variable 'lBachMother' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Strangeness/cascademcfinder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:151:30: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx`

```text
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:1287:28: style: Condition 'compatibleXiPlus>0' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:1290:32: style: Condition 'compatibleOmegaMinus>0' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:1293:31: style: Condition 'compatibleOmegaPlus>0' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:1299:57: style: Condition 'compatibleXiPlus>0' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:1300:36: style: Condition 'compatibleOmegaMinus>0' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:1300:63: style: Condition 'compatibleOmegaPlus>0' is always false [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:602:12: warning: Member variable 'CutLabel::enabled' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:283:16: style: Variable 'cand' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:291:16: style: Variable 'cand' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:197:70: style: Argument 'Feature_SelMask' shadows outer member [shadowMember]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:233:16: style: Variable 'v0' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:244:16: style: Variable 'v0' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:512:85: performance: Function parameter 'v0cand' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:773:85: performance: Function parameter 'v0' should be passed by const reference. [passedByValue]
```

#### `PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:688:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1317:16: style: Local variable 'successPropag' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1435:16: style: Local variable 'successPropag' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1553:16: style: Local variable 'successPropag' shadows outer variable [shadowVariable]
```

#### `PWGLF/TableProducer/Strangeness/v0selector.cxx`

```text
PWGLF/TableProducer/Strangeness/v0selector.cxx:103:45: performance: Function parameter 'ptBins' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Strangeness/v0selector.cxx:117:32: performance: Function parameter 'values' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Strangeness/v0selector.cxx:117:59: performance: Function parameter 'mincuts' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Strangeness/v0selector.cxx:117:87: performance: Function parameter 'maxcuts' should be passed by const reference. [passedByValue]
```

#### `PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:965:13: style: Condition 'isBestCollision' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:343:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:344:13: style: Local variable 'x' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:397:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:398:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:251:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:252:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:364:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx`

```text
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:430:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:436:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:452:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:458:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:476:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:482:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:498:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:504:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:522:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:528:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:544:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:550:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:567:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:573:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:589:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:595:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Nuspex/NucleiHistTask.cxx`

```text
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:125:25: style: Local variable 'ptBinning' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx`

```text
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:1358:25: style: Local variable 'index' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx`

```text
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:214:51: style: Argument 'mass' shadows outer function [shadowFunction]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:216:53: style: Argument 'mass' shadows outer function [shadowFunction]
```

#### `PWGLF/Tasks/Nuspex/nucleiEbye.cxx`

```text
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:548:173: style: Condition 'candidateV0s[0].globalIndexPos==-999' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:548:139: style: Same expression on both sides of '&&'. [duplicateExpression]
```

#### `PWGLF/Tasks/Nuspex/nucleitpcPbPb.cxx`

```text
PWGLF/Tasks/Nuspex/nucleitpcPbPb.cxx:153:8: style: struct member 'PrimParticles::active' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx`

```text
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:196:9: style: Condition 'kaontopologhy' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:749:11: style: Condition 'kaon' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:274:11: style: Variable 'kinkPool' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Tasks/QC/efficiencyQA.cxx`

```text
PWGLF/Tasks/QC/efficiencyQA.cxx:716:34: style: Local variable 'dcaInfo' shadows outer variable [shadowVariable]
PWGLF/Tasks/QC/efficiencyQA.cxx:553:32: style: Local variable 'dcaInfo' shadows outer variable [shadowVariable]
PWGLF/Tasks/QC/efficiencyQA.cxx:606:21: style: Local variable 'nCand' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/QC/findableStudy.cxx`

```text
PWGLF/Tasks/QC/findableStudy.cxx:363:96: style: Condition 'pTrackOK' is always true [knownConditionTrueFalse]
PWGLF/Tasks/QC/findableStudy.cxx:363:108: style: Condition 'nTrackOK' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/QC/straRecoStudy.cxx`

```text
PWGLF/Tasks/QC/straRecoStudy.cxx:694:16: style: Variable 'casc' can be declared as reference to const [constVariableReference]
PWGLF/Tasks/QC/straRecoStudy.cxx:701:16: style: Variable 'casc' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Tasks/QC/strangenessTrackingQC.cxx`

```text
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:56:9: style: struct member 'miniCasc::phi' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/chk892Flow.cxx`

```text
PWGLF/Tasks/Resonances/chk892Flow.cxx:1027:20: style: Local variable 'lPhiMinusPsiKstar' shadows outer variable [shadowVariable]
PWGLF/Tasks/Resonances/chk892Flow.cxx:1028:20: style: Local variable 'resoFlowValue' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/Resonances/chk892LI.cxx`

```text
PWGLF/Tasks/Resonances/chk892LI.cxx:818:21: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:939:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:962:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1088:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1138:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1211:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1261:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1563:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1572:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Resonances/doublephimeson.cxx`

```text
PWGLF/Tasks/Resonances/doublephimeson.cxx:1965:18: warning: Member variable 'PDGPhiCandidate::positiveId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/doublephimeson.cxx:1966:18: warning: Member variable 'PDGPhiCandidate::negativeId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/doublephimeson.cxx:663:35: style: Condition 'ptcand>=0.5' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:720:39: style: Condition 'ptcand<1.2' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:789:39: style: Condition 'ptcand<1.2' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:819:39: style: Condition 'ptcand<1.0' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:823:25: style: Condition 'ptcand>=1.0' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:859:25: style: Condition 'ptcand>=0.4' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:871:20: style: Condition 'ptcand>=0.5' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:902:25: style: Condition 'ptcand>=0.4' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:926:22: style: Condition 'ptcand>=0.5' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:986:25: style: Condition 'ptcand>0.5f' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Resonances/f0phiproxy.cxx`

```text
PWGLF/Tasks/Resonances/f0phiproxy.cxx:455:27: style: Argument 'run' shadows outer function [shadowFunction]
PWGLF/Tasks/Resonances/f0phiproxy.cxx:519:21: style: Argument 'run' shadows outer function [shadowFunction]
PWGLF/Tasks/Resonances/f0phiproxy.cxx:1444:19: style: Local variable 'run' shadows outer function [shadowFunction]
```

#### `PWGLF/Tasks/Resonances/highmasslambda.cxx`

```text
PWGLF/Tasks/Resonances/highmasslambda.cxx:640:31: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx`

```text
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:205:16: style: Condition 'isMC' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:290:30: style: Argument 'daughter1' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:290:51: style: Argument 'daughter2' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:290:72: style: Argument 'mother' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:290:105: style: Argument 'isMix' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Resonances/kstarFlowv1.cxx`

```text
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:283:13: style: Condition '!track1kaon' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:283:28: style: Condition '!track2pion' is always false [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Resonances/lambda1520analysis.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:413:20: style: Condition '!cUseRejNsigma' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:426:22: style: Condition '!cUseRejNsigma' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:434:22: style: Condition '!cUseRejNsigma' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:465:20: style: Condition '!cUseRejNsigma' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:478:22: style: Condition '!cUseRejNsigma' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:486:22: style: Condition '!cUseRejNsigma' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:827:18: style: Condition '!cOldPIDcut' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Resonances/lstarpbpbv2.cxx`

```text
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:469:13: style: Condition '!track1kaon' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:469:28: style: Condition '!track2proton' is always false [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Resonances/phianalysisrun3.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:106:16: style: Condition 'isMC' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Resonances/phimassshiftstudy.cxx`

```text
PWGLF/Tasks/Resonances/phimassshiftstudy.cxx:106:9: warning: Member variable 'ReconstructedKaon::nTPCClusters' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phimassshiftstudy.cxx:107:14: warning: Member variable 'ReconstructedKaon::gen' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Resonances/phiphimctrigger.cxx`

```text
PWGLF/Tasks/Resonances/phiphimctrigger.cxx:558:19: warning: Member variable 'PhiCandidate::plusIndex' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phiphimctrigger.cxx:559:19: warning: Member variable 'PhiCandidate::minusIndex' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx`

```text
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:462:23: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Resonances/rho770analysis.cxx`

```text
PWGLF/Tasks/Resonances/rho770analysis.cxx:217:18: style: Expression is always true because 'else if' condition is opposite to previous condition at line 214. [multiCondition]
PWGLF/Tasks/Resonances/rho770analysis.cxx:246:18: style: Expression is always true because 'else if' condition is opposite to previous condition at line 243. [multiCondition]
```

#### `PWGLF/Tasks/Resonances/sigma.cxx`

```text
PWGLF/Tasks/Resonances/sigma.cxx:322:14: style: Variable 'nTPCSigmaPos' can be declared as const array [constVariable]
PWGLF/Tasks/Resonances/sigma.cxx:323:14: style: Variable 'nTPCSigmaNeg' can be declared as const array [constVariable]
PWGLF/Tasks/Resonances/sigma.cxx:402:16: style: Variable 'nTPCSigmaPos' can be declared as const array [constVariable]
PWGLF/Tasks/Resonances/sigma.cxx:403:16: style: Variable 'nTPCSigmaNeg' can be declared as const array [constVariable]
```

#### `PWGLF/Tasks/Strangeness/cascpolsp.cxx`

```text
PWGLF/Tasks/Strangeness/cascpolsp.cxx:279:54: style: Argument 'Lambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:280:54: style: Argument 'AntiLambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:296:10: style: Local variable 'fourVecDauCM' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:297:10: style: Local variable 'phiangle' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Strangeness/derivedXi0analysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedXi0analysis.cxx:683:9: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1178:7: style: Assignment of function parameter has no effect outside the function. [uselessAssignmentArg]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1661:13: style: Condition 'isTrueMCCascadeDecay' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1667:13: style: Condition 'isTrueMCCascadeDecay' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1671:13: style: Condition 'isTrueMCCascadeDecay' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1676:13: style: Condition 'isTrueMCCascadeDecay' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1680:13: style: Condition 'isTrueMCCascadeDecay' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1084:15: style: Local variable 'cut' shadows outer variable [shadowVariable]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1243:81: style: Argument 'selectionCheckMask' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1256:83: style: Argument 'selectionCheckMask' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:5288:78: style: Condition 'masterConfigurations.doCorrelationK0Short' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Strangeness/k0_mixed_events.cxx`

```text
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:526:9: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Strangeness/lambdaJetPolarizationIonsDerived.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaJetPolarizationIonsDerived.cxx:1129:14: warning: Member variable 'CutLabel::enabled' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Strangeness/lambdak0seff.cxx`

```text
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:246:54: style: Argument 'Lambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:247:54: style: Argument 'AntiLambdadummy' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx`

```text
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:113:20: style: Variable 'particleMotherOfPos' can be declared as reference to const [constVariableReference]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:251:28: style: Variable 'particleMotherOfPos' can be declared as reference to const [constVariableReference]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:284:28: style: Variable 'particleMotherOfPos' can be declared as reference to const [constVariableReference]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:322:28: style: Variable 'particleMotherOfPos' can be declared as reference to const [constVariableReference]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:379:26: style: Variable 'particleMotherOfPos' can be declared as reference to const [constVariableReference]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:411:26: style: Variable 'particleMotherOfPos' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Tasks/Strangeness/lambdalambda.cxx`

```text
PWGLF/Tasks/Strangeness/lambdalambda.cxx:454:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Strangeness/lambdapolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:447:16: style: Expression is always true because 'else if' condition is opposite to previous condition at line 442. [multiCondition]
```

#### `PWGLF/Tasks/Strangeness/lambdapolsp.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1064:54: style: Argument 'Lambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1065:54: style: Argument 'AntiLambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1354:10: style: Local variable 'fourVecDauCM' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Strangeness/nonPromptCascade.cxx`

```text
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:79:11: style: struct member 'NPCascCandidate::trackGlobID' is never used. [unusedStructMember]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:80:11: style: struct member 'NPCascCandidate::trackITSID' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:173:17: warning: Member variable 'AssocInput::candidates' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:172:43: style: struct member 'AssocInput::Type' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:3413:13: style: The statement 'if (!isCountedPhi) isCountedPhi=true' is logically equivalent to 'isCountedPhi=true'. [duplicateConditionalAssign]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:948:34: style: Argument 'posTracks' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:948:55: style: Argument 'negTracks' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:984:38: style: Argument 'posTracks' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:984:59: style: Argument 'negTracks' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:2667:13: style: Variable 'collIndexesThisMcColl' can be declared as reference to const [constVariableReference]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:3162:13: style: Variable 'collIndexesThisMcColl' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx`

```text
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:793:15: style: Condition 'pairfound' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:1136:15: style: Condition 'pairfound' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:1346:15: style: Condition 'pairfound' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx`

```text
PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx:498:22: style: Variable 'particleMotherOfPos' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Tasks/Strangeness/zdccalderived.cxx`

```text
PWGLF/Tasks/Strangeness/zdccalderived.cxx:551:45: style: Condition 'check==0' is always false [knownConditionTrueFalse]
```

#### `PWGLF/Utils/decay3bodyBuilderHelper.h`

```text
PWGLF/Utils/decay3bodyBuilderHelper.h:885:9: style: Unused private function: 'decay3bodyBuilderHelper::CalculateDCAStraightToPV' [unusedPrivateFunction]
```

#### `PWGLF/Utils/inelGt.h`

```text
PWGLF/Utils/inelGt.h:98:16: warning: Member variable 'ParticleCounter::mPdgDatabase' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Utils/mcCentralityModule.h`

```text
PWGLF/Utils/mcCentralityModule.h:605:24: style: Argument 'ccdb' shadows outer member [shadowMember]
PWGLF/Utils/mcCentralityModule.h:670:27: style: Argument 'ccdb' shadows outer member [shadowMember]
PWGLF/Utils/mcCentralityModule.h:257:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
PWGLF/Utils/mcCentralityModule.h:694:38: style: Parameter 'table' can be declared as reference to const [constParameterReference]
```

#### `PWGLF/Utils/pidTOFGeneric.h`

```text
PWGLF/Utils/pidTOFGeneric.h:320:3: warning: Member variable 'TOFCalibConfig::mTimestamp' is not initialized. [uninitMemberVarPrivate]
PWGLF/Utils/pidTOFGeneric.h:329:3: warning: Member variable 'TOFCalibConfig::mFatalOnPassNotAvailable' is not initialized. [uninitMemberVarPrivate]
PWGLF/Utils/pidTOFGeneric.h:330:3: warning: Member variable 'TOFCalibConfig::mEnableTimeDependentResponse' is not initialized. [uninitMemberVarPrivate]
PWGLF/Utils/pidTOFGeneric.h:331:3: warning: Member variable 'TOFCalibConfig::mCollisionSystem' is not initialized. [uninitMemberVarPrivate]
PWGLF/Utils/pidTOFGeneric.h:332:3: warning: Member variable 'TOFCalibConfig::mAutoSetProcessFunctions' is not initialized. [uninitMemberVarPrivate]
```

#### `PWGLF/Utils/rsnOutput.h`

```text
PWGLF/Utils/rsnOutput.h:235:40: style: Argument 'name' shadows outer function [shadowFunction]
PWGLF/Utils/rsnOutput.h:244:50: style: Argument 'name' shadows outer function [shadowFunction]
```

#### `PWGLF/Utils/strangenessBuilderHelper.h`

```text
PWGLF/Utils/strangenessBuilderHelper.h:904:21: style: Local variable 'MomInd' shadows outer variable [shadowVariable]
```

#### `PWGLF/Utils/strangenessBuilderModule.h`

```text
PWGLF/Utils/strangenessBuilderModule.h:639:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Utils/svPoolCreator.h`

```text
PWGLF/Utils/svPoolCreator.h:47:7: warning: Member variable 'SVCand::tr0Idx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/svPoolCreator.h:48:7: warning: Member variable 'SVCand::tr1Idx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/svPoolCreator.h:53:7: warning: Member variable 'SVCand3::tr0Idx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/svPoolCreator.h:54:7: warning: Member variable 'SVCand3::tr1Idx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/svPoolCreator.h:55:7: warning: Member variable 'SVCand3::tr2Idx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/svPoolCreator.h:88:41: performance: Function 'getTrackCandPool()' should return member 'trackCandPool' by const reference. [returnByReference]
PWGLF/Utils/svPoolCreator.h:68:20: style: Argument 'track0Pdg' shadows outer member [shadowMember]
PWGLF/Utils/svPoolCreator.h:68:35: style: Argument 'track1Pdg' shadows outer member [shadowMember]
PWGLF/Utils/svPoolCreator.h:85:54: style: Argument 'fitter' shadows outer member [shadowMember]
PWGLF/Utils/svPoolCreator.h:356:11: style: Variable 'candidates01' can be declared as reference to const [constVariableReference]
PWGLF/Utils/svPoolCreator.h:357:11: style: Variable 'candidates02' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Utils/v0SelectionGroup.cxx`

```text
PWGLF/Utils/v0SelectionGroup.cxx:43:47: style: Operator '|' with one operand equal to zero is redundant. [badBitmaskCheck]
PWGLF/Utils/v0SelectionGroup.cxx:45:47: style: Operator '|' with one operand equal to zero is redundant. [badBitmaskCheck]
```

### PWGMM

#### `PWGMM/Lumi/Tasks/lumiStability.cxx`

```text
PWGMM/Lumi/Tasks/lumiStability.cxx:643:49: style: inconclusive: Boolean expression 'pastActivityFDDVertexCoincidences' is used in bitwise operation. [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:643:64: style: inconclusive: Boolean expression 'vertexPast' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:643:78: style: inconclusive: Boolean expression 'isCoinCPast' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:644:51: style: inconclusive: Boolean expression 'pastActivityFDDTriggerACoincidenceA' is used in bitwise operation. [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:644:68: style: inconclusive: Boolean expression 'triggerAPast' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:645:51: style: inconclusive: Boolean expression 'pastActivityFDDTriggerCCoincidenceC' is used in bitwise operation. [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:645:68: style: inconclusive: Boolean expression 'triggerCPast' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:285:56: style: Condition 'executionCounter<1' is always true [knownConditionTrueFalse]
PWGMM/Lumi/Tasks/lumiStability.cxx:278:14: style: Local variable 'nOrbitsPerTF' shadows outer member [shadowMember]
PWGMM/Lumi/Tasks/lumiStability.cxx:608:15: style: Local variable 'deltaIndex' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:609:15: style: Local variable 'deltaBC' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:631:19: style: Local variable 'maxNChanels' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:881:28: style: Local variable 'fv0Triggers' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:906:28: style: Local variable 'fv0Triggers' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:336:29: style: Variable 'par' can be declared as pointer to const [constVariablePointer]
```

#### `PWGMM/Lumi/macros/non_fac.C`

```text
PWGMM/Lumi/macros/non_fac.C:111:10: style: Variable 'TMIN' can be declared as const array [constVariable]
PWGMM/Lumi/macros/non_fac.C:112:10: style: Variable 'TMAX' can be declared as const array [constVariable]
```

#### `PWGMM/Mult/TableProducer/reducer.cxx`

```text
PWGMM/Mult/TableProducer/reducer.cxx:236:20: style: Variable 'c' can be declared as reference to const [constVariableReference]
```

#### `PWGMM/Mult/Tasks/dndeta-hi.cxx`

```text
PWGMM/Mult/Tasks/dndeta-hi.cxx:365:30: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGMM/Mult/Tasks/dndeta-hi.cxx:523:14: style: Local variable 'cent' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndeta-hi.cxx:606:19: style: Local variable 'pid' shadows outer variable [shadowVariable]
```

#### `PWGMM/Mult/Tasks/dndeta-mft.cxx`

```text
PWGMM/Mult/Tasks/dndeta-mft.cxx:324:21: style: Redundant condition: useEvSel. '!A || (A && B)' is equivalent to '!A || B' [redundantCondition]
PWGMM/Mult/Tasks/dndeta-mft.cxx:383:19: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGMM/Mult/Tasks/dndeta-mft.cxx:443:19: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGMM/Mult/Tasks/dndeta-mft.cxx:617:21: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGMM/Mult/Tasks/dndeta-mft.cxx:709:21: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGMM/Mult/Tasks/dndeta-mft.cxx:787:19: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGMM/Mult/Tasks/dndeta-mft.cxx:243:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndeta-mft.cxx:244:13: style: Local variable 'x' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndeta-mft.cxx:292:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGMM/Mult/Tasks/dndeta.cxx`

```text
PWGMM/Mult/Tasks/dndeta.cxx:408:20: style: Variable 'colid' can be declared as reference to const [constVariableReference]
PWGMM/Mult/Tasks/dndeta.cxx:1843:166: warning: Out of bounds access in expression 'OccuPerCol[i]' because 'OccuPerCol' is empty. [containerOutOfBounds]
PWGMM/Mult/Tasks/dndeta.cxx:1845:166: warning: Out of bounds access in expression 'OccuPerCol[i]' because 'OccuPerCol' is empty. [containerOutOfBounds]
PWGMM/Mult/Tasks/dndeta.cxx:1849:134: warning: Out of bounds access in expression 'OccuPerCol[i]' because 'OccuPerCol' is empty. [containerOutOfBounds]
PWGMM/Mult/Tasks/dndeta.cxx:1862:153: warning: Out of bounds access in expression 'OccuPerCol[i]' because 'OccuPerCol' is empty. [containerOutOfBounds]
PWGMM/Mult/Tasks/dndeta.cxx:1864:153: warning: Out of bounds access in expression 'OccuPerCol[i]' because 'OccuPerCol' is empty. [containerOutOfBounds]
PWGMM/Mult/Tasks/dndeta.cxx:1868:121: warning: Out of bounds access in expression 'OccuPerCol[i]' because 'OccuPerCol' is empty. [containerOutOfBounds]
PWGMM/Mult/Tasks/dndeta.cxx:724:46: style: Using find with iterator 'usedTracksIds.begin()' that is always empty. [knownEmptyContainer]
PWGMM/Mult/Tasks/dndeta.cxx:757:46: style: Using find with iterator 'usedTracksIds.begin()' that is always empty. [knownEmptyContainer]
```

#### `PWGMM/Mult/Tasks/effpt-mft.cxx`

```text
PWGMM/Mult/Tasks/effpt-mft.cxx:84:19: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGMM/Mult/Tasks/effpt-mft.cxx:105:21: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGMM/Mult/Tasks/effpt-mft.cxx:139:23: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
```

#### `PWGMM/Mult/Tasks/flatenicityFV0.cxx`

```text
PWGMM/Mult/Tasks/flatenicityFV0.cxx:186:21: style: Condition 'i_ch>=8' is always true [knownConditionTrueFalse]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:211:25: style: Condition 'i_ch==4' is always true [knownConditionTrueFalse]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:225:25: style: Condition 'i_ch==12' is always true [knownConditionTrueFalse]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:239:25: style: Condition 'i_ch==20' is always true [knownConditionTrueFalse]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:253:25: style: Condition 'i_ch==28' is always true [knownConditionTrueFalse]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:292:30: style: Parameter 'signals' can be declared as const array [constParameter]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:354:11: style: Variable 'weigthsEta5' can be declared as const array [constVariable]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:355:11: style: Variable 'deltaEeta5' can be declared as const array [constVariable]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:359:11: style: Variable 'weigthsEta6' can be declared as const array [constVariable]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:360:11: style: Variable 'deltaEeta6' can be declared as const array [constVariable]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:364:11: style: Variable 'calib' can be declared as const array [constVariable]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:366:11: style: Variable 'calibT0C' can be declared as const array [constVariable]
PWGMM/Mult/Tasks/flatenicityFV0.cxx:368:11: style: Variable 'calibT0A' can be declared as const array [constVariable]
```

#### `PWGMM/Mult/Tasks/flattenicty-chrg.cxx`

```text
PWGMM/Mult/Tasks/flattenicty-chrg.cxx:273:14: style: Condition 'mRho>0' is always true [knownConditionTrueFalse]
PWGMM/Mult/Tasks/flattenicty-chrg.cxx:254:30: style: Parameter 'signals' can be declared as const array [constParameter]
PWGMM/Mult/Tasks/flattenicty-chrg.cxx:504:11: style: Variable 'weightsEta' can be declared as const array [constVariable]
PWGMM/Mult/Tasks/flattenicty-chrg.cxx:506:11: style: Variable 'deltaEeta' can be declared as const array [constVariable]
```

#### `PWGMM/Mult/Tasks/pseudoEffMFT.cxx`

```text
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:581:94: style: Argument 'dX' shadows outer member [shadowMember]
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:581:104: style: Argument 'dY' shadows outer member [shadowMember]
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:559:48: style: Parameter 'inChips' can be declared as reference to const [constParameterReference]
```

#### `PWGMM/Mult/Tasks/qaReassocMFTPbPb.cxx`

```text
PWGMM/Mult/Tasks/qaReassocMFTPbPb.cxx:1249:34: style: Expression is always true because 'else if' condition is opposite to previous condition at line 1247. [multiCondition]
PWGMM/Mult/Tasks/qaReassocMFTPbPb.cxx:1406:36: style: Expression is always true because 'else if' condition is opposite to previous condition at line 1392. [multiCondition]
PWGMM/Mult/Tasks/qaReassocMFTPbPb.cxx:1620:13: style: Condition 'isRecGood' is always false [knownConditionTrueFalse]
PWGMM/Mult/Tasks/qaReassocMFTPbPb.cxx:1643:15: style: Condition 'isRecGood' is always false [knownConditionTrueFalse]
PWGMM/Mult/Tasks/qaReassocMFTPbPb.cxx:1665:15: style: Condition 'isRecGood' is always false [knownConditionTrueFalse]
PWGMM/Mult/Tasks/qaReassocMFTPbPb.cxx:1828:14: style: Condition 'cGen<0' is always true [knownConditionTrueFalse]
PWGMM/Mult/Tasks/qaReassocMFTPbPb.cxx:1779:25: style: Local variable 'collision' shadows outer variable [shadowVariable]
```

#### `PWGMM/Mult/Tasks/run2dndeta.cxx`

```text
PWGMM/Mult/Tasks/run2dndeta.cxx:125:21: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel7())' is equivalent to '!useEvSel || collision.sel7()' [redundantCondition]
PWGMM/Mult/Tasks/run2dndeta.cxx:150:21: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel7())' is equivalent to '!useEvSel || collision.sel7()' [redundantCondition]
PWGMM/Mult/Tasks/run2dndeta.cxx:175:19: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel7())' is equivalent to '!useEvSel || collision.sel7()' [redundantCondition]
PWGMM/Mult/Tasks/run2dndeta.cxx:220:21: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel7())' is equivalent to '!useEvSel || collision.sel7()' [redundantCondition]
```

#### `PWGMM/UE/Tasks/dedxAnalysis.cxx`

```text
PWGMM/UE/Tasks/dedxAnalysis.cxx:551:65: style: Argument 'fphiCutLow' shadows outer member [shadowMember]
PWGMM/UE/Tasks/dedxAnalysis.cxx:551:88: style: Argument 'fphiCutHigh' shadows outer member [shadowMember]
PWGMM/UE/Tasks/dedxAnalysis.cxx:806:73: style: Argument 'fphiCutLow' shadows outer member [shadowMember]
PWGMM/UE/Tasks/dedxAnalysis.cxx:806:96: style: Argument 'fphiCutHigh' shadows outer member [shadowMember]
```

### PWGUD

#### `PWGUD/AQC/FITtest.cxx`

```text
PWGUD/AQC/FITtest.cxx:405:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 380. [multiCondition]
PWGUD/AQC/FITtest.cxx:426:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 412. [multiCondition]
PWGUD/AQC/FITtest.cxx:455:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 432. [multiCondition]
PWGUD/AQC/FITtest.cxx:599:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 585. [multiCondition]
PWGUD/AQC/FITtest.cxx:616:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 605. [multiCondition]
PWGUD/AQC/FITtest.cxx:635:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 622. [multiCondition]
PWGUD/AQC/FITtest.cxx:792:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 778. [multiCondition]
PWGUD/AQC/FITtest.cxx:809:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 799. [multiCondition]
PWGUD/AQC/FITtest.cxx:828:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 815. [multiCondition]
PWGUD/AQC/FITtest.cxx:984:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 971. [multiCondition]
PWGUD/AQC/FITtest.cxx:1000:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 991. [multiCondition]
PWGUD/AQC/FITtest.cxx:1018:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 1006. [multiCondition]
PWGUD/AQC/FITtest.cxx:1172:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 1158. [multiCondition]
PWGUD/AQC/FITtest.cxx:1188:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 1179. [multiCondition]
PWGUD/AQC/FITtest.cxx:1206:11: style: Expression is always true because 'else if' condition is opposite to previous condition at line 1194. [multiCondition]
```

#### `PWGUD/AQC/udQC.cxx`

```text
PWGUD/AQC/udQC.cxx:311:32: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGUD/AQC/udQCmidRap.cxx`

```text
PWGUD/AQC/udQCmidRap.cxx:286:32: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGUD/AQC/udQCmidRap.cxx:181:9: style: Condition 'isDGcandidate' is always true [knownConditionTrueFalse]
```

#### `PWGUD/Core/DGCutparHolder.h`

```text
PWGUD/Core/DGCutparHolder.h:25:3: style: Class 'DGCutparHolder' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGUD/Core/DGPIDSelector.cxx`

```text
PWGUD/Core/DGPIDSelector.cxx:335:15: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/DGPIDSelector.cxx:338:15: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/DGPIDSelector.cxx:464:17: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/DGPIDSelector.cxx:287:13: performance: Range variable 'perm' should be declared as const reference. [iterateByValue]
PWGUD/Core/DGPIDSelector.cxx:519:13: performance: Range variable 'comb' should be declared as const reference. [iterateByValue]
PWGUD/Core/DGPIDSelector.cxx:323:53: style: Parameter 'ref' can be declared as reference to const [constParameterReference]
PWGUD/Core/DGPIDSelector.cxx:451:60: style: Parameter 'pool' can be declared as reference to const [constParameterReference]
```

#### `PWGUD/Core/DGPIDSelector.h`

```text
PWGUD/Core/DGPIDSelector.h:112:3: style: Struct 'DGAnaparHolder' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGUD/Core/DGPIDSelector.h:99:25: performance: Function 'Cuts()' should return member 'mDGPIDCuts' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:174:20: performance: Function 'FITvetoes()' should return member 'mFITvetoes' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:189:20: performance: Function 'netCharges()' should return member 'mNetCharges' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:190:20: performance: Function 'unlikeCharges()' should return member 'mUnlikeCharges' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:191:20: performance: Function 'likeCharges()' should return member 'mLikeCharges' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:192:20: performance: Function 'PIDs()' should return member 'mDGPIDs' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:265:20: performance: Function 'trkinds()' should return member 'mtrkinds' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:462:18: performance: Function 'getAnaPars()' should return member 'mAnaPars' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:501:27: performance: Function 'unlikeIVMs()' should return member 'mUnlikeIVMs' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:502:27: performance: Function 'likeIVMs()' should return member 'mLikeIVMs' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:434:15: performance: Range variable 'comb' should be declared as const reference. [iterateByValue]
```

#### `PWGUD/Core/DGSelector.h`

```text
PWGUD/Core/DGSelector.h:37:26: warning: Class 'DGSelector' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGUD/Core/DGSelector.h:37:26: warning: Class 'DGSelector' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGUD/Core/FITCutParHolder.cxx`

```text
PWGUD/Core/FITCutParHolder.cxx:19:46: style: Argument 'saveFITbitsets' shadows outer function [shadowFunction]
PWGUD/Core/FITCutParHolder.cxx:23:41: style: Argument 'thr1_FV0A' shadows outer function [shadowFunction]
PWGUD/Core/FITCutParHolder.cxx:27:41: style: Argument 'thr1_FT0A' shadows outer function [shadowFunction]
PWGUD/Core/FITCutParHolder.cxx:31:41: style: Argument 'thr1_FT0C' shadows outer function [shadowFunction]
PWGUD/Core/FITCutParHolder.cxx:35:41: style: Argument 'thr2_FV0A' shadows outer function [shadowFunction]
PWGUD/Core/FITCutParHolder.cxx:39:41: style: Argument 'thr2_FT0A' shadows outer function [shadowFunction]
PWGUD/Core/FITCutParHolder.cxx:43:41: style: Argument 'thr2_FT0C' shadows outer function [shadowFunction]
```

#### `PWGUD/Core/FITCutParHolder.h`

```text
PWGUD/Core/FITCutParHolder.h:26:3: style: Class 'FITCutParHolder' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGUD/Core/SGCutParHolder.h`

```text
PWGUD/Core/SGCutParHolder.h:25:3: style: Class 'SGCutParHolder' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGUD/Core/SGSelector.h`

```text
PWGUD/Core/SGSelector.h:37:7: warning: Member variable 'SelectionResult::value' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGUD/Core/UDFSParser.cxx`

```text
PWGUD/Core/UDFSParser.cxx:156:59: performance: Function parameter 'separator' should be passed by const reference. [passedByValue]
```

#### `PWGUD/Core/UDGoodRunSelector.h`

```text
PWGUD/Core/UDGoodRunSelector.h:35:20: performance: Function 'goodRuns()' should return member 'mgoodRuns' by const reference. [returnByReference]
```

#### `PWGUD/Core/UPCCutparHolder.h`

```text
PWGUD/Core/UPCCutparHolder.h:22:3: style: Class 'UPCCutparHolder' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGUD/Core/UPCPairCuts.h`

```text
PWGUD/Core/UPCPairCuts.h:316:84: style: Argument 'magField' shadows outer member [shadowMember]
```

#### `PWGUD/Core/decayTree.cxx`

```text
PWGUD/Core/decayTree.cxx:722:22: style: Local variable 'daughters' shadows outer variable [shadowVariable]
PWGUD/Core/decayTree.cxx:1106:15: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/decayTree.cxx:1109:15: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/decayTree.cxx:1165:17: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/decayTree.cxx:1048:45: performance: Function parameter 'chs' should be passed by const reference. [passedByValue]
PWGUD/Core/decayTree.cxx:1094:48: style: Parameter 'ref' can be declared as reference to const [constParameterReference]
PWGUD/Core/decayTree.cxx:1152:56: style: Parameter 'pool' can be declared as reference to const [constParameterReference]
```

#### `PWGUD/Core/decayTree.h`

```text
PWGUD/Core/decayTree.h:200:15: performance: Function 'name()' should return member 'fName' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:202:20: performance: Function 'comb()' should return member 'fComb' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:222:14: performance: Function 'recResonances()' should return member 'fRecs' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:223:20: performance: Function 'comb()' should return member 'fComb' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:318:15: performance: Function 'name()' should return member 'fName' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:322:20: performance: Function 'detectorHits()' should return member 'fdetectorHits' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:323:28: performance: Function 'getParents()' should return member 'fParents' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:324:28: performance: Function 'getDaughters()' should return member 'fDaughters' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:333:15: performance: Function 'getPIDSelector()' should return member 'fpidSelector' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:334:26: performance: Function 'getAngleCuts()' should return member 'fangleCuts' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:474:27: performance: Function 'getResonances()' should return member 'fResonances' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:481:20: performance: Function 'FITvetos()' should return member 'fFITvetos' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:247:23: style: Argument 'counter' shadows outer function [shadowFunction]
PWGUD/Core/decayTree.h:248:28: style: Argument 'name' shadows outer function [shadowFunction]
PWGUD/Core/decayTree.h:249:22: style: Argument 'status' shadows outer function [shadowFunction]
PWGUD/Core/decayTree.h:250:19: style: Argument 'pid' shadows outer function [shadowFunction]
PWGUD/Core/decayTree.h:264:22: style: Argument 'charge' shadows outer function [shadowFunction]
PWGUD/Core/decayTree.h:258:47: style: Parameter 'daughters' can be declared as reference to const [constParameterReference]
```

#### `PWGUD/TableProducer/UPCCandidateProducer.cxx`

```text
PWGUD/TableProducer/UPCCandidateProducer.cxx:395:15: style: Local variable 'newEventID' shadows outer variable [shadowVariable]
PWGUD/TableProducer/UPCCandidateProducer.cxx:307:70: style: Parameter 'bcs' can be declared as reference to const [constParameterReference]
```

#### `PWGUD/TableProducer/fwdTrackPropagation.cxx`

```text
PWGUD/TableProducer/fwdTrackPropagation.cxx:98:33: style: Expression is always true because 'else if' condition is opposite to previous condition at line 87. [multiCondition]
```

#### `PWGUD/TableProducer/upcCandProducerMuon.cxx`

```text
PWGUD/TableProducer/upcCandProducerMuon.cxx:169:15: style: Local variable 'newEventID' shadows outer variable [shadowVariable]
PWGUD/TableProducer/upcCandProducerMuon.cxx:288:29: style: Variable 'ids' can be declared as reference to const [constVariableReference]
PWGUD/TableProducer/upcCandProducerMuon.cxx:299:97: style: Parameter 'inIt' can be declared as reference to const [constParameterReference]
PWGUD/TableProducer/upcCandProducerMuon.cxx:466:13: style: Variable 'vMuonIds' can be declared as reference to const [constVariableReference]
```

#### `PWGUD/TableProducer/upcCandProducerSemiFwd.cxx`

```text
PWGUD/TableProducer/upcCandProducerSemiFwd.cxx:358:29: style: Variable 'ids' can be declared as reference to const [constVariableReference]
PWGUD/TableProducer/upcCandProducerSemiFwd.cxx:368:97: style: Parameter 'inIt' can be declared as reference to const [constParameterReference]
PWGUD/TableProducer/upcCandProducerSemiFwd.cxx:591:13: style: Variable 'vMuonIds' can be declared as reference to const [constVariableReference]
```

#### `PWGUD/Tasks/dgCandAnalyzer.cxx`

```text
PWGUD/Tasks/dgCandAnalyzer.cxx:97:78: style: Argument 'pidsel' shadows outer member [shadowMember]
```

#### `PWGUD/Tasks/diffMCDataScanner.cxx`

```text
PWGUD/Tasks/diffMCDataScanner.cxx:457:25: style: Parameter 'tracks' can be declared as reference to const [constParameterReference]
```

#### `PWGUD/Tasks/exclusivePentaquark.cxx`

```text
PWGUD/Tasks/exclusivePentaquark.cxx:233:22: style: Local variable 'resonance' shadows outer variable [shadowVariable]
```

#### `PWGUD/Tasks/exclusiveRhoTo4Pi.cxx`

```text
PWGUD/Tasks/exclusiveRhoTo4Pi.cxx:1320:96: style: Argument 'ifCircularNSigmaCut' shadows outer member [shadowMember]
```

#### `PWGUD/Tasks/exclusiveTwoProtons.cxx`

```text
PWGUD/Tasks/exclusiveTwoProtons.cxx:420:22: style: Condition 'dcaZbool==1' is always true [knownConditionTrueFalse]
PWGUD/Tasks/exclusiveTwoProtons.cxx:420:40: style: Condition 'dcaXYbool==1' is always true [knownConditionTrueFalse]
```

#### `PWGUD/Tasks/exclusiveTwoProtonsSG.cxx`

```text
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:414:24: style: The comparison 'dcaZbool == 1' is always true. [knownConditionTrueFalse]
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:417:25: style: The comparison 'dcaXYbool == 1' is always true. [knownConditionTrueFalse]
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:421:47: style: The comparison 'dcaZbool == 1' is always true. [knownConditionTrueFalse]
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:421:52: style: Same expression on both sides of '&&' because 'dcaXYbool==1' and 'dcaZbool==1' represent the same value. [knownConditionTrueFalse]
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:421:65: style: The comparison 'dcaXYbool == 1' is always true. [knownConditionTrueFalse]
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:446:22: style: The comparison 'dcaZbool == 1' is always true. [knownConditionTrueFalse]
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:446:27: style: Same expression on both sides of '&&' because 'dcaZbool==1' and 'dcaXYbool==1' represent the same value. [knownConditionTrueFalse]
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:446:40: style: The comparison 'dcaXYbool == 1' is always true. [knownConditionTrueFalse]
```

#### `PWGUD/Tasks/flowCorrelationsUpc.cxx`

```text
PWGUD/Tasks/flowCorrelationsUpc.cxx:278:9: style: Condition 'cfgZdcTime' is always true [knownConditionTrueFalse]
```

#### `PWGUD/Tasks/flowLongRangeCorrUpc.cxx`

```text
PWGUD/Tasks/flowLongRangeCorrUpc.cxx:314:91: style: C-style pointer casting [cstyleCast]
```

#### `PWGUD/Tasks/sgFourPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgFourPiAnalyzer.cxx:122:22: style: Local variable 'a' shadows outer variable [shadowVariable]
```

#### `PWGUD/Tasks/sgSixPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgSixPiAnalyzer.cxx:121:22: style: Local variable 'a' shadows outer variable [shadowVariable]
```

#### `PWGUD/Tasks/sgTwoPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgTwoPiAnalyzer.cxx:139:22: style: Local variable 'a' shadows outer variable [shadowVariable]
```

#### `PWGUD/Tasks/upcFwdJpsiRl.cxx`

```text
PWGUD/Tasks/upcFwdJpsiRl.cxx:355:46: style: Same expression in both branches of ternary operator. [duplicateExpressionTernary]
```

#### `PWGUD/Tasks/upcPionAnalysis.cxx`

```text
PWGUD/Tasks/upcPionAnalysis.cxx:565:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:566:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:567:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:570:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:571:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:572:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:621:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:622:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:623:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:624:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:625:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:629:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:630:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:631:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:632:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:633:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:676:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:677:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:678:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:679:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:680:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:681:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:682:22: style: Variable 'piplus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:686:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:687:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:688:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:689:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:690:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:691:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:692:23: style: Variable 'piminus' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/upcPionAnalysis.cxx:480:26: style: Unused variable: trackpt [unusedVariable]
PWGUD/Tasks/upcPionAnalysis.cxx:481:26: style: Unused variable: tracketa [unusedVariable]
PWGUD/Tasks/upcPionAnalysis.cxx:482:26: style: Unused variable: trackphi [unusedVariable]
PWGUD/Tasks/upcPionAnalysis.cxx:483:26: style: Unused variable: tracksign [unusedVariable]
```

#### `PWGUD/Tasks/upcPolarisationJpsiIncoh.cxx`

```text
PWGUD/Tasks/upcPolarisationJpsiIncoh.cxx:170:13: style: struct member 'ZDCinfo::id' is never used. [unusedStructMember]
```

#### `PWGUD/Tasks/upcSemiFwdJpsiRl.cxx`

```text
PWGUD/Tasks/upcSemiFwdJpsiRl.cxx:298:46: style: Same expression in both branches of ternary operator. [duplicateExpressionTernary]
```

#### `PWGUD/Tasks/upcTauTau13topo.cxx`

```text
PWGUD/Tasks/upcTauTau13topo.cxx:2171:11: style: Condition 'flagGlobalCheck' is always true [knownConditionTrueFalse]
PWGUD/Tasks/upcTauTau13topo.cxx:3868:9: style: Condition 'is1ProngElectronMC' is always true [knownConditionTrueFalse]
PWGUD/Tasks/upcTauTau13topo.cxx:3868:31: style: Condition 'is3prong3PiMC' is always true [knownConditionTrueFalse]
PWGUD/Tasks/upcTauTau13topo.cxx:4650:57: style: Condition 'flagEl[i]' is always true [knownConditionTrueFalse]
PWGUD/Tasks/upcTauTau13topo.cxx:4650:48: style: Same expression on both sides of '&&'. [duplicateExpression]
PWGUD/Tasks/upcTauTau13topo.cxx:4895:44: style: Same expression 'trkHasTof[matchedElIndexToData]' found multiple times in chain of '&&' operators. [duplicateExpression]
PWGUD/Tasks/upcTauTau13topo.cxx:2593:13: style: Local variable 'vectorAsym' shadows outer function [shadowFunction]
```

### Tools

#### `Tools/KFparticle/qaKFEventTrack.cxx`

```text
Tools/KFparticle/qaKFEventTrack.cxx:119:88: style: Argument 'ccdb' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:119:113: style: Argument 'ccdbPathGrp' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:119:152: style: Argument 'lut' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:120:35: style: Argument 'isRun3' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:248:108: style: Argument 'source' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:248:126: style: Argument 'pVContrib' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:248:147: style: Argument 'runNumber' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:539:88: style: Argument 'ccdb' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:539:113: style: Argument 'ccdbPathGrp' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:539:152: style: Argument 'lut' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:540:35: style: Argument 'isRun3' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:589:104: style: Argument 'tfID' shadows outer member [shadowMember]
```

#### `Tools/KFparticle/qaKFParticle.cxx`

```text
Tools/KFparticle/qaKFParticle.cxx:159:88: style: Argument 'ccdb' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticle.cxx:159:113: style: Argument 'ccdbPathGrp' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticle.cxx:159:152: style: Argument 'lut' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticle.cxx:160:35: style: Argument 'isRun3' shadows outer member [shadowMember]
```

#### `Tools/KFparticle/qaKFParticleLc.cxx`

```text
Tools/KFparticle/qaKFParticleLc.cxx:155:88: style: Argument 'ccdb' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:155:113: style: Argument 'ccdbPathGrp' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:155:152: style: Argument 'lut' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:156:35: style: Argument 'isRun3' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:272:37: style: Argument 'KFPion' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:272:54: style: Argument 'KFKaon' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:272:71: style: Argument 'KFProton' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:286:31: style: Argument 'KFLc' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:317:34: style: Argument 'KFLc_PV' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:413:31: style: Argument 'KFPion' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:413:49: style: Argument 'KFKaon' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:413:67: style: Argument 'KFProton' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:413:87: style: Argument 'KFLc' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:413:103: style: Argument 'KFLc_PV' shadows outer member [shadowMember]
```

#### `Tools/PIDML/qaPidMl.cxx`

```text
Tools/PIDML/qaPidMl.cxx:341:55: style: inconclusive: Boolean expression 'pidCertainties[index]<kCertaintyThreshold' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
Tools/PIDML/qaPidMl.cxx:341:114: style: inconclusive: Boolean expression 'pidCertainties[index]==pidCertainties[smallerIndex]' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
```

### Tutorials

#### `Tutorials/PWGLF/Resonance/resonances_step3.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step3.cxx:73:67: style: Parameter 'resoParents' can be declared as reference to const [constParameterReference]
```

#### `Tutorials/PWGLF/Resonance/resonances_step4.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step4.cxx:101:67: style: Parameter 'resoParents' can be declared as reference to const [constParameterReference]
```

#### `Tutorials/PWGUD/UDTutorial_03a.cxx`

```text
Tutorials/PWGUD/UDTutorial_03a.cxx:96:36: style: Argument 'pdg' shadows outer member [shadowMember]
```

#### `Tutorials/PWGUD/UDTutorial_03b.cxx`

```text
Tutorials/PWGUD/UDTutorial_03b.cxx:108:36: style: Argument 'pdg' shadows outer member [shadowMember]
```

#### `Tutorials/PWGUD/UDTutorial_04.cxx`

```text
Tutorials/PWGUD/UDTutorial_04.cxx:105:36: style: Argument 'pdg' shadows outer member [shadowMember]
```

#### `Tutorials/include/configurableCut.h`

```text
Tutorials/include/configurableCut.h:29:3: style: Class 'configurableCut' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `Tutorials/src/compatibleBCs.cxx`

```text
Tutorials/src/compatibleBCs.cxx:97:16: style: Local variable 'bc' shadows outer variable [shadowVariable]
```

#### `Tutorials/src/eventMixing.cxx`

```text
Tutorials/src/eventMixing.cxx:330:41: style: Argument 'xBins' shadows outer member [shadowMember]
Tutorials/src/eventMixing.cxx:330:74: style: Argument 'yBins' shadows outer member [shadowMember]
```

#### `Tutorials/src/tracksCombinations.cxx`

```text
Tutorials/src/tracksCombinations.cxx:131:41: style: Argument 'xBins' shadows outer member [shadowMember]
Tutorials/src/tracksCombinations.cxx:131:74: style: Argument 'yBins' shadows outer member [shadowMember]
```
