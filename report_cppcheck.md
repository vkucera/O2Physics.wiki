# Report from Cppcheck

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `accessMoved`                        | 4 |
| `ctunullpointer`                     | 5 |
| `dangerousTypeCast`                  | 3 |
| `derefInvalidIteratorRedundantCheck` | 2 |
| `duplInheritedMember`                | 1 |
| `identicalConditionAfterEarlyExit`   | 6 |
| `identicalInnerCondition`            | 2 |
| `incorrectLogicOperator`             | 1 |
| `invalidscanf`                       | 4 |
| `noCopyConstructor`                  | 7 |
| `noOperatorEq`                       | 6 |
| `nullPointerDefaultArg`              | 4 |
| `nullPointerRedundantCheck`          | 34 |
| `operatorEqVarError`                 | 4 |
| `throwInEntryPoint`                  | 1 |
| `uninitMemberVar`                    | 154 |
| total                                | 238 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`ALICE3`](#alice3) | 40 | 2.01 |
| [`Common`](#common) | 15 | 0.361 |
| [`PWGCF`](#pwgcf)   | 55 | 0.319 |
| [`PWGDQ`](#pwgdq)   | 2 | 0.0339 |
| [`PWGEM`](#pwgem)   | 80 | 1.13 |
| [`PWGHF`](#pwghf)   | 2 | 0.0184 |
| [`PWGJE`](#pwgje)   | 9 | 0.135 |
| [`PWGLF`](#pwglf)   | 25 | 0.128 |
| [`PWGUD`](#pwgud)   | 10 | 0.233 |
| total               | 238 | 0.277 |

## Issues

### ALICE3

#### `ALICE3/Core/Decayer.h`

```text
ALICE3/Core/Decayer.h:47:3: warning: Member variable 'Decayer::mBz' is not initialized in the constructor. [uninitMemberVar]
```

#### `ALICE3/Core/DetLayer.h`

```text
ALICE3/Core/DetLayer.h:33:3: warning: Member variable 'DetLayer::mR' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:33:3: warning: Member variable 'DetLayer::mZ' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:33:3: warning: Member variable 'DetLayer::mX0' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:33:3: warning: Member variable 'DetLayer::mXrho' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:33:3: warning: Member variable 'DetLayer::mResRPhi' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:33:3: warning: Member variable 'DetLayer::mResZ' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:33:3: warning: Member variable 'DetLayer::mEff' is not initialized in the constructor. [uninitMemberVar]
ALICE3/Core/DetLayer.h:33:3: warning: Member variable 'DetLayer::mType' is not initialized in the constructor. [uninitMemberVar]
```

#### `ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::collisionId' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::pdgCode' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::statusCode' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::flags' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::mothersIds' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::daughtersIdSlice' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::weight' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::px' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::py' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::pz' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::e' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::vx' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::vy' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::vz' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::vt' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::phi' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::eta' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::pt' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::p' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::y' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::isAlive' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyDecayer.cxx:79:5: warning: Member variable 'McParticleAlice3::isPrimary' is not initialized in the constructor. [uninitMemberVar]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:323:7: warning: Struct 'TOFLayerEfficiency' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:323:7: warning: Struct 'TOFLayerEfficiency' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTracker.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:215:5: warning: Member variable 'TrackAlice3::mcLabel' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:215:5: warning: Member variable 'TrackAlice3::isDecayDau' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:215:5: warning: Member variable 'TrackAlice3::isWeakDecayDau' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:215:5: warning: Member variable 'TrackAlice3::isUsedInCascading' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:215:5: warning: Member variable 'TrackAlice3::nSiliconHits' is not initialized in the constructor. [uninitMemberVar]
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:215:5: warning: Member variable 'TrackAlice3::nTPCHits' is not initialized in the constructor. [uninitMemberVar]
```

#### `ALICE3/Tasks/alice3-dilepton.cxx`

```text
ALICE3/Tasks/alice3-dilepton.cxx:707:13: warning: Identical condition '!mcParticle.isPhysicalPrimary()', second condition is always false [identicalConditionAfterEarlyExit]
```

### Common

#### `Common/TableProducer/PID/pidTPC.cxx`

```text
Common/TableProducer/PID/pidTPC.cxx:328:9: warning: Either the condition '!response' is redundant or there is possible null pointer dereference: response. [nullPointerRedundantCheck]
Common/TableProducer/PID/pidTPC.cxx:558:9: warning: Either the condition '!response' is redundant or there is possible null pointer dereference: response. [nullPointerRedundantCheck]
Common/TableProducer/PID/pidTPC.cxx:655:9: warning: Either the condition '!response' is redundant or there is possible null pointer dereference: response. [nullPointerRedundantCheck]
Common/TableProducer/PID/pidTPC.cxx:738:9: warning: Either the condition '!response' is redundant or there is possible null pointer dereference: response. [nullPointerRedundantCheck]
```

#### `Common/TableProducer/occupancyTableProducer.cxx`

```text
Common/TableProducer/occupancyTableProducer.cxx:480:142: warning: Identical condition 'meanRobustTableMode==checkTableMode', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:1806:102: warning: Identical condition 'qaMode==checkQAMode', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:1961:34: warning: Identical condition 'doAmbgUpdate', second condition is always false [identicalConditionAfterEarlyExit]
Common/TableProducer/occupancyTableProducer.cxx:1966:15: warning: Identical condition 'doAmbgUpdate', second condition is always false [identicalConditionAfterEarlyExit]
```

#### `Common/Tools/Multiplicity/macros/runGlauberFit.C`

```text
Common/Tools/Multiplicity/macros/runGlauberFit.C:101:21: warning: Either the condition '!file' is redundant or there is possible null pointer dereference: file. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:104:44: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:105:3: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:112:25: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:113:25: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:114:23: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
Common/Tools/Multiplicity/macros/runGlauberFit.C:114:47: warning: Either the condition '!hV0Mfine' is redundant or there is possible null pointer dereference: hV0Mfine. [nullPointerRedundantCheck]
```

### PWGCF

#### `PWGCF/Core/CorrelationContainer.cxx`

```text
PWGCF/Core/CorrelationContainer.cxx:1003:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
PWGCF/Core/CorrelationContainer.cxx:1013:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `PWGCF/Femto/Core/mcBuilder.h`

```text
PWGCF/Femto/Core/mcBuilder.h:139:42: warning: Either the condition 'it==mCollisionMap.end()' is redundant or there is possible dereference of an invalid iterator: it. [derefInvalidIteratorRedundantCheck]
```

#### `PWGCF/Femto3D/Core/femto3dPairTask.h`

```text
PWGCF/Femto3D/Core/femto3dPairTask.h:180:14: warning: Member variable 'FemtoPair::_magfield1' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:180:14: warning: Member variable 'FemtoPair::_magfield2' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:180:14: warning: Member variable 'FemtoPair::_PDG1' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
PWGCF/Femto3D/Core/femto3dPairTask.h:180:14: warning: Member variable 'FemtoPair::_PDG2' is not assigned a value in 'FemtoPair::operator='. [operatorEqVarError]
```

#### `PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h`

```text
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:193:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:194:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:195:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:196:5: warning: Either the condition 'mHistogramRegistry' is redundant or there is possible null pointer dereference: mHistogramRegistry. [nullPointerRedundantCheck]
```

#### `PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h:71:3: warning: Member variable 'FemtoDreamTrackSelection::nITSclsMin' is not initialized in the constructor. [uninitMemberVar]
PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h:71:3: warning: Member variable 'FemtoDreamTrackSelection::nITSclsIbMin' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:73:3: warning: Member variable 'FemtoUniverseTrackSelection::nTPCsFracMaxSel' is not initialized in the constructor. [uninitMemberVar]
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:73:3: warning: Member variable 'FemtoUniverseTrackSelection::nITSclsMin' is not initialized in the constructor. [uninitMemberVar]
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:73:3: warning: Member variable 'FemtoUniverseTrackSelection::nITSclsIbMin' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/FemtoUniverse/Core/femtoUtils.h`

```text
PWGCF/FemtoUniverse/Core/femtoUtils.h:44:108: warning: Either the condition 'it==vNsigma.end()' is redundant or there is possible dereference of an invalid iterator: it. [derefInvalidIteratorRedundantCheck]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:71:3: warning: Member variable 'FemtoWorldTrackSelection::nITSclsMin' is not initialized in the constructor. [uninitMemberVar]
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:71:3: warning: Member variable 'FemtoWorldTrackSelection::nITSclsIbMin' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/GenericFramework/Core/FlowContainer.cxx`

```text
PWGCF/GenericFramework/Core/FlowContainer.cxx:231:10: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
PWGCF/GenericFramework/Core/FlowContainer.cxx:239:19: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
```

#### `PWGCF/GenericFramework/Core/GFWWeights.cxx`

```text
PWGCF/GenericFramework/Core/GFWWeights.cxx:291:10: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
PWGCF/GenericFramework/Core/GFWWeights.cxx:315:19: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
```

#### `PWGCF/JCorran/Core/FlowJSPCAnalysis.h`

```text
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:32:3: warning: Member variable 'FlowJSPCAnalysis::qvecs' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:32:3: warning: Member variable 'FlowJSPCAnalysis::fHarmosArray' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:32:3: warning: Member variable 'FlowJSPCAnalysis::fCorrelDenoms' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/JCorran/Core/JEPFlowAnalysis.h`

```text
PWGCF/JCorran/Core/JEPFlowAnalysis.h:29:3: warning: Member variable 'JEPFlowAnalysis::mHistRegistry' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/JCorran/Core/JFFlucAnalysis.cxx`

```text
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:22:17: warning: Member variable 'JFFlucAnalysis::ph1' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:22:17: warning: Member variable 'JFFlucAnalysis::pht' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:22:17: warning: Member variable 'JFFlucAnalysis::phs' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:36:17: warning: Member variable 'JFFlucAnalysis::ph1' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:36:17: warning: Member variable 'JFFlucAnalysis::pht' is not initialized in the constructor. [uninitMemberVar]
PWGCF/JCorran/Core/JFFlucAnalysis.cxx:36:17: warning: Member variable 'JFFlucAnalysis::phs' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx`

```text
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:53:14: warning: Struct 'jflucAnalysisTask' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:53:14: warning: Struct 'jflucAnalysisTask' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx`

```text
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:85:14: warning: Struct 'JflucWeightsLoader' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:85:14: warning: Struct 'JflucWeightsLoader' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h`

```text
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
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14221:3: warning: Null pointer dereference: hist [ctunullpointer]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14266:3: warning: Null pointer dereference: hist [ctunullpointer]
PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h:14459:3: warning: Null pointer dereference: hist [ctunullpointer]
```

#### `PWGCF/TableProducer/dptDptFilter.h`

```text
PWGCF/TableProducer/dptDptFilter.h:556:5: warning: Struct 'DptDptTrackSelection' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGCF/TableProducer/dptDptFilter.h:556:5: warning: Struct 'DptDptTrackSelection' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:451:3: warning: The class 'CutWithVariations < float >' defines member function with name 'ClassDef' also defined in its parent class 'CutBrick < float >'. [duplInheritedMember]
```

### PWGDQ

#### `PWGDQ/Core/AnalysisCompositeCut.h`

```text
PWGDQ/Core/AnalysisCompositeCut.h:36:36: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `PWGDQ/Core/MuonMatchingMlResponse.h`

```text
PWGDQ/Core/MuonMatchingMlResponse.h:187:3: warning: Member variable 'MlResponseMFTMuonMatch::mCachedIndexBinning' is not initialized in the constructor. [uninitMemberVar]
```

### PWGEM

#### `PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h`

```text
PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h:217:3: warning: Member variable 'MlResponseDielectronSingleTrack::mCachedIndexBinning' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGEM/Dilepton/Utils/MlResponseO2Track.h`

```text
PWGEM/Dilepton/Utils/MlResponseO2Track.h:189:3: warning: Member variable 'MlResponseO2Track::mCachedIndexBinning' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGEM/Dilepton/Utils/MomentumSmearer.h`

```text
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: Member variable 'MomentumSmearer::fResoND' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: Member variable 'MomentumSmearer::fResoPt' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: Member variable 'MomentumSmearer::fResoEta' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: Member variable 'MomentumSmearer::fResoPhi_Pos' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: Member variable 'MomentumSmearer::fResoPhi_Neg' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: Member variable 'MomentumSmearer::fEff' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: Member variable 'MomentumSmearer::fDCA' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:44:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:47:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:62:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:79:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:94:3: warning: Member variable 'MomentumSmearer::fTimestamp' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Dilepton/Utils/MomentumSmearer.h:138:21: warning: Either the condition '!fDCA' is redundant or there is possible null pointer dereference: fReso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:151:17: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:152:16: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:153:17: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:154:17: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:155:16: warning: Either the condition '!fResoND' is redundant or there is possible null pointer dereference: hs_reso. [nullPointerRedundantCheck]
PWGEM/Dilepton/Utils/MomentumSmearer.h:138:21: warning: Null pointer dereference: fReso [ctunullpointer]
PWGEM/Dilepton/Utils/MomentumSmearer.h:151:17: warning: Null pointer dereference: hs_reso [ctunullpointer]
```

#### `PWGEM/PhotonMeson/Core/PhotonHBT.h`

```text
PWGEM/PhotonMeson/Core/PhotonHBT.h:171:12: warning: Struct 'PhotonHBT' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGEM/PhotonMeson/Core/PhotonHBT.h:171:12: warning: Struct 'PhotonHBT' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGEM/PhotonMeson/Core/V0PhotonCandidate.h`

```text
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::conversionPointx' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::conversionPointy' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::conversionPointz' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::px' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::py' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::pz' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posPx' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posPy' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posPz' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::elePx' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::elePy' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::elePz' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::pT' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posPT' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::elePT' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::dcaXYV0ToPV' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::dcaZV0ToPV' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::alpha' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::qt' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::phiv' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::psipair' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::cospa' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::cospaRZ' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::cospaXY' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::chi2ndf' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::cent' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::pca' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eta' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posEta' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eleEta' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posdcaXY' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posdcaZ' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eledcaXY' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eledcaZ' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posTPCNClsShared' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posTPCNClsFindable' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posTPCNClsFindableMinusShared' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posTPCNClsFindableMinusCrossedRows' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posTPCChi2NCl' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posTPCSignal' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::posITSClusterSizes' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eleTPCNClsShared' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eleTPCNClsFindable' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eleTPCNClsFindableMinusShared' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eleTPCNClsFindableMinusCrossedRows' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eleTPCChi2NCl' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eleTPCSignal' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::eleITSClusterSizes' is not initialized in the constructor. [uninitMemberVar]
PWGEM/PhotonMeson/Core/V0PhotonCandidate.h:36:3: warning: Member variable 'V0PhotonCandidate::centType' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGEM/Tasks/phosAlign.cxx`

```text
PWGEM/Tasks/phosAlign.cxx:317:17: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
```

#### `PWGEM/Tasks/phosCalibration.cxx`

```text
PWGEM/Tasks/phosCalibration.cxx:57:5: warning: Member variable 'photon::fBC' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosCalibration.cxx:57:5: warning: Member variable 'photon::fabsId' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosCalibration.cxx:57:5: warning: Member variable 'photon::fBad' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosCalibration.cxx:59:14: warning: Member variable 'photon::fBC' is not initialized in the constructor. [uninitMemberVar]
PWGEM/Tasks/phosCalibration.cxx:60:14: warning: Member variable 'photon::fBC' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGEM/Tasks/phosNonlin.cxx`

```text
PWGEM/Tasks/phosNonlin.cxx:101:5: warning: Member variable 'Photon::mod' is not initialized in the constructor. [uninitMemberVar]
```

### PWGHF

#### `PWGHF/D2H/Macros/runMassFitter.C`

```text
PWGHF/D2H/Macros/runMassFitter.C:641:3: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `PWGHF/HFC/Macros/DhCorrelationFitter.cxx`

```text
PWGHF/HFC/Macros/DhCorrelationFitter.cxx:125:12: warning: Class 'DhCorrelationFitter' has dynamic memory/resource allocation(s). The copy constructor is explicitly defaulted but the default copy constructor does not work well. It is recommended to define or delete the copy constructor. [noCopyConstructor]
```

### PWGJE

#### `PWGJE/DataModel/EMCALClusterDefinition.h`

```text
PWGJE/DataModel/EMCALClusterDefinition.h:46:3: warning: Member variable 'EMCALClusterDefinition::algorithm' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGJE/TableProducer/secondaryVertexReconstruction.cxx`

```text
PWGJE/TableProducer/secondaryVertexReconstruction.cxx:248:27: warning: Access of moved variable 'arrayMomenta'. [accessMoved]
PWGJE/TableProducer/secondaryVertexReconstruction.cxx:257:27: warning: Access of moved variable 'arrayMomenta'. [accessMoved]
PWGJE/TableProducer/secondaryVertexReconstruction.cxx:266:26: warning: Access of moved variable 'arrayMomenta'. [accessMoved]
PWGJE/TableProducer/secondaryVertexReconstruction.cxx:275:26: warning: Access of moved variable 'arrayMomenta'. [accessMoved]
```

#### `PWGJE/Tasks/emcalGammaGammaBcWise.cxx`

```text
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:78:38: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:79:23: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:83:7: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
PWGJE/Tasks/emcalGammaGammaBcWise.cxx:105:14: warning: Possible null pointer dereference if the default parameter value is used: emcalGeom [nullPointerDefaultArg]
```

### PWGLF

#### `PWGLF/TableProducer/Common/lfTPCPID.cxx`

```text
PWGLF/TableProducer/Common/lfTPCPID.cxx:382:86: warning: Either the condition '!h' is redundant or there is possible null pointer dereference: h. [nullPointerRedundantCheck]
```

#### `PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:258:3: warning: Member variable 'DaughterKf::dcaToPv' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:258:3: warning: Member variable 'DaughterKf::dcaToPvXY' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:258:3: warning: Member variable 'DaughterKf::dcaToPvZ' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:258:3: warning: Member variable 'DaughterKf::active' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:46:3: warning: Member variable 'HyperNucleus::cent' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:46:3: warning: Member variable 'HyperNucleus::occu' is not initialized in the constructor. [uninitMemberVar]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:46:3: warning: Member variable 'HyperNucleus::runNumber' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGLF/Tasks/GlobalEventProperties/dndeta-mft-pp.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/dndeta-mft-pp.cxx:850:45: warning: Logical disjunction always evaluates to true: retrack.ambDegree() > 1 || retrack.ambDegree() <= 1. [incorrectLogicOperator]
```

#### `PWGLF/Tasks/Nuspex/spectraTOF.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTOF.cxx:2133:15: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
```

#### `PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:2494:27: warning: Identical condition 'pdgMother==3312', second condition is always false [identicalConditionAfterEarlyExit]
```

#### `PWGLF/Utils/decay3bodyBuilderHelper.h`

```text
PWGLF/Utils/decay3bodyBuilderHelper.h:98:3: warning: Member variable 'decay3bodyBuilderHelper::decay3body' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/decay3bodyBuilderHelper.h:98:3: warning: Member variable 'decay3bodyBuilderHelper::decay3bodyselections' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/decay3bodyBuilderHelper.h:98:3: warning: Member variable 'decay3bodyBuilderHelper::svertexerselections' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGLF/Utils/nucleiUtils.h`

```text
PWGLF/Utils/nucleiUtils.h:455:3: warning: Member variable 'PidManager::mTpcBetheBlochParams' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/nucleiUtils.h:455:3: warning: Member variable 'PidManager::mSpecies' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGLF/Utils/strangenessBuilderHelper.h`

```text
PWGLF/Utils/strangenessBuilderHelper.h:236:3: warning: Member variable 'strangenessBuilderHelper::v0' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/strangenessBuilderHelper.h:236:3: warning: Member variable 'strangenessBuilderHelper::cascade' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/strangenessBuilderHelper.h:236:3: warning: Member variable 'strangenessBuilderHelper::cascadeselections' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGLF/Utils/strangenessBuilderModule.h`

```text
PWGLF/Utils/strangenessBuilderModule.h:381:3: warning: Member variable 'BuilderModule::mRunNumber' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/strangenessBuilderModule.h:381:3: warning: Member variable 'BuilderModule::thisCascInfo' is not initialized in the constructor. [uninitMemberVar]
```

#### `PWGLF/Utils/svPoolCreator.h`

```text
PWGLF/Utils/svPoolCreator.h:43:3: warning: Member variable 'svPoolCreator::track0Pdg' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/svPoolCreator.h:43:3: warning: Member variable 'svPoolCreator::track1Pdg' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/svPoolCreator.h:43:3: warning: Member variable 'svPoolCreator::trForpool' is not initialized in the constructor. [uninitMemberVar]
PWGLF/Utils/svPoolCreator.h:44:3: warning: Member variable 'svPoolCreator::trForpool' is not initialized in the constructor. [uninitMemberVar]
```

### PWGUD

#### `PWGUD/Core/DGSelector.h`

```text
PWGUD/Core/DGSelector.h:32:26: warning: Class 'DGSelector' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
PWGUD/Core/DGSelector.h:32:26: warning: Class 'DGSelector' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `PWGUD/Core/decayTree.cxx`

```text
PWGUD/Core/decayTree.cxx:222:12: warning: Member variable 'decayTree::fStatus' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:222:12: warning: Member variable 'decayTree::fnTracksMin' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:222:12: warning: Member variable 'decayTree::fnTracksMax' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:222:12: warning: Member variable 'decayTree::frgtwtofMin' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:222:12: warning: Member variable 'decayTree::fdBCMin' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:222:12: warning: Member variable 'decayTree::fdBCMax' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:222:12: warning: Member variable 'decayTree::fChargeState' is not initialized in the constructor. [uninitMemberVar]
PWGUD/Core/decayTree.cxx:222:12: warning: Member variable 'decayTree::fnFinals' is not initialized in the constructor. [uninitMemberVar]
```
