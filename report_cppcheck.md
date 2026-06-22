# Report from Cppcheck

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `arrayIndexThenCheck`                | 1 |
| `assignBoolToFloat`                  | 76 |
| `badBitmaskCheck`                    | 4 |
| `bitwiseOnBoolean`                   | 16 |
| `catchExceptionByValue`              | 3 |
| `clarifyCondition`                   | 1 |
| `constParameter`                     | 7 |
| `constParameterCallback`             | 3 |
| `constParameterPointer`              | 5 |
| `constParameterReference`            | 64 |
| `constVariable`                      | 69 |
| `constVariablePointer`               | 23 |
| `constVariableReference`             | 86 |
| `cstyleCast`                         | 186 |
| `ctunullpointer`                     | 5 |
| `dangerousTypeCast`                  | 3 |
| `derefInvalidIteratorRedundantCheck` | 1 |
| `duplicateAssignExpression`          | 19 |
| `duplicateBreak`                     | 9 |
| `duplicateCondition`                 | 77 |
| `duplicateConditionalAssign`         | 2 |
| `duplicateExpression`                | 15 |
| `duplicateExpressionTernary`         | 5 |
| `identicalConditionAfterEarlyExit`   | 12 |
| `identicalInnerCondition`            | 3 |
| `invalidscanf`                       | 4 |
| `iterateByValue`                     | 11 |
| `knownConditionTrueFalse`            | 245 |
| `knownEmptyContainer`                | 1 |
| `missingOverride`                    | 17 |
| `multiCondition`                     | 32 |
| `noConstructor`                      | 9 |
| `noCopyConstructor`                  | 7 |
| `noExplicitConstructor`              | 27 |
| `noOperatorEq`                       | 6 |
| `nullPointerDefaultArg`              | 4 |
| `nullPointerRedundantCheck`          | 37 |
| `operatorEqVarError`                 | 4 |
| `passedByValue`                      | 205 |
| `postfixOperator`                    | 6 |
| `redundantAssignment`                | 45 |
| `redundantCondition`                 | 28 |
| `redundantContinue`                  | 1 |
| `redundantInitialization`            | 25 |
| `redundantPointerOp`                 | 3 |
| `returnByReference`                  | 40 |
| `shadowArgument`                     | 25 |
| `shadowFunction`                     | 18 |
| `shadowMember`                       | 346 |
| `shadowVariable`                     | 249 |
| `shiftTooManyBitsSigned`             | 2 |
| `stlFindInsert`                      | 11 |
| `stlIfStrFind`                       | 4 |
| `stlcstrAssignment`                  | 8 |
| `stlcstrConcat`                      | 1 |
| `throwInEntryPoint`                  | 1 |
| `truncLongCastAssignment`            | 17 |
| `uninitMemberVar`                    | 86 |
| `uninitMemberVarNoCtor`              | 1495 |
| `uninitMemberVarPrivate`             | 28 |
| `unreachableCode`                    | 12 |
| `unsignedLessThanZero`               | 1 |
| `unusedPrivateFunction`              | 1 |
| `unusedStructMember`                 | 230 |
| `unusedVariable`                     | 34 |
| `useInitializationList`              | 20 |
| `uselessAssignmentArg`               | 1 |
| `virtualCallInConstructor`           | 6 |
| total                                | 4048 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`ALICE3`](#alice3)                 | 132 | 6.13 |
| [`Common`](#common)                 | 163 | 3.73 |
| [`DPG`](#dpg)                       | 134 | 4.13 |
| [`EventFiltering`](#eventfiltering) | 66 | 3.87 |
| [`PWGCF`](#pwgcf)                   | 989 | 4.96 |
| [`PWGDQ`](#pwgdq)                   | 468 | 7.31 |
| [`PWGEM`](#pwgem)                   | 296 | 3.59 |
| [`PWGHF`](#pwghf)                   | 58 | 0.477 |
| [`PWGJE`](#pwgje)                   | 143 | 2.01 |
| [`PWGLF`](#pwglf)                   | 1128 | 5.22 |
| [`PWGMM`](#pwgmm)                   | 117 | 5.74 |
| [`PWGUD`](#pwgud)                   | 273 | 5.75 |
| [`Tools`](#tools)                   | 41 | 8.05 |
| [`Tutorials`](#tutorials)           | 40 | 3.7 |
| total                               | 4048 | 4.25 |

## Issues

### ALICE3

#### `ALICE3/Core/Decayer.h`

```text
ALICE3/Core/Decayer.h:124:32: style: Local variable 'particle' shadows outer argument [shadowArgument]
```

#### `ALICE3/Core/DetLayer.h`

```text
ALICE3/Core/DetLayer.h:34:3: warning: Member variable 'DetLayer::mR' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:34:3: warning: Member variable 'DetLayer::mZ' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:34:3: warning: Member variable 'DetLayer::mX0' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:34:3: warning: Member variable 'DetLayer::mXrho' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:34:3: warning: Member variable 'DetLayer::mResRPhi' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:34:3: warning: Member variable 'DetLayer::mResZ' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:34:3: warning: Member variable 'DetLayer::mEff' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:34:3: warning: Member variable 'DetLayer::mType' is not initialized in the constructor. [uninitMemberVar]
```

#### `ALICE3/Core/FastTracker.cxx`

```text
ALICE3/Core/FastTracker.cxx:157:65: performance: Function parameter 'configMap' should be passed by const reference. [passedByValue]
```

#### `ALICE3/Core/FastTracker.h`

```text
ALICE3/Core/FastTracker.h:57:25: performance: Function 'GetLayers()' should return member 'layers' by const reference. [returnByReference]
ALICE3/Core/FastTracker.h:62:45: performance: Function parameter 'layerName' should be passed by const reference. [passedByValue]
ALICE3/Core/FastTracker.h:63:36: performance: Function parameter 'layerName' should be passed by const reference. [passedByValue]
ALICE3/Core/FastTracker.h:64:44: performance: Function parameter 'layerName' should be passed by const reference. [passedByValue]
ALICE3/Core/FastTracker.h:65:41: performance: Function parameter 'layerName' should be passed by const reference. [passedByValue]
ALICE3/Core/FastTracker.h:66:40: performance: Function parameter 'layerName' should be passed by const reference. [passedByValue]
```

#### `ALICE3/Core/FlatLutWriter.cxx`

```text
ALICE3/Core/FlatLutWriter.cxx:335:32: style: Assigned value 'fwdSolve(lutEntry.covm,lutEntry.pt,lutEntry.eta,lutHeader.mass)' is always false [knownConditionTrueFalse]
```

#### `ALICE3/Core/FlatTrackSmearer.cxx`

```text
ALICE3/Core/FlatTrackSmearer.cxx:124:5: style: Exception should be caught by reference. [catchExceptionByValue]
ALICE3/Core/FlatTrackSmearer.cxx:148:5: style: Exception should be caught by reference. [catchExceptionByValue]
ALICE3/Core/FlatTrackSmearer.cxx:171:5: style: Exception should be caught by reference. [catchExceptionByValue]
```

#### `ALICE3/Core/GeometryContainer.cxx`

```text
ALICE3/Core/GeometryContainer.cxx:97:8: style: Local variable 'cleanLutWhenLoaded' shadows outer function [shadowFunction]
ALICE3/Core/GeometryContainer.cxx:162:82: performance: Function parameter 'downloadPath' should be passed by const reference. [passedByValue]
ALICE3/Core/GeometryContainer.cxx:105:21: style: Variable 'configFile' can be declared as reference to const [constVariableReference]
ALICE3/Core/GeometryContainer.cxx:76:11: performance: Inefficient usage of string::find() in condition; string::starts_with() could be faster. [stlIfStrFind]
```

#### `ALICE3/Core/GeometryContainer.h`

```text
ALICE3/Core/GeometryContainer.h:38:5: performance: Variable 'mFileName' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
ALICE3/Core/GeometryContainer.h:64:61: performance: Function 'getConfigurations()' should return member 'mConfigurations' by const reference. [returnByReference]
ALICE3/Core/GeometryContainer.h:66:28: performance: Function 'getLayerNames()' should return member 'mLayerNames' by const reference. [returnByReference]
ALICE3/Core/GeometryContainer.h:36:38: performance: Function parameter 'filename' should be passed by const reference. [passedByValue]
```

#### `ALICE3/Core/OTFParticle.h`

```text
ALICE3/Core/OTFParticle.h:156:22: performance: Function 'getMothers()' should return member 'mIndicesMother' by const reference. [returnByReference]
ALICE3/Core/OTFParticle.h:157:22: performance: Function 'getDaughters()' should return member 'mIndicesDaughter' by const reference. [returnByReference]
ALICE3/Core/OTFParticle.h:179:18: performance: Function 'getBits()' should return member 'mBits' by const reference. [returnByReference]
```

#### `ALICE3/Core/TrackUtilities.cxx`

```text
ALICE3/Core/TrackUtilities.cxx:33:76: performance: Function parameter 'productionVertex' should be passed by const reference. [passedByValue]
ALICE3/Core/TrackUtilities.cxx:34:74: style: Parameter 'o2track' can be declared as reference to const [constParameterReference]
```

#### `ALICE3/Core/TrackUtilities.h`

```text
ALICE3/Core/TrackUtilities.h:52:57: performance: Function parameter 'productionVertex' should be passed by const reference. [passedByValue]
```

#### `ALICE3/Macros/testFastTracker.C`

```text
ALICE3/Macros/testFastTracker.C:22:34: performance: Function parameter 'geometryFile' should be passed by const reference. [passedByValue]
```

#### `ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx:303:15: style: Local variable 'pdg' shadows outer member [shadowMember]
ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx:591:17: style: Local variable 'radiusRipple' shadows outer function [shadowFunction]
ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx:362:19: style: Variable 'particleNames1' can be declared as const array [constVariable]
ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx:363:19: style: Variable 'particleNames2' can be declared as const array [constVariable]
ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx:707:21: style: float result is assigned to const double variable. If the variable is const double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:330:7: warning: Struct 'TOFLayerEfficiency' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:330:7: warning: Struct 'TOFLayerEfficiency' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:169:15: style: Local variable 'pdg' shadows outer member [shadowMember]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:481:47: style: Parameter 'tracks' can be declared as reference to const [constParameterReference]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:255:19: style: Variable 'particleNames' can be declared as const array [constVariable]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:256:19: style: Variable 'particleNames2' can be declared as const array [constVariable]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:549:15: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTracker.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:330:20: warning: Member variable 'OnTheFlyTracker::thisCascade' has no initializer. [uninitMemberVarNoCtor]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:347:15: warning: Member variable 'OnTheFlyTracker::thisV0' has no initializer. [uninitMemberVarNoCtor]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:277:5: warning: Member variable 'TrackAlice3::mcLabel' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:277:5: warning: Member variable 'TrackAlice3::isDecayDau' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:277:5: warning: Member variable 'TrackAlice3::isWeakDecayDau' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:277:5: warning: Member variable 'TrackAlice3::isUsedInCascading' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:277:5: warning: Member variable 'TrackAlice3::nSiliconHits' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:277:5: warning: Member variable 'TrackAlice3::nTPCHits' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:277:5: warning: Member variable 'TrackAlice3::trackType' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1731:57: style: Redundant condition: extraQAwithoutDecayDaughters. '!A || (A && B)' is equivalent to '!A || B' [redundantCondition]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1294:19: style: Redundant initialization for 'kinkVtx'. The initialized value is overwritten before it is read. [redundantInitialization]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1459:15: style: Redundant initialization for 'trackTime'. The initialized value is overwritten before it is read. [redundantInitialization]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1088:21: style: Local variable 'vtx' shadows outer member [shadowMember]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1308:17: style: Local variable 'trackTime' shadows outer variable [shadowVariable]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1573:21: style: Local variable 'vtx' shadows outer member [shadowMember]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:869:90: performance: Function parameter 'histPath' should be passed by const reference. [passedByValue]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:383:28: style: struct member 'OnTheFlyTracker::recoV0Daugs' is never used. [unusedStructMember]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:384:28: style: struct member 'OnTheFlyTracker::recoCascDaugs' is never used. [unusedStructMember]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:1408:25: style: Unused variable: laDecayVertex [unusedVariable]
```

#### `ALICE3/TableProducer/alice3-decayfinder.cxx`

```text
ALICE3/TableProducer/alice3-decayfinder.cxx:221:5: warning: Member variable 'alice3decayFinder::dmeson' has no initializer. [uninitMemberVarNoCtor]
ALICE3/TableProducer/alice3-decayfinder.cxx:253:5: warning: Member variable 'alice3decayFinder::mCandidate3Prong' has no initializer. [uninitMemberVarNoCtor]
```

#### `ALICE3/TableProducer/alice3-dq-table-maker.cxx`

```text
ALICE3/TableProducer/alice3-dq-table-maker.cxx:99:21: warning: Member variable 'Alice3DQTableMaker::fHistMan' has no initializer. [uninitMemberVarNoCtor]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:123:25: warning: Member variable 'Alice3DQTableMaker::fEventCut' has no initializer. [uninitMemberVarNoCtor]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:302:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:316:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:565:13: style: Local variable 'i' shadows outer variable [shadowVariable]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:388:45: performance: Searching before insertion is not necessary. Instead of 'fLabelsMap[mctrack.globalIndex()]=trackCounter' consider using 'fLabelsMap.try_emplace(mctrack.globalIndex(), trackCounter);'. [stlFindInsert]
ALICE3/TableProducer/alice3-dq-table-maker.cxx:125:38: style: struct member 'Alice3DQTableMaker::fMuonCuts' is never used. [unusedStructMember]
```

#### `ALICE3/TableProducer/alice3MulticharmFinder.cxx`

```text
ALICE3/TableProducer/alice3MulticharmFinder.cxx:208:5: warning: Member variable 'Alice3MulticharmFinder::thisXicCandidate' has no initializer. [uninitMemberVarNoCtor]
ALICE3/TableProducer/alice3MulticharmFinder.cxx:223:5: warning: Member variable 'Alice3MulticharmFinder::thisXiccCandidate' has no initializer. [uninitMemberVarNoCtor]
ALICE3/TableProducer/alice3MulticharmFinder.cxx:221:9: style: struct member 'Anonymous3::nSiliconHitsPiCC' is never used. [unusedStructMember]
ALICE3/TableProducer/alice3MulticharmFinder.cxx:222:9: style: struct member 'Anonymous3::nTPCHitsPiCC' is never used. [unusedStructMember]
```

#### `ALICE3/TableProducer/alice3TrackingTranslator.cxx`

```text
ALICE3/TableProducer/alice3TrackingTranslator.cxx:94:28: performance: Function parameter 'filename' should be passed by const reference. [passedByValue]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:94:50: performance: Function parameter 'treename' should be passed by const reference. [passedByValue]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:118:32: performance: Function parameter 'filename' should be passed by const reference. [passedByValue]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:118:54: performance: Function parameter 'treename' should be passed by const reference. [passedByValue]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:155:29: performance: Function parameter 'filename' should be passed by const reference. [passedByValue]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:155:51: performance: Function parameter 'treename' should be passed by const reference. [passedByValue]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:224:28: performance: Function parameter 'filename' should be passed by const reference. [passedByValue]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:224:50: performance: Function parameter 'treename' should be passed by const reference. [passedByValue]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:354:15: style: struct member 'addedParticle::px' is never used. [unusedStructMember]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:355:15: style: struct member 'addedParticle::py' is never used. [unusedStructMember]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:356:15: style: struct member 'addedParticle::pz' is never used. [unusedStructMember]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:357:15: style: struct member 'addedParticle::vx' is never used. [unusedStructMember]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:358:15: style: struct member 'addedParticle::vy' is never used. [unusedStructMember]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:359:15: style: struct member 'addedParticle::vz' is never used. [unusedStructMember]
```

#### `ALICE3/Tasks/alice3-dilepton.cxx`

```text
ALICE3/Tasks/alice3-dilepton.cxx:252:13: warning: Identical condition '!mcParticle.isPhysicalPrimary()', second condition is always false [identicalConditionAfterEarlyExit]
ALICE3/Tasks/alice3-dilepton.cxx:649:22: style: Condition 'motherid<0' is always true [knownConditionTrueFalse]
```

#### `ALICE3/Tasks/alice3-dq-efficiency.cxx`

```text
ALICE3/Tasks/alice3-dq-efficiency.cxx:158:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:295:21: warning: Member variable 'AnalysisTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:552:25: warning: Member variable 'AnalysisPrefilterSelection::fPairCut' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:553:12: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterMask' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:554:7: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterCutBit' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:768:21: warning: Member variable 'AnalysisSameEventPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:780:12: warning: Member variable 'AnalysisSameEventPairing::fTrackFilterMask' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:781:7: warning: Member variable 'AnalysisSameEventPairing::fNCutsBarrel' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:782:7: warning: Member variable 'AnalysisSameEventPairing::fNPairCuts' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:785:8: warning: Member variable 'AnalysisSameEventPairing::fEnableBarrelHistos' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1552:21: warning: Member variable 'AnalysisAsymmetricPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1555:7: warning: Member variable 'AnalysisAsymmetricPairing::fNPairHistPrefixes' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1561:12: warning: Member variable 'AnalysisAsymmetricPairing::fLegAFilterMask' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1562:12: warning: Member variable 'AnalysisAsymmetricPairing::fLegBFilterMask' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1563:12: warning: Member variable 'AnalysisAsymmetricPairing::fLegCFilterMask' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1569:12: warning: Member variable 'AnalysisAsymmetricPairing::fCommonTrackCutMask' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1573:7: warning: Member variable 'AnalysisAsymmetricPairing::fNLegCuts' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1575:7: warning: Member variable 'AnalysisAsymmetricPairing::fNCommonTrackCuts' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1082:39: style: Redundant condition: fConfigMC.skimSignalOnly. '!A || (A && B)' is equivalent to '!A || B' [redundantCondition]
ALICE3/Tasks/alice3-dq-efficiency.cxx:901:21: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1098:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1137:35: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1152:35: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:1772:17: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:2069:31: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:2102:35: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:2132:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:2157:37: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:2313:27: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:2324:31: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:2337:29: style: Local variable 'isig' shadows outer variable [shadowVariable]
ALICE3/Tasks/alice3-dq-efficiency.cxx:2346:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
```

#### `ALICE3/Tasks/alice3-lutmaker.cxx`

```text
ALICE3/Tasks/alice3-lutmaker.cxx:210:24: style: Condition 'i>=1' is always false [knownConditionTrueFalse]
ALICE3/Tasks/alice3-lutmaker.cxx:210:5: style: Statements following 'return' will never be executed. [unreachableCode]
```

#### `ALICE3/Tasks/alice3Strangeness.cxx`

```text
ALICE3/Tasks/alice3Strangeness.cxx:158:12: warning: Member variable 'Alice3Strangeness::appliedSelectionCheckMask' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3Strangeness.cxx:159:10: warning: Member variable 'Alice3Strangeness::selectionCheck' has no initializer. [uninitMemberVarNoCtor]
ALICE3/Tasks/alice3Strangeness.cxx:160:10: warning: Member variable 'Alice3Strangeness::selectionCheckPos' has no initializer. [uninitMemberVarNoCtor]
```

### Common

#### `Common/CCDB/macros/ctpRateF.C`

```text
Common/CCDB/macros/ctpRateF.C:128:111: performance: Function parameter 'sourceName' should be passed by const reference. [passedByValue]
```

#### `Common/CCDB/macros/upload_event_selection_params.C`

```text
Common/CCDB/macros/upload_event_selection_params.C:41:8: style: Variable 'isNew' can be declared as const array [constVariable]
```

#### `Common/CCDB/macros/upload_event_selection_params_run3.C`

```text
Common/CCDB/macros/upload_event_selection_params_run3.C:58:7: style: Condition 'uploadDefaultParameters' is always true [knownConditionTrueFalse]
```

#### `Common/CCDB/macros/upload_trigger_aliases.C`

```text
Common/CCDB/macros/upload_trigger_aliases.C:87:16: style: Variable 'al' can be declared as reference to const [constVariableReference]
```

#### `Common/Core/PID/PIDTOFParamService.cxx`

```text
Common/Core/PID/PIDTOFParamService.cxx:49:116: performance: Function parameter 'task' should be passed by const reference. [passedByValue]
Common/Core/PID/PIDTOFParamService.cxx:73:65: performance: Function parameter 'task' should be passed by const reference. [passedByValue]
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
```

#### `Common/Core/PID/TPCPIDResponse.h`

```text
Common/Core/PID/TPCPIDResponse.h:63:30: performance: Function 'GetBetheBlochParams()' should return member 'mBetheBlochParams' by const reference. [returnByReference]
Common/Core/PID/TPCPIDResponse.h:64:30: performance: Function 'GetResolutionParamsDefault()' should return member 'mResolutionParamsDefault' by const reference. [returnByReference]
Common/Core/PID/TPCPIDResponse.h:65:29: performance: Function 'GetResolutionParams()' should return member 'mResolutionParams' by const reference. [returnByReference]
```

#### `Common/Core/RecoDecay.h`

```text
Common/Core/RecoDecay.h:203:28: style: Argument 'y' shadows outer function [shadowFunction]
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

#### `Common/Core/macros/testMetadataHelper.C`

```text
Common/Core/macros/testMetadataHelper.C:48:12: style: C-style pointer casting [cstyleCast]
Common/Core/macros/testMetadataHelper.C:62:22: style: C-style pointer casting [cstyleCast]
Common/Core/macros/testMetadataHelper.C:131:69: performance: Function parameter 'hasHashMap' should be passed by const reference. [passedByValue]
Common/Core/macros/testMetadataHelper.C:132:59: performance: Function parameter 'commitHash' should be passed by const reference. [passedByValue]
Common/Core/macros/testMetadataHelper.C:133:59: performance: Function parameter 'ccdbUrl' should be passed by const reference. [passedByValue]
Common/Core/macros/testMetadataHelper.C:160:37: performance: Function parameter 'aod' should be passed by const reference. [passedByValue]
```

#### `Common/TableProducer/PID/pidTPC.cxx`

```text
Common/TableProducer/PID/pidTPC.cxx:104:27: warning: Member variable 'tpcPid::response' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/PID/pidTPC.cxx:328:9: warning: Either the condition '!response' is redundant or there is possible null pointer dereference: response. [nullPointerRedundantCheck]
Common/TableProducer/PID/pidTPC.cxx:558:9: warning: Either the condition '!response' is redundant or there is possible null pointer dereference: response. [nullPointerRedundantCheck]
Common/TableProducer/PID/pidTPC.cxx:655:9: warning: Either the condition '!response' is redundant or there is possible null pointer dereference: response. [nullPointerRedundantCheck]
Common/TableProducer/PID/pidTPC.cxx:738:9: warning: Either the condition '!response' is redundant or there is possible null pointer dereference: response. [nullPointerRedundantCheck]
```

#### `Common/TableProducer/centralityTable.cxx`

```text
Common/TableProducer/centralityTable.cxx:121:7: warning: Member variable 'CentralityTable::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/centralityTable.cxx:197:29: warning: Member variable 'CentralityTable::isTableEnabled' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/centralityTable.cxx:659:38: style: Parameter 'table' can be declared as reference to const [constParameterReference]
```

#### `Common/TableProducer/eseTableProducer.cxx`

```text
Common/TableProducer/eseTableProducer.cxx:290:91: style: C-style pointer casting [cstyleCast]
```

#### `Common/TableProducer/fwdtrackextension.cxx`

```text
Common/TableProducer/fwdtrackextension.cxx:61:7: warning: Member variable 'FwdTrackExtension::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/TableProducer/match-mft-ft0.cxx`

```text
Common/TableProducer/match-mft-ft0.cxx:169:13: style: Variable 'minBCId' is reassigned a value before the old one has been used. [redundantAssignment]
```

#### `Common/TableProducer/match-mft-mch-data-mc.cxx`

```text
Common/TableProducer/match-mft-mch-data-mc.cxx:627:29: warning: Member variable 'match_mft_mch_data_mc::fieldB' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/match-mft-mch-data-mc.cxx:777:45: style: Unused variable: map_tagMatchingParams [unusedVariable]
```

#### `Common/TableProducer/match-mft-mch-data.cxx`

```text
Common/TableProducer/match-mft-mch-data.cxx:627:29: warning: Member variable 'match_mft_mch_data_mc::fieldB' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/match-mft-mch-data.cxx:777:45: style: Unused variable: map_tagMatchingParams [unusedVariable]
```

#### `Common/TableProducer/multiplicityTable.cxx`

```text
Common/TableProducer/multiplicityTable.cxx:155:7: warning: Member variable 'MultiplicityTable::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/multiplicityTable.cxx:156:8: warning: Member variable 'MultiplicityTable::lCalibLoaded' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/multiplicityTable.cxx:157:10: warning: Member variable 'MultiplicityTable::lCalibObjects' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/multiplicityTable.cxx:158:13: warning: Member variable 'MultiplicityTable::hVtxZFV0A' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/multiplicityTable.cxx:159:13: warning: Member variable 'MultiplicityTable::hVtxZFT0A' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/multiplicityTable.cxx:160:13: warning: Member variable 'MultiplicityTable::hVtxZFT0C' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/multiplicityTable.cxx:161:13: warning: Member variable 'MultiplicityTable::hVtxZFDDA' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/multiplicityTable.cxx:163:13: warning: Member variable 'MultiplicityTable::hVtxZFDDC' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/multiplicityTable.cxx:164:13: warning: Member variable 'MultiplicityTable::hVtxZNTracks' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/TableProducer/muonRealignment.cxx`

```text
Common/TableProducer/muonRealignment.cxx:101:7: warning: Member variable 'MuonRealignment::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/muonRealignment.cxx:102:10: warning: Member variable 'MuonRealignment::mImproveCutChi2' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/TableProducer/occupancyTableProducer.cxx`

```text
Common/TableProducer/occupancyTableProducer.cxx:480:29: warning: Identical condition 'tableMode==checkTableMode', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:480:64: warning: Identical condition 'meanTableMode==checkTableMode', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:480:101: warning: Identical condition 'robustTableMode==checkTableMode', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:480:142: warning: Identical condition 'meanRobustTableMode==checkTableMode', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:1806:102: warning: Identical condition 'qaMode==checkQAMode', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:1961:34: warning: Identical condition 'doAmbgUpdate', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:1966:15: warning: Identical condition 'doAmbgUpdate', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:443:29: style: The if condition is the same as the previous if condition [duplicateCondition]
Common/TableProducer/occupancyTableProducer.cxx:454:33: style: The if condition is the same as the previous if condition [duplicateCondition]
Common/TableProducer/occupancyTableProducer.cxx:465:35: style: The if condition is the same as the previous if condition [duplicateCondition]
Common/TableProducer/occupancyTableProducer.cxx:476:39: style: The if condition is the same as the previous if condition [duplicateCondition]
Common/TableProducer/occupancyTableProducer.cxx:1772:33: style: The if condition is the same as the previous if condition [duplicateCondition]
Common/TableProducer/occupancyTableProducer.cxx:1783:39: style: The if condition is the same as the previous if condition [duplicateCondition]
Common/TableProducer/occupancyTableProducer.cxx:805:61: style: Same expression on both sides of '/'. [duplicateExpression]
Common/TableProducer/occupancyTableProducer.cxx:2424:5: style: Statements following 'return' will never be executed. [unreachableCode]
Common/TableProducer/occupancyTableProducer.cxx:349:40: style: Argument 'nBCsPerTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:349:60: style: Argument 'bcSOR' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:363:40: style: Argument 'lastRun' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:363:58: style: Argument 'nBCsPerTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:363:78: style: Argument 'bcSOR' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:363:95: style: Argument 'time' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:363:110: style: Argument 'tfIdThis' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:363:125: style: Argument 'bcInTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1609:40: style: Argument 'nBCsPerTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1609:60: style: Argument 'bcSOR' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1623:40: style: Argument 'lastRun' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1623:58: style: Argument 'nBCsPerTF' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1623:78: style: Argument 'bcSOR' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1623:95: style: Argument 'time' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1623:110: style: Argument 'tfIdThis' shadows outer member [shadowMember]
Common/TableProducer/occupancyTableProducer.cxx:1623:125: style: Argument 'bcInTF' shadows outer member [shadowMember]
```

#### `Common/TableProducer/qVectorsTable.cxx`

```text
Common/TableProducer/qVectorsTable.cxx:175:22: warning: Member variable 'qVectorsTable::fv0geom' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/qVectorsTable.cxx:185:9: warning: Member variable 'qVectorsTable::cent' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/qVectorsTable.cxx:462:26: style: Argument 'cent' shadows outer member [shadowMember]
Common/TableProducer/qVectorsTable.cxx:409:85: style: Argument 'runNumber' shadows outer member [shadowMember]
Common/TableProducer/qVectorsTable.cxx:356:16: style: Variable 'objft0Gain' can be declared as pointer to const [constVariablePointer]
Common/TableProducer/qVectorsTable.cxx:368:16: style: Variable 'objfv0Gain' can be declared as pointer to const [constVariablePointer]
```

#### `Common/TableProducer/trackDcaCovFillerRun2.cxx`

```text
Common/TableProducer/trackDcaCovFillerRun2.cxx:105:24: warning: Member variable 'TrackDcaCovFillerRun2::mDcaInfo' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/TableProducer/trackPropagation.cxx`

```text
Common/TableProducer/trackPropagation.cxx:197:24: warning: Member variable 'TrackPropagation::mDcaInfo' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/TableProducer/trackextension.cxx`

```text
Common/TableProducer/trackextension.cxx:63:29: warning: Member variable 'TrackExtension::lut' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/trackextension.cxx:64:7: warning: Member variable 'TrackExtension::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
Common/TableProducer/trackextension.cxx:65:9: warning: Member variable 'TrackExtension::mMagField' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/Tasks/centralityStudy.cxx`

```text
Common/Tasks/centralityStudy.cxx:58:7: warning: Member variable 'centralityStudy::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
Common/Tasks/centralityStudy.cxx:59:12: warning: Member variable 'centralityStudy::startOfRunTimestamp' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/Tasks/integrationTestCCDB.cxx`

```text
Common/Tasks/integrationTestCCDB.cxx:63:29: warning: Member variable 'integrationTestCCDB::lut' has no initializer. [uninitMemberVarNoCtor]
Common/Tasks/integrationTestCCDB.cxx:65:7: warning: Member variable 'integrationTestCCDB::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/Tasks/propagatorQa.cxx`

```text
Common/Tasks/propagatorQa.cxx:54:7: warning: Member variable 'propagatorQa::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
Common/Tasks/propagatorQa.cxx:55:9: warning: Member variable 'propagatorQa::d_bz' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/Tasks/qVectorsCorrection.cxx`

```text
Common/Tasks/qVectorsCorrection.cxx:102:7: warning: Member variable 'qVectorsCorrection::DetId' has no initializer. [uninitMemberVarNoCtor]
Common/Tasks/qVectorsCorrection.cxx:103:7: warning: Member variable 'qVectorsCorrection::RefAId' has no initializer. [uninitMemberVarNoCtor]
Common/Tasks/qVectorsCorrection.cxx:104:7: warning: Member variable 'qVectorsCorrection::RefBId' has no initializer. [uninitMemberVarNoCtor]
```

#### `Common/Tasks/qaMuon.cxx`

```text
Common/Tasks/qaMuon.cxx:270:7: warning: Member variable 'muonQa::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
Common/Tasks/qaMuon.cxx:271:10: warning: Member variable 'muonQa::mImproveCutChi2' has no initializer. [uninitMemberVarNoCtor]
Common/Tasks/qaMuon.cxx:274:10: warning: Member variable 'muonQa::Bz' has no initializer. [uninitMemberVarNoCtor]
Common/Tasks/qaMuon.cxx:3684:40: style: Expression is always false because 'else if' condition matches previous condition at line 3668. [multiCondition]
Common/Tasks/qaMuon.cxx:3755:40: style: Expression is always false because 'else if' condition matches previous condition at line 3739. [multiCondition]
Common/Tasks/qaMuon.cxx:1368:103: style: Argument 'fMatchingChi2MftMchUp' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1767:79: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1914:47: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1914:65: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1921:38: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1921:62: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1921:88: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1921:112: style: Argument 'fgValuesGlobal' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:1921:145: style: Argument 'fgValuesCandidates' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2156:38: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2156:63: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2156:90: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2287:67: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2287:91: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2287:117: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2425:200: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2425:219: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2425:240: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2556:244: style: Argument 'fgValuesMCH' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2556:269: style: Argument 'fgValuesMCHpv' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2556:296: style: Argument 'fgValuesMFT' shadows outer member [shadowMember]
Common/Tasks/qaMuon.cxx:2567:13: style: Variable 'fgValuesCollMatched' can be declared as reference to const [constVariableReference]
Common/Tasks/qaMuon.cxx:2628:13: style: Variable 'fgValuesCollMCH' can be declared as reference to const [constVariableReference]
```

#### `Common/Tools/EventSelectionModule.h`

```text
Common/Tools/EventSelectionModule.h:664:120: style: Parameter 'mapGlobalBcVtxZ' can be declared as reference to const [constParameterReference]
Common/Tools/EventSelectionModule.h:1423:11: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
```

#### `Common/Tools/Multiplicity/MultModule.h`

```text
Common/Tools/Multiplicity/MultModule.h:1302:38: style: Parameter 'table' can be declared as reference to const [constParameterReference]
```

#### `Common/Tools/Multiplicity/macros/runCalibration.C`

```text
Common/Tools/Multiplicity/macros/runCalibration.C:41:17: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runCalibration.C:42:30: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runCalibration.C:43:28: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runCalibration.C:45:21: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runCalibration.C:46:16: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runCalibration.C:163:19: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runCalibration.C:43:9: style: Variable 'hGlauberFitRange' can be declared as pointer to const [constVariablePointer]
```

#### `Common/Tools/Multiplicity/macros/runGlauberFit.C`

```text
Common/Tools/Multiplicity/macros/runGlauberFit.C:285:20: style: Condition 'lAttempts<lMaxAttempts' is always true [knownConditionTrueFalse]
Common/Tools/Multiplicity/macros/runGlauberFit.C:101:21: warning: Either the condition '!file' is redundant or there is possible null pointer dereference: file. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:104:49: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:105:3: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:112:30: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:113:30: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:114:28: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:114:52: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:101:14: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:127:16: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:128:25: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:213:17: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:294:20: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:295:18: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/runGlauberFit.C:348:24: style: C-style pointer casting [cstyleCast]
```

#### `Common/Tools/Multiplicity/macros/saveCorrelation.C`

```text
Common/Tools/Multiplicity/macros/saveCorrelation.C:32:19: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:36:12: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:39:12: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:42:12: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:45:12: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:48:12: style: C-style pointer casting [cstyleCast]
Common/Tools/Multiplicity/macros/saveCorrelation.C:62:9: style: Variable 'hNpNc' can be declared as pointer to const [constVariablePointer]
```

#### `Common/Tools/PID/pidTPCModule.h`

```text
Common/Tools/PID/pidTPCModule.h:309:45: performance: Function parameter 'particle' should be passed by const reference. [passedByValue]
```

### DPG

#### `DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx`

```text
DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx:72:7: warning: Member variable 'dEdxVsOccupancyWithTrackQAinfoTask::nOrbits' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx:73:10: warning: Member variable 'dEdxVsOccupancyWithTrackQAinfoTask::minOrbit' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx:252:17: style: Local variable 'signedP' shadows outer variable [shadowVariable]
DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx:75:21: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx:72:7: style: struct member 'dEdxVsOccupancyWithTrackQAinfoTask::nOrbits' is never used. [unusedStructMember]
DPG/Tasks/AOTEvent/dEdxVsOccupancyWithTrackQAinfo.cxx:73:10: style: struct member 'dEdxVsOccupancyWithTrackQAinfoTask::minOrbit' is never used. [unusedStructMember]
```

#### `DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx`

```text
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:131:7: warning: Member variable 'DetectorOccupancyQaTask::nOrbits' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:132:10: warning: Member variable 'DetectorOccupancyQaTask::minOrbit' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:134:21: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:131:7: style: struct member 'DetectorOccupancyQaTask::nOrbits' is never used. [unusedStructMember]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:132:10: style: struct member 'DetectorOccupancyQaTask::minOrbit' is never used. [unusedStructMember]
```

#### `DPG/Tasks/AOTEvent/eventSelectionQa.cxx`

```text
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:573:16: style: inconclusive: Boolean expression 'accepted' is used in bitwise operation. [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:573:32: style: inconclusive: Boolean expression 'isINT1period' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:795:43: style: inconclusive: Boolean expression 'pastActivityFT0' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:795:61: style: inconclusive: Boolean expression 'pastActivityFDD' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:572:33: style: Boolean result is used in bitwise operation. Clarify expression with parentheses. [clarifyCondition]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:114:61: style: Same expression in both branches of ternary operator. [duplicateExpressionTernary]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:116:61: style: Same expression in both branches of ternary operator. [duplicateExpressionTernary]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:94:69: style: Parameter 'bcs' can be declared as reference to const [constParameterReference]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:84:21: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
DPG/Tasks/AOTEvent/eventSelectionQa.cxx:632:19: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
```

#### `DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx`

```text
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:800:43: style: inconclusive: Boolean expression 'pastActivityFT0' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:828:47: style: inconclusive: Boolean expression 'futureActivityFT0' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:828:67: style: inconclusive: Boolean expression 'futureActivityFDD' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:1010:27: style: The if condition is the same as the previous if condition [duplicateCondition]
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:666:69: style: Parameter 'bcs' can be declared as reference to const [constParameterReference]
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:77:21: style: int result is assigned to long variable. If the variable is long to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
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
DPG/Tasks/AOTEvent/timeDependentQa.cxx:147:10: warning: Member variable 'TimeDependentQaTask::axRctFlags' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTEvent/timeDependentQa.cxx:243:21: style: Local variable 'nBCsPerOrbit' shadows outer member [shadowMember]
```

#### `DPG/Tasks/AOTTrack/PID/HMPID/hmpidDeuteron.cxx`

```text
DPG/Tasks/AOTTrack/PID/HMPID/hmpidDeuteron.cxx:153:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidDeuteron.cxx:172:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
```

#### `DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx`

```text
DPG/Tasks/AOTTrack/PID/HMPID/hmpidQa.cxx:115:10: style: Variable 'mass' can be declared as const array [constVariable]
```

#### `DPG/Tasks/AOTTrack/PID/HMPID/hmpidTableProducer.cxx`

```text
DPG/Tasks/AOTTrack/PID/HMPID/hmpidTableProducer.cxx:241:27: performance: Function parameter 'x' should be passed by const reference. [passedByValue]
DPG/Tasks/AOTTrack/PID/HMPID/hmpidTableProducer.cxx:242:27: performance: Function parameter 'p' should be passed by const reference. [passedByValue]
```

#### `DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx`

```text
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:110:24: warning: Member variable 'qaLamMomResolution::momProtonRecIU' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:111:24: warning: Member variable 'qaLamMomResolution::momPionRecIU' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:112:24: warning: Member variable 'qaLamMomResolution::momProtonRecIUErr' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:113:24: warning: Member variable 'qaLamMomResolution::momPionRecIUErr' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:114:24: warning: Member variable 'qaLamMomResolution::momProtonRec' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:115:24: warning: Member variable 'qaLamMomResolution::momPionRec' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:116:24: warning: Member variable 'qaLamMomResolution::momProtonRecErr' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:117:24: warning: Member variable 'qaLamMomResolution::momPionRecErr' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:120:24: warning: Member variable 'qaLamMomResolution::posProtonRecIU' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:121:24: warning: Member variable 'qaLamMomResolution::posPionRecIU' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:122:24: warning: Member variable 'qaLamMomResolution::posProtonRecIUErr' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:123:24: warning: Member variable 'qaLamMomResolution::posPionRecIUErr' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:125:24: warning: Member variable 'qaLamMomResolution::DCAProtonRec' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:126:24: warning: Member variable 'qaLamMomResolution::DCAPionRec' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:127:24: warning: Member variable 'qaLamMomResolution::DCAProtonRecErr' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:128:24: warning: Member variable 'qaLamMomResolution::DCAPionRecErr' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:130:24: warning: Member variable 'qaLamMomResolution::momProtonGen' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:131:24: warning: Member variable 'qaLamMomResolution::momPionGen' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:132:24: warning: Member variable 'qaLamMomResolution::DCAProtonGen' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:133:24: warning: Member variable 'qaLamMomResolution::DCAPionGen' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:132:24: style: struct member 'qaLamMomResolution::DCAProtonGen' is never used. [unusedStructMember]
DPG/Tasks/AOTTrack/V0Cascades/qaLamMomResolution.cxx:133:24: style: struct member 'qaLamMomResolution::DCAPionGen' is never used. [unusedStructMember]
```

#### `DPG/Tasks/AOTTrack/qaDcaMC.cxx`

```text
DPG/Tasks/AOTTrack/qaDcaMC.cxx:231:10: warning: Member variable 'QaDcaMc::ptMin' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaDcaMC.cxx:231:17: warning: Member variable 'QaDcaMc::ptMax' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaDcaMC.cxx:232:10: warning: Member variable 'QaDcaMc::etaMin' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaDcaMC.cxx:232:18: warning: Member variable 'QaDcaMc::etaMax' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaDcaMC.cxx:233:10: warning: Member variable 'QaDcaMc::phiMin' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaDcaMC.cxx:233:18: warning: Member variable 'QaDcaMc::phiMax' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaDcaMC.cxx:234:10: warning: Member variable 'QaDcaMc::yMin' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaDcaMC.cxx:234:16: warning: Member variable 'QaDcaMc::yMax' has no initializer. [uninitMemberVarNoCtor]
```

#### `DPG/Tasks/AOTTrack/qaEfficiency.cxx`

```text
DPG/Tasks/AOTTrack/qaEfficiency.cxx:948:10: warning: Member variable 'QaEfficiency::ptMin' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:948:17: warning: Member variable 'QaEfficiency::ptMax' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:949:10: warning: Member variable 'QaEfficiency::etaMin' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:949:18: warning: Member variable 'QaEfficiency::etaMax' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:950:10: warning: Member variable 'QaEfficiency::phiMin' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:950:18: warning: Member variable 'QaEfficiency::phiMax' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:951:10: warning: Member variable 'QaEfficiency::yMin' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:951:16: warning: Member variable 'QaEfficiency::yMax' has no initializer. [uninitMemberVarNoCtor]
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
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:157:43: performance: Function parameter 'str_case' should be passed by const reference. [passedByValue]
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:143:31: style: Parameter 'x' can be declared as pointer to const [constParameterPointer]
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:143:42: style: Parameter 'par' can be declared as pointer to const [constParameterPointer]
```

#### `DPG/Tasks/AOTTrack/qaEventTrackLiteProducer.cxx`

```text
DPG/Tasks/AOTTrack/qaEventTrackLiteProducer.cxx:103:7: warning: Member variable 'QaEventTrackLiteProducer::counterColl' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaEventTrackLiteProducer.cxx:104:7: warning: Member variable 'QaEventTrackLiteProducer::counterDF' has no initializer. [uninitMemberVarNoCtor]
```

#### `DPG/Tasks/AOTTrack/qaImpPar.cxx`

```text
DPG/Tasks/AOTTrack/qaImpPar.cxx:141:8: warning: Member variable 'QaImpactPar::isPIDPionApplied' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaImpPar.cxx:142:8: warning: Member variable 'QaImpactPar::isPIDKaonApplied' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaImpPar.cxx:143:8: warning: Member variable 'QaImpactPar::isPIDProtonApplied' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaImpPar.cxx:149:7: warning: Member variable 'QaImpactPar::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaImpPar.cxx:297:107: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
DPG/Tasks/AOTTrack/qaImpPar.cxx:315:123: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
```

#### `DPG/Tasks/AOTTrack/qaMatchEff.cxx`

```text
DPG/Tasks/AOTTrack/qaMatchEff.cxx:1500:30: warning: Member variable 'qaMatchEff::itr_pdg' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/AOTTrack/qaMatchEff.cxx:1640:19: style: Variable 'sayPrim' is reassigned a value before the old one has been used. [redundantAssignment]
DPG/Tasks/AOTTrack/qaMatchEff.cxx:282:107: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
```

#### `DPG/Tasks/FDD/qaFDD.cxx`

```text
DPG/Tasks/FDD/qaFDD.cxx:56:10: warning: Member variable 'fddQA::timeFrameInMs' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/FDD/qaFDD.cxx:60:7: warning: Member variable 'fddQA::nOrAFDD' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/FDD/qaFDD.cxx:60:16: warning: Member variable 'fddQA::nOrCFDD' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/FDD/qaFDD.cxx:60:25: warning: Member variable 'fddQA::nVertexFDD' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/FDD/qaFDD.cxx:61:7: warning: Member variable 'fddQA::nOrAFTO' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/FDD/qaFDD.cxx:61:16: warning: Member variable 'fddQA::nOrCFTO' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/FDD/qaFDD.cxx:61:25: warning: Member variable 'fddQA::nVertexFTO' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/FDD/qaFDD.cxx:62:33: warning: Member variable 'fddQA::RateVertexPerBCFDD' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/FDD/qaFDD.cxx:62:53: warning: Member variable 'fddQA::RateVertexPerBCFT0' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/FDD/qaFDD.cxx:683:15: style: The if condition is the same as the previous if condition [duplicateCondition]
DPG/Tasks/FDD/qaFDD.cxx:686:15: style: The if condition is the same as the previous if condition [duplicateCondition]
DPG/Tasks/FDD/qaFDD.cxx:56:10: style: struct member 'fddQA::timeFrameInMs' is never used. [unusedStructMember]
DPG/Tasks/FDD/qaFDD.cxx:60:7: style: struct member 'fddQA::nOrAFDD' is never used. [unusedStructMember]
DPG/Tasks/FDD/qaFDD.cxx:60:16: style: struct member 'fddQA::nOrCFDD' is never used. [unusedStructMember]
DPG/Tasks/FDD/qaFDD.cxx:60:25: style: struct member 'fddQA::nVertexFDD' is never used. [unusedStructMember]
DPG/Tasks/FDD/qaFDD.cxx:61:7: style: struct member 'fddQA::nOrAFTO' is never used. [unusedStructMember]
DPG/Tasks/FDD/qaFDD.cxx:61:16: style: struct member 'fddQA::nOrCFTO' is never used. [unusedStructMember]
DPG/Tasks/FDD/qaFDD.cxx:61:25: style: struct member 'fddQA::nVertexFTO' is never used. [unusedStructMember]
DPG/Tasks/FDD/qaFDD.cxx:62:33: style: struct member 'fddQA::RateVertexPerBCFDD' is never used. [unusedStructMember]
DPG/Tasks/FDD/qaFDD.cxx:62:53: style: struct member 'fddQA::RateVertexPerBCFT0' is never used. [unusedStructMember]
```

#### `DPG/Tasks/ITS/itsImpParStudies.cxx`

```text
DPG/Tasks/ITS/itsImpParStudies.cxx:140:8: warning: Member variable 'ItsImpactParStudies::isPIDPionApplied' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/ITS/itsImpParStudies.cxx:141:8: warning: Member variable 'ItsImpactParStudies::isPIDKaonApplied' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/ITS/itsImpParStudies.cxx:142:8: warning: Member variable 'ItsImpactParStudies::isPIDProtonApplied' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/ITS/itsImpParStudies.cxx:148:7: warning: Member variable 'ItsImpactParStudies::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/ITS/itsImpParStudies.cxx:493:15: style: Condition 'keepOnlyPhysPrimary' is always true [knownConditionTrueFalse]
DPG/Tasks/ITS/itsImpParStudies.cxx:255:107: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
DPG/Tasks/ITS/itsImpParStudies.cxx:273:123: performance: Prefer prefix ++/-- operators for non-primitive types. [postfixOperator]
```

#### `DPG/Tasks/TPC/tpcSkimsTableCreator.cxx`

```text
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:642:10: warning: Member variable 'TofTrack::isApplyHardCutOnly' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:643:12: warning: Member variable 'TofTrack::maxMomHardCutOnly' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:644:12: warning: Member variable 'TofTrack::maxMomTPCOnly' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:645:12: warning: Member variable 'TofTrack::tpcNSigma' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:646:12: warning: Member variable 'TofTrack::nSigmaTPCOnly' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:647:12: warning: Member variable 'TofTrack::downsamplingTsalis' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:648:12: warning: Member variable 'TofTrack::mass' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:649:12: warning: Member variable 'TofTrack::tofNSigma' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:650:12: warning: Member variable 'TofTrack::itsNSigma' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:651:12: warning: Member variable 'TofTrack::tpcExpSignal' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:653:12: warning: Member variable 'TofTrack::dwnSmplFactor' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:654:12: warning: Member variable 'TofTrack::nSigmaTofTpctof' has no initializer. [uninitMemberVarNoCtor]
DPG/Tasks/TPC/tpcSkimsTableCreator.cxx:655:12: warning: Member variable 'TofTrack::nSigmaTpcTpctof' has no initializer. [uninitMemberVarNoCtor]
```

#### `DPG/Tasks/TPC/tpcTreeCreatorLight.cxx`

```text
DPG/Tasks/TPC/tpcTreeCreatorLight.cxx:83:89: style: Argument 'dwnSmplFactor' shadows outer member [shadowMember]
```

### EventFiltering

#### `EventFiltering/PWGCF/CFFilterAll.cxx`

```text
EventFiltering/PWGCF/CFFilterAll.cxx:337:44: warning: Member variable 'CFFilterAll::keepEventTightLimit' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGCF/CFFilterAll.cxx:338:44: warning: Member variable 'CFFilterAll::keepEventLooseLimit' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGCF/CFFilterAll.cxx:339:43: warning: Member variable 'CFFilterAll::signalTightLimit' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGCF/CFFilterAll.cxx:340:43: warning: Member variable 'CFFilterAll::signalLooseLimit' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGCF/CFFilterAll.cxx:1090:47: performance: Function parameter 'trackName' should be passed by const reference. [passedByValue]
EventFiltering/PWGCF/CFFilterAll.cxx:1138:50: performance: Function parameter 'trackName' should be passed by const reference. [passedByValue]
```

#### `EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx`

```text
EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx:197:8: warning: Member variable 'HeavyNeutralMesonFilter::colContainsPCMOmega' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx:197:29: warning: Member variable 'HeavyNeutralMesonFilter::colContainsEMCOmega' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx:197:50: warning: Member variable 'HeavyNeutralMesonFilter::colContainsPCMEtaPrime' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx:1186:62: style: Argument 'vGGs' shadows outer member [shadowMember]
EventFiltering/PWGEM/HeavyNeutralMesonFilter.cxx:1213:66: style: Argument 'vHNMs' shadows outer member [shadowMember]
```

#### `EventFiltering/PWGEM/globalDimuonFilter.cxx`

```text
EventFiltering/PWGEM/globalDimuonFilter.cxx:373:121: style: Parameter 'l' can be declared as reference to const [constParameterReference]
EventFiltering/PWGEM/globalDimuonFilter.cxx:373:162: style: Parameter 'r' can be declared as reference to const [constParameterReference]
```

#### `EventFiltering/PWGHF/HFFilter.cxx`

```text
EventFiltering/PWGHF/HFFilter.cxx:260:29: warning: Member variable 'HfFilter::lut' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGHF/HFFilter.cxx:1663:26: style: Local variable 'whichSigmaC' shadows outer variable [shadowVariable]
```

#### `EventFiltering/PWGJE/jetFilter.cxx`

```text
EventFiltering/PWGJE/jetFilter.cxx:83:7: warning: Member variable 'jetFilter::triggerJetR' has no initializer. [uninitMemberVarNoCtor]
```

#### `EventFiltering/PWGLF/filterf1proton.cxx`

```text
EventFiltering/PWGLF/filterf1proton.cxx:366:18: style: Expression is always true because 'else if' condition is opposite to previous condition at line 358. [multiCondition]
EventFiltering/PWGLF/filterf1proton.cxx:238:16: style: Local variable 'pT' shadows outer member [shadowMember]
EventFiltering/PWGLF/filterf1proton.cxx:386:17: style: Local variable 'pT' shadows outer member [shadowMember]
EventFiltering/PWGLF/filterf1proton.cxx:442:54: style: Argument 'ccdbApi' shadows outer member [shadowMember]
EventFiltering/PWGLF/filterf1proton.cxx:813:14: style: Local variable 'pT' shadows outer member [shadowMember]
EventFiltering/PWGLF/filterf1proton.cxx:442:136: performance: Function parameter 'ccdbPath' should be passed by const reference. [passedByValue]
EventFiltering/PWGLF/filterf1proton.cxx:832:16: style: Variable 'nTPCSigmaPos' can be declared as const array [constVariable]
EventFiltering/PWGLF/filterf1proton.cxx:833:16: style: Variable 'nTPCSigmaNeg' can be declared as const array [constVariable]
EventFiltering/PWGLF/filterf1proton.cxx:470:10: style: struct member 'filterf1proton::massF1' is never used. [unusedStructMember]
EventFiltering/PWGLF/filterf1proton.cxx:471:10: style: struct member 'filterf1proton::masskKs0' is never used. [unusedStructMember]
EventFiltering/PWGLF/filterf1proton.cxx:472:10: style: struct member 'filterf1proton::pT' is never used. [unusedStructMember]
```

#### `EventFiltering/PWGLF/nucleiFilter.cxx`

```text
EventFiltering/PWGLF/nucleiFilter.cxx:135:7: warning: Member variable 'nucleiFilter::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGLF/nucleiFilter.cxx:136:9: warning: Member variable 'nucleiFilter::mBz' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGLF/nucleiFilter.cxx:299:5: warning: Member variable 'nucleiFilter::TriggerType' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGLF/nucleiFilter.cxx:434:13: style: Variable 'nSigmas' can be declared as const array [constVariable]
EventFiltering/PWGLF/nucleiFilter.cxx:299:5: style: struct member 'nucleiFilter::TriggerType' is never used. [unusedStructMember]
```

#### `EventFiltering/PWGLF/strangenessFilter.cxx`

```text
EventFiltering/PWGLF/strangenessFilter.cxx:258:24: warning: Member variable 'strangenessFilter::mMeanMultT0C' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGLF/strangenessFilter.cxx:259:24: warning: Member variable 'strangenessFilter::mMeanMultT0A' has no initializer. [uninitMemberVarNoCtor]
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

#### `EventFiltering/PWGUD/diffractionFilter.cxx`

```text
EventFiltering/PWGUD/diffractionFilter.cxx:56:11: warning: Member variable 'DGFilterRun3::collCounter' has no initializer. [uninitMemberVarNoCtor]
EventFiltering/PWGUD/diffractionFilter.cxx:57:11: warning: Member variable 'DGFilterRun3::verbose' has no initializer. [uninitMemberVarNoCtor]
```

#### `EventFiltering/cefpTask.cxx`

```text
EventFiltering/cefpTask.cxx:72:32: style: Parameter 'config' can be declared as reference to const [constParameterReference]
```

#### `EventFiltering/macros/cefpOutputChecker.C`

```text
EventFiltering/macros/cefpOutputChecker.C:24:21: style: C-style pointer casting [cstyleCast]
EventFiltering/macros/cefpOutputChecker.C:25:21: style: C-style pointer casting [cstyleCast]
EventFiltering/macros/cefpOutputChecker.C:28:21: style: C-style pointer casting [cstyleCast]
EventFiltering/macros/cefpOutputChecker.C:29:21: style: C-style pointer casting [cstyleCast]
EventFiltering/macros/cefpOutputChecker.C:35:23: style: C-style pointer casting [cstyleCast]
EventFiltering/macros/cefpOutputChecker.C:21:36: performance: Function parameter 'histoFile' should be passed by const reference. [passedByValue]
EventFiltering/macros/cefpOutputChecker.C:21:84: performance: Function parameter 'treeFile' should be passed by const reference. [passedByValue]
```

#### `EventFiltering/macros/checkBCRange.C`

```text
EventFiltering/macros/checkBCRange.C:134:10: style: Variable 'directoryList' can be declared as pointer to const [constVariablePointer]
```

#### `EventFiltering/macros/checkBCrangesSkimming.C`

```text
EventFiltering/macros/checkBCrangesSkimming.C:79:60: style: Argument 'bcDiffTolerance' shadows outer variable [shadowVariable]
EventFiltering/macros/checkBCrangesSkimming.C:149:68: style: Argument 'bcDiffTolerance' shadows outer variable [shadowVariable]
EventFiltering/macros/checkBCrangesSkimming.C:483:21: style: Local variable 'frame' shadows outer variable [shadowVariable]
EventFiltering/macros/checkBCrangesSkimming.C:291:14: style: Variable 'skimmedFrame' can be declared as reference to const [constVariableReference]
```

#### `EventFiltering/macros/checkSkimming.C`

```text
EventFiltering/macros/checkSkimming.C:127:19: style: C-style pointer casting [cstyleCast]
EventFiltering/macros/checkSkimming.C:25:84: performance: Function parameter 'skimmed_path' should be passed by const reference. [passedByValue]
EventFiltering/macros/checkSkimming.C:60:13: performance: Range variable 'lab' should be declared as const reference. [iterateByValue]
```

#### `EventFiltering/macros/getMenu.C`

```text
EventFiltering/macros/getMenu.C:72:20: style: C-style pointer casting [cstyleCast]
EventFiltering/macros/getMenu.C:113:27: style: Local variable 'periods' shadows outer argument [shadowArgument]
```

#### `EventFiltering/macros/selectivityPlot.C`

```text
EventFiltering/macros/selectivityPlot.C:48:21: style: C-style pointer casting [cstyleCast]
EventFiltering/macros/selectivityPlot.C:82:11: style: Unused variable: color [unusedVariable]
```

#### `EventFiltering/macros/uploadOTSobjects.C`

```text
EventFiltering/macros/uploadOTSobjects.C:107:33: style: The comparison 'Nmax == 0' is always true. [knownConditionTrueFalse]
EventFiltering/macros/uploadOTSobjects.C:42:35: performance: Function parameter 'inputList' should be passed by const reference. [passedByValue]
EventFiltering/macros/uploadOTSobjects.C:42:58: performance: Function parameter 'passName' should be passed by const reference. [passedByValue]
EventFiltering/macros/uploadOTSobjects.C:152:35: performance: Function parameter 'periodName' should be passed by const reference. [passedByValue]
```

### PWGCF

#### `PWGCF/Core/CorrelationContainer.cxx`

```text
PWGCF/Core/CorrelationContainer.cxx:157:4: style: C-style reference casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:197:6: style: C-style reference casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:208:34: style: C-style reference casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:425:16: style: C-style pointer casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:730:25: style: C-style pointer casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:838:20: style: C-style pointer casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:1172:19: style: C-style pointer casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:1173:17: style: C-style pointer casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:1178:19: style: C-style pointer casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:1179:17: style: C-style pointer casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:1432:23: style: C-style pointer casting [cstyleCast]
PWGCF/Core/CorrelationContainer.cxx:1012:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
PWGCF/Core/CorrelationContainer.cxx:1022:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:179:26: warning: Member variable 'FactorialMomentsTask::binningM' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:173:16: style: struct member 'FactorialMomentsTask::dcazMaxTrack' is never used. [unusedStructMember]
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:196:5: style: struct member 'FactorialMomentsTask::mbinNames' is never used. [unusedStructMember]
```

#### `PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2206:33: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2208:28: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2226:33: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2228:28: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:124:8: warning: Member variable 'RobustFluctuationObservables::fPhiCutExpPosHigh' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:125:8: warning: Member variable 'RobustFluctuationObservables::fPhiCutExpPosLow' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:126:8: warning: Member variable 'RobustFluctuationObservables::fPhiCutExpNegHigh' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:127:8: warning: Member variable 'RobustFluctuationObservables::fPhiCutExpNegLow' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:204:8: warning: Member variable 'RobustFluctuationObservables::funcCutEventsByMultPVvsV0A' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:205:8: warning: Member variable 'RobustFluctuationObservables::funcCutEventsByMultPVvsT0C' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:207:8: warning: Member variable 'RobustFluctuationObservables::funcCutEventsByMultPVvsV0A_anotherTrend' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:1856:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2120:26: style: Condition 'occupancy>=250' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2172:30: style: Condition 'occupancy>=250' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:1170:21: style: Variable 'magneticField' is reassigned a value before the old one has been used. [redundantAssignment]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2351:28: performance: Function parameter 'strTrackType' should be passed by const reference. [passedByValue]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2372:35: performance: Function parameter 'strTrackType' should be passed by const reference. [passedByValue]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:2372:56: performance: Function parameter 'strEvSelType' should be passed by const reference. [passedByValue]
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
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:2333:18: style: Variable 'centrality' is reassigned a value before the old one has been used. [redundantAssignment]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:1575:92: style: Argument 'recoV0s' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:1578:28: style: Argument 'k0sPosDauList' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:1578:49: style: Argument 'k0sNegDauList' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:1326:49: performance: Function parameter 'ParticleList' should be passed by const reference. [passedByValue]
```

#### `PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:520:31: style: Argument 'hWeightPt' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:520:45: style: Argument 'hPurePt' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:574:50: style: Argument 'centFT0M' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:627:98: style: Argument 'centFT0M' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:627:111: style: Argument 'hWeightPt' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:627:125: style: Argument 'hPurePt' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:627:139: style: Argument 'cfgWeightPtId' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:627:159: style: Argument 'cfgPurityId' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:678:83: style: Argument 'centFT0M' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:698:32: style: Argument 'cfgCorrection' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:698:53: style: Argument 'centFT0M' shadows outer member [shadowMember]
```

#### `PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:919:28: style: Argument 'col' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1029:111: style: Argument 'recoAnalysis' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1120:45: style: Argument 'col' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1181:24: style: Local variable 'col' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1273:24: style: Local variable 'col' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1281:15: style: Local variable 'nP' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1282:15: style: Local variable 'nM' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1283:15: style: Local variable 'nCh' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1284:15: style: Local variable 'nT' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1285:15: style: Local variable 'nPr' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1286:15: style: Local variable 'nAPr' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1287:15: style: Local variable 'nKa' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1288:15: style: Local variable 'nAKa' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1289:15: style: Local variable 'nPi' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1290:15: style: Local variable 'nAPi' shadows outer variable [shadowVariable]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1419:22: style: Local variable 'col' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:1530:22: style: Local variable 'col' shadows outer member [shadowMember]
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
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:1651:44: style: Condition 'DataMode::kMcMcParticle==DataMode::kMcMcParticle' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:1656:51: style: Condition 'DataMode::kMcMcParticle==DataMode::kMcMcParticle' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:1679:35: style: Condition 'doUsingMcParticleMomentum' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:1656:91: style: Condition 'DataMode::kMcTrack==DataMode::kMcTrack' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:1532:44: style: Condition 'DataMode::kMcMcParticle==DataMode::kMcMcParticle' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:1457:55: style: Condition 'isPid < ParticleSpeciesAll :: kAll , chargeSpecies >()' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/partNumFluc.cxx:436:42: style: struct member 'HolderCcdb::NDimensionsEfficiency' is never used. [unusedStructMember]
```

#### `PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1978:17: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:2072:26: style: Condition 'isp==kPrAllIdx' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:2095:26: style: Condition 'isp==kPrAllIdx' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:2118:26: style: Condition 'isp==kPrAllIdx' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:2912:26: style: Condition 'isp==kPrAllIdx' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:3610:26: style: Condition 'isp==kPrAllIdx' is always true [knownConditionTrueFalse]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:672:89: style: Argument 'cfgEff' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1505:17: style: Local variable 'pdg' shadows outer member [shadowMember]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1509:12: style: Variable 'isSpecies' can be declared as const array [constVariable]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1779:12: style: Variable 'isSpecies' can be declared as const array [constVariable]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1884:12: style: Variable 'isSpecies' can be declared as const array [constVariable]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:1936:12: style: Variable 'isSpecies' can be declared as const array [constVariable]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:2257:12: style: Variable 'isSpecies' can be declared as const array [constVariable]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:2307:12: style: Variable 'isSpecies' can be declared as const array [constVariable]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:3164:12: style: Variable 'isSpecies' can be declared as const array [constVariable]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:3378:12: style: Variable 'isSpecies' can be declared as const array [constVariable]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:97:26: style: struct member 'RadialFlowDecorr::KEtaAxisMin' is never used. [unusedStructMember]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:98:26: style: struct member 'RadialFlowDecorr::KEtaAxisMax' is never used. [unusedStructMember]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:100:26: style: struct member 'RadialFlowDecorr::KPtResMax' is never used. [unusedStructMember]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:102:26: style: struct member 'RadialFlowDecorr::KEtaResMax' is never used. [unusedStructMember]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:106:26: style: struct member 'RadialFlowDecorr::KVzResMax' is never used. [unusedStructMember]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:109:24: style: struct member 'RadialFlowDecorr::KNbinsDca' is never used. [unusedStructMember]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:110:26: style: struct member 'RadialFlowDecorr::KDcaMax' is never used. [unusedStructMember]
```

#### `PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:240:24: warning: Member variable 'V0ptHadPiKaProt::tofNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:241:24: warning: Member variable 'V0ptHadPiKaProt::itsNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:242:24: warning: Member variable 'V0ptHadPiKaProt::tpcNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx`

```text
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:250:24: warning: Member variable 'HadNucleiFemto::mBBparamsDe' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:257:7: warning: Member variable 'HadNucleiFemto::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:258:9: warning: Member variable 'HadNucleiFemto::mDbz' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:251:20: style: struct member 'HadNucleiFemto::mRecoCollisionIDs' is never used. [unusedStructMember]
```

#### `PWGCF/Femto/Tasks/femtoPairEfficiency.cxx`

```text
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:326:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:327:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGCF/Femto3D/Core/femto3dPairTask.h`

```text
PWGCF/Femto3D/Core/femto3dPairTask.h:180:14: warning: Member variable 'FemtoPair::_magfield1' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:180:14: warning: Member variable 'FemtoPair::_magfield2' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:180:14: warning: Member variable 'FemtoPair::_PDG1' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:180:14: warning: Member variable 'FemtoPair::_PDG2' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:159:5: performance: Variable '_first' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGCF/Femto3D/Core/femto3dPairTask.h:160:5: performance: Variable '_second' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGCF/Femto3D/Core/femto3dPairTask.h:164:5: performance: Variable '_first' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGCF/Femto3D/Core/femto3dPairTask.h:165:5: performance: Variable '_second' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGCF/Femto3D/Core/femto3dPairTask.h:122:76: style: Parameter 'second4momentum' can be declared as reference to const [constParameterReference]
PWGCF/Femto3D/Core/femto3dPairTask.h:139:79: style: Parameter 'second4momentum' can be declared as reference to const [constParameterReference]
```

#### `PWGCF/Femto3D/Tasks/femto3dPairTask.cxx`

```text
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:125:8: warning: Member variable 'FemtoCorrelations::IsIdentical' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:261:17: style: Variable 'suffix' can be declared as const array [constVariable]
```

#### `PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx`

```text
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:109:8: warning: Member variable 'FemtoCorrelationsMC::IsIdentical' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoDream/Core/femtoDreamCascadeSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamCascadeSelection.h:245:26: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
```

#### `PWGCF/FemtoDream/Core/femtoDreamCollisionSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamCollisionSelection.h:396:74: performance: Function parameter 'flat' should be passed by const reference. [passedByValue]
PWGCF/FemtoDream/Core/femtoDreamCollisionSelection.h:421:84: performance: Function parameter 'qnBinSeparator' should be passed by const reference. [passedByValue]
```

#### `PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h`

```text
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:192:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:193:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:194:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:195:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
```

#### `PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h`

```text
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:781:3: warning: Member variable 'FemtoDreamDetaDphiStar::deltaPhiMax' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:782:3: warning: Member variable 'FemtoDreamDetaDphiStar::deltaEtaMax' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:783:3: warning: Member variable 'FemtoDreamDetaDphiStar::magfield' is not initialized. [uninitMemberVarPrivate]
```

#### `PWGCF/FemtoDream/Core/femtoDreamEventHisto.h`

```text
PWGCF/FemtoDream/Core/femtoDreamEventHisto.h:26:1: style: The class 'FemtoDreamEventHisto' does not declare a constructor although it has private member variables which likely require initialization. [noConstructor]
```

#### `PWGCF/FemtoDream/Core/femtoDreamObjectSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamObjectSelection.h:193:37: warning: Member variable 'FemtoDreamObjectSelection::mHistogramRegistry' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/Core/femtoDreamObjectSelection.h:194:37: warning: Member variable 'FemtoDreamObjectSelection::mQAHistogramRegistry' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoDream/Core/femtoDreamPairCleaner.h`

```text
PWGCF/FemtoDream/Core/femtoDreamPairCleaner.h:32:1: style: The class 'FemtoDreamPairCleaner' does not declare a constructor although it has private member variables which likely require initialization. [noConstructor]
PWGCF/FemtoDream/Core/femtoDreamPairCleaner.h:119:37: warning: Member variable 'FemtoDreamPairCleaner::mHistogramRegistry' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h`

```text
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:838:3: warning: Member variable 'FemtoDreamParticleHisto::mHistogramRegistry' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:60:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:103:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:211:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:343:128: performance: Concatenating the result of c_str() and a std::string is slow and redundant. [stlcstrConcat]
```

#### `PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h:74:3: warning: Member variable 'FemtoDreamTrackSelection::nITSclsMin' is not initialized in the constructor. [uninitMemberVar]
PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h:74:3: warning: Member variable 'FemtoDreamTrackSelection::nITSclsIbMin' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:121:7: warning: Member variable 'femtoDreamProducerReducedTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:122:9: warning: Member variable 'femtoDreamProducerReducedTask::mMagField' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:320:7: warning: Member variable 'femtoDreamProducerTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:321:9: warning: Member variable 'femtoDreamProducerTask::mMagField' has no initializer. [uninitMemberVarNoCtor]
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

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:407:7: warning: Member variable 'FemtoDreamProducerTaskReso::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:408:9: warning: Member variable 'FemtoDreamProducerTaskReso::mMagField' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:129:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:125:30: style: Unused variable: MatchedWorkflows [unusedVariable]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:100:9: warning: Member variable 'femtoDreamDebugCascade::massProton' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:101:9: warning: Member variable 'femtoDreamDebugCascade::massPion' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:102:9: warning: Member variable 'femtoDreamDebugCascade::massKaon' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:103:9: warning: Member variable 'femtoDreamDebugCascade::massLambda' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:104:9: warning: Member variable 'femtoDreamDebugCascade::massCompetingBach' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:96:9: warning: Member variable 'femtoDreamDebugV0::massProton' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:97:9: warning: Member variable 'femtoDreamDebugV0::massPion' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:280:13: warning: Member variable 'femtoDreamPairTaskTrackTrack::random' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:350:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx:278:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:223:13: warning: Member variable 'femtoDreamPairTaskV0V0::random' has no initializer. [uninitMemberVarNoCtor]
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

#### `PWGCF/FemtoDream/Tasks/femtodreamPairCascadeCascade.cxx`

```text
PWGCF/FemtoDream/Tasks/femtodreamPairCascadeCascade.cxx:212:29: style: struct member 'FemtoDreamPairCascadeCascade::kSignPlusMask' is never used. [unusedStructMember]
```

#### `PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h`

```text
PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h:360:32: performance: Function parameter 'choice' should be passed by const reference. [passedByValue]
PWGCF/FemtoDream/Utils/femtoDreamCutCulator.h:265:24: style: Unused variable: out [unusedVariable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:239:10: warning: Member variable 'FemtoUniverseAngularContainer::mPhiLow' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:240:10: warning: Member variable 'FemtoUniverseAngularContainer::mPhiHigh' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:241:10: warning: Member variable 'FemtoUniverseAngularContainer::deltaEta' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:242:10: warning: Member variable 'FemtoUniverseAngularContainer::deltaPhi' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:283:10: warning: Member variable 'FemtoUniverseContainer::mPhiLow' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:284:10: warning: Member variable 'FemtoUniverseContainer::mPhiHigh' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:285:10: warning: Member variable 'FemtoUniverseContainer::deltaEta' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:286:10: warning: Member variable 'FemtoUniverseContainer::deltaPhi' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:316:32: performance: Function parameter 'choice' should be passed by const reference. [passedByValue]
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:145:36: style: Variable 'pidValues' can be declared as reference to const [constVariableReference]
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:151:36: style: Variable 'pidNsigmaValues' can be declared as reference to const [constVariableReference]
PWGCF/FemtoUniverse/Core/FemtoUniverseCutculator.h:222:24: style: Unused variable: out [unusedVariable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:888:3: warning: Member variable 'FemtoUniverseDetaDphiStar::chosenRadii' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:889:3: warning: Member variable 'FemtoUniverseDetaDphiStar::cutDeltaPhiStarMax' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:890:3: warning: Member variable 'FemtoUniverseDetaDphiStar::cutDeltaPhiStarMin' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:891:3: warning: Member variable 'FemtoUniverseDetaDphiStar::cutDeltaEtaMax' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:892:3: warning: Member variable 'FemtoUniverseDetaDphiStar::cutDeltaEtaMin' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:904:3: warning: Member variable 'FemtoUniverseDetaDphiStar::magfield' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:906:3: warning: Member variable 'FemtoUniverseDetaDphiStar::cutPhiInvMassLow' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:907:3: warning: Member variable 'FemtoUniverseDetaDphiStar::cutPhiInvMassHigh' is not initialized. [uninitMemberVarPrivate]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseEventHisto.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseEventHisto.h:27:1: style: The class 'FemtoUniverseEventHisto' does not declare a constructor although it has private member variables which likely require initialization. [noConstructor]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h:195:37: warning: Member variable 'FemtoUniverseObjectSelection::mHistogramRegistry' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h:104:16: style: Variable 'sel' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:187:10: warning: Member variable 'FemtoUniversePairAngularWithCentMultKt::kPhiLow' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:188:10: warning: Member variable 'FemtoUniversePairAngularWithCentMultKt::kPhiHigh' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:189:10: warning: Member variable 'FemtoUniversePairAngularWithCentMultKt::deltaEta' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:190:10: warning: Member variable 'FemtoUniversePairAngularWithCentMultKt::deltaPhi' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:67:18: style: Local variable 'i' shadows outer variable [shadowVariable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h:35:1: style: The class 'FemtoUniversePairCleaner' does not declare a constructor although it has private member variables which likely require initialization. [noConstructor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h:189:33: warning: Member variable 'FemtoUniversePairCleaner::mHistogramRegistry' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:409:9: warning: Member variable 'PairSHCentMultKt::fbinctn' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:410:9: warning: Member variable 'PairSHCentMultKt::fbinctd' has no initializer. [uninitMemberVarNoCtor]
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
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:577:3: warning: Member variable 'FemtoUniverseParticleHisto::mHistogramRegistry' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:60:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:77:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:152:17: performance: Assigning the result of c_str() to a std::string is slow and redundant. [stlcstrAssignment]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:512:17: style: Unused variable: tempFitVarName [unusedVariable]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:566:17: style: Unused variable: tempFitVarName [unusedVariable]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:62:1: style: The class 'FemtoUniverseSHContainer' does not declare a constructor although it has private member variables which likely require initialization. [noConstructor]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:255:9: warning: Member variable 'FemtoUniverseSHContainer::fbinctn' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:256:9: warning: Member variable 'FemtoUniverseSHContainer::fbinctd' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:38:1: style: The class 'FemtoUniverseSoftPionRemoval' does not declare a constructor although it has private member variables which likely require initialization. [noConstructor]
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:120:33: warning: Member variable 'FemtoUniverseSoftPionRemoval::mHistogramRegistry' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:90:12: style: Local variable 'isSoftPion' shadows outer function [shadowFunction]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:77:3: warning: Member variable 'FemtoUniverseTrackSelection::nTPCsFracMaxSel' is not initialized in the constructor. [uninitMemberVar]
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:77:3: warning: Member variable 'FemtoUniverseTrackSelection::nITSclsMin' is not initialized in the constructor. [uninitMemberVar]
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:77:3: warning: Member variable 'FemtoUniverseTrackSelection::nITSclsIbMin' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/FemtoUniverse/Core/femtoUtils.h`

```text
PWGCF/FemtoUniverse/Core/femtoUtils.h:64:39: performance: Function parameter 'vNsigma' should be passed by const reference. [passedByValue]
PWGCF/FemtoUniverse/Core/femtoUtils.h:88:43: performance: Function parameter 'vNsigma' should be passed by const reference. [passedByValue]
PWGCF/FemtoUniverse/Core/femtoUtils.h:46:108: warning: Either the condition 'it==vNsigma.end()' is redundant or there is possible dereference of an invalid iterator: it. [derefInvalidIteratorRedundantCheck]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx:79:7: warning: Member variable 'FemtoUniverseProducerMCTruthTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx:80:9: warning: Member variable 'FemtoUniverseProducerMCTruthTask::mMagField' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:125:7: warning: Member variable 'femtoUniverseProducerReducedTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:126:9: warning: Member variable 'femtoUniverseProducerReducedTask::mMagField' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:587:9: warning: Member variable 'FemtoUniverseProducerTask::mMagField' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:433:20: style: Condition 'mom>=ConfPhiSelection.confMomKaonLF' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:2333:22: style: Unused variable: tmpIDtrack [unusedVariable]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:224:7: warning: Member variable 'femtoUniverseProducerTaskV0Only::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:225:9: warning: Member variable 'femtoUniverseProducerTaskV0Only::mMagField' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:344:21: style: Redundant condition: ConfIsRun3. '!ConfIsRun3 || (ConfIsRun3 && ConfIsMC)' is equivalent to '!ConfIsRun3 || ConfIsMC' [redundantCondition]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:99:7: warning: Member variable 'FemtoUniverseDebugTrack::vPIDPartOne' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyBase.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyBase.cxx:316:47: style: Condition 'partHasTof' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyBase.cxx:394:20: style: Condition 'mom>ConfKaonSelection.confMomKaonLF' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyBase.cxx:445:20: style: Condition 'mom>ConfBothTracks.confMomPion' is always true [knownConditionTrueFalse]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:227:7: warning: Member variable 'FemtoUniversePairTaskTrackD0::vPIDTrack' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:311:20: style: Condition 'mom>ConfTrack.minMomPidTpcTofProton' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:351:20: style: Condition 'mom>ConfTrack.minMomPidTpcTofKaon' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:392:20: style: Condition 'mom>ConfTrack.minMomPidTpcTofPion' is always true [knownConditionTrueFalse]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:168:7: warning: Member variable 'FemtoUniversePairTaskTrackNucleus::vPIDTrack' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:168:18: warning: Member variable 'FemtoUniversePairTaskTrackNucleus::vPIDNucleus' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:110:7: warning: Member variable 'FemtoUniversePairTaskTrackTrack::vPIDPartOne' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:110:20: warning: Member variable 'FemtoUniversePairTaskTrackTrack::vPIDPartTwo' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:151:7: warning: Member variable 'femtoUniversePairTaskTrackTrack3DMultKtExtended::vPIDPartOne' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:151:20: warning: Member variable 'femtoUniversePairTaskTrackTrack3DMultKtExtended::vPIDPartTwo' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:250:13: warning: Member variable 'femtoUniversePairTaskTrackTrack3DMultKtExtended::randgen' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:408:40: style: Condition 'cfgProcessKtMt3DCF' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:420:40: style: Condition 'cfgProcessKtMt3DCF' is always true [knownConditionTrueFalse]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:436:40: style: Condition 'cfgProcessKtMt3DCF' is always true [knownConditionTrueFalse]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx:153:7: warning: Member variable 'FemtoUniversePairTaskTrackTrackExtended::vPIDPartOne' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx:153:20: warning: Member variable 'FemtoUniversePairTaskTrackTrackExtended::vPIDPartTwo' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:144:7: warning: Member variable 'femtoUniversePairTaskTrackTrackMC::vPIDPartOne' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:144:20: warning: Member variable 'femtoUniversePairTaskTrackTrackMC::vPIDPartTwo' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:90:7: warning: Member variable 'FemtoUniversePairTaskTrackTrackMcTruth::vPIDPartOne' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:90:20: warning: Member variable 'FemtoUniversePairTaskTrackTrackMcTruth::vPIDPartTwo' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:90:7: style: struct member 'FemtoUniversePairTaskTrackTrackMcTruth::vPIDPartOne' is never used. [unusedStructMember]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:90:20: style: struct member 'FemtoUniversePairTaskTrackTrackMcTruth::vPIDPartTwo' is never used. [unusedStructMember]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:91:22: style: struct member 'FemtoUniversePairTaskTrackTrackMcTruth::kNsigma' is never used. [unusedStructMember]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:155:7: warning: Member variable 'FemtoUniversePairTaskTrackTrackMultKtExtended::vPIDPartOne' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:155:20: warning: Member variable 'FemtoUniversePairTaskTrackTrackMultKtExtended::vPIDPartTwo' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:260:13: warning: Member variable 'FemtoUniversePairTaskTrackTrackMultKtExtended::randgen' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:283:12: style: Variable 'nSigmaTPCRanges' can be declared as const array [constVariable]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:284:12: style: Variable 'nSigmaTOFRanges' can be declared as const array [constVariable]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:285:12: style: Variable 'momRanges' can be declared as const array [constVariable]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:234:7: warning: Member variable 'FemtoUniversePairTaskTrackTrackSpherHarMultKtExtended::vPIDPartOne' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:234:20: warning: Member variable 'FemtoUniversePairTaskTrackTrackSpherHarMultKtExtended::vPIDPartTwo' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:335:13: warning: Member variable 'FemtoUniversePairTaskTrackTrackSpherHarMultKtExtended::randgen' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:1405:27: style: Unused variable: f3d [unusedVariable]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtendedItsPid.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtendedItsPid.cxx:223:7: warning: Member variable 'FemtoUniversePairTaskTrackTrackSpherHarMultKtExtendedItsPid::vPIDPartOne' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtendedItsPid.cxx:223:20: warning: Member variable 'FemtoUniversePairTaskTrackTrackSpherHarMultKtExtendedItsPid::vPIDPartTwo' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtendedItsPid.cxx:324:13: warning: Member variable 'FemtoUniversePairTaskTrackTrackSpherHarMultKtExtendedItsPid::randgen' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:237:13: warning: Member variable 'FemtoUniversePairTaskTrackV0Extended::randgen' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:1404:11: style: Variable 'v0DaughPtLowTable' can be declared as const array [constVariable]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:1405:11: style: Variable 'v0DaughPtHighTable' can be declared as const array [constVariable]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:1474:11: style: Variable 'v0DaughPtLowTable' can be declared as const array [constVariable]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:1475:11: style: Variable 'v0DaughPtHighTable' can be declared as const array [constVariable]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:1650:11: style: Variable 'v0DaughPtLowTable' can be declared as const array [constVariable]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:1651:11: style: Variable 'v0DaughPtHighTable' can be declared as const array [constVariable]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:239:91: style: Argument 'partsOne' shadows outer member [shadowMember]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:239:116: style: Argument 'partsTwo' shadows outer member [shadowMember]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:382:94: style: Argument 'partsOne' shadows outer member [shadowMember]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:382:119: style: Argument 'partsTwo' shadows outer member [shadowMember]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldContainer.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:190:10: warning: Member variable 'FemtoWorldContainer::mPhiLow' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:191:10: warning: Member variable 'FemtoWorldContainer::mPhiHigh' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:169:3: warning: Member variable 'FemtoWorldDetaDphiStar::deltaPhiMax' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:170:3: warning: Member variable 'FemtoWorldDetaDphiStar::deltaEtaMax' is not initialized. [uninitMemberVarPrivate]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:171:3: warning: Member variable 'FemtoWorldDetaDphiStar::magfield' is not initialized. [uninitMemberVarPrivate]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldEventHisto.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldEventHisto.h:27:1: style: The class 'FemtoWorldEventHisto' does not declare a constructor although it has private member variables which likely require initialization. [noConstructor]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:191:37: warning: Member variable 'FemtoWorldObjectSelection::mHistogramRegistry' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPairCleaner.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPairCleaner.h:35:1: style: The class 'FemtoWorldPairCleaner' does not declare a constructor although it has private member variables which likely require initialization. [noConstructor]
PWGCF/FemtoWorld/Core/FemtoWorldPairCleaner.h:93:37: warning: Member variable 'FemtoWorldPairCleaner::mHistogramRegistry' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldParticleHisto.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldParticleHisto.h:39:1: style: The class 'FemtoWorldParticleHisto' does not declare a constructor although it has private member variables which likely require initialization. [noConstructor]
PWGCF/FemtoWorld/Core/FemtoWorldParticleHisto.h:165:37: warning: Member variable 'FemtoWorldParticleHisto::mHistogramRegistry' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h:556:41: style: Expression is always false because 'else if' condition matches previous condition at line 551. [multiCondition]
PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h:558:48: style: Expression is always false because 'else if' condition matches previous condition at line 553. [multiCondition]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:177:10: warning: Member variable 'FemtoWorldPionContainer::mPhiLow' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:178:10: warning: Member variable 'FemtoWorldPionContainer::mPhiHigh' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:75:3: warning: Member variable 'FemtoWorldTrackSelection::nITSclsMin' is not initialized in the constructor. [uninitMemberVar]
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:75:3: warning: Member variable 'FemtoWorldTrackSelection::nITSclsIbMin' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:98:7: warning: Member variable 'femtoWorldProducerReducedTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:99:9: warning: Member variable 'femtoWorldProducerReducedTask::mMagField' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:125:19: warning: Member variable 'femtoWorldProducerTask::o2PhysicsTrackSelection' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:240:7: warning: Member variable 'femtoWorldProducerTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:241:9: warning: Member variable 'femtoWorldProducerTask::mMagField' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:139:7: warning: Member variable 'femtoWorldProducerTaskV0Only::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:140:9: warning: Member variable 'femtoWorldProducerTaskV0Only::mMagField' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:159:55: style: Same expression on both sides of '||'. [duplicateExpression]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:159:125: style: Same expression on both sides of '||'. [duplicateExpression]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:160:55: style: Same expression on both sides of '||'. [duplicateExpression]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:160:129: style: Same expression on both sides of '||'. [duplicateExpression]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:181:81: style: Unused variable: trackHistSpec [unusedVariable]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:317:61: style: Parameter 'parts' can be declared as reference to const. However it seems that 'processSameEvent' is a callback function, if 'parts' is declared with const you might also need to cast function pointer(s). [constParameterCallback]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:364:62: style: Parameter 'parts' can be declared as reference to const. However it seems that 'processMixedEvent' is a callback function, if 'parts' is declared with const you might also need to cast function pointer(s). [constParameterCallback]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:213:9: style: Condition 'fNsigmaTPCTOF' is always true [knownConditionTrueFalse]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:233:22: style: Condition 'mom>=0.4' is always true [knownConditionTrueFalse]
```

#### `PWGCF/Flow/TableProducer/zdcQVectors.cxx`

```text
PWGCF/Flow/TableProducer/zdcQVectors.cxx:854:11: style: Condition 'isZNAhit' is always true [knownConditionTrueFalse]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:371:13: style: Local variable 'totalTowers' shadows outer variable [shadowVariable]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:387:11: style: Local variable 'ccdb' shadows outer member [shadowMember]
```

#### `PWGCF/Flow/Tasks/flowAnalysisGF.cxx`

```text
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:153:10: warning: Member variable 'flowAnalysisGF::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:386:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:388:102: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:395:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:563:16: style: Variable 'track' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/Flow/Tasks/flowEsePHe3.cxx`

```text
PWGCF/Flow/Tasks/flowEsePHe3.cxx:414:11: warning: Member variable 'FlowEsePHe3::poiTar' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:415:11: warning: Member variable 'FlowEsePHe3::poiRef' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:416:7: warning: Member variable 'FlowEsePHe3::detId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:417:7: warning: Member variable 'FlowEsePHe3::refAId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:418:7: warning: Member variable 'FlowEsePHe3::refBId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:419:7: warning: Member variable 'FlowEsePHe3::detInd' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:420:7: warning: Member variable 'FlowEsePHe3::refAInd' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:421:7: warning: Member variable 'FlowEsePHe3::refBInd' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:1099:51: style: Same expression on both sides of '-'. [duplicateExpression]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:1100:53: style: Same expression on both sides of '-'. [duplicateExpression]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:1101:53: style: Same expression on both sides of '-'. [duplicateExpression]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:118:9: style: struct member 'ESECandidate::q2Tar' is never used. [unusedStructMember]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:119:9: style: struct member 'ESECandidate::q2Ref' is never used. [unusedStructMember]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:120:9: style: struct member 'ESECandidate::q2FT0C' is never used. [unusedStructMember]
```

#### `PWGCF/Flow/Tasks/flowEseTask.cxx`

```text
PWGCF/Flow/Tasks/flowEseTask.cxx:182:7: warning: Member variable 'FlowEseTask::detId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:183:7: warning: Member variable 'FlowEseTask::refAId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:184:7: warning: Member variable 'FlowEseTask::refBId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:186:7: warning: Member variable 'FlowEseTask::qvecDetInd' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:187:7: warning: Member variable 'FlowEseTask::qvecRefAInd' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:188:7: warning: Member variable 'FlowEseTask::qvecRefBInd' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:190:9: warning: Member variable 'FlowEseTask::centrality' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:192:10: warning: Member variable 'FlowEseTask::angle' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:193:10: warning: Member variable 'FlowEseTask::psi' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:194:10: warning: Member variable 'FlowEseTask::relphi' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowEseTask.cxx:600:16: style: Expression is always true because 'else if' condition is opposite to previous condition at line 595. [multiCondition]
```

#### `PWGCF/Flow/Tasks/flowFlucGfwPp.cxx`

```text
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:245:5: warning: Member variable 'FlowFlucGfwPp::cfg' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:303:10: warning: Member variable 'FlowFlucGfwPp::fSecondAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:305:30: warning: Member variable 'FlowFlucGfwPp::firstRunOfCurrentFill' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:243:17: warning: Member variable 'Config::mAcceptance' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:689:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:1061:74: performance: Function parameter 'flat' should be passed by const reference. [passedByValue]
PWGCF/Flow/Tasks/flowFlucGfwPp.cxx:1086:77: performance: Function parameter 'qnBinSprt' should be passed by const reference. [passedByValue]
```

#### `PWGCF/Flow/Tasks/flowGfwEse.cxx`

```text
PWGCF/Flow/Tasks/flowGfwEse.cxx:181:5: warning: Member variable 'FlowGfwEse::cfg' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwEse.cxx:241:10: warning: Member variable 'FlowGfwEse::fSecondAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwEse.cxx:243:30: warning: Member variable 'FlowGfwEse::firstRunOfCurrentFill' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwEse.cxx:248:9: warning: Member variable 'FlowGfwEse::hFindPtBin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwEse.cxx:249:8: warning: Member variable 'FlowGfwEse::funcV2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwEse.cxx:250:8: warning: Member variable 'FlowGfwEse::funcV3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwEse.cxx:251:8: warning: Member variable 'FlowGfwEse::funcV4' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwEse.cxx:179:17: warning: Member variable 'Config::mAcceptance' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwEse.cxx:615:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowGfwEse.cxx:1041:69: performance: Function parameter 'densitycorrections' should be passed by const reference. [passedByValue]
```

#### `PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx`

```text
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:274:52: style: struct member 'FlowGfwOmegaXi::th3sList' is never used. [unusedStructMember]
```

#### `PWGCF/Flow/Tasks/flowGfwTask.cxx`

```text
PWGCF/Flow/Tasks/flowGfwTask.cxx:162:10: warning: Member variable 'FlowGfwTask::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowGfwTask.cxx:814:11: style: Condition 'cfgEvSelkIsGoodITSLayersAll' is always true [knownConditionTrueFalse]
PWGCF/Flow/Tasks/flowGfwTask.cxx:711:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowGfwTask.cxx:720:93: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowGfwTask.cxx:728:98: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowGfwTask.cxx:1351:24: style: Local variable 'collision' shadows outer variable [shadowVariable]
```

#### `PWGCF/Flow/Tasks/flowMc.cxx`

```text
PWGCF/Flow/Tasks/flowMc.cxx:168:9: warning: Member variable 'FlowMc::hFindPtBin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowMc.cxx:169:8: warning: Member variable 'FlowMc::funcV2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowMc.cxx:170:8: warning: Member variable 'FlowMc::funcV3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowMc.cxx:171:8: warning: Member variable 'FlowMc::funcV4' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowMc.cxx:188:10: warning: Member variable 'FlowMc::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowMc.cxx:198:8: warning: Member variable 'FlowMc::gCurrentHadronicRate' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowMc.cxx:797:30: style: Redundant condition: cfgRequireTOF. '!cfgRequireTOF || (cfgRequireTOF && validTOFTrack)' is equivalent to '!cfgRequireTOF || validTOFTrack' [redundantCondition]
PWGCF/Flow/Tasks/flowMc.cxx:380:95: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowMc.cxx:389:95: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowMc.cxx:449:97: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/Flow/Tasks/flowPbpbPikp.cxx`

```text
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:163:10: warning: Member variable 'FlowPbpbPikp::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:214:9: warning: Member variable 'FlowPbpbPikp::hFindPtBin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:215:8: warning: Member variable 'FlowPbpbPikp::funcV2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:216:8: warning: Member variable 'FlowPbpbPikp::funcV3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:217:8: warning: Member variable 'FlowPbpbPikp::funcV4' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:676:95: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:678:104: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:682:94: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:684:103: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:688:94: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:690:103: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:694:94: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:696:103: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:700:94: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:702:103: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/Flow/Tasks/flowPidCme.cxx`

```text
PWGCF/Flow/Tasks/flowPidCme.cxx:2065:16: warning: Member variable 'FlowPidCme::mult1' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPidCme.cxx:2065:23: warning: Member variable 'FlowPidCme::mult2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPidCme.cxx:2065:30: warning: Member variable 'FlowPidCme::mult3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPidCme.cxx:2066:7: warning: Member variable 'FlowPidCme::detId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPidCme.cxx:2067:7: warning: Member variable 'FlowPidCme::refAId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPidCme.cxx:2068:7: warning: Member variable 'FlowPidCme::refBId' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/Flow/Tasks/flowPtEfficiency.cxx`

```text
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:150:10: warning: Member variable 'FlowPtEfficiency::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:463:17: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:534:17: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:328:97: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:345:95: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:362:95: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:371:95: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/Flow/Tasks/flowQa.cxx`

```text
PWGCF/Flow/Tasks/flowQa.cxx:150:10: warning: Member variable 'FlowQa::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowQa.cxx:177:8: warning: Member variable 'FlowQa::gCurrentHadronicRate' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowQa.cxx:180:9: warning: Member variable 'FlowQa::hFindPtBin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowQa.cxx:181:8: warning: Member variable 'FlowQa::funcV2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowQa.cxx:182:8: warning: Member variable 'FlowQa::funcV3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowQa.cxx:183:8: warning: Member variable 'FlowQa::funcV4' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowQa.cxx:787:11: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowQa.cxx:451:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowQa.cxx:460:98: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowQa.cxx:466:78: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowQa.cxx:466:109: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowQa.cxx:473:91: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/Flow/Tasks/flowRunbyRun.cxx`

```text
PWGCF/Flow/Tasks/flowRunbyRun.cxx:150:10: warning: Member variable 'FlowRunbyRun::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:200:8: warning: Member variable 'FlowRunbyRun::gCurrentHadronicRate' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:601:11: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:333:91: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:342:98: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:348:78: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:348:109: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:355:91: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/Flow/Tasks/flowSP.cxx`

```text
PWGCF/Flow/Tasks/flowSP.cxx:1145:39: style: Local variable 'Time' shadows outer member [shadowMember]
PWGCF/Flow/Tasks/flowSP.cxx:1264:39: style: Local variable 'Time' shadows outer member [shadowMember]
PWGCF/Flow/Tasks/flowSP.cxx:1306:39: style: Local variable 'Time' shadows outer member [shadowMember]
PWGCF/Flow/Tasks/flowSP.cxx:1343:39: style: Local variable 'Time' shadows outer member [shadowMember]
```

#### `PWGCF/Flow/Tasks/flowTask.cxx`

```text
PWGCF/Flow/Tasks/flowTask.cxx:290:10: warning: Member variable 'FlowTask::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowTask.cxx:327:8: warning: Member variable 'FlowTask::gCurrentHadronicRate' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowTask.cxx:332:9: warning: Member variable 'FlowTask::hFindPtBin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowTask.cxx:333:8: warning: Member variable 'FlowTask::funcV2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowTask.cxx:334:8: warning: Member variable 'FlowTask::funcV3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowTask.cxx:335:8: warning: Member variable 'FlowTask::funcV4' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/flowTask.cxx:1482:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowTask.cxx:1485:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowTask.cxx:1573:11: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/Flow/Tasks/flowTask.cxx:913:101: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowTask.cxx:922:101: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowTask.cxx:929:107: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowTask.cxx:936:111: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowTask.cxx:944:114: style: C-style pointer casting [cstyleCast]
PWGCF/Flow/Tasks/flowTask.cxx:951:116: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/Flow/Tasks/pidFlowPtCorr.cxx`

```text
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:336:9: warning: Member variable 'PidFlowPtCorr::hFindPtBin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:337:8: warning: Member variable 'PidFlowPtCorr::funcV2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:338:8: warning: Member variable 'PidFlowPtCorr::funcV3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:339:8: warning: Member variable 'PidFlowPtCorr::funcV4' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1397:37: style: Same expression on both sides of '-'. [duplicateExpression]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:1426:37: style: Same expression on both sides of '-'. [duplicateExpression]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:80:32: style: struct member 'PidFlowPtCorr::NSpecies' is never used. [unusedStructMember]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:286:52: style: struct member 'PidFlowPtCorr::th1sList' is never used. [unusedStructMember]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:287:52: style: struct member 'PidFlowPtCorr::th3sList' is never used. [unusedStructMember]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:346:5: style: struct member 'PidFlowPtCorr::debugHist' is never used. [unusedStructMember]
```

#### `PWGCF/Flow/Tasks/resonancesGfwFlow.cxx`

```text
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:258:24: warning: Member variable 'ResonancesGfwFlow::tofNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:259:24: warning: Member variable 'ResonancesGfwFlow::itsNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:260:24: warning: Member variable 'ResonancesGfwFlow::tpcNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:265:10: warning: Member variable 'ResonancesGfwFlow::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:266:10: warning: Member variable 'ResonancesGfwFlow::fPhiMassAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:267:10: warning: Member variable 'ResonancesGfwFlow::fK0MassAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:268:10: warning: Member variable 'ResonancesGfwFlow::fLambdaMassAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:276:9: warning: Member variable 'ResonancesGfwFlow::hFindPtBin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:277:8: warning: Member variable 'ResonancesGfwFlow::funcV2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:278:8: warning: Member variable 'ResonancesGfwFlow::funcV3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:279:8: warning: Member variable 'ResonancesGfwFlow::funcV4' has no initializer. [uninitMemberVarNoCtor]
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

#### `PWGCF/GenericFramework/Core/FlowContainer.cxx`

```text
PWGCF/GenericFramework/Core/FlowContainer.cxx:250:10: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
PWGCF/GenericFramework/Core/FlowContainer.cxx:258:19: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
PWGCF/GenericFramework/Core/FlowContainer.cxx:1201:3: style: Statements following 'return' will never be executed. [unreachableCode]
PWGCF/GenericFramework/Core/FlowContainer.cxx:1201:7: style: Local variable 'fPtRebin' shadows outer member [shadowMember]
PWGCF/GenericFramework/Core/FlowContainer.cxx:189:11: style: Variable 'sumw2Targ' can be declared as pointer to const [constVariablePointer]
PWGCF/GenericFramework/Core/FlowContainer.cxx:191:11: style: Variable 'binsw2Targ' can be declared as pointer to const [constVariablePointer]
```

#### `PWGCF/GenericFramework/Core/FlowPtContainer.cxx`

```text
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:161:12: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:164:12: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:174:17: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:251:12: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:254:12: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:264:17: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:339:12: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:342:12: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:352:17: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:459:14: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:465:12: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:530:14: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:536:12: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:600:14: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:606:12: style: Local variable 'm' shadows outer argument [shadowArgument]
PWGCF/GenericFramework/Core/FlowPtContainer.cxx:1908:108: style: Argument 'subevents' shadows outer member [shadowMember]
```

#### `PWGCF/GenericFramework/Core/GFW.cxx`

```text
PWGCF/GenericFramework/Core/GFW.cxx:179:32: style: Condition 's_index(config," (")>-1' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFW.cxx:182:32: style: Condition 's_index(config,"  ")>-1' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFW.cxx:205:19: style: Condition 's_contains(ts,"(")' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFW.cxx:206:11: style: Condition '!s_contains(ts,")")' is always false [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFW.cxx:227:34: style: Assigned value 's_contains(ts2,"|")' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFW.cxx:228:11: style: Condition 'isOverlap' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFW.cxx:360:35: style: Return value 's_index(instr,pattern)>-1' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFW.cxx:365:12: style: Condition 'lpos<0' is always false [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFW.cxx:385:12: style: Condition 'lpos<0' is always false [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFW.cxx:34:28: performance: Function parameter 'refName' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFW.cxx:59:28: performance: Function parameter 'refName' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFW.cxx:59:49: performance: Function parameter 'lNparVec' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFW.cxx:66:28: performance: Function parameter 'refName' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFW.cxx:73:28: performance: Function parameter 'refName' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFW.cxx:172:64: performance: Function parameter 'head' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFW.cxx:346:34: performance: Function parameter 'refName' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFW.cxx:354:26: style: Parameter 'instr' can be declared as reference to const [constParameterReference]
PWGCF/GenericFramework/Core/GFW.cxx:184:15: style: Unused variable: regs [unusedVariable]
PWGCF/GenericFramework/Core/GFW.cxx:185:15: style: Unused variable: hars [unusedVariable]
```

#### `PWGCF/GenericFramework/Core/GFW.h`

```text
PWGCF/GenericFramework/Core/GFW.h:31:9: warning: Member variable 'Region::Nhar' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Core/GFW.h:31:15: warning: Member variable 'Region::NpT' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Core/GFW.h:74:25: performance: Function parameter 'inreg' should be passed by const reference. [passedByValue]
```

#### `PWGCF/GenericFramework/Core/GFWConfig.h`

```text
PWGCF/GenericFramework/Core/GFWConfig.h:56:3: style: Class 'GFWBinningCuts' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/GenericFramework/Core/GFWConfig.h:147:3: style: Class 'GFWRegions' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/GenericFramework/Core/GFWConfig.h:192:3: style: Class 'GFWCorrConfigs' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGCF/GenericFramework/Core/GFWCumulant.cxx`

```text
PWGCF/GenericFramework/Core/GFWCumulant.cxx:99:71: performance: Function parameter 'PowVec' should be passed by const reference. [passedByValue]
```

#### `PWGCF/GenericFramework/Core/GFWPowerArray.cxx`

```text
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:34:38: performance: Function parameter 'hars' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:40:42: performance: Function parameter 'hars' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:57:68: performance: Function parameter 'hars' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:75:52: performance: Function parameter 'inHarmonics' should be passed by const reference. [passedByValue]
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:80:15: performance: Range variable 'singleSet' should be declared as const reference. [iterateByValue]
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:87:15: performance: Range variable 'singleSet' should be declared as const reference. [iterateByValue]
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:110:15: performance: Range variable 'inSet' should be declared as const reference. [iterateByValue]
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:50:14: style: Variable 'val' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/GenericFramework/Core/GFWWeights.cxx`

```text
PWGCF/GenericFramework/Core/GFWWeights.cxx:232:7: style: Condition 'IntegrateOverCentAndPt' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFWWeights.cxx:286:7: style: Condition 'IntegrateOverCentrality' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Core/GFWWeights.cxx:305:10: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
PWGCF/GenericFramework/Core/GFWWeights.cxx:329:19: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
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

#### `PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:287:24: warning: Member variable 'FlowGenericFramework::tofNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:288:24: warning: Member variable 'FlowGenericFramework::itsNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:289:24: warning: Member variable 'FlowGenericFramework::tpcNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:462:10: warning: Member variable 'FlowGenericFramework::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:468:9: warning: Member variable 'FlowGenericFramework::hFindPtBin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:469:8: warning: Member variable 'FlowGenericFramework::funcV2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:470:8: warning: Member variable 'FlowGenericFramework::funcV3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:471:8: warning: Member variable 'FlowGenericFramework::funcV4' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:599:70: style: Condition 'cfgUseNch' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:1058:111: style: C-style pointer casting [cstyleCast]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:2273:109: performance: Function parameter 'densitycorrections' should be passed by const reference. [passedByValue]
```

#### `PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:195:5: warning: Member variable 'FlowGfwLightIons::cfg' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:263:10: warning: Member variable 'FlowGfwLightIons::fSecondAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:265:30: warning: Member variable 'FlowGfwLightIons::firstRunOfCurrentFill' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:270:9: warning: Member variable 'FlowGfwLightIons::hFindPtBin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:271:8: warning: Member variable 'FlowGfwLightIons::funcV2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:272:8: warning: Member variable 'FlowGfwLightIons::funcV3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:273:8: warning: Member variable 'FlowGfwLightIons::funcV4' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:193:17: warning: Member variable 'Config::mAcceptance' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:397:58: style: Condition 'cfgUseNch' is always true [knownConditionTrueFalse]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:664:91: style: C-style pointer casting [cstyleCast]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:1162:69: performance: Function parameter 'densitycorrections' should be passed by const reference. [passedByValue]
```

#### `PWGCF/GenericFramework/Tasks/flowGfwV02.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:202:5: warning: Member variable 'FlowGfwV02::cfg' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:200:17: warning: Member variable 'Config::mAcceptance' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:252:26: warning: Member variable 'PIDState::tofNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:253:26: warning: Member variable 'PIDState::itsNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:254:26: warning: Member variable 'PIDState::tpcNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:613:91: style: C-style pointer casting [cstyleCast]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:623:113: style: C-style pointer casting [cstyleCast]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:265:24: style: struct member 'FlowGfwV02::fMultGlobalV0ACutLow' is never used. [unusedStructMember]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:266:24: style: struct member 'FlowGfwV02::fMultGlobalV0ACutHigh' is never used. [unusedStructMember]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:267:24: style: struct member 'FlowGfwV02::fMultGlobalT0ACutLow' is never used. [unusedStructMember]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:268:24: style: struct member 'FlowGfwV02::fMultGlobalT0ACutHigh' is never used. [unusedStructMember]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:869:12: style: struct member 'XAxis::time' is never used. [unusedStructMember]
```

#### `PWGCF/JCorran/Core/FlowJSPCAnalysis.h`

```text
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:39:3: warning: Member variable 'FlowJSPCAnalysis::qvecs' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:39:3: warning: Member variable 'FlowJSPCAnalysis::fHarmosArray' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:39:3: warning: Member variable 'FlowJSPCAnalysis::fCorrelDenoms' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:70:35: style: Parameter 'harmo' can be declared as const array [constParameter]
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:76:27: style: Parameter 'harmo' can be declared as const array [constParameter]
```

#### `PWGCF/JCorran/Core/FlowJSPCObservables.h`

```text
PWGCF/JCorran/Core/FlowJSPCObservables.h:41:13: style: Variable 'harmonicArray01' can be declared as const array [constVariable]
PWGCF/JCorran/Core/FlowJSPCObservables.h:59:13: style: Variable 'harmonicArray02' can be declared as const array [constVariable]
PWGCF/JCorran/Core/FlowJSPCObservables.h:76:13: style: Variable 'harmonicArray03' can be declared as const array [constVariable]
PWGCF/JCorran/Core/FlowJSPCObservables.h:93:13: style: Variable 'harmonicArray04' can be declared as const array [constVariable]
```

#### `PWGCF/JCorran/Core/JEPFlowAnalysis.h`

```text
PWGCF/JCorran/Core/JEPFlowAnalysis.h:30:3: warning: Member variable 'JEPFlowAnalysis::mHistRegistry' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/JCorran/Core/JFFlucAnalysis.cxx`

```text
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:24:17: warning: Member variable 'JFFlucAnalysis::ph1' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:24:17: warning: Member variable 'JFFlucAnalysis::pht' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:24:17: warning: Member variable 'JFFlucAnalysis::phs' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:38:17: warning: Member variable 'JFFlucAnalysis::ph1' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:38:17: warning: Member variable 'JFFlucAnalysis::pht' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:38:17: warning: Member variable 'JFFlucAnalysis::phs' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx`

```text
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:90:7: warning: Member variable 'jEPDzeroFlowAnalysis::DetId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:91:7: warning: Member variable 'jEPDzeroFlowAnalysis::RefAId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:92:7: warning: Member variable 'jEPDzeroFlowAnalysis::RefBId' has no initializer. [uninitMemberVarNoCtor]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:94:9: warning: Member variable 'jEPDzeroFlowAnalysis::centrality' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx`

```text
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:275:25: warning: Member variable 'jflucAnalysisTask::pcf' has no initializer. [uninitMemberVarNoCtor]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:276:25: warning: Member variable 'jflucAnalysisTask::pcf2Prong' has no initializer. [uninitMemberVarNoCtor]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:54:14: warning: Struct 'jflucAnalysisTask' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:54:14: warning: Struct 'jflucAnalysisTask' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx`

```text
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:87:14: warning: Struct 'JflucWeightsLoader' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:87:14: warning: Struct 'JflucWeightsLoader' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h`

```text
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:168:7: warning: Member variable 'QualityAssurance::fQACorrelationsVsHistogramsMinMaxHarmonic' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:176:7: warning: Member variable 'QualityAssurance::fQACorrelationsVsInteractionRateVsProfilesMinMaxHarmonic' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:431:10: warning: Member variable 'EtaSeparations::fEtaSeparationsList' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:432:13: warning: Member variable 'EtaSeparations::fEtaSeparationsFlagsPro' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:433:8: warning: Member variable 'EtaSeparations::fCalculateEtaSeparations' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:438:13: warning: Member variable 'EtaSeparations::fEtaSeparationsPro' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h`

```text
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:2065:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:3733:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:13390:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14500:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:19890:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:20036:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:1223:18: warning: Either the condition '!oa' is redundant or there is possible null pointer dereference: oa. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:1428:58: warning: Either the condition '!oa' is redundant or there is possible null pointer dereference: oa. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:2073:18: warning: Either the condition '!oa' is redundant or there is possible null pointer dereference: oa. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14704:5: warning: Either the condition '!hist' is redundant or there is possible null pointer dereference: hist. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14705:5: warning: Either the condition '!hist' is redundant or there is possible null pointer dereference: hist. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14735:29: warning: Either the condition '!hist' is redundant or there is possible null pointer dereference: hist. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14739:20: warning: Either the condition '!oa' is redundant or there is possible null pointer dereference: oa. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14783:45: warning: Either the condition '!hist' is redundant or there is possible null pointer dereference: hist. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:15008:3: warning: Either the condition '!sparseHist' is redundant or there is possible null pointer dereference: sparseHist. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:15062:63: warning: Either the condition '!sparseHist' is redundant or there is possible null pointer dereference: sparseHist. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:15265:3: warning: Either the condition '!hist' is redundant or there is possible null pointer dereference: hist. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:15266:3: warning: Either the condition '!hist' is redundant or there is possible null pointer dereference: hist. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14687:14: style: Redundant initialization for 'histName'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14970:20: style: Redundant initialization for 'sparseHistName'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:15242:12: style: Redundant initialization for 'histName'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:9825:7: style: Consecutive return, break, continue, goto or throw statements are unnecessary. [duplicateBreak]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:9832:7: style: Consecutive return, break, continue, goto or throw statements are unnecessary. [duplicateBreak]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:9837:7: style: Consecutive return, break, continue, goto or throw statements are unnecessary. [duplicateBreak]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:9842:7: style: Consecutive return, break, continue, goto or throw statements are unnecessary. [duplicateBreak]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:11437:7: style: Consecutive return, break, continue, goto or throw statements are unnecessary. [duplicateBreak]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:11444:7: style: Consecutive return, break, continue, goto or throw statements are unnecessary. [duplicateBreak]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:11449:7: style: Consecutive return, break, continue, goto or throw statements are unnecessary. [duplicateBreak]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:11454:7: style: Consecutive return, break, continue, goto or throw statements are unnecessary. [duplicateBreak]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:5848:11: style: Local variable 'dim1' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:5852:11: style: Local variable 'dim4' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:7294:15: style: Local variable 'v2' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14575:12: style: Variable 'alien' can be declared as pointer to const [constVariablePointer]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14865:12: style: Variable 'alien' can be declared as pointer to const [constVariablePointer]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:15125:12: style: Variable 'alien' can be declared as pointer to const [constVariablePointer]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:15616:12: style: Variable 'alien' can be declared as pointer to const [constVariablePointer]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:15775:12: style: Variable 'alien' can be declared as pointer to const [constVariablePointer]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14410:17: performance: Inefficient usage of string::find() in condition; string::starts_with() could be faster. [stlIfStrFind]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14221:3: warning: Null pointer dereference: hist [ctunullpointer]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14266:3: warning: Null pointer dereference: hist [ctunullpointer]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14459:3: warning: Null pointer dereference: hist [ctunullpointer]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiharmonicCorrelations.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiharmonicCorrelations.cxx:247:14: style: Variable 'alien' can be declared as pointer to const [constVariablePointer]
PWGCF/MultiparticleCorrelations/Tasks/multiharmonicCorrelations.cxx:239:9: performance: Inefficient usage of string::find() in condition; string::starts_with() could be faster. [stlIfStrFind]
PWGCF/MultiparticleCorrelations/Tasks/multiharmonicCorrelations.cxx:241:16: performance: Inefficient usage of string::find() in condition; string::starts_with() could be faster. [stlIfStrFind]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:501:10: warning: Member variable 'MultiParticleCorrelationsARTask::fCorrelatorList' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:827:46: performance: Function parameter 'AzimuthalAngles' should be passed by const reference. [passedByValue]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:827:83: performance: Function parameter 'Weights' should be passed by const reference. [passedByValue]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:770:16: style: Variable 'track' can be declared as reference to const [constVariableReference]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:641:17: style: Unused variable: corName [unusedVariable]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:338:5: warning: Member variable 'MultiparticleCumulants::mcc' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:9: warning: Member variable 'MultiparticleCorrelationCalculation::h1' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:13: warning: Member variable 'MultiparticleCorrelationCalculation::h2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:17: warning: Member variable 'MultiparticleCorrelationCalculation::h3' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:21: warning: Member variable 'MultiparticleCorrelationCalculation::h4' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:25: warning: Member variable 'MultiparticleCorrelationCalculation::h5' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:29: warning: Member variable 'MultiparticleCorrelationCalculation::h6' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:33: warning: Member variable 'MultiparticleCorrelationCalculation::h7' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:37: warning: Member variable 'MultiparticleCorrelationCalculation::h8' has no initializer. [uninitMemberVarNoCtor]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:397:14: style: Condition 'pass' is always true [knownConditionTrueFalse]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:463:14: style: Condition 'pass' is always true [knownConditionTrueFalse]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:641:7: warning: Either the condition '!baseList' is redundant or there is possible null pointer dereference: baseList. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:713:7: warning: Either the condition '!histClone' is redundant or there is possible null pointer dereference: histClone. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:713:51: warning: Either the condition '!histClone' is redundant or there is possible null pointer dereference: histClone. [nullPointerRedundantCheck]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1038:70: style: Argument 'pc' shadows outer member [shadowMember]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1067:64: style: Argument 'ev' shadows outer member [shadowMember]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1082:21: style: Local variable 'nameRecfull' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1083:21: style: Local variable 'nameSimfull' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1085:21: style: Local variable 'nameRecfull' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1086:21: style: Local variable 'nameSimfull' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1088:21: style: Local variable 'nameRecfull' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1089:21: style: Local variable 'nameSimfull' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1109:58: style: Argument 'qa' shadows outer member [shadowMember]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1142:21: style: Local variable 'namefull' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1144:21: style: Local variable 'namefull' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1146:21: style: Local variable 'namefull' shadows outer variable [shadowVariable]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:1163:62: style: Argument 'cr' shadows outer member [shadowMember]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:610:14: style: Variable 'alien' can be declared as pointer to const [constVariablePointer]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:25: style: struct member 'MultiparticleCorrelationCalculation::h5' is never used. [unusedStructMember]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:29: style: struct member 'MultiparticleCorrelationCalculation::h6' is never used. [unusedStructMember]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:33: style: struct member 'MultiparticleCorrelationCalculation::h7' is never used. [unusedStructMember]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:330:37: style: struct member 'MultiparticleCorrelationCalculation::h8' is never used. [unusedStructMember]
```

#### `PWGCF/TableProducer/dptDptFilter.h`

```text
PWGCF/TableProducer/dptDptFilter.h:565:5: warning: Struct 'DptDptTrackSelection' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGCF/TableProducer/dptDptFilter.h:565:5: warning: Struct 'DptDptTrackSelection' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
PWGCF/TableProducer/dptDptFilter.h:1461:34: style: Assigned value 'triggerSelection(collision)' is always false [knownConditionTrueFalse]
PWGCF/TableProducer/dptDptFilter.h:1480:41: style: Assigned value 'occupancySelection(collision)' is always false [knownConditionTrueFalse]
PWGCF/TableProducer/dptDptFilter.h:1497:41: style: Assigned value 'centralitySelection(collision,centormult)' is always false [knownConditionTrueFalse]
PWGCF/TableProducer/dptDptFilter.h:1501:40: style: Condition 'occupancysel' is always false [knownConditionTrueFalse]
PWGCF/TableProducer/dptDptFilter.h:1503:7: style: Condition 'accepted' is always false [knownConditionTrueFalse]
PWGCF/TableProducer/dptDptFilter.h:1563:9: style: Consecutive return, break, continue, goto or throw statements are unnecessary. [duplicateBreak]
PWGCF/TableProducer/dptDptFilter.h:838:34: style: Parameter 'ccdb' can be declared as reference to const [constParameterReference]
PWGCF/TableProducer/dptDptFilter.h:1329:83: style: Parameter 'centmult' can be declared as reference to const [constParameterReference]
PWGCF/TableProducer/dptDptFilter.h:1838:29: style: Parameter 'values' can be declared as reference to const [constParameterReference]
PWGCF/TableProducer/dptDptFilter.h:1838:43: style: Parameter 'mindet' can be declared as reference to const [constParameterReference]
PWGCF/TableProducer/dptDptFilter.h:1838:57: style: Parameter 'maxdet' can be declared as reference to const [constParameterReference]
PWGCF/TableProducer/dptDptFilter.h:1845:31: style: Parameter 'values' can be declared as reference to const [constParameterReference]
PWGCF/TableProducer/dptDptFilter.h:1845:45: style: Parameter 'mindet' can be declared as reference to const [constParameterReference]
PWGCF/TableProducer/dptDptFilter.h:1845:59: style: Parameter 'maxdet' can be declared as reference to const [constParameterReference]
PWGCF/TableProducer/dptDptFilter.h:1891:37: style: Parameter 'config' can be declared as reference to const [constParameterReference]
```

#### `PWGCF/Tasks/correlations.cxx`

```text
PWGCF/Tasks/correlations.cxx:850:120: style: C-style pointer casting [cstyleCast]
PWGCF/Tasks/correlations.cxx:862:126: style: C-style pointer casting [cstyleCast]
PWGCF/Tasks/correlations.cxx:1258:309: style: Argument 'perCollision2Prong' shadows outer member [shadowMember]
```

#### `PWGCF/Tasks/dptDptCorrelations.cxx`

```text
PWGCF/Tasks/dptDptCorrelations.cxx:908:33: warning: Member variable 'DptDptCorrelations::dataCE' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Tasks/dptDptCorrelations.cxx:909:32: warning: Member variable 'DptDptCorrelations::dataCEsmall' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Tasks/dptDptCorrelations.cxx:910:33: warning: Member variable 'DptDptCorrelations::dataCEME' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Tasks/dptDptCorrelations.cxx:115:11: warning: Member variable 'DataCollectingEngine < true >::fhVertexZA' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Tasks/dptDptCorrelations.cxx:115:11: warning: Member variable 'DataCollectingEngine < false >::fhVertexZA' has no initializer. [uninitMemberVarNoCtor]
PWGCF/Tasks/dptDptCorrelations.cxx:1583:19: style: Condition 'logcomb<kNoOfLoggingCombinations' is always true [knownConditionTrueFalse]
PWGCF/Tasks/dptDptCorrelations.cxx:1614:19: style: Condition 'logcomb<kNoOfLoggingCombinations' is always true [knownConditionTrueFalse]
PWGCF/Tasks/dptDptCorrelations.cxx:355:44: performance: Function parameter 'ptavgs' should be passed by const reference. [passedByValue]
PWGCF/Tasks/dptDptCorrelations.cxx:1252:40: style: Parameter 'ptavgs' can be declared as reference to const [constParameterReference]
PWGCF/Tasks/dptDptCorrelations.cxx:1259:46: style: Parameter 'corrs' can be declared as reference to const [constParameterReference]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:428:16: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:432:18: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:333:13: style: Local variable 'cutregex' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:334:19: style: Local variable 'in' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:335:14: style: Local variable 'm' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:336:12: style: Local variable 'res' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:41:81: performance: Function parameter 'bfieldsel' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:52:57: performance: Function parameter 'selname' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:144:53: performance: Function parameter 'str' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:86:16: style: Variable 'pol' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:45:3: style: Class 'EventSelectionConfigurable' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:97:18: style: The function 'initialize' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:100:18: style: The function 'Filter' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:103:18: style: The function 'initialize' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:105:18: style: The function 'Filter' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:183:29: style: Condition 'atleastonealternative' is always false [knownConditionTrueFalse]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:190:23: style: Condition 'acceptcollision' is always true [knownConditionTrueFalse]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:194:23: style: Condition 'acceptcollision' is always true [knownConditionTrueFalse]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:227:23: style: Condition 'acceptcollision' is always true [knownConditionTrueFalse]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:182:34: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:187:36: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:187:12: style: Local variable 'acc' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:49:42: performance: Function parameter 'pileuprej' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:112:7: style: Virtual function 'CalculateMaskLength' is called from constructor 'EventSelectionFilterAndAnalysis(const TString&,selmodes)' at line 129. Dynamic binding is not used. [virtualCallInConstructor]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:112:7: style: Virtual function 'CalculateMaskLength' is called from constructor 'EventSelectionFilterAndAnalysis(const EventSelectionConfigurable&,selmodes)' at line 161. Dynamic binding is not used. [virtualCallInConstructor]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:113:16: style: Virtual function 'StoreArmedMask' is called from constructor 'EventSelectionFilterAndAnalysis(const EventSelectionConfigurable&,selmodes)' at line 167. Dynamic binding is not used. [virtualCallInConstructor]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:255:13: style: Local variable 'cutregex' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:256:19: style: Local variable 'in' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:257:14: style: Local variable 'm' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:258:12: style: Local variable 'res' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:62:57: performance: Function parameter 'selname' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:154:53: performance: Function parameter 'str' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:264:49: performance: Function parameter 'detector' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:264:87: performance: Function parameter 'cut' should be passed by const reference. [passedByValue]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:54:3: style: Class 'PIDSelectionConfigurable' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:55:148: performance: Function parameter 'pidtofpr' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:135:15: style: Virtual function 'CalculateMaskLength' is called from constructor 'PIDSelectionFilterAndAnalysis(const TString&,selmodes)' at line 138. Dynamic binding is not used. [virtualCallInConstructor]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:135:15: style: Virtual function 'CalculateMaskLength' is called from constructor 'PIDSelectionFilterAndAnalysis(const PIDSelectionConfigurable&pidsel,selmodes mode)' at line 187. Dynamic binding is not used. [virtualCallInConstructor]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:136:16: style: Virtual function 'StoreArmedMask' is called from constructor 'PIDSelectionFilterAndAnalysis(const PIDSelectionConfigurable&pidsel,selmodes mode)' at line 193. Dynamic binding is not used. [virtualCallInConstructor]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:681:9: style: Condition 'first' is always true [knownConditionTrueFalse]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:953:32: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:962:32: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:993:30: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:997:30: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1012:16: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1015:16: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1031:34: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:113:3: style: Class 'CutBrickLimit' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:157:3: style: Class 'CutBrickFnLimit' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:184:3: style: Class 'CutBrickThreshold' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:228:3: style: Class 'CutBrickFnThreshold' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:255:3: style: Class 'CutBrickRange' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:300:3: style: Class 'CutBrickFnRange' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:329:3: style: Class 'CutBrickExtToRange' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:374:3: style: Class 'CutBrickFnExtToRange' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:405:3: style: Class 'CutBrickSelectorMultipleRanges' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:435:3: style: Class 'CutWithVariations' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:513:3: style: Class 'TrackSelectionBrick' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:232:16: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:235:16: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:361:12: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:366:12: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:371:12: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:376:12: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:381:12: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:386:12: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:391:12: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:396:12: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:440:16: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:445:16: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:337:13: style: Local variable 'cutregex' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:338:19: style: Local variable 'in' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:339:14: style: Local variable 'm' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:340:12: style: Local variable 'res' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:39:81: performance: Function parameter 'ttype' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:62:57: performance: Function parameter 'selname' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:194:55: performance: Function parameter 'str' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:96:16: style: Variable 'type' can be declared as reference to const [constVariableReference]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:43:3: style: Class 'TrackSelectionConfigurable' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:166:22: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:169:21: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:53:42: performance: Function parameter 'etarange' should be passed by const reference. [passedByValue]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:233:43: warning: Member variable 'LongrangeMaker::offsetFT0' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:1392:102: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:821:13: style: Local variable 'multiplicity' shadows outer variable [shadowVariable]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx:68:7: warning: Member variable 'TwoParticleCorrelationsFilter::nReportedTracks' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx:125:7: warning: Member variable 'TwoParticleCorrelationsSkimming::nReportedTracks' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx:122:7: warning: Member variable 'TwoParticleCorrelationsCollisionSkimming::nReportedTracks' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2430:9: warning: Member variable 'CascadeCorrelations::hEffXiMin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2431:9: warning: Member variable 'CascadeCorrelations::hEffXiPlus' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2432:9: warning: Member variable 'CascadeCorrelations::hEffOmegaMin' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2433:9: warning: Member variable 'CascadeCorrelations::hEffOmegaPlus' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2854:9: warning: Member variable 'CascBranches::pt' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2854:13: warning: Member variable 'CascBranches::rap' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2854:18: warning: Member variable 'CascBranches::mass' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2855:7: warning: Member variable 'CascBranches::sign' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2856:9: warning: Member variable 'CascBranches::cascCosPA' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2856:20: warning: Member variable 'CascBranches::v0CosPA' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2857:9: warning: Member variable 'CascBranches::cascRadius' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2857:21: warning: Member variable 'CascBranches::v0Radius' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2858:9: warning: Member variable 'CascBranches::dcaV0Dau' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2858:19: warning: Member variable 'CascBranches::dcaCascDau' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2859:9: warning: Member variable 'CascBranches::dcaV0ToPV' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2859:20: warning: Member variable 'CascBranches::dcaPosToPV' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2859:32: warning: Member variable 'CascBranches::dcaNegToPV' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2859:44: warning: Member variable 'CascBranches::dcaBachToPV' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2860:9: warning: Member variable 'CascBranches::cent' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:2860:15: warning: Member variable 'CascBranches::pvZ' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:603:37: style: Argument 'pt' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:603:54: style: Argument 'rap' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:788:11: style: Local variable 'rap' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:910:11: style: Local variable 'rap' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:1011:40: style: Argument 'pt' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:1011:57: style: Argument 'eta' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:1011:91: style: Argument 'phi' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:1156:11: style: Local variable 'rap' shadows outer member [shadowMember]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/cascDiHadronCorr.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/cascDiHadronCorr.cxx:598:91: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/cascDiHadronCorr.cxx:605:97: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/corrFit.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/corrFit.cxx:206:43: warning: Member variable 'CorrFit::offsetFT0' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/corrFit.cxx:698:91: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/corrFit.cxx:711:94: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/corrFit.cxx:718:97: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/corrFit.cxx:146:25: style: struct member 'Anonymous3::multT0CCutPars' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/corrFit.cxx:147:25: style: struct member 'Anonymous3::multPVT0CCutPars' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/corrFit.cxx:148:25: style: struct member 'Anonymous3::multGlobalPVCutPars' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/corrFit.cxx:149:25: style: struct member 'Anonymous3::multMultV0ACutPars' is never used. [unusedStructMember]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:268:43: warning: Member variable 'CorrSparse::offsetFT0' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:269:43: warning: Member variable 'CorrSparse::offsetFV0' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:898:91: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:905:97: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:334:20: style: Local variable 'axisPhi' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:335:20: style: Local variable 'axisEta' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:329:38: style: struct member 'CorrSparse::eventCuts' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:177:25: style: struct member 'Anonymous5::multT0CCutPars' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:178:25: style: struct member 'Anonymous5::multPVT0CCutPars' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:179:25: style: struct member 'Anonymous5::multGlobalPVCutPars' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:180:25: style: struct member 'Anonymous5::multMultV0ACutPars' is never used. [unusedStructMember]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:428:91: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:435:97: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1008:28: warning: Member variable 'DptDptEfficiencyAndQc::qaDataCE' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1010:29: warning: Member variable 'DptDptEfficiencyAndQc::pidDataCE' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1011:34: warning: Member variable 'DptDptEfficiencyAndQc::pidExtraDataCE' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1438:7: warning: Member variable 'CheckTimestamp::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:517:16: style: Local variable 'fillhisto' shadows outer variable [shadowVariable]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:882:50: style: struct member 'PidExtraDataCollectingEngine::fhIdTPCdEdxSignalDiffVsP' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:886:50: style: struct member 'PidExtraDataCollectingEngine::fhIdTOFSignalDiffVsP' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:888:37: style: struct member 'PidExtraDataCollectingEngine::fhIdPvsTOFSqMass' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:1183:19: style: Unused variable: recogen [unusedVariable]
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

#### `PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:203:43: warning: Member variable 'FlowDecorrelation::offsetFT0' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:204:43: warning: Member variable 'FlowDecorrelation::offsetFV0' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:259:24: warning: Member variable 'FlowDecorrelation::tofNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:260:24: warning: Member variable 'FlowDecorrelation::itsNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:261:24: warning: Member variable 'FlowDecorrelation::tpcNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:1097:62: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:1108:63: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:1120:64: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:1132:64: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:674:91: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:681:97: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:286:20: style: Local variable 'axisEta' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:259:24: style: struct member 'FlowDecorrelation::tofNsigmaCut' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:260:24: style: struct member 'FlowDecorrelation::itsNsigmaCut' is never used. [unusedStructMember]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:261:24: style: struct member 'FlowDecorrelation::tpcNsigmaCut' is never used. [unusedStructMember]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:385:10: warning: Member variable 'LambdaTableProducer::ccdbObjRecoEff' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:385:27: warning: Member variable 'LambdaTableProducer::ccdbObjMatchEff' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:598:37: style: Argument 'pt' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:598:54: style: Argument 'rap' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:727:11: style: Local variable 'rap' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:812:11: style: Local variable 'rap' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:897:40: style: Argument 'pt' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:897:57: style: Argument 'eta' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:897:91: style: Argument 'phi' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:1014:11: style: Local variable 'rap' shadows outer member [shadowMember]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:190:5: warning: Member variable 'LongRangeDihadronCor::cfgCumulantConfig' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:240:43: warning: Member variable 'LongRangeDihadronCor::offsetFT0' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:321:24: warning: Member variable 'LongRangeDihadronCor::tofNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:322:24: warning: Member variable 'LongRangeDihadronCor::itsNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:323:24: warning: Member variable 'LongRangeDihadronCor::tpcNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:188:12: warning: Member variable 'Anonymous4::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:1450:62: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:1461:63: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:1473:64: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:1485:64: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:780:102: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:787:108: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:792:109: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:613:22: style: Local variable 'axisFit' shadows outer member [shadowMember]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:614:22: style: Local variable 'axisChID' shadows outer member [shadowMember]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:129:43: warning: Member variable 'LongrangeCorrelation::offsetFT0' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:420:92: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:435:93: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:278:99: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:286:99: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:404:11: warning: Member variable 'MixEventEntry::multiplicity' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:405:11: warning: Member variable 'MixEventEntry::zvtx' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:711:120: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:723:126: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/nucleibalance.cxx:1689:27: style: struct member 'Lambdastarproxy::Half' is never used. [unusedStructMember]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:315:24: warning: Member variable 'PidDiHadron::tofNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:316:24: warning: Member variable 'PidDiHadron::itsNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:317:24: warning: Member variable 'PidDiHadron::tpcNsigmaCut' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:742:91: style: C-style pointer casting [cstyleCast]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:750:97: style: C-style pointer casting [cstyleCast]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:294:16: warning: Member variable 'r2p24id::mult1' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:294:23: warning: Member variable 'r2p24id::mult2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:295:11: warning: Member variable 'r2p24id::etabin1' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:295:20: warning: Member variable 'r2p24id::phibin1' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:295:29: warning: Member variable 'r2p24id::etabin2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:295:38: warning: Member variable 'r2p24id::phibin2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:296:10: warning: Member variable 'r2p24id::sign1' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:296:17: warning: Member variable 'r2p24id::sign2' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:297:8: warning: Member variable 'r2p24id::iftrack2' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx:386:46: style: Condition 'fillCollision(mixed,multiplicity)==false' is always false [knownConditionTrueFalse]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx:411:43: style: Condition 'fillCollision(same,multiplicity)==false' is always false [knownConditionTrueFalse]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:134:11: warning: Member variable 'DataCollectingEngine::fhVertexZA' has no initializer. [uninitMemberVarNoCtor]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:238:50: performance: Function parameter 'corrs' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:245:44: performance: Function parameter 'ptavgs' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:418:60: performance: Function parameter 'idnames' should be passed by const reference. [passedByValue]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:428:17: performance: Range variable 'id' should be declared as const reference. [iterateByValue]
```

### PWGDQ

#### `PWGDQ/Core/AnalysisCompositeCut.h`

```text
PWGDQ/Core/AnalysisCompositeCut.h:31:3: style: Class 'AnalysisCompositeCut' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGDQ/Core/AnalysisCompositeCut.h:40:36: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `PWGDQ/Core/AnalysisCut.h`

```text
PWGDQ/Core/AnalysisCut.h:54:13: warning: Member variable 'CutContainer::fVar' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:55:11: warning: Member variable 'CutContainer::fLow' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:56:11: warning: Member variable 'CutContainer::fHigh' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:57:10: warning: Member variable 'CutContainer::fExclude' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:59:13: warning: Member variable 'CutContainer::fDepVar' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:60:11: warning: Member variable 'CutContainer::fDepLow' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:61:11: warning: Member variable 'CutContainer::fDepHigh' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:62:10: warning: Member variable 'CutContainer::fDepExclude' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:64:13: warning: Member variable 'CutContainer::fDepVar2' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:65:11: warning: Member variable 'CutContainer::fDep2Low' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:66:11: warning: Member variable 'CutContainer::fDep2High' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Core/AnalysisCut.h:67:10: warning: Member variable 'CutContainer::fDep2Exclude' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGDQ/Core/CutsLibrary.cxx`

```text
PWGDQ/Core/CutsLibrary.cxx:544:7: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGDQ/Core/CutsLibrary.cxx:4218:7: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGDQ/Core/CutsLibrary.cxx:4606:7: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGDQ/Core/CutsLibrary.cxx:7271:7: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGDQ/Core/CutsLibrary.cxx:7841:13: style: The statement 'if (!cutDirsFilled) cutDirsFilled=true' is logically equivalent to 'cutDirsFilled=true'. [duplicateConditionalAssign]
```

#### `PWGDQ/Core/DQMlResponse.h`

```text
PWGDQ/Core/DQMlResponse.h:109:33: style: Parameter 'type' can be declared as reference to const [constParameterReference]
```

#### `PWGDQ/Core/HistogramsLibrary.cxx`

```text
PWGDQ/Core/HistogramsLibrary.cxx:1334:16: style: Local variable 'massBins' shadows outer variable [shadowVariable]
PWGDQ/Core/HistogramsLibrary.cxx:2697:13: style: Local variable 'iDim' shadows outer variable [shadowVariable]
PWGDQ/Core/HistogramsLibrary.cxx:2713:13: style: Local variable 'iDim' shadows outer variable [shadowVariable]
PWGDQ/Core/HistogramsLibrary.cxx:2728:13: style: Local variable 'iDim' shadows outer variable [shadowVariable]
```

#### `PWGDQ/Core/MCSignal.h`

```text
PWGDQ/Core/MCSignal.h:70:3: style: Class 'MCSignal' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGDQ/Core/MCSignalLibrary.cxx`

```text
PWGDQ/Core/MCSignalLibrary.cxx:1765:7: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGDQ/Core/MCSignalLibrary.cxx:2361:16: style: Variable 's' can be declared as reference to const [constVariableReference]
```

#### `PWGDQ/Core/MixingHandler.cxx`

```text
PWGDQ/Core/MixingHandler.cxx:105:14: style: Variable 'var' can be declared as reference to const [constVariableReference]
```

#### `PWGDQ/Core/MixingHandler.h`

```text
PWGDQ/Core/MixingHandler.h:155:18: style: Local variable 'event' shadows outer argument [shadowArgument]
```

#### `PWGDQ/Core/MuonMatchingMlResponse.h`

```text
PWGDQ/Core/MuonMatchingMlResponse.h:266:3: warning: Member variable 'MlResponseMFTMuonMatch::mCachedIndexBinning' is not initialized in the constructor. [uninitMemberVar]
PWGDQ/Core/MuonMatchingMlResponse.h:378:7: style: Statements following 'break' will never be executed. [unreachableCode]
PWGDQ/Core/MuonMatchingMlResponse.h:396:7: style: Statements following 'break' will never be executed. [unreachableCode]
```

#### `PWGDQ/Core/VarManager.h`

```text
PWGDQ/Core/VarManager.h:1973:32: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:1988:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2000:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2003:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2006:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2009:35: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2012:36: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2015:35: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2018:33: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2021:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2024:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2027:24: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2030:24: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2111:28: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2112:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2113:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2114:28: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2115:24: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2118:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2136:33: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2139:31: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2142:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2145:42: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2148:30: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2151:32: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2154:34: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2157:31: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2160:35: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2163:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2175:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2178:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2181:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2184:35: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2187:36: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2190:35: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2193:33: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2196:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2199:23: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2202:24: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2205:24: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2426:26: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2427:27: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2428:27: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2429:26: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2430:22: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2431:27: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2863:48: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2900:27: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2903:36: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2906:27: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2909:30: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2912:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2915:28: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2918:27: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2921:26: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2924:25: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2931:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2934:27: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:2937:27: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:3043:32: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:3049:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:3050:27: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:3051:30: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:3052:34: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:3053:29: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:3054:46: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:4624:19: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:5074:19: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:5285:19: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:6375:19: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:6951:30: style: Boolean value assigned to floating point variable. [assignBoolToFloat]
PWGDQ/Core/VarManager.h:6475:14: style: Condition 'fgUsedKF' is always true [knownConditionTrueFalse]
PWGDQ/Core/VarManager.h:5806:10: style: Redundant initialization for 'cZNC'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGDQ/Core/VarManager.h:5816:10: style: Redundant initialization for 'cZNA'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGDQ/Core/VarManager.h:1184:49: performance: Function parameter 'usedVars' should be passed by const reference. [passedByValue]
PWGDQ/Core/VarManager.h:1186:16: style: Variable 'var' can be declared as reference to const [constVariableReference]
PWGDQ/Core/VarManager.h:2605:14: style: Variable 'd' can be declared as reference to const [constVariableReference]
```

#### `PWGDQ/Macros/dqFlowAccWeights.C`

```text
PWGDQ/Macros/dqFlowAccWeights.C:35:95: performance: Function parameter 'Period' should be passed by const reference. [passedByValue]
PWGDQ/Macros/dqFlowAccWeights.C:35:134: performance: Function parameter 'SubDir' should be passed by const reference. [passedByValue]
PWGDQ/Macros/dqFlowAccWeights.C:35:176: performance: Function parameter 'FileName' should be passed by const reference. [passedByValue]
```

#### `PWGDQ/Macros/evalMchTrackingEfficiency.cxx`

```text
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:368:40: style: Parameter 'effPerChamber' can be declared as const array [constParameter]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:393:38: style: Parameter 'effPerStation' can be declared as const array [constParameter]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:86:15: style: Unused variable: hChNames [unusedVariable]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:94:15: style: Unused variable: hStNames [unusedVariable]
```

#### `PWGDQ/TableProducer/tableMaker.cxx`

```text
PWGDQ/TableProducer/tableMaker.cxx:171:21: warning: Member variable 'TableMaker::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMaker.cxx:227:25: warning: Member variable 'TableMaker::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMaker.cxx:236:7: warning: Member variable 'TableMaker::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMaker.cxx:1315:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
```

#### `PWGDQ/TableProducer/tableMakerMC.cxx`

```text
PWGDQ/TableProducer/tableMakerMC.cxx:153:21: warning: Member variable 'TableMakerMC::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMakerMC.cxx:182:25: warning: Member variable 'TableMakerMC::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMakerMC.cxx:187:7: warning: Member variable 'TableMakerMC::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMakerMC.cxx:937:16: style: Local variable 'mcflags' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC.cxx:1476:16: style: Local variable 'mcflags' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC.cxx:1584:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC.cxx:1597:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC.cxx:1312:28: style: Unused variable: newMFTMatchIndex [unusedVariable]
```

#### `PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx`

```text
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:180:21: warning: Member variable 'TableMakerMC::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:259:25: warning: Member variable 'TableMakerMC::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:264:7: warning: Member variable 'TableMakerMC::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:283:25: warning: Member variable 'TableMakerMC::cutValues' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:942:13: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1189:15: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1548:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1561:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1053:16: style: Variable 'pairCand' can be declared as reference to const [constVariableReference]
PWGDQ/TableProducer/tableMakerMC_withAssoc.cxx:1087:16: style: Variable 'pairCand' can be declared as reference to const [constVariableReference]
```

#### `PWGDQ/TableProducer/tableMakerMuonMchTrkEfficiency.cxx`

```text
PWGDQ/TableProducer/tableMakerMuonMchTrkEfficiency.cxx:125:25: warning: Member variable 'tableMakerMuonMchTrkEfficiency::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMakerMuonMchTrkEfficiency.cxx:293:26: style: Variable 'isNChamberHit[i]' is reassigned a value before the old one has been used. [redundantAssignment]
PWGDQ/TableProducer/tableMakerMuonMchTrkEfficiency.cxx:251:12: style: Variable 'zposCh' can be declared as const array [constVariable]
```

#### `PWGDQ/TableProducer/tableMaker_withAssoc.cxx`

```text
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:219:21: warning: Member variable 'TableMaker::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:330:25: warning: Member variable 'TableMaker::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:335:7: warning: Member variable 'TableMaker::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:350:25: warning: Member variable 'TableMaker::cutValues' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:669:14: style: Local variable 'ib' shadows outer variable [shadowVariable]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:715:88: style: Argument 'tracksPos' shadows outer member [shadowMember]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:715:125: style: Argument 'tracksNeg' shadows outer member [shadowMember]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:715:155: style: Argument 'preslice' shadows outer member [shadowMember]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:909:99: style: Argument 'preslice' shadows outer member [shadowMember]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:798:20: style: Variable 'thisColl' can be declared as reference to const [constVariableReference]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1475:16: style: Variable 'pairCand' can be declared as reference to const [constVariableReference]
PWGDQ/TableProducer/tableMaker_withAssoc.cxx:1509:16: style: Variable 'pairCand' can be declared as reference to const [constVariableReference]
```

#### `PWGDQ/Tasks/DalitzSelection.cxx`

```text
PWGDQ/Tasks/DalitzSelection.cxx:130:7: warning: Member variable 'DalitzSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/DalitzSelection.cxx:147:25: warning: Member variable 'DalitzSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/DalitzSelection.cxx:152:8: warning: Member variable 'DalitzSelection::fIsTagAndProbe' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/DalitzSelection.cxx:153:8: warning: Member variable 'DalitzSelection::fIsOutputRequested' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/DalitzSelection.cxx:154:8: warning: Member variable 'DalitzSelection::fSkipEvent' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/DalitzSelection.cxx:156:21: warning: Member variable 'DalitzSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/DalitzSelection.cxx:319:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGDQ/Tasks/TagAndProbe.cxx`

```text
PWGDQ/Tasks/TagAndProbe.cxx:98:7: warning: Member variable 'AnalysisTagAndProbe::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/TagAndProbe.cxx:134:21: warning: Member variable 'AnalysisTagAndProbe::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/TagAndProbe.cxx:139:12: warning: Member variable 'AnalysisTagAndProbe::fMuonFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/TagAndProbe.cxx:140:7: warning: Member variable 'AnalysisTagAndProbe::fNCutsMuon' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/TagAndProbe.cxx:142:8: warning: Member variable 'AnalysisTagAndProbe::fEnableMuonHistos' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGDQ/Tasks/dqCorrelation.cxx`

```text
PWGDQ/Tasks/dqCorrelation.cxx:158:10: warning: Member variable 'DqCumulantFlow::fValuesDilepton' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqCorrelation.cxx:159:10: warning: Member variable 'DqCumulantFlow::fValuesHadron' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqCorrelation.cxx:161:7: warning: Member variable 'DqCumulantFlow::fNHadronCutBit' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqCorrelation.cxx:180:10: warning: Member variable 'DqCumulantFlow::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqCorrelation.cxx:154:29: style: struct member 'DqCumulantFlow::fgDileptonFillMap' is never used. [unusedStructMember]
PWGDQ/Tasks/dqCorrelation.cxx:180:10: style: struct member 'DqCumulantFlow::fPtAxis' is never used. [unusedStructMember]
```

#### `PWGDQ/Tasks/dqEfficiency.cxx`

```text
PWGDQ/Tasks/dqEfficiency.cxx:106:21: warning: Member variable 'AnalysisEventSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:107:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:177:21: warning: Member variable 'AnalysisTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:346:21: warning: Member variable 'AnalysisMuonSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:519:7: warning: Member variable 'AnalysisSameEventPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:549:21: warning: Member variable 'AnalysisSameEventPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:1074:10: warning: Member variable 'AnalysisDileptonTrack::fValuesDilepton' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:1075:10: warning: Member variable 'AnalysisDileptonTrack::fValuesTrack' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:1076:21: warning: Member variable 'AnalysisDileptonTrack::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:1088:7: warning: Member variable 'AnalysisDileptonTrack::fNHadronCutBit' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:1360:21: warning: Member variable 'AnalysisDileptonTrackTrack::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:1371:10: warning: Member variable 'AnalysisDileptonTrackTrack::fValuesQuadruplet' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency.cxx:819:34: style: Redundant condition: fConfigSkimSignalOnly. '!A || (A && B)' is equivalent to '!A || B' [redundantCondition]
PWGDQ/Tasks/dqEfficiency.cxx:1270:129: style: Same expression on both sides of '||'. [duplicateExpression]
PWGDQ/Tasks/dqEfficiency.cxx:308:25: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency.cxx:481:25: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency.cxx:885:31: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency.cxx:1245:25: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency.cxx:1281:27: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency.cxx:1588:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency.cxx:1078:37: style: struct member 'AnalysisDileptonTrack::fMuonHistNames' is never used. [unusedStructMember]
PWGDQ/Tasks/dqEfficiency.cxx:1079:37: style: struct member 'AnalysisDileptonTrack::fMuonHistNamesMCmatched' is never used. [unusedStructMember]
```

#### `PWGDQ/Tasks/dqEfficiency_withAssoc.cxx`

```text
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:310:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:318:7: warning: Member variable 'AnalysisEventSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:559:21: warning: Member variable 'AnalysisTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:565:7: warning: Member variable 'AnalysisTrackSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:882:21: warning: Member variable 'AnalysisMuonSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:888:7: warning: Member variable 'AnalysisMuonSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1178:25: warning: Member variable 'AnalysisPrefilterSelection::fPairCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1179:12: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1180:7: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterCutBit' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1371:7: warning: Member variable 'AnalysisSameEventPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1436:21: warning: Member variable 'AnalysisSameEventPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1454:12: warning: Member variable 'AnalysisSameEventPairing::fTrackFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1455:12: warning: Member variable 'AnalysisSameEventPairing::fMuonFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1456:7: warning: Member variable 'AnalysisSameEventPairing::fNCutsBarrel' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1457:7: warning: Member variable 'AnalysisSameEventPairing::fNCutsMuon' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1458:7: warning: Member variable 'AnalysisSameEventPairing::fNPairCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1461:8: warning: Member variable 'AnalysisSameEventPairing::fEnableBarrelHistos' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1462:8: warning: Member variable 'AnalysisSameEventPairing::fEnableMuonHistos' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1463:8: warning: Member variable 'AnalysisSameEventPairing::fEnableBarrelMuonHistos' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1464:8: warning: Member variable 'AnalysisSameEventPairing::fEnableBarrelMuonMixingHistos' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3122:7: warning: Member variable 'AnalysisAsymmetricPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3161:21: warning: Member variable 'AnalysisAsymmetricPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3164:7: warning: Member variable 'AnalysisAsymmetricPairing::fNPairHistPrefixes' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3170:12: warning: Member variable 'AnalysisAsymmetricPairing::fLegAFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3171:12: warning: Member variable 'AnalysisAsymmetricPairing::fLegBFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3172:12: warning: Member variable 'AnalysisAsymmetricPairing::fLegCFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3178:12: warning: Member variable 'AnalysisAsymmetricPairing::fCommonTrackCutMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3182:7: warning: Member variable 'AnalysisAsymmetricPairing::fNLegCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3184:7: warning: Member variable 'AnalysisAsymmetricPairing::fNCommonTrackCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4163:7: warning: Member variable 'AnalysisDileptonTrack::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4164:7: warning: Member variable 'AnalysisDileptonTrack::fNCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4165:7: warning: Member variable 'AnalysisDileptonTrack::fNLegCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4166:7: warning: Member variable 'AnalysisDileptonTrack::fNPairCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4167:7: warning: Member variable 'AnalysisDileptonTrack::fNCommonTrackCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4169:12: warning: Member variable 'AnalysisDileptonTrack::fTrackCutBitMap' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4188:10: warning: Member variable 'AnalysisDileptonTrack::fValuesDilepton' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4189:10: warning: Member variable 'AnalysisDileptonTrack::fValuesHadron' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4190:21: warning: Member variable 'AnalysisDileptonTrack::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:2119:41: style: Redundant condition: fConfigMC.skimSignalOnly. '!A || (A && B)' is equivalent to '!A || B' [redundantCondition]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4962:46: style: Redundant pointer operation on 't1' - it's already a variable. [redundantPointerOp]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4967:48: style: Redundant pointer operation on 't2' - it's already a variable. [redundantPointerOp]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4973:50: style: Redundant pointer operation on 't3' - it's already a variable. [redundantPointerOp]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1605:21: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:1694:21: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3380:17: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3735:31: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3768:35: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3798:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3823:37: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3990:27: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4001:31: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4014:29: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4023:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4766:27: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4776:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4786:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4794:37: style: Local variable 'isig' shadows outer variable [shadowVariable]
```

#### `PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx`

```text
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:334:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:341:7: warning: Member variable 'AnalysisEventSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:598:21: warning: Member variable 'AnalysisTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:604:7: warning: Member variable 'AnalysisTrackSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:941:25: warning: Member variable 'AnalysisPrefilterSelection::fPairCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:942:12: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:943:7: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterCutBit' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1134:7: warning: Member variable 'AnalysisSameEventPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1184:21: warning: Member variable 'AnalysisSameEventPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1204:12: warning: Member variable 'AnalysisSameEventPairing::fTrackFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1205:12: warning: Member variable 'AnalysisSameEventPairing::fMuonFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1206:7: warning: Member variable 'AnalysisSameEventPairing::fNCutsBarrel' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1207:7: warning: Member variable 'AnalysisSameEventPairing::fNCutsMuon' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1208:7: warning: Member variable 'AnalysisSameEventPairing::fNPairCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1211:8: warning: Member variable 'AnalysisSameEventPairing::fEnableBarrelHistos' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2277:7: warning: Member variable 'AnalysisDileptonTrack::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2278:7: warning: Member variable 'AnalysisDileptonTrack::fNCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2279:7: warning: Member variable 'AnalysisDileptonTrack::fNLegCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2280:7: warning: Member variable 'AnalysisDileptonTrack::fNPairCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2281:7: warning: Member variable 'AnalysisDileptonTrack::fNCommonTrackCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2283:12: warning: Member variable 'AnalysisDileptonTrack::fTrackCutBitMap' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2300:10: warning: Member variable 'AnalysisDileptonTrack::fValuesDilepton' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2301:10: warning: Member variable 'AnalysisDileptonTrack::fValuesHadron' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2302:21: warning: Member variable 'AnalysisDileptonTrack::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2306:13: warning: Member variable 'AnalysisDileptonTrack::fDileptonLegSignal' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2307:13: warning: Member variable 'AnalysisDileptonTrack::fHadronSignal' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1796:41: style: Redundant condition: fConfigMC.skimSignalOnly. '!A || (A && B)' is equivalent to '!A || B' [redundantCondition]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2548:13: style: Condition 'isBarrel' is always true [knownConditionTrueFalse]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1340:21: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2124:20: style: Local variable 'mcEvent' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2165:26: style: Local variable 'mcEvent' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2883:27: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2893:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2903:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2911:37: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1194:39: style: struct member 'AnalysisSameEventPairing::fMuonHistNames' is never used. [unusedStructMember]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1195:39: style: struct member 'AnalysisSameEventPairing::fMuonHistNamesMCmatched' is never used. [unusedStructMember]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1205:12: style: struct member 'AnalysisSameEventPairing::fMuonFilterMask' is never used. [unusedStructMember]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:1207:7: style: struct member 'AnalysisSameEventPairing::fNCutsMuon' is never used. [unusedStructMember]
PWGDQ/Tasks/dqEfficiency_withAssoc_direct.cxx:2480:12: style: Unused variable: cfgPairing_PairCutsJSON [unusedVariable]
```

#### `PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx`

```text
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:183:9: warning: Member variable 'AnalysisEnergyCorrelator::hAcceptance_rec' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:184:9: warning: Member variable 'AnalysisEnergyCorrelator::hAcceptance_gen' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:185:9: warning: Member variable 'AnalysisEnergyCorrelator::hEfficiency_dilepton' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:186:9: warning: Member variable 'AnalysisEnergyCorrelator::hEfficiency_hadron' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:187:9: warning: Member variable 'AnalysisEnergyCorrelator::hMasswindow' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:188:9: warning: Member variable 'AnalysisEnergyCorrelator::hReweighthadron' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:615:21: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:652:19: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:660:21: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:667:27: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:765:27: style: Local variable 'isig' shadows outer variable [shadowVariable]
```

#### `PWGDQ/Tasks/dqFlow.cxx`

```text
PWGDQ/Tasks/dqFlow.cxx:157:25: warning: Member variable 'DQEventQvector::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqFlow.cxx:166:10: warning: Member variable 'DQEventQvector::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/dqFlow.cxx:280:95: style: C-style pointer casting [cstyleCast]
PWGDQ/Tasks/dqFlow.cxx:282:106: style: C-style pointer casting [cstyleCast]
PWGDQ/Tasks/dqFlow.cxx:290:95: style: C-style pointer casting [cstyleCast]
```

#### `PWGDQ/Tasks/filterPP.cxx`

```text
PWGDQ/Tasks/filterPP.cxx:115:25: warning: Member variable 'DQEventSelectionTask::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPP.cxx:183:21: warning: Member variable 'DQBarrelTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPP.cxx:197:7: warning: Member variable 'DQBarrelTrackSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPP.cxx:301:21: warning: Member variable 'DQMuonsSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPP.cxx:389:21: warning: Member variable 'DQFilterPPTask::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPP.cxx:400:7: warning: Member variable 'DQFilterPPTask::fNBarrelCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPP.cxx:401:7: warning: Member variable 'DQFilterPPTask::fNMuonCuts' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGDQ/Tasks/filterPPwithAssociation.cxx`

```text
PWGDQ/Tasks/filterPPwithAssociation.cxx:140:25: warning: Member variable 'DQEventSelectionTask::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:212:21: warning: Member variable 'DQTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:242:7: warning: Member variable 'DQTrackSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:489:21: warning: Member variable 'DQFilterPPTask::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:507:7: warning: Member variable 'DQFilterPPTask::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:509:7: warning: Member variable 'DQFilterPPTask::fNBarrelCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:510:7: warning: Member variable 'DQFilterPPTask::fNMuonCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:511:7: warning: Member variable 'DQFilterPPTask::fNElectronMuonCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:528:12: warning: Member variable 'DQFilterPPTask::fPairingLSBarrel' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:529:12: warning: Member variable 'DQFilterPPTask::fPairingLSMuon' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/filterPPwithAssociation.cxx:530:12: warning: Member variable 'DQFilterPPTask::fPairingLSBarrelMuon' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGDQ/Tasks/global-muon-matcher.cxx`

```text
PWGDQ/Tasks/global-muon-matcher.cxx:234:25: warning: Member variable 'GlobalMuonMatching::cutValues' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/global-muon-matcher.cxx:313:10: warning: Member variable 'GlobalMuonMatching::mImproveCutChi2' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/global-muon-matcher.cxx:1579:85: style: Condition 'trackType<=GlobalTrackTypeMax' is always true [knownConditionTrueFalse]
PWGDQ/Tasks/global-muon-matcher.cxx:1261:45: style: Checking if unsigned expression 'mftTrackCovs.count(mftTrackIndex)' is less than zero. [unsignedLessThanZero]
PWGDQ/Tasks/global-muon-matcher.cxx:1342:36: performance: Function parameter 'funcName' should be passed by const reference. [passedByValue]
PWGDQ/Tasks/global-muon-matcher.cxx:1156:57: performance: Searching before insertion is not necessary. [stlFindInsert]
PWGDQ/Tasks/global-muon-matcher.cxx:131:27: style: struct member 'GlobalMuonMatching::DefaultChamberResolution' is never used. [unusedStructMember]
PWGDQ/Tasks/global-muon-matcher.cxx:134:24: style: struct member 'GlobalMuonMatching::MatchingDegreesOfFreedom' is never used. [unusedStructMember]
PWGDQ/Tasks/global-muon-matcher.cxx:135:26: style: struct member 'GlobalMuonMatching::MatchingScoreChi2Max' is never used. [unusedStructMember]
```

#### `PWGDQ/Tasks/mchAlignRecord.cxx`

```text
PWGDQ/Tasks/mchAlignRecord.cxx:77:28: warning: Member variable 'mchAlignRecordTask::grpmag' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/mchAlignRecord.cxx:78:16: warning: Member variable 'mchAlignRecordTask::geo' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/mchAlignRecord.cxx:85:7: warning: Member variable 'mchAlignRecordTask::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGDQ/Tasks/mftMchMatcher.cxx`

```text
PWGDQ/Tasks/mftMchMatcher.cxx:473:16: style: Variable 'pairCand' can be declared as reference to const [constVariableReference]
PWGDQ/Tasks/mftMchMatcher.cxx:271:10: style: struct member 'mftMchMatcher::mBzAtMftCenter' is never used. [unusedStructMember]
```

#### `PWGDQ/Tasks/muonDCA.cxx`

```text
PWGDQ/Tasks/muonDCA.cxx:65:7: warning: Member variable 'muonExtrap::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGDQ/Tasks/muonGlobalAlignment.cxx`

```text
PWGDQ/Tasks/muonGlobalAlignment.cxx:207:29: warning: Member variable 'muonGlobalAlignment::fieldB' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/muonGlobalAlignment.cxx:232:10: warning: Member variable 'muonGlobalAlignment::mImproveCutChi2' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/muonGlobalAlignment.cxx:1485:23: style: Local variable 'nMftLayers' shadows outer variable [shadowVariable]
PWGDQ/Tasks/muonGlobalAlignment.cxx:1829:18: style: Variable 'refPlaneZ' can be declared as const array [constVariable]
```

#### `PWGDQ/Tasks/qaMatching.cxx`

```text
PWGDQ/Tasks/qaMatching.cxx:445:25: warning: Member variable 'QaMatching::cutValues' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/qaMatching.cxx:2080:24: style: Redundant initialization for 'mchTrackProp'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGDQ/Tasks/qaMatching.cxx:2082:24: style: Redundant initialization for 'mftTrackProp'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGDQ/Tasks/qaMatching.cxx:3008:12: style: Local variable 'collision' shadows outer variable [shadowVariable]
PWGDQ/Tasks/qaMatching.cxx:548:35: performance: Function parameter 'path' should be passed by const reference. [passedByValue]
PWGDQ/Tasks/qaMatching.cxx:548:53: performance: Function parameter 'title' should be passed by const reference. [passedByValue]
PWGDQ/Tasks/qaMatching.cxx:806:33: performance: Function parameter 'path' should be passed by const reference. [passedByValue]
PWGDQ/Tasks/qaMatching.cxx:2703:36: performance: Function parameter 'funcName' should be passed by const reference. [passedByValue]
PWGDQ/Tasks/qaMatching.cxx:236:24: style: struct member 'QaMatching::FirstDecayMotherRank' is never used. [unusedStructMember]
PWGDQ/Tasks/qaMatching.cxx:492:44: style: struct member 'QaMatching::fMatchablePairs' is never used. [unusedStructMember]
PWGDQ/Tasks/qaMatching.cxx:493:22: style: struct member 'QaMatching::fMatchingCandidates' is never used. [unusedStructMember]
PWGDQ/Tasks/qaMatching.cxx:494:24: style: struct member 'QaMatching::fTaggedMuons' is never used. [unusedStructMember]
PWGDQ/Tasks/qaMatching.cxx:523:59: style: struct member 'QaMatching::matchingHistos' is never used. [unusedStructMember]
PWGDQ/Tasks/qaMatching.cxx:524:40: style: struct member 'QaMatching::dimuonHistos' is never used. [unusedStructMember]
PWGDQ/Tasks/qaMatching.cxx:936:61: style: struct member 'QaMatching::fMatchingHistogramRegistries' is never used. [unusedStructMember]
```

#### `PWGDQ/Tasks/quarkoniaToHyperons.cxx`

```text
PWGDQ/Tasks/quarkoniaToHyperons.cxx:316:7: warning: Member variable 'QuarkoniaToHyperons::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:318:9: warning: Member variable 'QuarkoniaToHyperons::magField' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:371:29: warning: Member variable 'QuarkoniaToHyperons::lut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:432:12: warning: Member variable 'QuarkoniaToHyperons::maskTopological' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:433:12: warning: Member variable 'QuarkoniaToHyperons::maskTopoNoV0Radius' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:434:12: warning: Member variable 'QuarkoniaToHyperons::maskTopoNoDCANegToPV' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:435:12: warning: Member variable 'QuarkoniaToHyperons::maskTopoNoDCAPosToPV' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:436:12: warning: Member variable 'QuarkoniaToHyperons::maskTopoNoCosPA' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:437:12: warning: Member variable 'QuarkoniaToHyperons::maskTopoNoDCAV0Dau' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:438:12: warning: Member variable 'QuarkoniaToHyperons::maskTopoNoDCAV0ToPV' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:439:12: warning: Member variable 'QuarkoniaToHyperons::maskTrackProperties' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:441:12: warning: Member variable 'QuarkoniaToHyperons::maskK0ShortSpecific' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:442:12: warning: Member variable 'QuarkoniaToHyperons::maskLambdaSpecific' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:443:12: warning: Member variable 'QuarkoniaToHyperons::maskAntiLambdaSpecific' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:445:12: warning: Member variable 'QuarkoniaToHyperons::maskSelectionK0Short' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:446:12: warning: Member variable 'QuarkoniaToHyperons::maskSelectionLambda' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:447:12: warning: Member variable 'QuarkoniaToHyperons::maskSelectionAntiLambda' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:449:12: warning: Member variable 'QuarkoniaToHyperons::secondaryMaskSelectionLambda' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:450:12: warning: Member variable 'QuarkoniaToHyperons::secondaryMaskSelectionAntiLambda' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:470:49: style: Operator '|' with one operand equal to zero is redundant. [badBitmaskCheck]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:472:49: style: Operator '|' with one operand equal to zero is redundant. [badBitmaskCheck]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:1761:80: style: Argument 'selK0ShortIndices' shadows outer member [shadowMember]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:1761:117: style: Argument 'selLambdaIndices' shadows outer member [shadowMember]
PWGDQ/Tasks/quarkoniaToHyperons.cxx:1761:153: style: Argument 'selAntiLambdaIndices' shadows outer member [shadowMember]
```

#### `PWGDQ/Tasks/tableReader.cxx`

```text
PWGDQ/Tasks/tableReader.cxx:180:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:181:7: warning: Member variable 'AnalysisEventSelection::fLastRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:348:21: warning: Member variable 'AnalysisTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:351:7: warning: Member variable 'AnalysisTrackSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:475:21: warning: Member variable 'AnalysisMuonSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:595:7: warning: Member variable 'AnalysisPrefilterSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:602:25: warning: Member variable 'AnalysisPrefilterSelection::fPairCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:712:7: warning: Member variable 'AnalysisEventMixing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:718:21: warning: Member variable 'AnalysisEventMixing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:1039:7: warning: Member variable 'AnalysisSameEventPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:1090:21: warning: Member variable 'AnalysisSameEventPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:1861:7: warning: Member variable 'AnalysisDileptonHadron::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:1887:10: warning: Member variable 'AnalysisDileptonHadron::fValuesDilepton' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:1888:10: warning: Member variable 'AnalysisDileptonHadron::fValuesHadron' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:1889:21: warning: Member variable 'AnalysisDileptonHadron::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:1894:7: warning: Member variable 'AnalysisDileptonHadron::fNHadronCutBit' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:2098:10: warning: Member variable 'AnalysisDileptonTrackTrack::fValuesQuadruplet' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:2099:21: warning: Member variable 'AnalysisDileptonTrackTrack::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader.cxx:1208:19: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/tableReader.cxx:1246:19: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/tableReader.cxx:1279:21: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/tableReader.cxx:1283:38: style: Local variable 'names' shadows outer variable [shadowVariable]
```

#### `PWGDQ/Tasks/tableReader_withAssoc.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc.cxx:329:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:336:7: warning: Member variable 'AnalysisEventSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:661:21: warning: Member variable 'AnalysisTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:664:7: warning: Member variable 'AnalysisTrackSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:912:21: warning: Member variable 'AnalysisMuonSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:915:7: warning: Member variable 'AnalysisMuonSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1115:25: warning: Member variable 'AnalysisPrefilterSelection::fPairCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1116:12: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1117:7: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterCutBit' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1306:7: warning: Member variable 'AnalysisSameEventPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1377:21: warning: Member variable 'AnalysisSameEventPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3019:7: warning: Member variable 'AnalysisAsymmetricPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3053:21: warning: Member variable 'AnalysisAsymmetricPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3056:7: warning: Member variable 'AnalysisAsymmetricPairing::fNPairHistPrefixes' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3059:12: warning: Member variable 'AnalysisAsymmetricPairing::fLegAFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3060:12: warning: Member variable 'AnalysisAsymmetricPairing::fLegBFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3061:12: warning: Member variable 'AnalysisAsymmetricPairing::fLegCFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3067:12: warning: Member variable 'AnalysisAsymmetricPairing::fCommonTrackCutMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3071:7: warning: Member variable 'AnalysisAsymmetricPairing::fNLegCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3072:7: warning: Member variable 'AnalysisAsymmetricPairing::fNPairCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3073:7: warning: Member variable 'AnalysisAsymmetricPairing::fNCommonTrackCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3785:7: warning: Member variable 'AnalysisDileptonTrack::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3786:7: warning: Member variable 'AnalysisDileptonTrack::fNCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3787:7: warning: Member variable 'AnalysisDileptonTrack::fNLegCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3788:7: warning: Member variable 'AnalysisDileptonTrack::fNPairCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3789:7: warning: Member variable 'AnalysisDileptonTrack::fNCommonTrackCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3791:12: warning: Member variable 'AnalysisDileptonTrack::fTrackCutBitMap' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3810:10: warning: Member variable 'AnalysisDileptonTrack::fValuesDilepton' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3811:10: warning: Member variable 'AnalysisDileptonTrack::fValuesHadron' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3812:21: warning: Member variable 'AnalysisDileptonTrack::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3818:9: warning: Member variable 'AnalysisDileptonTrack::hAcceptance_rec' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3819:9: warning: Member variable 'AnalysisDileptonTrack::hAcceptance_gen' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3820:9: warning: Member variable 'AnalysisDileptonTrack::hEfficiency_dilepton' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3821:9: warning: Member variable 'AnalysisDileptonTrack::hEfficiency_hadron' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:3822:9: warning: Member variable 'AnalysisDileptonTrack::hMasswindow' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:4538:7: warning: Member variable 'AnalysisDileptonTrackTrack::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:4557:10: warning: Member variable 'AnalysisDileptonTrackTrack::fValuesQuadruplet' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:4558:21: warning: Member variable 'AnalysisDileptonTrackTrack::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1561:21: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1644:21: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/tableReader_withAssoc.cxx:1725:19: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/tableReader_withAssoc.cxx:522:17: style: Variable 'bc2Events' can be declared as reference to const [constVariableReference]
```

#### `PWGDQ/Tasks/tableReader_withAssoc_direct.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:323:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:333:7: warning: Member variable 'AnalysisEventSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:647:21: warning: Member variable 'AnalysisTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:651:7: warning: Member variable 'AnalysisTrackSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:889:25: warning: Member variable 'AnalysisPrefilterSelection::fPairCut' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:890:12: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:891:7: warning: Member variable 'AnalysisPrefilterSelection::fPrefilterCutBit' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1278:7: warning: Member variable 'AnalysisSameEventPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1337:12: warning: Member variable 'AnalysisSameEventPairing::fTrackFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1338:12: warning: Member variable 'AnalysisSameEventPairing::fMuonFilterMask' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1339:7: warning: Member variable 'AnalysisSameEventPairing::fNCutsBarrel' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1340:7: warning: Member variable 'AnalysisSameEventPairing::fNCutsMuon' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1341:7: warning: Member variable 'AnalysisSameEventPairing::fNPairCuts' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1344:8: warning: Member variable 'AnalysisSameEventPairing::fEnableBarrelHistos' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1345:8: warning: Member variable 'AnalysisSameEventPairing::fEnableBarrelMuonHistos' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1437:21: style: Local variable 'cutNamesStr' shadows outer variable [shadowVariable]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1731:43: style: Local variable 'pvRefit' shadows outer variable [shadowVariable]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1763:86: portability: Shifting signed 32-bit value by 31 bits is implementation-defined behaviour [shiftTooManyBitsSigned]
PWGDQ/Tasks/tableReader_withAssoc_direct.cxx:1330:39: style: struct member 'AnalysisSameEventPairing::fMuonHistNames' is never used. [unusedStructMember]
```

#### `PWGDQ/Tasks/taskFwdTrackPid.cxx`

```text
PWGDQ/Tasks/taskFwdTrackPid.cxx:64:21: warning: Member variable 'taskFwdTrackPid::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGDQ/Tasks/taskFwdTrackPid.cxx:72:24: style: struct member 'taskFwdTrackPid::fGenMCSignalsNames' is never used. [unusedStructMember]
```

#### `PWGDQ/Tasks/v0selector.cxx`

```text
PWGDQ/Tasks/v0selector.cxx:583:21: warning: Member variable 'trackPIDQA::fHistMan' has no initializer. [uninitMemberVarNoCtor]
```

### PWGEM

#### `PWGEM/Dilepton/Core/DielectronCut.h`

```text
PWGEM/Dilepton/Core/DielectronCut.h:538:49: performance: Function parameter 'bins' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Core/DielectronCut.h:538:80: performance: Function parameter 'cuts' should be passed by const reference. [passedByValue]
```

#### `PWGEM/Dilepton/Core/SingleTrackQCMC.h`

```text
PWGEM/Dilepton/Core/SingleTrackQCMC.h:456:7: warning: Member variable 'SingleTrackQCMC::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Core/SingleTrackQCMC.h:457:9: warning: Member variable 'SingleTrackQCMC::d_bz' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/Dilepton/TableProducer/createEMEventDilepton.cxx`

```text
PWGEM/Dilepton/TableProducer/createEMEventDilepton.cxx:105:7: style: struct member 'CreateEMEventDilepton::mRunNumber' is never used. [unusedStructMember]
```

#### `PWGEM/Dilepton/TableProducer/skimmerOTS.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerOTS.cxx:56:7: warning: Member variable 'skimmerOTS::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx:164:7: warning: Member variable 'skimmerPrimaryElectronQC::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx:165:9: warning: Member variable 'skimmerPrimaryElectronQC::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx:337:36: warning: Identical condition '!track.hasITS()', second condition is always false [identicalConditionAfterEarlyExit]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx:291:43: style: Local variable 'cutsMl' shadows outer member [shadowMember]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryMuon.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryMuon.cxx:418:24: style: Variable 'dcaXYinSigma' is reassigned a value before the old one has been used. [redundantAssignment]
PWGEM/Dilepton/TableProducer/skimmerPrimaryMuon.cxx:455:22: style: Variable 'dcaXYinSigma' is reassigned a value before the old one has been used. [redundantAssignment]
PWGEM/Dilepton/TableProducer/skimmerPrimaryMuon.cxx:123:37: style: struct member 'skimmerPrimaryMuon::muon_types' is never used. [unusedStructMember]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryMuonQC.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryMuonQC.cxx:570:69: performance: Function parameter 'muon' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/TableProducer/skimmerPrimaryMuonQC.cxx:571:69: performance: Function parameter 'muon' should be passed by const reference. [passedByValue]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryTrack.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryTrack.cxx:100:7: warning: Member variable 'skimmerPrimaryTrack::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/TableProducer/skimmerPrimaryTrack.cxx:101:9: warning: Member variable 'skimmerPrimaryTrack::d_bz' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx`

```text
PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx:234:7: warning: Member variable 'TreeCreatorElectronML::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx:235:9: warning: Member variable 'TreeCreatorElectronML::d_bz' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx`

```text
PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx:313:7: warning: Member variable 'TreeCreatorElectronMLDDA::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx:314:9: warning: Member variable 'TreeCreatorElectronMLDDA::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx:972:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
```

#### `PWGEM/Dilepton/TableProducer/treeCreatorMuonML.cxx`

```text
PWGEM/Dilepton/TableProducer/treeCreatorMuonML.cxx:147:37: style: struct member 'TreeCreatorMuonML::muon_types' is never used. [unusedStructMember]
```

#### `PWGEM/Dilepton/Tasks/MCtemplates.cxx`

```text
PWGEM/Dilepton/Tasks/MCtemplates.cxx:121:21: warning: Member variable 'AnalysisEventSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:122:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:204:21: warning: Member variable 'AnalysisTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:435:21: warning: Member variable 'AnalysisSameEventPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:337:25: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:483:36: style: Local variable 'names' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:565:31: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:573:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:580:33: style: Local variable 'isig' shadows outer variable [shadowVariable]
```

#### `PWGEM/Dilepton/Tasks/checkMCTemplate.cxx`

```text
PWGEM/Dilepton/Tasks/checkMCTemplate.cxx:529:21: style: Redundant initialization for 'ptMatchedMCHMID'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGEM/Dilepton/Tasks/checkMCTemplate.cxx:530:22: style: Redundant initialization for 'etaMatchedMCHMID'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGEM/Dilepton/Tasks/createTTP.cxx`

```text
PWGEM/Dilepton/Tasks/createTTP.cxx:233:9: style: Condition 'grpo' is always false [knownConditionTrueFalse]
PWGEM/Dilepton/Tasks/createTTP.cxx:606:68: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:607:68: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:608:70: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:609:70: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:643:72: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:644:72: performance: Function parameter 't' should be passed by const reference. [passedByValue]
PWGEM/Dilepton/Tasks/createTTP.cxx:746:13: style: Variable 'centralities' can be declared as const array [constVariable]
```

#### `PWGEM/Dilepton/Tasks/dileptonPolarization.cxx`

```text
PWGEM/Dilepton/Tasks/dileptonPolarization.cxx:142:7: warning: Member variable 'DileptonPolarization::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/dileptonPolarization.cxx:602:33: style: Condition 'nuls>0||nlspp>0||nlsmm>0' is always true [knownConditionTrueFalse]
PWGEM/Dilepton/Tasks/dileptonPolarization.cxx:146:37: style: struct member 'DileptonPolarization::event_pair_types' is never used. [unusedStructMember]
```

#### `PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx`

```text
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:134:21: warning: Member variable 'AnalysisEventSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:135:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:474:14: warning: Member variable 'AnalysisTrackSelection::fQASingleElectronList' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:479:25: warning: Member variable 'AnalysisTrackSelection::fTrackCutsRes' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:481:13: warning: Member variable 'AnalysisTrackSelection::fMCSignalRes' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:504:21: warning: Member variable 'AnalysisTrackSelection::fHistManQA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1394:7: warning: Member variable 'AnalysisSameEventPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1421:14: warning: Member variable 'AnalysisSameEventPairing::fQADielectronList' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1434:21: warning: Member variable 'AnalysisSameEventPairing::fHistManQA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:959:25: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1208:25: style: Local variable 'i' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:479:25: style: struct member 'AnalysisTrackSelection::fTrackCutsRes' is never used. [unusedStructMember]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:481:13: style: struct member 'AnalysisTrackSelection::fMCSignalRes' is never used. [unusedStructMember]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1530:30: style: Unused variable: mcnamesreco [unusedVariable]
```

#### `PWGEM/Dilepton/Tasks/evaluateAcceptance.cxx`

```text
PWGEM/Dilepton/Tasks/evaluateAcceptance.cxx:127:37: style: struct member 'evaluateAcceptance::dilepton_source_types' is never used. [unusedStructMember]
```

#### `PWGEM/Dilepton/Tasks/eventQC.cxx`

```text
PWGEM/Dilepton/Tasks/eventQC.cxx:164:7: warning: Member variable 'eventQC::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/eventQC.cxx:701:16: style: Variable 'qvec' can be declared as reference to const [constVariableReference]
PWGEM/Dilepton/Tasks/eventQC.cxx:162:28: style: struct member 'eventQC::swt_names' is never used. [unusedStructMember]
```

#### `PWGEM/Dilepton/Tasks/lmeeLFCocktail.cxx`

```text
PWGEM/Dilepton/Tasks/lmeeLFCocktail.cxx:433:22: style: Condition 's==kRec' is always true [knownConditionTrueFalse]
PWGEM/Dilepton/Tasks/lmeeLFCocktail.cxx:352:9: style: Variable 'i' is reassigned a value before the old one has been used. [redundantAssignment]
```

#### `PWGEM/Dilepton/Tasks/matchingMFT.cxx`

```text
PWGEM/Dilepton/Tasks/matchingMFT.cxx:605:8: style: Redundant initialization for 'pt'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGEM/Dilepton/Tasks/matchingMFT.cxx:606:9: style: Redundant initialization for 'eta'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGEM/Dilepton/Tasks/matchingMFT.cxx:221:43: style: Local variable 'cutsMl' shadows outer member [shadowMember]
PWGEM/Dilepton/Tasks/matchingMFT.cxx:1200:13: style: Variable 'centralities' can be declared as const array [constVariable]
PWGEM/Dilepton/Tasks/matchingMFT.cxx:1256:13: style: Variable 'centralities' can be declared as const array [constVariable]
PWGEM/Dilepton/Tasks/matchingMFT.cxx:1319:13: style: Variable 'centralities' can be declared as const array [constVariable]
PWGEM/Dilepton/Tasks/matchingMFT.cxx:176:37: style: struct member 'matchingMFT::muon_types' is never used. [unusedStructMember]
PWGEM/Dilepton/Tasks/matchingMFT.cxx:181:11: style: struct member 'matchedCandidate::ptMCHMID' is never used. [unusedStructMember]
```

#### `PWGEM/Dilepton/Tasks/studyDCAFitter.cxx`

```text
PWGEM/Dilepton/Tasks/studyDCAFitter.cxx:197:9: style: Condition 'grpo' is always false [knownConditionTrueFalse]
```

#### `PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx`

```text
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:136:25: warning: Member variable 'AnalysisEventSelection::fEventCut' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:153:7: warning: Member variable 'AnalysisEventSelection::fLastRun' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:341:21: warning: Member variable 'AnalysisTrackSelection::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:343:7: warning: Member variable 'AnalysisTrackSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:694:7: warning: Member variable 'AnalysisPrefilterSelection::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:701:25: warning: Member variable 'AnalysisPrefilterSelection::fPairCut' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:804:7: warning: Member variable 'AnalysisEventMixing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:809:21: warning: Member variable 'AnalysisEventMixing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:949:7: warning: Member variable 'AnalysisSameEventPairing::fCurrentRun' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/tableReaderBarrel.cxx:969:21: warning: Member variable 'AnalysisSameEventPairing::fHistMan' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/Dilepton/Tasks/taggingHFE.cxx`

```text
PWGEM/Dilepton/Tasks/taggingHFE.cxx:362:7: warning: Member variable 'taggingHFE::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:363:9: warning: Member variable 'taggingHFE::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:1216:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:2722:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:305:37: style: struct member 'taggingHFE::hadron_names' is never used. [unusedStructMember]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:306:37: style: struct member 'taggingHFE::pair_names' is never used. [unusedStructMember]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:307:37: style: struct member 'taggingHFE::hTypes' is never used. [unusedStructMember]
PWGEM/Dilepton/Tasks/taggingHFE.cxx:308:37: style: struct member 'taggingHFE::promptTypes' is never used. [unusedStructMember]
```

#### `PWGEM/Dilepton/Utils/EMTrack.h`

```text
PWGEM/Dilepton/Utils/EMTrack.h:158:5: performance: Variable 'fVPos' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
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
PWGEM/Dilepton/Utils/ElectronModule.h:773:40: warning: Identical condition '!track.hasITS()', second condition is always false [identicalConditionAfterEarlyExit]
PWGEM/Dilepton/Utils/ElectronModule.h:1362:12: style: Local variable 'bc' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Utils/ElectronModule.h:1600:16: style: Local variable 'isPropOK' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Utils/ElectronModule.h:1653:32: style: Local variable 'mDcaInfoCov' shadows outer variable [shadowVariable]
PWGEM/Dilepton/Utils/ElectronModule.h:605:68: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
```

#### `PWGEM/Dilepton/Utils/MCUtilities.h`

```text
PWGEM/Dilepton/Utils/MCUtilities.h:346:17: style: Condition 'motherid3!=motherid1' is always false [knownConditionTrueFalse]
PWGEM/Dilepton/Utils/MCUtilities.h:432:17: style: Condition 'motherid3!=motherid1' is always false [knownConditionTrueFalse]
PWGEM/Dilepton/Utils/MCUtilities.h:439:19: style: Condition 'mother3_pdg!=mother1_pdg' is always false [knownConditionTrueFalse]
PWGEM/Dilepton/Utils/MCUtilities.h:939:40: style: Return value 'id2>-1' is always true [knownConditionTrueFalse]
```

#### `PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h`

```text
PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h:219:3: warning: Member variable 'MlResponseDielectronSingleTrack::mCachedIndexBinning' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGEM/Dilepton/Utils/MlResponseFwdTrack.h`

```text
PWGEM/Dilepton/Utils/MlResponseFwdTrack.h:68:3: warning: Member variable 'MlResponseFwdTrack::mCachedIndexBinning' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGEM/Dilepton/Utils/MlResponseO2Track.h`

```text
PWGEM/Dilepton/Utils/MlResponseO2Track.h:191:3: warning: Member variable 'MlResponseO2Track::mCachedIndexBinning' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGEM/Dilepton/Utils/MlResponsePID.h`

```text
PWGEM/Dilepton/Utils/MlResponsePID.h:73:3: warning: Member variable 'MlResponsePID::mCachedIndexBinning' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGEM/Dilepton/Utils/MlResponseSCT.h`

```text
PWGEM/Dilepton/Utils/MlResponseSCT.h:140:3: warning: Member variable 'MlResponseSCT::mCachedIndexBinning' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGEM/Dilepton/Utils/MomentumSmearer.h`

```text
PWGEM/Dilepton/Utils/MomentumSmearer.h:41:3: warning: Member variable 'MomentumSmearer::fResoND' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:41:3: warning: Member variable 'MomentumSmearer::fResoPt' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:41:3: warning: Member variable 'MomentumSmearer::fResoEta' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:41:3: warning: Member variable 'MomentumSmearer::fResoPhi_Pos' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:41:3: warning: Member variable 'MomentumSmearer::fResoPhi_Neg' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:41:3: warning: Member variable 'MomentumSmearer::fEff' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:41:3: warning: Member variable 'MomentumSmearer::fDCA' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:41:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:59:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:76:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:91:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:135:21: warning: Either the condition '!fDCA' is redundant or there is possible null pointer dereference: fReso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:148:17: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:149:16: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:150:17: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:151:17: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:152:16: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:135:21: warning: Null pointer dereference: fReso [ctunullpointer]
PWGEM/Dilepton/Utils/MomentumSmearer.h:148:17: warning: Null pointer dereference: hs_reso [ctunullpointer]
```

#### `PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx`

```text
PWGEM/PhotonMeson/Core/HistogramsLibrary.cxx:615:15: style: Local variable 'hMvsPt' shadows outer variable [shadowVariable]
```

#### `PWGEM/PhotonMeson/Core/V0PhotonCandidate.h`

```text
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:210: style: Argument 'cospa' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:223: style: Argument 'cospaRZ' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:238: style: Argument 'cospaXY' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:253: style: Argument 'psipair' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:268: style: Argument 'phiv' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:283: style: Argument 'centType' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:298: style: Argument 'posdcaXY' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:313: style: Argument 'eledcaXY' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:328: style: Argument 'posdcaZ' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:41:342: style: Argument 'eledcaZ' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:120:74: style: Argument 'cent' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:120:89: style: Argument 'centType' shadows outer member [shadowMember]
```

#### `PWGEM/PhotonMeson/TableProducer/bcWiseClusterSkimmer.cxx`

```text
PWGEM/PhotonMeson/TableProducer/bcWiseClusterSkimmer.cxx:347:49: style: Variable 'e' can be declared as reference to const [constVariableReference]
```

#### `PWGEM/PhotonMeson/TableProducer/createEMEventPhoton.cxx`

```text
PWGEM/PhotonMeson/TableProducer/createEMEventPhoton.cxx:107:7: warning: Member variable 'CreateEMEventPhoton::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/PhotonMeson/TableProducer/createPCM.cxx`

```text
PWGEM/PhotonMeson/TableProducer/createPCM.cxx:116:7: warning: Member variable 'createPCM::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/TableProducer/createPCM.cxx:117:9: warning: Member variable 'createPCM::d_bz' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/PhotonMeson/TableProducer/photonconversionbuilder.cxx`

```text
PWGEM/PhotonMeson/TableProducer/photonconversionbuilder.cxx:187:7: warning: Member variable 'PhotonConversionBuilder::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/TableProducer/photonconversionbuilder.cxx:188:9: warning: Member variable 'PhotonConversionBuilder::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/TableProducer/photonconversionbuilder.cxx:189:9: warning: Member variable 'PhotonConversionBuilder::maxSnp' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/TableProducer/photonconversionbuilder.cxx:190:9: warning: Member variable 'PhotonConversionBuilder::maxStep' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/PhotonMeson/TableProducer/skimmerPHOS.cxx`

```text
PWGEM/PhotonMeson/TableProducer/skimmerPHOS.cxx:62:9: style: Statements following 'continue' will never be executed. [unreachableCode]
PWGEM/PhotonMeson/TableProducer/skimmerPHOS.cxx:66:9: style: Statements following 'continue' will never be executed. [unreachableCode]
PWGEM/PhotonMeson/TableProducer/skimmerPHOS.cxx:70:9: style: Statements following 'continue' will never be executed. [unreachableCode]
```

#### `PWGEM/PhotonMeson/TableProducer/skimmerPrimaryElectronFromDalitzEE.cxx`

```text
PWGEM/PhotonMeson/TableProducer/skimmerPrimaryElectronFromDalitzEE.cxx:112:7: warning: Member variable 'skimmerPrimaryElectronFromDalitzEE::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/TableProducer/skimmerPrimaryElectronFromDalitzEE.cxx:113:9: warning: Member variable 'skimmerPrimaryElectronFromDalitzEE::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/TableProducer/skimmerPrimaryElectronFromDalitzEE.cxx:240:27: warning: Identical condition '!track.hasITS()', second condition is always false [identicalConditionAfterEarlyExit]
```

#### `PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx`

```text
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:180:24: style: struct member 'CheckMCV0::mcMotherXYZEtaTglPtProp' is never used. [unusedStructMember]
```

#### `PWGEM/PhotonMeson/Tasks/HeavyNeutralMeson.cxx`

```text
PWGEM/PhotonMeson/Tasks/HeavyNeutralMeson.cxx:510:62: style: Argument 'vGGs' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Tasks/HeavyNeutralMeson.cxx:537:66: style: Argument 'vHNMs' shadows outer member [shadowMember]
PWGEM/PhotonMeson/Tasks/HeavyNeutralMeson.cxx:152:90: style: struct member 'HeavyNeutralMeson::proton' is never used. [unusedStructMember]
PWGEM/PhotonMeson/Tasks/HeavyNeutralMeson.cxx:152:98: style: struct member 'HeavyNeutralMeson::antiproton' is never used. [unusedStructMember]
PWGEM/PhotonMeson/Tasks/HeavyNeutralMeson.cxx:152:110: style: struct member 'HeavyNeutralMeson::deuteron' is never used. [unusedStructMember]
PWGEM/PhotonMeson/Tasks/HeavyNeutralMeson.cxx:152:120: style: struct member 'HeavyNeutralMeson::antideuteron' is never used. [unusedStructMember]
```

#### `PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:119:68: performance: Function parameter 'pairname' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:411:13: style: Variable 'centralities' can be declared as const array [constVariable]
```

#### `PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx`

```text
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:130:65: performance: Function parameter 'detname' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:160:16: style: Variable 'detname' can be declared as reference to const [constVariableReference]
```

#### `PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:134:72: performance: Function parameter 'detname' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:163:16: style: Variable 'detname' can be declared as reference to const [constVariableReference]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:372:13: style: Variable 'centralities' can be declared as const array [constVariable]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:105:30: style: struct member 'SinglePhotonMC::fPHOSCuts' is never used. [unusedStructMember]
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:106:29: style: struct member 'SinglePhotonMC::fEMCCuts' is never used. [unusedStructMember]
```

#### `PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx`

```text
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:134:68: performance: Function parameter 'pairname' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:165:16: style: Variable 'pairname' can be declared as reference to const [constVariableReference]
```

#### `PWGEM/PhotonMeson/Tasks/calibTaskEmc.cxx`

```text
PWGEM/PhotonMeson/Tasks/calibTaskEmc.cxx:249:24: warning: Member variable 'CalibTaskEmc::emcalGeom' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/Tasks/calibTaskEmc.cxx:250:29: warning: Member variable 'CalibTaskEmc::mBadChannels' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/Tasks/calibTaskEmc.cxx:258:43: warning: Member variable 'CalibTaskEmc::lookupTable1D' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/PhotonMeson/Tasks/emcalBcWiseGammaGamma.cxx`

```text
PWGEM/PhotonMeson/Tasks/emcalBcWiseGammaGamma.cxx:81:20: warning: Member variable 'EmcalBcWiseGammaGamma::emcalGeom' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/Tasks/emcalBcWiseGammaGamma.cxx:248:55: style: Variable 'e' can be declared as reference to const [constVariableReference]
```

#### `PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx`

```text
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:109:5: performance: Variable 'pMeson' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:1007:20: style: Condition 'i<180' is always true [knownConditionTrueFalse]
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:935:22: style: Variable 'lvRotationPion' is reassigned a value before the old one has been used. [redundantAssignment]
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:106:27: performance: Function parameter 'p2' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:128:37: performance: Function parameter 'vecGamma' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Tasks/emcalPi0Qc.cxx:975:34: performance: Function parameter 'gamma' should be passed by const reference. [passedByValue]
```

#### `PWGEM/PhotonMeson/Tasks/gammaConversions.cxx`

```text
PWGEM/PhotonMeson/Tasks/gammaConversions.cxx:481:39: style: Parameter 'theContainer' can be declared as reference to const [constParameterReference]
PWGEM/PhotonMeson/Tasks/gammaConversions.cxx:488:42: style: Parameter 'theContainer' can be declared as reference to const [constParameterReference]
```

#### `PWGEM/PhotonMeson/Tasks/pcmQC.cxx`

```text
PWGEM/PhotonMeson/Tasks/pcmQC.cxx:145:7: warning: Member variable 'PCMQC::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/Tasks/pcmQC.cxx:146:9: warning: Member variable 'PCMQC::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/Tasks/pcmQC.cxx:521:20: style: Variable 'leg' can be declared as reference to const [constVariableReference]
```

#### `PWGEM/PhotonMeson/Tasks/pcmQCMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/pcmQCMC.cxx:163:7: warning: Member variable 'PCMQCMC::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/Tasks/pcmQCMC.cxx:164:9: warning: Member variable 'PCMQCMC::d_bz' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGEM/PhotonMeson/Tasks/photonResoTask.cxx`

```text
PWGEM/PhotonMeson/Tasks/photonResoTask.cxx:80:26: style: struct member 'PhotonResoTask::MinEnergy' is never used. [unusedStructMember]
```

#### `PWGEM/PhotonMeson/Tasks/photonhbt.cxx`

```text
PWGEM/PhotonMeson/Tasks/photonhbt.cxx:360:12: warning: Struct 'Photonhbt' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGEM/PhotonMeson/Tasks/photonhbt.cxx:360:12: warning: Struct 'Photonhbt' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
PWGEM/PhotonMeson/Tasks/photonhbt.cxx:1799:13: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGEM/PhotonMeson/Tasks/photonhbt.cxx:1822:13: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:273:24: warning: Member variable 'TaskPi0FlowEMC::emcalGeom' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:274:29: warning: Member variable 'TaskPi0FlowEMC::mBadChannels' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:283:43: warning: Member variable 'TaskPi0FlowEMC::lookupTable1D' has no initializer. [uninitMemberVarNoCtor]
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:805:47: style: Condition 'mesonConfig.enableTanThetadPhi.value' is always true [knownConditionTrueFalse]
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:827:49: style: Condition 'mesonConfig.enableTanThetadPhi.value' is always true [knownConditionTrueFalse]
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:912:47: style: Condition 'mesonConfig.enableTanThetadPhi.value' is always true [knownConditionTrueFalse]
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:944:47: style: Condition 'mesonConfig.enableTanThetadPhi.value' is always true [knownConditionTrueFalse]
PWGEM/PhotonMeson/Tasks/taskPi0FlowEMC.cxx:1472:9: style: 'continue' is redundant since it is the last statement in a loop. [redundantContinue]
```

#### `PWGEM/PhotonMeson/Utils/HNMUtilities.h`

```text
PWGEM/PhotonMeson/Utils/HNMUtilities.h:73:5: performance: Variable 'vGG' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGEM/PhotonMeson/Utils/HNMUtilities.h:71:36: performance: Function parameter 'p2' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Utils/HNMUtilities.h:144:98: performance: Function parameter 'EMCEtaShift' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Utils/HNMUtilities.h:144:133: performance: Function parameter 'EMCPhiShift' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Utils/HNMUtilities.h:163:91: performance: Function parameter 'EMCEtaShift' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Utils/HNMUtilities.h:163:126: performance: Function parameter 'EMCPhiShift' should be passed by const reference. [passedByValue]
PWGEM/PhotonMeson/Utils/HNMUtilities.h:178:48: performance: Function parameter 'vPhotons' should be passed by const reference. [passedByValue]
```

#### `PWGEM/Tasks/phosAlign.cxx`

```text
PWGEM/Tasks/phosAlign.cxx:321:17: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
PWGEM/Tasks/phosAlign.cxx:222:47: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGEM/Tasks/phosAlign.cxx:301:19: performance: Range variable 'pp' should be declared as const reference. [iterateByValue]
```

#### `PWGEM/Tasks/phosCalibration.cxx`

```text
PWGEM/Tasks/phosCalibration.cxx:113:23: warning: Member variable 'phosCalibration::geom' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosCalibration.cxx:64:5: warning: Member variable 'photon::fBC' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosCalibration.cxx:64:5: warning: Member variable 'photon::fabsId' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosCalibration.cxx:64:5: warning: Member variable 'photon::fBad' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosCalibration.cxx:66:14: warning: Member variable 'photon::fBC' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosCalibration.cxx:67:14: warning: Member variable 'photon::fBC' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosCalibration.cxx:379:15: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGEM/Tasks/phosCalibration.cxx:362:17: style: Variable 'el' can be declared as reference to const [constVariableReference]
```

#### `PWGEM/Tasks/phosElId.cxx`

```text
PWGEM/Tasks/phosElId.cxx:203:8: warning: Member variable 'PhosElId::fSigma_dz' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosElId.cxx:203:20: warning: Member variable 'PhosElId::fSigma_dx' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosElId.cxx:1305:8: warning: Member variable 'MassSpectra::fEpSigmaPhos' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosElId.cxx:1170:32: style: Parameter 'mod' can be declared as reference to const [constParameterReference]
```

#### `PWGEM/Tasks/phosNbar.cxx`

```text
PWGEM/Tasks/phosNbar.cxx:154:8: warning: Member variable 'phosNbar::hRePP' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:154:16: warning: Member variable 'phosNbar::hRePM' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:154:24: warning: Member variable 'phosNbar::hMiPP' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:154:32: warning: Member variable 'phosNbar::hMiPM' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:155:8: warning: Member variable 'phosNbar::hSignalSP' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:155:20: warning: Member variable 'phosNbar::hSignalSM' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:155:32: warning: Member variable 'phosNbar::hSignalOther' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:156:8: warning: Member variable 'phosNbar::hRePPDCA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:156:19: warning: Member variable 'phosNbar::hRePMDCA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:156:30: warning: Member variable 'phosNbar::hMiPPDCA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:156:41: warning: Member variable 'phosNbar::hMiPMDCA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:156:52: warning: Member variable 'phosNbar::hRePPCPA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:156:63: warning: Member variable 'phosNbar::hRePMCPA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:156:74: warning: Member variable 'phosNbar::hMiPPCPA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:156:85: warning: Member variable 'phosNbar::hMiPMCPA' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNbar.cxx:325:17: style: Condition '!minimizeCPA(nbar,tr,cpa,vtxV0,m,pt)' is always false [knownConditionTrueFalse]
PWGEM/Tasks/phosNbar.cxx:393:19: style: Condition '!minimizeCPA(nbar,tr,cpa,vtxV0,m,pt)' is always false [knownConditionTrueFalse]
PWGEM/Tasks/phosNbar.cxx:427:19: style: Condition '!minimizeCPA(nbar,tr,cpa,vtxV0,m,pt)' is always false [knownConditionTrueFalse]
PWGEM/Tasks/phosNbar.cxx:496:21: style: Variable 'isColSelected' is reassigned a value before the old one has been used. [redundantAssignment]
PWGEM/Tasks/phosNbar.cxx:272:13: style: Statements following 'continue' will never be executed. [unreachableCode]
PWGEM/Tasks/phosNbar.cxx:388:17: performance: Range variable 'nbarMixEv' should be declared as const reference. [iterateByValue]
PWGEM/Tasks/phosNbar.cxx:421:15: performance: Range variable 'trMixEvent' should be declared as const reference. [iterateByValue]
PWGEM/Tasks/phosNbar.cxx:742:26: style: Parameter 'n' can be declared as reference to const [constParameterReference]
PWGEM/Tasks/phosNbar.cxx:840:29: style: Parameter 'n' can be declared as reference to const [constParameterReference]
```

#### `PWGEM/Tasks/phosNonlin.cxx`

```text
PWGEM/Tasks/phosNonlin.cxx:119:8: warning: Member variable 'PhosNonlin::hMi' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosNonlin.cxx:102:5: warning: Member variable 'Photon::mod' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosNonlin.cxx:118:45: style: struct member 'PhosNonlin::hReMIJ' is never used. [unusedStructMember]
PWGEM/Tasks/phosNonlin.cxx:118:53: style: struct member 'PhosNonlin::hReMKL' is never used. [unusedStructMember]
```

#### `PWGEM/Tasks/phosPi0.cxx`

```text
PWGEM/Tasks/phosPi0.cxx:126:8: warning: Member variable 'PhosPi0::hColl' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:127:8: warning: Member variable 'PhosPi0::hReMod' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:127:17: warning: Member variable 'PhosPi0::hMiMod' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:127:26: warning: Member variable 'PhosPi0::hReAsym' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:127:36: warning: Member variable 'PhosPi0::hMiAsym' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:128:8: warning: Member variable 'PhosPi0::hReAll' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:128:17: warning: Member variable 'PhosPi0::hReDisp' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:128:27: warning: Member variable 'PhosPi0::hReCPV' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:128:36: warning: Member variable 'PhosPi0::hReBoth' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:128:46: warning: Member variable 'PhosPi0::hSignalAll' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:128:59: warning: Member variable 'PhosPi0::hPi0SignalAll' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:128:75: warning: Member variable 'PhosPi0::hPi0SignalCPV' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:128:91: warning: Member variable 'PhosPi0::hPi0SignalDisp' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:129:6: warning: Member variable 'PhosPi0::hPi0SignalBoth' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:129:23: warning: Member variable 'PhosPi0::hMiAll' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:129:32: warning: Member variable 'PhosPi0::hMiDisp' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:129:42: warning: Member variable 'PhosPi0::hMiCPV' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:129:51: warning: Member variable 'PhosPi0::hMiBoth' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:130:8: warning: Member variable 'PhosPi0::hReOneAll' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:130:20: warning: Member variable 'PhosPi0::hReOneDisp' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:130:33: warning: Member variable 'PhosPi0::hReOneCPV' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:130:45: warning: Member variable 'PhosPi0::hReOneBoth' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:130:58: warning: Member variable 'PhosPi0::hMiOneAll' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:130:70: warning: Member variable 'PhosPi0::hMiOneDisp' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:130:83: warning: Member variable 'PhosPi0::hMiOneCPV' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:130:95: warning: Member variable 'PhosPi0::hMiOneBoth' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:131:8: warning: Member variable 'PhosPi0::hReTime12' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:131:20: warning: Member variable 'PhosPi0::hReTime30' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:131:32: warning: Member variable 'PhosPi0::hReTime50' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:131:44: warning: Member variable 'PhosPi0::hReTime100' has no initializer. [uninitMemberVarNoCtor]
PWGEM/Tasks/phosPi0.cxx:694:9: style: Condition '!isSelected' is always false [knownConditionTrueFalse]
PWGEM/Tasks/phosPi0.cxx:449:24: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:522:16: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:631:18: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:747:16: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:777:18: style: Local variable 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:824:25: style: Argument 'pt' shadows outer member [shadowMember]
PWGEM/Tasks/phosPi0.cxx:840:82: style: Parameter 'q' can be declared as reference to const [constParameterReference]
PWGEM/Tasks/phosPi0.cxx:122:60: style: struct member 'PhosPi0::mAmbMixedEvents' is never used. [unusedStructMember]
```

### PWGHF

#### `PWGHF/D2H/Macros/runMassFitter.C`

```text
PWGHF/D2H/Macros/runMassFitter.C:842:3: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `PWGHF/D2H/TableProducer/candidateCreatorLbReduced.cxx`

```text
PWGHF/D2H/TableProducer/candidateCreatorLbReduced.cxx:113:59: style: Argument 'invMassWindowLcPiTolerance' shadows outer member [shadowMember]
```

#### `PWGHF/D2H/TableProducer/dataCreatorJpsiHadReduced.cxx`

```text
PWGHF/D2H/TableProducer/dataCreatorJpsiHadReduced.cxx:1190:16: style: Local variable 'invMassJpsi' shadows outer variable [shadowVariable]
```

#### `PWGHF/D2H/Tasks/taskBsReduced.cxx`

```text
PWGHF/D2H/Tasks/taskBsReduced.cxx:625:17: style: Local variable 'candidateMlScoreSig' shadows outer variable [shadowVariable]
```

#### `PWGHF/D2H/Tasks/taskCharmResoToDTrkReduced.cxx`

```text
PWGHF/D2H/Tasks/taskCharmResoToDTrkReduced.cxx:415:19: style: Condition 'DecayChannel::D0Kplus==DecayChannel::D0Kplus' is always true [knownConditionTrueFalse]
```

#### `PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx`

```text
PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx:460:19: style: Condition 'DecayChannel::DstarK0s==DecayChannel::DstarK0s' is always true [knownConditionTrueFalse]
PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx:464:19: style: Condition 'DecayChannel::DplusK0s==DecayChannel::DplusK0s' is always true [knownConditionTrueFalse]
PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx:468:19: style: Condition 'DecayChannel::DplusLambda==DecayChannel::DplusLambda' is always true [knownConditionTrueFalse]
PWGHF/D2H/Tasks/taskCharmResoToDV0Reduced.cxx:472:19: style: Condition 'DecayChannel::D0Lambda==DecayChannel::D0Lambda' is always true [knownConditionTrueFalse]
```

#### `PWGHF/D2H/Tasks/taskFlowCharmHadrons.cxx`

```text
PWGHF/D2H/Tasks/taskFlowCharmHadrons.cxx:387:37: style: Argument 'qVecDetector' shadows outer member [shadowMember]
PWGHF/D2H/Tasks/taskFlowCharmHadrons.cxx:429:40: style: Argument 'qVecDetector' shadows outer member [shadowMember]
```

#### `PWGHF/D2H/Tasks/taskLbReduced.cxx`

```text
PWGHF/D2H/Tasks/taskLbReduced.cxx:519:25: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
```

#### `PWGHF/D2H/Tasks/taskNetCharmFluctuations.cxx`

```text
PWGHF/D2H/Tasks/taskNetCharmFluctuations.cxx:252:89: style: Parameter 'acceptedCands' can be declared as reference to const [constParameterReference]
PWGHF/D2H/Tasks/taskNetCharmFluctuations.cxx:294:92: style: Parameter 'acceptedCands' can be declared as reference to const [constParameterReference]
```

#### `PWGHF/D2H/Tasks/taskXic0ToXiPi.cxx`

```text
PWGHF/D2H/Tasks/taskXic0ToXiPi.cxx:160:22: style: Local variable 'thnAxisCent' shadows outer variable [shadowVariable]
```

#### `PWGHF/HFC/Macros/DhCorrelationExtraction.cxx`

```text
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:540:11: style: Local variable 'c1D' shadows outer variable [shadowVariable]
```

#### `PWGHF/HFC/Macros/DhCorrelationFitter.cxx`

```text
PWGHF/HFC/Macros/DhCorrelationFitter.cxx:125:12: warning: Class 'DhCorrelationFitter' has dynamic memory/resource allocation(s). The copy constructor is explicitly defaulted but the default copy constructor does not work well. It is recommended to define or delete the copy constructor. [noCopyConstructor]
```

#### `PWGHF/HFC/Macros/FitCorrel.C`

```text
PWGHF/HFC/Macros/FitCorrel.C:268:12: style: Variable 'fFit' can be declared as pointer to const [constVariablePointer]
PWGHF/HFC/Macros/FitCorrel.C:274:14: style: Variable 'tpT' can be declared as pointer to const [constVariablePointer]
```

#### `PWGHF/HFC/TableProducer/correlatorDMesonPairs.cxx`

```text
PWGHF/HFC/TableProducer/correlatorDMesonPairs.cxx:413:37: style: Argument 'selectedD0Candidates' shadows outer member [shadowMember]
```

#### `PWGHF/HFC/TableProducer/correlatorDplusHadrons.cxx`

```text
PWGHF/HFC/TableProducer/correlatorDplusHadrons.cxx:809:23: style: Local variable 'corrBinning' shadows outer member [shadowMember]
```

#### `PWGHF/HFC/TableProducer/correlatorDsHadrons.cxx`

```text
PWGHF/HFC/TableProducer/correlatorDsHadrons.cxx:676:16: style: Local variable 'mcParticle' shadows outer variable [shadowVariable]
```

#### `PWGHF/HFC/TableProducer/correlatorLcHadrons.cxx`

```text
PWGHF/HFC/TableProducer/correlatorLcHadrons.cxx:1010:23: style: Local variable 'corrBinning' shadows outer member [shadowMember]
```

#### `PWGHF/HFC/TableProducer/correlatorXicHadrons.cxx`

```text
PWGHF/HFC/TableProducer/correlatorXicHadrons.cxx:1579:35: style: Iterating over container 'listDaughters' that is always empty. [knownEmptyContainer]
```

#### `PWGHF/HFC/TableProducer/producerCharmHadronsTrackFemtoDream.cxx`

```text
PWGHF/HFC/TableProducer/producerCharmHadronsTrackFemtoDream.cxx:1060:66: style: Argument 'trackCuts' shadows outer member [shadowMember]
```

#### `PWGHF/HFC/Tasks/taskCorrelationDplusHadrons.cxx`

```text
PWGHF/HFC/Tasks/taskCorrelationDplusHadrons.cxx:315:10: style: Local variable 'effD' shadows outer member [shadowMember]
```

#### `PWGHF/HFC/Tasks/taskFlow.cxx`

```text
PWGHF/HFC/Tasks/taskFlow.cxx:1339:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGHF/HFC/Tasks/taskFlow.cxx:1149:111: style: C-style pointer casting [cstyleCast]
PWGHF/HFC/Tasks/taskFlow.cxx:1156:111: style: C-style pointer casting [cstyleCast]
PWGHF/HFC/Tasks/taskFlow.cxx:1163:111: style: C-style pointer casting [cstyleCast]
PWGHF/HFC/Tasks/taskFlow.cxx:1497:62: style: Argument 'sameEvent' shadows outer member [shadowMember]
PWGHF/HFC/Tasks/taskFlow.cxx:1734:83: style: Argument 'sameEvent' shadows outer member [shadowMember]
PWGHF/HFC/Tasks/taskFlow.cxx:1933:65: style: Argument 'sameEvent' shadows outer member [shadowMember]
PWGHF/HFC/Tasks/taskFlow.cxx:2177:86: style: Argument 'sameEvent' shadows outer member [shadowMember]
PWGHF/HFC/Tasks/taskFlow.cxx:2321:70: style: Argument 'sameEvent' shadows outer member [shadowMember]
PWGHF/HFC/Tasks/taskFlow.cxx:2354:15: style: Local variable 'amplitude' shadows outer variable [shadowVariable]
PWGHF/HFC/Tasks/taskFlow.cxx:2381:72: style: Argument 'sameEvent' shadows outer member [shadowMember]
PWGHF/HFC/Tasks/taskFlow.cxx:2524:35: style: Local variable 'tracks1' shadows outer argument [shadowArgument]
PWGHF/HFC/Tasks/taskFlow.cxx:2524:56: style: Local variable 'tracks2' shadows outer argument [shadowArgument]
```

#### `PWGHF/HFL/Tasks/taskSingleMuonMultMc.cxx`

```text
PWGHF/HFL/Tasks/taskSingleMuonMultMc.cxx:470:20: style: Local variable 'pdg' shadows outer member [shadowMember]
PWGHF/HFL/Tasks/taskSingleMuonMultMc.cxx:508:12: style: Local variable 'charge' shadows outer member [shadowMember]
```

#### `PWGHF/Macros/computeFonllPlusPythiaPredictions.C`

```text
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:163:75: performance: Function parameter 'inFileFonllBhad' should be passed by const reference. [passedByValue]
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:163:149: performance: Function parameter 'inFileFonllPromptDzero' should be passed by const reference. [passedByValue]
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:163:185: performance: Function parameter 'inFileFonllPromptDplus' should be passed by const reference. [passedByValue]
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:163:221: performance: Function parameter 'inFileFonllPromptDstarPlus' should be passed by const reference. [passedByValue]
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:163:261: performance: Function parameter 'outFileName' should be passed by const reference. [passedByValue]
```

#### `PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx`

```text
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:621:28: style: Redundant initialization for 'arrMassCharmBaryon'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:882:26: style: Local variable 'kfV0' shadows outer variable [shadowVariable]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:923:26: style: Local variable 'kfOmega' shadows outer variable [shadowVariable]
PWGHF/TableProducer/candidateCreatorXic0Omegac0.cxx:1416:26: style: Local variable 'kfXi' shadows outer variable [shadowVariable]
```

#### `PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx`

```text
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:236:29: warning: Member variable 'HfCandidateCreatorXic0Omegac0Qa::lut' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGHF/TableProducer/candidateSelectorLcToK0sP.cxx`

```text
PWGHF/TableProducer/candidateSelectorLcToK0sP.cxx:242:79: style: Argument 'outputMl' shadows outer member [shadowMember]
```

#### `PWGHF/TableProducer/candidateSelectorToXiPiQa.cxx`

```text
PWGHF/TableProducer/candidateSelectorToXiPiQa.cxx:723:29: style: Redundant initialization for 'inputFeaturesXic0'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGHF/TableProducer/candidateSelectorXicToXiPiPi.cxx`

```text
PWGHF/TableProducer/candidateSelectorXicToXiPiPi.cxx:277:33: style: Argument 'useTpcPidOnly' shadows outer member [shadowMember]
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
PWGJE/Core/JetBkgSubUtils.h:49:3: style: Class 'JetBkgSubUtils' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
```

#### `PWGJE/Core/JetDerivedDataUtilities.h`

```text
PWGJE/Core/JetDerivedDataUtilities.h:734:65: performance: Function parameter 'clusterDefinitions' should be passed by const reference. [passedByValue]
```

#### `PWGJE/Core/JetFindingUtilities.h`

```text
PWGJE/Core/JetFindingUtilities.h:281:138: performance: Function parameter 'jetRadius' should be passed by const reference. [passedByValue]
```

#### `PWGJE/Core/MlResponseHfTagging.h`

```text
PWGJE/Core/MlResponseHfTagging.h:427:253: performance: Function parameter 'tfFuncType' should be passed by const reference. [passedByValue]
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

#### `PWGJE/DataModel/EMCALClusterDefinition.h`

```text
PWGJE/DataModel/EMCALClusterDefinition.h:46:3: warning: Member variable 'EMCALClusterDefinition::algorithm' is not initialized in the constructor. [uninitMemberVar]
PWGJE/DataModel/EMCALClusterDefinition.h:53:5: performance: Variable 'name' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGJE/DataModel/EMCALClusterDefinition.h:113:15: performance: Function 'toString()' should return member 'name' by const reference. [returnByReference]
PWGJE/DataModel/EMCALClusterDefinition.h:48:108: performance: Function parameter 'pName' should be passed by const reference. [passedByValue]
```

#### `PWGJE/JetFinders/jetFinderHF.h`

```text
PWGJE/JetFinders/jetFinderHF.h:241:131: style: Argument 'jetTypeParticleLevel' shadows outer member [shadowMember]
```

#### `PWGJE/JetFinders/jetFinderHFHFBar.h`

```text
PWGJE/JetFinders/jetFinderHFHFBar.h:244:154: style: Argument 'jetTypeParticleLevel' shadows outer member [shadowMember]
```

#### `PWGJE/JetFinders/jetFinderV0.h`

```text
PWGJE/JetFinders/jetFinderV0.h:111:7: warning: Member variable 'JetFinderV0Task::candIndex' has no initializer. [uninitMemberVarNoCtor]
PWGJE/JetFinders/jetFinderV0.h:207:86: style: Argument 'jetTypeParticleLevel' shadows outer member [shadowMember]
```

#### `PWGJE/TableProducer/derivedDataProducer.cxx`

```text
PWGJE/TableProducer/derivedDataProducer.cxx:184:29: warning: Member variable 'JetDerivedDataProducerTask::lut' has no initializer. [uninitMemberVarNoCtor]
PWGJE/TableProducer/derivedDataProducer.cxx:203:7: warning: Member variable 'JetDerivedDataProducerTask::runNumber' has no initializer. [uninitMemberVarNoCtor]
PWGJE/TableProducer/derivedDataProducer.cxx:204:9: warning: Member variable 'JetDerivedDataProducerTask::hadronicRate' has no initializer. [uninitMemberVarNoCtor]
PWGJE/TableProducer/derivedDataProducer.cxx:205:8: warning: Member variable 'JetDerivedDataProducerTask::withCollisionAssociator' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/TableProducer/derivedDataWriter.cxx`

```text
PWGJE/TableProducer/derivedDataWriter.cxx:275:12: warning: Member variable 'JetDerivedDataWriter::precisionPositionMask' has no initializer. [uninitMemberVarNoCtor]
PWGJE/TableProducer/derivedDataWriter.cxx:276:12: warning: Member variable 'JetDerivedDataWriter::precisionMomentumMask' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/TableProducer/diffWakeTreeProducer.cxx`

```text
PWGJE/TableProducer/diffWakeTreeProducer.cxx:236:22: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGJE/TableProducer/diffWakeTreeProducer.cxx:245:22: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGJE/TableProducer/diffWakeTreeProducer.cxx:254:22: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGJE/TableProducer/emcalClusterHadronicCorrectionTask.cxx`

```text
PWGJE/TableProducer/emcalClusterHadronicCorrectionTask.cxx:248:13: style: Redundant initialization for 'corrE'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGJE/TableProducer/emcalCorrectionTask.cxx`

```text
PWGJE/TableProducer/emcalCorrectionTask.cxx:187:24: warning: Member variable 'EmcalCorrectionTask::geometry' has no initializer. [uninitMemberVarNoCtor]
PWGJE/TableProducer/emcalCorrectionTask.cxx:194:28: warning: Member variable 'EmcalCorrectionTask::mArrGainCalibDiff' has no initializer. [uninitMemberVarNoCtor]
PWGJE/TableProducer/emcalCorrectionTask.cxx:1557:119: style: Argument 'runNumber' shadows outer member [shadowMember]
```

#### `PWGJE/TableProducer/emcalMatchedTracksTask.cxx`

```text
PWGJE/TableProducer/emcalMatchedTracksTask.cxx:83:20: style: struct member 'EmcalMatchedTracksTask::mSelectBCIDs' is never used. [unusedStructMember]
```

#### `PWGJE/TableProducer/mcOutlierRejector.cxx`

```text
PWGJE/TableProducer/mcOutlierRejector.cxx:86:109: style: Condition 'selectionObjectPt>ptHatMax*ptHard' is always true [knownConditionTrueFalse]
```

#### `PWGJE/TableProducer/rhoEstimator.cxx`

```text
PWGJE/TableProducer/rhoEstimator.cxx:108:9: warning: Member variable 'RhoEstimatorTask::bkgPhiMax_' has no initializer. [uninitMemberVarNoCtor]
PWGJE/TableProducer/rhoEstimator.cxx:109:9: warning: Member variable 'RhoEstimatorTask::bkgPhiMin_' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/Tasks/bjetTaggingGnn.cxx`

```text
PWGJE/Tasks/bjetTaggingGnn.cxx:181:7: warning: Member variable 'BjetTaggingGnn::trackSelectionBits' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/Tasks/dijetFinderQA.cxx`

```text
PWGJE/Tasks/dijetFinderQA.cxx:75:52: style: Argument 'registry' shadows outer member [shadowMember]
```

#### `PWGJE/Tasks/emcClusterMonitor.cxx`

```text
PWGJE/Tasks/emcClusterMonitor.cxx:241:53: style: Variable 'e' can be declared as reference to const [constVariableReference]
PWGJE/Tasks/emcClusterMonitor.cxx:333:53: style: Variable 'e' can be declared as reference to const [constVariableReference]
```

#### `PWGJE/Tasks/emcTmMonitor.cxx`

```text
PWGJE/Tasks/emcTmMonitor.cxx:496:20: style: Condition 'i<245' is always true [knownConditionTrueFalse]
PWGJE/Tasks/emcTmMonitor.cxx:291:53: style: Variable 'e' can be declared as reference to const [constVariableReference]
```

#### `PWGJE/Tasks/emcalGammaGammaBcWise.cxx`

```text
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:149:20: warning: Member variable 'EmcalGammaGammaBcWise::emcalGeom' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:121:5: performance: Variable 'pMeson' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:78:38: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:79:23: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:83:7: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:105:14: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:119:27: performance: Function parameter 'p2' should be passed by const reference. [passedByValue]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:108:49: style: Variable 'e' can be declared as reference to const [constVariableReference]
```

#### `PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx`

```text
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:226:7: warning: Member variable 'Pi0EnergyScaleCalibTask::NAcceptanceCategories' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:184:5: performance: Variable 'pMeson' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGJE/Tasks/emcalPi0EnergyScaleCalib.cxx:181:27: performance: Function parameter 'p2' should be passed by const reference. [passedByValue]
```

#### `PWGJE/Tasks/fullJetSpectra.cxx`

```text
PWGJE/Tasks/fullJetSpectra.cxx:172:52: style: Argument 'registry' shadows outer member [shadowMember]
```

#### `PWGJE/Tasks/gammaJetTreeProducer.cxx`

```text
PWGJE/Tasks/gammaJetTreeProducer.cxx:570:12: style: Condition 'continueTracing' is always true [knownConditionTrueFalse]
```

#### `PWGJE/Tasks/hadronPhotonCorrelation.cxx`

```text
PWGJE/Tasks/hadronPhotonCorrelation.cxx:108:9: warning: Member variable 'HadronPhotonCorrelation::ptMinTrig' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:109:9: warning: Member variable 'HadronPhotonCorrelation::ptMaxTrig' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:110:9: warning: Member variable 'HadronPhotonCorrelation::ptMinAssoc' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:111:9: warning: Member variable 'HadronPhotonCorrelation::ptMaxAssoc' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:783:9: style: Local variable 'nHadrons' shadows outer member [shadowMember]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:822:9: style: Local variable 'nHadrons' shadows outer member [shadowMember]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:866:9: style: Local variable 'nHadrons' shadows outer member [shadowMember]
PWGJE/Tasks/hadronPhotonCorrelation.cxx:341:27: style: struct member 'HasHasMcParticle::Value' is never used. [unusedStructMember]
```

#### `PWGJE/Tasks/jetBackgroundAnalysis.cxx`

```text
PWGJE/Tasks/jetBackgroundAnalysis.cxx:192:33: style: Condition 'hasLead' is always true [knownConditionTrueFalse]
```

#### `PWGJE/Tasks/jetChCorr.cxx`

```text
PWGJE/Tasks/jetChCorr.cxx:236:19: style: Local variable 'z' shadows outer variable [shadowVariable]
```

#### `PWGJE/Tasks/jetChargedV2.cxx`

```text
PWGJE/Tasks/jetChargedV2.cxx:120:7: warning: Member variable 'JetChargedV2::detId' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetChargedV2.cxx:121:7: warning: Member variable 'JetChargedV2::refAId' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetChargedV2.cxx:122:7: warning: Member variable 'JetChargedV2::refBId' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetChargedV2.cxx:123:7: warning: Member variable 'JetChargedV2::detIdCheck' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetChargedV2.cxx:705:15: style: Local variable 'centrality' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetChargedV2.cxx:801:67: style: Argument 'evtnum' shadows outer member [shadowMember]
PWGJE/Tasks/jetChargedV2.cxx:818:60: style: Argument 'hPtsumSumptFit' shadows outer member [shadowMember]
PWGJE/Tasks/jetChargedV2.cxx:858:66: style: Argument 'hPtsumSumptFitMCP' shadows outer member [shadowMember]
PWGJE/Tasks/jetChargedV2.cxx:1083:63: style: Argument 'fFitModulationRM' shadows outer member [shadowMember]
PWGJE/Tasks/jetChargedV2.cxx:1083:126: style: Argument 'subtractMCPBackground' shadows outer member [shadowMember]
```

#### `PWGJE/Tasks/jetCrossSectionEfficiency.cxx`

```text
PWGJE/Tasks/jetCrossSectionEfficiency.cxx:302:10: style: Variable 'pass' can be declared as const array [constVariable]
PWGJE/Tasks/jetCrossSectionEfficiency.cxx:378:10: style: Variable 'pass' can be declared as const array [constVariable]
```

#### `PWGJE/Tasks/jetDsSpecSubs.cxx`

```text
PWGJE/Tasks/jetDsSpecSubs.cxx:227:17: style: Local variable 'jetR' shadows outer member [shadowMember]
```

#### `PWGJE/Tasks/jetFinderQA.cxx`

```text
PWGJE/Tasks/jetFinderQA.cxx:407:16: style: Local variable 'trackEtaAxis' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetFinderQA.cxx:409:16: style: Local variable 'jetPtAxis' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetFinderQA.cxx:410:16: style: Local variable 'jetPtAxisRhoAreaSub' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetFinderQA.cxx:411:16: style: Local variable 'jetEtaAxis' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetFinderQA.cxx:900:69: style: Argument 'fillHistograms' shadows outer function [shadowFunction]
PWGJE/Tasks/jetFinderQA.cxx:1544:10: style: Local variable 'fillHistograms' shadows outer function [shadowFunction]
```

#### `PWGJE/Tasks/jetFormationTimeReclustering.cxx`

```text
PWGJE/Tasks/jetFormationTimeReclustering.cxx:126:9: warning: Member variable 'JetFormationTimeReclustering::leadingConstituentPt' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetFormationTimeReclustering.cxx:127:9: warning: Member variable 'JetFormationTimeReclustering::ptJet' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetFormationTimeReclustering.cxx:128:9: warning: Member variable 'JetFormationTimeReclustering::phiJet' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetFormationTimeReclustering.cxx:129:9: warning: Member variable 'JetFormationTimeReclustering::etaJet' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/Tasks/jetHadronRecoil.cxx`

```text
PWGJE/Tasks/jetHadronRecoil.cxx:225:50: style: Same expression on both sides of '||'. [duplicateExpression]
```

#### `PWGJE/Tasks/jetOutlierQA.cxx`

```text
PWGJE/Tasks/jetOutlierQA.cxx:92:23: style: struct member 'JetOutlierQATask::jetPtBinsRhoAreaSub' is never used. [unusedStructMember]
```

#### `PWGJE/Tasks/jetPlanarFlow.cxx`

```text
PWGJE/Tasks/jetPlanarFlow.cxx:127:12: warning: Member variable 'JetPlanarFlowTask::precisionMask' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/Tasks/jetShape.cxx`

```text
PWGJE/Tasks/jetShape.cxx:550:21: style: Local variable 'leadJet' shadows outer variable [shadowVariable]
```

#### `PWGJE/Tasks/jetSpectraCharged.cxx`

```text
PWGJE/Tasks/jetSpectraCharged.cxx:404:15: style: Local variable 'centrality' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetSpectraCharged.cxx:1050:15: style: Local variable 'centrality' shadows outer variable [shadowVariable]
PWGJE/Tasks/jetSpectraCharged.cxx:1133:15: style: Local variable 'centrality' shadows outer variable [shadowVariable]
```

#### `PWGJE/Tasks/jetSpectraEseTask.cxx`

```text
PWGJE/Tasks/jetSpectraEseTask.cxx:586:117: style: C-style pointer casting [cstyleCast]
PWGJE/Tasks/jetSpectraEseTask.cxx:597:122: style: C-style pointer casting [cstyleCast]
```

#### `PWGJE/Tasks/jetSubstructure.cxx`

```text
PWGJE/Tasks/jetSubstructure.cxx:106:9: warning: Member variable 'JetSubstructureTask::angularity' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetSubstructure.cxx:107:9: warning: Member variable 'JetSubstructureTask::leadingConstituentPt' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetSubstructure.cxx:108:9: warning: Member variable 'JetSubstructureTask::perpConeRho' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/Tasks/jetSubstructureHF.h`

```text
PWGJE/Tasks/jetSubstructureHF.h:88:9: warning: Member variable 'JetSubstructureHFTask::candMass' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetSubstructureHF.h:111:9: warning: Member variable 'JetSubstructureHFTask::angularity' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetSubstructureHF.h:112:9: warning: Member variable 'JetSubstructureHFTask::leadingConstituentPt' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/jetSubstructureHF.h:113:9: warning: Member variable 'JetSubstructureHFTask::perpConeRho' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/Tasks/jetTaggerHFQA.cxx`

```text
PWGJE/Tasks/jetTaggerHFQA.cxx:660:9: style: Same expression used in consecutive assignments of 'varImpXY' and 'varSigmaImpXY'. [duplicateAssignExpression]
```

#### `PWGJE/Tasks/jetValidationQA.cxx`

```text
PWGJE/Tasks/jetValidationQA.cxx:335:7: warning: Member variable 'mcJetTrackCollisionQa::trackSelection' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGJE/Tasks/nucleiInJets.cxx`

```text
PWGJE/Tasks/nucleiInJets.cxx:2346:13: style: Condition 'isTpcPassed' is always true [knownConditionTrueFalse]
PWGJE/Tasks/nucleiInJets.cxx:2365:15: style: Condition 'isTpcPassed' is always true [knownConditionTrueFalse]
```

#### `PWGJE/Tasks/phiInJets.cxx`

```text
PWGJE/Tasks/phiInJets.cxx:1553:17: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGJE/Tasks/phiInJets.cxx:1083:26: style: Local variable 'lResonance' shadows outer variable [shadowVariable]
```

#### `PWGJE/Tasks/photonChargedTriggerCorrelation.cxx`

```text
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:167:10: warning: Member variable 'PhotonChargedTriggerCorrelation::etaMax' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:208:9: warning: Member variable 'PhotonChargedTriggerCorrelation::h1PtInvEffTrigger' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:209:9: warning: Member variable 'PhotonChargedTriggerCorrelation::h1PtInvEffHadron' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:210:9: warning: Member variable 'PhotonChargedTriggerCorrelation::h1PtInvEffPipm' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:211:9: warning: Member variable 'PhotonChargedTriggerCorrelation::h1PtInvEffPhotonPCM' has no initializer. [uninitMemberVarNoCtor]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:244:7: performance: Variable 'triggerBinValuesZPv' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:245:7: performance: Variable 'triggerBinValuesMult' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:509:65: style: Argument 'pdg' shadows outer member [shadowMember]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:525:62: style: Argument 'pdg' shadows outer member [shadowMember]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:241:81: performance: Function parameter 'binsZPv' should be passed by const reference. [passedByValue]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:241:110: performance: Function parameter 'binsMult' should be passed by const reference. [passedByValue]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:392:29: performance: Function parameter 'name_id' should be passed by const reference. [passedByValue]
PWGJE/Tasks/photonChargedTriggerCorrelation.cxx:447:29: performance: Function parameter 'name_id' should be passed by const reference. [passedByValue]
```

#### `PWGJE/Tasks/photonIsolationQA.cxx`

```text
PWGJE/Tasks/photonIsolationQA.cxx:266:24: style: Argument 'sum_Pt_tracks_in_cone' shadows outer function [shadowFunction]
```

#### `PWGJE/Tasks/recoilJets.cxx`

```text
PWGJE/Tasks/recoilJets.cxx:1393:22: style: Local variable 'jet' shadows outer member [shadowMember]
PWGJE/Tasks/recoilJets.cxx:1627:22: style: Local variable 'jet' shadows outer member [shadowMember]
PWGJE/Tasks/recoilJets.cxx:3405:51: style: Argument 'jet' shadows outer member [shadowMember]
PWGJE/Tasks/recoilJets.cxx:3467:32: style: Argument 'jet' shadows outer member [shadowMember]
PWGJE/Tasks/recoilJets.cxx:2334:25: style: Unused variable: vPhiOfAssociatedTracks [unusedVariable]
```

#### `PWGJE/Tasks/statPromptPhoton.cxx`

```text
PWGJE/Tasks/statPromptPhoton.cxx:1090:36: style: Redundant condition: The condition 'std::fabs(mom1) > 0' is redundant since 'std::fabs(mom1) > 40' is sufficient. [redundantCondition]
PWGJE/Tasks/statPromptPhoton.cxx:954:45: style: Condition 'chargetrigger' is always false [knownConditionTrueFalse]
PWGJE/Tasks/statPromptPhoton.cxx:1461:18: style: Local variable 'pthadsum' shadows outer variable [shadowVariable]
```

#### `PWGJE/Tasks/taskEmcExtensiveMcQa.cxx`

```text
PWGJE/Tasks/taskEmcExtensiveMcQa.cxx:75:24: style: struct member 'TaskEmcExtensiveMcQa::NSM' is never used. [unusedStructMember]
PWGJE/Tasks/taskEmcExtensiveMcQa.cxx:111:22: style: struct member 'TaskEmcExtensiveMcQa::mCellTime' is never used. [unusedStructMember]
```

#### `PWGJE/Tasks/v0QA.cxx`

```text
PWGJE/Tasks/v0QA.cxx:540:62: style: Argument 'eventSelectionBits' shadows outer member [shadowMember]
```

### PWGLF

#### `PWGLF/TableProducer/Common/epvector.cxx`

```text
PWGLF/TableProducer/Common/epvector.cxx:73:43: warning: Member variable 'epvector::offsetFT0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/epvector.cxx:74:43: warning: Member variable 'epvector::offsetFV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/epvector.cxx:270:13: warning: Member variable 'epvector::gainprofile' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/epvector.cxx:271:9: warning: Member variable 'epvector::hrecentere' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/epvector.cxx:272:15: warning: Member variable 'epvector::shiftprofile' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/epvector.cxx:273:15: warning: Member variable 'epvector::shiftprofile2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/epvector.cxx:274:15: warning: Member variable 'epvector::shiftprofile3' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/epvector.cxx:275:15: warning: Member variable 'epvector::shiftprofile4' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/epvector.cxx:276:15: warning: Member variable 'epvector::shiftprofile5' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/epvector.cxx:75:20: style: struct member 'epvector::TrkBPosLabel' is never used. [unusedStructMember]
PWGLF/TableProducer/Common/epvector.cxx:76:20: style: struct member 'epvector::TrkBNegLabel' is never used. [unusedStructMember]
PWGLF/TableProducer/Common/epvector.cxx:77:22: style: struct member 'epvector::qvecRe' is never used. [unusedStructMember]
PWGLF/TableProducer/Common/epvector.cxx:78:22: style: struct member 'epvector::qvecIm' is never used. [unusedStructMember]
PWGLF/TableProducer/Common/epvector.cxx:79:22: style: struct member 'epvector::qvecAmp' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Common/kinkBuilder.cxx`

```text
PWGLF/TableProducer/Common/kinkBuilder.cxx:114:7: warning: Member variable 'kinkCandidate::mothTrackID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/kinkBuilder.cxx:115:7: warning: Member variable 'kinkCandidate::daugTrackID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/kinkBuilder.cxx:116:7: warning: Member variable 'kinkCandidate::collisionID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/kinkBuilder.cxx:118:7: warning: Member variable 'kinkCandidate::mothSign' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/kinkBuilder.cxx:208:7: warning: Member variable 'kinkBuilder::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/kinkBuilder.cxx:209:9: warning: Member variable 'kinkBuilder::mBz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/kinkBuilder.cxx:210:24: warning: Member variable 'kinkBuilder::mBBparamsDaug' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/kinkBuilder.cxx:679:11: style: Variable 'kinkPool' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Common/kinkBuilder.cxx:766:11: style: Variable 'kinkPool' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Common/lfTPCPID.cxx`

```text
PWGLF/TableProducer/Common/lfTPCPID.cxx:92:3: style: Struct 'bbParams' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGLF/TableProducer/Common/lfTPCPID.cxx:393:86: warning: Either the condition '!h' is redundant or there is possible null pointer dereference: h. [nullPointerRedundantCheck]
PWGLF/TableProducer/Common/lfTPCPID.cxx:121:37: performance: Function parameter 'v' should be passed by const reference. [passedByValue]
```

#### `PWGLF/TableProducer/Common/spvector.cxx`

```text
PWGLF/TableProducer/Common/spvector.cxx:302:9: warning: Member variable 'spvector::gainprofile' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/spvector.cxx:303:13: warning: Member variable 'spvector::gainprofilevxy' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/spvector.cxx:309:15: warning: Member variable 'spvector::shiftprofileA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/spvector.cxx:310:15: warning: Member variable 'spvector::shiftprofileC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Common/spvector.cxx:709:45: style: Condition 'check==0' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Common/spvector.cxx:443:40: performance: Searching before insertion is not necessary. Instead of 'runStartTime[currentRunNumber]=timestampzdc' consider using 'runStartTime.try_emplace(currentRunNumber, timestampzdc);'. [stlFindInsert]
```

#### `PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx`

```text
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:169:7: warning: Member variable 'LfTreeCreatorClusterStudies::m_runNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:171:9: warning: Member variable 'LfTreeCreatorClusterStudies::m_d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:241:24: warning: Member variable 'LfTreeCreatorClusterStudies::m_BBparamsDe' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:241:38: warning: Member variable 'LfTreeCreatorClusterStudies::m_BBparamsHe' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:535:28: style: Redundant initialization for 'correctedTpcInnerParam'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx`

```text
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:244:15: warning: Member variable 'decay3bodyBuilder::this3BodyMCInfo' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:247:7: warning: Member variable 'decay3bodyBuilder::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:248:9: warning: Member variable 'decay3bodyBuilder::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:222:9: warning: Member variable 'mc3Bodyinfo::label' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:225:11: warning: Member variable 'mc3Bodyinfo::genCt' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:226:11: warning: Member variable 'mc3Bodyinfo::genPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:227:11: warning: Member variable 'mc3Bodyinfo::genEta' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:228:11: warning: Member variable 'mc3Bodyinfo::genRapidity' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:229:11: warning: Member variable 'mc3Bodyinfo::genMomProton' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:230:11: warning: Member variable 'mc3Bodyinfo::genMomPion' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:231:11: warning: Member variable 'mc3Bodyinfo::genMomDeuteron' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:232:11: warning: Member variable 'mc3Bodyinfo::genPtProton' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:233:11: warning: Member variable 'mc3Bodyinfo::genPtPion' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:234:11: warning: Member variable 'mc3Bodyinfo::genPtDeuteron' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:235:10: warning: Member variable 'mc3Bodyinfo::isReco' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:236:9: warning: Member variable 'mc3Bodyinfo::motherLabel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:237:9: warning: Member variable 'mc3Bodyinfo::motherPdgCode' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:238:9: warning: Member variable 'mc3Bodyinfo::daughterPrPdgCode' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:239:9: warning: Member variable 'mc3Bodyinfo::daughterPiPdgCode' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:240:9: warning: Member variable 'mc3Bodyinfo::daughterDePdgCode' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:241:10: warning: Member variable 'mc3Bodyinfo::isDeuteronPrimary' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:242:10: warning: Member variable 'mc3Bodyinfo::survivedEventSel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:737:31: style: Expression is always true because 'else if' condition is opposite to previous condition at line 735. [multiCondition]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:563:11: style: Condition '!grpmag' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:526:10: style: Local variable 'd_bz' shadows outer member [shadowMember]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:222:9: style: struct member 'mc3Bodyinfo::label' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/deuteronInTriggeredEvents.cxx`

```text
PWGLF/TableProducer/Nuspex/deuteronInTriggeredEvents.cxx:368:11: style: Variable 'mothVtx' can be declared as const array [constVariable]
PWGLF/TableProducer/Nuspex/deuteronInTriggeredEvents.cxx:283:17: style: struct member 'Anonymous1::prefix' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/ebyeMaker.cxx`

```text
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:224:7: warning: Member variable 'EbyeMaker::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:225:9: warning: Member variable 'EbyeMaker::dBz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:226:11: warning: Member variable 'EbyeMaker::nTrackletsColl' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:227:11: warning: Member variable 'EbyeMaker::nTracksColl' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:228:11: warning: Member variable 'EbyeMaker::nChPartGen' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:229:7: warning: Member variable 'EbyeMaker::nTracksCollFull' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:309:29: warning: Member variable 'EbyeMaker::ptMin' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:310:29: warning: Member variable 'EbyeMaker::ptTof' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:311:29: warning: Member variable 'EbyeMaker::ptMax' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:312:29: warning: Member variable 'EbyeMaker::nSigmaTpcCutLow' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:313:29: warning: Member variable 'EbyeMaker::nSigmaTpcCutUp' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:666:34: style: Redundant condition: trackPt>ptTof[iP]. 'trackPt<=ptTof[iP] || (trackPt>ptTof[iP] && hasTof)' is equivalent to 'trackPt<=ptTof[iP] || hasTof' [redundantCondition]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:1016:81: style: Redundant condition: kINT7Intervals. '!A || (A && B)' is equivalent to '!A || B' [redundantCondition]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:948:14: style: Local variable 'genPt' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:934:85: performance: Function parameter 'v0' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:958:102: performance: Function parameter 'trk' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:686:28: style: Unused variable: trkId [unusedVariable]
```

#### `PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx`

```text
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:353:7: warning: Member variable 'he3HadronFemto::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:354:9: warning: Member variable 'he3HadronFemto::mDbz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:337:26: warning: Member variable 'He3HadronParams::betheBlochParams' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:338:26: warning: Member variable 'He3HadronParams::betheBlochCorrectionParams' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:342:26: warning: Member variable 'He3HadronParams::hePidTrkPtParams' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:343:26: warning: Member variable 'He3HadronParams::hePidTrkPParams' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:557:112: style: Same expression in both branches of ternary operator. [duplicateExpressionTernary]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:1289:14: style: Local variable 'collision' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:348:20: style: struct member 'he3HadronFemto::mRecoCollisionIDs' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:261:17: style: struct member 'Anonymous0::prefix' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/he3LambdaAnalysis.cxx`

```text
PWGLF/TableProducer/Nuspex/he3LambdaAnalysis.cxx:160:25: warning: Member variable 'he3LambdaAnalysis::mBBparamsHe' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Nuspex/hyhe4builder.cxx`

```text
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:102:7: warning: Member variable 'hyhefourbuilder::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:103:9: warning: Member variable 'hyhefourbuilder::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:104:9: warning: Member variable 'hyhefourbuilder::maxSnp' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:105:9: warning: Member variable 'hyhefourbuilder::maxStep' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:183:5: warning: Member variable 'hyhefourbuilder::hyHe4Candidate' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:104:9: style: struct member 'hyhefourbuilder::maxSnp' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:105:9: style: struct member 'hyhefourbuilder::maxStep' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:180:11: style: struct member 'Anonymous0::decayRadius' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:181:11: style: struct member 'Anonymous0::massHyHe4' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:182:11: style: struct member 'Anonymous0::massAntiHyHe4' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:268:3: warning: Member variable 'DaughterKf::dcaToPv' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:268:3: warning: Member variable 'DaughterKf::dcaToPvXY' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:268:3: warning: Member variable 'DaughterKf::dcaToPvZ' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:268:3: warning: Member variable 'DaughterKf::active' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:565:8: warning: Member variable 'HypKfRecoTask::collHasCandidate' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:565:26: warning: Member variable 'HypKfRecoTask::collHasMcTrueCandidate' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:565:50: warning: Member variable 'HypKfRecoTask::collPassedEvSel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:565:67: warning: Member variable 'HypKfRecoTask::activeCascade' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:565:82: warning: Member variable 'HypKfRecoTask::isMC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:566:11: warning: Member variable 'HypKfRecoTask::mcCollTableIndex' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:567:7: warning: Member variable 'HypKfRecoTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:567:19: warning: Member variable 'HypKfRecoTask::occupancy' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:568:9: warning: Member variable 'HypKfRecoTask::dBz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:246:20: performance: Function 'getV0daughters()' should return member 'v0DaughterVec' by const reference. [returnByReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:223:28: performance: Function parameter 'name_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:223:80: performance: Function parameter 'daughters_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:223:109: performance: Function parameter 'daughterTrackSigns_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:223:147: performance: Function parameter 'v0DaughterVec_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:230:28: performance: Function parameter 'name_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:230:97: performance: Function parameter 'daughters_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:230:126: performance: Function parameter 'daughterTrackSigns_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:235:49: performance: Function parameter 'daughters_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:235:78: performance: Function parameter 'daughterTrackSigns_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:235:116: performance: Function parameter 'v0DaughterVec_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:268:84: performance: Function parameter 'vtx_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:293:96: performance: Function parameter 'daughters_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:350:34: performance: Function parameter 'vtx' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:478:86: performance: Function parameter 'nonV0daughters_' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:1146:138: performance: Function parameter 'trackIds' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:388:40: style: Parameter 'cand' can be declared as reference to const [constParameterReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:478:63: style: Parameter 'vecs' can be declared as reference to const [constParameterReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:1127:77: style: Parameter 'settings' can be declared as reference to const [constParameterReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:314:22: style: Variable 'daughter' can be declared as pointer to const [constVariableReference]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:891:23: style: Variable 'hyperNuc' can be declared as pointer to const [constVariablePointer]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:266:8: style: struct member 'DaughterKf::active' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:542:38: style: struct member 'HypKfRecoTask::metadata' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:559:48: style: struct member 'HypKfRecoTask::cascadeHyperNuclei' is never used. [unusedStructMember]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:565:67: style: struct member 'HypKfRecoTask::activeCascade' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:59:3: warning: Member variable 'HyperNucleus::cent' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:59:3: warning: Member variable 'HyperNucleus::occu' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:59:3: warning: Member variable 'HyperNucleus::runNumber' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:228:8: warning: Member variable 'HypKfTreeCreator::isMC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:251:21: style: Condition 'isMC' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:275:21: style: Condition 'isMC' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:466:38: performance: Function parameter 'vec' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:473:39: performance: Function parameter 'vec' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:441:54: style: Parameter 'posVec' can be declared as reference to const [constParameterReference]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:406:31: style: Unused variable: hypNucDaughter [unusedVariable]
```

#### `PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:142:7: warning: Member variable 'hyperCandidate::heTrackID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:143:7: warning: Member variable 'hyperCandidate::piTrackID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:151:24: warning: Member variable 'hyperCandidate::momHe3' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:152:24: warning: Member variable 'hyperCandidate::momPi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:153:24: warning: Member variable 'hyperCandidate::decVtx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:154:24: warning: Member variable 'hyperCandidate::gMom' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:155:24: warning: Member variable 'hyperCandidate::gMomHe3' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:156:24: warning: Member variable 'hyperCandidate::gDecVtx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:276:7: warning: Member variable 'hyperRecoTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:277:9: warning: Member variable 'hyperRecoTask::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:278:24: warning: Member variable 'hyperRecoTask::mBBparamsHe' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:411:7: warning: Member variable 'HyperkinkRecoTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:412:9: warning: Member variable 'HyperkinkRecoTask::mBz' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:156:7: warning: Member variable 'LnnCandidate::posTrackID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:157:7: warning: Member variable 'LnnCandidate::negTrackID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:170:24: warning: Member variable 'LnnCandidate::mom3H' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:171:24: warning: Member variable 'LnnCandidate::momPi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:172:24: warning: Member variable 'LnnCandidate::decVtx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:173:24: warning: Member variable 'LnnCandidate::gMom' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:174:24: warning: Member variable 'LnnCandidate::gMom3H' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:175:24: warning: Member variable 'LnnCandidate::gMomPi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:176:24: warning: Member variable 'LnnCandidate::gDecVtx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:282:7: warning: Member variable 'lnnRecoTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:283:9: warning: Member variable 'lnnRecoTask::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:284:24: warning: Member variable 'lnnRecoTask::mBBparams3H' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:502:13: style: Variable 'h3Rigidity' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:503:13: style: Variable 'piRigidity' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx`

```text
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:401:11: style: Variable 'mothVtx' can be declared as const array [constVariable]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:312:17: style: struct member 'Anonymous1::prefix' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:115:7: warning: Member variable 'reduced3bodyCreator::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:116:9: warning: Member variable 'reduced3bodyCreator::mBz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:368:18: style: Expression is always true because 'else if' condition is opposite to previous condition at line 365. [multiCondition]
```

#### `PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx`

```text
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:423:22: style: Local variable 'collision' shadows outer argument [shadowArgument]
```

#### `PWGLF/TableProducer/QC/nucleiQC.cxx`

```text
PWGLF/TableProducer/QC/nucleiQC.cxx:171:24: warning: Member variable 'nucleiQC::mDcaInfo' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/QC/nucleiQC.cxx:166:38: style: struct member 'nucleiQC::mNucleiCandidates' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx`

```text
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:127:9: warning: Member variable 'heptaquarktable::centrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:376:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:408:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:437:9: style: Condition 'keepEventDoubleHQ' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:437:40: style: Condition 'numberPhi>1' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:437:60: style: Condition 'numberLambda>0' is always true [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx`

```text
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:498:23: style: Condition 'i<360/0.1' is always false [knownConditionTrueFalse]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:213:16: style: Local variable 'pT' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:391:17: style: Local variable 'pT' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:447:54: style: Argument 'ccdbApi' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:447:136: performance: Function parameter 'ccdbPath' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:529:10: style: struct member 'f1protonreducedtable::massF1' is never used. [unusedStructMember]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:530:10: style: struct member 'f1protonreducedtable::masskKs0' is never used. [unusedStructMember]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:531:10: style: struct member 'f1protonreducedtable::pT' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Resonances/filterf1proton.cxx`

```text
PWGLF/TableProducer/Resonances/filterf1proton.cxx:179:16: style: Local variable 'pT' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:322:17: style: Local variable 'pT' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:378:54: style: Argument 'ccdbApi' shadows outer member [shadowMember]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:378:136: performance: Function parameter 'ccdbPath' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:406:10: style: struct member 'filterf1proton::massF1' is never used. [unusedStructMember]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:407:10: style: struct member 'filterf1proton::masskKs0' is never used. [unusedStructMember]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:408:10: style: struct member 'filterf1proton::pT' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Resonances/resonanceInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:68:7: warning: Member variable 'ResonanceInitializer::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:69:7: warning: Member variable 'ResonanceInitializer::multEstimator' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:70:9: warning: Member variable 'ResonanceInitializer::dBz' has no initializer. [uninitMemberVarNoCtor]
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

#### `PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:66:7: warning: Member variable 'ResonanceModuleInitializer::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:67:7: warning: Member variable 'ResonanceModuleInitializer::multEstimator' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:68:9: warning: Member variable 'ResonanceModuleInitializer::dBz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:69:9: warning: Member variable 'ResonanceModuleInitializer::centrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:349:23: style: Condition 'i<360/0.1' is always false [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx`

```text
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:108:9: warning: Member variable 'lambdalambdatable::centrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:240:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:262:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:276:9: style: Condition 'keepEventLL' is always true [knownConditionTrueFalse]
```

#### `PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:148:5: warning: Member variable 'cascadeMLSelectionTreeCreator::cascadeCandidate' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:326:16: style: Variable 'casc' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:333:16: style: Variable 'casc' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Strangeness/cascadeflow.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:571:15: warning: Member variable 'cascadeFlow::shiftprofile' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:572:15: warning: Member variable 'cascadeFlow::shiftprofileFT0C' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:573:15: warning: Member variable 'cascadeFlow::shiftprofileFV0A' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:574:15: warning: Member variable 'cascadeFlow::shiftprofileFT0A' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:575:15: warning: Member variable 'cascadeFlow::shiftprofileTPCL' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:576:15: warning: Member variable 'cascadeFlow::shiftprofileTPCR' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:643:9: warning: Member variable 'cascadeFlow::hAcceptanceXi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:644:9: warning: Member variable 'cascadeFlow::hAcceptanceOmega' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:645:9: warning: Member variable 'cascadeFlow::hAcceptanceLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:646:9: warning: Member variable 'cascadeFlow::hAcceptancePrimaryLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:649:9: warning: Member variable 'cascadeFlow::hReso' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:652:9: warning: Member variable 'cascadeFlow::hCentWeight' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:428:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:431:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:585:75: style: Argument 'shiftprofile' shadows outer member [shadowMember]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1233:13: style: Variable 'sigmaRangeXi' can be declared as const array [constVariable]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1234:13: style: Variable 'sigmaRangeOmega' can be declared as const array [constVariable]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1531:26: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1532:29: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1534:30: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1856:26: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1857:29: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1859:30: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2237:25: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2241:25: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2245:25: style: float result is assigned to double variable. If the variable is double to avoid loss of information, then you have loss of information. [truncLongCastAssignment]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:571:15: style: struct member 'cascadeFlow::shiftprofile' is never used. [unusedStructMember]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:577:15: style: struct member 'cascadeFlow::fullCCDBShiftCorrPath' is never used. [unusedStructMember]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2135:24: style: Unused variable: bdtScore [unusedVariable]
```

#### `PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:91:14: warning: Member variable 'cascademcbuilder::thisInfo' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:68:9: warning: Member variable 'mcCascinfo::label' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:69:9: warning: Member variable 'mcCascinfo::motherLabel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:70:9: warning: Member variable 'mcCascinfo::mcCollision' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:71:9: warning: Member variable 'mcCascinfo::pdgCode' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:72:9: warning: Member variable 'mcCascinfo::pdgCodeMother' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:73:9: warning: Member variable 'mcCascinfo::pdgCodeV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:74:9: warning: Member variable 'mcCascinfo::pdgCodePositive' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:75:9: warning: Member variable 'mcCascinfo::pdgCodeNegative' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:76:9: warning: Member variable 'mcCascinfo::pdgCodeBachelor' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:77:10: warning: Member variable 'mcCascinfo::isPhysicalPrimary' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:81:26: warning: Member variable 'mcCascinfo::xyz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:82:26: warning: Member variable 'mcCascinfo::lxyz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:83:26: warning: Member variable 'mcCascinfo::posP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:84:26: warning: Member variable 'mcCascinfo::negP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:85:26: warning: Member variable 'mcCascinfo::bachP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:86:26: warning: Member variable 'mcCascinfo::momentum' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:87:9: warning: Member variable 'mcCascinfo::mcParticlePositive' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:88:9: warning: Member variable 'mcCascinfo::mcParticleNegative' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:89:9: warning: Member variable 'mcCascinfo::mcParticleBachelor' has no initializer. [uninitMemberVarNoCtor]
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

#### `PWGLF/TableProducer/Strangeness/cascademlselection.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:78:7: warning: Member variable 'cascademlselection::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Strangeness/cascderivedqaanalysis.cxx`

```text
PWGLF/TableProducer/Strangeness/cascderivedqaanalysis.cxx:56:8: warning: Member variable 'CascDerivedQAanalysis::isMC' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:80:7: warning: Member variable 'doubleCascTreeCreator::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx`

```text
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:249:9: warning: Member variable 'HStrangeCorrelationFilter::hK0ShortMean' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:250:9: warning: Member variable 'HStrangeCorrelationFilter::hK0ShortWidth' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:251:9: warning: Member variable 'HStrangeCorrelationFilter::hLambdaMean' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:252:9: warning: Member variable 'HStrangeCorrelationFilter::hLambdaWidth' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:253:9: warning: Member variable 'HStrangeCorrelationFilter::hXiMean' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:254:9: warning: Member variable 'HStrangeCorrelationFilter::hXiWidth' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:255:9: warning: Member variable 'HStrangeCorrelationFilter::hOmegaMean' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:256:9: warning: Member variable 'HStrangeCorrelationFilter::hOmegaWidth' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:259:7: warning: Member variable 'HStrangeCorrelationFilter::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:268:18: warning: Member variable 'HStrangeCorrelationFilter::thisTrigg' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:304:7: warning: Member variable 'lambdajetpolarizationions::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:305:9: warning: Member variable 'lambdajetpolarizationions::magField' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:580:12: warning: Member variable 'CutLabel::enabled' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:1174:11: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:306:38: style: struct member 'lambdajetpolarizationions::metadata' is never used. [unusedStructMember]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:156:5: warning: Member variable 'lambdakzeroMLSelectionTreeCreator::Candidate' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:283:16: style: Variable 'cand' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:291:16: style: Variable 'cand' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:168:7: warning: Member variable 'lambdakzerofinder::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:169:9: warning: Member variable 'lambdakzerofinder::d_bz' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:119:26: warning: Member variable 'mcV0info::xyz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:120:26: warning: Member variable 'mcV0info::posP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:121:26: warning: Member variable 'mcV0info::negP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:122:26: warning: Member variable 'mcV0info::momentum' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:197:70: style: Argument 'Feature_SelMask' shadows outer member [shadowMember]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:233:16: style: Variable 'v0' can be declared as reference to const [constVariableReference]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:244:16: style: Variable 'v0' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Strangeness/sigma0builder.cxx`

```text
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:1340:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:2783:23: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/TableProducer/Strangeness/stracents.cxx`

```text
PWGLF/TableProducer/Strangeness/stracents.cxx:145:7: warning: Member variable 'straCents::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/stracents.cxx:146:8: warning: Member variable 'straCents::lCalibLoaded' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/stracents.cxx:147:13: warning: Member variable 'straCents::hVtxZFV0A' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/stracents.cxx:148:13: warning: Member variable 'straCents::hVtxZFT0A' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/stracents.cxx:149:13: warning: Member variable 'straCents::hVtxZFT0C' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/stracents.cxx:150:13: warning: Member variable 'straCents::hVtxZFDDA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/stracents.cxx:152:13: warning: Member variable 'straCents::hVtxZFDDC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/stracents.cxx:153:13: warning: Member variable 'straCents::hVtxZNTracks' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:153:24: warning: Member variable 'CandidateV0::mompos' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:154:24: warning: Member variable 'CandidateV0::momneg' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:155:24: warning: Member variable 'CandidateV0::momposMC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:156:24: warning: Member variable 'CandidateV0::momnegMC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:191:7: warning: Member variable 'StrangeTreeCreator::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:192:9: warning: Member variable 'StrangeTreeCreator::mBz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:512:85: performance: Function parameter 'v0cand' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:773:85: performance: Function parameter 'v0' should be passed by const reference. [passedByValue]
```

#### `PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:487:7: warning: Member variable 'StrangenessBuilder::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:578:14: warning: Member variable 'StrangenessBuilder::thisCascInfo' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:546:26: warning: Member variable 'mcV0info::xyz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:547:26: warning: Member variable 'mcV0info::posP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:548:26: warning: Member variable 'mcV0info::negP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:549:26: warning: Member variable 'mcV0info::momentum' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:555:9: warning: Member variable 'mcCascinfo::label' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:556:9: warning: Member variable 'mcCascinfo::motherLabel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:557:9: warning: Member variable 'mcCascinfo::mcCollision' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:558:9: warning: Member variable 'mcCascinfo::pdgCode' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:559:9: warning: Member variable 'mcCascinfo::pdgCodeMother' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:560:9: warning: Member variable 'mcCascinfo::pdgCodeV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:561:9: warning: Member variable 'mcCascinfo::pdgCodePositive' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:562:9: warning: Member variable 'mcCascinfo::pdgCodeNegative' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:563:9: warning: Member variable 'mcCascinfo::pdgCodeBachelor' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:564:10: warning: Member variable 'mcCascinfo::isPhysicalPrimary' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:568:26: warning: Member variable 'mcCascinfo::xyz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:569:26: warning: Member variable 'mcCascinfo::lxyz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:570:26: warning: Member variable 'mcCascinfo::posP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:571:26: warning: Member variable 'mcCascinfo::negP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:572:26: warning: Member variable 'mcCascinfo::bachP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:573:26: warning: Member variable 'mcCascinfo::momentum' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:574:9: warning: Member variable 'mcCascinfo::mcParticlePositive' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:575:9: warning: Member variable 'mcCascinfo::mcParticleNegative' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:576:9: warning: Member variable 'mcCascinfo::mcParticleBachelor' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:687:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:229:8: warning: Member variable 'strangenesstofpid::nSigmaCalibLoaded' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:248:7: warning: Member variable 'strangenesstofpid::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:249:9: warning: Member variable 'strangenesstofpid::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:250:9: warning: Member variable 'strangenesstofpid::maxSnp' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:251:9: warning: Member variable 'strangenesstofpid::maxStep' has no initializer. [uninitMemberVarNoCtor]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1357:36: style: Variable 'casctof.nSigmaXiLaPi' is reassigned a value before the old one has been used. [redundantAssignment]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1361:36: style: Variable 'casctof.nSigmaOmLaPi' is reassigned a value before the old one has been used. [redundantAssignment]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1467:36: style: Variable 'casctof.nSigmaXiLaPi' is reassigned a value before the old one has been used. [redundantAssignment]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1471:36: style: Variable 'casctof.nSigmaOmLaPi' is reassigned a value before the old one has been used. [redundantAssignment]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1301:16: style: Local variable 'successPropag' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1438:16: style: Local variable 'successPropag' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1575:16: style: Local variable 'successPropag' shadows outer variable [shadowVariable]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:1685:64: performance: Searching before insertion is not necessary. Instead of 'mapCollisionTime[track.collisionId()]=track.tofEvTime()' consider using 'mapCollisionTime.try_emplace(track.collisionId(), track.tofEvTime());'. [stlFindInsert]
```

#### `PWGLF/TableProducer/Strangeness/v0selector.cxx`

```text
PWGLF/TableProducer/Strangeness/v0selector.cxx:103:45: performance: Function parameter 'ptBins' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Strangeness/v0selector.cxx:117:32: performance: Function parameter 'values' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Strangeness/v0selector.cxx:117:59: performance: Function parameter 'mincuts' should be passed by const reference. [passedByValue]
PWGLF/TableProducer/Strangeness/v0selector.cxx:117:87: performance: Function parameter 'maxcuts' should be passed by const reference. [passedByValue]
```

#### `PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:1627:14: warning: Member variable 'EvSelStep::enabled' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:1629:20: warning: Member variable 'EvSelStep::bin' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:2207:14: warning: Member variable 'EvSelStep::enabled' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:2209:23: warning: Member variable 'EvSelStep::bin' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:2514:14: warning: Member variable 'EvSelStep::enabled' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:2516:23: warning: Member variable 'EvSelStep::bin' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:1427:21: style: Redundant condition: useEvSel. '!A || (A && B)' is equivalent to '!A || B' [redundantCondition]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:1519:19: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:2089:21: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:2165:19: style: Redundant condition: useEvSel. '!useEvSel || (useEvSel && collision.sel8())' is equivalent to '!useEvSel || collision.sel8()' [redundantCondition]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:3181:25: style: Condition 'countedPrimary' is always true [knownConditionTrueFalse]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:3184:25: style: Condition 'countedPrimary' is always true [knownConditionTrueFalse]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:467:13: style: Local variable 'x' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:512:15: style: Local variable 'x' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:542:15: style: Local variable 'x' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:1347:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:1348:13: style: Local variable 'x' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:1396:13: style: Local variable 'x' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:298:24: style: struct member 'PseudorapidityDensityMFT::OrphanAmbDegree' is never used. [unusedStructMember]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:299:24: style: struct member 'PseudorapidityDensityMFT::NonAmbiguousAmbDegree' is never used. [unusedStructMember]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:304:10: style: struct member 'EvSelStep::enabled' is never used. [unusedStructMember]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:305:14: style: struct member 'EvSelStep::bit' is never used. [unusedStructMember]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:306:19: style: struct member 'EvSelStep::bin' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:258:9: warning: Member variable 'FlattenictyPikp::magField' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:893:11: style: Condition '!fullPathCalibDeDxMip.empty()' is always true [knownConditionTrueFalse]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:910:11: style: Condition '!fullPathCalibDeDxPlateau.empty()' is always true [knownConditionTrueFalse]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:2595:78: style: Argument 'runNumber' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:321:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:322:13: style: Local variable 'x' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:375:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:376:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:251:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:252:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:174:12: style: Local variable 'hstat' shadows outer variable [shadowVariable]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:175:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:226:7: warning: Member variable 'UccZdc::currentRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:364:13: style: Local variable 'x' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx`

```text
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:429:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:435:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:451:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:457:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:475:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:481:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:497:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:503:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:521:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:527:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:543:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:549:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:566:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:572:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:588:13: style: Condition 'hmpidAbs8cm' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:594:13: style: Condition 'hmpidAbs4cm' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx`

```text
PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx:76:17: style: struct member 'Anonymous0::prefix' is never used. [unusedStructMember]
PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx:108:17: style: struct member 'Anonymous1::prefix' is never used. [unusedStructMember]
PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx:118:17: style: struct member 'Anonymous2::prefix' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Nuspex/NucleiHistTask.cxx`

```text
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:125:25: style: Local variable 'ptBinning' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx`

```text
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:140:7: warning: Member variable 'AngularCorrelationsInJets::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:1358:25: style: Local variable 'index' shadows outer variable [shadowVariable]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:171:20: style: struct member 'AngularCorrelationsInJets::eventSelection' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Nuspex/antinucleiInJets.cxx`

```text
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:228:9: warning: Member variable 'AntinucleiInJets::primaryAntiprotons' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:229:9: warning: Member variable 'AntinucleiInJets::primaryAntiLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:230:9: warning: Member variable 'AntinucleiInJets::primaryAntiSigma' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:231:9: warning: Member variable 'AntinucleiInJets::primaryAntiXi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:232:9: warning: Member variable 'AntinucleiInJets::primaryAntiOmega' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:233:9: warning: Member variable 'AntinucleiInJets::antiprotonsInsideJets' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:234:9: warning: Member variable 'AntinucleiInJets::antiprotonsPerpCone' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:763:97: style: Argument 'mRand' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:1159:65: style: Argument 'fphiCutLow' shadows outer member [shadowMember]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:1159:88: style: Argument 'fphiCutHigh' shadows outer member [shadowMember]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:1427:73: style: Argument 'fphiCutLow' shadows outer member [shadowMember]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:1427:96: style: Argument 'fphiCutHigh' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx`

```text
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:170:7: warning: Member variable 'HadronNucleiCorrelation::nBinspT' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:171:9: warning: Member variable 'HadronNucleiCorrelation::hEffpTEta_proton' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:172:9: warning: Member variable 'HadronNucleiCorrelation::hEffpTEta_antiproton' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:173:9: warning: Member variable 'HadronNucleiCorrelation::hEffpTEta_deuteron' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:174:9: warning: Member variable 'HadronNucleiCorrelation::hEffpTEta_antideuteron' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:1819:30: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:175:7: warning: Member variable 'hypertritonAnalysis::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:176:9: warning: Member variable 'hypertritonAnalysis::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:194:34: warning: Member variable 'hypertritonAnalysis::stats' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:195:36: warning: Member variable 'hypertritonAnalysis::evselstats' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Nuspex/lfNucleiBATask.cxx`

```text
PWGLF/Tasks/Nuspex/lfNucleiBATask.cxx:3494:29: style: Local variable 'pdgMom' shadows outer variable [shadowVariable]
PWGLF/Tasks/Nuspex/lfNucleiBATask.cxx:3496:31: style: Local variable 'ptMom' shadows outer variable [shadowVariable]
PWGLF/Tasks/Nuspex/lfNucleiBATask.cxx:3591:31: style: Local variable 'pdgMom' shadows outer variable [shadowVariable]
PWGLF/Tasks/Nuspex/lfNucleiBATask.cxx:3593:33: style: Local variable 'ptMom' shadows outer variable [shadowVariable]
PWGLF/Tasks/Nuspex/lfNucleiBATask.cxx:3750:29: style: Local variable 'pdgMom' shadows outer variable [shadowVariable]
PWGLF/Tasks/Nuspex/lfNucleiBATask.cxx:3752:31: style: Local variable 'ptMom' shadows outer variable [shadowVariable]
PWGLF/Tasks/Nuspex/lfNucleiBATask.cxx:260:24: style: struct member 'lfNucleiBATask::PDGHyperTriton' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Nuspex/multiplicityPt.cxx`

```text
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:212:27: style: struct member 'MultiplicityPt::CentClasses' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Nuspex/nucleiEbye.cxx`

```text
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:82:9: warning: Member variable 'CandidateV0::pt' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:83:9: warning: Member variable 'CandidateV0::eta' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:84:9: warning: Member variable 'CandidateV0::mass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:85:9: warning: Member variable 'CandidateV0::cpa' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:86:9: warning: Member variable 'CandidateV0::dcav0daugh' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:87:9: warning: Member variable 'CandidateV0::dcav0pv' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:94:9: warning: Member variable 'CandidateTrack::pt' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:95:9: warning: Member variable 'CandidateTrack::eta' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:105:7: warning: Member variable 'nucleiEbye::nSubsamples' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:170:29: warning: Member variable 'nucleiEbye::ptMin' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:171:29: warning: Member variable 'nucleiEbye::ptTof' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:172:29: warning: Member variable 'nucleiEbye::ptMax' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:173:29: warning: Member variable 'nucleiEbye::nSigmaTpcCutLow' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:174:29: warning: Member variable 'nucleiEbye::nSigmaTpcCutUp' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:175:29: warning: Member variable 'nucleiEbye::tofMassMax' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:548:173: style: Condition 'candidateV0s[0].globalIndexPos==-999' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:548:139: style: Same expression on both sides of '&&'. [duplicateExpression]
```

#### `PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx`

```text
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:237:8: warning: Member variable 'NucleitpcPbPb::collHasCandidate' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:237:26: warning: Member variable 'NucleitpcPbPb::collPassedEvSel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:238:7: warning: Member variable 'NucleitpcPbPb::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:238:19: warning: Member variable 'NucleitpcPbPb::occupancy' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:239:9: warning: Member variable 'NucleitpcPbPb::dBz' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Nuspex/piKpRAA.cxx`

```text
PWGLF/Tasks/Nuspex/piKpRAA.cxx:377:7: warning: Member variable 'PiKpRAA::currentRunNumberNchSel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:378:7: warning: Member variable 'PiKpRAA::currentRunNumberPhiSel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:114:26: style: struct member 'PiKpRAA::kMinPtNchSel' is never used. [unusedStructMember]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:115:26: style: struct member 'PiKpRAA::kMaxPtNchSel' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx`

```text
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:86:7: warning: Member variable 'KinkCandidate::mothTrackID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:87:7: warning: Member variable 'KinkCandidate::daugTrackID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:88:7: warning: Member variable 'KinkCandidate::collisionID' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:90:7: warning: Member variable 'KinkCandidate::mothSign' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:145:7: warning: Member variable 'KinkBuilder::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:146:9: warning: Member variable 'KinkBuilder::mBz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:147:24: warning: Member variable 'KinkBuilder::mBBparamsDaug' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:196:9: style: Condition 'kaontopologhy' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:274:11: style: Variable 'kinkPool' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Tasks/Nuspex/spectraTOF.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTOF.cxx:2150:15: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:2715:29: style: Same expression on both sides of '&&' because 'hasParticleInFT0C' and 'hasParticleInFT0A' represent the same value. [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/QC/efficiencyQA.cxx`

```text
PWGLF/Tasks/QC/efficiencyQA.cxx:190:7: warning: Member variable 'efficiencyQA::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/efficiencyQA.cxx:191:9: warning: Member variable 'efficiencyQA::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/efficiencyQA.cxx:716:34: style: Local variable 'dcaInfo' shadows outer variable [shadowVariable]
PWGLF/Tasks/QC/efficiencyQA.cxx:553:32: style: Local variable 'dcaInfo' shadows outer variable [shadowVariable]
PWGLF/Tasks/QC/efficiencyQA.cxx:606:21: style: Local variable 'nCand' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/QC/findableStudy.cxx`

```text
PWGLF/Tasks/QC/findableStudy.cxx:83:12: warning: Member variable 'findableStudy::maskTopological' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/findableStudy.cxx:84:12: warning: Member variable 'findableStudy::maskTrackProperties' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/findableStudy.cxx:86:12: warning: Member variable 'findableStudy::maskK0ShortSpecific' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/findableStudy.cxx:87:12: warning: Member variable 'findableStudy::maskLambdaSpecific' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/findableStudy.cxx:88:12: warning: Member variable 'findableStudy::maskAntiLambdaSpecific' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/findableStudy.cxx:90:12: warning: Member variable 'findableStudy::maskSelectionK0Short' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/findableStudy.cxx:91:12: warning: Member variable 'findableStudy::maskSelectionLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/findableStudy.cxx:92:12: warning: Member variable 'findableStudy::maskSelectionAntiLambda' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/QC/kfStrangenessStudy.cxx`

```text
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:71:29: warning: Member variable 'kfStrangenessStudy::lut' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:89:24: warning: Member variable 'kfStrangenessStudy::vtxRec' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:89:32: warning: Member variable 'kfStrangenessStudy::vtxRecKF' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:90:24: warning: Member variable 'kfStrangenessStudy::vtxRecErr' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:90:35: warning: Member variable 'kfStrangenessStudy::vtxRecErrKF' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:91:24: warning: Member variable 'kfStrangenessStudy::vtxRecV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:91:34: warning: Member variable 'kfStrangenessStudy::vtxRecKFV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:92:24: warning: Member variable 'kfStrangenessStudy::vtxRecErrV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:92:37: warning: Member variable 'kfStrangenessStudy::vtxRecErrKFV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:106:24: warning: Member variable 'kfStrangenessStudy::momProtonRecIU' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:107:24: warning: Member variable 'kfStrangenessStudy::momPionRecIU' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:108:24: warning: Member variable 'kfStrangenessStudy::momProtonRecIUErr' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:109:24: warning: Member variable 'kfStrangenessStudy::momPionRecIUErr' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:110:24: warning: Member variable 'kfStrangenessStudy::momProtonRec' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:111:24: warning: Member variable 'kfStrangenessStudy::momPionRec' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:112:24: warning: Member variable 'kfStrangenessStudy::momProtonRecErr' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:113:24: warning: Member variable 'kfStrangenessStudy::momPionRecErr' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:114:24: warning: Member variable 'kfStrangenessStudy::posProtonRec' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:115:24: warning: Member variable 'kfStrangenessStudy::posPionRec' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:116:24: warning: Member variable 'kfStrangenessStudy::posProtonRecErr' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:117:24: warning: Member variable 'kfStrangenessStudy::posPionRecErr' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:118:24: warning: Member variable 'kfStrangenessStudy::posProtonRecIU' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:119:24: warning: Member variable 'kfStrangenessStudy::posPionRecIU' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:120:24: warning: Member variable 'kfStrangenessStudy::posBachRecIU' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:126:24: warning: Member variable 'kfStrangenessStudy::vtxGen' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:127:24: warning: Member variable 'kfStrangenessStudy::vtxGenV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:128:24: warning: Member variable 'kfStrangenessStudy::prodVtxGen' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:130:24: warning: Member variable 'kfStrangenessStudy::momProtonGen' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:131:24: warning: Member variable 'kfStrangenessStudy::momPionGen' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/QC/mcParticlePrediction.cxx`

```text
PWGLF/Tasks/QC/mcParticlePrediction.cxx:75:26: style: struct member 'Estimators::ZEM1' is never used. [unusedStructMember]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:76:26: style: struct member 'Estimators::ZEM2' is never used. [unusedStructMember]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:77:26: style: struct member 'Estimators::ZPA' is never used. [unusedStructMember]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:78:26: style: struct member 'Estimators::ZPC' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/QC/resonanceqa.cxx`

```text
PWGLF/Tasks/QC/resonanceqa.cxx:122:10: warning: Member variable 'resonanceqa::rapidity' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/resonanceqa.cxx:123:10: warning: Member variable 'resonanceqa::genMass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/resonanceqa.cxx:123:19: warning: Member variable 'resonanceqa::recMass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/resonanceqa.cxx:123:28: warning: Member variable 'resonanceqa::resolution' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/resonanceqa.cxx:128:19: warning: Member variable 'resonanceqa::pvec0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/resonanceqa.cxx:129:19: warning: Member variable 'resonanceqa::pvec1' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/resonanceqa.cxx:130:19: warning: Member variable 'resonanceqa::pvec1_roat' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/resonanceqa.cxx:123:10: style: struct member 'resonanceqa::genMass' is never used. [unusedStructMember]
PWGLF/Tasks/QC/resonanceqa.cxx:123:28: style: struct member 'resonanceqa::resolution' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/QC/straRecoStudy.cxx`

```text
PWGLF/Tasks/QC/straRecoStudy.cxx:331:36: warning: Member variable 'straRecoStudy::evselstats' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/QC/straRecoStudy.cxx:693:16: style: Variable 'casc' can be declared as reference to const [constVariableReference]
PWGLF/Tasks/QC/straRecoStudy.cxx:700:16: style: Variable 'casc' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Tasks/QC/strangenessTrackingQC.cxx`

```text
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:56:9: style: struct member 'miniCasc::phi' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/QC/v0assoqa.cxx`

```text
PWGLF/Tasks/QC/v0assoqa.cxx:69:7: warning: Member variable 'v0assoqa::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx`

```text
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:303:9: warning: Member variable 'Chargedkstaranalysis::centrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:605:9: warning: Member variable 'Chargedkstaranalysis::lMultiplicity' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:847:38: style: Redundant condition: doprocessMC. '!doprocessMC || (doprocessMC && mcCfgs.doBkgMc)' is equivalent to '!doprocessMC || mcCfgs.doBkgMc' [redundantCondition]
```

#### `PWGLF/Tasks/Resonances/chk892Flow.cxx`

```text
PWGLF/Tasks/Resonances/chk892Flow.cxx:268:7: warning: Member variable 'Chk892Flow::lDetId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chk892Flow.cxx:269:7: warning: Member variable 'Chk892Flow::lRefAId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chk892Flow.cxx:270:7: warning: Member variable 'Chk892Flow::lRefBId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chk892Flow.cxx:272:7: warning: Member variable 'Chk892Flow::lQvecDetInd' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chk892Flow.cxx:273:7: warning: Member variable 'Chk892Flow::lQvecRefAInd' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chk892Flow.cxx:274:7: warning: Member variable 'Chk892Flow::lQvecRefBInd' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chk892Flow.cxx:276:9: warning: Member variable 'Chk892Flow::lCentrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chk892Flow.cxx:1027:20: style: Local variable 'lPhiMinusPsiKstar' shadows outer variable [shadowVariable]
PWGLF/Tasks/Resonances/chk892Flow.cxx:1028:20: style: Local variable 'resoFlowValue' shadows outer variable [shadowVariable]
PWGLF/Tasks/Resonances/chk892Flow.cxx:91:40: style: struct member 'Chk892Flow::hN1NoCut' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/chk892Flow.cxx:92:40: style: struct member 'Chk892Flow::hN1Pass' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/chk892Flow.cxx:94:32: style: struct member 'Chk892Flow::cutTag' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/chk892Flow.cxx:101:27: style: struct member 'Chk892Flow::NCuts' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/chk892LI.cxx`

```text
PWGLF/Tasks/Resonances/chk892LI.cxx:264:9: warning: Member variable 'Chk892LI::lCentrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chk892LI.cxx:819:21: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:940:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:963:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1089:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1139:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1212:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1262:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1564:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892LI.cxx:1573:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Resonances/chk892pp.cxx`

```text
PWGLF/Tasks/Resonances/chk892pp.cxx:255:9: warning: Member variable 'Chk892pp::lCentrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/chk892pp.cxx:731:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892pp.cxx:784:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892pp.cxx:809:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892pp.cxx:829:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892pp.cxx:955:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892pp.cxx:992:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892pp.cxx:1059:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892pp.cxx:1098:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/chk892pp.cxx:1391:19: style: Local variable 'lCentrality' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Resonances/cksspinalignder.cxx`

```text
PWGLF/Tasks/Resonances/cksspinalignder.cxx:188:37: style: Argument 'pion' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Resonances/doublephimeson.cxx`

```text
PWGLF/Tasks/Resonances/doublephimeson.cxx:351:35: style: Condition 'ptcand>=0.5' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:505:25: style: Condition 'ptcand>=1.0' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:542:25: style: Condition 'ptcand>=0.4' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:554:20: style: Condition 'ptcand>=0.5' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:585:25: style: Condition 'ptcand>=0.4' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:609:22: style: Condition 'ptcand>=0.5' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:667:25: style: Condition 'ptcand>0.5f' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/doublephimeson.cxx:2216:26: style: Local variable 'pair' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx`

```text
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:201:7: warning: Member variable 'F0980pbpbanalysis::detId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:202:7: warning: Member variable 'F0980pbpbanalysis::refAId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:203:7: warning: Member variable 'F0980pbpbanalysis::refBId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:205:7: warning: Member variable 'F0980pbpbanalysis::qVecDetInd' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:206:7: warning: Member variable 'F0980pbpbanalysis::qVecRefAInd' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:207:7: warning: Member variable 'F0980pbpbanalysis::qVecRefBInd' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:209:10: warning: Member variable 'F0980pbpbanalysis::eventPlaneDet' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:210:10: warning: Member variable 'F0980pbpbanalysis::eventPlaneRefA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:211:10: warning: Member variable 'F0980pbpbanalysis::eventPlaneRefB' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:213:9: warning: Member variable 'F0980pbpbanalysis::centrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:215:10: warning: Member variable 'F0980pbpbanalysis::angle' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:216:10: warning: Member variable 'F0980pbpbanalysis::relPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:217:10: warning: Member variable 'F0980pbpbanalysis::relPhiRot' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:218:10: warning: Member variable 'F0980pbpbanalysis::relPhiMix' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:221:10: warning: Member variable 'F0980pbpbanalysis::massPtl' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:585:40: style: Local variable 'angle' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:724:14: style: Local variable 'eventPlaneDet' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:215:10: style: struct member 'F0980pbpbanalysis::angle' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/f1protoncorrelation.cxx`

```text
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:527:9: warning: Member variable 'f1protoncorrelation::combinedTPC' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Resonances/higherMassResonances.cxx`

```text
PWGLF/Tasks/Resonances/higherMassResonances.cxx:216:9: warning: Member variable 'HigherMassResonances::theta2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:231:7: warning: Member variable 'HigherMassResonances::detId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:232:7: warning: Member variable 'HigherMassResonances::refAId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:233:7: warning: Member variable 'HigherMassResonances::refBId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:493:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:508:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:521:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:573:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:588:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:601:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:869:29: style: Argument 'mother' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:869:43: style: Argument 'multiplicity' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:869:66: style: Argument 'daughter1' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:869:86: style: Argument 'daughter2' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:869:102: style: Argument 'isMix' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1196:18: style: Local variable 'theta2' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1364:18: style: Local variable 'theta2' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1484:26: style: Local variable 'deltaMass' shadows outer variable [shadowVariable]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1685:10: style: Local variable 'multiplicityGen' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1756:10: style: Local variable 'multiplicity' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:2025:18: style: Local variable 'theta2' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:2098:24: style: Local variable 'deltaMass' shadows outer variable [shadowVariable]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1407:32: style: Parameter 'pair' can be declared as reference to const [constParameterReference]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1803:16: style: Variable 'nTPCSigmaPos1' can be declared as const array [constVariable]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1804:16: style: Variable 'nTPCSigmaNeg1' can be declared as const array [constVariable]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1805:16: style: Variable 'nTPCSigmaPos2' can be declared as const array [constVariable]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:1806:16: style: Variable 'nTPCSigmaNeg2' can be declared as const array [constVariable]
```

#### `PWGLF/Tasks/Resonances/highmasslambda.cxx`

```text
PWGLF/Tasks/Resonances/highmasslambda.cxx:67:7: warning: Member variable 'highmasslambda::multEstimator' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/highmasslambda.cxx:554:10: warning: Member variable 'highmasslambda::v2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/highmasslambda.cxx:554:14: warning: Member variable 'highmasslambda::v2Rot' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/highmasslambda.cxx:640:31: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Resonances/highmasslambda.cxx:67:7: style: struct member 'highmasslambda::multEstimator' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/highmasslambdasvx.cxx`

```text
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:66:7: warning: Member variable 'highmasslambdasvx::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:67:7: warning: Member variable 'highmasslambdasvx::multEstimator' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:68:9: warning: Member variable 'highmasslambdasvx::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:73:29: warning: Member variable 'highmasslambdasvx::lut' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:521:10: warning: Member variable 'highmasslambdasvx::v2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:521:14: warning: Member variable 'highmasslambdasvx::v2Rot' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:66:7: style: struct member 'highmasslambdasvx::mRunNumber' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:67:7: style: struct member 'highmasslambdasvx::multEstimator' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:68:9: style: struct member 'highmasslambdasvx::d_bz' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/k1analysis.cxx`

```text
PWGLF/Tasks/Resonances/k1analysis.cxx:258:9: warning: Member variable 'K1analysis::lCentrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/k1analysis.cxx:90:13: style: struct member 'K1analysis::nSteps' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/k892hadronphoton.cxx`

```text
PWGLF/Tasks/Resonances/k892hadronphoton.cxx:582:9: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Resonances/k892hadronphotonBkg.cxx`

```text
PWGLF/Tasks/Resonances/k892hadronphotonBkg.cxx:381:9: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx`

```text
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:217:9: warning: Member variable 'kaonkaonAnalysisRun3::theta2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:205:16: style: Condition 'isMC' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:290:30: style: Argument 'daughter1' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:290:51: style: Argument 'daughter2' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:290:72: style: Argument 'mother' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:290:105: style: Argument 'isMix' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:216:10: style: struct member 'kaonkaonAnalysisRun3::rapidity' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:216:25: style: struct member 'kaonkaonAnalysisRun3::mass' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:216:35: style: struct member 'kaonkaonAnalysisRun3::massrotation1' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:216:54: style: struct member 'kaonkaonAnalysisRun3::massrotation2' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:216:73: style: struct member 'kaonkaonAnalysisRun3::pT' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/kstar892LightIon.cxx`

```text
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:909:27: warning: Member variable 'Kstar892LightIon::theta2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:911:10: warning: Member variable 'Kstar892LightIon::genMass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:911:19: warning: Member variable 'Kstar892LightIon::recMass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:911:28: warning: Member variable 'Kstar892LightIon::recpt' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:931:18: style: Condition 'isMix' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:915:30: style: Argument 'daughter1' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:915:51: style: Argument 'daughter2' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:915:72: style: Argument 'mother' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:915:86: style: Argument 'centrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:915:103: style: Argument 'isMix' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:2050:11: style: Local variable 'centrality' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:2561:15: style: Local variable 'pdg' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:1341:32: style: Parameter 'pair' can be declared as reference to const [constParameterReference]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:1420:32: style: Parameter 'pair' can be declared as reference to const [constParameterReference]
```

#### `PWGLF/Tasks/Resonances/kstarFlowv1.cxx`

```text
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:283:28: style: Condition '!track2pion' is always false [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Resonances/kstarInOO.cxx`

```text
PWGLF/Tasks/Resonances/kstarInOO.cxx:1059:18: style: Condition 'RT' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Resonances/kstarpbpb.cxx`

```text
PWGLF/Tasks/Resonances/kstarpbpb.cxx:500:10: warning: Member variable 'kstarpbpb::v2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:500:14: warning: Member variable 'kstarpbpb::v2Rot' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:510:9: warning: Member variable 'kstarpbpb::hweight' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:603:28: style: Condition '!track2pion' is always false [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Resonances/kstarqa.cxx`

```text
PWGLF/Tasks/Resonances/kstarqa.cxx:1024:24: warning: Member variable 'Kstarqa::pvec0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstarqa.cxx:1025:24: warning: Member variable 'Kstarqa::pvec1' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstarqa.cxx:1052:29: warning: Member variable 'Kstarqa::theta2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/kstarqa.cxx:1089:20: style: Condition 'isMix' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/kstarqa.cxx:600:7: style: Statements following 'return' will never be executed. [unreachableCode]
PWGLF/Tasks/Resonances/kstarqa.cxx:1058:30: style: Argument 'daughter1' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstarqa.cxx:1058:51: style: Argument 'daughter2' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstarqa.cxx:1058:72: style: Argument 'mother' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstarqa.cxx:1058:86: style: Argument 'multiplicity' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstarqa.cxx:1058:105: style: Argument 'isMix' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstarqa.cxx:1944:11: style: Local variable 'multiplicity' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstarqa.cxx:2849:11: style: Local variable 'multiplicity' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/kstarqa.cxx:1320:32: style: Parameter 'pair' can be declared as reference to const [constParameterReference]
PWGLF/Tasks/Resonances/kstarqa.cxx:1422:32: style: Parameter 'pair' can be declared as reference to const [constParameterReference]
PWGLF/Tasks/Resonances/kstarqa.cxx:2661:32: style: Parameter 'pair' can be declared as reference to const [constParameterReference]
PWGLF/Tasks/Resonances/kstarqa.cxx:1024:24: style: struct member 'Kstarqa::pvec0' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/kstarqa.cxx:1025:24: style: struct member 'Kstarqa::pvec1' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/lambda1405analysis.cxx`

```text
PWGLF/Tasks/Resonances/lambda1405analysis.cxx:472:51: style: Argument 'lambda1405Cand' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/lambda1405analysis.cxx:742:18: style: Local variable 'lambda1405Cand' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/lambda1405analysis.cxx:905:26: style: Local variable 'lambda1405Cand' shadows outer member [shadowMember]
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

#### `PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:228:9: warning: Member variable 'Lstaranalysis::centrality' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Resonances/lambdav2.cxx`

```text
PWGLF/Tasks/Resonances/lambdav2.cxx:52:7: warning: Member variable 'lambdav2::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/lambdav2.cxx:53:7: warning: Member variable 'lambdav2::multEstimator' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/lambdav2.cxx:54:9: warning: Member variable 'lambdav2::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/lambdav2.cxx:52:7: style: struct member 'lambdav2::mRunNumber' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/lambdav2.cxx:53:7: style: struct member 'lambdav2::multEstimator' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/lambdav2.cxx:54:9: style: struct member 'lambdav2::d_bz' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/lstarpbpbv2.cxx`

```text
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:469:28: style: Condition '!track2proton' is always false [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Resonances/omega2012Analysis.cxx`

```text
PWGLF/Tasks/Resonances/omega2012Analysis.cxx:689:24: warning: Member variable 'SelectedXiCandidate::daughterIds' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/omega2012Analysis.cxx:695:24: warning: Member variable 'SelectedK0sCandidate::daughterIds' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:8: warning: Member variable 'PhianalysisTHnSparse::produceTrue' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:21: warning: Member variable 'PhianalysisTHnSparse::produceLikesign' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:38: warning: Member variable 'PhianalysisTHnSparse::produceQA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:49: warning: Member variable 'PhianalysisTHnSparse::produceStats' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:63: warning: Member variable 'PhianalysisTHnSparse::produceRotational' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:82: warning: Member variable 'PhianalysisTHnSparse::dataQA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:90: warning: Member variable 'PhianalysisTHnSparse::MCTruthQA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:101: warning: Member variable 'PhianalysisTHnSparse::globalTrack' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:114: warning: Member variable 'PhianalysisTHnSparse::inelGrater0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:584:58: style: Argument 'mother' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:157:90: style: struct member 'PhianalysisTHnSparse::MCTruthQA' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/phianalysisrun3.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:115:10: warning: Member variable 'phianalysisrun3::rapidity' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:116:10: warning: Member variable 'phianalysisrun3::genMass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:116:19: warning: Member variable 'phianalysisrun3::recMass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:116:28: warning: Member variable 'phianalysisrun3::resolution' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:120:19: warning: Member variable 'phianalysisrun3::pvec0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:121:19: warning: Member variable 'phianalysisrun3::pvec1' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:122:19: warning: Member variable 'phianalysisrun3::pvec1rotation' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:106:16: style: Condition 'isMC' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:116:28: style: struct member 'phianalysisrun3::resolution' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:300:10: warning: Member variable 'Phianalysisrun3pbpb::rapidity' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:301:10: warning: Member variable 'Phianalysisrun3pbpb::genMass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:301:19: warning: Member variable 'Phianalysisrun3pbpb::recMass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:301:28: warning: Member variable 'Phianalysisrun3pbpb::resolution' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:307:19: warning: Member variable 'Phianalysisrun3pbpb::pvec0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:308:19: warning: Member variable 'Phianalysisrun3pbpb::pvec1' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:309:19: warning: Member variable 'Phianalysisrun3pbpb::pvec1rotation' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:196:16: style: Condition 'isMC' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:340:56: style: Argument 'pid' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:616:15: style: Local variable 'track1Sign' shadows outer variable [shadowVariable]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:642:15: style: Local variable 'track1Sign' shadows outer variable [shadowVariable]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:1950:34: style: Local variable 'pvec0' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:1951:34: style: Local variable 'pvec1' shadows outer member [shadowMember]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:301:28: style: struct member 'Phianalysisrun3pbpb::resolution' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:305:10: style: struct member 'Phianalysisrun3pbpb::massrotation' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/phianalysisrun3pbpb.cxx:309:19: style: struct member 'Phianalysisrun3pbpb::pvec1rotation' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/phiflowder.cxx`

```text
PWGLF/Tasks/Resonances/phiflowder.cxx:153:32: performance: Searching before insertion is not necessary. Instead of 'uniqueKPlus[kPlusId]={phiCand.d1Px(),phiCand.d1Py(),phiCand.d1Pz(),kPlusMask}' consider using 'uniqueKPlus.try_emplace(kPlusId, {phiCand.d1Px(),phiCand.d1Py(),phiCand.d1Pz(),kPlusMask});'. [stlFindInsert]
PWGLF/Tasks/Resonances/phiflowder.cxx:183:34: performance: Searching before insertion is not necessary. Instead of 'uniqueKMinus[kMinusId]={phiCand.d2Px(),phiCand.d2Py(),phiCand.d2Pz(),kMinusMask}' consider using 'uniqueKMinus.try_emplace(kMinusId, {phiCand.d2Px(),phiCand.d2Py(),phiCand.d2Pz(),kMinusMask});'. [stlFindInsert]
```

#### `PWGLF/Tasks/Resonances/phipbpb.cxx`

```text
PWGLF/Tasks/Resonances/phipbpb.cxx:70:7: warning: Member variable 'phipbpb::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phipbpb.cxx:71:7: warning: Member variable 'phipbpb::multEstimator' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phipbpb.cxx:72:9: warning: Member variable 'phipbpb::d_bz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phipbpb.cxx:546:9: warning: Member variable 'phipbpb::hweight' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phipbpb.cxx:70:7: style: struct member 'phipbpb::mRunNumber' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/phipbpb.cxx:71:7: style: struct member 'phipbpb::multEstimator' is never used. [unusedStructMember]
PWGLF/Tasks/Resonances/phipbpb.cxx:72:9: style: struct member 'phipbpb::d_bz' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx`

```text
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:78:9: warning: Member variable 'phispectrapbpbqa::hTPCCallib' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:79:9: warning: Member variable 'phispectrapbpbqa::hTOFCallib' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:462:23: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Resonances/rho770analysis.cxx`

```text
PWGLF/Tasks/Resonances/rho770analysis.cxx:217:18: style: Expression is always true because 'else if' condition is opposite to previous condition at line 214. [multiCondition]
PWGLF/Tasks/Resonances/rho770analysis.cxx:246:18: style: Expression is always true because 'else if' condition is opposite to previous condition at line 243. [multiCondition]
```

#### `PWGLF/Tasks/Resonances/rhoanalysis.cxx`

```text
PWGLF/Tasks/Resonances/rhoanalysis.cxx:141:24: warning: Member variable 'rhoanalysis::pvec0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/rhoanalysis.cxx:142:24: warning: Member variable 'rhoanalysis::pvec1' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Resonances/rhoanalysis.cxx:147:10: warning: Member variable 'rhoanalysis::rapidity' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Resonances/sigma.cxx`

```text
PWGLF/Tasks/Resonances/sigma.cxx:322:14: style: Variable 'nTPCSigmaPos' can be declared as const array [constVariable]
PWGLF/Tasks/Resonances/sigma.cxx:323:14: style: Variable 'nTPCSigmaNeg' can be declared as const array [constVariable]
PWGLF/Tasks/Resonances/sigma.cxx:402:16: style: Variable 'nTPCSigmaPos' can be declared as const array [constVariable]
PWGLF/Tasks/Resonances/sigma.cxx:403:16: style: Variable 'nTPCSigmaNeg' can be declared as const array [constVariable]
```

#### `PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx`

```text
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:75:7: warning: Member variable 'CascadeAnalysisLightIonsDerivedData::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:1064:11: style: Condition 'isPhysPrim' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Strangeness/cascadecorrelations.cxx`

```text
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:651:9: warning: Member variable 'CascadeCorrelations::hEffXiMin' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:652:9: warning: Member variable 'CascadeCorrelations::hEffXiPlus' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:653:9: warning: Member variable 'CascadeCorrelations::hEffOmegaMin' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:654:9: warning: Member variable 'CascadeCorrelations::hEffOmegaPlus' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Strangeness/cascpolsp.cxx`

```text
PWGLF/Tasks/Strangeness/cascpolsp.cxx:434:12: style: Redundant initialization for 'tagb'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:279:54: style: Argument 'Lambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:280:54: style: Argument 'AntiLambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:296:10: style: Local variable 'fourVecDauCM' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:297:10: style: Local variable 'phiangle' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Strangeness/cascpostprocessing.cxx`

```text
PWGLF/Tasks/Strangeness/cascpostprocessing.cxx:486:18: style: Condition '!isXi' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1019:9: style: Assignment of function parameter has no effect outside the function. [uselessAssignmentArg]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:245:12: warning: Member variable 'Derivedcascadeanalysis::selectionCheckMask' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:246:10: warning: Member variable 'Derivedcascadeanalysis::selectionCheck' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:825:9: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1415:13: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1423:13: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:931:15: style: Local variable 'cut' shadows outer variable [shadowVariable]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1060:81: style: Argument 'selectionCheckMask' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:1072:83: style: Argument 'selectionCheckMask' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:250:37: style: struct member 'Derivedcascadeanalysis::kCharge' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:105:8: warning: Member variable 'derivedlambdakzeroanalysis::isRun3' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:314:7: warning: Member variable 'derivedlambdakzeroanalysis::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:315:9: warning: Member variable 'derivedlambdakzeroanalysis::magField' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:439:12: warning: Member variable 'derivedlambdakzeroanalysis::maskTopological' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:440:12: warning: Member variable 'derivedlambdakzeroanalysis::maskTopoNoV0Radius' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:441:12: warning: Member variable 'derivedlambdakzeroanalysis::maskTopoNoDCANegToPV' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:442:12: warning: Member variable 'derivedlambdakzeroanalysis::maskTopoNoDCAPosToPV' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:443:12: warning: Member variable 'derivedlambdakzeroanalysis::maskTopoNoCosPA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:444:12: warning: Member variable 'derivedlambdakzeroanalysis::maskTopoNoDCAV0Dau' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:445:12: warning: Member variable 'derivedlambdakzeroanalysis::maskTrackProperties' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:447:12: warning: Member variable 'derivedlambdakzeroanalysis::maskK0ShortSpecific' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:448:12: warning: Member variable 'derivedlambdakzeroanalysis::maskLambdaSpecific' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:449:12: warning: Member variable 'derivedlambdakzeroanalysis::maskAntiLambdaSpecific' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:451:12: warning: Member variable 'derivedlambdakzeroanalysis::maskSelectionK0Short' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:452:12: warning: Member variable 'derivedlambdakzeroanalysis::maskSelectionLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:453:12: warning: Member variable 'derivedlambdakzeroanalysis::maskSelectionAntiLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:455:12: warning: Member variable 'derivedlambdakzeroanalysis::secondaryMaskSelectionLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:456:12: warning: Member variable 'derivedlambdakzeroanalysis::secondaryMaskSelectionAntiLambda' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:450:11: style: Condition 'isCascade' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:460:11: style: Condition 'isCascade' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:450:11: style: Condition 'isCascade' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:460:11: style: Condition 'isCascade' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:440:9: style: Condition 'isCascade' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:440:9: style: Condition 'isCascade' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:426:9: style: Condition 'isCascade' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:426:9: style: Condition 'isCascade' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:406:9: style: Condition 'isCascade' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:406:9: style: Condition 'isCascade' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:355:9: style: Condition 'isCascade' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:355:9: style: Condition 'isCascade' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:448:35: style: The comparison 'kXiPartID >= kFirstCascadePartID' is always true because 'kXiPartID' and 'kFirstCascadePartID' represent the same value. [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:436:35: style: The comparison 'kXiPartID >= kFirstCascadePartID' is always true because 'kXiPartID' and 'kFirstCascadePartID' represent the same value. [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:419:35: style: The comparison 'kXiPartID >= kFirstCascadePartID' is always true because 'kXiPartID' and 'kFirstCascadePartID' represent the same value. [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:388:35: style: The comparison 'kXiPartID >= kFirstCascadePartID' is always true because 'kXiPartID' and 'kFirstCascadePartID' represent the same value. [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:354:35: style: The comparison 'kXiPartID >= kFirstCascadePartID' is always true because 'kXiPartID' and 'kFirstCascadePartID' represent the same value. [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:1224:16: style: Redundant initialization for 'selGapSide'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:1286:16: style: Redundant initialization for 'selGapSide'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:472:41: style: Argument 'histos' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:446:53: style: Argument 'histos' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:434:52: style: Argument 'histos' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:417:46: style: Argument 'histos' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:386:46: style: Argument 'histos' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:352:45: style: Argument 'histos' shadows outer member [shadowMember]
```

#### `PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:316:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyTrigger' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:317:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyTriggerMult' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:318:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyTriggerMultVsPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:319:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyPion' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:320:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyK0Short' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:321:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyK0ShortMultVsPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:322:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:323:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyLambdaMultVsPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:324:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyAntiLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:325:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyAntiLambdaMultVsPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:326:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyXiMinus' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:327:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyXiMinusMultVsPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:328:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyXiPlus' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:329:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyXiPlusMultVsPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:330:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyOmegaMinus' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:331:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyOmegaMinusMultVsPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:332:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyOmegaPlus' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:333:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyOmegaPlusMultVsPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:334:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyHadron' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:335:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyHadronMult' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:336:9: warning: Member variable 'HStrangeCorrelation::hPurityHadron' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:337:9: warning: Member variable 'HStrangeCorrelation::hPurityHadronMult' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:339:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyTrigger' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:340:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyTriggerMult' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:341:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyPion' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:342:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyK0Short' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:343:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:344:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyAntiLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:345:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyXiMinus' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:346:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyXiPlus' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:347:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyOmegaMinus' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:348:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyOmegaPlus' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:349:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyHadron' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:350:9: warning: Member variable 'HStrangeCorrelation::hEfficiencyUncertaintyHadronMult' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:351:9: warning: Member variable 'HStrangeCorrelation::hPurityUncertaintyHadron' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:352:9: warning: Member variable 'HStrangeCorrelation::hPurityUncertaintyHadronMult' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:379:12: warning: Member variable 'HStrangeCorrelation::doCorrelation' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:380:7: warning: Member variable 'HStrangeCorrelation::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:381:7: warning: Member variable 'HStrangeCorrelation::mRunNumberZorro' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:296:11: warning: Member variable 'ValidCollision::pvz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:297:11: warning: Member variable 'ValidCollision::mult' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:709:47: style: Parameter 'trigg' can be declared as pointer to const [constParameterPointer]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:709:62: style: Parameter 'assoc' can be declared as pointer to const [constParameterPointer]
```

#### `PWGLF/Tasks/Strangeness/k0_mixed_events.cxx`

```text
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:194:8: warning: Member variable 'K0MixedEvents::IsIdentical' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:523:9: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:2493:27: warning: Identical condition 'pdgMother==3312', second condition is always false [identicalConditionAfterEarlyExit]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:1458:9: style: Condition '!isAtLeastOneJetSelected' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:1874:9: style: Condition '!isAtLeastOneJetSelected' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:2288:11: style: Condition '!isAtLeastOneJetSelected' is always false [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:137:9: warning: Member variable 'lambdaTwoPartPolarization::centrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:138:9: warning: Member variable 'lambdaTwoPartPolarization::dphi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:139:9: warning: Member variable 'lambdaTwoPartPolarization::weight' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:187:7: warning: Member variable 'lambdaTwoPartPolarization::V01Tag' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:188:7: warning: Member variable 'lambdaTwoPartPolarization::V02Tag' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:189:10: warning: Member variable 'lambdaTwoPartPolarization::costhetastar1' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:190:10: warning: Member variable 'lambdaTwoPartPolarization::costhetastar2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:230:16: style: Expression is always true because 'else if' condition is opposite to previous condition at line 225. [multiCondition]
```

#### `PWGLF/Tasks/Strangeness/lambdak0seff.cxx`

```text
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:59:7: warning: Member variable 'lambdak0seff::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:63:9: warning: Member variable 'lambdak0seff::hwgtAL' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:246:54: style: Argument 'Lambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:247:54: style: Argument 'AntiLambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:59:7: style: struct member 'lambdak0seff::mRunNumber' is never used. [unusedStructMember]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:63:9: style: struct member 'lambdak0seff::hwgtAL' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx`

```text
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:841:30: warning: Member variable 'Lambdak0sflattenicity::rhoLattice' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:842:30: warning: Member variable 'Lambdak0sflattenicity::rhoLatticeFV0AMC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:843:30: warning: Member variable 'Lambdak0sflattenicity::ampchannel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:844:30: warning: Member variable 'Lambdak0sflattenicity::ampchannelBefore' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:846:33: warning: Member variable 'Lambdak0sflattenicity::rhoLatticeT0A' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:848:33: warning: Member variable 'Lambdak0sflattenicity::rhoLatticeT0C' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:850:24: warning: Member variable 'Lambdak0sflattenicity::estimator' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:644:20: style: Condition 'iCh>=8' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:670:24: style: Condition 'iCh==4' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:684:24: style: Condition 'iCh==12' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:698:24: style: Condition 'iCh==20' is always true [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:712:24: style: Condition 'iCh==28' is always true [knownConditionTrueFalse]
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
PWGLF/Tasks/Strangeness/lambdalambda.cxx:157:9: warning: Member variable 'lambdalambda::centrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:162:8: warning: Member variable 'lambdalambda::IsTriggered' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:163:8: warning: Member variable 'lambdalambda::IsSelected' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:454:18: style: Condition 'aLambdaTag' is always true [knownConditionTrueFalse]
```

#### `PWGLF/Tasks/Strangeness/lambdapolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:153:7: warning: Member variable 'lambdapolarization::DetId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:154:7: warning: Member variable 'lambdapolarization::RefAId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:155:7: warning: Member variable 'lambdapolarization::RefBId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:157:7: warning: Member variable 'lambdapolarization::QvecDetInd' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:158:7: warning: Member variable 'lambdapolarization::QvecRefAInd' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:159:7: warning: Member variable 'lambdapolarization::QvecRefBInd' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:161:9: warning: Member variable 'lambdapolarization::centrality' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:163:10: warning: Member variable 'lambdapolarization::angle' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:164:10: warning: Member variable 'lambdapolarization::psi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:165:10: warning: Member variable 'lambdapolarization::relphi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:447:16: style: Expression is always true because 'else if' condition is opposite to previous condition at line 442. [multiCondition]
```

#### `PWGLF/Tasks/Strangeness/lambdapolsp.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:74:7: warning: Member variable 'lambdapolsp::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:78:9: warning: Member variable 'lambdapolsp::hwgtAL' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:79:9: warning: Member variable 'lambdapolsp::heffL' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:80:9: warning: Member variable 'lambdapolsp::heffAL' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:81:9: warning: Member variable 'lambdapolsp::hwgtRESO' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:734:10: warning: Member variable 'lambdapolsp::modqxZDCA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:735:10: warning: Member variable 'lambdapolsp::modqyZDCA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:736:10: warning: Member variable 'lambdapolsp::modqxZDCC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:737:10: warning: Member variable 'lambdapolsp::modqyZDCC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:936:15: warning: Member variable 'lambdapolsp::accprofileL' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:937:15: warning: Member variable 'lambdapolsp::accprofileAL' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1311:14: style: Redundant initialization for 'tagb'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1610:12: style: Redundant initialization for 'tagb'. The initialized value is overwritten before it is read. [redundantInitialization]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:724:54: style: Argument 'Lambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:725:54: style: Argument 'AntiLambdadummy' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:747:10: style: Local variable 'fourVecDauCM' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:748:10: style: Local variable 'phiangle' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:74:7: style: struct member 'lambdapolsp::mRunNumber' is never used. [unusedStructMember]
```

#### `PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:207:9: warning: Member variable 'lambdaspincorrderived::hweight1' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:208:9: warning: Member variable 'lambdaspincorrderived::hweight2' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:209:9: warning: Member variable 'lambdaspincorrderived::hweight3' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:210:9: warning: Member variable 'lambdaspincorrderived::hweight4' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:212:9: warning: Member variable 'lambdaspincorrderived::hweight12' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:213:9: warning: Member variable 'lambdaspincorrderived::hweight22' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:214:9: warning: Member variable 'lambdaspincorrderived::hweight32' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:215:9: warning: Member variable 'lambdaspincorrderived::hweight42' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1321:31: warning: Member variable 'PV::pool' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1413:22: style: Local variable 'proton' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1415:22: style: Local variable 'lambda' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1417:22: style: Local variable 'proton2' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1419:22: style: Local variable 'lambda2' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1441:22: style: Local variable 'proton' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1443:22: style: Local variable 'lambda' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1445:22: style: Local variable 'proton2' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1447:22: style: Local variable 'lambda2' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2285:18: style: Local variable 'proton' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2286:18: style: Local variable 'lambda' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2287:18: style: Local variable 'proton2' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2288:18: style: Local variable 'lambda2' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2336:18: style: Local variable 'proton' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2337:18: style: Local variable 'lambda' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2338:18: style: Local variable 'proton2' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2339:18: style: Local variable 'lambda2' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1399:20: style: Variable 'pv' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Tasks/Strangeness/nonPromptCascade.cxx`

```text
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:75:11: style: struct member 'NPCascCandidate::trackGlobID' is never used. [unusedStructMember]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:76:11: style: struct member 'NPCascCandidate::trackITSID' is never used. [unusedStructMember]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:308:25: style: Unused variable: multBinning [unusedVariable]
```

#### `PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:276:11: warning: Member variable 'MiniEvent::multiplicity' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:394:10: style: Variable 'doAssocCorrelations' can be declared as const array [constVariable]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:1184:32: style: Variable 'currentAssocParticles' can be declared as const array [constVariable]
```

#### `PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:328:9: warning: Member variable 'Phik0shortanalysis::effMapPhi' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:329:9: warning: Member variable 'Phik0shortanalysis::effMapK0S' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:330:9: warning: Member variable 'Phik0shortanalysis::effMapPionTPC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:331:9: warning: Member variable 'Phik0shortanalysis::effMapPionTPCTOF' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:3413:13: style: The statement 'if (!isCountedPhi) isCountedPhi=true' is logically equivalent to 'isCountedPhi=true'. [duplicateConditionalAssign]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:948:34: style: Argument 'posTracks' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:948:55: style: Argument 'negTracks' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:984:38: style: Argument 'posTracks' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:984:59: style: Argument 'negTracks' shadows outer member [shadowMember]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:2667:13: style: Variable 'collIndexesThisMcColl' can be declared as reference to const [constVariableReference]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:3162:13: style: Variable 'collIndexesThisMcColl' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Tasks/Strangeness/sigmaanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:775:9: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGLF/Tasks/Strangeness/strangenessInJets.cxx`

```text
PWGLF/Tasks/Strangeness/strangenessInJets.cxx:1894:18: style: Local variable 'maxPseudorap' shadows outer variable [shadowVariable]
PWGLF/Tasks/Strangeness/strangenessInJets.cxx:1914:16: style: Local variable 'maxPseudorap' shadows outer variable [shadowVariable]
```

#### `PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx`

```text
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:234:7: warning: Member variable 'strangenessderivedbinnedinfo::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:235:38: style: struct member 'strangenessderivedbinnedinfo::metadata' is never used. [unusedStructMember]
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
PWGLF/Tasks/Strangeness/zdccalderived.cxx:237:9: warning: Member variable 'zdccalderived::gainprofile' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/zdccalderived.cxx:238:13: warning: Member variable 'zdccalderived::gainprofilevxy' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/zdccalderived.cxx:244:15: warning: Member variable 'zdccalderived::shiftprofileA' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/zdccalderived.cxx:245:15: warning: Member variable 'zdccalderived::shiftprofileC' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Tasks/Strangeness/zdccalderived.cxx:551:45: style: Condition 'check==0' is always false [knownConditionTrueFalse]
PWGLF/Tasks/Strangeness/zdccalderived.cxx:237:9: style: struct member 'zdccalderived::gainprofile' is never used. [unusedStructMember]
PWGLF/Tasks/Strangeness/zdccalderived.cxx:238:13: style: struct member 'zdccalderived::gainprofilevxy' is never used. [unusedStructMember]
```

#### `PWGLF/Utils/decay3bodyBuilderHelper.h`

```text
PWGLF/Utils/decay3bodyBuilderHelper.h:74:9: warning: Member variable 'decay3bodyCandidate::mass' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/decay3bodyBuilderHelper.h:75:9: warning: Member variable 'decay3bodyCandidate::massV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/decay3bodyBuilderHelper.h:76:7: warning: Member variable 'decay3bodyCandidate::sign' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/decay3bodyBuilderHelper.h:77:9: warning: Member variable 'decay3bodyCandidate::momentum' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/decay3bodyBuilderHelper.h:78:9: warning: Member variable 'decay3bodyCandidate::position' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/decay3bodyBuilderHelper.h:98:3: warning: Member variable 'decay3bodyBuilderHelper::decay3body' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/decay3bodyBuilderHelper.h:98:3: warning: Member variable 'decay3bodyBuilderHelper::decay3bodyselections' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/decay3bodyBuilderHelper.h:98:3: warning: Member variable 'decay3bodyBuilderHelper::svertexerselections' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/decay3bodyBuilderHelper.h:885:9: style: Unused private function: 'decay3bodyBuilderHelper::CalculateDCAStraightToPV' [unusedPrivateFunction]
```

#### `PWGLF/Utils/inelGt.h`

```text
PWGLF/Utils/inelGt.h:98:16: warning: Member variable 'ParticleCounter::mPdgDatabase' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGLF/Utils/nucleiUtils.h`

```text
PWGLF/Utils/nucleiUtils.h:487:3: warning: Member variable 'PidManager::mTpcBetheBlochParams' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/nucleiUtils.h:487:3: warning: Member variable 'PidManager::mSpecies' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/nucleiUtils.h:400:5: style: Statements following 'return' will never be executed. [unreachableCode]
```

#### `PWGLF/Utils/pidTOFGeneric.h`

```text
PWGLF/Utils/pidTOFGeneric.h:319:3: warning: Member variable 'TOFCalibConfig::mTimestamp' is not initialized. [uninitMemberVarPrivate]
PWGLF/Utils/pidTOFGeneric.h:328:3: warning: Member variable 'TOFCalibConfig::mFatalOnPassNotAvailable' is not initialized. [uninitMemberVarPrivate]
PWGLF/Utils/pidTOFGeneric.h:329:3: warning: Member variable 'TOFCalibConfig::mEnableTimeDependentResponse' is not initialized. [uninitMemberVarPrivate]
PWGLF/Utils/pidTOFGeneric.h:330:3: warning: Member variable 'TOFCalibConfig::mCollisionSystem' is not initialized. [uninitMemberVarPrivate]
PWGLF/Utils/pidTOFGeneric.h:331:3: warning: Member variable 'TOFCalibConfig::mAutoSetProcessFunctions' is not initialized. [uninitMemberVarPrivate]
PWGLF/Utils/pidTOFGeneric.h:71:74: performance: Function parameter 'name' should be passed by const reference. [passedByValue]
PWGLF/Utils/pidTOFGeneric.h:71:108: performance: Function parameter 'task' should be passed by const reference. [passedByValue]
PWGLF/Utils/pidTOFGeneric.h:78:87: performance: Function parameter 'task' should be passed by const reference. [passedByValue]
```

#### `PWGLF/Utils/rsnOutput.h`

```text
PWGLF/Utils/rsnOutput.h:296:5: style: The function 'fill' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:307:16: style: The function 'fill' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:345:16: style: The function 'fillUnlikepm' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:349:16: style: The function 'fillUnlikemp' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:353:16: style: The function 'fillLikepp' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:357:16: style: The function 'fillLikemm' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:361:16: style: The function 'fillUnliketrue' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:365:16: style: The function 'fillUnlikegen' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:369:16: style: The function 'fillUnlikegenOld' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:373:16: style: The function 'fillMixingpm' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:377:16: style: The function 'fillMixingmp' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:381:16: style: The function 'fillRotationpm' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:385:16: style: The function 'fillSystematics' overrides a function in a base class but is not marked with a 'override' specifier. [missingOverride]
PWGLF/Utils/rsnOutput.h:238:33: style: Argument 'type' shadows outer function [shadowFunction]
PWGLF/Utils/rsnOutput.h:243:43: style: Argument 'type' shadows outer function [shadowFunction]
PWGLF/Utils/rsnOutput.h:248:98: style: Argument 'type' shadows outer function [shadowFunction]
PWGLF/Utils/rsnOutput.h:83:39: performance: Function parameter 'name' should be passed by const reference. [passedByValue]
```

#### `PWGLF/Utils/strangenessBuilderHelper.h`

```text
PWGLF/Utils/strangenessBuilderHelper.h:54:7: warning: Member variable 'V0group::posTrackId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:55:7: warning: Member variable 'V0group::negTrackId' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:56:11: warning: Member variable 'V0group::v0Type' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:174:9: warning: Member variable 'v0candidate::massGamma' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:175:9: warning: Member variable 'v0candidate::massK0Short' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:176:9: warning: Member variable 'v0candidate::massLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:177:9: warning: Member variable 'v0candidate::massAntiLambda' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:180:9: warning: Member variable 'v0candidate::positionCovariance' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:181:9: warning: Member variable 'v0candidate::momentumCovariance' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:230:9: warning: Member variable 'cascadeCandidate::kfTrackCovarianceV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:231:9: warning: Member variable 'cascadeCandidate::kfTrackCovariancePos' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:232:9: warning: Member variable 'cascadeCandidate::kfTrackCovarianceNeg' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:235:9: warning: Member variable 'cascadeCandidate::covariance' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderHelper.h:243:3: warning: Member variable 'strangenessBuilderHelper::v0' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/strangenessBuilderHelper.h:243:3: warning: Member variable 'strangenessBuilderHelper::cascade' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/strangenessBuilderHelper.h:243:3: warning: Member variable 'strangenessBuilderHelper::cascadeselections' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/strangenessBuilderHelper.h:903:21: style: Local variable 'MomInd' shadows outer variable [shadowVariable]
```

#### `PWGLF/Utils/strangenessBuilderModule.h`

```text
PWGLF/Utils/strangenessBuilderModule.h:388:3: warning: Member variable 'BuilderModule::mRunNumber' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/strangenessBuilderModule.h:388:3: warning: Member variable 'BuilderModule::thisCascInfo' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/strangenessBuilderModule.h:473:26: warning: Member variable 'mcV0info::xyz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:474:26: warning: Member variable 'mcV0info::posP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:475:26: warning: Member variable 'mcV0info::negP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:476:26: warning: Member variable 'mcV0info::momentum' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:482:9: warning: Member variable 'mcCascinfo::label' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:483:9: warning: Member variable 'mcCascinfo::motherLabel' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:484:9: warning: Member variable 'mcCascinfo::mcCollision' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:485:9: warning: Member variable 'mcCascinfo::pdgCode' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:486:9: warning: Member variable 'mcCascinfo::pdgCodeMother' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:487:9: warning: Member variable 'mcCascinfo::pdgCodeV0' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:488:9: warning: Member variable 'mcCascinfo::pdgCodePositive' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:489:9: warning: Member variable 'mcCascinfo::pdgCodeNegative' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:490:9: warning: Member variable 'mcCascinfo::pdgCodeBachelor' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:491:10: warning: Member variable 'mcCascinfo::isPhysicalPrimary' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:495:26: warning: Member variable 'mcCascinfo::xyz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:496:26: warning: Member variable 'mcCascinfo::lxyz' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:497:26: warning: Member variable 'mcCascinfo::posP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:498:26: warning: Member variable 'mcCascinfo::negP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:499:26: warning: Member variable 'mcCascinfo::bachP' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:500:26: warning: Member variable 'mcCascinfo::momentum' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:501:9: warning: Member variable 'mcCascinfo::mcParticlePositive' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:502:9: warning: Member variable 'mcCascinfo::mcParticleNegative' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:503:9: warning: Member variable 'mcCascinfo::mcParticleBachelor' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/strangenessBuilderModule.h:538:11: style: Variable 'workflows' can be declared as reference to const [constVariableReference]
```

#### `PWGLF/Utils/svPoolCreator.h`

```text
PWGLF/Utils/svPoolCreator.h:37:7: warning: Member variable 'TrackCand::Idxtr' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/svPoolCreator.h:42:7: warning: Member variable 'SVCand::tr0Idx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/svPoolCreator.h:43:7: warning: Member variable 'SVCand::tr1Idx' has no initializer. [uninitMemberVarNoCtor]
PWGLF/Utils/svPoolCreator.h:50:3: warning: Member variable 'svPoolCreator::track0Pdg' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/svPoolCreator.h:50:3: warning: Member variable 'svPoolCreator::track1Pdg' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/svPoolCreator.h:50:3: warning: Member variable 'svPoolCreator::trForpool' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/svPoolCreator.h:51:3: warning: Member variable 'svPoolCreator::trForpool' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/svPoolCreator.h:76:41: performance: Function 'getTrackCandPool()' should return member 'trackCandPool' by const reference. [returnByReference]
PWGLF/Utils/svPoolCreator.h:56:20: style: Argument 'track0Pdg' shadows outer member [shadowMember]
PWGLF/Utils/svPoolCreator.h:56:35: style: Argument 'track1Pdg' shadows outer member [shadowMember]
PWGLF/Utils/svPoolCreator.h:73:54: style: Argument 'fitter' shadows outer member [shadowMember]
```

#### `PWGLF/Utils/v0SelectionGroup.cxx`

```text
PWGLF/Utils/v0SelectionGroup.cxx:43:47: style: Operator '|' with one operand equal to zero is redundant. [badBitmaskCheck]
PWGLF/Utils/v0SelectionGroup.cxx:45:47: style: Operator '|' with one operand equal to zero is redundant. [badBitmaskCheck]
```

### PWGMM

#### `PWGMM/Lumi/Tasks/LumiFDDFT0.cxx`

```text
PWGMM/Lumi/Tasks/LumiFDDFT0.cxx:133:7: warning: Member variable 'LumiFDDFT0::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGMM/Lumi/Tasks/fitLumi.cxx`

```text
PWGMM/Lumi/Tasks/fitLumi.cxx:50:7: warning: Member variable 'VdMAO2D::nBins' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Lumi/Tasks/fitLumi.cxx:50:14: warning: Member variable 'VdMAO2D::nCollBins' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Lumi/Tasks/fitLumi.cxx:51:7: warning: Member variable 'VdMAO2D::relTS' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Lumi/Tasks/fitLumi.cxx:52:12: warning: Member variable 'VdMAO2D::startTimeInS' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Lumi/Tasks/fitLumi.cxx:52:26: warning: Member variable 'VdMAO2D::endTimeInS' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Lumi/Tasks/fitLumi.cxx:45:13: style: struct member 'VdMAO2D::CollidingBunch' is never used. [unusedStructMember]
PWGMM/Lumi/Tasks/fitLumi.cxx:46:20: style: struct member 'VdMAO2D::collBCArrayFromCCDB' is never used. [unusedStructMember]
PWGMM/Lumi/Tasks/fitLumi.cxx:51:7: style: struct member 'VdMAO2D::relTS' is never used. [unusedStructMember]
```

#### `PWGMM/Lumi/Tasks/lumi.cxx`

```text
PWGMM/Lumi/Tasks/lumi.cxx:76:7: warning: Member variable 'lumiTask::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGMM/Lumi/Tasks/lumiStability.cxx`

```text
PWGMM/Lumi/Tasks/lumiStability.cxx:643:49: style: inconclusive: Boolean expression 'pastActivityFDDVertexCoincidences' is used in bitwise operation. [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:643:64: style: inconclusive: Boolean expression 'vertexPast' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:643:78: style: inconclusive: Boolean expression 'isCoinCPast' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:644:51: style: inconclusive: Boolean expression 'pastActivityFDDTriggerACoincidenceA' is used in bitwise operation. [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:644:68: style: inconclusive: Boolean expression 'triggerAPast' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:645:51: style: inconclusive: Boolean expression 'pastActivityFDDTriggerCCoincidenceC' is used in bitwise operation. [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:645:68: style: inconclusive: Boolean expression 'triggerCPast' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
PWGMM/Lumi/Tasks/lumiStability.cxx:80:11: warning: Member variable 'LumiStabilityTask::tsSOR' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Lumi/Tasks/lumiStability.cxx:81:11: warning: Member variable 'LumiStabilityTask::tsEOR' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Lumi/Tasks/lumiStability.cxx:285:56: style: Condition 'executionCounter<1' is always true [knownConditionTrueFalse]
PWGMM/Lumi/Tasks/lumiStability.cxx:278:14: style: Local variable 'nOrbitsPerTF' shadows outer member [shadowMember]
PWGMM/Lumi/Tasks/lumiStability.cxx:608:15: style: Local variable 'deltaIndex' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:609:15: style: Local variable 'deltaBC' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:631:19: style: Local variable 'maxNChanels' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:881:28: style: Local variable 'fv0Triggers' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:906:28: style: Local variable 'fv0Triggers' shadows outer variable [shadowVariable]
PWGMM/Lumi/Tasks/lumiStability.cxx:336:29: style: Variable 'par' can be declared as pointer to const [constVariablePointer]
```

#### `PWGMM/Lumi/Tasks/lumiStabilityPP.cxx`

```text
PWGMM/Lumi/Tasks/lumiStabilityPP.cxx:103:7: warning: Member variable 'LumiStabilityPP::nBunchesFillingScheme' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Lumi/Tasks/lumiStabilityPP.cxx:140:11: warning: Member variable 'LumiStabilityPP::bcSOR' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Lumi/Tasks/lumiStabilityPP.cxx:141:7: warning: Member variable 'LumiStabilityPP::nBCsPerTF' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGMM/Lumi/macros/merger.C`

```text
PWGMM/Lumi/macros/merger.C:58:32: style: C-style pointer casting [cstyleCast]
PWGMM/Lumi/macros/merger.C:59:12: style: C-style pointer casting [cstyleCast]
PWGMM/Lumi/macros/merger.C:33:10: style: Variable 'list' can be declared as pointer to const [constVariablePointer]
```

#### `PWGMM/Lumi/macros/non_fac.C`

```text
PWGMM/Lumi/macros/non_fac.C:53:9: style: C-style pointer casting [cstyleCast]
PWGMM/Lumi/macros/non_fac.C:135:9: style: C-style pointer casting [cstyleCast]
PWGMM/Lumi/macros/non_fac.C:48:18: style: Parameter 'npar' can be declared as reference to const. However it seems that 'chi2' is a callback function, if 'npar' is declared with const you might also need to cast function pointer(s). [constParameterCallback]
PWGMM/Lumi/macros/non_fac.C:111:10: style: Variable 'TMIN' can be declared as const array [constVariable]
PWGMM/Lumi/macros/non_fac.C:112:10: style: Variable 'TMAX' can be declared as const array [constVariable]
PWGMM/Lumi/macros/non_fac.C:232:10: style: Variable 'fout' can be declared as pointer to const [constVariablePointer]
```

#### `PWGMM/Mult/TableProducer/reducer.cxx`

```text
PWGMM/Mult/TableProducer/reducer.cxx:234:20: style: Variable 'c' can be declared as reference to const [constVariableReference]
```

#### `PWGMM/Mult/Tasks/dndeta-hi.cxx`

```text
PWGMM/Mult/Tasks/dndeta-hi.cxx:365:30: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGMM/Mult/Tasks/dndeta-hi.cxx:838:15: style: Condition '0&&v0.v0radius()>v0radius' is always false [knownConditionTrueFalse]
PWGMM/Mult/Tasks/dndeta-hi.cxx:523:14: style: Local variable 'cent' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndeta-hi.cxx:606:19: style: Local variable 'pid' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndeta-hi.cxx:204:20: style: struct member 'MultiplicityCounter::usedTracksIds' is never used. [unusedStructMember]
PWGMM/Mult/Tasks/dndeta-hi.cxx:310:25: style: struct member 'MultiplicityCounter::tracketas' is never used. [unusedStructMember]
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
PWGMM/Mult/Tasks/dndeta.cxx:407:20: style: Variable 'colid' can be declared as reference to const [constVariableReference]
```

#### `PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx`

```text
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:457:8: warning: Member variable 'DndetaMFTPbPb::gCurrentHadronicRate' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:3899:34: style: Expression is always true because 'else if' condition is opposite to previous condition at line 3897. [multiCondition]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4056:36: style: Expression is always true because 'else if' condition is opposite to previous condition at line 4042. [multiCondition]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:5047:41: style: Expression is always false because 'else if' condition matches previous condition at line 5023. [multiCondition]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:5181:36: style: Expression is always true because 'else if' condition is opposite to previous condition at line 5175. [multiCondition]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4328:13: style: Condition 'isRecGood' is always false [knownConditionTrueFalse]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4351:15: style: Condition 'isRecGood' is always false [knownConditionTrueFalse]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4373:15: style: Condition 'isRecGood' is always false [knownConditionTrueFalse]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:2839:16: style: Condition 'cGen<0' is always true [knownConditionTrueFalse]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:2636:16: style: Condition 'cGen<0' is always true [knownConditionTrueFalse]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:2326:15: style: Local variable 'phi' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:3683:15: style: Local variable 'phi' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:3819:40: style: Local variable 'mapVtxXgen' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:3822:40: style: Local variable 'mapVtxYgen' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:3825:40: style: Local variable 'mapVtxZgen' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4163:40: style: Local variable 'mapVtxXgen' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4165:40: style: Local variable 'mapVtxYgen' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4167:40: style: Local variable 'mapVtxZgen' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4498:27: style: Local variable 'collision' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4499:27: style: Local variable 'mcCollision' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4956:18: style: Local variable 'mcCollision' shadows outer argument [shadowArgument]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:4637:18: style: Local variable 'collision' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:3107:34: style: Local variable 'track' shadows outer variable [shadowVariable]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:3112:34: style: Local variable 'track' shadows outer variable [shadowVariable]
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

#### `PWGMM/Mult/Tasks/mftReassociationValidation.cxx`

```text
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:1136:7: style: Statements following 'return' will never be executed. [unreachableCode]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:1328:14: style: Local variable 'collision' shadows outer argument [shadowArgument]
PWGMM/Mult/Tasks/mftReassociationValidation.cxx:1621:14: style: Local variable 'collision' shadows outer argument [shadowArgument]
```

#### `PWGMM/Mult/Tasks/pseudoEffMFT.cxx`

```text
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:382:12: warning: Member variable 'PseudoEffMFT::mOrbit' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:383:12: warning: Member variable 'PseudoEffMFT::mPrevOrbit' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:399:8: warning: Member variable 'PseudoEffMFT::gCurrentHadronicRate' has no initializer. [uninitMemberVarNoCtor]
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:581:94: style: Argument 'dX' shadows outer member [shadowMember]
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:581:104: style: Argument 'dY' shadows outer member [shadowMember]
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:559:48: style: Parameter 'inChips' can be declared as reference to const [constParameterReference]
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
PWGUD/AQC/udQC.cxx:65:9: warning: Member variable 'UDQC::maxdEdxTPC' has no initializer. [uninitMemberVarNoCtor]
PWGUD/AQC/udQC.cxx:66:9: warning: Member variable 'UDQC::maxdEdxTOF' has no initializer. [uninitMemberVarNoCtor]
PWGUD/AQC/udQC.cxx:310:32: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGUD/AQC/udQCmidRap.cxx`

```text
PWGUD/AQC/udQCmidRap.cxx:54:9: warning: Member variable 'UDQCmid::maxdEdxTPC' has no initializer. [uninitMemberVarNoCtor]
PWGUD/AQC/udQCmidRap.cxx:55:9: warning: Member variable 'UDQCmid::maxdEdxTOF' has no initializer. [uninitMemberVarNoCtor]
PWGUD/AQC/udQCmidRap.cxx:286:32: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGUD/AQC/udQCmidRap.cxx:181:9: style: Condition 'isDGcandidate' is always true [knownConditionTrueFalse]
```

#### `PWGUD/Core/DGCutparHolder.h`

```text
PWGUD/Core/DGCutparHolder.h:24:3: style: Class 'DGCutparHolder' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGUD/Core/DGCutparHolder.h:43:35: performance: Function parameter 'collisionSel' should be passed by const reference. [passedByValue]
```

#### `PWGUD/Core/DGPIDSelector.cxx`

```text
PWGUD/Core/DGPIDSelector.cxx:347:15: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/DGPIDSelector.cxx:350:15: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/DGPIDSelector.cxx:479:17: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/DGPIDSelector.cxx:88:41: performance: Function parameter 'PIDCutValues' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.cxx:199:52: performance: Function parameter 'vetoes' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.cxx:255:53: performance: Function parameter 'charges' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.cxx:260:56: performance: Function parameter 'charges' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.cxx:265:54: performance: Function parameter 'charges' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.cxx:270:47: performance: Function parameter 'pids' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.cxx:299:13: performance: Range variable 'perm' should be declared as const reference. [iterateByValue]
PWGUD/Core/DGPIDSelector.cxx:438:41: performance: Function parameter 'anaPars' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.cxx:534:13: performance: Range variable 'comb' should be declared as const reference. [iterateByValue]
PWGUD/Core/DGPIDSelector.cxx:335:53: style: Parameter 'ref' can be declared as reference to const [constParameterReference]
PWGUD/Core/DGPIDSelector.cxx:466:60: style: Parameter 'pool' can be declared as reference to const [constParameterReference]
PWGUD/Core/DGPIDSelector.cxx:49:27: style: Parameter 'cutValues' can be declared as pointer to const [constParameterPointer]
```

#### `PWGUD/Core/DGPIDSelector.h`

```text
PWGUD/Core/DGPIDSelector.h:111:3: style: Struct 'DGAnaparHolder' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGUD/Core/DGPIDSelector.h:98:25: performance: Function 'Cuts()' should return member 'mDGPIDCuts' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:173:20: performance: Function 'FITvetoes()' should return member 'mFITvetoes' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:188:20: performance: Function 'netCharges()' should return member 'mNetCharges' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:189:20: performance: Function 'unlikeCharges()' should return member 'mUnlikeCharges' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:190:20: performance: Function 'likeCharges()' should return member 'mLikeCharges' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:191:20: performance: Function 'PIDs()' should return member 'mDGPIDs' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:265:20: performance: Function 'trkinds()' should return member 'mtrkinds' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:462:18: performance: Function 'getAnaPars()' should return member 'mAnaPars' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:501:27: performance: Function 'unlikeIVMs()' should return member 'mUnlikeIVMs' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:502:27: performance: Function 'likeIVMs()' should return member 'mLikeIVMs' by const reference. [returnByReference]
PWGUD/Core/DGPIDSelector.h:127:37: performance: Function parameter 'DGPIDCutValues' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.h:242:48: performance: Function parameter 'anaPars' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.h:242:96: performance: Function parameter 'comb' should be passed by const reference. [passedByValue]
PWGUD/Core/DGPIDSelector.h:292:43: performance: Function parameter 'comb' should be passed by const reference. [passedByValue]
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
PWGUD/Core/SGCutParHolder.h:24:3: style: Class 'SGCutParHolder' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
PWGUD/Core/SGCutParHolder.h:35:37: performance: Function parameter 'FITAmpLimits' should be passed by const reference. [passedByValue]
```

#### `PWGUD/Core/SGSelector.h`

```text
PWGUD/Core/SGSelector.h:37:7: warning: Member variable 'SelectionResult::value' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGUD/Core/UDFSParser.cxx`

```text
PWGUD/Core/UDFSParser.cxx:141:42: performance: Function parameter 'str' should be passed by const reference. [passedByValue]
PWGUD/Core/UDFSParser.cxx:156:59: performance: Function parameter 'separator' should be passed by const reference. [passedByValue]
```

#### `PWGUD/Core/UDGoodRunSelector.h`

```text
PWGUD/Core/UDGoodRunSelector.h:35:20: performance: Function 'goodRuns()' should return member 'mgoodRuns' by const reference. [returnByReference]
```

#### `PWGUD/Core/UDHelpers.h`

```text
PWGUD/Core/UDHelpers.h:783:16: style: Condition 'accepted' is always true [knownConditionTrueFalse]
PWGUD/Core/UDHelpers.h:428:59: performance: Function parameter 'lims' should be passed by const reference. [passedByValue]
PWGUD/Core/UDHelpers.h:435:69: performance: Function parameter 'lims' should be passed by const reference. [passedByValue]
PWGUD/Core/UDHelpers.h:456:60: performance: Function parameter 'lims' should be passed by const reference. [passedByValue]
PWGUD/Core/UDHelpers.h:465:60: performance: Function parameter 'lims' should be passed by const reference. [passedByValue]
PWGUD/Core/UDHelpers.h:509:54: performance: Function parameter 'lims' should be passed by const reference. [passedByValue]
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
PWGUD/Core/decayTree.cxx:232:12: warning: Member variable 'decayTree::fStatus' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:232:12: warning: Member variable 'decayTree::fnTracksMin' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:232:12: warning: Member variable 'decayTree::fnTracksMax' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:232:12: warning: Member variable 'decayTree::frgtwtofMin' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:232:12: warning: Member variable 'decayTree::fdBCMin' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:232:12: warning: Member variable 'decayTree::fdBCMax' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:232:12: warning: Member variable 'decayTree::fChargeState' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:232:12: warning: Member variable 'decayTree::fnFinals' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:57:3: performance: Variable 'fpidCuts' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGUD/Core/decayTree.cxx:95:3: performance: Variable 'fRnames' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGUD/Core/decayTree.cxx:726:22: style: Local variable 'daughters' shadows outer variable [shadowVariable]
PWGUD/Core/decayTree.cxx:1110:15: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/decayTree.cxx:1113:15: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/decayTree.cxx:1169:17: style: Local variable 'ii' shadows outer variable [shadowVariable]
PWGUD/Core/decayTree.cxx:1052:45: performance: Function parameter 'chs' should be passed by const reference. [passedByValue]
PWGUD/Core/decayTree.cxx:55:60: style: Parameter 'pidcuts' can be declared as reference to const [constParameterReference]
PWGUD/Core/decayTree.cxx:1098:48: style: Parameter 'ref' can be declared as reference to const [constParameterReference]
PWGUD/Core/decayTree.cxx:1156:56: style: Parameter 'pool' can be declared as reference to const [constParameterReference]
```

#### `PWGUD/Core/decayTree.h`

```text
PWGUD/Core/decayTree.h:193:5: performance: Variable 'fName' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGUD/Core/decayTree.h:194:5: performance: Variable 'fIVM' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGUD/Core/decayTree.h:195:5: performance: Variable 'fComb' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGUD/Core/decayTree.h:218:5: performance: Variable 'fRecs' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGUD/Core/decayTree.h:219:5: performance: Variable 'fComb' is assigned in constructor body. Consider performing initialization in initialization list. [useInitializationList]
PWGUD/Core/decayTree.h:199:15: performance: Function 'name()' should return member 'fName' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:201:20: performance: Function 'comb()' should return member 'fComb' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:224:14: performance: Function 'recResonances()' should return member 'fRecs' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:225:20: performance: Function 'comb()' should return member 'fComb' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:319:15: performance: Function 'name()' should return member 'fName' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:323:20: performance: Function 'detectorHits()' should return member 'fdetectorHits' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:324:28: performance: Function 'getParents()' should return member 'fParents' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:325:28: performance: Function 'getDaughters()' should return member 'fDaughters' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:334:15: performance: Function 'getPIDSelector()' should return member 'fpidSelector' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:335:26: performance: Function 'getAngleCuts()' should return member 'fangleCuts' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:475:27: performance: Function 'getResonances()' should return member 'fResonances' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:482:20: performance: Function 'FITvetos()' should return member 'fFITvetos' by const reference. [returnByReference]
PWGUD/Core/decayTree.h:191:46: performance: Function parameter 'name' should be passed by const reference. [passedByValue]
PWGUD/Core/decayTree.h:216:42: performance: Function parameter 'recs' should be passed by const reference. [passedByValue]
PWGUD/Core/decayTree.h:249:28: performance: Function parameter 'name' should be passed by const reference. [passedByValue]
PWGUD/Core/decayTree.h:258:30: performance: Function parameter 'parent' should be passed by const reference. [passedByValue]
PWGUD/Core/decayTree.h:298:35: performance: Function parameter 'pidcuts' should be passed by const reference. [passedByValue]
PWGUD/Core/decayTree.h:299:44: performance: Function parameter 'anglecuts' should be passed by const reference. [passedByValue]
PWGUD/Core/decayTree.h:191:90: style: Parameter 'comb' can be declared as reference to const [constParameterReference]
PWGUD/Core/decayTree.h:216:83: style: Parameter 'comb' can be declared as reference to const [constParameterReference]
PWGUD/Core/decayTree.h:259:47: style: Parameter 'daughters' can be declared as reference to const [constParameterReference]
```

#### `PWGUD/TableProducer/UPCCandidateProducer.cxx`

```text
PWGUD/TableProducer/UPCCandidateProducer.cxx:1993:29: style: C-style pointer casting [cstyleCast]
PWGUD/TableProducer/UPCCandidateProducer.cxx:1993:63: style: C-style pointer casting [cstyleCast]
PWGUD/TableProducer/UPCCandidateProducer.cxx:2010:29: style: C-style pointer casting [cstyleCast]
PWGUD/TableProducer/UPCCandidateProducer.cxx:2079:25: style: C-style pointer casting [cstyleCast]
PWGUD/TableProducer/UPCCandidateProducer.cxx:2119:31: style: C-style pointer casting [cstyleCast]
PWGUD/TableProducer/UPCCandidateProducer.cxx:395:15: style: Local variable 'newEventID' shadows outer variable [shadowVariable]
PWGUD/TableProducer/UPCCandidateProducer.cxx:307:70: style: Parameter 'bcs' can be declared as reference to const [constParameterReference]
```

#### `PWGUD/TableProducer/dgCandProducer.cxx`

```text
PWGUD/TableProducer/dgCandProducer.cxx:94:7: warning: Member variable 'DgCandProducer::mRunNumber' has no initializer. [uninitMemberVarNoCtor]
PWGUD/TableProducer/dgCandProducer.cxx:193:37: performance: Function parameter 'histdir' should be passed by const reference. [passedByValue]
PWGUD/TableProducer/dgCandProducer.cxx:240:53: performance: Function parameter 'histdir' should be passed by const reference. [passedByValue]
PWGUD/TableProducer/dgCandProducer.cxx:298:32: performance: Function parameter 'histdir' should be passed by const reference. [passedByValue]
```

#### `PWGUD/TableProducer/fwdTrackPropagation.cxx`

```text
PWGUD/TableProducer/fwdTrackPropagation.cxx:98:33: style: Expression is always true because 'else if' condition is opposite to previous condition at line 87. [multiCondition]
```

#### `PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx`

```text
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:925:98: style: C-style pointer casting [cstyleCast]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:226:15: style: Local variable 'newEventID' shadows outer variable [shadowVariable]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:345:29: style: Variable 'ids' can be declared as reference to const [constVariableReference]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:356:97: style: Parameter 'inIt' can be declared as reference to const [constParameterReference]
PWGUD/TableProducer/upcCandProducerGlobalMuon.cxx:855:13: style: Variable 'vMuonIds' can be declared as reference to const [constVariableReference]
```

#### `PWGUD/TableProducer/upcCandProducerMuon.cxx`

```text
PWGUD/TableProducer/upcCandProducerMuon.cxx:523:76: style: C-style pointer casting [cstyleCast]
PWGUD/TableProducer/upcCandProducerMuon.cxx:168:15: style: Local variable 'newEventID' shadows outer variable [shadowVariable]
PWGUD/TableProducer/upcCandProducerMuon.cxx:287:29: style: Variable 'ids' can be declared as reference to const [constVariableReference]
PWGUD/TableProducer/upcCandProducerMuon.cxx:298:97: style: Parameter 'inIt' can be declared as reference to const [constParameterReference]
PWGUD/TableProducer/upcCandProducerMuon.cxx:465:13: style: Variable 'vMuonIds' can be declared as reference to const [constVariableReference]
```

#### `PWGUD/TableProducer/upcCandProducerSemiFwd.cxx`

```text
PWGUD/TableProducer/upcCandProducerSemiFwd.cxx:656:22: style: C-style pointer casting [cstyleCast]
PWGUD/TableProducer/upcCandProducerSemiFwd.cxx:656:59: style: C-style pointer casting [cstyleCast]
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

#### `PWGUD/Tasks/diffMCQA.cxx`

```text
PWGUD/Tasks/diffMCQA.cxx:54:9: warning: Member variable 'DiffMCQA::maxdEdxTPC' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/diffMCQA.cxx:55:9: warning: Member variable 'DiffMCQA::maxdEdxTOF' has no initializer. [uninitMemberVarNoCtor]
```

#### `PWGUD/Tasks/diffQA.cxx`

```text
PWGUD/Tasks/diffQA.cxx:68:9: warning: Member variable 'DiffQA::maxdEdxTPC' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/diffQA.cxx:69:9: warning: Member variable 'DiffQA::maxdEdxTOF' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/diffQA.cxx:963:11: style: Variable 'bc3' is reassigned a value before the old one has been used. [redundantAssignment]
PWGUD/Tasks/diffQA.cxx:61:37: style: struct member 'DiffQA::hFV0A' is never used. [unusedStructMember]
PWGUD/Tasks/diffQA.cxx:64:37: style: struct member 'DiffQA::hFDDA' is never used. [unusedStructMember]
PWGUD/Tasks/diffQA.cxx:65:37: style: struct member 'DiffQA::hFDDC' is never used. [unusedStructMember]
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
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:417:25: style: The if condition is the same as the previous if condition [duplicateCondition]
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
PWGUD/Tasks/flowCorrelationsUpc.cxx:344:91: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/flowCorrelationsUpc.cxx:437:14: style: Local variable 'momentum' shadows outer variable [shadowVariable]
PWGUD/Tasks/flowCorrelationsUpc.cxx:201:20: style: struct member 'FlowCorrelationsUpc::runNumbers' is never used. [unusedStructMember]
```

#### `PWGUD/Tasks/flowCumulantsUpc.cxx`

```text
PWGUD/Tasks/flowCumulantsUpc.cxx:145:10: warning: Member variable 'FlowCumulantsUpc::fPtAxis' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/flowCumulantsUpc.cxx:732:11: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGUD/Tasks/flowCumulantsUpc.cxx:833:11: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGUD/Tasks/flowCumulantsUpc.cxx:530:91: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/flowCumulantsUpc.cxx:540:91: style: C-style pointer casting [cstyleCast]
```

#### `PWGUD/Tasks/flowLongRangeCorrUpc.cxx`

```text
PWGUD/Tasks/flowLongRangeCorrUpc.cxx:314:91: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/flowLongRangeCorrUpc.cxx:137:29: style: struct member 'FlowLongRangeCorrUpc::Ft0IndexA' is never used. [unusedStructMember]
```

#### `PWGUD/Tasks/sgFITAnalyzer.cxx`

```text
PWGUD/Tasks/sgFITAnalyzer.cxx:782:15: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGUD/Tasks/sgFITAnalyzer.cxx:794:15: style: The if condition is the same as the previous if condition [duplicateCondition]
PWGUD/Tasks/sgFITAnalyzer.cxx:806:19: style: The if condition is the same as the previous if condition [duplicateCondition]
```

#### `PWGUD/Tasks/sgFourPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgFourPiAnalyzer.cxx:122:22: style: Local variable 'a' shadows outer variable [shadowVariable]
```

#### `PWGUD/Tasks/sgSixPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgSixPiAnalyzer.cxx:121:22: style: Local variable 'a' shadows outer variable [shadowVariable]
```

#### `PWGUD/Tasks/sgSpectraAnalyzer.cxx`

```text
PWGUD/Tasks/sgSpectraAnalyzer.cxx:240:13: style: Redundant initialization for 'gapSide'. The initialized value is overwritten before it is read. [redundantInitialization]
```

#### `PWGUD/Tasks/sgTwoPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgTwoPiAnalyzer.cxx:139:22: style: Local variable 'a' shadows outer variable [shadowVariable]
```

#### `PWGUD/Tasks/sginclusivePhiKstarSD.cxx`

```text
PWGUD/Tasks/sginclusivePhiKstarSD.cxx:517:62: style: Argument 'fourpion' shadows outer member [shadowMember]
PWGUD/Tasks/sginclusivePhiKstarSD.cxx:568:12: style: Local variable 'phi' shadows outer member [shadowMember]
PWGUD/Tasks/sginclusivePhiKstarSD.cxx:543:123: style: Argument 'fourpion' shadows outer member [shadowMember]
```

#### `PWGUD/Tasks/upcCandidateAnalyzer.cxx`

```text
PWGUD/Tasks/upcCandidateAnalyzer.cxx:611:57: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:632:43: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:632:77: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:632:113: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:690:43: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:690:77: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:690:113: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:716:73: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:737:43: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:737:77: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:737:113: style: C-style pointer casting [cstyleCast]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:66:48: style: struct member 'UpcCandAnalyzer::fMeansSigmas' is never used. [unusedStructMember]
```

#### `PWGUD/Tasks/upcFwdJpsiRl.cxx`

```text
PWGUD/Tasks/upcFwdJpsiRl.cxx:355:46: style: Same expression in both branches of ternary operator. [duplicateExpressionTernary]
```

#### `PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx`

```text
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:927:48: style: Condition 'fillCollisionUD(mixed,multiplicity)==false' is always false [knownConditionTrueFalse]
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:1125:45: style: Condition 'fillCollisionUD(same,multiplicity)==false' is always false [knownConditionTrueFalse]
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:398:23: style: struct member 'UpcPhotonuclearAnalysisJMG::gapSideBinsEdges' is never used. [unusedStructMember]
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

#### `PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx`

```text
PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx:480:111: performance: Function parameter 'selProtonIndices' should be passed by const reference. [passedByValue]
PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx:480:147: performance: Function parameter 'selAntiProtonIndices' should be passed by const reference. [passedByValue]
```

#### `PWGUD/Tasks/upcRhoAnalysis.cxx`

```text
PWGUD/Tasks/upcRhoAnalysis.cxx:815:58: style: Argument 'runNumbers' shadows outer member [shadowMember]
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

#### `PWGUD/Tasks/upcVetoAnalysis.cxx`

```text
PWGUD/Tasks/upcVetoAnalysis.cxx:86:8: warning: Member variable 'UpcVetoAnalysis::hOrbitTotal' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:87:8: warning: Member variable 'UpcVetoAnalysis::hOrbit0n0n' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:88:8: warning: Member variable 'UpcVetoAnalysis::hOrbit0nXn' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:89:8: warning: Member variable 'UpcVetoAnalysis::hOrbitXn0n' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:90:8: warning: Member variable 'UpcVetoAnalysis::hOrbitXnXn' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:91:8: warning: Member variable 'UpcVetoAnalysis::hOrbitZNA' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:92:8: warning: Member variable 'UpcVetoAnalysis::hOrbitZNC' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:93:8: warning: Member variable 'UpcVetoAnalysis::hOrbitTCE' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:95:8: warning: Member variable 'UpcVetoAnalysis::hOrbitV0A_Total' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:96:8: warning: Member variable 'UpcVetoAnalysis::hOrbitV0A_0n0n' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:97:8: warning: Member variable 'UpcVetoAnalysis::hOrbitV0A_0nXn' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:98:8: warning: Member variable 'UpcVetoAnalysis::hOrbitV0A_Xn0n' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:99:8: warning: Member variable 'UpcVetoAnalysis::hOrbitV0A_XnXn' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:100:8: warning: Member variable 'UpcVetoAnalysis::hOrbitT0A_Total' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:101:8: warning: Member variable 'UpcVetoAnalysis::hOrbitT0A_0n0n' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:102:8: warning: Member variable 'UpcVetoAnalysis::hOrbitT0A_0nXn' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:103:8: warning: Member variable 'UpcVetoAnalysis::hOrbitT0A_Xn0n' has no initializer. [uninitMemberVarNoCtor]
PWGUD/Tasks/upcVetoAnalysis.cxx:104:8: warning: Member variable 'UpcVetoAnalysis::hOrbitT0A_XnXn' has no initializer. [uninitMemberVarNoCtor]
```

### Tools

#### `Tools/KFparticle/qaKFEventTrack.cxx`

```text
Tools/KFparticle/qaKFEventTrack.cxx:68:29: warning: Member variable 'qaKFEventTrack::lut' has no initializer. [uninitMemberVarNoCtor]
Tools/KFparticle/qaKFEventTrack.cxx:70:7: warning: Member variable 'qaKFEventTrack::runNumber' has no initializer. [uninitMemberVarNoCtor]
Tools/KFparticle/qaKFEventTrack.cxx:525:29: warning: Member variable 'qaKFEvent::lut' has no initializer. [uninitMemberVarNoCtor]
Tools/KFparticle/qaKFEventTrack.cxx:527:7: warning: Member variable 'qaKFEvent::runNumber' has no initializer. [uninitMemberVarNoCtor]
Tools/KFparticle/qaKFEventTrack.cxx:119:88: style: Argument 'ccdb' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:119:106: style: Argument 'ccdbPathGrp' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:119:145: style: Argument 'lut' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:120:35: style: Argument 'isRun3' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:248:108: style: Argument 'source' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:248:126: style: Argument 'pVContrib' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:248:147: style: Argument 'runNumber' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:539:88: style: Argument 'ccdb' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:539:106: style: Argument 'ccdbPathGrp' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:539:145: style: Argument 'lut' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:540:35: style: Argument 'isRun3' shadows outer member [shadowMember]
Tools/KFparticle/qaKFEventTrack.cxx:589:104: style: Argument 'tfID' shadows outer member [shadowMember]
```

#### `Tools/KFparticle/qaKFParticle.cxx`

```text
Tools/KFparticle/qaKFParticle.cxx:74:29: warning: Member variable 'qaKFParticle::lut' has no initializer. [uninitMemberVarNoCtor]
Tools/KFparticle/qaKFParticle.cxx:76:7: warning: Member variable 'qaKFParticle::runNumber' has no initializer. [uninitMemberVarNoCtor]
Tools/KFparticle/qaKFParticle.cxx:159:88: style: Argument 'ccdb' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticle.cxx:159:106: style: Argument 'ccdbPathGrp' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticle.cxx:159:145: style: Argument 'lut' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticle.cxx:160:35: style: Argument 'isRun3' shadows outer member [shadowMember]
```

#### `Tools/KFparticle/qaKFParticleLc.cxx`

```text
Tools/KFparticle/qaKFParticleLc.cxx:67:29: warning: Member variable 'qaKFParticleLc::lut' has no initializer. [uninitMemberVarNoCtor]
Tools/KFparticle/qaKFParticleLc.cxx:69:7: warning: Member variable 'qaKFParticleLc::runNumber' has no initializer. [uninitMemberVarNoCtor]
Tools/KFparticle/qaKFParticleLc.cxx:155:88: style: Argument 'ccdb' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:155:106: style: Argument 'ccdbPathGrp' shadows outer member [shadowMember]
Tools/KFparticle/qaKFParticleLc.cxx:155:145: style: Argument 'lut' shadows outer member [shadowMember]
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

#### `Tools/ML/model.h`

```text
Tools/ML/model.h:142:37: performance: Function 'getInputShapes()' should return member 'mInputShapes' by const reference. [returnByReference]
```

#### `Tools/PIDML/qaPidMl.cxx`

```text
Tools/PIDML/qaPidMl.cxx:341:55: style: inconclusive: Boolean expression 'pidCertainties[index]<kCertaintyThreshold' is used in bitwise operation. Did you mean '||'? [bitwiseOnBoolean]
Tools/PIDML/qaPidMl.cxx:341:114: style: inconclusive: Boolean expression 'pidCertainties[index]==pidCertainties[smallerIndex]' is used in bitwise operation. Did you mean '&&'? [bitwiseOnBoolean]
```

### Tutorials

#### `Tutorials/ML/applyOnnxModel.cxx`

```text
Tutorials/ML/applyOnnxModel.cxx:55:12: style: Variable 'modelOutput' can be declared as pointer to const [constVariablePointer]
```

#### `Tutorials/OpenData/flowAnalysis.cxx`

```text
Tutorials/OpenData/flowAnalysis.cxx:86:24: style: struct member 'flow_base::ncent_bins' is never used. [unusedStructMember]
```

#### `Tutorials/PWGEM/Cocktail/plotLFCocktail.C`

```text
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:37:16: style: C-style pointer casting [cstyleCast]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:51:5: style: C-style pointer casting [cstyleCast]
```

#### `Tutorials/PWGLF/Resonance/resonancesCombine.cxx`

```text
Tutorials/PWGLF/Resonance/resonancesCombine.cxx:124:10: warning: Member variable 'ResonanceCombine::rapidity' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonancesCombine.cxx:124:20: warning: Member variable 'ResonanceCombine::mass' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonancesCombine.cxx:124:26: warning: Member variable 'ResonanceCombine::pT' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonancesCombine.cxx:124:30: warning: Member variable 'ResonanceCombine::paircharge' has no initializer. [uninitMemberVarNoCtor]
```

#### `Tutorials/PWGLF/Resonance/resonances_step1.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step1.cxx:118:10: warning: Member variable 'resonances_tutorial::rapidity' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step1.cxx:118:20: warning: Member variable 'resonances_tutorial::mass' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step1.cxx:118:26: warning: Member variable 'resonances_tutorial::pT' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step1.cxx:118:30: warning: Member variable 'resonances_tutorial::paircharge' has no initializer. [uninitMemberVarNoCtor]
```

#### `Tutorials/PWGLF/Resonance/resonances_step2.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step2.cxx:130:10: warning: Member variable 'resonances_tutorial::rapidity' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step2.cxx:130:20: warning: Member variable 'resonances_tutorial::mass' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step2.cxx:130:26: warning: Member variable 'resonances_tutorial::pT' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step2.cxx:130:30: warning: Member variable 'resonances_tutorial::paircharge' has no initializer. [uninitMemberVarNoCtor]
```

#### `Tutorials/PWGLF/Resonance/resonances_step3.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step3.cxx:73:67: style: Parameter 'resoParents' can be declared as reference to const [constParameterReference]
```

#### `Tutorials/PWGLF/Resonance/resonances_step4.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step4.cxx:101:67: style: Parameter 'resoParents' can be declared as reference to const [constParameterReference]
```

#### `Tutorials/PWGLF/Resonance/resonances_step6.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step6.cxx:137:10: warning: Member variable 'resonances_tutorial::rapidity' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step6.cxx:137:20: warning: Member variable 'resonances_tutorial::mass' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step6.cxx:137:26: warning: Member variable 'resonances_tutorial::pT' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step6.cxx:137:30: warning: Member variable 'resonances_tutorial::paircharge' has no initializer. [uninitMemberVarNoCtor]
Tutorials/PWGLF/Resonance/resonances_step6.cxx:137:30: style: struct member 'resonances_tutorial::paircharge' is never used. [unusedStructMember]
```

#### `Tutorials/PWGUD/UDTutorial_03a.cxx`

```text
Tutorials/PWGUD/UDTutorial_03a.cxx:96:36: style: Argument 'pdg' shadows outer member [shadowMember]
```

#### `Tutorials/PWGUD/UDTutorial_03b.cxx`

```text
Tutorials/PWGUD/UDTutorial_03b.cxx:108:36: style: Argument 'pdg' shadows outer member [shadowMember]
Tutorials/PWGUD/UDTutorial_03b.cxx:143:85: performance: Function parameter 'trackIds' should be passed by const reference. [passedByValue]
Tutorials/PWGUD/UDTutorial_03b.cxx:161:88: performance: Function parameter 'partIds' should be passed by const reference. [passedByValue]
```

#### `Tutorials/PWGUD/UDTutorial_04.cxx`

```text
Tutorials/PWGUD/UDTutorial_04.cxx:105:36: style: Argument 'pdg' shadows outer member [shadowMember]
Tutorials/PWGUD/UDTutorial_04.cxx:140:85: performance: Function parameter 'trackIds' should be passed by const reference. [passedByValue]
Tutorials/PWGUD/UDTutorial_04.cxx:158:88: performance: Function parameter 'partIds' should be passed by const reference. [passedByValue]
```

#### `Tutorials/include/configurableCut.h`

```text
Tutorials/include/configurableCut.h:28:3: style: Class 'configurableCut' has a constructor with 1 argument that is not explicit. [noExplicitConstructor]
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

#### `Tutorials/src/tableIOout.cxx`

```text
Tutorials/src/tableIOout.cxx:46:9: warning: Member variable 'ProduceMinMaxPt::minpt' has no initializer. [uninitMemberVarNoCtor]
Tutorials/src/tableIOout.cxx:47:9: warning: Member variable 'ProduceMinMaxPt::maxpt' has no initializer. [uninitMemberVarNoCtor]
Tutorials/src/tableIOout.cxx:74:9: warning: Member variable 'ProduceMinMaxEta::mineta' has no initializer. [uninitMemberVarNoCtor]
Tutorials/src/tableIOout.cxx:75:9: warning: Member variable 'ProduceMinMaxEta::maxeta' has no initializer. [uninitMemberVarNoCtor]
```

#### `Tutorials/src/tracksCombinations.cxx`

```text
Tutorials/src/tracksCombinations.cxx:131:41: style: Argument 'xBins' shadows outer member [shadowMember]
Tutorials/src/tracksCombinations.cxx:131:74: style: Argument 'yBins' shadows outer member [shadowMember]
```
