# Report from Clang-Tidy

## Summary

| category | issues |
|---|---|
| `clang-analyzer-core.CallAndMessage` |                  5 |
| `clang-analyzer-core.DivideZero` |                      1 |
| `clang-analyzer-core.StackAddressEscape` |              9 |
| `clang-analyzer-core.uninitialized.Assign` |            4 |
| `clang-analyzer-cplusplus.NewDeleteLeaks` |             11 |
| `clang-analyzer-deadcode.DeadStores` |                  85 |
| `clang-analyzer-optin.core.EnumCastOutOfRange` |        1 |
| `clang-analyzer-optin.cplusplus.UninitializedObject` |  3 |
| `clang-analyzer-optin.cplusplus.VirtualCall` |          5 |
| `clang-analyzer-security.FloatLoopCounter` |            16 |
| `clang-diagnostic-absolute-value` |                     160 |
| `clang-diagnostic-error` |                              560 |
| `clang-diagnostic-format` |                             2 |
| `clang-diagnostic-reorder-ctor` |                       2 |
| `clang-diagnostic-sign-compare` |                       15 |
| `clang-diagnostic-unneeded-internal-declaration` |      1 |
| `clang-diagnostic-unused-parameter` |                   2 |
| `clang-diagnostic-unused-variable` |                    9 |
| `clang-diagnostic-vla-cxx-extension` |                  58 |
| total |                                               949 |

## Issues

### ALICE3

#### `ALICE3/Core/TOFResoALICE3.h`

```text
ALICE3/Core/TOFResoALICE3.h:38:21: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:265:7: warning: Value stored to 'length' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTracker.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:786:13: warning: Value stored to 'nCand' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:352:7: warning: Value stored to 'length' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `ALICE3/TableProducer/alice3-centrality.cxx`

```text
ALICE3/TableProducer/alice3-centrality.cxx:77:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/TableProducer/alice3-centrality.cxx:77:42: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `ALICE3/TableProducer/alice3-trackselection.cxx`

```text
ALICE3/TableProducer/alice3-trackselection.cxx:61:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `ALICE3/Tasks/alice3-cdeuteron.cxx`

```text
ALICE3/Tasks/alice3-cdeuteron.cxx:249:13: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:279:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:310:17: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:316:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:316:40: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:319:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:319:48: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:322:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:322:40: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:326:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:326:40: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:329:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:329:40: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:332:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:332:44: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:346:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:346:40: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:349:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:349:40: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-cdeuteron.cxx:410:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `ALICE3/Tasks/alice3-qa-multiplicity.cxx`

```text
ALICE3/Tasks/alice3-qa-multiplicity.cxx:48:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
ALICE3/Tasks/alice3-qa-multiplicity.cxx:48:42: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

### Common

#### `Common/CCDB/macros/ctpRateF.C`

```text
Common/CCDB/macros/ctpRateF.C:55:12: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
Common/CCDB/macros/ctpRateF.C:55:20: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
Common/CCDB/macros/ctpRateF.C:67:12: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
Common/CCDB/macros/ctpRateF.C:67:20: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
Common/CCDB/macros/ctpRateF.C:78:12: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
Common/CCDB/macros/ctpRateF.C:78:20: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
```

#### `Common/CCDB/macros/upload_event_selection_params.C`

```text
Common/CCDB/macros/upload_event_selection_params.C:87:11: error: no member named 'DisableOutOfBunchPileupCuts' in 'EventSelectionParams'; did you mean 'disableOutOfBunchPileupCuts'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:94:11: error: no member named 'DisableOutOfBunchPileupCuts' in 'EventSelectionParams'; did you mean 'disableOutOfBunchPileupCuts'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:103:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:108:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:117:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:124:11: error: no member named 'DisableOutOfBunchPileupCuts' in 'EventSelectionParams'; did you mean 'disableOutOfBunchPileupCuts'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:131:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:138:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:145:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:152:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:179:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:204:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:217:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:224:11: error: no member named 'DisableOutOfBunchPileupCuts' in 'EventSelectionParams'; did you mean 'disableOutOfBunchPileupCuts'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:231:11: error: no member named 'SetOnVsOfParams' in 'EventSelectionParams'; did you mean 'setOnVsOfParams'? [clang-diagnostic-error]
Common/CCDB/macros/upload_event_selection_params.C:252:35: warning: format specifies type 'unsigned long long' but the argument has type 'long' [clang-diagnostic-format]
Common/CCDB/macros/upload_event_selection_params.C:252:40: warning: format specifies type 'unsigned long long' but the argument has type 'long' [clang-diagnostic-format]
```

#### `Common/Core/macros/testCollisionTypeHelper.C`

```text
Common/Core/macros/testCollisionTypeHelper.C:29:7: warning: Value stored to 'collsys' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
Common/Core/macros/testCollisionTypeHelper.C:29:7: warning: unused variable 'collsys' [clang-diagnostic-unused-variable]
```

#### `Common/Core/macros/testMetadataHelper.C`

```text
Common/Core/macros/testMetadataHelper.C:103:20: warning: comparison of integers of different signs: 'size_type' (aka 'unsigned long') and 'int' [clang-diagnostic-sign-compare]
Common/Core/macros/testMetadataHelper.C:123:50: error: unknown type name 'string'; did you mean 'boost_swap_impl::string'? [clang-diagnostic-error]
Common/Core/macros/testMetadataHelper.C:124:70: error: expected ')' [clang-diagnostic-error]
Common/Core/macros/testMetadataHelper.C:128:12: error: use of undeclared identifier 'ccdbUrl' [clang-diagnostic-error]
Common/Core/macros/testMetadataHelper.C:130:35: error: use of undeclared identifier 'ccdbUrl' [clang-diagnostic-error]
```

#### `Common/TableProducer/PID/pidTOFBase.cxx`

```text
Common/TableProducer/PID/pidTOFBase.cxx:472:9: warning: Value stored to 'weight' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `Common/TableProducer/PID/pidTOFMerge.cxx`

```text
Common/TableProducer/PID/pidTOFMerge.cxx:443:11: warning: Value stored to 'weight' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `Common/TableProducer/caloClusterProducer.cxx`

```text
Common/TableProducer/caloClusterProducer.cxx:1120:11: warning: Value stored to 'trackdist' is never read [clang-analyzer-deadcode.DeadStores]
Common/TableProducer/caloClusterProducer.cxx:1548:11: warning: Value stored to 'trackdist' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `Common/TableProducer/match-mft-ft0.cxx`

```text
Common/TableProducer/match-mft-ft0.cxx:305:10: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Common/TableProducer/match-mft-ft0.cxx:305:30: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Common/TableProducer/match-mft-ft0.cxx:387:9: warning: Value stored to 'D' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `Common/Tools/Multiplicity/macros/runCalibration.C`

```text
Common/Tools/Multiplicity/macros/runCalibration.C:23:21: error: unknown type name 'TString' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:23:29: error: cannot initialize a parameter of type 'int' with an lvalue of type 'const char[58]' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:25:3: error: unknown type name 'TFile' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:25:21: error: unknown type name 'TFile' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:28:3: error: unknown type name 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:28:18: error: use of undeclared identifier 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:28:23: error: expected expression [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:29:3: error: unknown type name 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:29:31: error: use of undeclared identifier 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:29:36: error: expected expression [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:30:3: error: unknown type name 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:30:29: error: use of undeclared identifier 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:30:34: error: expected expression [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:32:3: error: unknown type name 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:32:22: error: use of undeclared identifier 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:32:27: error: expected expression [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:33:3: error: unknown type name 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:33:17: error: use of undeclared identifier 'TH1F' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runCalibration.C:33:22: error: expected expression [clang-diagnostic-error]
```

#### `Common/Tools/Multiplicity/macros/runGlauberFit.C`

```text
Common/Tools/Multiplicity/macros/runGlauberFit.C:41:14: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
Common/Tools/Multiplicity/macros/runGlauberFit.C:41:21: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
Common/Tools/Multiplicity/macros/runGlauberFit.C:95:3: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:95:26: error: use of undeclared identifier 'endl'; did you mean 'std::endl'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:98:5: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:98:37: error: use of undeclared identifier 'endl'; did you mean 'std::endl'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:104:3: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:104:101: error: use of undeclared identifier 'endl'; did you mean 'std::endl'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:108:5: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:108:42: error: use of undeclared identifier 'endl'; did you mean 'std::endl'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:110:3: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:110:78: error: use of undeclared identifier 'endl'; did you mean 'std::endl'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:112:3: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:112:51: error: use of undeclared identifier 'endl'; did you mean 'std::endl'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:113:3: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:113:50: error: use of undeclared identifier 'endl'; did you mean 'std::endl'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:114:3: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:114:77: error: use of undeclared identifier 'endl'; did you mean 'std::endl'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:116:3: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:116:40: error: use of undeclared identifier 'endl'; did you mean 'std::endl'? [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/runGlauberFit.C:136:3: error: use of undeclared identifier 'cout'; did you mean 'std::cout'? [clang-diagnostic-error]
```

#### `Common/Tools/Multiplicity/macros/saveCorrelation.C`

```text
Common/Tools/Multiplicity/macros/saveCorrelation.C:23:22: error: unknown type name 'TString' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:23:30: error: cannot initialize a parameter of type 'int' with an lvalue of type 'const char[50]' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:23:94: error: unknown type name 'TString' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:23:102: error: cannot initialize a parameter of type 'int' with an lvalue of type 'const char[16]' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:25:3: error: unknown type name 'TFile' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:25:20: error: unknown type name 'TFile' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:26:3: error: unknown type name 'TNtuple' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:26:20: error: use of undeclared identifier 'TNtuple' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:26:28: error: expected expression [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:30:13: error: use of undeclared identifier 'TNtuple' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:30:21: error: expected expression [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:33:13: error: use of undeclared identifier 'TNtuple' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:33:21: error: expected expression [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:36:13: error: use of undeclared identifier 'TNtuple' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:36:21: error: expected expression [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:39:13: error: use of undeclared identifier 'TNtuple' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:39:21: error: expected expression [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:42:13: error: use of undeclared identifier 'TNtuple' [clang-diagnostic-error]
Common/Tools/Multiplicity/macros/saveCorrelation.C:42:21: error: expected expression [clang-diagnostic-error]
```

#### `Common/Tools/Multiplicity/multCalibrator.cxx`

```text
Common/Tools/Multiplicity/multCalibrator.cxx:269:20: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
Common/Tools/Multiplicity/multCalibrator.cxx:270:23: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `Common/Tools/PID/handleParamBase.h`

```text
Common/Tools/PID/handleParamBase.h:57:10: warning: Potential leak of memory pointed to by 'dt' [clang-analyzer-cplusplus.NewDeleteLeaks]
```

#### `Common/Tools/TrackTuner.h`

```text
Common/Tools/TrackTuner.h:591:50: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
```

#### `Common/Tools/aodDataModelGraph.cxx`

```text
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
```

### DPG

#### `DPG/Tasks/AOTEvent/matchingQa.cxx`

```text
DPG/Tasks/AOTEvent/matchingQa.cxx:364:11: warning: using floating point absolute value function 'fabs' when argument is of integer type [clang-diagnostic-absolute-value]
```

#### `DPG/Tasks/AOTTrack/qaEfficiency.cxx`

```text
DPG/Tasks/AOTTrack/qaEfficiency.cxx:1787:9: warning: Value stored to 'centrality' is never read [clang-analyzer-deadcode.DeadStores]
DPG/Tasks/AOTTrack/qaEfficiency.cxx:1788:9: warning: Value stored to 'occupancy' is never read [clang-analyzer-deadcode.DeadStores]
```

### EventFiltering

#### `EventFiltering/PWGMM/multFilter.cxx`

```text
EventFiltering/PWGMM/multFilter.cxx:294:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
EventFiltering/PWGMM/multFilter.cxx:294:29: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `EventFiltering/macros/cefpOutputChecker.C`

```text
EventFiltering/macros/cefpOutputChecker.C:23:37: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:24:37: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:25:13: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:26:13: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:38:17: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:39:17: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:42:21: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:44:21: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:47:19: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:47:36: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:49:19: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:49:36: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:54:13: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:55:13: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:56:13: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:57:13: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:58:13: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
EventFiltering/macros/cefpOutputChecker.C:59:13: error: member access into incomplete type 'TH1' [clang-diagnostic-error]
```

#### `EventFiltering/macros/checkBCRange.C`

```text
EventFiltering/macros/checkBCRange.C:127:10: warning: Value stored to 'directoryList' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
EventFiltering/macros/checkBCRange.C:127:10: warning: unused variable 'directoryList' [clang-diagnostic-unused-variable]
```

#### `EventFiltering/macros/checkBCrangesSkimming.C`

```text
EventFiltering/macros/checkBCrangesSkimming.C:42:111: warning: field 'bcEvSel' will be initialized after field 'triMask' [clang-diagnostic-reorder-ctor]
EventFiltering/macros/checkBCrangesSkimming.C:43:155: warning: field 'bcEvSel' will be initialized after field 'triMask' [clang-diagnostic-reorder-ctor]
EventFiltering/macros/checkBCrangesSkimming.C:155:30: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:190:117: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
EventFiltering/macros/checkBCrangesSkimming.C:190:135: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
EventFiltering/macros/checkBCrangesSkimming.C:217:21: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:245:30: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:261:17: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:331:3: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
EventFiltering/macros/checkBCrangesSkimming.C:368:3: error: unknown type name 'string'; did you mean 'std::string'? [clang-diagnostic-error]
EventFiltering/macros/checkBCrangesSkimming.C:403:29: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:443:74: warning: unused variable 'maxdeltaBCAO2D' [clang-diagnostic-unused-variable]
EventFiltering/macros/checkBCrangesSkimming.C:443:93: warning: unused variable 'maxdeltaBCEvSel' [clang-diagnostic-unused-variable]
EventFiltering/macros/checkBCrangesSkimming.C:445:23: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:453:32: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:469:19: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:553:21: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
EventFiltering/macros/checkBCrangesSkimming.C:675:29: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
```

#### `EventFiltering/macros/checkSkimming.C`

```text
EventFiltering/macros/checkSkimming.C:88:21: warning: comparison of integers of different signs: 'int' and 'size_type' (aka 'unsigned long') [clang-diagnostic-sign-compare]
```

#### `EventFiltering/macros/selectivityPlot.C`

```text
EventFiltering/macros/selectivityPlot.C:12:46: error: unknown type name 'TString' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:12:54: error: cannot initialize a parameter of type 'int' with an lvalue of type 'const char[28]' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:12:97: error: unknown type name 'TString' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:12:105: error: cannot initialize a parameter of type 'int' with an lvalue of type 'const char[1]' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:14:3: error: unknown type name 'TCanvas' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:14:27: error: unknown type name 'TCanvas' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:15:3: error: use of undeclared identifier 'gStyle' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:16:3: error: use of undeclared identifier 'gStyle' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:33:3: error: unknown type name 'TFile' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:33:21: error: unknown type name 'TFile' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:34:3: error: unknown type name 'TH1D' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:34:22: error: use of undeclared identifier 'TH1D' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:34:27: error: expected expression [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:44:5: error: use of undeclared identifier 'std' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:62:3: error: unknown type name 'TLine' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:62:21: error: unknown type name 'TLine' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:65:3: error: unknown type name 'TArrow' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:65:23: error: unknown type name 'TArrow' [clang-diagnostic-error]
EventFiltering/macros/selectivityPlot.C:67:3: error: unknown type name 'Int_t' [clang-diagnostic-error]
```

#### `EventFiltering/macros/uploadOTSobjects.C`

```text
EventFiltering/macros/uploadOTSobjects.C:130:11: warning: Value stored to 'bcEnd' is never read [clang-analyzer-deadcode.DeadStores]
```

### PWGCF

#### `PWGCF/Core/CorrelationContainer.cxx`

```text
PWGCF/Core/CorrelationContainer.cxx:624:7: warning: Value stored to 'mixedNormError' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:1148:7: warning: Value stored to 'magneticField' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:2314:7: warning: Value stored to 'centrality' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:2435:7: warning: Value stored to 'centrality' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:158:30: warning: Assigned value is garbage or undefined [clang-analyzer-core.uninitialized.Assign]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:159:32: warning: Assigned value is garbage or undefined [clang-analyzer-core.uninitialized.Assign]
```

#### `PWGCF/Femto/FemtoNuclei/TableProducer/PiNucleiFemto.cxx`

```text
PWGCF/Femto/FemtoNuclei/TableProducer/PiNucleiFemto.cxx:492:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/Femto/FemtoNuclei/TableProducer/PiNucleiFemto.cxx:492:58: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/Femto/FemtoNuclei/TableProducer/PiNucleiFemto.cxx:544:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/Femto/FemtoNuclei/TableProducer/PiNucleiFemto.cxx:544:48: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/Femto/FemtoNuclei/TableProducer/PiNucleiFemto.cxx:1017:44: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx`

```text
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx:17:10: error: 'PWGCF/Femto3D/DataModel/singletrackselector.h' file not found [clang-diagnostic-error]
```

#### `PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx`

```text
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx:17:10: error: 'PWGCF/Femto3D/DataModel/singletrackselector.h' file not found [clang-diagnostic-error]
```

#### `PWGCF/Femto3D/Tasks/PIDoptimization.cxx`

```text
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:203:32: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:230:55: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h`

```text
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:118:118: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:118:160: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:122:108: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:122:150: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:149:22: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:153:78: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:154:78: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:170:80: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:170:122: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:171:80: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:171:122: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:172:80: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:172:122: error: no member named 'femtodreamMCparticle' in namespace 'o2::aod' [clang-diagnostic-error]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:135:118: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:135:165: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:139:108: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:139:155: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:162:22: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:167:78: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:168:78: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:169:78: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:170:78: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:171:78: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:172:78: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:173:78: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:37:13: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:61:78: error: use of undeclared identifier 'HistType'; did you mean 'framework::HistType'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:74:86: error: use of undeclared identifier 'HistType'; did you mean 'framework::HistType'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:78:65: error: use of undeclared identifier 'HistType'; did you mean 'framework::HistType'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:179:3: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h:42:13: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h:188:3: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:53:13: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:57:5: error: unknown type name 'AxisSpec'; did you mean 'framework::AxisSpec'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:127:58: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:130:58: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:134:58: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:137:58: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:143:141: error: use of undeclared identifier 'kTH3D'; did you mean 'framework::kTH3D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:379:3: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:37:13: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:40:5: error: unknown type name 'AxisSpec'; did you mean 'framework::AxisSpec'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:41:5: error: unknown type name 'AxisSpec'; did you mean 'framework::AxisSpec'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:42:5: error: unknown type name 'AxisSpec'; did you mean 'framework::AxisSpec'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:43:5: error: unknown type name 'AxisSpec'; did you mean 'framework::AxisSpec'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:59:76: error: use of undeclared identifier 'HistType'; did you mean 'framework::HistType'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:73:84: error: use of undeclared identifier 'HistType'; did you mean 'framework::HistType'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:78:80: error: use of undeclared identifier 'HistType'; did you mean 'framework::HistType'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:91:84: error: use of undeclared identifier 'HistType'; did you mean 'framework::HistType'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:95:65: error: use of undeclared identifier 'HistType'; did you mean 'framework::HistType'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:96:71: error: use of undeclared identifier 'HistType'; did you mean 'framework::HistType'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:291:3: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:70:13: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:102:118: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:102:165: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:113:128: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:114:128: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:116:128: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:117:128: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:123:81: error: use of undeclared identifier 'kTH3D'; did you mean 'framework::kTH3D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:126:81: error: use of undeclared identifier 'kTH3D'; did you mean 'framework::kTH3D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:260:3: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:70:13: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:102:118: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:102:165: error: no member named 'femtouniverse_mc_particle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:113:128: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:114:128: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:116:128: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:117:128: error: use of undeclared identifier 'kTH1D'; did you mean 'framework::kTH1D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:123:81: error: use of undeclared identifier 'kTH3D'; did you mean 'framework::kTH3D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:126:81: error: use of undeclared identifier 'kTH3D'; did you mean 'framework::kTH3D'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:260:3: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:41:13: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:45:88: error: use of undeclared identifier 'kTH2F'; did you mean 'framework::kTH2F'? [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:80:20: error: use of undeclared identifier 'RecoDecay' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:115:3: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:39:48: error: no member named 'constants' in namespace 'o2' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:39:48: error: no member named 'constants' in namespace 'o2' [clang-diagnostic-error]
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:39:48: error: no member named 'constants' in namespace 'o2' [clang-diagnostic-error]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:621:7: warning: Value stored to 'fillQA' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:654:7: warning: Value stored to 'fillQA' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:43:13: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:43:42: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:53:149: error: use of undeclared identifier 'kTH2F'; did you mean 'framework::kTH2F'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:54:149: error: use of undeclared identifier 'kTH2F'; did you mean 'framework::kTH2F'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:57:165: error: use of undeclared identifier 'kTH2F'; did you mean 'framework::kTH2F'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:64:151: error: use of undeclared identifier 'kTH2F'; did you mean 'framework::kTH2F'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:65:151: error: use of undeclared identifier 'kTH2F'; did you mean 'framework::kTH2F'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:68:167: error: use of undeclared identifier 'kTH2F'; did you mean 'framework::kTH2F'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:136:3: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:137:3: error: unknown type name 'HistogramRegistry'; did you mean 'framework::HistogramRegistry'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:203:14: error: use of undeclared identifier 'TVector2' [clang-diagnostic-error]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:45:22: error: no member named 'femtoworldparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:49:64: error: no member named 'femtoworldparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:50:60: error: no member named 'femtoworldparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:45:22: error: no member named 'femtoworldparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:49:64: error: no member named 'femtoworldparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:50:60: error: no member named 'femtoworldparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:45:22: error: no member named 'femtoworldparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:49:64: error: no member named 'femtoworldparticle' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:50:60: error: no member named 'femtoworldparticle' in namespace 'o2::aod' [clang-diagnostic-error]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h:546:7: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:80:17: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:85:17: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:89:17: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:89:50: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:101:73: error: unknown type name 'size_t' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:80:17: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:85:17: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:89:17: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:89:50: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:101:73: error: unknown type name 'size_t' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:80:17: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:85:17: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:89:17: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:89:50: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldSelection.h:101:73: error: unknown type name 'size_t' [clang-diagnostic-error]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:484:13: error: no member named 'checkSelectionSetBit' in 'o2::analysis::femtoWorld::FemtoWorldSelection<float, o2::analysis::femtoWorld::femtoWorldTrackSelection::TrackSel>' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:486:13: error: no member named 'checkSelectionSetBit' in 'o2::analysis::femtoWorld::FemtoWorldSelection<float, o2::analysis::femtoWorld::femtoWorldTrackSelection::TrackSel>' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:532:11: error: no member named 'checkSelectionSetBit' in 'o2::analysis::femtoWorld::FemtoWorldSelection<float, o2::analysis::femtoWorld::femtoWorldTrackSelection::TrackSel>' [clang-diagnostic-error]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldUtils.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldUtils.h:49:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/FemtoWorld/Core/FemtoWorldUtils.h:50:14: warning: The value '3' provided to the cast expression is not in the valid range of values for 'kPIDselection' [clang-analyzer-optin.core.EnumCastOutOfRange]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:449:28: error: use of undeclared identifier 'TDatabasePDG' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:489:13: error: no member named 'checkSelectionSetBit' in 'o2::analysis::femtoWorld::FemtoWorldSelection<float, o2::analysis::femtoWorld::femtoWorldV0Selection::V0Sel>' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:513:11: error: no member named 'checkSelectionSetBit' in 'o2::analysis::femtoWorld::FemtoWorldSelection<float, o2::analysis::femtoWorld::femtoWorldV0Selection::V0Sel>' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:383:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:449:28: error: use of undeclared identifier 'TDatabasePDG' [clang-diagnostic-error]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:383:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:452:21: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:63:17: error: no member named 'FemtoWorldDebugParticles' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:176:9: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:183:5: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:196:7: error: no matching function for call to object of type 'Produces<aod::FemtoWorldParticles>' (aka 'Produces<Table<Hash<"FemtoWorldParticles"_h>, Hash<"FEMTOWORLDPARTS/0"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:83:17: error: no member named 'FemtoWorldDebugParticles' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:220:9: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:232:7: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:234:7: error: no matching function for call to object of type 'Produces<aod::FemtoWorldCollisions>' (aka 'Produces<Table<Hash<"FemtoWorldCollisions"_h>, Hash<"FEMTOWORLDCOLS/0"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:261:11: error: no matching function for call to object of type 'Produces<aod::FemtoWorldParticles>' (aka 'Produces<Table<Hash<"FemtoWorldParticles"_h>, Hash<"FEMTOWORLDPARTS/0"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:268:11: error: no matching function for call to object of type 'Produces<aod::FemtoWorldParticles>' (aka 'Produces<Table<Hash<"FemtoWorldParticles"_h>, Hash<"FEMTOWORLDPARTS/0"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:271:11: error: no matching function for call to object of type 'Produces<aod::FemtoWorldParticles>' (aka 'Produces<Table<Hash<"FemtoWorldParticles"_h>, Hash<"FEMTOWORLDPARTS/0"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldDebugTrack.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldDebugTrack.cxx:55:71: error: no member named 'FemtoWorldDebugParticles' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Tasks/femtoWorldDebugTrack.cxx:57:13: error: unknown type name 'FemtoFullParticles'; did you mean 'o2::aod::FemtoWorldParticles'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Tasks/femtoWorldDebugTrack.cxx:110:51: error: unknown type name 'FemtoFullParticles'; did you mean 'o2::aod::FemtoWorldParticles'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Tasks/femtoWorldDebugTrack.cxx:110:71: warning: unused parameter 'parts' [clang-diagnostic-unused-parameter]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldDebugV0.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldDebugV0.cxx:42:71: error: no member named 'FemtoWorldDebugParticles' in namespace 'o2::aod' [clang-diagnostic-error]
PWGCF/FemtoWorld/Tasks/femtoWorldDebugV0.cxx:44:13: error: unknown type name 'FemtoFullParticles'; did you mean 'o2::aod::FemtoWorldParticles'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Tasks/femtoWorldDebugV0.cxx:81:51: error: unknown type name 'FemtoFullParticles'; did you mean 'o2::aod::FemtoWorldParticles'? [clang-diagnostic-error]
PWGCF/FemtoWorld/Tasks/femtoWorldDebugV0.cxx:81:71: warning: unused parameter 'parts' [clang-diagnostic-unused-parameter]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldHashTask.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldHashTask.cxx:36:17: error: no member named 'MixingHashes' in namespace 'o2::aod' [clang-diagnostic-error]
```

#### `PWGCF/GenericFramework/Core/FlowContainer.cxx`

```text
PWGCF/GenericFramework/Core/FlowContainer.cxx:390:23: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
PWGCF/GenericFramework/Core/FlowContainer.cxx:431:18: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
PWGCF/GenericFramework/Core/FlowContainer.cxx:437:5: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
PWGCF/GenericFramework/Core/FlowContainer.cxx:505:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:687:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:760:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:792:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:810:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:846:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:864:3: warning: Potential leak of memory pointed to by 'nam' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:923:10: warning: Potential leak of memory pointed to by 'l_bins' [clang-analyzer-cplusplus.NewDeleteLeaks]
PWGCF/GenericFramework/Core/FlowContainer.cxx:1229:10: warning: Potential leak of memory pointed to by 'retBins' [clang-analyzer-cplusplus.NewDeleteLeaks]
```

#### `PWGCF/GenericFramework/Core/GFWConfig.h`

```text
PWGCF/GenericFramework/Core/GFWConfig.h:64:10: error: use of undeclared identifier 'info' [clang-diagnostic-error]
PWGCF/GenericFramework/Core/GFWConfig.h:149:12: error: use of undeclared identifier 'info' [clang-diagnostic-error]
PWGCF/GenericFramework/Core/GFWConfig.h:194:12: error: use of undeclared identifier 'info' [clang-diagnostic-error]
```

#### `PWGCF/GenericFramework/Core/GFWWeights.cxx`

```text
PWGCF/GenericFramework/Core/GFWWeights.cxx:162:14: warning: Called C++ object pointer is null [clang-analyzer-core.CallAndMessage]
```

#### `PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx`

```text
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:122:5: warning: Value stored to 'correlationNum' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:123:5: warning: Value stored to 'weightCorrelationNum' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:124:5: warning: Value stored to 'correlationDenom' is never read [clang-analyzer-deadcode.DeadStores]
PWGCF/JCorran/Core/FlowJSPCAnalysis.cxx:125:5: warning: Value stored to 'weightCorrelationDenom' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGCF/JCorran/DataModel/JCatalyst.h`

```text
PWGCF/JCorran/DataModel/JCatalyst.h:21:1: error: a type specifier is required for all declarations [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:21:20: error: unknown type name 'Multiplicity' [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:21:34: error: unknown type name 'multiplicity' [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:24:1: error: a type specifier is required for all declarations [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:24:19: error: unexpected namespace name 'jcollision': expected expression [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:24:19: error: use of undeclared identifier 'JCollisions'; did you mean 'jcollision'? [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:25:23: error: no member named 'soa' in namespace 'o2' [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:25:34: error: expected expression [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:25:35: error: expected expression [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:26:19: error: use of undeclared identifier 'bc' [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:27:19: error: use of undeclared identifier 'collision'; did you mean 'jcollision'? [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:27:30: error: no member named 'PosZ' in namespace 'o2::aod::jcollision' [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:28:31: error: no member named 'Multiplicity' in namespace 'o2::aod::jcollision' [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:29:20: error: use of undeclared identifier 'JCollisions'; did you mean 'jcollision'? [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:29:33: error: no type named 'iterator' in namespace 'o2::aod::jcollision' [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:33:1: error: a type specifier is required for all declarations [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:33:26: error: unexpected namespace name 'jcollision': expected expression [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:33:26: error: use of undeclared identifier 'JCollision'; did you mean 'jcollision'? [clang-diagnostic-error]
PWGCF/JCorran/DataModel/JCatalyst.h:33:38: error: unexpected namespace name 'jcollision': expected expression [clang-diagnostic-error]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-Configurables.h`

```text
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
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:38:1: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:39:11: error: use of undeclared identifier 'TList' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:40:28: error: use of undeclared identifier 'OutputObjHandlingPolicy' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:41:28: error: use of undeclared identifier 'OutputObjSourceType' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:42:1: error: unknown type name 'TProfile' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:43:1: error: unknown type name 'TObjArray' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:47:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:48:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:53:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:55:3: error: unknown type name 'int64_t' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:55:20: error: use of undeclared identifier 'eRunTime_N' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:66:17: error: use of undeclared identifier 'eProcess_N' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:67:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:70:3: error: unknown type name 'TArrayI' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:74:3: error: unknown type name 'TStopwatch' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:74:22: error: use of undeclared identifier 'eTimer_N' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:78:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:79:3: error: unknown type name 'TString' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-DataMembers.h:81:3: error: unknown type name 'TDatabasePDG' [clang-diagnostic-error]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-Enums.h`

```text
PWGCF/MultiparticleCorrelations/Core/MuPa-Enums.h:90:32: error: use of undeclared identifier 'kBlack' [clang-diagnostic-error]
PWGCF/MultiparticleCorrelations/Core/MuPa-Enums.h:91:36: error: use of undeclared identifier 'kGray' [clang-diagnostic-error]
```

#### `PWGCF/MultiparticleCorrelations/Core/MuPa-MemberFunctions.h`

```text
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
```

#### `PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:1249:7: warning: Variable 'r' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:148:5: warning: Call to virtual method 'EventSelectionFilterAndAnalysis::StoreArmedMask' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:378:17: warning: Call to virtual method 'EventSelectionFilterAndAnalysis::CalculateMaskLength' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:137:31: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.h:137:31: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:184:5: warning: Call to virtual method 'PIDSelectionFilterAndAnalysis::StoreArmedMask' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:311:17: warning: Call to virtual method 'PIDSelectionFilterAndAnalysis::CalculateMaskLength' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:546:29: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:546:29: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:207:5: warning: Call to virtual method 'TrackSelectionFilterAndAnalysis::StoreArmedMask' during construction bypasses virtual dispatch [clang-analyzer-optin.cplusplus.VirtualCall]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:280:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:560:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:261:27: warning: Assigned value is garbage or undefined [clang-analyzer-core.uninitialized.Assign]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:262:29: warning: Assigned value is garbage or undefined [clang-analyzer-core.uninitialized.Assign]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:750:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:852:13: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

### PWGDQ

#### `PWGDQ/Core/DQMlResponse.h`

```text
PWGDQ/Core/DQMlResponse.h:129:38: error: use of undeclared identifier 'VarManager' [clang-diagnostic-error]
PWGDQ/Core/DQMlResponse.h:131:38: error: use of undeclared identifier 'VarManager' [clang-diagnostic-error]
PWGDQ/Core/DQMlResponse.h:133:38: error: use of undeclared identifier 'VarManager' [clang-diagnostic-error]
PWGDQ/Core/DQMlResponse.h:135:38: error: use of undeclared identifier 'VarManager' [clang-diagnostic-error]
```

#### `PWGDQ/Core/HistogramsLibrary.cxx`

```text
PWGDQ/Core/HistogramsLibrary.cxx:2299:105: warning: Potential leak of memory pointed to by 'xbins' [clang-analyzer-cplusplus.NewDeleteLeaks]
```

#### `PWGDQ/Core/VarManager.h`

```text
PWGDQ/Core/VarManager.h:2098:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGDQ/Core/VarManager.h:2098:32: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGDQ/Core/VarManager.h:2098:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGDQ/Macros/dqFlowAccWeights.C`

```text
PWGDQ/Macros/dqFlowAccWeights.C:33:23: error: unknown type name 'int64'; did you mean 'int4'? [clang-diagnostic-error]
PWGDQ/Macros/dqFlowAccWeights.C:33:29: error: no viable conversion from 'long' to 'int4' [clang-diagnostic-error]
PWGDQ/Macros/dqFlowAccWeights.C:33:51: error: unknown type name 'int64'; did you mean 'int4'? [clang-diagnostic-error]
PWGDQ/Macros/dqFlowAccWeights.C:33:57: error: no viable conversion from 'long' to 'int4' [clang-diagnostic-error]
```

#### `PWGDQ/Macros/evalMchTrackingEfficiency.cxx`

```text
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:63:7: warning: Value stored to 'nBinMinPt' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:63:7: warning: unused variable 'nBinMinPt' [clang-diagnostic-unused-variable]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:83:15: warning: unused variable 'hChNames' [clang-diagnostic-unused-variable]
PWGDQ/Macros/evalMchTrackingEfficiency.cxx:91:15: warning: unused variable 'hStNames' [clang-diagnostic-unused-variable]
```

#### `PWGDQ/Tasks/dqEfficiency_withAssoc.cxx`

```text
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:3984:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4385:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGDQ/Tasks/dqEfficiency_withAssoc.cxx:4453:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGDQ/Tasks/v0selector.cxx`

```text
PWGDQ/Tasks/v0selector.cxx:654:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

### PWGEM

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:187:24: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectronQC.cxx:203:24: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx`

```text
PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx:767:5: warning: Value stored to 'fCounter' is never read [clang-analyzer-deadcode.DeadStores]
PWGEM/Dilepton/TableProducer/treeCreatorElectronML.cxx:838:5: warning: Value stored to 'fCounter' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx`

```text
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1043:45: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1051:26: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1156:38: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `PWGEM/Dilepton/Tasks/lmeeLFCocktail.cxx`

```text
PWGEM/Dilepton/Tasks/lmeeLFCocktail.cxx:327:7: warning: Value stored to 'i' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGEM/Dilepton/Tasks/vpPairQC.cxx`

```text
PWGEM/Dilepton/Tasks/vpPairQC.cxx:352:24: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `PWGEM/Dilepton/Tasks/vpPairQCMC.cxx`

```text
PWGEM/Dilepton/Tasks/vpPairQCMC.cxx:358:24: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `PWGEM/Dilepton/Utils/EMFwdTrack.h`

```text
PWGEM/Dilepton/Utils/EMFwdTrack.h:25:58: error: unknown type name 'int8_t' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EMFwdTrack.h:46:3: error: unknown type name 'int8_t' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EMFwdTrack.h:49:40: error: no member named 'sqrt' in namespace 'std' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EMFwdTrack.h:49:50: error: no member named 'pow' in namespace 'std' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EMFwdTrack.h:49:71: error: no member named 'pow' in namespace 'std' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EMFwdTrack.h:50:39: error: no member named 'cosh' in namespace 'std' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EMFwdTrack.h:51:40: error: no member named 'cos' in namespace 'std' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EMFwdTrack.h:52:40: error: no member named 'sin' in namespace 'std' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EMFwdTrack.h:53:40: error: no member named 'sinh' in namespace 'std' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EMFwdTrack.h:65:3: error: unknown type name 'int8_t' [clang-diagnostic-error]
```

#### `PWGEM/Dilepton/Utils/EventHistograms.h`

```text
PWGEM/Dilepton/Utils/EventHistograms.h:157:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:160:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:163:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:166:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:169:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:172:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:175:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:178:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:187:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:190:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:193:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:196:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:199:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:202:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:205:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:208:40: error: no member named 'evsel' in namespace 'o2::aod' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:253:122: error: use of undeclared identifier 'RecoDecay' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:254:122: error: use of undeclared identifier 'RecoDecay' [clang-diagnostic-error]
PWGEM/Dilepton/Utils/EventHistograms.h:255:122: error: use of undeclared identifier 'RecoDecay' [clang-diagnostic-error]
```

#### `PWGEM/PhotonMeson/DataModel/mesonTables.h`

```text
PWGEM/PhotonMeson/DataModel/mesonTables.h:23:1: error: declaration of variable 'index_targets' with deduced type 'const auto' requires an initializer [clang-diagnostic-error]
PWGEM/PhotonMeson/DataModel/mesonTables.h:23:1: error: unknown type name 'binding_t'; did you mean 'CollisionId::binding_t'? [clang-diagnostic-error]
PWGEM/PhotonMeson/DataModel/mesonTables.h:24:31: error: unknown type name 'SkimEMCClusters' [clang-diagnostic-error]
PWGEM/PhotonMeson/DataModel/mesonTables.h:24:31: error: use of undeclared identifier 'SkimEMCClusters' [clang-diagnostic-error]
PWGEM/PhotonMeson/DataModel/mesonTables.h:26:1: error: declaration of variable 'index_targets' with deduced type 'const auto' requires an initializer [clang-diagnostic-error]
PWGEM/PhotonMeson/DataModel/mesonTables.h:26:1: error: unknown type name 'binding_t'; did you mean 'CollisionId::binding_t'? [clang-diagnostic-error]
PWGEM/PhotonMeson/DataModel/mesonTables.h:27:31: error: unknown type name 'SkimEMCClusters' [clang-diagnostic-error]
PWGEM/PhotonMeson/DataModel/mesonTables.h:27:31: error: use of undeclared identifier 'SkimEMCClusters' [clang-diagnostic-error]
```

#### `PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx`

```text
PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx:238:27: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx:241:27: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx:244:27: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx:254:27: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/TableProducer/skimmerDalitzEE.cxx:257:92: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx`

```text
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:346:13: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:346:36: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:346:62: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:346:85: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:422:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:426:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/PhotonMeson/Tasks/CheckMCV0.cxx:430:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGEM/PhotonMeson/Tasks/MaterialBudget.cxx`

```text
PWGEM/PhotonMeson/Tasks/MaterialBudget.cxx:1280:7: warning: Value stored to 'isFirst' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGEM/PhotonMeson/Utils/HNMUtilities.h`

```text
PWGEM/PhotonMeson/Utils/HNMUtilities.h:72:5: warning: 1 uninitialized field at the end of the constructor call [clang-analyzer-optin.cplusplus.UninitializedObject]
PWGEM/PhotonMeson/Utils/HNMUtilities.h:72:5: warning: 1 uninitialized field at the end of the constructor call [clang-analyzer-optin.cplusplus.UninitializedObject]
PWGEM/PhotonMeson/Utils/HNMUtilities.h:72:5: warning: 1 uninitialized field at the end of the constructor call [clang-analyzer-optin.cplusplus.UninitializedObject]
```

#### `PWGEM/PhotonMeson/Utils/PairUtilities.h`

```text
PWGEM/PhotonMeson/Utils/PairUtilities.h:64:70: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGEM/Tasks/phosAlign.cxx`

```text
PWGEM/Tasks/phosAlign.cxx:367:51: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGEM/Tasks/phosNbar.cxx`

```text
PWGEM/Tasks/phosNbar.cxx:260:19: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGEM/Tasks/phosNbar.cxx:277:19: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

### PWGHF

#### `PWGHF/HFC/Macros/DhCorrelationExtraction.cxx`

```text
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:216:17: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:217:17: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:218:23: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:219:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:220:18: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:221:24: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:223:19: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGHF/HFC/Macros/DhCorrelationExtraction.cxx:224:20: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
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
PWGHF/HFC/Macros/FitCorrel.C:268:12: warning: Value stored to 'fFit' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGHF/HFC/Macros/FitCorrel.C:268:12: warning: unused variable 'fFit' [clang-diagnostic-unused-variable]
PWGHF/HFC/Macros/FitCorrel.C:274:14: warning: Value stored to 'tpT' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGHF/HFC/Macros/FitCorrel.C:274:14: warning: unused variable 'tpT' [clang-diagnostic-unused-variable]
```

#### `PWGHF/HFC/Tasks/taskFlow.cxx`

```text
PWGHF/HFC/Tasks/taskFlow.cxx:1110:15: warning: Variable 'rad' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGHF/Macros/computeFonllPlusPythiaPredictions.C`

```text
PWGHF/Macros/computeFonllPlusPythiaPredictions.C:31:10: error: 'Pythia8/Pythia.h' file not found [clang-diagnostic-error]
```

#### `PWGHF/TableProducer/mcPidTof.cxx`

```text
PWGHF/TableProducer/mcPidTof.cxx:606:11: warning: Value stored to 'weight' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGHF/Tasks/taskSelOptimisation.cxx`

```text
PWGHF/Tasks/taskSelOptimisation.cxx:292:53: warning: comparison of integers of different signs: 'int' and 'unsigned long long' [clang-diagnostic-sign-compare]
PWGHF/Tasks/taskSelOptimisation.cxx:348:53: warning: comparison of integers of different signs: 'int' and 'unsigned long long' [clang-diagnostic-sign-compare]
```

### PWGJE

#### `PWGJE/Core/JetDerivedDataUtilities.h`

```text
PWGJE/Core/JetDerivedDataUtilities.h:651:10: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGJE/Tasks/fullJetSpectra.cxx`

```text
PWGJE/Tasks/fullJetSpectra.cxx:1230:7: warning: Value stored to 'eventAccepted' is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/fullJetSpectra.cxx:1234:7: warning: Value stored to 'eventAccepted' is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/fullJetSpectra.cxx:1239:7: warning: Value stored to 'eventAccepted' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGJE/Tasks/jetChargedV2.cxx`

```text
PWGJE/Tasks/jetChargedV2.cxx:1857:11: warning: Value stored to 'leadingJetPt' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGJE/Tasks/jetFinderQA.cxx`

```text
PWGJE/Tasks/jetFinderQA.cxx:1076:13: warning: Variable 'pt' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetFinderQA.cxx:1082:13: warning: Variable 'pt' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetFinderQA.cxx:1088:13: warning: Variable 'pt' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGJE/Tasks/jetHadronRecoil.cxx`

```text
PWGJE/Tasks/jetHadronRecoil.cxx:284:9: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:336:11: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:340:11: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:426:9: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:478:11: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
PWGJE/Tasks/jetHadronRecoil.cxx:482:11: warning: Variable 'shift' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGJE/Tasks/jetTaggerHFQA.cxx`

```text
PWGJE/Tasks/jetTaggerHFQA.cxx:729:33: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:729:74: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:729:114: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:729:158: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:730:32: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:730:72: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:730:111: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:730:154: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:731:34: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:731:76: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:731:117: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
PWGJE/Tasks/jetTaggerHFQA.cxx:731:162: warning: variable length arrays in C++ are a Clang extension [clang-diagnostic-vla-cxx-extension]
```

#### `PWGJE/Tasks/statPromptPhoton.cxx`

```text
PWGJE/Tasks/statPromptPhoton.cxx:467:24: warning: using floating point absolute value function 'fabs' when argument is of integer type [clang-diagnostic-absolute-value]
PWGJE/Tasks/statPromptPhoton.cxx:874:26: warning: using floating point absolute value function 'fabs' when argument is of integer type [clang-diagnostic-absolute-value]
```

#### `PWGJE/Tasks/v0QA.cxx`

```text
PWGJE/Tasks/v0QA.cxx:1603:11: warning: Value stored to 'pdg' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/v0QA.cxx:1640:13: warning: Value stored to 'pdg' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGJE/Tasks/v0QA.cxx:1685:17: warning: Value stored to 'pdg' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
```

### PWGLF

#### `PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:220:30: warning: Address of stack memory associated with temporary object of type 'TString' returned to caller [clang-analyzer-core.StackAddressEscape]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:221:33: warning: Address of stack memory associated with temporary object of type 'TString' returned to caller [clang-analyzer-core.StackAddressEscape]
```

#### `PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx`

```text
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:247:11: warning: Value stored to 'weight' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautracksconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautracksconverter.cxx:56:7: error: no matching function for call to object of type 'Produces<aod::DauTrackTOFPIDs>' (aka 'Produces<Table<Hash<"DauTrackTOFPIDs_001"_h>, Hash<"DAUTRACKTOFPID/1"_h>, o2::aod::Hash<"AOD"_h>>>') [clang-diagnostic-error]
```

#### `PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx`

```text
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:376:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx`

```text
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:349:15: warning: Value stored to 'pdgbin' is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:469:15: warning: Value stored to 'pdgbin' is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:555:13: warning: Value stored to 'pdgbin' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/Tasks/Nuspex/QAHistTask.cxx`

```text
PWGLF/Tasks/Nuspex/QAHistTask.cxx:735:11: warning: Value stored to 'pdgbin' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:230:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:336:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx`

```text
PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx:66:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx`

```text
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:637:11: warning: Value stored to 'decayType' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx:53:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/QC/kfStrangenessStudy.cxx`

```text
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:646:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:723:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx`

```text
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:125:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:128:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:131:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:134:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:137:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/QC/straRecoStudy.cxx`

```text
PWGLF/Tasks/QC/straRecoStudy.cxx:479:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/QC/straRecoStudy.cxx:566:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/QC/straRecoStudy.cxx:611:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/QC/straRecoStudy.cxx:717:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Resonances/deltaanalysis.cxx`

```text
PWGLF/Tasks/Resonances/deltaanalysis.cxx:333:17: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:385:17: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:536:17: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Resonances/k1analysis.cxx`

```text
PWGLF/Tasks/Resonances/k1analysis.cxx:662:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Resonances/k892SpherocityAnalysis.cxx`

```text
PWGLF/Tasks/Resonances/k892SpherocityAnalysis.cxx:471:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Resonances/kstar892analysis.cxx`

```text
PWGLF/Tasks/Resonances/kstar892analysis.cxx:587:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:735:43: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:748:43: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:761:43: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:774:43: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:791:41: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Resonances/lambda1520SpherocityAnalysis.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520SpherocityAnalysis.cxx:613:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx:590:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Resonances/phianalysis.cxx`

```text
PWGLF/Tasks/Resonances/phianalysis.cxx:241:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Resonances/phianalysis.cxx:307:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Resonances/rhoanalysis.cxx`

```text
PWGLF/Tasks/Resonances/rhoanalysis.cxx:304:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Resonances/rhoanalysis.cxx:308:13: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Strangeness/cascpolsp.cxx`

```text
PWGLF/Tasks/Strangeness/cascpolsp.cxx:441:11: warning: Value stored to 'tagb' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:576:5: warning: Variable 'r' with floating point type 'double' should not be used as a loop counter [clang-analyzer-security.FloatLoopCounter]
```

#### `PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx`

```text
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:221:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:356:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:497:33: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Tasks/Strangeness/lambdapolsp.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1139:13: warning: Value stored to 'tagb' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:1459:11: warning: Value stored to 'tagb' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx`

```text
PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx:341:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx:441:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Utils/inelGt.h`

```text
PWGLF/Utils/inelGt.h:118:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Utils/inelGt.h:118:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Utils/inelGt.h:118:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGLF/Utils/inelGt.h:118:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGLF/Utils/mcParticle.h`

```text
PWGLF/Utils/mcParticle.h:85:53: error: constexpr variable cannot have non-literal type 'const std::array<ID, PIDCountsUntilAl>' (aka 'const array<short, PIDCountsUntilAl>') [clang-diagnostic-error]
PWGLF/Utils/mcParticle.h:85:53: error: implicit instantiation of undefined template 'std::array<short, 9>' [clang-diagnostic-error]
PWGLF/Utils/mcParticle.h:86:46: error: constexpr variable cannot have non-literal type 'const std::array<ID, PIDCounts>' (aka 'const array<short, PIDCounts>') [clang-diagnostic-error]
PWGLF/Utils/mcParticle.h:86:46: error: implicit instantiation of undefined template 'std::array<short, 19>' [clang-diagnostic-error]
PWGLF/Utils/mcParticle.h:325:13: error: use of undeclared identifier 'debug' [clang-diagnostic-error]
```

#### `PWGLF/Utils/nucleiUtils.h`

```text
PWGLF/Utils/nucleiUtils.h:135:10: error: use of undeclared identifier 'PDG_t' [clang-diagnostic-error]
PWGLF/Utils/nucleiUtils.h:227:44: error: use of undeclared identifier 'PDG_t' [clang-diagnostic-error]
```

#### `PWGLF/Utils/pidTOFGeneric.h`

```text
PWGLF/Utils/pidTOFGeneric.h:441:61: error: no member named 'BCsWithTimestamps' in namespace 'o2::aod' [clang-diagnostic-error]
PWGLF/Utils/pidTOFGeneric.h:442:63: error: no member named 'BCsWithTimestamps' in namespace 'o2::aod' [clang-diagnostic-error]
PWGLF/Utils/pidTOFGeneric.h:447:66: error: no member named 'BCsWithTimestamps' in namespace 'o2::aod' [clang-diagnostic-error]
PWGLF/Utils/pidTOFGeneric.h:448:68: error: no member named 'BCsWithTimestamps' in namespace 'o2::aod' [clang-diagnostic-error]
```

#### `PWGLF/Utils/strangenessMasks.h`

```text
PWGLF/Utils/strangenessMasks.h:130:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:131:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:133:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:134:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:136:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:137:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:139:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:140:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:141:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:142:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:143:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:144:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:145:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:147:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:148:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:149:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:151:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:152:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
PWGLF/Utils/strangenessMasks.h:154:1: error: use of undeclared identifier 'std' [clang-diagnostic-error]
```

#### `PWGLF/Utils/v0SelectionBits.h`

```text
PWGLF/Utils/v0SelectionBits.h:18:18: error: unknown type name 'uint64_t' [clang-diagnostic-error]
PWGLF/Utils/v0SelectionBits.h:18:18: error: unknown type name 'uint64_t' [clang-diagnostic-error]
```

#### `PWGLF/Utils/v0SelectionTools.h`

```text
PWGLF/Utils/v0SelectionTools.h:112:42: error: no member named 'aod' in namespace 'o2' [clang-diagnostic-error]
PWGLF/Utils/v0SelectionTools.h:114:42: error: no member named 'aod' in namespace 'o2' [clang-diagnostic-error]
```

### PWGMM

#### `PWGMM/Lumi/Tasks/lumiStability.cxx`

```text
PWGMM/Lumi/Tasks/lumiStability.cxx:240:7: warning: Value stored to 'nOrbitsPerTF' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:242:7: warning: Value stored to 'nOrbitsPerTF' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:403:9: warning: Value stored to 'deltaIndex' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:404:9: warning: Value stored to 'deltaBC' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:568:11: warning: Value stored to 'deltaIndex' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:569:11: warning: Value stored to 'deltaBC' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:715:9: warning: Value stored to 'deltaIndex' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Lumi/Tasks/lumiStability.cxx:716:9: warning: Value stored to 'deltaBC' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGMM/Lumi/macros/merger.C`

```text
PWGMM/Lumi/macros/merger.C:18:3: error: unknown type name 'TFile' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:18:20: error: unknown type name 'TFile' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:19:3: error: unknown type name 'TTree' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:21:3: error: unknown type name 'TFile' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:21:21: error: unknown type name 'TFile' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:22:3: error: unknown type name 'TTree' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:22:20: error: unknown type name 'TTree' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:24:3: error: unknown type name 'TList' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:25:3: error: unknown type name 'TIter' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:27:3: error: unknown type name 'ULong64_t' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:49:10: error: use of undeclared identifier 'TDirectoryFile' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:49:26: error: use of undeclared identifier 'dir' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:49:33: error: use of undeclared identifier 'TDirectoryFile' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:49:48: error: expected expression [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:50:13: error: use of undeclared identifier 'TTree' [clang-diagnostic-error]
PWGMM/Lumi/macros/merger.C:50:19: error: expected expression [clang-diagnostic-error]
```

#### `PWGMM/Lumi/macros/non_fac.C`

```text
PWGMM/Lumi/macros/non_fac.C:15:1: error: unknown type name 'TFile' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:15:18: error: unknown type name 'TFile' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:16:1: error: unknown type name 'TTree' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:18:1: error: unknown type name 'ULong64_t' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:33:11: error: unknown type name 'Int_t' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:33:24: error: unknown type name 'Double_t' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:33:39: error: unknown type name 'Double_t' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:33:52: error: unknown type name 'Double_t' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:33:67: error: unknown type name 'Int_t' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:35:3: error: unknown type name 'TMatrixD' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:38:10: error: use of undeclared identifier 'TTree' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:38:16: error: expected expression [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:75:5: error: unknown type name 'Double_t' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:77:5: error: unknown type name 'Double_t' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:77:20: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:77:31: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:77:44: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:78:12: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
PWGMM/Lumi/macros/non_fac.C:79:12: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
```

#### `PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx`

```text
PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx:263:7: warning: Value stored to 'dcaInfo' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx:349:7: warning: Value stored to 'dcaInfo' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGMM/Mult/Tasks/dndeta-hi.cxx`

```text
PWGMM/Mult/Tasks/dndeta-hi.cxx:829:11: warning: Value stored to 'cent' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/Tasks/dndeta-hi.cxx:832:11: warning: Value stored to 'cent' is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/Tasks/dndeta-hi.cxx:842:14: warning: Value stored to 'pTrack' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/Tasks/dndeta-hi.cxx:843:14: warning: Value stored to 'nTrack' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
PWGMM/Mult/Tasks/dndeta-hi.cxx:847:13: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGMM/Mult/Tasks/dndeta-hi.cxx:848:13: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGMM/Mult/Tasks/flattenicty-chrg.cxx`

```text
PWGMM/Mult/Tasks/flattenicty-chrg.cxx:357:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGMM/Mult/Tasks/flattenicty-chrg.cxx:357:29: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGMM/Mult/Tasks/vertexing-fwd.cxx`

```text
PWGMM/Mult/Tasks/vertexing-fwd.cxx:142:7: warning: Value stored to 'dcaXY' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGMM/UE/Tasks/dedx_analysys.cxx`

```text
PWGMM/UE/Tasks/dedx_analysys.cxx:333:7: warning: Value stored to 'centrality' is never read [clang-analyzer-deadcode.DeadStores]
```

### PWGUD

#### `PWGUD/Core/DGPIDSelector.cxx`

```text
PWGUD/Core/DGPIDSelector.cxx:515:44: warning: Division by zero [clang-analyzer-core.DivideZero]
```

#### `PWGUD/Core/DGPIDSelector.h`

```text
PWGUD/Core/DGPIDSelector.h:345:26: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGUD/Core/DGPIDSelector.h:345:26: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGUD/Core/DGPIDSelector.h:345:70: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGUD/Core/DGPIDSelector.h:348:25: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGUD/Core/DGPIDSelector.h:348:67: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
PWGUD/Core/DGPIDSelector.h:345:26: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `PWGUD/Core/SGSelector.h`

```text
PWGUD/Core/SGSelector.h:128:5: warning: Address of stack memory associated with local variable 'newbc' is still referred to by the stack variable 'sgSelectionResult' upon returning to the caller.  This will be a dangling reference [clang-analyzer-core.StackAddressEscape]
PWGUD/Core/SGSelector.h:128:5: warning: Address of stack memory associated with local variable 'newbc' is still referred to by the stack variable 'sgSelectionResult' upon returning to the caller.  This will be a dangling reference [clang-analyzer-core.StackAddressEscape]
PWGUD/Core/SGSelector.h:128:5: warning: Address of stack memory associated with local variable 'newbc' is still referred to by the stack variable 'sgSelectionResult' upon returning to the caller.  This will be a dangling reference [clang-analyzer-core.StackAddressEscape]
PWGUD/Core/SGSelector.h:128:5: warning: Address of stack memory associated with local variable 'newbc' is still referred to by the stack variable 'isSGEvent' upon returning to the caller.  This will be a dangling reference [clang-analyzer-core.StackAddressEscape]
PWGUD/Core/SGSelector.h:128:5: warning: Address of stack memory associated with local variable 'newbc' is still referred to by the stack variable 'sgSelectionResult' upon returning to the caller.  This will be a dangling reference [clang-analyzer-core.StackAddressEscape]
PWGUD/Core/SGSelector.h:128:5: warning: Address of stack memory associated with local variable 'newbc' is still referred to by the stack variable 'selectorResult' upon returning to the caller.  This will be a dangling reference [clang-analyzer-core.StackAddressEscape]
PWGUD/Core/SGSelector.h:128:5: warning: Address of stack memory associated with local variable 'newbc' is still referred to by the stack variable 'isSGEvent' upon returning to the caller.  This will be a dangling reference [clang-analyzer-core.StackAddressEscape]
```

#### `PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h`

```text
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:74:20: error: unknown type name 'TLorentzVector' [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:74:41: error: unknown type name 'TLorentzVector' [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:74:62: error: unknown type name 'TLorentzVector' [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:76:3: error: unknown type name 'TLorentzVector' [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:77:3: error: unknown type name 'TLorentzVector' [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:82:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:86:3: error: unknown type name 'TLorentzVector' [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:87:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:94:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:95:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:96:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:97:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:99:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:100:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:101:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:102:3: error: unknown type name 'Float_t'; did you mean 'float_t'? [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:104:3: error: unknown type name 'TLorentzVector' [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:104:24: error: use of undeclared identifier 'TVector3' [clang-diagnostic-error]
PWGUD/Core/UPCJpsiCentralBarrelCorrHelper.h:105:3: error: unknown type name 'TLorentzVector' [clang-diagnostic-error]
```

#### `PWGUD/DataModel/UDIndex.h`

```text
PWGUD/DataModel/UDIndex.h:27:1: error: declaration of variable 'index_targets' with deduced type 'const auto' requires an initializer [clang-diagnostic-error]
PWGUD/DataModel/UDIndex.h:27:1: error: unknown type name 'UDTracks' [clang-diagnostic-error]
PWGUD/DataModel/UDIndex.h:27:1: error: unknown type name 'binding_t' [clang-diagnostic-error]
PWGUD/DataModel/UDIndex.h:27:1: error: use of undeclared identifier 'UDTracks' [clang-diagnostic-error]
PWGUD/DataModel/UDIndex.h:27:1: error: use of undeclared identifier 'binding_t' [clang-diagnostic-error]
PWGUD/DataModel/UDIndex.h:28:1: error: declaration of variable 'index_targets' with deduced type 'const auto' requires an initializer [clang-diagnostic-error]
PWGUD/DataModel/UDIndex.h:28:1: error: unknown type name 'UDCollisions' [clang-diagnostic-error]
PWGUD/DataModel/UDIndex.h:28:1: error: unknown type name 'binding_t' [clang-diagnostic-error]
PWGUD/DataModel/UDIndex.h:28:1: error: use of undeclared identifier 'UDCollisions' [clang-diagnostic-error]
PWGUD/DataModel/UDIndex.h:28:1: error: use of undeclared identifier 'binding_t' [clang-diagnostic-error]
```

#### `PWGUD/TableProducer/UPCCandidateProducer.cxx`

```text
PWGUD/TableProducer/UPCCandidateProducer.cxx:763:9: warning: Value stored to 'curbc' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/TableProducer/tauEventTableProducer.cxx`

```text
PWGUD/TableProducer/tauEventTableProducer.cxx:519:11: warning: Value stored to 'problem' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/TableProducer/tauThreeProngEventTableProducer.cxx`

```text
PWGUD/TableProducer/tauThreeProngEventTableProducer.cxx:1274:11: warning: Value stored to 'problem' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/TableProducer/twoTracksEventTableProducer.cxx`

```text
PWGUD/TableProducer/twoTracksEventTableProducer.cxx:575:11: warning: Value stored to 'problem' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/diffQA.cxx`

```text
PWGUD/Tasks/diffQA.cxx:929:7: warning: Value stored to 'bc3' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusivePentaquark.cxx`

```text
PWGUD/Tasks/exclusivePentaquark.cxx:109:5: warning: Value stored to 'gapSide' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusivePhiLeptons.cxx`

```text
PWGUD/Tasks/exclusivePhiLeptons.cxx:251:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusivePhiLeptons.cxx:277:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusivePhiLeptons.cxx:303:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusivePhiLeptonsTrees.cxx`

```text
PWGUD/Tasks/exclusivePhiLeptonsTrees.cxx:229:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusivePhiLeptonsTrees.cxx:246:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusivePhiLeptonsTrees.cxx:263:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusiveTwoProtons.cxx`

```text
PWGUD/Tasks/exclusiveTwoProtons.cxx:274:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusiveTwoProtons.cxx:317:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/exclusiveTwoProtonsSG.cxx`

```text
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:301:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/exclusiveTwoProtonsSG.cxx:345:9: warning: Value stored to 'sigmaTotal' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/sgExclOmega.cxx`

```text
PWGUD/Tasks/sgExclOmega.cxx:115:5: warning: Value stored to 'gapSide' is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/sgSpectraAnalyzer.cxx`

```text
PWGUD/Tasks/sgSpectraAnalyzer.cxx:225:9: warning: Value stored to 'gapSide' during its initialization is never read [clang-analyzer-deadcode.DeadStores]
```

#### `PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx`

```text
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:618:9: warning: Value stored to 'nTracksCharged' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:618:26: warning: Although the value stored to 'sumPt' is used in the enclosing expression, the value is never actually read from 'sumPt' [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:678:9: warning: Value stored to 'nTracksCharged' is never read [clang-analyzer-deadcode.DeadStores]
PWGUD/Tasks/upcPhotonuclearAnalysisJMG.cxx:678:26: warning: Although the value stored to 'sumPt' is used in the enclosing expression, the value is never actually read from 'sumPt' [clang-analyzer-deadcode.DeadStores]
```

### Tools

#### `Tools/KFparticle/KFUtilities.h`

```text
Tools/KFparticle/KFUtilities.h:35:10: error: 'KFPTrack.h' file not found [clang-diagnostic-error]
Tools/KFparticle/KFUtilities.h:35:10: error: 'KFPTrack.h' file not found [clang-diagnostic-error]
Tools/KFparticle/KFUtilities.h:35:10: error: 'KFPTrack.h' file not found [clang-diagnostic-error]
```

#### `Tools/KFparticle/qaKFParticle.cxx`

```text
Tools/KFparticle/qaKFParticle.cxx:465:65: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticle.cxx:467:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticle.cxx:469:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticle.cxx:473:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticle.cxx:484:65: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticle.cxx:486:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticle.cxx:488:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticle.cxx:492:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `Tools/KFparticle/qaKFParticleLc.cxx`

```text
Tools/KFparticle/qaKFParticleLc.cxx:361:65: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:363:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:365:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:369:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:380:65: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:382:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:384:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:388:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:399:65: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:401:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:403:90: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tools/KFparticle/qaKFParticleLc.cxx:407:15: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `Tools/ML/model.h`

```text
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
Tools/ML/model.h:25:10: error: 'onnxruntime_cxx_api.h' file not found [clang-diagnostic-error]
```

#### `Tools/PIDML/pidOnnxModel.h`

```text
Tools/PIDML/pidOnnxModel.h:65:6: warning: function 'readJsonFile' is not needed and will not be emitted [clang-diagnostic-unneeded-internal-declaration]
```

### Tutorials

#### `Tutorials/PWGEM/Cocktail/plotLFCocktail.C`

```text
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:13:1: error: unknown type name 'TH1F' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:14:1: error: unknown type name 'TH1F' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:15:1: error: unknown type name 'TString' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:17:1: error: unknown type name 'TString' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:27:17: error: unknown type name 'TFile' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:27:30: error: unknown type name 'TH1F' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:27:45: error: unknown type name 'TString' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:31:17: error: use of undeclared identifier 'TH1F' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:31:22: error: expected expression [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:39:21: error: unknown type name 'TString' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:39:29: error: cannot initialize a parameter of type 'int' with an lvalue of type 'const char[21]' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:42:3: error: unknown type name 'TFile' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:42:17: error: use of undeclared identifier 'TFile' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:44:3: error: unknown type name 'TH1I' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:45:6: error: use of undeclared identifier 'TH1I' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:45:11: error: expected expression [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:51:21: error: unknown type name 'TCanvas' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:60:3: error: use of undeclared identifier 'gPad' [clang-diagnostic-error]
Tutorials/PWGEM/Cocktail/plotLFCocktail.C:65:3: error: use of undeclared identifier 'gPad' [clang-diagnostic-error]
```

#### `Tutorials/PWGLF/Resonance/resonances_step4.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step4.cxx:85:11: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `Tutorials/PWGUD/UDTutorial_03a.cxx`

```text
Tutorials/PWGUD/UDTutorial_03a.cxx:93:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tutorials/PWGUD/UDTutorial_03a.cxx:206:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tutorials/PWGUD/UDTutorial_03a.cxx:211:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tutorials/PWGUD/UDTutorial_03a.cxx:216:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `Tutorials/PWGUD/UDTutorial_03b.cxx`

```text
Tutorials/PWGUD/UDTutorial_03b.cxx:105:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tutorials/PWGUD/UDTutorial_03b.cxx:235:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tutorials/PWGUD/UDTutorial_03b.cxx:240:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tutorials/PWGUD/UDTutorial_03b.cxx:245:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `Tutorials/PWGUD/UDTutorial_04.cxx`

```text
Tutorials/PWGUD/UDTutorial_04.cxx:103:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tutorials/PWGUD/UDTutorial_04.cxx:233:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tutorials/PWGUD/UDTutorial_04.cxx:238:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
Tutorials/PWGUD/UDTutorial_04.cxx:243:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `Tutorials/Skimming/DataModel/JEDerived.h`

```text
Tutorials/Skimming/DataModel/JEDerived.h:29:74: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
Tutorials/Skimming/DataModel/JEDerived.h:30:74: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
Tutorials/Skimming/DataModel/JEDerived.h:31:74: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
Tutorials/Skimming/DataModel/JEDerived.h:32:72: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
Tutorials/Skimming/DataModel/JEDerived.h:56:74: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
Tutorials/Skimming/DataModel/JEDerived.h:57:74: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
Tutorials/Skimming/DataModel/JEDerived.h:58:74: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
Tutorials/Skimming/DataModel/JEDerived.h:59:72: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
```

#### `Tutorials/Skimming/DataModel/LFDerived.h`

```text
Tutorials/Skimming/DataModel/LFDerived.h:31:72: error: use of undeclared identifier 'TMath' [clang-diagnostic-error]
```

#### `Tutorials/Skimming/spectraTPCAnalyser.cxx`

```text
Tutorials/Skimming/spectraTPCAnalyser.cxx:59:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```

#### `Tutorials/Skimming/spectraTPCReference.cxx`

```text
Tutorials/Skimming/spectraTPCReference.cxx:62:9: warning: using integer absolute value function 'abs' when argument is of floating point type [clang-diagnostic-absolute-value]
```
