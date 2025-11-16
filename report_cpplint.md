# Report from cpplint

## Summary

| category | issues |
|---|---|
| `build/c++17` |                    1 |
| `build/header_guard` |             95 |
| `build/include` |                  12 |
| `build/include_what_you_use` |     348 |
| `build/storage_class` |            1 |
| `readability/alt_tokens` |         105 |
| `readability/braces` |             34 |
| `readability/casting` |            224 |
| `readability/inheritance` |        41 |
| `readability/multiline_comment` |  1 |
| `readability/namespace` |          1 |
| `runtime/arrays` |                 12 |
| `runtime/explicit` |               18 |
| `runtime/int` |                    30 |
| `runtime/string` |                 12 |
| `whitespace/empty_if_body` |       2 |
| `whitespace/ending_newline` |      10 |
| `whitespace/newline` |             16 |
| `whitespace/parens` |              28 |
| total |                          991 |

## Issues

### ALICE3

#### `ALICE3/Core/ALICE3CoreLinkDef.h`

```text
ALICE3/Core/ALICE3CoreLinkDef.h:0:  No #ifndef header guard found, suggested CPP variable is: ALICE3_CORE_ALICE3CORELINKDEF_H_  [build/header_guard] [5]
```

#### `ALICE3/Core/DelphesO2LutWriter.cxx`

```text
ALICE3/Core/DelphesO2LutWriter.cxx:40:  Do not include .C files from other packages  [build/include] [4]
```

#### `ALICE3/Core/TOFResoALICE3.h`

```text
ALICE3/Core/TOFResoALICE3.h:19:  #ifndef header guard has wrong style, please use: ALICE3_CORE_TOFRESOALICE3_H_  [build/header_guard] [5]
ALICE3/Core/TOFResoALICE3.h:75:  #endif line should be "#endif  // ALICE3_CORE_TOFRESOALICE3_H_"  [build/header_guard] [5]
ALICE3/Core/TOFResoALICE3.h:34:  You don't need a ; after a }  [readability/braces] [4]
```

#### `ALICE3/DataModel/ECAL.h`

```text
ALICE3/DataModel/ECAL.h:19:  #ifndef header guard has wrong style, please use: ALICE3_DATAMODEL_ECAL_H_  [build/header_guard] [5]
ALICE3/DataModel/ECAL.h:56:  #endif line should be "#endif  // ALICE3_DATAMODEL_ECAL_H_"  [build/header_guard] [5]
```

#### `ALICE3/DataModel/FTOF.h`

```text
ALICE3/DataModel/FTOF.h:19:  #ifndef header guard has wrong style, please use: ALICE3_DATAMODEL_FTOF_H_  [build/header_guard] [5]
ALICE3/DataModel/FTOF.h:64:  #endif line should be "#endif  // ALICE3_DATAMODEL_FTOF_H_"  [build/header_guard] [5]
```

#### `ALICE3/DataModel/MID.h`

```text
ALICE3/DataModel/MID.h:19:  #ifndef header guard has wrong style, please use: ALICE3_DATAMODEL_MID_H_  [build/header_guard] [5]
ALICE3/DataModel/MID.h:44:  #endif line should be "#endif  // ALICE3_DATAMODEL_MID_H_"  [build/header_guard] [5]
```

#### `ALICE3/DataModel/RICH.h`

```text
ALICE3/DataModel/RICH.h:19:  #ifndef header guard has wrong style, please use: ALICE3_DATAMODEL_RICH_H_  [build/header_guard] [5]
ALICE3/DataModel/RICH.h:179:  #endif line should be "#endif  // ALICE3_DATAMODEL_RICH_H_"  [build/header_guard] [5]
```

#### `ALICE3/TableProducer/alice3-centrality.cxx`

```text
ALICE3/TableProducer/alice3-centrality.cxx:42:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
ALICE3/TableProducer/alice3-centrality.cxx:35:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `ALICE3/TableProducer/alice3-decayfinder.cxx`

```text
ALICE3/TableProducer/alice3-decayfinder.cxx:638:  Using C-style cast.  Use static_cast<double>(...) instead  [readability/casting] [4]
ALICE3/TableProducer/alice3-decayfinder.cxx:785:  Using C-style cast.  Use static_cast<double>(...) instead  [readability/casting] [4]
ALICE3/TableProducer/alice3-decayfinder.cxx:785:  Add #include <algorithm> for min  [build/include_what_you_use] [4]
```

#### `ALICE3/Tasks/alice3-lutmaker.cxx`

```text
ALICE3/Tasks/alice3-lutmaker.cxx:36:  Add #include <utility> for swap  [build/include_what_you_use] [4]
ALICE3/Tasks/alice3-lutmaker.cxx:206:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `ALICE3/Tasks/alice3-qa-multiplicity.cxx`

```text
ALICE3/Tasks/alice3-qa-multiplicity.cxx:34:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `ALICE3/Tasks/alice3-qa-singleparticle.cxx`

```text
ALICE3/Tasks/alice3-qa-singleparticle.cxx:539:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `ALICE3/Tasks/alice3TrackingPerformance.cxx`

```text
ALICE3/Tasks/alice3TrackingPerformance.cxx:35:  Add #include <memory> for shared_ptr<>  [build/include_what_you_use] [4]
```

#### `ALICE3/Tasks/pidRICHqa.cxx`

```text
ALICE3/Tasks/pidRICHqa.cxx:32:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
ALICE3/Tasks/pidRICHqa.cxx:36:  Add #include <utility> for swap  [build/include_what_you_use] [4]
```

#### `ALICE3/macros/testFastTracker.C`

```text
ALICE3/macros/testFastTracker.C:23:  Add #include <string> for string  [build/include_what_you_use] [4]
```

### Common

#### `Common/CCDB/TriggerAliases.cxx`

```text
Common/CCDB/TriggerAliases.cxx:19:  Static/global string variables are not permitted.  [runtime/string] [4]
```

#### `Common/CCDB/macros/ctpRateF.C`

```text
Common/CCDB/macros/ctpRateF.C:126:  Add #include <string> for string  [build/include_what_you_use] [4]
Common/CCDB/macros/ctpRateF.C:163:  Add #include <iostream> for cout  [build/include_what_you_use] [4]
```

#### `Common/CCDB/macros/upload_event_selection_params.C`

```text
Common/CCDB/macros/upload_event_selection_params.C:31:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
Common/CCDB/macros/upload_event_selection_params.C:32:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
Common/CCDB/macros/upload_event_selection_params.C:33:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
Common/CCDB/macros/upload_event_selection_params.C:252:  Add #include <cstdio> for printf  [build/include_what_you_use] [4]
```

#### `Common/CCDB/macros/upload_event_selection_params_run3.C`

```text
Common/CCDB/macros/upload_event_selection_params_run3.C:143:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `Common/Core/EventMixing.h`

```text
Common/Core/EventMixing.h:12:  #ifndef header guard has wrong style, please use: COMMON_CORE_EVENTMIXING_H_  [build/header_guard] [5]
Common/Core/EventMixing.h:50:  #endif line should be "#endif  // COMMON_CORE_EVENTMIXING_H_"  [build/header_guard] [5]
```

#### `Common/Core/PID/TPCPIDResponse.h`

```text
Common/Core/PID/TPCPIDResponse.h:80:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Core/PID/TPCPIDResponse.h:89:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Core/PID/TPCPIDResponse.h:133:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Core/PID/TPCPIDResponse.h:182:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `Common/Core/TrackSelection.cxx`

```text
Common/Core/TrackSelection.cxx:42:  For a static/global string constant, use a C style string instead: "const char TrackSelection::mCutNames[]".  [runtime/string] [4]
```

#### `Common/Core/Zorro.h`

```text
Common/Core/Zorro.h:19:  #ifndef header guard has wrong style, please use: COMMON_CORE_ZORRO_H_  [build/header_guard] [5]
Common/Core/Zorro.h:106:  #endif line should be "#endif  // COMMON_CORE_ZORRO_H_"  [build/header_guard] [5]
```

#### `Common/Core/ZorroHelper.h`

```text
Common/Core/ZorroHelper.h:13:  #ifndef header guard has wrong style, please use: COMMON_CORE_ZORROHELPER_H_  [build/header_guard] [5]
Common/Core/ZorroHelper.h:24:  #endif line should be "#endif  // COMMON_CORE_ZORROHELPER_H_"  [build/header_guard] [5]
```

#### `Common/Core/ZorroSummary.h`

```text
Common/Core/ZorroSummary.h:13:  #ifndef header guard has wrong style, please use: COMMON_CORE_ZORROSUMMARY_H_  [build/header_guard] [5]
Common/Core/ZorroSummary.h:83:  #endif line should be "#endif  // COMMON_CORE_ZORROSUMMARY_H_"  [build/header_guard] [5]
```

#### `Common/DataModel/Centrality.h`

```text
Common/DataModel/Centrality.h:93:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:94:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:95:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:100:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:101:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:102:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:103:  You don't need a ; after a }  [readability/braces] [4]
Common/DataModel/Centrality.h:104:  You don't need a ; after a }  [readability/braces] [4]
```

#### `Common/TableProducer/match-mft-ft0.cxx`

```text
Common/TableProducer/match-mft-ft0.cxx:127:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:131:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:158:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:159:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:174:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:178:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:189:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:194:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:198:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:205:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:209:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:212:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:218:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:228:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
Common/TableProducer/match-mft-ft0.cxx:233:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
```

#### `Common/TableProducer/timestamp.cxx`

```text
Common/TableProducer/timestamp.cxx:129:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

#### `Common/Tasks/checkDataModelMC.cxx`

```text
Common/Tasks/checkDataModelMC.cxx:44:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Tasks/checkDataModelMC.cxx:58:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Common/Tasks/checkDataModelMC.cxx:102:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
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

#### `Common/Tools/EventSelectionModule.h`

```text
Common/Tools/EventSelectionModule.h:1046:  An else should appear on the same line as the preceding }  [whitespace/newline] [4]
```

#### `Common/Tools/Multiplicity/MultModule.h`

```text
Common/Tools/Multiplicity/MultModule.h:456:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
```

#### `Common/Tools/Multiplicity/multCalibrator.cxx`

```text
Common/Tools/Multiplicity/multCalibrator.cxx:269:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
Common/Tools/Multiplicity/multCalibrator.cxx:270:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
```

#### `Common/Tools/Multiplicity/multToolsLinkDef.h`

```text
Common/Tools/Multiplicity/multToolsLinkDef.h:0:  No #ifndef header guard found, suggested CPP variable is: COMMON_TOOLS_MULTIPLICITY_MULTTOOLSLINKDEF_H_  [build/header_guard] [5]
```

#### `Common/Tools/timestampModule.h`

```text
Common/Tools/timestampModule.h:139:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

#### `Common/Tools/trackSelectionRequestLinkDef.h`

```text
Common/Tools/trackSelectionRequestLinkDef.h:0:  No #ifndef header guard found, suggested CPP variable is: COMMON_TOOLS_TRACKSELECTIONREQUESTLINKDEF_H_  [build/header_guard] [5]
```

### DPG

#### `DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx`

```text
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1098:  An else should appear on the same line as the preceding }  [whitespace/newline] [4]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1098:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1110:  An else should appear on the same line as the preceding }  [whitespace/newline] [4]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1110:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1399:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
DPG/Tasks/AOTEvent/detectorOccupancyQa.cxx:1461:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
```

#### `DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx`

```text
DPG/Tasks/AOTEvent/lightIonsEvSelQa.cxx:998:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
```

#### `DPG/Tasks/AOTEvent/matchingQa.cxx`

```text
DPG/Tasks/AOTEvent/matchingQa.cxx:377:  Add #include <algorithm> for sort  [build/include_what_you_use] [4]
DPG/Tasks/AOTEvent/matchingQa.cxx:539:  Add #include <map> for map<>  [build/include_what_you_use] [4]
DPG/Tasks/AOTEvent/matchingQa.cxx:703:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `DPG/Tasks/AOTTrack/MonitorFilterBit.cxx`

```text
DPG/Tasks/AOTTrack/MonitorFilterBit.cxx:378:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `DPG/Tasks/AOTTrack/V0Cascades/qaEfficiencyV0s.cxx`

```text
DPG/Tasks/AOTTrack/V0Cascades/qaEfficiencyV0s.cxx:57:  Add #include <memory> for shared_ptr<>  [build/include_what_you_use] [4]
```

#### `DPG/Tasks/AOTTrack/qaEventTrack.h`

```text
DPG/Tasks/AOTTrack/qaEventTrack.h:0:  No #ifndef header guard found, suggested CPP variable is: DPG_TASKS_AOTTRACK_QAEVENTTRACK_H_  [build/header_guard] [5]
DPG/Tasks/AOTTrack/qaEventTrack.h:105:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
```

#### `DPG/Tasks/AOTTrack/qaEventTrackLite.cxx`

```text
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:329:  Using C-style cast.  Use static_cast<int16_t>(...) instead  [readability/casting] [4]
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:330:  Using C-style cast.  Use static_cast<int16_t>(...) instead  [readability/casting] [4]
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:128:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:159:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `DPG/Tasks/AOTTrack/qaPrimVtxVsTime.cxx`

```text
DPG/Tasks/AOTTrack/qaPrimVtxVsTime.cxx:34:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `DPG/Tasks/AOTTrack/qaTrackSplitting.cxx`

```text
DPG/Tasks/AOTTrack/qaTrackSplitting.cxx:87:  Using C-style cast.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
DPG/Tasks/AOTTrack/qaTrackSplitting.cxx:122:  Add #include <memory> for shared_ptr<>  [build/include_what_you_use] [4]
DPG/Tasks/AOTTrack/qaTrackSplitting.cxx:124:  Add #include <map> for map<>  [build/include_what_you_use] [4]
DPG/Tasks/AOTTrack/qaTrackSplitting.cxx:124:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `DPG/Tasks/ITS/filterTracks.cxx`

```text
DPG/Tasks/ITS/filterTracks.cxx:169:  Storage-class specifier (static, extern, typedef, etc) should be at the beginning of the declaration.  [build/storage_class] [5]
DPG/Tasks/ITS/filterTracks.cxx:311:  You don't need a ; after a }  [readability/braces] [4]
DPG/Tasks/ITS/filterTracks.cxx:319:  You don't need a ; after a }  [readability/braces] [4]
DPG/Tasks/ITS/filterTracks.cxx:326:  You don't need a ; after a }  [readability/braces] [4]
DPG/Tasks/ITS/filterTracks.cxx:333:  You don't need a ; after a }  [readability/braces] [4]
```

#### `DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx`

```text
DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx:56:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx:79:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx:87:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `DPG/Tasks/TOF/tofOfflineCalib.cxx`

```text
DPG/Tasks/TOF/tofOfflineCalib.cxx:64:  Add #include <memory> for shared_ptr<>  [build/include_what_you_use] [4]
```

#### `DPG/Tasks/TOF/tofSkimsTableCreator.h`

```text
DPG/Tasks/TOF/tofSkimsTableCreator.h:46:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
```

#### `DPG/Tasks/TPC/tpcTreeCreatorLight.cxx`

```text
DPG/Tasks/TPC/tpcTreeCreatorLight.cxx:91:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

### EventFiltering

#### `EventFiltering/PWGEM/EMPhotonFilterQC.cxx`

```text
EventFiltering/PWGEM/EMPhotonFilterQC.cxx:70:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `EventFiltering/PWGJE/fullJetFilter.cxx`

```text
EventFiltering/PWGJE/fullJetFilter.cxx:476:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
EventFiltering/PWGJE/fullJetFilter.cxx:627:  Add #include <map> for map<>  [build/include_what_you_use] [4]
EventFiltering/PWGJE/fullJetFilter.cxx:648:  Add #include <iostream> for cout  [build/include_what_you_use] [4]
```

#### `EventFiltering/PWGLF/filterf1proton.cxx`

```text
EventFiltering/PWGLF/filterf1proton.cxx:445:  Add #include <map> for map<>  [build/include_what_you_use] [4]
```

#### `EventFiltering/PWGLF/strangenessFilter.cxx`

```text
EventFiltering/PWGLF/strangenessFilter.cxx:166:  Add #include <string> for string  [build/include_what_you_use] [4]
EventFiltering/PWGLF/strangenessFilter.cxx:688:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
EventFiltering/PWGLF/strangenessFilter.cxx:1140:  Add #include <set> for set<>  [build/include_what_you_use] [4]
```

#### `EventFiltering/PWGMM/multFilter.cxx`

```text
EventFiltering/PWGMM/multFilter.cxx:33:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `EventFiltering/PWGUD/diffractionBCFilter.cxx`

```text
EventFiltering/PWGUD/diffractionBCFilter.cxx:95:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:99:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:111:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:178:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:183:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:195:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:331:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:148:  Add #include <map> for map<>  [build/include_what_you_use] [4]
EventFiltering/PWGUD/diffractionBCFilter.cxx:148:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `EventFiltering/PWGUD/diffractionFilter.cxx`

```text
EventFiltering/PWGUD/diffractionFilter.cxx:73:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
EventFiltering/PWGUD/diffractionFilter.cxx:209:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `EventFiltering/macros/cefpOutputChecker.C`

```text
EventFiltering/macros/cefpOutputChecker.C:16:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `EventFiltering/macros/checkBCRange.C`

```text
EventFiltering/macros/checkBCRange.C:182:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `EventFiltering/macros/checkBCrangesSkimming.C`

```text
EventFiltering/macros/checkBCrangesSkimming.C:393:  Add #include <string> for string  [build/include_what_you_use] [4]
EventFiltering/macros/checkBCrangesSkimming.C:400:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
EventFiltering/macros/checkBCrangesSkimming.C:475:  Add #include <algorithm> for max  [build/include_what_you_use] [4]
```

#### `EventFiltering/macros/checkSkimming.C`

```text
EventFiltering/macros/checkSkimming.C:132:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `EventFiltering/macros/getMenu.C`

```text
EventFiltering/macros/getMenu.C:98:  Add #include <map> for map<>  [build/include_what_you_use] [4]
```

#### `EventFiltering/macros/selectivityPlot.C`

```text
EventFiltering/macros/selectivityPlot.C:44:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `EventFiltering/macros/uploadOTSobjects.C`

```text
EventFiltering/macros/uploadOTSobjects.C:55:  Add #include <utility> for pair<>  [build/include_what_you_use] [4]
EventFiltering/macros/uploadOTSobjects.C:78:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
EventFiltering/macros/uploadOTSobjects.C:103:  Add #include <algorithm> for sort  [build/include_what_you_use] [4]
```

#### `EventFiltering/selectBCRange.cxx`

```text
EventFiltering/selectBCRange.cxx:114:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
EventFiltering/selectBCRange.cxx:117:  Add #include <algorithm> for max  [build/include_what_you_use] [4]
```

### PWGCF

#### `PWGCF/Core/CorrelationContainer.cxx`

```text
PWGCF/Core/CorrelationContainer.cxx:106:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGCF/Core/CorrelationContainer.cxx:416:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:721:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:829:  Using C-style cast.  Use reinterpret_cast<THnBase*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1003:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1013:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1163:  Using C-style cast.  Use reinterpret_cast<TH1D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1164:  Using C-style cast.  Use reinterpret_cast<TH3D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1169:  Using C-style cast.  Use reinterpret_cast<TH1D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1170:  Using C-style cast.  Use reinterpret_cast<TH3D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1423:  Using C-style cast.  Use reinterpret_cast<THnBase*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:114:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/Core/CorrelationContainer.h`

```text
PWGCF/Core/CorrelationContainer.h:12:  #ifndef header guard has wrong style, please use: PWGCF_CORE_CORRELATIONCONTAINER_H_  [build/header_guard] [5]
PWGCF/Core/CorrelationContainer.h:184:  #endif line should be "#endif  // PWGCF_CORE_CORRELATIONCONTAINER_H_"  [build/header_guard] [5]
PWGCF/Core/CorrelationContainer.h:40:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/Core/PairCuts.h`

```text
PWGCF/Core/PairCuts.h:12:  #ifndef header guard has wrong style, please use: PWGCF_CORE_PAIRCUTS_H_  [build/header_guard] [5]
PWGCF/Core/PairCuts.h:342:  #endif line should be "#endif  // PWGCF_CORE_PAIRCUTS_H_"  [build/header_guard] [5]
```

#### `PWGCF/EbyEFluctuations/Tasks/Diff_pT_fluct_PID.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/Diff_pT_fluct_PID.cxx:108:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:104:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:187:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGCF/Femto3D/Tools/checkPacking.cxx`

```text
PWGCF/Femto3D/Tools/checkPacking.cxx:51:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamHashTask.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamHashTask.cxx:32:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseCutCulator.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseCutCulator.cxx:17:  <filesystem> is an unapproved C++17 header.  [build/c++17] [5]
PWGCF/FemtoUniverse/Tasks/femtoUniverseCutCulator.cxx:68:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:40:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:91:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseHashTask.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseHashTask.cxx:32:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:49:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:55:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldEventHisto.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldEventHisto.h:17:  #ifndef header guard has wrong style, please use: PWGCF_FEMTOWORLD_CORE_FEMTOWORLDEVENTHISTO_H_  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldEventHisto.h:59:  #endif line should be "#endif  // PWGCF_FEMTOWORLD_CORE_FEMTOWORLDEVENTHISTO_H_"  [build/header_guard] [5]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:16:  #ifndef header guard has wrong style, please use: PWGCF_FEMTOWORLD_CORE_FEMTOWORLDOBJECTSELECTION_H_  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:192:  #endif line should be "#endif  // PWGCF_FEMTOWORLD_CORE_FEMTOWORLDOBJECTSELECTION_H_"  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:177:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:49:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:88:  Add #include <algorithm> for sort  [build/include_what_you_use] [4]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:186:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:16:  #ifndef header guard has wrong style, please use: PWGCF_FEMTOWORLD_CORE_FEMTOWORLDSELECTION_H_  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:118:  #endif line should be "#endif  // PWGCF_FEMTOWORLD_CORE_FEMTOWORLDSELECTION_H_"  [build/header_guard] [5]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:18:  #ifndef header guard has wrong style, please use: PWGCF_FEMTOWORLD_CORE_FEMTOWORLDTRACKSELECTION_H_  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:577:  #endif line should be "#endif  // PWGCF_FEMTOWORLD_CORE_FEMTOWORLDTRACKSELECTION_H_"  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:91:  You don't need a ; after a }  [readability/braces] [4]
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:288:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:470:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldUtils.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldUtils.h:18:  #ifndef header guard has wrong style, please use: PWGCF_FEMTOWORLD_CORE_FEMTOWORLDUTILS_H_  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldUtils.h:103:  #endif line should be "#endif  // PWGCF_FEMTOWORLD_CORE_FEMTOWORLDUTILS_H_"  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldUtils.h:48:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:19:  #ifndef header guard has wrong style, please use: PWGCF_FEMTOWORLD_CORE_FEMTOWORLDV0SELECTION_H_  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:547:  #endif line should be "#endif  // PWGCF_FEMTOWORLD_CORE_FEMTOWORLDV0SELECTION_H_"  [build/header_guard] [5]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:82:  You don't need a ; after a }  [readability/braces] [4]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:336:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:336:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:336:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:336:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:383:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:383:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:383:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:409:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:468:  An else should appear on the same line as the preceding }  [whitespace/newline] [4]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:271:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:480:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:132:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:94:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:2035:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:183:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:238:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldDebugTrack.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldDebugTrack.cxx:38:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/FemtoWorld/Tasks/femtoWorldDebugTrack.cxx:65:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldDebugV0.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldDebugV0.cxx:52:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldHashTask.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldHashTask.cxx:21:  "Framework/AnalysisTask.h" already included at ./PWGCF/FemtoWorld/Tasks/femtoWorldHashTask.cxx:20  [build/include] [4]
PWGCF/FemtoWorld/Tasks/femtoWorldHashTask.cxx:34:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:140:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskProtonAntiproton.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskProtonAntiproton.cxx:136:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx:46:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx:51:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx:43:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx:119:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:205:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:217:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:223:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:227:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:138:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackV0.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackV0.cxx:42:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackV0.cxx:86:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPionPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPionPairTaskTrackTrack.cxx:139:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/Flow/Tasks/flowAnalysisGF.cxx`

```text
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:334:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGCF/GenericFramework/Core/BootstrapProfile.cxx`

```text
PWGCF/GenericFramework/Core/BootstrapProfile.cxx:212:  Add #include <cstdio> for printf  [build/include_what_you_use] [4]
```

#### `PWGCF/GenericFramework/Core/GFWPowerArray.cxx`

```text
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:14:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:98:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGCF/GenericFramework/Core/GFWPowerArray.cxx:106:  Add #include <cstdio> for printf  [build/include_what_you_use] [4]
```

#### `PWGCF/GenericFramework/Core/GFWWeightsList.cxx`

```text
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:128:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/GenericFramework/Core/GFWWeightsList.cxx:142:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/GenericFramework/Core/ProfileSubset.cxx`

```text
PWGCF/GenericFramework/Core/ProfileSubset.cxx:103:  Add #include <cstdio> for printf  [build/include_what_you_use] [4]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:72:  For a static/global string constant, use a C style string instead: "const char CorEventDepNames[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:87:  For a static/global string constant, use a C style string instead: "const char CorTrackDepNames[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:187:  For a static/global string constant, use a C style string instead: "const char BinningSuffix[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:188:  For a static/global string constant, use a C style string instead: "const char CutSuffix[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:189:  For a static/global string constant, use a C style string instead: "const char CorrelatorHistPrefix[]".  [runtime/string] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:1290:  Using deprecated casting style.  Use static_cast<double>(...) instead  [readability/casting] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:440:  Add #include <utility> for move  [build/include_what_you_use] [4]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:476:  Add #include <map> for map<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TableProducer/dptDptFilter.cxx`

```text
PWGCF/TableProducer/dptDptFilter.cxx:131:  For a static/global string constant, use a C style string instead: "static const char multiplicityCentralityCorrelationsFormulaBase[]".  [runtime/string] [4]
PWGCF/TableProducer/dptDptFilter.cxx:145:  For a static/global string constant, use a C style string instead: "static const char periodsOnSystemType[]".  [runtime/string] [4]
```

#### `PWGCF/Tutorial/CFTutorialTask0.cxx`

```text
PWGCF/Tutorial/CFTutorialTask0.cxx:36:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/Tutorial/CFTutorialTask1.cxx`

```text
PWGCF/Tutorial/CFTutorialTask1.cxx:51:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/Tutorial/CFTutorialTask2.cxx`

```text
PWGCF/Tutorial/CFTutorialTask2.cxx:68:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/Tutorial/CFTutorialTask3.cxx`

```text
PWGCF/Tutorial/CFTutorialTask3.cxx:72:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/Tutorial/CFTutorialTask4.cxx`

```text
PWGCF/Tutorial/CFTutorialTask4.cxx:113:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/Tutorial/CFTutorialTask4.cxx:75:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/Tutorial/CFTutorialTask5.cxx`

```text
PWGCF/Tutorial/CFTutorialTask5.cxx:121:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/Tutorial/CFTutorialTask5.cxx:144:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/Tutorial/CFTutorialTask5.cxx:172:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/Tutorial/CFTutorialTask5.cxx:82:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:50:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:68:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:296:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:296:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:296:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:296:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:319:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:319:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:319:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:319:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:458:  If statement had no body and no else clause  [whitespace/empty_if_body] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:340:  Add #include <set> for set<>  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:340:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:433:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:11:  #ifndef header guard has wrong style, please use: PWGCF_TWOPARTICLECORRELATIONS_CORE_EVENTSELECTIONFILTERANDANALYSIS_H_  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:268:  #endif line should be "#endif  // PWGCF_TWOPARTICLECORRELATIONS_CORE_EVENTSELECTIONFILTERANDANALYSIS_H_"  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:107:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:137:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:137:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:227:  If statement had no body and no else clause  [whitespace/empty_if_body] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:58:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:247:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:70:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:229:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:229:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:229:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:229:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:251:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:251:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:251:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:251:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:275:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:275:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:275:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:275:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:256:  Add #include <set> for set<>  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:273:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:326:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:11:  #ifndef header guard has wrong style, please use: PWGCF_TWOPARTICLECORRELATIONS_CORE_PIDSELECTIONFILTERANDANALYSIS_H_  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:192:  #endif line should be "#endif  // PWGCF_TWOPARTICLECORRELATIONS_CORE_PIDSELECTIONFILTERANDANALYSIS_H_"  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:97:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:132:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:133:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:128:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.h:157:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.cxx:59:  Use operator ! instead of not  [readability/alt_tokens] [2]
```

#### `PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.h:11:  #ifndef header guard has wrong style, please use: PWGCF_TWOPARTICLECORRELATIONS_CORE_SELECTIONFILTERANDANALYSIS_H_  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.h:79:  #endif line should be "#endif  // PWGCF_TWOPARTICLECORRELATIONS_CORE_SELECTIONFILTERANDANALYSIS_H_"  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.h:68:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:41:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:107:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:138:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:138:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:211:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:211:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:217:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:241:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:272:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:272:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:345:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:345:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:351:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:377:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:410:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:410:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:488:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:488:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:495:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:495:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:521:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:554:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:554:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:631:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:631:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:638:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:638:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:669:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:671:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:706:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:706:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:706:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:706:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:748:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:748:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:830:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:830:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:830:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:830:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:848:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:848:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:848:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:957:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:957:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:957:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1016:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1016:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1028:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1029:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1178:  For a static/global string constant, use a C style string instead: "const char TrackSelectionBrick::mCutNames[]".  [runtime/string] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:845:  Add #include <set> for set<>  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1178:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:1196:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:11:  #ifndef header guard has wrong style, please use: PWGCF_TWOPARTICLECORRELATIONS_CORE_SKIMMINGCONFIGURABLECUTS_H_  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:632:  #endif line should be "#endif  // PWGCF_TWOPARTICLECORRELATIONS_CORE_SKIMMINGCONFIGURABLECUTS_H_"  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:45:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:75:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:109:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:110:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:114:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:115:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:116:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:153:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:154:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:159:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:180:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:181:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:185:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:186:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:187:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:224:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:225:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:230:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:251:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:252:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:256:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:257:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:258:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:277:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:277:  Use operator && instead of and  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:296:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:297:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:302:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:325:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:326:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:330:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:331:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:332:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:351:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:351:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:370:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:371:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:376:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:401:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:402:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:406:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:407:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:411:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:431:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:432:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:440:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:441:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:442:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:443:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:466:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:509:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:510:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:531:  "virtual" is redundant since function is already declared as "override"  [readability/inheritance] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:536:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:536:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:536:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:537:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:537:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:537:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:538:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:538:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:538:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:539:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:539:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:539:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:540:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:540:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:540:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:541:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:541:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:541:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:576:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:577:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:578:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:579:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:580:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:581:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:582:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:583:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:529:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:573:  Add #include <utility> for make_pair  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:63:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:81:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:165:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:166:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:167:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:168:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:169:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:170:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:171:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:172:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:173:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:219:  Using C-style cast.  Use reinterpret_cast<SpecialCutBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:281:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:281:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:281:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:281:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:326:  Extra space before ( in function call  [whitespace/parens] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:326:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:326:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:326:  Use operator || instead of or  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:345:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:350:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:355:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:360:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:365:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:370:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:375:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:380:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:429:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:314:  Add #include <set> for set<>  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:322:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:408:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:11:  #ifndef header guard has wrong style, please use: PWGCF_TWOPARTICLECORRELATIONS_CORE_TRACKSELECTIONFILTERANDANALYSIS_H_  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:208:  #endif line should be "#endif  // PWGCF_TWOPARTICLECORRELATIONS_CORE_TRACKSELECTIONFILTERANDANALYSIS_H_"  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:165:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:192:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:197:  Use operator ! instead of not  [readability/alt_tokens] [2]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:86:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:152:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsFiltered.h`

```text
PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsFiltered.h:11:  #ifndef header guard has wrong style, please use: PWGCF_TWOPARTICLECORRELATIONS_DATAMODEL_TWOPARTICLECORRELATIONSFILTERED_H_  [build/header_guard] [5]
PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsFiltered.h:49:  #endif line should be "#endif  // PWGCF_TWOPARTICLECORRELATIONS_DATAMODEL_TWOPARTICLECORRELATIONSFILTERED_H_"  [build/header_guard] [5]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx:105:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx:48:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx:113:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx:110:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:757:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:687:  Add #include <cstdio> for sscanf  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:698:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:698:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

### PWGDQ

#### `PWGDQ/Core/AnalysisCompositeCut.h`

```text
PWGDQ/Core/AnalysisCompositeCut.h:17:  #ifndef header guard has wrong style, please use: PWGDQ_CORE_ANALYSISCOMPOSITECUT_H_  [build/header_guard] [5]
PWGDQ/Core/AnalysisCompositeCut.h:55:  #endif line should be "#endif  // PWGDQ_CORE_ANALYSISCOMPOSITECUT_H_"  [build/header_guard] [5]
PWGDQ/Core/AnalysisCompositeCut.h:27:  Constructors callable with one argument should be marked explicit.  [runtime/explicit] [4]
PWGDQ/Core/AnalysisCompositeCut.h:36:  Using C-style cast.  Use reinterpret_cast<AnalysisCompositeCut*>(...) instead  [readability/casting] [4]
```

#### `PWGDQ/Core/AnalysisCut.cxx`

```text
PWGDQ/Core/AnalysisCut.cxx:20:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Core/AnalysisCut.h`

```text
PWGDQ/Core/AnalysisCut.h:17:  #ifndef header guard has wrong style, please use: PWGDQ_CORE_ANALYSISCUT_H_  [build/header_guard] [5]
PWGDQ/Core/AnalysisCut.h:179:  #endif line should be "#endif  // PWGDQ_CORE_ANALYSISCUT_H_"  [build/header_guard] [5]
PWGDQ/Core/AnalysisCut.h:48:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
PWGDQ/Core/AnalysisCut.h:53:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
PWGDQ/Core/AnalysisCut.h:58:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
```

#### `PWGDQ/Core/MCSignal.h`

```text
PWGDQ/Core/MCSignal.h:333:  Complex multi-line /*...*/-style comment found. Lint may give bogus warnings.  Consider replacing these with //-style comments, with #if 0...#endif, or with more clearly structured multi-line comments.  [readability/multiline_comment] [5]
```

#### `PWGDQ/Core/MCSignalLibrary.h`

```text
PWGDQ/Core/MCSignalLibrary.h:39:  Namespace should be terminated with "// namespace dqmcsignals"  [readability/namespace] [5]
PWGDQ/Core/MCSignalLibrary.h:29:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Core/MixingHandler.cxx`

```text
PWGDQ/Core/MixingHandler.cxx:135:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Core/MixingHandler.h`

```text
PWGDQ/Core/MixingHandler.h:17:  #ifndef header guard has wrong style, please use: PWGDQ_CORE_MIXINGHANDLER_H_  [build/header_guard] [5]
PWGDQ/Core/MixingHandler.h:64:  #endif line should be "#endif  // PWGDQ_CORE_MIXINGHANDLER_H_"  [build/header_guard] [5]
PWGDQ/Core/MixingHandler.h:59:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Core/MixingLibrary.cxx`

```text
PWGDQ/Core/MixingLibrary.cxx:18:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGDQ/Core/MixingLibrary.cxx:196:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Core/MixingLibrary.h`

```text
PWGDQ/Core/MixingLibrary.h:0:  No #ifndef header guard found, suggested CPP variable is: PWGDQ_CORE_MIXINGLIBRARY_H_  [build/header_guard] [5]
```

#### `PWGDQ/Core/PWGDQCoreLinkDef.h`

```text
PWGDQ/Core/PWGDQCoreLinkDef.h:0:  No #ifndef header guard found, suggested CPP variable is: PWGDQ_CORE_PWGDQCORELINKDEF_H_  [build/header_guard] [5]
```

#### `PWGDQ/Macros/fit_library/CB2Pdf.cxx`

```text
PWGDQ/Macros/fit_library/CB2Pdf.cxx:63:  Use operator && instead of and  [readability/alt_tokens] [2]
```

#### `PWGDQ/Macros/fit_library/CB2Pdf.h`

```text
PWGDQ/Macros/fit_library/CB2Pdf.h:14:  #ifndef header guard has wrong style, please use: PWGDQ_MACROS_FIT_LIBRARY_CB2PDF_H_  [build/header_guard] [5]
PWGDQ/Macros/fit_library/CB2Pdf.h:54:  #endif line should be "#endif  // PWGDQ_MACROS_FIT_LIBRARY_CB2PDF_H_"  [build/header_guard] [5]
PWGDQ/Macros/fit_library/CB2Pdf.h:26:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGDQ/Macros/fit_library/ExpPdf.h`

```text
PWGDQ/Macros/fit_library/ExpPdf.h:14:  #ifndef header guard has wrong style, please use: PWGDQ_MACROS_FIT_LIBRARY_EXPPDF_H_  [build/header_guard] [5]
PWGDQ/Macros/fit_library/ExpPdf.h:46:  #endif line should be "#endif  // PWGDQ_MACROS_FIT_LIBRARY_EXPPDF_H_"  [build/header_guard] [5]
PWGDQ/Macros/fit_library/ExpPdf.h:26:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGDQ/Macros/fit_library/GausPdf.h`

```text
PWGDQ/Macros/fit_library/GausPdf.h:14:  #ifndef header guard has wrong style, please use: PWGDQ_MACROS_FIT_LIBRARY_GAUSPDF_H_  [build/header_guard] [5]
PWGDQ/Macros/fit_library/GausPdf.h:46:  #endif line should be "#endif  // PWGDQ_MACROS_FIT_LIBRARY_GAUSPDF_H_"  [build/header_guard] [5]
PWGDQ/Macros/fit_library/GausPdf.h:26:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGDQ/Macros/fit_library/Pol4ExpPdf.h`

```text
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:14:  #ifndef header guard has wrong style, please use: PWGDQ_MACROS_FIT_LIBRARY_POL4EXPPDF_H_  [build/header_guard] [5]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:56:  #endif line should be "#endif  // PWGDQ_MACROS_FIT_LIBRARY_POL4EXPPDF_H_"  [build/header_guard] [5]
PWGDQ/Macros/fit_library/Pol4ExpPdf.h:28:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGDQ/Macros/fit_library/VWGPdf.h`

```text
PWGDQ/Macros/fit_library/VWGPdf.h:14:  #ifndef header guard has wrong style, please use: PWGDQ_MACROS_FIT_LIBRARY_VWGPDF_H_  [build/header_guard] [5]
PWGDQ/Macros/fit_library/VWGPdf.h:48:  #endif line should be "#endif  // PWGDQ_MACROS_FIT_LIBRARY_VWGPDF_H_"  [build/header_guard] [5]
PWGDQ/Macros/fit_library/VWGPdf.h:26:  You don't need a ; after a }  [readability/braces] [4]
```

#### `PWGDQ/TableProducer/generatedQuarkoniaMC.cxx`

```text
PWGDQ/TableProducer/generatedQuarkoniaMC.cxx:241:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGDQ/TableProducer/generatedQuarkoniaMC.cxx:241:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/TableProducer/tableMakerJpsiHf.cxx`

```text
PWGDQ/TableProducer/tableMakerJpsiHf.cxx:171:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
PWGDQ/TableProducer/tableMakerJpsiHf.cxx:298:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Tasks/DalitzSelection.cxx`

```text
PWGDQ/Tasks/DalitzSelection.cxx:79:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGDQ/Tasks/DalitzSelection.cxx:91:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGDQ/Tasks/DalitzSelection.cxx:95:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGDQ/Tasks/DalitzSelection.cxx:156:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Tasks/dqCorrelation.cxx`

```text
PWGDQ/Tasks/dqCorrelation.cxx:146:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGDQ/Tasks/dqCorrelation.cxx:217:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Tasks/muonDCA.cxx`

```text
PWGDQ/Tasks/muonDCA.cxx:48:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGDQ/Tasks/taskFwdTrackPid.cxx`

```text
PWGDQ/Tasks/taskFwdTrackPid.cxx:153:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
PWGDQ/Tasks/taskFwdTrackPid.cxx:78:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGDQ/Tasks/taskFwdTrackPid.cxx:256:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Tasks/taskJpsiHf.cxx`

```text
PWGDQ/Tasks/taskJpsiHf.cxx:64:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGDQ/Tasks/taskJpsiHf.cxx:76:  Add #include <memory> for shared_ptr<>  [build/include_what_you_use] [4]
```

#### `PWGDQ/Tasks/taskMuonMchTrkEfficiency.cxx`

```text
PWGDQ/Tasks/taskMuonMchTrkEfficiency.cxx:46:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGDQ/Tasks/taskMuonMchTrkEfficiency.cxx:83:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

### PWGEM

#### `PWGEM/Dilepton/DataModel/dileptonTables.h`

```text
PWGEM/Dilepton/DataModel/dileptonTables.h:916:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
```

#### `PWGEM/Dilepton/DataModel/lmeeMLTables.h`

```text
PWGEM/Dilepton/DataModel/lmeeMLTables.h:56:  Use int16_t/int64_t/etc, rather than the C type short  [runtime/int] [4]
```

#### `PWGEM/Dilepton/Tasks/MCtemplates.cxx`

```text
PWGEM/Dilepton/Tasks/MCtemplates.cxx:294:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:316:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:321:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:328:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:524:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:537:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:542:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:556:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:564:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:571:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:236:  Add #include <cstdio> for printf  [build/include_what_you_use] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:691:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGEM/Dilepton/Tasks/MCtemplates.cxx:698:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
```

#### `PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx`

```text
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:268:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:381:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:714:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:922:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:941:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:948:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:956:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1051:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1145:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1156:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1165:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1205:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1739:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1794:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1807:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1815:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1096:  Add #include <cstdio> for printf  [build/include_what_you_use] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1556:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:2011:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:2018:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
```

#### `PWGEM/PhotonMeson/TableProducer/createPCM.cxx`

```text
PWGEM/PhotonMeson/TableProducer/createPCM.cxx:405:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
PWGEM/PhotonMeson/TableProducer/createPCM.cxx:406:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
PWGEM/PhotonMeson/TableProducer/createPCM.cxx:70:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/TableProducer/createPCM.cxx:328:  Add #include <set> for set<>  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/TableProducer/createPCM.cxx:451:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/TableProducer/createPCM.cxx:505:  Add #include <utility> for make_pair  [build/include_what_you_use] [4]
```

#### `PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx`

```text
PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx:64:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx:160:  Add #include <utility> for pair<>  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx:160:  Add #include <set> for set<>  [build/include_what_you_use] [4]
```

#### `PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx`

```text
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:149:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:385:  Using C-style cast.  Use static_cast<uint16_t>(...) instead  [readability/casting] [4]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:89:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:127:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/Tasks/MaterialBudgetMC.cxx:213:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
```

#### `PWGEM/PhotonMeson/Tasks/gammaConversions.h`

```text
PWGEM/PhotonMeson/Tasks/gammaConversions.h:0:  No #ifndef header guard found, suggested CPP variable is: PWGEM_PHOTONMESON_TASKS_GAMMACONVERSIONS_H_  [build/header_guard] [5]
PWGEM/PhotonMeson/Tasks/gammaConversions.h:85:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGEM/PhotonMeson/Tasks/gammaConversions.h:131:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGEM/PhotonMeson/Tasks/gammaConversions.h:137:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGEM/PhotonMeson/Tasks/gammaConversions.h:144:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGEM/PhotonMeson/Tasks/gammaConversions.h:159:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGEM/PhotonMeson/Tasks/gammaConversions.h:19:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/Tasks/gammaConversions.h:102:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/Tasks/gammaConversions.h:161:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/Tasks/gammaConversions.h:165:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `PWGEM/PhotonMeson/Tasks/gammaConversionsTruthOnlyMc.cxx`

```text
PWGEM/PhotonMeson/Tasks/gammaConversionsTruthOnlyMc.cxx:37:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGEM/PhotonMeson/Tasks/gammaConversionsTruthOnlyMc.cxx:166:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `PWGEM/PhotonMeson/Tasks/phosQC.cxx`

```text
PWGEM/PhotonMeson/Tasks/phosQC.cxx:53:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:54:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGEM/PhotonMeson/Tasks/phosQC.cxx:91:  Add #include <memory> for unique_ptr<>  [build/include_what_you_use] [4]
```

#### `PWGEM/Tasks/phosAlign.cxx`

```text
PWGEM/Tasks/phosAlign.cxx:349:  Add #include <algorithm> for max  [build/include_what_you_use] [4]
```

#### `PWGEM/Tasks/phosCalibration.cxx`

```text
PWGEM/Tasks/phosCalibration.cxx:99:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGEM/Tasks/phosNbar.cxx`

```text
PWGEM/Tasks/phosNbar.cxx:133:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGEM/Tasks/phosNbar.cxx:518:  Add #include <algorithm> for min  [build/include_what_you_use] [4]
PWGEM/Tasks/phosNbar.cxx:737:  Add #include <utility> for pair<>  [build/include_what_you_use] [4]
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
PWGJE/DataModel/JetReducedData.h:359:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedData.h:361:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedData.h:363:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
```

#### `PWGJE/DataModel/JetReducedDataDQ.h`

```text
PWGJE/DataModel/JetReducedDataDQ.h:97:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedDataDQ.h:99:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedDataDQ.h:101:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
```

#### `PWGJE/DataModel/JetReducedDataV0.h`

```text
PWGJE/DataModel/JetReducedDataV0.h:89:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedDataV0.h:91:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGJE/DataModel/JetReducedDataV0.h:93:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
```

#### `PWGJE/JetFinders/Duplicates/jetFinderDataCharged1.cxx`

```text
PWGJE/JetFinders/Duplicates/jetFinderDataCharged1.cxx:16:  Do not include .cxx files from other packages  [build/include] [4]
```

#### `PWGJE/JetFinders/Duplicates/jetFinderMCDCharged1.cxx`

```text
PWGJE/JetFinders/Duplicates/jetFinderMCDCharged1.cxx:16:  Do not include .cxx files from other packages  [build/include] [4]
```

#### `PWGJE/JetFinders/Duplicates/jetFinderMCPCharged1.cxx`

```text
PWGJE/JetFinders/Duplicates/jetFinderMCPCharged1.cxx:16:  Do not include .cxx files from other packages  [build/include] [4]
```

#### `PWGJE/Tasks/jetFormationTimeReclustering.cxx`

```text
PWGJE/Tasks/jetFormationTimeReclustering.cxx:195:  "Framework/ASoA.h" already included at ./PWGJE/Tasks/jetFormationTimeReclustering.cxx:32  [build/include] [4]
PWGJE/Tasks/jetFormationTimeReclustering.cxx:211:  "cmath" already included at ./PWGJE/Tasks/jetFormationTimeReclustering.cxx:34  [build/include] [4]
PWGJE/Tasks/jetFormationTimeReclustering.cxx:212:  "cstdint" already included at ./PWGJE/Tasks/jetFormationTimeReclustering.cxx:35  [build/include] [4]
```

#### `PWGJE/Tasks/jetOutlierQA.cxx`

```text
PWGJE/Tasks/jetOutlierQA.cxx:358:  Using deprecated casting style.  Use static_cast<double>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:361:  Using deprecated casting style.  Use static_cast<double>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:607:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:608:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:658:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:659:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:660:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:661:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:662:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:665:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:671:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:683:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:690:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:700:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:701:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGJE/Tasks/jetOutlierQA.cxx:437:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGJE/Tasks/jetOutlierQA.cxx:516:  Add #include <set> for set<>  [build/include_what_you_use] [4]
```

#### `PWGJE/Tasks/jetSubstructure.cxx`

```text
PWGJE/Tasks/jetSubstructure.cxx:132:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGJE/Tasks/jetSubstructureHF.cxx`

```text
PWGJE/Tasks/jetSubstructureHF.cxx:138:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGJE/Tasks/triggerCorrelations.cxx`

```text
PWGJE/Tasks/triggerCorrelations.cxx:41:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGJE/Tasks/triggerCorrelations.cxx:42:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGJE/Tasks/triggerCorrelations.cxx:43:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

### PWGLF

#### `PWGLF/DataModel/LFHyperhelium4Tables.h`

```text
PWGLF/DataModel/LFHyperhelium4Tables.h:11:  #ifndef header guard has wrong style, please use: PWGLF_DATAMODEL_LFHYPERHELIUM4TABLES_H_  [build/header_guard] [5]
PWGLF/DataModel/LFHyperhelium4Tables.h:131:  #endif line should be "#endif  // PWGLF_DATAMODEL_LFHYPERHELIUM4TABLES_H_"  [build/header_guard] [5]
```

#### `PWGLF/DataModel/LFLambda1405Table.h`

```text
PWGLF/DataModel/LFLambda1405Table.h:23:  #ifndef header guard has wrong style, please use: PWGLF_DATAMODEL_LFLAMBDA1405TABLE_H_  [build/header_guard] [5]
PWGLF/DataModel/LFLambda1405Table.h:88:  #endif line should be "#endif  // PWGLF_DATAMODEL_LFLAMBDA1405TABLE_H_"  [build/header_guard] [5]
```

#### `PWGLF/DataModel/LFSlimHeLambda.h`

```text
PWGLF/DataModel/LFSlimHeLambda.h:17:  #ifndef header guard has wrong style, please use: PWGLF_DATAMODEL_LFSLIMHELAMBDA_H_  [build/header_guard] [5]
PWGLF/DataModel/LFSlimHeLambda.h:88:  #endif line should be "#endif  // PWGLF_DATAMODEL_LFSLIMHELAMBDA_H_"  [build/header_guard] [5]
```

#### `PWGLF/TableProducer/Common/lfTPCPID.cxx`

```text
PWGLF/TableProducer/Common/lfTPCPID.cxx:68:  For a static/global string constant, use a C style string instead: "const char defaultOptions[]".  [runtime/string] [4]
PWGLF/TableProducer/Common/lfTPCPID.cxx:81:  Single-parameter constructors should be marked explicit.  [runtime/explicit] [4]
PWGLF/TableProducer/Common/lfTPCPID.cxx:286:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/Common/lfTPCPID.cxx:475:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Nuspex/hyhe4builder.cxx`

```text
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:91:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx`

```text
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:90:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:91:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:121:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/QC/flowQC.cxx`

```text
PWGLF/TableProducer/QC/flowQC.cxx:78:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/QC/flowQC.cxx:88:  Add #include <memory> for shared_ptr<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/QC/flowQC.cxx:172:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx`

```text
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:406:  Add #include <map> for map<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Resonances/filterf1proton.cxx`

```text
PWGLF/TableProducer/Resonances/filterf1proton.cxx:376:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:545:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautracksconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautracksconverter.cxx:27:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter.cxx:40:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter.cxx:27:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter.cxx:65:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter2.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter2.cxx:37:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx:55:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx:62:  Add #include <map> for map<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:64:  Add #include <iostream> for cout  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascadebuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadebuilder.cxx:47:  "string" already included at ./PWGLF/TableProducer/Strangeness/cascadebuilder.cxx:39  [build/include] [4]
PWGLF/TableProducer/Strangeness/cascadebuilder.cxx:48:  "vector" already included at ./PWGLF/TableProducer/Strangeness/cascadebuilder.cxx:40  [build/include] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascadefinder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:226:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:316:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascadeflow.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1171:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1485:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1880:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:1896:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2073:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:2223:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:133:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascademcfinder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:136:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascademlselection.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:63:  Add #include <iostream> for cout  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:81:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:120:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:235:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:89:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:65:  Add #include <iostream> for cout  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:161:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:156:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:63:  Add #include <iostream> for cout  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:78:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:114:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:220:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/sigma0builder.cxx`

```text
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:106:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:1004:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/sigmaminustask.cxx`

```text
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:162:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:162:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:513:  Add #include <utility> for pair<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:559:  Add #include <unordered_map> for unordered_map<>  [build/include_what_you_use] [4]
```

#### `PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:661:  Do not use variable-length arrays.  Use an appropriately named ('k' followed by CamelCase) compile-time constant for the size.  [runtime/arrays] [1]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:304:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:824:  Add #include <algorithm> for sort  [build/include_what_you_use] [4]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:835:  Add #include <utility> for make_pair  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx`

```text
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:91:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Nuspex/he3LambdaDerivedAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/he3LambdaDerivedAnalysis.cxx:71:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGLF/Tasks/Nuspex/he3LambdaDerivedAnalysis.cxx:95:  Add #include <iostream> for cout  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Nuspex/hyhe4analysis.cxx`

```text
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:75:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:76:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:78:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:79:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:80:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:81:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:198:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:199:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:125:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Nuspex/identifiedraa.cxx`

```text
PWGLF/Tasks/Nuspex/identifiedraa.cxx:45:  Add #include <utility> for swap  [build/include_what_you_use] [4]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:83:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx`

```text
PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx:28:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx:32:  Add #include <utility> for swap  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Nuspex/spectraTPC.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPC.cxx:39:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:41:  Add #include <utility> for swap  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/efficiencyQA.cxx`

```text
PWGLF/Tasks/QC/efficiencyQA.cxx:494:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/efficiencyQA.cxx:516:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/efficiencyQA.cxx:694:  Using deprecated casting style.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/efficiencyQA.cxx:249:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGLF/Tasks/QC/efficiencyQA.cxx:334:  Add #include <memory> for shared_ptr<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/findableStudy.cxx`

```text
PWGLF/Tasks/QC/findableStudy.cxx:375:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:391:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:392:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:393:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:394:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:395:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/findableStudy.cxx:396:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/QC/kfStrangenessStudy.cxx`

```text
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:71:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx`

```text
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:47:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/mcParticlePrediction.cxx`

```text
PWGLF/Tasks/QC/mcParticlePrediction.cxx:91:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:276:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/straRecoStudy.cxx`

```text
PWGLF/Tasks/QC/straRecoStudy.cxx:107:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:108:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:109:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:110:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:111:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:112:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:113:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:114:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:115:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:116:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:118:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:119:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:120:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:337:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:361:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:365:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:366:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:385:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:386:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:574:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:575:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:725:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:726:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:727:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:202:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/strangenessQCPP.cxx`

```text
PWGLF/Tasks/QC/strangenessQCPP.cxx:83:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/QC/strangenessTrackingQC.cxx`

```text
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:71:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/strangepidqa.cxx`

```text
PWGLF/Tasks/QC/strangepidqa.cxx:49:  Add #include <iostream> for cout  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/trackchecks.cxx`

```text
PWGLF/Tasks/QC/trackchecks.cxx:35:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/v0assoqa.cxx`

```text
PWGLF/Tasks/QC/v0assoqa.cxx:110:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGLF/Tasks/QC/v0assoqa.cxx:325:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/QC/v0cascadesqa.cxx`

```text
PWGLF/Tasks/QC/v0cascadesqa.cxx:267:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Resonances/doublephimeson.cxx`

```text
PWGLF/Tasks/Resonances/doublephimeson.cxx:815:  Add #include <algorithm> for min  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Resonances/highmasslambdasvx.cxx`

```text
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:94:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:443:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:1032:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Resonances/lambdav2.cxx`

```text
PWGLF/Tasks/Resonances/lambdav2.cxx:237:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGLF/Tasks/Resonances/lambdav2.cxx:246:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
```

#### `PWGLF/Tasks/Resonances/phianalysisrun3.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:372:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Resonances/rsnanalysis.cxx`

```text
PWGLF/Tasks/Resonances/rsnanalysis.cxx:565:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Resonances/sigma.cxx`

```text
PWGLF/Tasks/Resonances/sigma.cxx:278:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx`

```text
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:72:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:1049:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx`

```text
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:480:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:468:  An else should appear on the same line as the preceding }  [whitespace/newline] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:468:  If an else has a brace on one side, it should have it on both  [readability/braces] [5]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:982:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1061:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Tasks/Strangeness/nonPromptCascade.cxx`

```text
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:369:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:223:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:227:  Add #include <unordered_map> for unordered_map<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Tasks/Strangeness/sigmaanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:1158:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:1166:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:1514:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Utils/strangenessBuilderHelper.h`

```text
PWGLF/Utils/strangenessBuilderHelper.h:107:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGLF/Utils/v0SelectionGroup.cxx`

```text
PWGLF/Utils/v0SelectionGroup.cxx:29:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:30:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:31:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:32:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:37:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:39:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:42:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:43:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:44:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:48:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:50:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:52:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:55:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:57:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:60:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:61:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:62:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:66:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:68:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:70:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:74:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:75:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Utils/v0SelectionGroup.cxx:76:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
```

### PWGMM

#### `PWGMM/Lumi/Tasks/fitLumi.cxx`

```text
PWGMM/Lumi/Tasks/fitLumi.cxx:122:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGMM/Lumi/Tasks/fitLumi.cxx:147:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGMM/Lumi/Tasks/lumiStability.cxx`

```text
PWGMM/Lumi/Tasks/lumiStability.cxx:90:  Using deprecated casting style.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGMM/Lumi/macros/non_fac.C`

```text
PWGMM/Lumi/macros/non_fac.C:196:  Add #include <iostream> for cout  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/DataModel/Index.h`

```text
PWGMM/Mult/DataModel/Index.h:12:  #ifndef header guard has wrong style, please use: PWGMM_MULT_DATAMODEL_INDEX_H_  [build/header_guard] [5]
PWGMM/Mult/DataModel/Index.h:26:  #endif line should be "#endif  // PWGMM_MULT_DATAMODEL_INDEX_H_"  [build/header_guard] [5]
```

#### `PWGMM/Mult/TableProducer/particles2tracks.cxx`

```text
PWGMM/Mult/TableProducer/particles2tracks.cxx:54:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/TableProducer/percentiles.cxx`

```text
PWGMM/Mult/TableProducer/percentiles.cxx:51:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/TableProducer/reducer.cxx`

```text
PWGMM/Mult/TableProducer/reducer.cxx:82:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:83:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:85:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:86:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:88:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:104:  Using deprecated casting style.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:104:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:105:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:130:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:134:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/TableProducer/reducer.cxx:198:  Controlled statements inside brackets of if clause should be on a separate line  [whitespace/newline] [5]
PWGMM/Mult/TableProducer/reducer.cxx:73:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/TableProducer/reducerPostprocess.cxx`

```text
PWGMM/Mult/TableProducer/reducerPostprocess.cxx:24:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/Tasks/dndeta-hi.cxx`

```text
PWGMM/Mult/Tasks/dndeta-hi.cxx:610:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/Tasks/dndeta-mft.cxx`

```text
PWGMM/Mult/Tasks/dndeta-mft.cxx:315:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/Tasks/dndeta.cxx`

```text
PWGMM/Mult/Tasks/dndeta.cxx:462:  Using C-style cast.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGMM/Mult/Tasks/dndeta.cxx:282:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGMM/Mult/Tasks/dndeta.cxx:1467:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/Tasks/effpt-mft.cxx`

```text
PWGMM/Mult/Tasks/effpt-mft.cxx:114:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGMM/Mult/Tasks/puremc-dndeta.cxx`

```text
PWGMM/Mult/Tasks/puremc-dndeta.cxx:52:  Add #include <memory> for shared_ptr<>  [build/include_what_you_use] [4]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:66:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGMM/Mult/Tasks/puremc-dndeta.cxx:68:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGMM/Mult/Tasks/run2dndeta.cxx`

```text
PWGMM/Mult/Tasks/run2dndeta.cxx:198:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGMM/Mult/Tasks/run2dndeta.cxx:233:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGMM/Mult/Tasks/vertexing-fwd.cxx`

```text
PWGMM/Mult/Tasks/vertexing-fwd.cxx:243:  Add #include <cstdio> for printf  [build/include_what_you_use] [4]
PWGMM/Mult/Tasks/vertexing-fwd.cxx:279:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

### PWGUD

#### `PWGUD/AQC/udQCmidRap.cxx`

```text
PWGUD/AQC/udQCmidRap.cxx:333:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Core/DGCutparHolder.cxx`

```text
PWGUD/Core/DGCutparHolder.cxx:137:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Core/DGPIDSelectorLinkDef.h`

```text
PWGUD/Core/DGPIDSelectorLinkDef.h:0:  No #ifndef header guard found, suggested CPP variable is: PWGUD_CORE_DGPIDSELECTORLINKDEF_H_  [build/header_guard] [5]
```

#### `PWGUD/Core/SGCutParHolder.cxx`

```text
PWGUD/Core/SGCutParHolder.cxx:90:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Core/UDFSParser.cxx`

```text
PWGUD/Core/UDFSParser.cxx:156:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGUD/Core/UDFSParser.cxx:162:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Core/UDGoodRunSelector.cxx`

```text
PWGUD/Core/UDGoodRunSelector.cxx:72:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGUD/Core/UDGoodRunSelector.cxx:120:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGUD/Core/UDGoodRunSelector.cxx:178:  Add #include <cstdio> for fclose  [build/include_what_you_use] [4]
```

#### `PWGUD/Core/UDGoodRunSelectorLinkDef.h`

```text
PWGUD/Core/UDGoodRunSelectorLinkDef.h:0:  No #ifndef header guard found, suggested CPP variable is: PWGUD_CORE_UDGOODRUNSELECTORLINKDEF_H_  [build/header_guard] [5]
```

#### `PWGUD/Core/UPCCutparHolderLinkDef.h`

```text
PWGUD/Core/UPCCutparHolderLinkDef.h:0:  No #ifndef header guard found, suggested CPP variable is: PWGUD_CORE_UPCCUTPARHOLDERLINKDEF_H_  [build/header_guard] [5]
```

#### `PWGUD/DataModel/McPIDTable.h`

```text
PWGUD/DataModel/McPIDTable.h:11:  #ifndef header guard has wrong style, please use: PWGUD_DATAMODEL_MCPIDTABLE_H_  [build/header_guard] [5]
PWGUD/DataModel/McPIDTable.h:36:  #endif line should be "#endif  // PWGUD_DATAMODEL_MCPIDTABLE_H_"  [build/header_guard] [5]
```

#### `PWGUD/DataModel/TauEventTables.h`

```text
PWGUD/DataModel/TauEventTables.h:19:  #ifndef header guard has wrong style, please use: PWGUD_DATAMODEL_TAUEVENTTABLES_H_  [build/header_guard] [5]
PWGUD/DataModel/TauEventTables.h:224:  #endif line should be "#endif  // PWGUD_DATAMODEL_TAUEVENTTABLES_H_"  [build/header_guard] [5]
```

#### `PWGUD/TableProducer/DGBCCandProducer.cxx`

```text
PWGUD/TableProducer/DGBCCandProducer.cxx:104:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:120:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:188:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:204:  Using C-style cast.  Use static_cast<int32_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:441:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:445:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:487:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:491:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:656:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:660:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:161:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGUD/TableProducer/DGBCCandProducer.cxx:467:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/TableProducer/fwdTrackPropagation.cxx`

```text
PWGUD/TableProducer/fwdTrackPropagation.cxx:64:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
PWGUD/TableProducer/fwdTrackPropagation.cxx:102:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGUD/TableProducer/fwdTrackPropagation.cxx:102:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/diffMCDataScanner.cxx`

```text
PWGUD/Tasks/diffMCDataScanner.cxx:128:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/diffMCQA.cxx`

```text
PWGUD/Tasks/diffMCQA.cxx:407:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/diffQA.cxx`

```text
PWGUD/Tasks/diffQA.cxx:338:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/eventByevent.cxx`

```text
PWGUD/Tasks/eventByevent.cxx:218:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/exclusivePentaquark.cxx`

```text
PWGUD/Tasks/exclusivePentaquark.cxx:126:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/exclusiveTwoProtons.cxx`

```text
PWGUD/Tasks/exclusiveTwoProtons.cxx:178:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/exclusiveTwoProtonsSG.cxx`

```text
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:199:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/polarisationRho.cxx`

```text
PWGUD/Tasks/polarisationRho.cxx:323:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgD0Analyzer.cxx`

```text
PWGUD/Tasks/sgD0Analyzer.cxx:119:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgExcUniverse.cxx`

```text
PWGUD/Tasks/sgExcUniverse.cxx:136:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgExclOmega.cxx`

```text
PWGUD/Tasks/sgExclOmega.cxx:110:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgFITAnalyzer.cxx`

```text
PWGUD/Tasks/sgFITAnalyzer.cxx:77:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGUD/Tasks/sgFITAnalyzer.cxx:437:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgFourPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgFourPiAnalyzer.cxx:113:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgInclJpsi.cxx`

```text
PWGUD/Tasks/sgInclJpsi.cxx:194:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgPIDSpectra.cxx`

```text
PWGUD/Tasks/sgPIDSpectra.cxx:148:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgSixPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgSixPiAnalyzer.cxx:114:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgSpectraAnalyzer.cxx`

```text
PWGUD/Tasks/sgSpectraAnalyzer.cxx:322:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGUD/Tasks/sgSpectraAnalyzer.cxx:358:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/sgTwoPiAnalyzer.cxx`

```text
PWGUD/Tasks/sgTwoPiAnalyzer.cxx:130:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/upcCandidateAnalyzer.cxx`

```text
PWGUD/Tasks/upcCandidateAnalyzer.cxx:715:  Add #include <unordered_map> for unordered_map<>  [build/include_what_you_use] [4]
PWGUD/Tasks/upcCandidateAnalyzer.cxx:715:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/upcMft.cxx`

```text
PWGUD/Tasks/upcMft.cxx:68:  Add #include <string> for string  [build/include_what_you_use] [4]
PWGUD/Tasks/upcMft.cxx:140:  Add #include <map> for map<>  [build/include_what_you_use] [4]
PWGUD/Tasks/upcMft.cxx:159:  Add #include <utility> for make_pair  [build/include_what_you_use] [4]
PWGUD/Tasks/upcMft.cxx:163:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx`

```text
PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx:546:  Using C-style cast.  Use reinterpret_cast<TObject*>(...) instead  [readability/casting] [4]
PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx:549:  Using C-style cast.  Use reinterpret_cast<TObject*>(...) instead  [readability/casting] [4]
PWGUD/Tasks/upcQuarkoniaCentralBarrel.cxx:552:  Using C-style cast.  Use reinterpret_cast<TObject*>(...) instead  [readability/casting] [4]
```

### Tools

#### `Tools/KFparticle/qaKFEventTrack.cxx`

```text
Tools/KFparticle/qaKFEventTrack.cxx:255:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
Tools/KFparticle/qaKFEventTrack.cxx:637:  Using deprecated casting style.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
```

#### `Tools/KFparticle/qaKFParticle.cxx`

```text
Tools/KFparticle/qaKFParticle.cxx:601:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

#### `Tools/KFparticle/qaKFParticleLc.cxx`

```text
Tools/KFparticle/qaKFParticleLc.cxx:431:  Using C-style cast.  Use static_cast<int64_t>(...) instead  [readability/casting] [4]
```

### Tutorials

#### `Tutorials/ML/applyMlSelection.cxx`

```text
Tutorials/ML/applyMlSelection.cxx:49:  Add #include <string> for string  [build/include_what_you_use] [4]
Tutorials/ML/applyMlSelection.cxx:105:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/ML/applyOnnxModel.cxx`

```text
Tutorials/ML/applyOnnxModel.cxx:29:  Add #include <string> for string  [build/include_what_you_use] [4]
Tutorials/ML/applyOnnxModel.cxx:40:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/OpenData/flowAnalysis.cxx`

```text
Tutorials/OpenData/flowAnalysis.cxx:74:  Using C-style cast.  Use static_cast<uint16_t>(...) instead  [readability/casting] [4]
Tutorials/OpenData/flowAnalysis.cxx:273:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
```

#### `Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx`

```text
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:62:  Add #include <string> for string  [build/include_what_you_use] [4]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:69:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/PWGEM/Cocktail/plotLFCocktail.C`

```text
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:75:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `Tutorials/PWGUD/UDTutorial_03a.cxx`

```text
Tutorials/PWGUD/UDTutorial_03a.cxx:224:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/PWGUD/UDTutorial_03b.cxx`

```text
Tutorials/PWGUD/UDTutorial_03b.cxx:253:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/PWGUD/UDTutorial_04.cxx`

```text
Tutorials/PWGUD/UDTutorial_04.cxx:251:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/PWGUD/UDTutorial_05.cxx`

```text
Tutorials/PWGUD/UDTutorial_05.cxx:166:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/PWGUD/UDTutorial_06.cxx`

```text
Tutorials/PWGUD/UDTutorial_06.cxx:213:  Add #include <unordered_map> for unordered_map<>  [build/include_what_you_use] [4]
Tutorials/PWGUD/UDTutorial_06.cxx:213:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/PWGUD/UDTutorial_07.cxx`

```text
Tutorials/PWGUD/UDTutorial_07.cxx:159:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/Skimming/DataModel/DerivedExampleTable.h`

```text
Tutorials/Skimming/DataModel/DerivedExampleTable.h:12:  #ifndef header guard has wrong style, please use: TUTORIALS_SKIMMING_DATAMODEL_DERIVEDEXAMPLETABLE_H_  [build/header_guard] [5]
Tutorials/Skimming/DataModel/DerivedExampleTable.h:36:  #endif line should be "#endif  // TUTORIALS_SKIMMING_DATAMODEL_DERIVEDEXAMPLETABLE_H_"  [build/header_guard] [5]
```

#### `Tutorials/Skimming/DataModel/JEDerived.h`

```text
Tutorials/Skimming/DataModel/JEDerived.h:13:  #ifndef header guard has wrong style, please use: TUTORIALS_SKIMMING_DATAMODEL_JEDERIVED_H_  [build/header_guard] [5]
Tutorials/Skimming/DataModel/JEDerived.h:72:  #endif line should be "#endif  // TUTORIALS_SKIMMING_DATAMODEL_JEDERIVED_H_"  [build/header_guard] [5]
```

#### `Tutorials/Skimming/DataModel/LFDerived.h`

```text
Tutorials/Skimming/DataModel/LFDerived.h:13:  #ifndef header guard has wrong style, please use: TUTORIALS_SKIMMING_DATAMODEL_LFDERIVED_H_  [build/header_guard] [5]
Tutorials/Skimming/DataModel/LFDerived.h:95:  #endif line should be "#endif  // TUTORIALS_SKIMMING_DATAMODEL_LFDERIVED_H_"  [build/header_guard] [5]
```

#### `Tutorials/Skimming/DataModel/UDDerived.h`

```text
Tutorials/Skimming/DataModel/UDDerived.h:13:  #ifndef header guard has wrong style, please use: TUTORIALS_SKIMMING_DATAMODEL_UDDERIVED_H_  [build/header_guard] [5]
Tutorials/Skimming/DataModel/UDDerived.h:43:  #endif line should be "#endif  // TUTORIALS_SKIMMING_DATAMODEL_UDDERIVED_H_"  [build/header_guard] [5]
```

#### `Tutorials/Skimming/jetSpectraAnalyser.cxx`

```text
Tutorials/Skimming/jetSpectraAnalyser.cxx:58:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `Tutorials/Skimming/spectraNucleiReference.cxx`

```text
Tutorials/Skimming/spectraNucleiReference.cxx:22:  "Common/DataModel/TrackSelectionTables.h" already included at ./Tutorials/Skimming/spectraNucleiReference.cxx:19  [build/include] [4]
Tutorials/Skimming/spectraNucleiReference.cxx:41:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/Skimming/spectraTPCAnalyser.cxx`

```text
Tutorials/Skimming/spectraTPCAnalyser.cxx:27:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
Tutorials/Skimming/spectraTPCAnalyser.cxx:29:  Add #include <utility> for swap  [build/include_what_you_use] [4]
```

#### `Tutorials/Skimming/spectraTPCReference.cxx`

```text
Tutorials/Skimming/spectraTPCReference.cxx:26:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
Tutorials/Skimming/spectraTPCReference.cxx:28:  Add #include <utility> for swap  [build/include_what_you_use] [4]
```

#### `Tutorials/include/configurableCut.h`

```text
Tutorials/include/configurableCut.h:12:  #ifndef header guard has wrong style, please use: TUTORIALS_INCLUDE_CONFIGURABLECUT_H_  [build/header_guard] [5]
Tutorials/include/configurableCut.h:66:  #endif line should be "#endif  // TUTORIALS_INCLUDE_CONFIGURABLECUT_H_"  [build/header_guard] [5]
Tutorials/include/configurableCut.h:58:  Add #include <string> for string  [build/include_what_you_use] [4]
Tutorials/include/configurableCut.h:58:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/src/ConfigurableCutLinkDef.h`

```text
Tutorials/src/ConfigurableCutLinkDef.h:0:  No #ifndef header guard found, suggested CPP variable is: TUTORIALS_SRC_CONFIGURABLECUTLINKDEF_H_  [build/header_guard] [5]
```

#### `Tutorials/src/associatedExample.cxx`

```text
Tutorials/src/associatedExample.cxx:143:  You don't need a ; after a }  [readability/braces] [4]
```

#### `Tutorials/src/ccdbaccess.cxx`

```text
Tutorials/src/ccdbaccess.cxx:36:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Tutorials/src/ccdbaccess.cxx:35:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `Tutorials/src/compatibleBCs.cxx`

```text
Tutorials/src/compatibleBCs.cxx:58:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
```

#### `Tutorials/src/configurableCut.cxx`

```text
Tutorials/src/configurableCut.cxx:71:  Add #include <string> for string  [build/include_what_you_use] [4]
Tutorials/src/configurableCut.cxx:71:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
Tutorials/src/configurableCut.cxx:78:  Add #include <utility> for move  [build/include_what_you_use] [4]
```

#### `Tutorials/src/configurableObjects.cxx`

```text
Tutorials/src/configurableObjects.cxx:59:  For a static/global string constant, use a C style string instead: "const char defaultmS[]".  [runtime/string] [4]
Tutorials/src/configurableObjects.cxx:114:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `Tutorials/src/efficiencyGlobal.cxx`

```text
Tutorials/src/efficiencyGlobal.cxx:32:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Tutorials/src/efficiencyGlobal.cxx:31:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `Tutorials/src/efficiencyPerRun.cxx`

```text
Tutorials/src/efficiencyPerRun.cxx:35:  Use int16_t/int64_t/etc, rather than the C type long  [runtime/int] [4]
Tutorials/src/efficiencyPerRun.cxx:34:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `Tutorials/src/extendedTables.cxx`

```text
Tutorials/src/extendedTables.cxx:119:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `Tutorials/src/histogramRegistry.cxx`

```text
Tutorials/src/histogramRegistry.cxx:144:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/src/preprocess.cxx`

```text
Tutorials/src/preprocess.cxx:36:  Add #include <string> for string  [build/include_what_you_use] [4]
```

#### `Tutorials/src/propagatedTracks.cxx`

```text
Tutorials/src/propagatedTracks.cxx:28:  "Framework/runDataProcessing.h" already included at ./Tutorials/src/propagatedTracks.cxx:19  [build/include] [4]
Tutorials/src/propagatedTracks.cxx:108:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]
```

#### `Tutorials/src/reweighting.cxx`

```text
Tutorials/src/reweighting.cxx:91:  Add #include <string> for string  [build/include_what_you_use] [4]
Tutorials/src/reweighting.cxx:93:  Add #include <memory> for make_shared<>  [build/include_what_you_use] [4]
Tutorials/src/reweighting.cxx:121:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```

#### `Tutorials/src/tracksCombinations.cxx`

```text
Tutorials/src/tracksCombinations.cxx:122:  Add #include <vector> for vector<>  [build/include_what_you_use] [4]
```
