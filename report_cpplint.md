# Report from cpplint

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `build/header_guard`            | 3 |
| `build/include`                 | 1 |
| `build/include_what_you_use`    | 16 |
| `readability/alt_tokens`        | 90 |
| `readability/braces`            | 31 |
| `readability/casting`           | 241 |
| `readability/inheritance`       | 41 |
| `readability/multiline_comment` | 2 |
| `runtime/arrays`                | 14 |
| `runtime/explicit`              | 13 |
| `runtime/int`                   | 37 |
| `runtime/string`                | 10 |
| `whitespace/empty_if_body`      | 2 |
| `whitespace/newline`            | 14 |
| `whitespace/parens`             | 28 |
| total                           | 543 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`ALICE3`](#alice3)                 | 5 | 0.2 |
| [`Common`](#common)                 | 36 | 0.845 |
| [`DPG`](#dpg)                       | 15 | 0.455 |
| [`EventFiltering`](#eventfiltering) | 7 | 0.408 |
| [`PWGCF`](#pwgcf)                   | 216 | 0.987 |
| [`PWGDQ`](#pwgdq)                   | 8 | 0.12 |
| [`PWGEM`](#pwgem)                   | 33 | 0.4 |
| [`PWGHF`](#pwghf)                   | 2 | 0.0163 |
| [`PWGJE`](#pwgje)                   | 27 | 0.343 |
| [`PWGLF`](#pwglf)                   | 153 | 0.623 |
| [`PWGMM`](#pwgmm)                   | 18 | 0.812 |
| [`PWGUD`](#pwgud)                   | 9 | 0.183 |
| [`Tools`](#tools)                   | 3 | 0.522 |
| [`Tutorials`](#tutorials)           | 11 | 1.02 |
| total                               | 543 | 0.532 |

## Issues

### ALICE3

#### `ALICE3/Core/DelphesO2LutWriter.cxx`

```text
ALICE3/Core/DelphesO2LutWriter.cxx:53:  Do not include .C files from other packages  [build/include] [4]
```

#### `ALICE3/Core/FlatTrackSmearer.h`

```text
ALICE3/Core/FlatTrackSmearer.h:67:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
```

#### `ALICE3/TableProducer/alice3TrackingTranslator.cxx`

```text
ALICE3/TableProducer/alice3TrackingTranslator.cxx:443:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
ALICE3/TableProducer/alice3TrackingTranslator.cxx:491:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `ALICE3/Tasks/alice3-qa-multiplicity.cxx`

```text
ALICE3/Tasks/alice3-qa-multiplicity.cxx:44:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

### Common

#### `Common/CCDB/TriggerAliases.cxx`

```text
Common/CCDB/TriggerAliases.cxx:19:  Static/global string variables are not permitted.  [runtime/string] [4]
```

#### `Common/CCDB/macros/upload_event_selection_params.C`

```text
Common/CCDB/macros/upload_event_selection_params.C:38:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
Common/CCDB/macros/upload_event_selection_params.C:39:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
Common/CCDB/macros/upload_event_selection_params.C:40:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
```

#### `Common/Core/PID/TPCPIDResponse.h`

```text
Common/Core/PID/TPCPIDResponse.h:80:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Core/PID/TPCPIDResponse.h:89:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Core/PID/TPCPIDResponse.h:102:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Core/PID/TPCPIDResponse.h:138:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Core/PID/TPCPIDResponse.h:147:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Core/PID/TPCPIDResponse.h:191:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `Common/Core/TrackSelection.cxx`

```text
Common/Core/TrackSelection.cxx:40:  For a static/global string constant, use a C style string instead: "const char TrackSelection::mCutNames[]".  [runtime/string] [4]
```

#### `Common/DataModel/Centrality.h`

```text
Common/DataModel/Centrality.h:103:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:104:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:105:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:110:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:111:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:112:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:113:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:114:  You don't need a ; after a }  [readability/braces] [4]
```

#### `Common/TableProducer/match-mft-ft0.cxx`

```text
Common/TableProducer/match-mft-ft0.cxx:150:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:151:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:166:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:170:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:181:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:186:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:195:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:199:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:206:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

#### `Common/Tasks/checkDataModelMC.cxx`

```text
Common/Tasks/checkDataModelMC.cxx:60:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
```

#### `Common/Tasks/flowTest.cxx`

```text
Common/Tasks/flowTest.cxx:103:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `Common/Tasks/multiplicityQa.cxx`

```text
Common/Tasks/multiplicityQa.cxx:293:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Tasks/multiplicityQa.cxx:294:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Tasks/multiplicityQa.cxx:350:  Using C-style cast.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
```

#### `Common/Tools/Multiplicity/MultModule.h`

```text
Common/Tools/Multiplicity/MultModule.h:482:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
```

#### `Common/Tools/Multiplicity/multCalibrator.cxx`

```text
Common/Tools/Multiplicity/multCalibrator.cxx:356:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
Common/Tools/Multiplicity/multCalibrator.cxx:357:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
```

### DPG

#### `DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx`

```text
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1103:  An else should appear on the same line as the preceding }  [whitespace/newline] [4]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1103:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1115:  An else should appear on the same line as the preceding }  [whitespace/newline] [4]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1115:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1404:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1466:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
```

#### `DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx`

```text
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:996:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
```

#### `DPG/Tasks/AOTTrack/qaEventTrackLite.cxx`

```text
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:339:  Using C-style cast.  Use static_cast<int16_t>(...) instead  [readability/casting] [4]
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:340:  Using C-style cast.  Use static_cast<int16_t>(...) instead  [readability/casting] [4]
```

#### `DPG/Tasks/AOTTrack/qaEventTrackLite.h`

```text
DPG/Tasks/AOTTrack/qaEventTrackLite.h:109:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
```

#### `DPG/Tasks/AOTTrack/qaTrackSplitting.cxx`

```text
DPG/Tasks/AOTTrack/qaTrackSplitting.cxx:103:  Using C-style cast.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
```

#### `DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx`

```text
DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx:59:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx:82:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `DPG/Tasks/TOF/tofSkimsTableCreator.h`

```text
DPG/Tasks/TOF/tofSkimsTableCreator.h:49:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
```

#### `DPG/Tasks/TPC/tpcTreeCreatorLight.cxx`

```text
DPG/Tasks/TPC/tpcTreeCreatorLight.cxx:90:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

### EventFiltering

#### `EventFiltering/PWGUD/diffractionBCFilter.cxx`

```text
EventFiltering/PWGUD/diffractionBCFilter.cxx:115:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:119:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:131:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:198:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:203:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:215:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
```

#### `EventFiltering/PWGUD/diffractionFilter.cxx`

```text
EventFiltering/PWGUD/diffractionFilter.cxx:92:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

### PWGCF

#### `PWGCF/Core/CorrelationContainer.cxx`

```text
PWGCF/Core/CorrelationContainer.cxx:115:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGCF/Core/CorrelationContainer.cxx:425:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:730:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:838:  Using C-style cast.  Use reinterpret_cast<THnBase*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1012:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1022:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1172:  Using C-style cast.  Use reinterpret_cast<TH1D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1173:  Using C-style cast.  Use reinterpret_cast<TH3D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1178:  Using C-style cast.  Use reinterpret_cast<TH1D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1179:  Using C-style cast.  Use reinterpret_cast<TH3D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1432:  Using C-style cast.  Use reinterpret_cast<THnBase*>(...) instead  [readability/casting] [4]
```

#### `PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:197:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:183:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:99:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:91:  You don't need a ; after a }  [readability/braces] [4]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:345:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:345:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:345:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:392:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:418:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:477:  An else should appear on the same line as the preceding }  [whitespace/newline] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:219:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:231:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:237:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:241:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:89:  For a static/global string constant, use a C style string instead: "const char CorEventDepNames[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:104:  For a static/global string constant, use a C style string instead: "const char CorTrackDepNames[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:204:  For a static/global string constant, use a C style string instead: "const char BinningSuffix[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:205:  For a static/global string constant, use a C style string instead: "const char CutSuffix[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:206:  For a static/global string constant, use a C style string instead: "const char CorrelatorHistPrefix[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:1307:  Using deprecated casting style.  Use static_cast<double>(...) instead  [readability/casting] [4]
```

#### `PWGCF/Tutorial/CFTutorialTask4.cxx`

```text
PWGCF/Tutorial/CFTutorialTask4.cxx:126:  Use operator || instead of or  [readability/alt_tokens] [2]
```

#### `PWGCF/Tutorial/CFTutorialTask5.cxx`

```text
PWGCF/Tutorial/CFTutorialTask5.cxx:136:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/Tutorial/CFTutorialTask5.cxx:159:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/Tutorial/CFTutorialTask5.cxx:187:  Use operator || instead of or  [readability/alt_tokens] [2]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:69:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:87:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:315:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:315:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:315:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:338:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:338:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:338:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:477:  If statement had no body and no else clause  [whitespace/empty_if_body] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:113:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:143:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:233:  If statement had no body and no else clause  [whitespace/empty_if_body] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:79:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:238:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:238:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:238:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:260:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:260:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:260:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:284:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:284:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:284:  Use operator || instead of or  [readability/alt_tokens] [2]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:100:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:135:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:136:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.cxx:56:  Use operator ! instead of not  [readability/alt_tokens] [2]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:54:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:120:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:151:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:151:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:224:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:224:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:230:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:254:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:285:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:285:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:358:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:358:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:364:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:390:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:423:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:423:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:501:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:501:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:508:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:508:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:534:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:567:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:567:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:644:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:644:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:651:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:651:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:682:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:684:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:719:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:719:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:719:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:761:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:761:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:843:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:843:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:843:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:861:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:861:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:970:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:970:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1029:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1029:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1041:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1042:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1191:  For a static/global string constant, use a C style string instead: "const char TrackSelectionBrick::mCutNames[]".  [runtime/string] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:49:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:79:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:113:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:114:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:118:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:119:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:120:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:157:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:158:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:163:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:184:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:185:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:189:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:190:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:191:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:228:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:229:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:234:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:255:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:256:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:260:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:261:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:262:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:281:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:281:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:300:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:301:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:306:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:329:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:330:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:334:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:335:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:336:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:355:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:355:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:374:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:375:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:380:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:405:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:406:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:410:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:411:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:415:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:435:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:436:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:444:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:445:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:446:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:447:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:470:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:513:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:514:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:535:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:540:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:540:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:540:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:541:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:541:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:541:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:542:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:542:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:542:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:543:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:543:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:543:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:544:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:544:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:544:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:545:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:545:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:545:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:580:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:581:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:582:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:583:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:584:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:585:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:586:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:587:  Use operator ! instead of not  [readability/alt_tokens] [2]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:79:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:97:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:181:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:182:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:183:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:184:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:185:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:186:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:187:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:188:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:189:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:235:  Using C-style cast.  Use reinterpret_cast<SpecialCutBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:297:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:297:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:297:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:342:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:342:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:342:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:361:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:366:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:371:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:376:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:381:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:386:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:391:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:396:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:445:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:169:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:196:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:201:  Use operator ! instead of not  [readability/alt_tokens] [2]
```

### PWGDQ

#### `PWGDQ/Core/AnalysisCompositeCut.h`

```text
PWGDQ/Core/AnalysisCompositeCut.h:30:  Constructors callable with one argument should be marked explicit.  [runtime/explicit] [4]
```

#### `PWGDQ/Core/MCSignal.h`

```text
PWGDQ/Core/MCSignal.h:334:  Complex multi-line /*...*/-style comment found. Lint may give bogus warnings.  Consider replacing these with //-style comments, with #if 0...#endif, or with more clearly structured multi-line comments.  [readability/multiline_comment] [5]
```

#### `PWGDQ/Macros/fit_library/CB2Pdf.cxx`

```text
PWGDQ/Macros/fit_library/CB2Pdf.cxx:67:  Use operator && instead of and  [readability/alt_tokens] [2]
```

#### `PWGDQ/Macros/fit_library/CB2Pdf.h`

```text
PWGDQ/Macros/fit_library/CB2Pdf.h:28:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGDQ/Macros/fit_library/ExpPdf.h`

```text
PWGDQ/Macros/fit_library/ExpPdf.h:28:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGDQ/Macros/fit_library/GausPdf.h`

```text
PWGDQ/Macros/fit_library/GausPdf.h:28:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGDQ/Macros/fit_library/Pol4ExpPdf.h`

```text
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:31:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGDQ/Macros/fit_library/VWGPdf.h`

```text
PWGDQ/Macros/fit_library/VWGPdf.h:28:  You don't need a ; after a }  [readability/braces] [4]
```

### PWGEM

#### `PWGEM/Dilepton/DataModel/EvSelFlags.h`

```text
PWGEM/Dilepton/DataModel/EvSelFlags.h:12:  #ifndef header guard has wrong style, please use: PWGEM_DILEPTON_DATAMODEL_EVSELFLAGS_H_  [build/header_guard] [5]
PWGEM/Dilepton/DataModel/EvSelFlags.h:40:  #endif line should be "#endif  // PWGEM_DILEPTON_DATAMODEL_EVSELFLAGS_H_"  [build/header_guard] [5]
```

#### `PWGEM/Dilepton/DataModel/dileptonTables.h`

```text
PWGEM/Dilepton/DataModel/dileptonTables.h:1237:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
PWGEM/Dilepton/DataModel/dileptonTables.h:1284:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
PWGEM/Dilepton/DataModel/dileptonTables.h:1290:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
```

#### `PWGEM/Dilepton/DataModel/lmeeMLTables.h`

```text
PWGEM/Dilepton/DataModel/lmeeMLTables.h:65:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
```

#### `PWGEM/Dilepton/Tasks/MCtemplates.cxx`

```text
PWGEM/Dilepton/Tasks/MCtemplates.cxx:304:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:326:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:331:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:338:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:534:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:547:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:552:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:566:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:574:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:581:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
```

#### `PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx`

```text
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:272:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:385:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:718:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:926:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:945:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:952:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:960:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1055:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1149:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1160:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1169:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1209:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1743:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1798:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1811:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1819:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
```

#### `PWGEM/Tasks/phosCalibration.cxx`

```text
PWGEM/Tasks/phosCalibration.cxx:106:  Add #include <string> for string  [build/include_what_you_use] [4]
```

### PWGHF

#### `PWGHF/HFC/Macros/FitCorrel.C`

```text
PWGHF/HFC/Macros/FitCorrel.C:113:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
PWGHF/HFC/Macros/FitCorrel.C:132:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
```

### PWGJE

#### `PWGJE/DataModel/JetReducedData.h`

```text
PWGJE/DataModel/JetReducedData.h:389:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedData.h:391:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedData.h:393:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
```

#### `PWGJE/DataModel/JetReducedDataDQ.h`

```text
PWGJE/DataModel/JetReducedDataDQ.h:103:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedDataDQ.h:105:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedDataDQ.h:107:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
```

#### `PWGJE/DataModel/JetReducedDataV0.h`

```text
PWGJE/DataModel/JetReducedDataV0.h:91:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedDataV0.h:93:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedDataV0.h:95:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
```

#### `PWGJE/Tasks/jetOutlierQA.cxx`

```text
PWGJE/Tasks/jetOutlierQA.cxx:361:  Using deprecated casting style.  Use static_cast<double>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:364:  Using deprecated casting style.  Use static_cast<double>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:610:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:611:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:661:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:662:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:663:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:664:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:665:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:668:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:674:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:686:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:702:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:714:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:715:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `PWGJE/Tasks/triggerCorrelations.cxx`

```text
PWGJE/Tasks/triggerCorrelations.cxx:41:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGJE/Tasks/triggerCorrelations.cxx:42:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGJE/Tasks/triggerCorrelations.cxx:43:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

### PWGLF

#### `PWGLF/TableProducer/Common/lfTPCPID.cxx`

```text
PWGLF/TableProducer/Common/lfTPCPID.cxx:79:  For a static/global string constant, use a C style string instead: "const char defaultOptions[]".  [runtime/string] [4]
PWGLF/TableProducer/Common/lfTPCPID.cxx:92:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
```

#### `PWGLF/TableProducer/Common/zdc2stagecalibration.cxx`

```text
PWGLF/TableProducer/Common/zdc2stagecalibration.cxx:171:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/TableProducer/Common/zdc2stagecalibration.cxx:178:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `PWGLF/TableProducer/Nuspex/hyhe4builder.cxx`

```text
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:93:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx`

```text
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:72:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:73:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGLF/TableProducer/Resonances/cksspinalignment.cxx`

```text
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:142:  Complex multi-line /*...*/-style comment found. Lint may give bogus warnings.  Consider replacing these with //-style comments, with #if 0...#endif, or with more clearly structured multi-line comments.  [readability/multiline_comment] [5]
```

#### `PWGLF/TableProducer/Resonances/doublephitable.cxx`

```text
PWGLF/TableProducer/Resonances/doublephitable.cxx:462:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `PWGLF/TableProducer/Resonances/xi1530kaonreducedtable.cxx`

```text
PWGLF/TableProducer/Resonances/xi1530kaonreducedtable.cxx:512:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascadefinder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:226:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:316:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascadeflow.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1407:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1738:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2189:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2214:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2395:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2554:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:161:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:690:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
```

#### `PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx`

```text
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:94:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Nuspex/hyhe4analysis.cxx`

```text
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:63:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:64:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:66:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:67:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:68:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:69:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:194:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:195:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:121:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/efficiencyQA.cxx`

```text
PWGLF/Tasks/QC/efficiencyQA.cxx:510:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/efficiencyQA.cxx:532:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/efficiencyQA.cxx:710:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/QC/findableStudy.cxx`

```text
PWGLF/Tasks/QC/findableStudy.cxx:360:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:376:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:377:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:378:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:379:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:380:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:381:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/QC/straRecoStudy.cxx`

```text
PWGLF/Tasks/QC/straRecoStudy.cxx:101:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:102:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:103:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:104:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:105:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:106:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:107:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:108:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:109:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:110:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:112:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:113:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:114:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:331:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:355:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:359:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:360:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:379:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:380:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:568:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:569:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:719:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:720:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:721:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/QC/strangenessQCPP.cxx`

```text
PWGLF/Tasks/QC/strangenessQCPP.cxx:97:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/Resonances/f1protoncorrelation.cxx`

```text
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:199:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:205:  Using C-style cast.  Use static_cast<size_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:209:  Using C-style cast.  Use static_cast<size_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:212:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:213:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:233:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:245:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:247:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:393:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:395:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:991:  Using C-style cast.  Use static_cast<size_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:1137:  Using C-style cast.  Use static_cast<size_t>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/Resonances/lambdav2.cxx`

```text
PWGLF/Tasks/Resonances/lambdav2.cxx:221:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGLF/Tasks/Resonances/lambdav2.cxx:230:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
```

#### `PWGLF/Tasks/Strangeness/forwardlambdakzeroanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/forwardlambdakzeroanalysis.cxx:1254:  Add #include <algorithm> for max  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Strangeness/lambdapolsp.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:644:  Add #include <algorithm> for max  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:403:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:436:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:438:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:824:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1563:  Using C-style cast.  Use static_cast<size_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1779:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1946:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1971:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2160:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2176:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2265:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2280:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2378:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2379:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2749:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2804:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2809:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2923:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2931:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3056:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3106:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3304:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3367:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3372:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3491:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3499:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3628:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3681:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3869:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3931:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3936:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4049:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4056:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4184:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4239:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:1477:  You don't need a ; after a }  [readability/braces] [4]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:1548:  You don't need a ; after a }  [readability/braces] [4]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:1731:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx`

```text
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:1917:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:1927:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:2015:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:2025:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:2073:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:2088:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Strangeness/strangenessInJetsIons.cxx:2209:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `PWGLF/Utils/mcCentralityModule.h`

```text
PWGLF/Utils/mcCentralityModule.h:736:  #endif line should be "#endif  // PWGLF_UTILS_MCCENTRALITYMODULE_H_"  [build/header_guard] [5]
PWGLF/Utils/mcCentralityModule.h:260:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
PWGLF/Utils/mcCentralityModule.h:379:  Using C-style cast.  Use reinterpret_cast<THist*>(...) instead  [readability/casting] [4]
PWGLF/Utils/mcCentralityModule.h:408:  Using C-style cast.  Use reinterpret_cast<TH1D*>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Utils/v0SelectionGroup.cxx`

```text
PWGLF/Utils/v0SelectionGroup.cxx:35:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:36:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:37:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:38:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:43:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:45:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:48:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:49:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:50:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:54:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:56:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:58:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:61:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:63:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:66:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:67:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:68:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:72:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:74:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:76:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:80:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:81:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:82:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
```

### PWGMM

#### `PWGMM/Mult/TableProducer/percentiles.cxx`

```text
PWGMM/Mult/TableProducer/percentiles.cxx:62:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/TableProducer/reducer.cxx`

```text
PWGMM/Mult/TableProducer/reducer.cxx:102:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:103:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:105:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:106:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:108:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:124:  Using deprecated casting style.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:124:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:125:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:150:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:154:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:218:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
```

#### `PWGMM/Mult/Tasks/dndeta.cxx`

```text
PWGMM/Mult/Tasks/dndeta.cxx:476:  Using C-style cast.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGMM/Mult/Tasks/dndeta.cxx:296:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/Tasks/effpt-mft.cxx`

```text
PWGMM/Mult/Tasks/effpt-mft.cxx:115:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGMM/Mult/Tasks/puremc-dndeta.cxx`

```text
PWGMM/Mult/Tasks/puremc-dndeta.cxx:81:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/Tasks/run2dndeta.cxx`

```text
PWGMM/Mult/Tasks/run2dndeta.cxx:203:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/Tasks/run2dndeta.cxx:238:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

### PWGUD

#### `PWGUD/TableProducer/DGBCCandProducer.cxx`

```text
PWGUD/TableProducer/DGBCCandProducer.cxx:134:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:150:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:218:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:234:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
```

#### `PWGUD/Tasks/sgFITAnalyzer.cxx`

```text
PWGUD/Tasks/sgFITAnalyzer.cxx:88:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgSpectraAnalyzer.cxx`

```text
PWGUD/Tasks/sgSpectraAnalyzer.cxx:333:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx`

```text
PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx:541:  Using C-style cast.  Use reinterpret_cast<TObject*>(...) instead  [readability/casting] [4]
PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx:544:  Using C-style cast.  Use reinterpret_cast<TObject*>(...) instead  [readability/casting] [4]
PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx:547:  Using C-style cast.  Use reinterpret_cast<TObject*>(...) instead  [readability/casting] [4]
```

### Tools

#### `Tools/KFparticle/qaKFEventTrack.cxx`

```text
Tools/KFparticle/qaKFEventTrack.cxx:250:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Tools/KFparticle/qaKFEventTrack.cxx:632:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
```

#### `Tools/KFparticle/qaKFParticleLc.cxx`

```text
Tools/KFparticle/qaKFParticleLc.cxx:419:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

### Tutorials

#### `Tutorials/ML/applyMlSelection.cxx`

```text
Tutorials/ML/applyMlSelection.cxx:63:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `Tutorials/OpenData/flowAnalysis.cxx`

```text
Tutorials/OpenData/flowAnalysis.cxx:90:  Using C-style cast.  Use static_cast<uint16_t>(...) instead  [readability/casting] [4]
Tutorials/OpenData/flowAnalysis.cxx:289:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `Tutorials/src/associatedExample.cxx`

```text
Tutorials/src/associatedExample.cxx:153:  You don't need a ; after a }  [readability/braces] [4]
```

#### `Tutorials/src/ccdbaccess.cxx`

```text
Tutorials/src/ccdbaccess.cxx:42:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `Tutorials/src/configurableObjects.cxx`

```text
Tutorials/src/configurableObjects.cxx:68:  For a static/global string constant, use a C style string instead: "const char defaultmS[]".  [runtime/string] [4]
```

#### `Tutorials/src/efficiencyGlobal.cxx`

```text
Tutorials/src/efficiencyGlobal.cxx:40:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `Tutorials/src/efficiencyPerRun.cxx`

```text
Tutorials/src/efficiencyPerRun.cxx:43:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `Tutorials/src/extendedTables.cxx`

```text
Tutorials/src/extendedTables.cxx:124:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `Tutorials/src/preprocess.cxx`

```text
Tutorials/src/preprocess.cxx:44:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `Tutorials/src/reweighting.cxx`

```text
Tutorials/src/reweighting.cxx:109:  Add #include <string> for string  [build/include_what_you_use] [4]
```
