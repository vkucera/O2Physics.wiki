# Report from Include analyser

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `ambiguous`                | 1 |
| `explicit-relative-path`   | 11 |
| `incomplete-absolute-path` | 157 |
| `incomplete-relative-path` | 7 |
| `unused`                   | 1 |
| `wrong-format-external`    | 4328 |
| `wrong-format-local`       | 41 |
| total                      | 4546 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`ALICE3`](#alice3)                 | 12 | 0.593 |
| [`Common`](#common)                 | 104 | 2.49 |
| [`DPG`](#dpg)                       | 7 | 0.22 |
| [`EventFiltering`](#eventfiltering) | 11 | 0.646 |
| [`PWGCF`](#pwgcf)                   | 1586 | 8.68 |
| [`PWGDQ`](#pwgdq)                   | 14 | 0.235 |
| [`PWGEM`](#pwgem)                   | 9 | 0.122 |
| [`PWGHF`](#pwghf)                   | 3 | 0.0265 |
| [`PWGJE`](#pwgje)                   | 23 | 0.337 |
| [`PWGLF`](#pwglf)                   | 2375 | 11.9 |
| [`PWGMM`](#pwgmm)                   | 14 | 0.739 |
| [`Tutorials`](#tutorials)           | 388 | 37.9 |
| total                               | 4546 | 5.13 |

## Issues

### ALICE3

#### `ALICE3/Core/DelphesO2LutWriter.cxx`

```text
ALICE3/Core/DelphesO2LutWriter.cxx:53: Wrong include format for external header fwdRes.C [wrong-format-external]
```

#### `ALICE3/Core/TOFResoALICE3.cxx`

```text
ALICE3/Core/TOFResoALICE3.cxx:21: Incomplete absolute path PID/ParamBase.h to Common/Core/PID/ParamBase.h [incomplete-absolute-path]
ALICE3/Core/TOFResoALICE3.cxx:21: Wrong include format for project header PID/ParamBase.h [wrong-format-local]
```

#### `ALICE3/Core/TOFResoALICE3.h`

```text
ALICE3/Core/TOFResoALICE3.h:22: Incomplete absolute path PID/ParamBase.h to Common/Core/PID/ParamBase.h [incomplete-absolute-path]
ALICE3/Core/TOFResoALICE3.h:22: Wrong include format for project header PID/ParamBase.h [wrong-format-local]
```

#### `ALICE3/Macros/drawFastTracker.C`

```text
ALICE3/Macros/drawFastTracker.C:12: Incomplete absolute path FastTracker.h to ALICE3/Core/FastTracker.h [incomplete-absolute-path]
ALICE3/Macros/drawFastTracker.C:13: Incomplete absolute path TrackUtilities.h to ALICE3/Core/TrackUtilities.h [incomplete-absolute-path]
```

#### `ALICE3/TableProducer/OTF/onTheFlyDetectorGeometryProvider.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyDetectorGeometryProvider.cxx:19: Incomplete absolute path GeometryContainer.h to ALICE3/Core/GeometryContainer.h [incomplete-absolute-path]
```

#### `ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyRichPid.cxx:33: Incomplete absolute path GeometryContainer.h to ALICE3/Core/GeometryContainer.h [incomplete-absolute-path]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTofPid.cxx:27: Incomplete absolute path GeometryContainer.h to ALICE3/Core/GeometryContainer.h [incomplete-absolute-path]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTracker.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTracker.cxx:26: Incomplete absolute path GeometryContainer.h to ALICE3/Core/GeometryContainer.h [incomplete-absolute-path]
```

#### `ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:23: Incomplete absolute path GeometryContainer.h to ALICE3/Core/GeometryContainer.h [incomplete-absolute-path]
```

### Common

#### `Common/CCDB/macros/ctpRateF.C`

```text
Common/CCDB/macros/ctpRateF.C:15: Wrong include format for external header CommonConstants/LHCConstants.h [wrong-format-external]
Common/CCDB/macros/ctpRateF.C:16: Wrong include format for external header DataFormatsCTP/Configuration.h [wrong-format-external]
Common/CCDB/macros/ctpRateF.C:17: Wrong include format for external header DataFormatsCTP/Scalers.h [wrong-format-external]
Common/CCDB/macros/ctpRateF.C:18: Wrong include format for external header DataFormatsParameters/GRPLHCIFData.h [wrong-format-external]
Common/CCDB/macros/ctpRateF.C:19: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
```

#### `Common/CCDB/macros/upload_event_selection_params.C`

```text
Common/CCDB/macros/upload_event_selection_params.C:12: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
Common/CCDB/macros/upload_event_selection_params.C:13: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Common/CCDB/macros/upload_event_selection_params.C:14: Wrong include format for external header TString.h [wrong-format-external]
Common/CCDB/macros/upload_event_selection_params.C:17: Incomplete relative path EventSelectionParams.h to Common/CCDB/EventSelectionParams.h [incomplete-relative-path]
```

#### `Common/CCDB/macros/upload_event_selection_params_run3.C`

```text
Common/CCDB/macros/upload_event_selection_params_run3.C:12: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
Common/CCDB/macros/upload_event_selection_params_run3.C:13: Wrong include format for external header TString.h [wrong-format-external]
Common/CCDB/macros/upload_event_selection_params_run3.C:16: Incomplete relative path EventSelectionParams.h to Common/CCDB/EventSelectionParams.h [incomplete-relative-path]
```

#### `Common/CCDB/macros/upload_trigger_aliases.C`

```text
Common/CCDB/macros/upload_trigger_aliases.C:12: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
Common/CCDB/macros/upload_trigger_aliases.C:13: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Common/CCDB/macros/upload_trigger_aliases.C:14: Wrong include format for external header TObjArray.h [wrong-format-external]
Common/CCDB/macros/upload_trigger_aliases.C:15: Incomplete relative path TriggerAliases.h to Common/CCDB/TriggerAliases.h [incomplete-relative-path]
Common/CCDB/macros/upload_trigger_aliases.C:16: Wrong include format for external header TTree.h [wrong-format-external]
Common/CCDB/macros/upload_trigger_aliases.C:17: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Common/CCDB/macros/upload_trigger_aliases_run3.C`

```text
Common/CCDB/macros/upload_trigger_aliases_run3.C:12: Wrong include format for external header DataFormatsCTP/Configuration.h [wrong-format-external]
Common/CCDB/macros/upload_trigger_aliases_run3.C:13: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
Common/CCDB/macros/upload_trigger_aliases_run3.C:14: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Common/CCDB/macros/upload_trigger_aliases_run3.C:15: Wrong include format for external header TObjArray.h [wrong-format-external]
Common/CCDB/macros/upload_trigger_aliases_run3.C:16: Incomplete relative path TriggerAliases.h to Common/CCDB/TriggerAliases.h [incomplete-relative-path]
Common/CCDB/macros/upload_trigger_aliases_run3.C:17: Wrong include format for external header TTree.h [wrong-format-external]
Common/CCDB/macros/upload_trigger_aliases_run3.C:18: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Common/Core/FFitWeights.cxx`

```text
Common/Core/FFitWeights.cxx:19: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `Common/Core/PID/PIDTOFParamService.h`

```text
Common/Core/PID/PIDTOFParamService.h:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Common/Core/PID/PIDTOFParamService.h:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
Common/Core/PID/PIDTOFParamService.h:29: Wrong include format for external header DataFormatsTOF/ParameterContainers.h [wrong-format-external]
Common/Core/PID/PIDTOFParamService.h:30: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
Common/Core/PID/PIDTOFParamService.h:31: Wrong include format for external header Framework/PID.h [wrong-format-external]
Common/Core/PID/PIDTOFParamService.h:32: Wrong include format for external header Framework/Plugins.h [wrong-format-external]
Common/Core/PID/PIDTOFParamService.h:33: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `Common/Core/PID/ParamBase.cxx`

```text
Common/Core/PID/ParamBase.cxx:21: Incomplete relative path PID/ParamBase.h to Common/Core/PID/ParamBase.h [incomplete-relative-path]
Common/Core/PID/ParamBase.cxx:21: Wrong include format for project header PID/ParamBase.h [wrong-format-local]
```

#### `Common/Core/fwdtrackUtilities.h`

```text
Common/Core/fwdtrackUtilities.h:21: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
Common/Core/fwdtrackUtilities.h:22: Wrong include format for external header Field/MagneticField.h [wrong-format-external]
Common/Core/fwdtrackUtilities.h:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Common/Core/fwdtrackUtilities.h:24: Wrong include format for external header GlobalTracking/MatchGlobalFwd.h [wrong-format-external]
Common/Core/fwdtrackUtilities.h:25: Wrong include format for external header MCHTracking/TrackExtrap.h [wrong-format-external]
Common/Core/fwdtrackUtilities.h:26: Wrong include format for external header ReconstructionDataFormats/GlobalFwdTrack.h [wrong-format-external]
Common/Core/fwdtrackUtilities.h:27: Wrong include format for external header ReconstructionDataFormats/TrackFwd.h [wrong-format-external]
Common/Core/fwdtrackUtilities.h:29: Wrong include format for external header Math/MatrixRepresentationsStatic.h [wrong-format-external]
Common/Core/fwdtrackUtilities.h:30: Wrong include format for external header Math/SMatrix.h [wrong-format-external]
Common/Core/fwdtrackUtilities.h:31: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Common/Core/macros/testCollisionTypeHelper.C`

```text
Common/Core/macros/testCollisionTypeHelper.C:18: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Common/Core/macros/testCollisionTypeHelper.C:19: Wrong include format for external header DataFormatsParameters/GRPLHCIFData.h [wrong-format-external]
```

#### `Common/DataModel/ZDCLightIons.h`

```text
Common/DataModel/ZDCLightIons.h:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Common/DataModel/ZDCLightIons.h:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `Common/TableProducer/PID/pidTOF.cxx`

```text
Common/TableProducer/PID/pidTOF.cxx:34: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
Common/TableProducer/PID/pidTOF.cxx:34: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `Common/TableProducer/PID/pidTOFBase.cxx`

```text
Common/TableProducer/PID/pidTOFBase.cxx:38: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
Common/TableProducer/PID/pidTOFBase.cxx:38: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `Common/TableProducer/PID/pidTOFFull.cxx`

```text
Common/TableProducer/PID/pidTOFFull.cxx:34: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
Common/TableProducer/PID/pidTOFFull.cxx:34: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `Common/TableProducer/PID/pidTOFMerge.cxx`

```text
Common/TableProducer/PID/pidTOFMerge.cxx:45: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
Common/TableProducer/PID/pidTOFMerge.cxx:45: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `Common/TableProducer/PID/pidTOFbeta.cxx`

```text
Common/TableProducer/PID/pidTOFbeta.cxx:30: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
Common/TableProducer/PID/pidTOFbeta.cxx:30: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `Common/TableProducer/eseTableProducer.cxx`

```text
Common/TableProducer/eseTableProducer.cxx:17: Incomplete absolute path FFitWeights.h to Common/Core/FFitWeights.h [incomplete-absolute-path]
```

#### `Common/TableProducer/propagationService.cxx`

```text
Common/TableProducer/propagationService.cxx:34: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:35: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:36: Wrong include format for external header CommonConstants/GeomConstants.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:37: Wrong include format for external header CommonUtils/NameConf.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:38: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:39: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:40: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:41: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:42: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:43: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:44: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:45: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Common/TableProducer/propagationService.cxx:46: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
```

#### `Common/TableProducer/propagationServiceRun2.cxx`

```text
Common/TableProducer/propagationServiceRun2.cxx:34: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:35: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:36: Wrong include format for external header CommonConstants/GeomConstants.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:37: Wrong include format for external header CommonUtils/NameConf.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:38: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:39: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:40: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:41: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:42: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:43: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:44: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:45: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Common/TableProducer/propagationServiceRun2.cxx:46: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
```

#### `Common/Tasks/centralityStudy.cxx`

```text
Common/Tasks/centralityStudy.cxx:16: Incomplete absolute path EventSelectionParams.h to Common/CCDB/EventSelectionParams.h [incomplete-absolute-path]
```

#### `Common/Tasks/orbitRangeTask.cxx`

```text
Common/Tasks/orbitRangeTask.cxx:14: Incomplete absolute path OrbitRange.h to Common/Core/OrbitRange.h [incomplete-absolute-path]
```

#### `Common/Tools/Multiplicity/macros/runGlauberFit.C`

```text
Common/Tools/Multiplicity/macros/runGlauberFit.C:16: Incomplete relative path multCalibrator.h to Common/Tools/Multiplicity/multCalibrator.h [incomplete-relative-path]
Common/Tools/Multiplicity/macros/runGlauberFit.C:17: Incomplete relative path multGlauberNBDFitter.h to Common/Tools/Multiplicity/multGlauberNBDFitter.h [incomplete-relative-path]
Common/Tools/Multiplicity/macros/runGlauberFit.C:19: Wrong include format for external header TCanvas.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:20: Wrong include format for external header TDirectory.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:21: Wrong include format for external header TF1.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:22: Wrong include format for external header TFile.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:23: Wrong include format for external header TGraph.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:24: Wrong include format for external header TH1F.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:25: Wrong include format for external header TH2F.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:26: Wrong include format for external header TLatex.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:27: Wrong include format for external header TLegend.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:28: Wrong include format for external header TLine.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:29: Wrong include format for external header TStopwatch.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:30: Wrong include format for external header TStyle.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:31: Wrong include format for external header TSystem.h [wrong-format-external]
Common/Tools/Multiplicity/macros/runGlauberFit.C:32: Wrong include format for external header TTree.h [wrong-format-external]
```

### DPG

#### `DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx`

```text
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:35: Incomplete absolute path PID/PIDTOFParamService.h to Common/Core/PID/PIDTOFParamService.h [incomplete-absolute-path]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFDynamic.cxx:35: Wrong include format for project header PID/PIDTOFParamService.h [wrong-format-local]
```

#### `DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFEvTime.cxx`

```text
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFEvTime.cxx:36: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
DPG/Tasks/AOTTrack/PID/TOF/qaPIDTOFEvTime.cxx:36: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `DPG/Tasks/AOTTrack/qaTrackSplitting.cxx`

```text
DPG/Tasks/AOTTrack/qaTrackSplitting.cxx:18: Ambiguous path TrackSelection.h [ambiguous]
```

#### `DPG/Tasks/TOF/tofOfflineCalib.cxx`

```text
DPG/Tasks/TOF/tofOfflineCalib.cxx:40: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
DPG/Tasks/TOF/tofOfflineCalib.cxx:40: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

### EventFiltering

#### `EventFiltering/PWGCF/CFFilterAll.cxx`

```text
EventFiltering/PWGCF/CFFilterAll.cxx:17: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGHF/H2fromLbFilter.cxx`

```text
EventFiltering/PWGHF/H2fromLbFilter.cxx:17: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGJE/fullJetFilter.cxx`

```text
EventFiltering/PWGJE/fullJetFilter.cxx:15: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGJE/jetFilter.cxx`

```text
EventFiltering/PWGJE/jetFilter.cxx:14: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGJE/jetHFFilter.cxx`

```text
EventFiltering/PWGJE/jetHFFilter.cxx:14: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGLF/filterdoublephi.cxx`

```text
EventFiltering/PWGLF/filterdoublephi.cxx:17: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGLF/filterf1proton.cxx`

```text
EventFiltering/PWGLF/filterf1proton.cxx:17: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGLF/nucleiFilter.cxx`

```text
EventFiltering/PWGLF/nucleiFilter.cxx:12: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGLF/strangenessFilter.cxx`

```text
EventFiltering/PWGLF/strangenessFilter.cxx:17: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGUD/diffractionBCFilter.cxx`

```text
EventFiltering/PWGUD/diffractionBCFilter.cxx:16: Explicit relative path ../filterTables.h [explicit-relative-path]
```

#### `EventFiltering/PWGUD/diffractionFilter.cxx`

```text
EventFiltering/PWGUD/diffractionFilter.cxx:16: Explicit relative path ../filterTables.h [explicit-relative-path]
```

### PWGCF

#### `PWGCF/Core/CorrelationContainer.cxx`

```text
PWGCF/Core/CorrelationContainer.cxx:18: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:19: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:20: Wrong include format for external header THnSparse.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:21: Wrong include format for external header TMath.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:22: Wrong include format for external header TList.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:23: Wrong include format for external header TCollection.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:24: Wrong include format for external header TH1D.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:25: Wrong include format for external header TH2D.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:26: Wrong include format for external header TH3D.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:27: Wrong include format for external header TCanvas.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:28: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:29: Wrong include format for external header THn.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:30: Wrong include format for external header Framework/HistogramSpec.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.cxx:31: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
```

#### `PWGCF/Core/CorrelationContainer.h`

```text
PWGCF/Core/CorrelationContainer.h:17: Wrong include format for external header TNamed.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.h:18: Wrong include format for external header TString.h [wrong-format-external]
PWGCF/Core/CorrelationContainer.h:19: Wrong include format for external header Framework/HistogramSpec.h [wrong-format-external]
```

#### `PWGCF/Core/PairCuts.h`

```text
PWGCF/Core/PairCuts.h:17: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGCF/Core/PairCuts.h:18: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Core/PairCuts.h:19: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
```

#### `PWGCF/DataModel/CorrelationsDerived.h`

```text
PWGCF/DataModel/CorrelationsDerived.h:16: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/DataModel/CorrelationsDerived.h:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGCF/DataModel/DptDptFiltered.h`

```text
PWGCF/DataModel/DptDptFiltered.h:14: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/DataModel/DptDptFiltered.h:15: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGCF/DataModel/FemtoDerived.h`

```text
PWGCF/DataModel/FemtoDerived.h:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/DataModel/FemtoDerived.h:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/DataModel/FemtoDerived.h:25: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGCF/DataModel/FemtoDerived.h:26: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/DataModel/FemtoDerived.h:27: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
```

#### `PWGCF/DataModel/SPTableZDC.h`

```text
PWGCF/DataModel/SPTableZDC.h:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:16: Wrong include format for external header TRandom.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:30: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:32: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/FactorialMomentsTask.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx:22: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx:26: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/MeanptFluctuations.cxx:30: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:19: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:22: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:26: Wrong include format for external header TList.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:27: Wrong include format for external header TMath.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:28: Wrong include format for external header TProfile.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:29: Wrong include format for external header TProfile2D.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/NetProtonCumulants.cxx:30: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:29: Wrong include format for external header DataFormatsFT0/Digit.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:30: Wrong include format for external header DataFormatsParameters/GRPECSObject.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:31: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:32: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:36: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/RobustFluctuationObservables.cxx:37: Wrong include format for external header TGraphErrors.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:26: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:27: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:28: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:33: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:34: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:35: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/antiprotonCumulantsMc.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:32: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:33: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:38: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:39: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/eventMeanPtId.cxx:42: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:28: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/kaonIsospinFluctuations.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:32: Wrong include format for external header Framework/HistogramSpec.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:33: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/meanPtFlucId.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:23: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:28: Wrong include format for external header Framework/HistogramSpec.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:29: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/nchCumulantsId.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:32: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:33: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:38: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:39: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:42: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:43: Wrong include format for external header TProfile.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:44: Wrong include format for external header TProfile2D.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netchargeFluctuations.cxx:45: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:26: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:27: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:28: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:33: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:34: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:35: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotcumulants.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:26: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:27: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:28: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:33: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:34: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:35: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/netprotonCumulantsMc.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:28: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:29: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:30: Wrong include format for external header DetectorsCommonDataFormats/AlignParam.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:31: Wrong include format for external header FT0Base/Geometry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:35: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:37: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:38: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:40: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:41: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:42: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:43: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:44: Wrong include format for external header ReconstructionDataFormats/TrackTPCITS.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:46: Wrong include format for external header TDirectory.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:47: Wrong include format for external header TFile.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:48: Wrong include format for external header TH1F.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:49: Wrong include format for external header TH2F.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:50: Wrong include format for external header TH3F.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:51: Wrong include format for external header THnSparse.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:52: Wrong include format for external header TMath.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:53: Wrong include format for external header TProfile.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:54: Wrong include format for external header TProfile2D.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/radialFlowDecorr.cxx:55: Wrong include format for external header TProfile3D.h [wrong-format-external]
```

#### `PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:26: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:27: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:28: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:29: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:35: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:36: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:38: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGCF/Femto/Core/closePairRejection.h`

```text
PWGCF/Femto/Core/closePairRejection.h:21: Wrong include format for project header Common/Core/RecoDecay.h [wrong-format-local]
```

#### `PWGCF/Femto/Core/collisionBuilder.h`

```text
PWGCF/Femto/Core/collisionBuilder.h:26: Wrong include format for project header Common/CCDB/EventSelectionParams.h [wrong-format-local]
PWGCF/Femto/Core/collisionBuilder.h:27: Wrong include format for project header Common/CCDB/RCTSelectionFlags.h [wrong-format-local]
PWGCF/Femto/Core/collisionBuilder.h:28: Wrong include format for project header Common/Core/Zorro.h [wrong-format-local]
```

#### `PWGCF/Femto/Core/femtoUtils.h`

```text
PWGCF/Femto/Core/femtoUtils.h:19: Wrong include format for project header Common/Core/TableHelper.h [wrong-format-local]
```

#### `PWGCF/Femto/Core/kinkBuilder.h`

```text
PWGCF/Femto/Core/kinkBuilder.h:27: Wrong include format for project header Common/Core/RecoDecay.h [wrong-format-local]
```

#### `PWGCF/Femto/Core/twoTrackResonanceBuilder.h`

```text
PWGCF/Femto/Core/twoTrackResonanceBuilder.h:26: Wrong include format for project header Common/Core/RecoDecay.h [wrong-format-local]
```

#### `PWGCF/Femto/DataModel/FemtoTables.h`

```text
PWGCF/Femto/DataModel/FemtoTables.h:21: Wrong include format for project header Common/DataModel/Centrality.h [wrong-format-local]
PWGCF/Femto/DataModel/FemtoTables.h:22: Wrong include format for project header Common/DataModel/EventSelection.h [wrong-format-local]
PWGCF/Femto/DataModel/FemtoTables.h:23: Wrong include format for project header Common/DataModel/Multiplicity.h [wrong-format-local]
```

#### `PWGCF/Femto/FemtoNuclei/DataModel/HadronNucleiTables.h`

```text
PWGCF/Femto/FemtoNuclei/DataModel/HadronNucleiTables.h:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/DataModel/HadronNucleiTables.h:19: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx`

```text
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:40: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:41: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:42: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:43: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:44: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:45: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:46: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:47: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:48: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:49: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:50: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:51: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:52: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:54: Wrong include format for external header Math/Boost.h [wrong-format-external]
PWGCF/Femto/FemtoNuclei/TableProducer/HadNucleiFemto.cxx:55: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `PWGCF/Femto/TableProducer/femtoProducer.cxx`

```text
PWGCF/Femto/TableProducer/femtoProducer.cxx:27: Wrong include format for project header Common/DataModel/Centrality.h [wrong-format-local]
PWGCF/Femto/TableProducer/femtoProducer.cxx:28: Wrong include format for project header Common/DataModel/EventSelection.h [wrong-format-local]
PWGCF/Femto/TableProducer/femtoProducer.cxx:29: Wrong include format for project header Common/DataModel/Multiplicity.h [wrong-format-local]
PWGCF/Femto/TableProducer/femtoProducer.cxx:30: Wrong include format for project header Common/DataModel/PIDResponseITS.h [wrong-format-local]
PWGCF/Femto/TableProducer/femtoProducer.cxx:31: Wrong include format for project header Common/DataModel/PIDResponseTOF.h [wrong-format-local]
PWGCF/Femto/TableProducer/femtoProducer.cxx:32: Wrong include format for project header Common/DataModel/PIDResponseTPC.h [wrong-format-local]
PWGCF/Femto/TableProducer/femtoProducer.cxx:33: Wrong include format for project header Common/DataModel/TrackSelectionTables.h [wrong-format-local]
```

#### `PWGCF/Femto3D/Core/femto3dPairTask.h`

```text
PWGCF/Femto3D/Core/femto3dPairTask.h:26: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/Femto3D/Core/femto3dPairTask.h:27: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Femto3D/Core/femto3dPairTask.h:29: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGCF/Femto3D/Core/femto3dPairTask.h:30: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/Femto3D/Core/femto3dPairTask.h:31: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `PWGCF/Femto3D/DataModel/singletrackselector.h`

```text
PWGCF/Femto3D/DataModel/singletrackselector.h:25: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/Femto3D/DataModel/singletrackselector.h:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Femto3D/DataModel/singletrackselector.h:27: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx`

```text
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverter.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx`

```text
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto3D/TableProducer/Converters/singleTrackSelectorConverterV1.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Femto3D/TableProducer/singleTrackSelector.cxx`

```text
PWGCF/Femto3D/TableProducer/singleTrackSelector.cxx:29: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/Femto3D/TableProducer/singleTrackSelector.cxx:30: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/Femto3D/TableProducer/singleTrackSelector.cxx:31: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/Femto3D/TableProducer/singleTrackSelector.cxx:32: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGCF/Femto3D/TableProducer/singleTrackSelector.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto3D/TableProducer/singleTrackSelector.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Femto3D/TableProducer/singleTrackSelectorExtra.cxx`

```text
PWGCF/Femto3D/TableProducer/singleTrackSelectorExtra.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto3D/TableProducer/singleTrackSelectorExtra.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Femto3D/TableProducer/singleTrackSelectorPIDMaker.cxx`

```text
PWGCF/Femto3D/TableProducer/singleTrackSelectorPIDMaker.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto3D/TableProducer/singleTrackSelectorPIDMaker.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Femto3D/Tasks/PIDoptimization.cxx`

```text
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:29: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:33: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:35: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:38: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:39: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:40: Wrong include format for external header TMath.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:41: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGCF/Femto3D/Tasks/PIDoptimization.cxx:44: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `PWGCF/Femto3D/Tasks/femto3dPairTask.cxx`

```text
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:29: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:34: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:35: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:37: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:38: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTask.cxx:39: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
```

#### `PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx`

```text
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:25: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:29: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:30: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:31: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:33: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:34: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dPairTaskMC.cxx:35: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
```

#### `PWGCF/Femto3D/Tasks/femto3dQA.cxx`

```text
PWGCF/Femto3D/Tasks/femto3dQA.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:26: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:27: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:28: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:31: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/Femto3D/Tasks/femto3dQA.cxx:33: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
```

#### `PWGCF/Femto3D/Tools/checkPacking.cxx`

```text
PWGCF/Femto3D/Tools/checkPacking.cxx:20: Wrong include format for external header TH1F.h [wrong-format-external]
PWGCF/Femto3D/Tools/checkPacking.cxx:21: Wrong include format for external header TCanvas.h [wrong-format-external]
PWGCF/Femto3D/Tools/checkPacking.cxx:22: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamCascadeSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamCascadeSelection.h:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamCascadeSelection.h:32: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamCollisionSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamCollisionSelection.h:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamCollisionSelection.h:25: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamCollisionSelection.h:27: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamContainer.h`

```text
PWGCF/FemtoDream/Core/femtoDreamContainer.h:26: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamContainer.h:28: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamContainer.h:29: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h`

```text
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:30: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:31: Wrong include format for external header TMath.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamContainerThreeBody.h:32: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h`

```text
PWGCF/FemtoDream/Core/femtoDreamDetaDphiStar.h:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamEventHisto.h`

```text
PWGCF/FemtoDream/Core/femtoDreamEventHisto.h:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamMath.h`

```text
PWGCF/FemtoDream/Core/femtoDreamMath.h:19: Wrong include format for external header Math/Boost.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamMath.h:20: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamMath.h:21: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamMath.h:22: Wrong include format for external header TMath.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamMath.h:23: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamObjectSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamObjectSelection.h:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamObjectSelection.h:23: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamPairCleaner.h`

```text
PWGCF/FemtoDream/Core/femtoDreamPairCleaner.h:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h`

```text
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:23: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamParticleHisto.h:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamResoSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamResoSelection.h:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamResoSelection.h:28: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamResoSelection.h:30: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamResoSelection.h:31: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamSelection.h:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamTrackSelection.h:29: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamUtils.h`

```text
PWGCF/FemtoDream/Core/femtoDreamUtils.h:21: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamV0Selection.h`

```text
PWGCF/FemtoDream/Core/femtoDreamV0Selection.h:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamV0Selection.h:28: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Core/femtoDreamV0SelectionK0Short.h`

```text
PWGCF/FemtoDream/Core/femtoDreamV0SelectionK0Short.h:29: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Core/femtoDreamV0SelectionK0Short.h:30: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:32: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:33: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:34: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:38: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:42: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerReducedTask.cxx:43: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:34: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:35: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:36: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:37: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:38: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:39: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:41: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:44: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTask.cxx:45: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:26: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:27: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:28: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:29: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskForSpecificAnalysis.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx`

```text
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:35: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:36: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:37: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:38: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:39: Wrong include format for external header Framework/AnalysisHelpers.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:41: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:42: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:47: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoDream/TableProducer/femtoDreamProducerTaskReso.cxx:48: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:25: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:26: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:29: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamCollisionMasker.cxx:31: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:24: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:25: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:26: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugCascade.cxx:27: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx:20: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx:24: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx:25: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx:28: Wrong include format for external header TVector3.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugReso.cxx:30: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamDebugTrack.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamDebugTrack.cxx:17: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugTrack.cxx:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugTrack.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugTrack.cxx:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugTrack.cxx:21: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugTrack.cxx:22: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugTrack.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:22: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:26: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:27: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:30: Wrong include format for external header TVector3.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamDebugV0.cxx:32: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamHashTask.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamHashTask.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamHashTask.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamHashTask.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:31: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:35: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:39: Wrong include format for external header TPDGCode.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairEfficiency.cxx:41: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackCascade.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackCascade.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackCascade.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackCascade.cxx:24: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackCascade.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackCascade.cxx:26: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackCascade.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:29: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:30: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:32: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:33: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:34: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackTrack.cxx:37: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx:24: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskTrackV0.cxx:25: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:26: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:28: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:29: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:31: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:32: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:33: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0Reso.cxx:36: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:29: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:30: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:32: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:33: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:34: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamPairTaskV0V0.cxx:37: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:22: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:23: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:24: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrack.cxx:25: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:26: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:27: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:28: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:29: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackTrackPbPb.cxx:32: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:23: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:24: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:25: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0.cxx:26: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx`

```text
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:28: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:29: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:30: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtoDreamTripletTaskTrackTrackV0PbPb.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoDream/Tasks/femtodreamPairCascadeCascade.cxx`

```text
PWGCF/FemtoDream/Tasks/femtodreamPairCascadeCascade.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtodreamPairCascadeCascade.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtodreamPairCascadeCascade.cxx:26: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtodreamPairCascadeCascade.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtodreamPairCascadeCascade.cxx:28: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoDream/Tasks/femtodreamPairCascadeCascade.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverse3DContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverse3DContainer.h:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverse3DContainer.h:26: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverse3DContainer.h:27: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverse3DContainer.h:28: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:31: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:32: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseAngularContainer.h:33: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseCascadeSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseCascadeSelection.h:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseCascadeSelection.h:31: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseCollisionSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseCollisionSelection.h:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseCollisionSelection.h:24: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:31: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:32: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseContainer.h:33: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseDetaDphiStar.h:30: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseEfficiencyCalculator.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseEfficiencyCalculator.h:23: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseEfficiencyCalculator.h:24: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseEventHisto.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseEventHisto.h:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:28: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:29: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseFemtoContainer.h:30: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseMath.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseMath.h:22: Wrong include format for external header Math/Boost.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseMath.h:23: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseMath.h:24: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseMath.h:25: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseObjectSelection.h:24: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairAngularWithCentMultKt.h:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairCleaner.h:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairSHCentMultKt.h:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePairWithCentMultKt.h:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:25: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseParticleHisto.h:26: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniversePhiSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniversePhiSelection.h:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniversePhiSelection.h:29: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniversePhiSelection.h:31: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:26: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:27: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseSHContainer.h:28: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSoftPionRemoval.h:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:19: Wrong include format for external header Math/Boost.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:20: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:21: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseSpherHarMath.h:22: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseTrackSelection.h:31: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/FemtoUniverseV0Selection.h`

```text
PWGCF/FemtoUniverse/Core/FemtoUniverseV0Selection.h:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Core/FemtoUniverseV0Selection.h:29: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Core/femtoUtils.h`

```text
PWGCF/FemtoUniverse/Core/femtoUtils.h:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/DataModel/FemtoDerived.h`

```text
PWGCF/FemtoUniverse/DataModel/FemtoDerived.h:24: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/FemtoUniverse/DataModel/FemtoDerived.h:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoUniverse/DataModel/FemtoDerived.h:26: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGCF/FemtoUniverse/DataModel/FemtoDerived.h:27: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/FemtoUniverse/DataModel/FemtoDerived.h:28: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerMCTruthTask.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:32: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:33: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:42: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerReducedTask.cxx:43: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:46: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:47: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:48: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:49: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:50: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:51: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:52: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:53: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:54: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:55: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:58: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:59: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTask.cxx:60: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx`

```text
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:29: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:30: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:36: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:39: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoUniverse/TableProducer/femtoUniverseProducerTaskV0Only.cxx:40: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:23: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:26: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:27: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:28: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugTrack.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:24: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:28: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:29: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:30: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseDebugV0.cxx:32: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyBase.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyBase.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyBase.cxx:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyBase.cxx:24: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyBase.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx:36: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseEfficiencyTask.cxx:38: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniverseHashTask.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniverseHashTask.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseHashTask.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniverseHashTask.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:26: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:29: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:30: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:31: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackCascadeExtended.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:37: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:38: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:39: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackD0.cxx:41: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:35: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:36: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:37: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackNucleus.cxx:39: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackPhi.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackPhi.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackPhi.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackPhi.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackPhi.cxx:31: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackPhi.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackPhi.cxx:33: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:32: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:33: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:34: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:32: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:33: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:34: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:36: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrack3DMultKtExtended.cxx:38: Wrong include format for external header TRandom2.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackExtended.cxx:32: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:35: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:36: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:38: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMC.cxx:40: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:28: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:29: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:30: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMcTruth.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:33: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:35: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackMultKtExtended.cxx:37: Wrong include format for external header TRandom2.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:31: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:32: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:33: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:35: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackTrackSpherHarMultKtExtended.cxx:37: Wrong include format for external header TRandom2.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:26: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:29: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Extended.cxx:32: Wrong include format for external header TRandom2.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx:31: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx:32: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx:33: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskTrackV0Helicity.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx`

```text
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:26: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:27: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:28: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:29: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoUniverse/Tasks/femtoUniversePairTaskV0CascadeExtended.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldCollisionSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldCollisionSelection.h:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldCollisionSelection.h:25: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldContainer.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:26: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:27: Wrong include format for external header TMath.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:28: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:30: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:31: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldContainer.h:32: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldDetaDphiStar.h:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldEventHisto.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldEventHisto.h:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldMath.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldMath.h:20: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldMath.h:21: Wrong include format for external header Math/Boost.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldMath.h:22: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldMath.h:23: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:21: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldObjectSelection.h:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPairCleaner.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPairCleaner.h:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPairWithCentrality.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPairWithCentrality.h:19: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldParticleHisto.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldParticleHisto.h:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h:31: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldPhiSelection.h:34: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:26: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:27: Wrong include format for external header TMath.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:28: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:30: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:31: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldPionContainer.h:32: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldTrackSelection.h:31: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldUtils.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldUtils.h:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:26: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/FemtoWorld/Core/FemtoWorldV0Selection.h:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/DataModel/FemtoWorldDerived.h`

```text
PWGCF/FemtoWorld/DataModel/FemtoWorldDerived.h:21: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/FemtoWorld/DataModel/FemtoWorldDerived.h:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoWorld/DataModel/FemtoWorldDerived.h:23: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGCF/FemtoWorld/DataModel/FemtoWorldDerived.h:24: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/FemtoWorld/DataModel/FemtoWorldDerived.h:25: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:28: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:34: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:37: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerReducedTask.cxx:38: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:36: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:37: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:38: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:39: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:40: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:41: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:42: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:46: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:47: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTask.cxx:48: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx`

```text
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:29: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:38: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/FemtoWorld/TableProducer/femtoWorldProducerTaskV0Only.cxx:39: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:30: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:31: Wrong include format for external header Framework/AnalysisHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:33: Wrong include format for external header Framework/BinningPolicy.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:34: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:35: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:37: Wrong include format for external header Framework/InitContext.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:38: Wrong include format for external header Framework/OutputObjHeader.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoPairLambdaAntilambda.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx:33: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTask.cxx:37: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx:32: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx:34: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldEfficiencyTaskDe.cxx:36: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:22: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskPionPion.cxx:23: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskProtonAntiproton.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskProtonAntiproton.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskProtonAntiproton.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskProtonAntiproton.cxx:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskProtonAntiproton.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskProtonAntiproton.cxx:22: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskProtonAntiproton.cxx:23: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx:18: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx:19: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx:21: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackD0.cxx:22: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx:18: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx:19: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx:21: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackPhi.cxx:22: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:18: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:19: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:21: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPairTaskTrackTrack.cxx:22: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPionAllPairTask.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPionAllPairTask.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionAllPairTask.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionAllPairTask.cxx:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionAllPairTask.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionAllPairTask.cxx:22: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionAllPairTask.cxx:23: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionAllPairTask.cxx:24: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGCF/FemtoWorld/Tasks/femtoWorldPionPairTaskTrackTrack.cxx`

```text
PWGCF/FemtoWorld/Tasks/femtoWorldPionPairTaskTrackTrack.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionPairTaskTrackTrack.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionPairTaskTrackTrack.cxx:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionPairTaskTrackTrack.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionPairTaskTrackTrack.cxx:22: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/FemtoWorld/Tasks/femtoWorldPionPairTaskTrackTrack.cxx:23: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
```

#### `PWGCF/Flow/TableProducer/zdcQVectors.cxx`

```text
PWGCF/Flow/TableProducer/zdcQVectors.cxx:26: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:39: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:40: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:41: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:43: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:44: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:45: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:49: Wrong include format for external header TH1F.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:50: Wrong include format for external header TH2F.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:51: Wrong include format for external header TProfile.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:52: Wrong include format for external header TObjArray.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:53: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:54: Wrong include format for external header TFitResult.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:55: Wrong include format for external header TCanvas.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:56: Wrong include format for external header TSystem.h [wrong-format-external]
PWGCF/Flow/TableProducer/zdcQVectors.cxx:57: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowAnalysisGF.cxx`

```text
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:22: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:31: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:32: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:33: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:34: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:35: Incomplete absolute path FlowPtContainer.h to PWGCF/GenericFramework/Core/FlowPtContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:36: Incomplete absolute path GFWConfig.h to PWGCF/GenericFramework/Core/GFWConfig.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowAnalysisGF.cxx:37: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
```

#### `PWGCF/Flow/Tasks/flowEfficiencyCasc.cxx`

```text
PWGCF/Flow/Tasks/flowEfficiencyCasc.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEfficiencyCasc.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEfficiencyCasc.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEfficiencyCasc.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowEsePHe3.cxx`

```text
PWGCF/Flow/Tasks/flowEsePHe3.cxx:43: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:44: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:45: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:46: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:47: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:48: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:49: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:50: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:51: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEsePHe3.cxx:52: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowEseTask.cxx`

```text
PWGCF/Flow/Tasks/flowEseTask.cxx:33: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:34: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:35: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:36: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:37: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:42: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:43: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:44: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:45: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:48: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:49: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:50: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:51: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:52: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEseTask.cxx:53: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowEventPlane.cxx`

```text
PWGCF/Flow/Tasks/flowEventPlane.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEventPlane.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEventPlane.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEventPlane.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowEventPlane.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowGfwEse.cxx`

```text
PWGCF/Flow/Tasks/flowGfwEse.cxx:16: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwEse.cxx:17: Incomplete absolute path FlowPtContainer.h to PWGCF/GenericFramework/Core/FlowPtContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwEse.cxx:18: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwEse.cxx:19: Incomplete absolute path GFWConfig.h to PWGCF/GenericFramework/Core/GFWConfig.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwEse.cxx:20: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwEse.cxx:21: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwEse.cxx:22: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwEse.cxx:23: Incomplete absolute path GFWWeightsList.h to PWGCF/GenericFramework/Core/GFWWeightsList.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwEse.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwEse.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwEse.cxx:35: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwEse.cxx:36: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwEse.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx`

```text
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:17: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:18: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:19: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:20: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:39: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:40: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:41: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:42: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:43: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:44: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:45: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwOmegaXi.cxx:48: Wrong include format for external header TList.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowGfwTask.cxx`

```text
PWGCF/Flow/Tasks/flowGfwTask.cxx:17: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwTask.cxx:18: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwTask.cxx:19: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwTask.cxx:20: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwTask.cxx:21: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowGfwTask.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:35: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:37: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:38: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:42: Wrong include format for external header TList.h [wrong-format-external]
PWGCF/Flow/Tasks/flowGfwTask.cxx:43: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowMc.cxx`

```text
PWGCF/Flow/Tasks/flowMc.cxx:20: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Flow/Tasks/flowMc.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowMc.cxx:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowMc.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowMc.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowMc.cxx:25: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowMc.cxx:31: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/Flow/Tasks/flowMc.cxx:32: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/Flow/Tasks/flowMc.cxx:33: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/Flow/Tasks/flowMc.cxx:36: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowMc.cxx:37: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowMc.cxx:38: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowMc.cxx:39: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowMc.cxx:40: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
```

#### `PWGCF/Flow/Tasks/flowPbpbPikp.cxx`

```text
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:34: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:38: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:39: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:40: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:42: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:43: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPbpbPikp.cxx:46: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowPidCme.cxx`

```text
PWGCF/Flow/Tasks/flowPidCme.cxx:43: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPidCme.cxx:44: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPidCme.cxx:45: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPidCme.cxx:46: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPidCme.cxx:47: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPidCme.cxx:48: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPidCme.cxx:49: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPidCme.cxx:50: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPidCme.cxx:51: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowPtEfficiency.cxx`

```text
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:17: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:18: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:19: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:20: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:21: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:32: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowPtEfficiency.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowQa.cxx`

```text
PWGCF/Flow/Tasks/flowQa.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowQa.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowQa.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowQa.cxx:26: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowQa.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowQa.cxx:37: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowQa.cxx:38: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowQa.cxx:39: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowQa.cxx:40: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowQa.cxx:41: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowQa.cxx:42: Wrong include format for external header TList.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowRunbyRun.cxx`

```text
PWGCF/Flow/Tasks/flowRunbyRun.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:29: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:39: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:40: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:41: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:42: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:43: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowRunbyRun.cxx:44: Wrong include format for external header TList.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowSP.cxx`

```text
PWGCF/Flow/Tasks/flowSP.cxx:17: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowSP.cxx:32: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:33: Wrong include format for external header DataFormatsParameters/GRPLHCIFData.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:34: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:35: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:36: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:38: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:39: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:40: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:43: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/Flow/Tasks/flowSP.cxx:44: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowTask.cxx`

```text
PWGCF/Flow/Tasks/flowTask.cxx:17: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowTask.cxx:18: Incomplete absolute path FlowPtContainer.h to PWGCF/GenericFramework/Core/FlowPtContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowTask.cxx:19: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowTask.cxx:20: Incomplete absolute path GFWConfig.h to PWGCF/GenericFramework/Core/GFWConfig.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowTask.cxx:21: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowTask.cxx:22: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowTask.cxx:23: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/flowTask.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/flowTask.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowTask.cxx:35: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowTask.cxx:36: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowTask.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/flowTask.cxx:41: Wrong include format for external header TList.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowZdcEnergy.cxx`

```text
PWGCF/Flow/Tasks/flowZdcEnergy.cxx:23: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/Flow/Tasks/flowZdcEnergy.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowZdcEnergy.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowZdcEnergy.cxx:26: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowZdcEnergy.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/flowZdcTask.cxx`

```text
PWGCF/Flow/Tasks/flowZdcTask.cxx:23: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/flowZdcTask.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/flowZdcTask.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/flowZdcTask.cxx:26: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/flowZdcTask.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/pidFlowPtCorr.cxx`

```text
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:17: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:18: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:19: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:20: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:21: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:38: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:39: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:42: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/Flow/Tasks/pidFlowPtCorr.cxx:47: Wrong include format for external header TList.h [wrong-format-external]
```

#### `PWGCF/Flow/Tasks/resonancesGfwFlow.cxx`

```text
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:37: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:42: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:43: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:44: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:45: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/Flow/Tasks/resonancesGfwFlow.cxx:49: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Core/BootstrapProfile.h`

```text
PWGCF/GenericFramework/Core/BootstrapProfile.h:19: Wrong include format for external header TProfile.h [wrong-format-external]
PWGCF/GenericFramework/Core/BootstrapProfile.h:20: Wrong include format for external header TList.h [wrong-format-external]
PWGCF/GenericFramework/Core/BootstrapProfile.h:21: Wrong include format for external header TString.h [wrong-format-external]
PWGCF/GenericFramework/Core/BootstrapProfile.h:22: Wrong include format for external header TCollection.h [wrong-format-external]
PWGCF/GenericFramework/Core/BootstrapProfile.h:23: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Core/FlowContainer.h`

```text
PWGCF/GenericFramework/Core/FlowContainer.h:19: Wrong include format for external header TH3F.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:20: Wrong include format for external header TProfile2D.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:21: Wrong include format for external header TProfile.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:22: Wrong include format for external header TNamed.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:23: Wrong include format for external header TH1.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:24: Wrong include format for external header TMath.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:25: Wrong include format for external header TFile.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:26: Wrong include format for external header TAxis.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:27: Wrong include format for external header TString.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:28: Wrong include format for external header TObjArray.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:29: Wrong include format for external header TRandom.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:30: Wrong include format for external header TString.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:31: Wrong include format for external header TCollection.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:32: Wrong include format for external header TAxis.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowContainer.h:34: Wrong include format for external header Framework/HistogramSpec.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Core/FlowPtContainer.h`

```text
PWGCF/GenericFramework/Core/FlowPtContainer.h:23: Wrong include format for external header Framework/HistogramSpec.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowPtContainer.h:25: Wrong include format for external header TCollection.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowPtContainer.h:26: Wrong include format for external header TList.h [wrong-format-external]
PWGCF/GenericFramework/Core/FlowPtContainer.h:27: Wrong include format for external header TNamed.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Core/GFWConfig.h`

```text
PWGCF/GenericFramework/Core/GFWConfig.h:21: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Core/GFWWeights.cxx`

```text
PWGCF/GenericFramework/Core/GFWWeights.cxx:13: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Core/GFWWeights.h`

```text
PWGCF/GenericFramework/Core/GFWWeights.h:19: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGCF/GenericFramework/Core/GFWWeights.h:21: Wrong include format for external header TObjArray.h [wrong-format-external]
PWGCF/GenericFramework/Core/GFWWeights.h:22: Wrong include format for external header TNamed.h [wrong-format-external]
PWGCF/GenericFramework/Core/GFWWeights.h:23: Wrong include format for external header TH3D.h [wrong-format-external]
PWGCF/GenericFramework/Core/GFWWeights.h:24: Wrong include format for external header TH2D.h [wrong-format-external]
PWGCF/GenericFramework/Core/GFWWeights.h:25: Wrong include format for external header TH1D.h [wrong-format-external]
PWGCF/GenericFramework/Core/GFWWeights.h:26: Wrong include format for external header TFile.h [wrong-format-external]
PWGCF/GenericFramework/Core/GFWWeights.h:27: Wrong include format for external header TCollection.h [wrong-format-external]
PWGCF/GenericFramework/Core/GFWWeights.h:28: Wrong include format for external header TString.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Core/GFWWeightsList.h`

```text
PWGCF/GenericFramework/Core/GFWWeightsList.h:24: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGCF/GenericFramework/Core/GFWWeightsList.h:26: Wrong include format for external header TObjArray.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Core/ProfileSubset.cxx`

```text
PWGCF/GenericFramework/Core/ProfileSubset.cxx:13: Wrong include format for external header TProfile2D.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Core/ProfileSubset.h`

```text
PWGCF/GenericFramework/Core/ProfileSubset.h:19: Wrong include format for external header TProfile.h [wrong-format-external]
PWGCF/GenericFramework/Core/ProfileSubset.h:20: Wrong include format for external header TProfile2D.h [wrong-format-external]
PWGCF/GenericFramework/Core/ProfileSubset.h:21: Wrong include format for external header TError.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:16: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:17: Incomplete absolute path FlowPtContainer.h to PWGCF/GenericFramework/Core/FlowPtContainer.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:18: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:19: Incomplete absolute path GFWConfig.h to PWGCF/GenericFramework/Core/GFWConfig.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:20: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:21: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:22: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:23: Incomplete absolute path GFWWeightsList.h to PWGCF/GenericFramework/Core/GFWWeightsList.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:39: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:40: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:41: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:42: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:43: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:44: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:45: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:46: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:47: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGenericFramework.cxx:48: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:16: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:17: Incomplete absolute path FlowPtContainer.h to PWGCF/GenericFramework/Core/FlowPtContainer.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:18: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:19: Incomplete absolute path GFWConfig.h to PWGCF/GenericFramework/Core/GFWConfig.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:20: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:21: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:22: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:23: Incomplete absolute path GFWWeightsList.h to PWGCF/GenericFramework/Core/GFWWeightsList.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:34: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwLightIons.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/GenericFramework/Tasks/flowGfwV02.cxx`

```text
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:16: Incomplete absolute path FlowContainer.h to PWGCF/GenericFramework/Core/FlowContainer.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:17: Incomplete absolute path FlowPtContainer.h to PWGCF/GenericFramework/Core/FlowPtContainer.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:18: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:19: Incomplete absolute path GFWConfig.h to PWGCF/GenericFramework/Core/GFWConfig.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:20: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:21: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:22: Incomplete absolute path GFWWeights.h to PWGCF/GenericFramework/Core/GFWWeights.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:23: Incomplete absolute path GFWWeightsList.h to PWGCF/GenericFramework/Core/GFWWeightsList.h [incomplete-absolute-path]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:37: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:38: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:39: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:40: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:41: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:42: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/GenericFramework/Tasks/flowGfwV02.cxx:43: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/JCorran/Core/FlowJHistManager.cxx`

```text
PWGCF/JCorran/Core/FlowJHistManager.cxx:19: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
```

#### `PWGCF/JCorran/Core/FlowJHistManager.h`

```text
PWGCF/JCorran/Core/FlowJHistManager.h:23: Wrong include format for external header TH1.h [wrong-format-external]
PWGCF/JCorran/Core/FlowJHistManager.h:24: Wrong include format for external header TH2.h [wrong-format-external]
PWGCF/JCorran/Core/FlowJHistManager.h:25: Wrong include format for external header TH3.h [wrong-format-external]
PWGCF/JCorran/Core/FlowJHistManager.h:26: Wrong include format for external header TProfile.h [wrong-format-external]
PWGCF/JCorran/Core/FlowJHistManager.h:27: Wrong include format for external header TProfile2D.h [wrong-format-external]
PWGCF/JCorran/Core/FlowJHistManager.h:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/JCorran/Core/FlowJSPCAnalysis.h`

```text
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/JCorran/Core/FlowJSPCAnalysis.h:27: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
```

#### `PWGCF/JCorran/Core/FlowJSPCObservables.h`

```text
PWGCF/JCorran/Core/FlowJSPCObservables.h:19: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/JCorran/Core/JEPFlowAnalysis.h`

```text
PWGCF/JCorran/Core/JEPFlowAnalysis.h:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/JCorran/Core/JFFlucAnalysisO2Hist.cxx`

```text
PWGCF/JCorran/Core/JFFlucAnalysisO2Hist.cxx:18: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
```

#### `PWGCF/JCorran/Core/JFFlucAnalysisO2Hist.h`

```text
PWGCF/JCorran/Core/JFFlucAnalysisO2Hist.h:19: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/JCorran/TableProducer/JCatalyst.cxx`

```text
PWGCF/JCorran/TableProducer/JCatalyst.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/JCorran/TableProducer/JCatalyst.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/JCorran/TableProducer/JCatalyst.cxx:22: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/JCorran/TableProducer/JCatalyst.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/JCorran/TableProducer/JCatalyst.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/JCorran/TableProducer/JCatalyst.cxx:34: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGCF/JCorran/TableProducer/JCatalyst.cxx:37: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGCF/JCorran/TableProducer/JCatalyst.cxx:38: Wrong include format for external header ReconstructionDataFormats/V0.h [wrong-format-external]
```

#### `PWGCF/JCorran/Tasks/flowJNUACreation.cxx`

```text
PWGCF/JCorran/Tasks/flowJNUACreation.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/JCorran/Tasks/flowJNUACreation.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/JCorran/Tasks/flowJNUACreation.cxx:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/JCorran/Tasks/flowJNUACreation.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/JCorran/Tasks/flowJNUACreation.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/JCorran/Tasks/flowJNUACreation.cxx:29: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/JCorran/Tasks/flowJSPCAnalysis.cxx`

```text
PWGCF/JCorran/Tasks/flowJSPCAnalysis.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/JCorran/Tasks/flowJSPCAnalysis.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/JCorran/Tasks/flowJSPCAnalysis.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/JCorran/Tasks/flowJSPCAnalysis.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/JCorran/Tasks/flowJSPCAnalysis.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx`

```text
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:22: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:23: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:24: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:25: Wrong include format for external header TVector2.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:26: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:27: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:28: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:35: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:37: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:38: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:49: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:51: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:53: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:54: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:56: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPDzeroFlowAnalysis.cxx:57: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
```

#### `PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx`

```text
PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx:17: Incomplete absolute path FlowJHistManager.h to PWGCF/JCorran/Core/FlowJHistManager.h [incomplete-absolute-path]
PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx:26: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx:27: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx:29: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx:30: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/JCorran/Tasks/jEPFlowAnalysis.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx`

```text
PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx:27: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx:29: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx:30: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/JCorran/Tasks/jFlucEfficiencyTask.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx`

```text
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:23: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:24: Wrong include format for external header ReconstructionDataFormats/V0.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:35: Incomplete absolute path JFFlucAnalysis.h to PWGCF/JCorran/Core/JFFlucAnalysis.h [incomplete-absolute-path]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:36: Incomplete absolute path JFFlucAnalysisO2Hist.h to PWGCF/JCorran/Core/JFFlucAnalysisO2Hist.h [incomplete-absolute-path]
PWGCF/JCorran/Tasks/jflucAnalysisTask.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx`

```text
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:26: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:27: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:31: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/JCorran/Tasks/jflucWeightsLoader.cxx:33: Wrong include format for external header ReconstructionDataFormats/V0.h [wrong-format-external]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:25: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:26: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ab.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:17: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:26: Wrong include format for external header TComplex.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:29: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:16: Incomplete absolute path RecoDecay.h to Common/Core/RecoDecay.h [incomplete-absolute-path]
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:26: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/MultiparticleCorrelations/Tasks/threeParticleCorrelations.cxx:30: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGCF/TableProducer/dptDptFilter.cxx`

```text
PWGCF/TableProducer/dptDptFilter.cxx:31: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/TableProducer/dptDptFilter.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TableProducer/dptDptFilter.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TableProducer/dptDptFilter.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TableProducer/dptDptFilter.cxx:35: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/TableProducer/dptDptFilter.cxx:36: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TableProducer/dptDptFilter.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TableProducer/dptDptFilter.h`

```text
PWGCF/TableProducer/dptDptFilter.h:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TableProducer/dptDptFilter.h:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TableProducer/dptDptFilter.h:33: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGCF/TableProducer/filter2Prong.cxx`

```text
PWGCF/TableProducer/filter2Prong.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TableProducer/filter2Prong.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TableProducer/filter2Prong.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TableProducer/filter2Prong.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TableProducer/filter2Prong.cxx:26: Wrong include format for external header MathUtils/detail/TypeTruncation.h [wrong-format-external]
```

#### `PWGCF/TableProducer/filterCorrelations.cxx`

```text
PWGCF/TableProducer/filterCorrelations.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TableProducer/filterCorrelations.cxx:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TableProducer/filterCorrelations.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TableProducer/filterCorrelations.cxx:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TableProducer/filterCorrelations.cxx:24: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/TableProducer/filterCorrelations.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TableProducer/filterCorrelations.cxx:26: Wrong include format for external header MathUtils/detail/TypeTruncation.h [wrong-format-external]
```

#### `PWGCF/Tasks/correlations.cxx`

```text
PWGCF/Tasks/correlations.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:26: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:27: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:28: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:33: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:34: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/Tasks/correlations.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Tasks/dptDptCorrelations.cxx`

```text
PWGCF/Tasks/dptDptCorrelations.cxx:28: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/Tasks/dptDptCorrelations.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Tasks/dptDptCorrelations.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Tasks/dptDptCorrelations.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tasks/dptDptCorrelations.cxx:32: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/Tasks/dptDptCorrelations.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Tasks/dptDptFilterQa.cxx`

```text
PWGCF/Tasks/dptDptFilterQa.cxx:19: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Tasks/dptDptFilterQa.cxx:20: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Tasks/dptDptFilterQa.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tasks/dptDptFilterQa.cxx:22: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Tasks/matchRecoGen.cxx`

```text
PWGCF/Tasks/matchRecoGen.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/Tasks/matchRecoGen.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/Tasks/matchRecoGen.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tasks/matchRecoGen.cxx:30: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/Tasks/matchRecoGen.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Tutorial/CFTutorialTask0.cxx`

```text
PWGCF/Tutorial/CFTutorialTask0.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask0.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Tutorial/CFTutorialTask1.cxx`

```text
PWGCF/Tutorial/CFTutorialTask1.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask1.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Tutorial/CFTutorialTask2.cxx`

```text
PWGCF/Tutorial/CFTutorialTask2.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask2.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Tutorial/CFTutorialTask3.cxx`

```text
PWGCF/Tutorial/CFTutorialTask3.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask3.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/Tutorial/CFTutorialTask4.cxx`

```text
PWGCF/Tutorial/CFTutorialTask4.cxx:19: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask4.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask4.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask4.cxx:23: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `PWGCF/Tutorial/CFTutorialTask5.cxx`

```text
PWGCF/Tutorial/CFTutorialTask5.cxx:19: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask5.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask5.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/Tutorial/CFTutorialTask5.cxx:23: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/EventSelectionFilterAndAnalysis.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:14: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:15: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Core/PIDSelectionFilterAndAnalysis.cxx:16: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.cxx:16: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Core/SelectionFilterAndAnalysis.cxx:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:27: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/DataModel/LongRangeDerived.h`

```text
PWGCF/TwoParticleCorrelations/DataModel/LongRangeDerived.h:21: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/DataModel/LongRangeDerived.h:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsFiltered.h`

```text
PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsFiltered.h:14: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsFiltered.h:15: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsSkimmed.h`

```text
PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsSkimmed.h:16: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsSkimmed.h:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsSkimmed.h:18: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsSkimmed.h:19: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/DataModel/TwoParticleCorrelationsSkimmed.h:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/Productions/skimmingconf_20221115.h`

```text
PWGCF/TwoParticleCorrelations/TableProducer/Productions/skimmingconf_20221115.h:12: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/Productions/skimmingconf_20221115.h:13: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:40: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:41: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:42: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:43: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:44: Wrong include format for external header DetectorsCommonDataFormats/AlignParam.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:45: Wrong include format for external header FT0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:46: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:47: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:48: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:49: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:50: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:51: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:52: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/longrangeMaker.cxx:53: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx:16: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFiltering.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx:21: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsFullSkimming.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx:21: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsNotStoredSkimming.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsRegisterSkimming.cxx`

```text
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsRegisterSkimming.cxx:14: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsRegisterSkimming.cxx:15: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsRegisterSkimming.cxx:16: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/TableProducer/twoParticleCorrelationsRegisterSkimming.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:29: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:30: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:36: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:38: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/Lambdacascadecorrelation.cxx:39: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:36: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:37: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:38: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:39: Wrong include format for external header DetectorsCommonDataFormats/AlignParam.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:40: Wrong include format for external header FT0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:41: Wrong include format for external header FV0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:42: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:43: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:44: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:45: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:46: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:47: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:48: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:49: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:50: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/corrSparse.cxx:53: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:32: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:33: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:34: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:38: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:39: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:40: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:44: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/diHadronCor.cxx:45: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:30: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:31: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:33: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:36: Wrong include format for external header Math/MatrixFunctions.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptEfficiencyAndQc.cxx:37: Wrong include format for external header Math/SMatrix.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunExtraQc.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunExtraQc.cxx:19: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunExtraQc.cxx:20: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunExtraQc.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunExtraQc.cxx:22: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunExtraQc.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:21: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:22: Wrong include format for external header DataFormatsITSMFT/NoiseMap.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:23: Wrong include format for external header DataFormatsITSMFT/TimeDeadMap.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:24: Wrong include format for external header DataFormatsParameters/AggregatedRunInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/dptDptPerRunQc.cxx:30: Wrong include format for external header ITSMFTReconstruction/ChipMappingITS.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:32: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:33: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:34: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:38: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:39: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:40: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:44: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/etaDihadron.cxx:45: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:33: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:34: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:35: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:36: Wrong include format for external header DetectorsCommonDataFormats/AlignParam.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:37: Wrong include format for external header FT0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:38: Wrong include format for external header FV0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:39: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:40: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:41: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:42: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:43: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:44: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:45: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:49: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/flowDecorrelation.cxx:50: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:26: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/lambdaR2Correlation.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:26: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:29: Wrong include format for external header Framework/GroupedCombinations.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/lambdaSpinPolarization.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:37: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:38: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:39: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:40: Wrong include format for external header DetectorsCommonDataFormats/AlignParam.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:41: Wrong include format for external header FT0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:42: Wrong include format for external header FV0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:43: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:44: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:45: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:46: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:47: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:48: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:49: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:50: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:51: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:54: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longRangeDihadronCor.cxx:55: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:36: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:37: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:38: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:39: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:40: Wrong include format for external header DetectorsCommonDataFormats/AlignParam.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:41: Wrong include format for external header FT0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:42: Wrong include format for external header FV0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:43: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:44: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:45: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:46: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:47: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:48: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:49: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:50: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangeCorrelation.cxx:51: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:38: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:39: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:40: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:41: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:42: Wrong include format for external header DetectorsCommonDataFormats/AlignParam.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:43: Wrong include format for external header FT0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:44: Wrong include format for external header FV0Base/Geometry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:45: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:46: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:47: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:48: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:49: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:50: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:51: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:52: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:53: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/longrangecorrDerived.cxx:54: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/neutronProtonCorrZdc.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/neutronProtonCorrZdc.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/neutronProtonCorrZdc.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/neutronProtonCorrZdc.cxx:19: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/neutronProtonCorrZdc.cxx:24: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:33: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/particleOriginAnalysis.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:33: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:34: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:35: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:36: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:37: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:38: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:39: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:40: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:41: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:42: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:43: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:47: Wrong include format for external header TF1.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/pidDiHadron.cxx:48: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/r2p2-4-id.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx:23: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx:28: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelationPp.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx`

```text
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGCF/TwoParticleCorrelations/Tasks/twoParticleCorrelations.cxx:18: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

### PWGDQ

#### `PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx`

```text
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:35: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:36: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:37: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:38: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:39: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:40: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:41: Wrong include format for external header Field/MagneticField.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:42: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:43: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:44: Wrong include format for external header Framework/AnalysisHelpers.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:45: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:46: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGDQ/Tasks/dqEnergyCorrelator_direct.cxx:48: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `PWGDQ/Tasks/muonGlobalAlignment.cxx`

```text
PWGDQ/Tasks/muonGlobalAlignment.cxx:64: Wrong include format for external header rapidjson/document.h [wrong-format-external]
```

### PWGEM

#### `PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx`

```text
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:48: Incomplete absolute path PID/PIDTOFParamService.h to Common/Core/PID/PIDTOFParamService.h [incomplete-absolute-path]
PWGEM/Dilepton/TableProducer/skimmerPrimaryElectron.cxx:48: Wrong include format for project header PID/PIDTOFParamService.h [wrong-format-local]
```

#### `PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx`

```text
PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx:48: Incomplete absolute path PID/PIDTOFParamService.h to Common/Core/PID/PIDTOFParamService.h [incomplete-absolute-path]
PWGEM/Dilepton/TableProducer/treeCreatorElectronMLDDA.cxx:48: Wrong include format for project header PID/PIDTOFParamService.h [wrong-format-local]
```

#### `PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h`

```text
PWGEM/Dilepton/Utils/MlResponseDielectronSingleTrack.h:0: Unused header [unused]
```

#### `PWGEM/PhotonMeson/Core/PairCut.h`

```text
PWGEM/PhotonMeson/Core/PairCut.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx`

```text
PWGEM/PhotonMeson/Tasks/SinglePhoton.cxx:17: Incomplete absolute path EMPhotonEventCut.h to PWGEM/PhotonMeson/Core/EMPhotonEventCut.h [incomplete-absolute-path]
```

#### `PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx`

```text
PWGEM/PhotonMeson/Tasks/SinglePhotonMC.cxx:16: Incomplete absolute path EMPhotonEventCut.h to PWGEM/PhotonMeson/Core/EMPhotonEventCut.h [incomplete-absolute-path]
```

#### `PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx`

```text
PWGEM/PhotonMeson/Tasks/TagAndProbe.cxx:17: Incomplete absolute path EMPhotonEventCut.h to PWGEM/PhotonMeson/Core/EMPhotonEventCut.h [incomplete-absolute-path]
```

### PWGHF

#### `PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx`

```text
PWGHF/TableProducer/candidateCreatorXic0Omegac0Qa.cxx:30: Wrong include format for external header PWGLF/Utils/strangenessBuilderHelper.h" // - [wrong-format-external]
```

#### `PWGHF/TableProducer/mcPidTof.cxx`

```text
PWGHF/TableProducer/mcPidTof.cxx:43: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
PWGHF/TableProducer/mcPidTof.cxx:43: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

### PWGJE

#### `PWGJE/TableProducer/derivedDataSelector.cxx`

```text
PWGJE/TableProducer/derivedDataSelector.cxx:19: Incomplete absolute path JetDerivedDataUtilities.h to PWGJE/Core/JetDerivedDataUtilities.h [incomplete-absolute-path]
```

#### `PWGJE/TableProducer/derivedDataWriter.cxx`

```text
PWGJE/TableProducer/derivedDataWriter.cxx:19: Incomplete absolute path JetDerivedDataUtilities.h to PWGJE/Core/JetDerivedDataUtilities.h [incomplete-absolute-path]
```

#### `PWGJE/TableProducer/luminosityProducer.cxx`

```text
PWGJE/TableProducer/luminosityProducer.cxx:17: Incomplete absolute path JetDerivedDataUtilities.h to PWGJE/Core/JetDerivedDataUtilities.h [incomplete-absolute-path]
```

#### `PWGJE/Tasks/jetCorrelationD0.cxx`

```text
PWGJE/Tasks/jetCorrelationD0.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGJE/Tasks/jetCorrelationD0.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGJE/Tasks/jetCorrelationD0.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGJE/Tasks/jetCorrelationD0.cxx:26: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGJE/Tasks/jetCorrelationD0.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGJE/Tasks/jetFragmentation.cxx`

```text
PWGJE/Tasks/jetFragmentation.cxx:17: Incomplete absolute path JetDerivedDataUtilities.h to PWGJE/Core/JetDerivedDataUtilities.h [incomplete-absolute-path]
```

#### `PWGJE/Tasks/jetLundPlane.cxx`

```text
PWGJE/Tasks/jetLundPlane.cxx:23: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGJE/Tasks/jetLundPlane.cxx:24: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGJE/Tasks/jetLundPlane.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGJE/Tasks/jetLundPlane.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGJE/Tasks/jetLundPlane.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGJE/Tasks/jetLundPlane.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGJE/Tasks/jetPlanarFlow.cxx`

```text
PWGJE/Tasks/jetPlanarFlow.cxx:18: Incomplete absolute path JetDerivedDataUtilities.h to PWGJE/Core/JetDerivedDataUtilities.h [incomplete-absolute-path]
```

#### `PWGJE/Tasks/jetShape.cxx`

```text
PWGJE/Tasks/jetShape.cxx:28: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGJE/Tasks/jetShape.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGJE/Tasks/jetShape.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGJE/Tasks/jetShape.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGJE/Tasks/jetShape.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGJE/Tasks/v0JetSpectra.cxx`

```text
PWGJE/Tasks/v0JetSpectra.cxx:17: Incomplete absolute path JetDerivedDataUtilities.h to PWGJE/Core/JetDerivedDataUtilities.h [incomplete-absolute-path]
```

#### `PWGJE/Tasks/v0QA.cxx`

```text
PWGJE/Tasks/v0QA.cxx:17: Incomplete absolute path JetDerivedDataUtilities.h to PWGJE/Core/JetDerivedDataUtilities.h [incomplete-absolute-path]
```

### PWGLF

#### `PWGLF/DataModel/EPCalibrationTables.h`

```text
PWGLF/DataModel/EPCalibrationTables.h:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/FilterF1ProtonTables.h`

```text
PWGLF/DataModel/FilterF1ProtonTables.h:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFAntinCexTables.h`

```text
PWGLF/DataModel/LFAntinCexTables.h:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFAntinCexTables.h:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFCKSSpinalignmentTables.h`

```text
PWGLF/DataModel/LFCKSSpinalignmentTables.h:25: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/DataModel/LFCKSSpinalignmentTables.h:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFClusterStudiesTable.h`

```text
PWGLF/DataModel/LFClusterStudiesTable.h:14: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFClusterStudiesTable.h:15: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFDoubleCascTables.h`

```text
PWGLF/DataModel/LFDoubleCascTables.h:12: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFDoubleCascTables.h:13: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFEbyeTables.h`

```text
PWGLF/DataModel/LFEbyeTables.h:12: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFEbyeTables.h:13: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFF1Tables.h`

```text
PWGLF/DataModel/LFF1Tables.h:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFHStrangeCorrelationTables.h`

```text
PWGLF/DataModel/LFHStrangeCorrelationTables.h:30: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/DataModel/LFHStrangeCorrelationTables.h:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFHyperNucleiKinkTables.h`

```text
PWGLF/DataModel/LFHyperNucleiKinkTables.h:16: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFHyperNucleiKinkTables.h:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFHyperhelium4Tables.h`

```text
PWGLF/DataModel/LFHyperhelium4Tables.h:15: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFHyperhelium4Tables.h:17: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFHypernucleiTables.h`

```text
PWGLF/DataModel/LFHypernucleiTables.h:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFHypernucleiTables.h:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFKinkDecayTables.h`

```text
PWGLF/DataModel/LFKinkDecayTables.h:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFKinkDecayTables.h:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFLambda1405Table.h`

```text
PWGLF/DataModel/LFLambda1405Table.h:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFLambda1405Table.h:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFLithium4Tables.h`

```text
PWGLF/DataModel/LFLithium4Tables.h:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFLithium4Tables.h:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFLnnTables.h`

```text
PWGLF/DataModel/LFLnnTables.h:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFLnnTables.h:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFNonPromptCascadeTables.h`

```text
PWGLF/DataModel/LFNonPromptCascadeTables.h:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFNonPromptCascadeTables.h:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFNucleiTables.h`

```text
PWGLF/DataModel/LFNucleiTables.h:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFNucleiTables.h:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFPIDTOFGenericTables.h`

```text
PWGLF/DataModel/LFPIDTOFGenericTables.h:16: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFPIDTOFGenericTables.h:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFPIDTOFGenericTables.h:23: Wrong include format for external header CommonDataFormat/InteractionRecord.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFPhiStrangeCorrelationTables.h`

```text
PWGLF/DataModel/LFPhiStrangeCorrelationTables.h:19: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFPhiStrangeCorrelationTables.h:20: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFResonanceTables.h`

```text
PWGLF/DataModel/LFResonanceTables.h:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFSigmaHadTables.h`

```text
PWGLF/DataModel/LFSigmaHadTables.h:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFSigmaHadTables.h:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFSigmaTables.h`

```text
PWGLF/DataModel/LFSigmaTables.h:19: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/DataModel/LFSigmaTables.h:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFSigmaTables.h:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFSigmaTables.h:23: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/DataModel/LFSigmaTables.h:24: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFSlimHeLambda.h`

```text
PWGLF/DataModel/LFSlimHeLambda.h:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFSlimHeLambda.h:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFSlimNucleiTables.h`

```text
PWGLF/DataModel/LFSlimNucleiTables.h:19: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFSlimNucleiTables.h:20: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFSlimStrangeTables.h`

```text
PWGLF/DataModel/LFSlimStrangeTables.h:12: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFSlimStrangeTables.h:13: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFSpincorrelationTables.h`

```text
PWGLF/DataModel/LFSpincorrelationTables.h:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/DataModel/LFSpincorrelationTables.h:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFStrangenessMLTables.h`

```text
PWGLF/DataModel/LFStrangenessMLTables.h:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFStrangenessMLTables.h:14: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFStrangenessMLTables.h:16: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFStrangenessPIDTables.h`

```text
PWGLF/DataModel/LFStrangenessPIDTables.h:30: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/DataModel/LFStrangenessPIDTables.h:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFhe3HadronTables.h`

```text
PWGLF/DataModel/LFhe3HadronTables.h:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/DataModel/LFhe3HadronTables.h:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/LFzdcSPtables.h`

```text
PWGLF/DataModel/LFzdcSPtables.h:15: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/LFzdcSPtables.h:16: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/DataModel/QC/strangenessTablesQC.h`

```text
PWGLF/DataModel/QC/strangenessTablesQC.h:19: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/QC/strangenessTablesQC.h:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/DataModel/Reduced3BodyTables.h`

```text
PWGLF/DataModel/Reduced3BodyTables.h:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/Reduced3BodyTables.h:23: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

#### `PWGLF/DataModel/ReducedDoublePhiTables.h`

```text
PWGLF/DataModel/ReducedDoublePhiTables.h:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/DataModel/ReducedDoublePhiTables.h:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/ReducedF1ProtonTables.h`

```text
PWGLF/DataModel/ReducedF1ProtonTables.h:24: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/DataModel/ReducedF1ProtonTables.h:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/ReducedHeptaQuarkTables.h`

```text
PWGLF/DataModel/ReducedHeptaQuarkTables.h:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/DataModel/ReducedHeptaQuarkTables.h:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/ReducedLambdaLambdaTables.h`

```text
PWGLF/DataModel/ReducedLambdaLambdaTables.h:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/DataModel/ReducedLambdaLambdaTables.h:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/SPCalibrationTables.h`

```text
PWGLF/DataModel/SPCalibrationTables.h:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/Vtx3BodyTables.h`

```text
PWGLF/DataModel/Vtx3BodyTables.h:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/DataModel/Vtx3BodyTables.h:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/ZDCCalTables.h`

```text
PWGLF/DataModel/ZDCCalTables.h:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/cascqaanalysis.h`

```text
PWGLF/DataModel/cascqaanalysis.h:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/DataModel/cascqaanalysis.h:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/DataModel/cascqaanalysis.h:29: Wrong include format for external header Math/Boost.h [wrong-format-external]
PWGLF/DataModel/cascqaanalysis.h:30: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/DataModel/cascqaanalysis.h:31: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `PWGLF/DataModel/kfStrangenessStudy.h`

```text
PWGLF/DataModel/kfStrangenessStudy.h:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/DataModel/kfStrangenessStudy.h:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/lambdaJetpolarization.h`

```text
PWGLF/DataModel/lambdaJetpolarization.h:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/DataModel/lambdaJetpolarization.h:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/DataModel/lambdaJetpolarization.h:29: Wrong include format for external header Math/Boost.h [wrong-format-external]
PWGLF/DataModel/lambdaJetpolarization.h:30: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/DataModel/lambdaJetpolarization.h:31: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `PWGLF/DataModel/mcCentrality.h`

```text
PWGLF/DataModel/mcCentrality.h:26: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/DataModel/mcCentrality.h:27: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/mcCentrality.h:28: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `PWGLF/DataModel/particleCompositionCorrectionTable.h`

```text
PWGLF/DataModel/particleCompositionCorrectionTable.h:21: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/DataModel/particleCompositionCorrectionTable.h:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/DataModel/spectraTOF.h`

```text
PWGLF/DataModel/spectraTOF.h:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/DataModel/spectraTOF.h:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/DataModel/spectraTOF.h:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/DataModel/spectraTOF.h:37: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/DataModel/spectraTOF.h:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/DataModel/spectraTOF.h:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/DataModel/spectraTOF.h:41: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Common/kinkBuilder.cxx`

```text
PWGLF/TableProducer/Common/kinkBuilder.cxx:24: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:25: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:26: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:27: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:28: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:29: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Common/kinkBuilder.cxx:34: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Common/lfTPCPID.cxx`

```text
PWGLF/TableProducer/Common/lfTPCPID.cxx:20: Wrong include format for external header TFile.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:21: Wrong include format for external header TSystem.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:22: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:23: Wrong include format for external header TGraph.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:24: Wrong include format for external header TList.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:28: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:29: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:35: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:36: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:37: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:38: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Common/lfTPCPID.cxx:39: Incomplete absolute path TableHelper.h to Common/Core/TableHelper.h [incomplete-absolute-path]
```

#### `PWGLF/TableProducer/Common/mcCentrality.cxx`

```text
PWGLF/TableProducer/Common/mcCentrality.cxx:22: Incomplete absolute path TableHelper.h to Common/Core/TableHelper.h [incomplete-absolute-path]
```

#### `PWGLF/TableProducer/Common/zdcvector.cxx`

```text
PWGLF/TableProducer/Common/zdcvector.cxx:29: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx`

```text
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:35: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:36: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:37: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:38: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:39: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:40: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:41: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:42: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:43: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:44: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:45: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:47: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorClusterStudies.cxx:48: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/LFTreeCreatorNuclei.cxx`

```text
PWGLF/TableProducer/Nuspex/LFTreeCreatorNuclei.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorNuclei.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorNuclei.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorNuclei.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorNuclei.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/LFTreeCreatorNuclei.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx`

```text
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:18: Incomplete absolute path TableHelper.h to Common/Core/TableHelper.h [incomplete-absolute-path]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:35: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:36: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:37: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:38: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:39: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:40: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:41: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:42: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:60: Wrong include format for external header KFPTrack.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:61: Wrong include format for external header KFPVertex.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:62: Wrong include format for external header KFParticle.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:63: Wrong include format for external header KFParticleBase.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/decay3bodybuilder.cxx:64: Wrong include format for external header KFVertex.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/ebyeMaker.cxx`

```text
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:31: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:32: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:33: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:34: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:35: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:36: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:37: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/ebyeMaker.cxx:44: Wrong include format for external header TFormula.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx`

```text
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:40: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:41: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:42: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:43: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:44: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:45: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:46: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:47: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:48: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:49: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:50: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:51: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/he3HadronFemto.cxx:52: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/hyhe4builder.cxx`

```text
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:30: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:34: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:42: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:43: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:44: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:45: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyhe4builder.cxx:46: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:16: Incomplete absolute path MetadataHelper.h to Common/Core/MetadataHelper.h [incomplete-absolute-path]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:35: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:36: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:37: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:38: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:39: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:40: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:41: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:42: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:43: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:44: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:45: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:46: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:47: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:48: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:60: Wrong include format for external header KFPTrack.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:61: Wrong include format for external header KFPVertex.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:62: Wrong include format for external header KFParticle.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:63: Wrong include format for external header KFParticleBase.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfRecoTask.cxx:64: Wrong include format for external header KFVertex.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hypKfTreeCreator.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:31: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:32: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:33: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:34: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:35: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:36: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:37: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:38: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:40: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:41: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperRecoTask.cxx:43: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:29: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:30: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:31: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:32: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:33: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:38: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:28: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:29: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:30: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:31: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:32: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:37: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:38: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:39: Incomplete absolute path PID/TPCPIDResponse.h to Common/Core/PID/TPCPIDResponse.h [incomplete-absolute-path]
PWGLF/TableProducer/Nuspex/lnnRecoTask.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/nucleiAntineutronCex.cxx`

```text
PWGLF/TableProducer/Nuspex/nucleiAntineutronCex.cxx:18: Wrong include format for project header PWGLF/DataModel/LFAntinCexTables.h [wrong-format-local]
PWGLF/TableProducer/Nuspex/nucleiAntineutronCex.cxx:20: Wrong include format for project header Common/DataModel/PIDResponseITS.h [wrong-format-local]
```

#### `PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx`

```text
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:43: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:44: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:45: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:46: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:47: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:48: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:49: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:50: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:51: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:52: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:53: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:54: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:56: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiFlowTree.cxx:57: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx`

```text
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:42: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:43: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:44: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:45: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:46: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:47: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:48: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:49: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:50: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:51: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:52: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/nucleiSpectra.cxx:53: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/particleCompositionCorrection.cxx`

```text
PWGLF/TableProducer/Nuspex/particleCompositionCorrection.cxx:16: Wrong include format for project header PWGLF/DataModel/particleCompositionCorrectionTable.h [wrong-format-local]
```

#### `PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx`

```text
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:27: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:28: Wrong include format for external header TOFBase/EventTimeMaker.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:42: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:43: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:44: Incomplete absolute path PID/ParamBase.h to Common/Core/PID/ParamBase.h [incomplete-absolute-path]
```

#### `PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx`

```text
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:17: Incomplete absolute path TableHelper.h to Common/Core/TableHelper.h [incomplete-absolute-path]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:34: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:35: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:36: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:37: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:38: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:39: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:40: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:41: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:42: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:58: Wrong include format for external header KFPTrack.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:59: Wrong include format for external header KFPVertex.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:60: Wrong include format for external header KFParticle.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:61: Wrong include format for external header KFParticleBase.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/reduced3bodyCreator.cxx:62: Wrong include format for external header KFVertex.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/spectraDerivedMaker.cxx`

```text
PWGLF/TableProducer/Nuspex/spectraDerivedMaker.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/spectraDerivedMaker.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/spectraDerivedMaker.cxx:35: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/spectraDerivedMaker.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/spectraDerivedMaker.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/spectraDerivedMaker.cxx:39: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx`

```text
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:38: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:39: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:40: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:41: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:42: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:43: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:44: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:45: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx`

```text
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:16: Incomplete absolute path MetadataHelper.h to Common/Core/MetadataHelper.h [incomplete-absolute-path]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:33: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:34: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:35: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:36: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:37: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:38: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:39: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:40: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:41: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:42: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:44: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:45: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Nuspex/trHeAnalysis.cxx:48: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/TableProducer/QC/flowQC.cxx`

```text
PWGLF/TableProducer/QC/flowQC.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:32: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:33: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:34: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:35: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:36: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:37: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:38: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:39: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:40: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:43: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/TableProducer/QC/flowQC.cxx:44: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/TableProducer/QC/nucleiQC.cxx`

```text
PWGLF/TableProducer/QC/nucleiQC.cxx:39: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:40: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:41: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:42: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:43: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:44: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:45: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:46: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:47: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:48: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:49: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:50: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:51: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:53: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:54: Wrong include format for external header TMCProcess.h [wrong-format-external]
PWGLF/TableProducer/QC/nucleiQC.cxx:55: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/TableProducer/QC/strangenessQC.cxx`

```text
PWGLF/TableProducer/QC/strangenessQC.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/QC/strangenessQC.cxx:25: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/QC/strangenessQC.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx`

```text
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:31: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:32: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Resonances/HeptaQuarktable.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/cksspinalignment.cxx`

```text
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:34: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:35: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:36: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:37: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:38: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:39: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:40: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:44: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:45: Wrong include format for external header Math/Vector2D.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:46: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/TableProducer/Resonances/cksspinalignment.cxx:47: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/doublephitable.cxx`

```text
PWGLF/TableProducer/Resonances/doublephitable.cxx:29: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Resonances/doublephitable.cxx:30: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/TableProducer/Resonances/doublephitable.cxx:31: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/doublephitable.cxx:32: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Resonances/doublephitable.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/doublephitable.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/doublephitable.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/doublephitable.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Resonances/doublephitable.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/f1protonInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/f1protonInitializer.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonInitializer.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonInitializer.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonInitializer.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonInitializer.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonInitializer.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx`

```text
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:31: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:32: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Resonances/f1protonreducedtable.cxx:38: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/filterf1proton.cxx`

```text
PWGLF/TableProducer/Resonances/filterf1proton.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:28: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:29: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:30: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:31: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:35: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Resonances/filterf1proton.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/resonanceInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:32: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:33: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:34: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:35: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:36: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:37: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:41: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:42: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceInitializer.cxx:43: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:43: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:44: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:45: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:46: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:47: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:48: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:49: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:50: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:51: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceMergeDF.cxx:52: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:32: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:33: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:34: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:35: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:36: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:37: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:38: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:39: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:40: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:29: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Resonances/resonanceTreeCreator.cxx:36: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stracentconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stracentconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stracentconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stracentconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stracentconverter2.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stracentconverter2.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stracentconverter2.cxx:14: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stracentconverter2.cxx:15: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautracksconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautracksconverter.cxx:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautracksconverter.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautracksconverter.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter2.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter2.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter2.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter2.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter3.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter3.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter3.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautracksextraconverter3.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter2.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter2.cxx:14: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter2.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautrackstofpidconverter2.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stradautrackstpcpidconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stradautrackstpcpidconverter.cxx:14: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautrackstpcpidconverter.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stradautrackstpcpidconverter.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2.cxx:14: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2.cxx:15: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2.cxx:16: Wrong include format for external header ReconstructionDataFormats/Vertex.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents2.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents2.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents2.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents2.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents3.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents3.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents3.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter2rawcents3.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter3.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter3.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter3.cxx:14: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter3.cxx:15: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter3.cxx:16: Wrong include format for external header ReconstructionDataFormats/Vertex.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter4.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter4.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter4.cxx:14: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter4.cxx:15: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx:13: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx:14: Wrong include format for external header DataFormatsParameters/AggregatedRunInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx:15: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx:16: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/straevselsconverter5.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stramccollisionconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stramccollisionconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stramccollisionconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stramccollisionconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stramccollisionconverter2.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stramccollisionconverter2.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stramccollisionconverter2.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stramccollisionconverter2.cxx:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/stramccollmultconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/stramccollmultconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stramccollmultconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/stramccollmultconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/strarawcentsconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/strarawcentsconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/strarawcentsconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/strarawcentsconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/strarawcentsconverter2v4.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/strarawcentsconverter2v4.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/strarawcentsconverter2v4.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/strarawcentsconverter2v4.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/strastampsconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/strastampsconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/strastampsconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/strastampsconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/v0coresconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/v0coresconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/v0coresconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/v0coresconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/v0coresconverter2.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/v0coresconverter2.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/v0coresconverter2.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/v0coresconverter2.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/v0mlscoresconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/v0mlscoresconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/v0mlscoresconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/v0mlscoresconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/Converters/zdcneutronsconverter.cxx`

```text
PWGLF/TableProducer/Strangeness/Converters/zdcneutronsconverter.cxx:11: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/zdcneutronsconverter.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/Converters/zdcneutronsconverter.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx`

```text
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:26: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:27: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/LambdaLambdatable.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:38: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:39: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:40: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:41: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:42: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:43: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:44: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:45: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeMLSelectionTreeCreator.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/cascadefinder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:42: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:43: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:44: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:45: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:46: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:47: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/cascadeflow.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:31: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:34: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadeflow.cxx:35: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:29: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcbuilder.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/cascademcfinder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:37: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:38: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:39: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:40: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:41: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:42: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:43: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:44: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademcfinder.cxx:45: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/cascademlselection.cxx`

```text
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:36: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:37: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:42: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascademlselection.cxx:43: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/cascadespawner.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadespawner.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadespawner.cxx:26: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadespawner.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadespawner.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascadespawner.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/cascqaanalysis.cxx`

```text
PWGLF/TableProducer/Strangeness/cascqaanalysis.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascqaanalysis.cxx:30: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascqaanalysis.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/cascqaanalysis.cxx:33: Wrong include format for external header TRandom2.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:26: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:27: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:28: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:29: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:30: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:31: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:36: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/doubleCascTreeCreator.cxx:38: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx`

```text
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:33: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/hStrangeCorrelationFilter.cxx:38: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:38: Incomplete absolute path EventSelectionParams.h to Common/CCDB/EventSelectionParams.h [incomplete-absolute-path]
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:39: Incomplete absolute path RCTSelectionFlags.h to Common/CCDB/RCTSelectionFlags.h [incomplete-absolute-path]
```

#### `PWGLF/TableProducer/Strangeness/lambdaJetpolarizationbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdaJetpolarizationbuilder.cxx:24: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaJetpolarizationbuilder.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaJetpolarizationbuilder.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaJetpolarizationbuilder.cxx:27: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaJetpolarizationbuilder.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:39: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:40: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:41: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:42: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:43: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:44: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:45: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:46: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeroMLSelectionTreeCreator.cxx:47: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:42: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:43: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:44: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:45: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:46: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:47: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:48: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:49: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerofinder.cxx:50: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:29: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcbuilder.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:38: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:39: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:40: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:41: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:42: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:43: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:44: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:45: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:46: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:47: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromcfinder.cxx:49: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:36: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:37: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:42: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzeromlselection.cxx:43: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/lambdakzerospawner.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdakzerospawner.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerospawner.cxx:26: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerospawner.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerospawner.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdakzerospawner.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:32: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:33: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:38: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:42: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:43: Wrong include format for external header Math/Vector2D.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:44: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/lambdaspincorrelation.cxx:45: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx`

```text
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:32: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:33: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:38: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/phiStrangeCorrelator.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/sigma0builder.cxx`

```text
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:38: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:39: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:40: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:41: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:42: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigma0builder.cxx:46: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/sigmaHadCorr.cxx`

```text
PWGLF/TableProducer/Strangeness/sigmaHadCorr.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaHadCorr.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaHadCorr.cxx:26: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/sigmaminustask.cxx`

```text
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:23: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:24: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:25: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:26: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:27: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:30: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/sigmaminustask.cxx:31: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/stCollIds.cxx`

```text
PWGLF/TableProducer/Strangeness/stCollIds.cxx:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/stCollIds.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/stCollIds.cxx:19: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/stCollIds.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/stracents.cxx`

```text
PWGLF/TableProducer/Strangeness/stracents.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/stracents.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/stracents.cxx:28: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/stracents.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/stracents.cxx:34: Incomplete absolute path MetadataHelper.h to Common/Core/MetadataHelper.h [incomplete-absolute-path]
PWGLF/TableProducer/Strangeness/stracents.cxx:35: Incomplete absolute path TableHelper.h to Common/Core/TableHelper.h [incomplete-absolute-path]
PWGLF/TableProducer/Strangeness/stracents.cxx:36: Wrong include format for external header TList.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx`

```text
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:29: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:30: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:31: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:32: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:33: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangeTreeCreator.cxx:38: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:33: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:34: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:35: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:36: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:37: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:38: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:39: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:40: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:41: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:42: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:43: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:44: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:45: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:46: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangederivedbuilder.cxx:47: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:35: Incomplete absolute path TableHelper.h to Common/Core/TableHelper.h [incomplete-absolute-path]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:46: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:47: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:48: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:49: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:50: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:51: Wrong include format for external header Framework/DataSpecUtils.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenessbuilder.cxx:52: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx`

```text
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:26: Incomplete absolute path TableHelper.h to Common/Core/TableHelper.h [incomplete-absolute-path]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:40: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:41: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:42: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:43: Wrong include format for external header DataFormatsCalibration/MeanVertexObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:44: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:45: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:46: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:47: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:48: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:49: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:50: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:51: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:52: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:53: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/strangenesstofpid.cxx:54: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/v0qaanalysis.cxx`

```text
PWGLF/TableProducer/Strangeness/v0qaanalysis.cxx:29: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/v0qaanalysis.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/v0qaanalysis.cxx:31: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/v0qaanalysis.cxx:46: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/v0selector.cxx`

```text
PWGLF/TableProducer/Strangeness/v0selector.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/v0selector.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/v0selector.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/v0selector.cxx:24: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/TableProducer/Strangeness/v0selector.cxx:26: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

#### `PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:29: Wrong include format for external header CommonConstants/GeomConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:30: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:31: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:32: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:33: Wrong include format for external header Field/MagneticField.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:37: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:38: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:39: Wrong include format for external header Framework/RuntimeError.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:41: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:42: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:43: Wrong include format for external header ReconstructionDataFormats/TrackFwd.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:44: Wrong include format for external header ReconstructionDataFormats/TrackParametrization.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:46: Wrong include format for external header Math/MatrixFunctions.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:47: Wrong include format for external header Math/SMatrix.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:48: Wrong include format for external header Math/SVector.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:49: Wrong include format for external header TFile.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/PseudorapidityDensityMFT.cxx:50: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:34: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:35: Wrong include format for external header DataFormatsFIT/Triggers.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:36: Wrong include format for external header DetectorsCommonDataFormats/AlignParam.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:37: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:38: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:39: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:40: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:42: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:43: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:44: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:45: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:51: Wrong include format for external header TEfficiency.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/flattenictyPikp.cxx:52: Wrong include format for external header THashList.h [wrong-format-external]
```

#### `PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:32: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:36: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:37: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:39: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/heavyionMultiplicity.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:33: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:34: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:38: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:39: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:41: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/nchStudypp.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:31: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:35: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:38: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/ptmultCorr.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:31: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:35: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:38: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/studyPnch.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:26: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:27: Wrong include format for external header CommonConstants/ZDCConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:32: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:34: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/uccZdc.cxx:38: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/AntiNucleiTask.cxx`

```text
PWGLF/Tasks/Nuspex/AntiNucleiTask.cxx:24: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntiNucleiTask.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntiNucleiTask.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntiNucleiTask.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntiNucleiTask.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx`

```text
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:23: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:24: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:25: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:26: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:27: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:31: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:33: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:35: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:36: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/AntimatterAbsorptionHMPID.cxx:38: Wrong include format for external header ReconstructionDataFormats/TrackParametrization.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx`

```text
PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx:32: Wrong include format for external header Framework/AnalysisHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/DeuteronInJetsTrgPt.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx`

```text
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:37: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:42: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:44: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:45: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/LFNucleiBATask.cxx:47: Wrong include format for external header TMCProcess.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx`

```text
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:35: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiEfficiencyTask.cxx:39: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/NucleiHistTask.cxx`

```text
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:35: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:36: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:38: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/NucleiHistTask.cxx:40: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/QAHistTask.cxx`

```text
PWGLF/Tasks/Nuspex/QAHistTask.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QAHistTask.cxx:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QAHistTask.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QAHistTask.cxx:26: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QAHistTask.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QAHistTask.cxx:28: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QAHistTask.cxx:30: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/QCspectraTPC.cxx`

```text
PWGLF/Tasks/Nuspex/QCspectraTPC.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QCspectraTPC.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QCspectraTPC.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QCspectraTPC.cxx:26: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QCspectraTPC.cxx:27: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QCspectraTPC.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QCspectraTPC.cxx:29: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/QCspectraTPC.cxx:31: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx`

```text
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:35: Wrong include format for external header TPDGCode.h [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:36: Wrong include format for external header TVector3.h [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:38: Wrong include format for external header fastjet/AreaDefinition.hh [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:39: Wrong include format for external header fastjet/ClusterSequenceArea.hh [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:40: Wrong include format for external header fastjet/GhostedAreaSpec.hh [wrong-format-external]
PWGLF/Tasks/Nuspex/angularCorrelationsInJets.cxx:41: Wrong include format for external header fastjet/PseudoJet.hh [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/antinucleiInJets.cxx`

```text
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:36: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:37: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:38: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:39: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:40: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:41: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:42: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:43: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:44: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:45: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:46: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:47: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:48: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:49: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:50: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/antinucleiInJets.cxx:52: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx`

```text
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:31: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:35: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:38: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGLF/Tasks/Nuspex/chargedparticleRaa.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:31: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:32: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:37: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/dedxPidAnalysis.cxx:41: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/deutRtTask.cxx`

```text
PWGLF/Tasks/Nuspex/deutRtTask.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/deutRtTask.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/deutRtTask.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/deutRtTask.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/deutRtTask.cxx:27: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/deutRtTask.cxx:29: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx`

```text
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:28: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:29: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:30: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:34: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:35: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:37: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:38: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:39: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:41: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hadronnucleicorrelation.cxx:44: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/helium_flow.cxx`

```text
PWGLF/Tasks/Nuspex/helium_flow.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:27: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:29: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:31: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:32: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/Tasks/Nuspex/helium_flow.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/hyhe4analysis.cxx`

```text
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:30: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:34: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:42: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:43: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:44: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:45: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hyhe4analysis.cxx:46: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx`

```text
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:32: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:33: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:34: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:35: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:36: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:37: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:38: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:39: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/hypertritonAnalysis.cxx:41: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/identifiedraa.cxx`

```text
PWGLF/Tasks/Nuspex/identifiedraa.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/identifiedraa.cxx:47: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx`

```text
PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx:13: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx:14: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx:15: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx:20: Wrong include format for external header TPDGCode.h [wrong-format-external]
PWGLF/Tasks/Nuspex/mcspectraefficiency.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/multiplicityPt.cxx`

```text
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:32: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:33: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:38: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:39: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:40: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/multiplicityPt.cxx:44: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/neutronSkin.cxx`

```text
PWGLF/Tasks/Nuspex/neutronSkin.cxx:30: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/Nuspex/neutronSkin.cxx:31: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Nuspex/neutronSkin.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/neutronSkin.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/neutronSkin.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/neutronSkin.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/nucleiEbye.cxx`

```text
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiEbye.cxx:26: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx`

```text
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:21: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:22: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:23: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:24: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:25: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:26: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:27: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:29: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:31: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:33: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:34: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleiFromHypertritonMap.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx`

```text
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:27: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:29: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:31: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:32: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nuclei_in_toward_transv_regions.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx`

```text
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:31: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:32: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:33: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:34: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:39: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/Tasks/Nuspex/nucleitpcpbpb.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/piKpRAA.cxx`

```text
PWGLF/Tasks/Nuspex/piKpRAA.cxx:33: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:34: Wrong include format for external header CommonConstants/ZDCConstants.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:35: Wrong include format for external header DataFormatsParameters/GRPLHCIFData.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:36: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:37: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:42: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:44: Wrong include format for external header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:45: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:48: Wrong include format for external header TMCProcess.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:49: Wrong include format for external header TPDGCode.h [wrong-format-external]
PWGLF/Tasks/Nuspex/piKpRAA.cxx:50: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx`

```text
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:24: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:25: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:26: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:27: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:28: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:29: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:34: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:39: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:40: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:42: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:43: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:44: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:45: Wrong include format for external header TPDGCode.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraKinkPiKa.cxx:46: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/spectraTOF.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTOF.cxx:39: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:40: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:41: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:42: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOF.cxx:46: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:34: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:36: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTOFRun2.cxx:38: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/spectraTPC.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPC.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:29: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:30: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPC.cxx:44: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPCPiKaPr.cxx:26: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/spectraTPCtiny.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPCtiny.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPCtiny.cxx:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPCtiny.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPCtiny.cxx:26: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Nuspex/spectraTPCtinyPiKaPr.cxx`

```text
PWGLF/Tasks/Nuspex/spectraTPCtinyPiKaPr.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPCtinyPiKaPr.cxx:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPCtinyPiKaPr.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Nuspex/spectraTPCtinyPiKaPr.cxx:26: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/efficiencyQA.cxx`

```text
PWGLF/Tasks/QC/efficiencyQA.cxx:18: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:19: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:20: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:21: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:22: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:23: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/efficiencyQA.cxx:28: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/findableStudy.cxx`

```text
PWGLF/Tasks/QC/findableStudy.cxx:37: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/QC/findableStudy.cxx:38: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/QC/findableStudy.cxx:39: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/QC/findableStudy.cxx:40: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Tasks/QC/findableStudy.cxx:41: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/QC/findableStudy.cxx:42: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/findableStudy.cxx:43: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/findableStudy.cxx:44: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/findableStudy.cxx:45: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/findableStudy.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/hypertriton3bodyQa.cxx`

```text
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:30: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:31: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:32: Wrong include format for external header CommonDataFormat/IRFrame.h [wrong-format-external]
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:33: Wrong include format for external header CommonDataFormat/InteractionRecord.h [wrong-format-external]
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:38: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/kfPerformanceStudy.cxx`

```text
PWGLF/Tasks/QC/kfPerformanceStudy.cxx:26: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/kfPerformanceStudy.cxx:27: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/kfPerformanceStudy.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/kfPerformanceStudy.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/kfPerformanceStudy.cxx:30: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/kfStrangenessStudy.cxx`

```text
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:25: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:33: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:34: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:35: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:36: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/QC/kfStrangenessStudy.cxx:37: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx`

```text
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:21: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:27: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingQA.cxx:29: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/lfITSTPCMatchingSecondaryTracksQA.cxx`

```text
PWGLF/Tasks/QC/lfITSTPCMatchingSecondaryTracksQA.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingSecondaryTracksQA.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingSecondaryTracksQA.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingSecondaryTracksQA.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/lfITSTPCMatchingSecondaryTracksQA.cxx:32: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/lfpidqa.cxx`

```text
PWGLF/Tasks/QC/lfpidqa.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/lfpidqa.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/lfpidqa.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/lfpidqa.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/QC/lfpidqa.cxx:33: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/QC/lfpidqa.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/lfpropStudy.cxx`

```text
PWGLF/Tasks/QC/lfpropStudy.cxx:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/lfpropStudy.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/lfpropStudy.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/lfpropStudy.cxx:29: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/QC/lfpropStudy.cxx:30: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/QC/lfpropStudy.cxx:32: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/mcParticlePrediction.cxx`

```text
PWGLF/Tasks/QC/mcParticlePrediction.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:22: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:23: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:30: Wrong include format for external header CommonConstants/LHCConstants.h [wrong-format-external]
PWGLF/Tasks/QC/mcParticlePrediction.cxx:32: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/mcSignalLoss.cxx`

```text
PWGLF/Tasks/QC/mcSignalLoss.cxx:37: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/Tasks/QC/mcSignalLoss.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/mcSignalLoss.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/mcSignalLoss.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/mcSignalLoss.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/QC/mcSignalLoss.cxx:42: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/QC/mcSignalLoss.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/mcSignalLoss.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/mcinelgt0.cxx`

```text
PWGLF/Tasks/QC/mcinelgt0.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/mcinelgt0.cxx:13: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/mcinelgt0.cxx:14: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/QC/mcinelgt0.cxx:15: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/resonanceqa.cxx`

```text
PWGLF/Tasks/QC/resonanceqa.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/QC/resonanceqa.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/resonanceqa.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/resonanceqa.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/resonanceqa.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/QC/resonanceqa.cxx:33: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/QC/resonanceqa.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/resonanceqa.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/stqa.cxx`

```text
PWGLF/Tasks/QC/stqa.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/stqa.cxx:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/stqa.cxx:14: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/QC/stqa.cxx:15: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/stqa.cxx:18: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/straRecoStudy.cxx`

```text
PWGLF/Tasks/QC/straRecoStudy.cxx:35: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/QC/straRecoStudy.cxx:36: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/QC/straRecoStudy.cxx:37: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/QC/straRecoStudy.cxx:38: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Tasks/QC/straRecoStudy.cxx:39: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/QC/straRecoStudy.cxx:40: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/straRecoStudy.cxx:41: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/straRecoStudy.cxx:42: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/straRecoStudy.cxx:43: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/straRecoStudy.cxx:44: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/strangederivedqa.cxx`

```text
PWGLF/Tasks/QC/strangederivedqa.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/strangederivedqa.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/strangederivedqa.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/strangederivedqa.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/strangederivedqa.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/QC/strangederivedqa.cxx:34: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/strangenessQCPP.cxx`

```text
PWGLF/Tasks/QC/strangenessQCPP.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessQCPP.cxx:23: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessQCPP.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/strangenessTrackingQC.cxx`

```text
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:19: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:20: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:21: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:22: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:23: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:24: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:25: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:26: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:27: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:29: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:35: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/QC/strangenessTrackingQC.cxx:36: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/strangepidqa.cxx`

```text
PWGLF/Tasks/QC/strangepidqa.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/strangepidqa.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/strangepidqa.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/strangepidqa.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/strangepidqa.cxx:31: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/strderivedGenQA.cxx`

```text
PWGLF/Tasks/QC/strderivedGenQA.cxx:33: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/QC/strderivedGenQA.cxx:34: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/QC/strderivedGenQA.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/strderivedGenQA.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/strderivedGenQA.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/strderivedGenQA.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/strderivedGenQA.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/tpc_dEdx_postcalibration.cxx`

```text
PWGLF/Tasks/QC/tpc_dEdx_postcalibration.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/tpc_dEdx_postcalibration.cxx:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/tpc_dEdx_postcalibration.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/tpc_dEdx_postcalibration.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/tpc_dEdx_postcalibration.cxx:29: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/tpc_dedx_qa.cxx`

```text
PWGLF/Tasks/QC/tpc_dedx_qa.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/tpc_dedx_qa.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/tpc_dedx_qa.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/tpc_dedx_qa.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/tpc_dedx_qa.cxx:31: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/trackchecks.cxx`

```text
PWGLF/Tasks/QC/trackchecks.cxx:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/trackchecks.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/trackchecks.cxx:19: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/QC/trackchecks.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/trackedCascadeProperties.cxx`

```text
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:32: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:33: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:34: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:39: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/QC/trackedCascadeProperties.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/v0assoqa.cxx`

```text
PWGLF/Tasks/QC/v0assoqa.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/QC/v0assoqa.cxx:29: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/QC/v0assoqa.cxx:30: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/QC/v0assoqa.cxx:31: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Tasks/QC/v0assoqa.cxx:32: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/QC/v0assoqa.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/v0assoqa.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/v0assoqa.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/v0assoqa.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/v0assoqa.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/v0cascadesqa.cxx`

```text
PWGLF/Tasks/QC/v0cascadesqa.cxx:37: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/QC/v0cascadesqa.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/QC/v0cascadesqa.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/v0cascadesqa.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/v0cascadesqa.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/QC/v0cascadesqa.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/vertexQA.cxx`

```text
PWGLF/Tasks/QC/vertexQA.cxx:19: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/QC/vertexQA.cxx:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/QC/vertexQA.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/QC/vertexQA.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx`

```text
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:35: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:36: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:37: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:38: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:39: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:40: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:41: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:42: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:43: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:44: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:45: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:46: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:47: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:48: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:49: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:51: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:52: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:53: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:54: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:55: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Resonances/chargedkstaranalysis.cxx:56: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/chk892Flow.cxx`

```text
PWGLF/Tasks/Resonances/chk892Flow.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:32: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:33: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:34: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:35: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:36: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:37: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:41: Wrong include format for external header Framework/EndOfStreamContext.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:42: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:43: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:44: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:45: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:46: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:47: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:49: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:50: Wrong include format for external header Math/RotationZ.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:51: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:52: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:53: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:54: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892Flow.cxx:55: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/chk892pp.cxx`

```text
PWGLF/Tasks/Resonances/chk892pp.cxx:42: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:43: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:44: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:45: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:46: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:47: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:48: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:49: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:50: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:51: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:52: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:53: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:54: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:55: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:56: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:57: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:59: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:60: Wrong include format for external header Math/RotationZ.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:61: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:62: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:63: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:64: Wrong include format for external header TParticlePDG.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:65: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Resonances/chk892pp.cxx:66: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/cksspinalignder.cxx`

```text
PWGLF/Tasks/Resonances/cksspinalignder.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/cksspinalignder.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/cksspinalignder.cxx:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/cksspinalignder.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/cksspinalignder.cxx:26: Wrong include format for external header Framework/BinningPolicy.h [wrong-format-external]
PWGLF/Tasks/Resonances/cksspinalignder.cxx:27: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/cksspinalignder.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/cksspinalignder.cxx:54: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/cksspinalignder.cxx:55: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/deltaanalysis.cxx`

```text
PWGLF/Tasks/Resonances/deltaanalysis.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:28: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:33: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/deltaanalysis.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/doubleResonanceScan.cxx`

```text
PWGLF/Tasks/Resonances/doubleResonanceScan.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/doubleResonanceScan.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/doubleResonanceScan.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/doubleResonanceScan.cxx:26: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/doubleResonanceScan.cxx:27: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/doublephimeson.cxx`

```text
PWGLF/Tasks/Resonances/doublephimeson.cxx:20: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/doublephimeson.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/doublephimeson.cxx:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/doublephimeson.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/doublephimeson.cxx:24: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/doublephimeson.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/f0980analysis.cxx`

```text
PWGLF/Tasks/Resonances/f0980analysis.cxx:26: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980analysis.cxx:27: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980analysis.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980analysis.cxx:29: Wrong include format for external header Framework/AnalysisHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980analysis.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980analysis.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980analysis.cxx:33: Wrong include format for external header Math/LorentzVector.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980analysis.cxx:34: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980analysis.cxx:35: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx`

```text
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:39: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:40: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:41: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:42: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:43: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:44: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:45: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:46: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:47: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:48: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:49: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:50: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:51: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:52: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:56: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:57: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:58: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:59: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:60: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Resonances/f0980pbpbanalysis.cxx:61: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/f1protoncorrelation.cxx`

```text
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:20: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:21: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:23: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:24: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:28: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/f1protoncorrelation.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/heptaquark.cxx`

```text
PWGLF/Tasks/Resonances/heptaquark.cxx:19: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/heptaquark.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/heptaquark.cxx:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/heptaquark.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/heptaquark.cxx:23: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/heptaquark.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/higherMassResonances.cxx`

```text
PWGLF/Tasks/Resonances/higherMassResonances.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:35: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:39: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:40: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:41: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:42: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/higherMassResonances.cxx:43: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/highmasslambda.cxx`

```text
PWGLF/Tasks/Resonances/highmasslambda.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:29: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:30: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:35: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:36: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:38: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:40: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:41: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:42: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:43: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:44: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:65: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:66: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambda.cxx:67: Wrong include format for external header ReconstructionDataFormats/V0.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/highmasslambdasvx.cxx`

```text
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:29: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:30: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:31: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:32: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:33: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:38: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:39: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:41: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:43: Wrong include format for external header ReconstructionDataFormats/V0.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:45: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:46: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:47: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:48: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/highmasslambdasvx.cxx:49: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/initializereventqa.cxx`

```text
PWGLF/Tasks/Resonances/initializereventqa.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/initializereventqa.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/initializereventqa.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/initializereventqa.cxx:39: Wrong include format for external header TRandom2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/k1AnalysisMicro.cxx`

```text
PWGLF/Tasks/Resonances/k1AnalysisMicro.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1AnalysisMicro.cxx:23: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1AnalysisMicro.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1AnalysisMicro.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1AnalysisMicro.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/k1analysis.cxx`

```text
PWGLF/Tasks/Resonances/k1analysis.cxx:42: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:43: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:44: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:45: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:46: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:47: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:48: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:49: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:50: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:51: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:52: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:53: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:54: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:55: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:56: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:57: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:59: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:60: Wrong include format for external header Math/RotationZ.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:61: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:62: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:63: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:64: Wrong include format for external header TParticlePDG.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:65: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Resonances/k1analysis.cxx:66: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/k892SpherocityAnalysis.cxx`

```text
PWGLF/Tasks/Resonances/k892SpherocityAnalysis.cxx:21: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892SpherocityAnalysis.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892SpherocityAnalysis.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892SpherocityAnalysis.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/k892analysis.cxx`

```text
PWGLF/Tasks/Resonances/k892analysis.cxx:25: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysis.cxx:26: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysis.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysis.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysis.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysis.cxx:31: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysis.cxx:32: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/k892analysispbpb.cxx`

```text
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:25: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:26: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:30: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:31: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892analysispbpb.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/k892hadronphoton.cxx`

```text
PWGLF/Tasks/Resonances/k892hadronphoton.cxx:36: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892hadronphoton.cxx:37: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892hadronphoton.cxx:38: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892hadronphoton.cxx:39: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892hadronphoton.cxx:40: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892hadronphoton.cxx:41: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892hadronphoton.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/k892pmanalysis.cxx`

```text
PWGLF/Tasks/Resonances/k892pmanalysis.cxx:23: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892pmanalysis.cxx:24: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892pmanalysis.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892pmanalysis.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/k892pmanalysis.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx`

```text
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:30: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:35: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:39: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:40: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:41: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:42: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/kaonkaonanalysis.cxx:43: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/kshortlambda.cxx`

```text
PWGLF/Tasks/Resonances/kshortlambda.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:29: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:30: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:31: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:33: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:35: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:36: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:37: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:38: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/kshortlambda.cxx:39: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/kstar0analysis.cxx`

```text
PWGLF/Tasks/Resonances/kstar0analysis.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar0analysis.cxx:23: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar0analysis.cxx:24: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar0analysis.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar0analysis.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar0analysis.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar0analysis.cxx:28: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/kstar892LightIon.cxx`

```text
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:29: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:30: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:35: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:36: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:38: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:40: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:41: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:42: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892LightIon.cxx:43: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/kstar892analysis.cxx`

```text
PWGLF/Tasks/Resonances/kstar892analysis.cxx:25: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:26: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:27: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:28: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstar892analysis.cxx:31: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/kstarFlowv1.cxx`

```text
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:42: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:43: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:44: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:45: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:46: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:47: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:48: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:49: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:50: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:51: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:52: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:53: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:55: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:56: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:57: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:58: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarFlowv1.cxx:59: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/kstarInOO.cxx`

```text
PWGLF/Tasks/Resonances/kstarInOO.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarInOO.cxx:23: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarInOO.cxx:24: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarInOO.cxx:25: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarInOO.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarInOO.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarInOO.cxx:28: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/kstarpbpb.cxx`

```text
PWGLF/Tasks/Resonances/kstarpbpb.cxx:26: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:27: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:29: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:30: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:35: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:39: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:40: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:41: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:42: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarpbpb.cxx:43: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/kstarqa.cxx`

```text
PWGLF/Tasks/Resonances/kstarqa.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:32: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:33: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:34: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:35: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:38: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:42: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:43: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:44: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/kstarqa.cxx:45: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/lambda1405analysis.cxx`

```text
PWGLF/Tasks/Resonances/lambda1405analysis.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1405analysis.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1405analysis.cxx:26: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/lambda1520SpherocityAnalysis.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520SpherocityAnalysis.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520SpherocityAnalysis.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520SpherocityAnalysis.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520SpherocityAnalysis.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx:20: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520_PbPb.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/lambda1520analysis.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:16: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:17: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:18: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysis.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:37: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:38: Wrong include format for external header TPDGCode.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:39: Wrong include format for external header TRandom.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinOO.cxx:40: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx`

```text
PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx:26: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx:29: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx:30: Wrong include format for external header TPDGCode.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambda1520analysisinpp.cxx:31: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/lambdav2.cxx`

```text
PWGLF/Tasks/Resonances/lambdav2.cxx:14: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:15: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:16: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:17: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:18: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:48: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:49: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:50: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:51: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:52: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:53: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:54: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:55: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:56: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:57: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:58: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/lambdav2.cxx:59: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/lstarpbpbv2.cxx`

```text
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:26: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:27: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:28: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:29: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:35: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:39: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:40: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:41: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:42: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/lstarpbpbv2.cxx:43: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/omega2012Analysis.cxx`

```text
PWGLF/Tasks/Resonances/omega2012Analysis.cxx:23: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/omega2012Analysis.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/omega2012Analysis.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/omega2012Analysis.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phi1020SpherocityAnalysis.cxx`

```text
PWGLF/Tasks/Resonances/phi1020SpherocityAnalysis.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020SpherocityAnalysis.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020SpherocityAnalysis.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020SpherocityAnalysis.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phi1020analysis.cxx`

```text
PWGLF/Tasks/Resonances/phi1020analysis.cxx:26: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020analysis.cxx:27: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020analysis.cxx:28: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020analysis.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020analysis.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020analysis.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020analysis.cxx:32: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/phi1020analysis.cxx:40: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phianalysis.cxx`

```text
PWGLF/Tasks/Resonances/phianalysis.cxx:23: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysis.cxx:24: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysis.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysis.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysis.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:27: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisTHnSparse.cxx:29: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phianalysisrun3.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:33: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx`

```text
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:29: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:30: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:35: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:36: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:38: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:40: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:41: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:42: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:43: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/phianalysisrun3_PbPb.cxx:44: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phipbpb.cxx`

```text
PWGLF/Tasks/Resonances/phipbpb.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:29: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:30: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:31: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:32: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:37: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:38: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:42: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:43: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:44: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:45: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/phipbpb.cxx:46: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx`

```text
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:26: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:27: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:28: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:29: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:33: Wrong include format for external header Framework/ConfigParamSpec.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:35: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:36: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:38: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:40: Wrong include format for external header ReconstructionDataFormats/V0.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:42: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:43: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:44: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:45: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/phispectrapbpbqa.cxx:46: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phitutorial.cxx`

```text
PWGLF/Tasks/Resonances/phitutorial.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial.cxx:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial.cxx:26: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phitutorial_step0.cxx`

```text
PWGLF/Tasks/Resonances/phitutorial_step0.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step0.cxx:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step0.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step0.cxx:26: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phitutorial_step1.cxx`

```text
PWGLF/Tasks/Resonances/phitutorial_step1.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step1.cxx:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step1.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step1.cxx:26: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phitutorial_step2.cxx`

```text
PWGLF/Tasks/Resonances/phitutorial_step2.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step2.cxx:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step2.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step2.cxx:26: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/phitutorial_step3.cxx`

```text
PWGLF/Tasks/Resonances/phitutorial_step3.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step3.cxx:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step3.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/phitutorial_step3.cxx:26: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/rho770analysis.cxx`

```text
PWGLF/Tasks/Resonances/rho770analysis.cxx:27: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/rho770analysis.cxx:28: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Resonances/rho770analysis.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/rho770analysis.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/rho770analysis.cxx:31: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/rho770analysis.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/rho770analysis.cxx:35: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/rhoanalysis.cxx`

```text
PWGLF/Tasks/Resonances/rhoanalysis.cxx:18: Incomplete absolute path RecoDecay.h to Common/Core/RecoDecay.h [incomplete-absolute-path]
PWGLF/Tasks/Resonances/rhoanalysis.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/rhoanalysis.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/rhoanalysis.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/rhoanalysis.cxx:31: Wrong include format for external header Framework/DataProcessorSpec.h [wrong-format-external]
PWGLF/Tasks/Resonances/rhoanalysis.cxx:32: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/rhoanalysis.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/rsnanalysis.cxx`

```text
PWGLF/Tasks/Resonances/rsnanalysis.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/rsnanalysis.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/rsnanalysis.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/rsnanalysis.cxx:26: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/sigma.cxx`

```text
PWGLF/Tasks/Resonances/sigma.cxx:25: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Resonances/sigma.cxx:26: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Resonances/sigma.cxx:27: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/sigma.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/sigma.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Resonances/sigma.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/sigma.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Resonances/sigma.cxx:32: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Resonances/sigma.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/sigma.cxx:34: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/xi1530Analysis.cxx`

```text
PWGLF/Tasks/Resonances/xi1530Analysis.cxx:23: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysis.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysis.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysis.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx`

```text
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:25: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:26: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:28: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:31: Wrong include format for external header Math/RotationZ.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:32: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:33: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1530Analysisqa.cxx:34: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Resonances/xi1820Analysis.cxx`

```text
PWGLF/Tasks/Resonances/xi1820Analysis.cxx:24: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1820Analysis.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1820Analysis.cxx:26: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Resonances/xi1820Analysis.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx`

```text
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:30: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:31: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:35: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeAnalysisLightIonsDerivedData.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/cascadeanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/cascadeanalysis.cxx:41: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeanalysis.cxx:42: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeanalysis.cxx:43: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeanalysis.cxx:44: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeanalysis.cxx:45: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/cascadeanalysisMC.cxx`

```text
PWGLF/Tasks/Strangeness/cascadeanalysisMC.cxx:44: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeanalysisMC.cxx:45: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeanalysisMC.cxx:46: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeanalysisMC.cxx:47: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadeanalysisMC.cxx:48: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/cascadecorrelations.cxx`

```text
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:29: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:30: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:33: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:35: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/cascpolsp.cxx`

```text
PWGLF/Tasks/Strangeness/cascpolsp.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:29: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:30: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:31: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:35: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:37: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:41: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:42: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:43: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:44: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpolsp.cxx:45: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/cascpostprocessing.cxx`

```text
PWGLF/Tasks/Strangeness/cascpostprocessing.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpostprocessing.cxx:26: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpostprocessing.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:16: Incomplete absolute path MetadataHelper.h to Common/Core/MetadataHelper.h [incomplete-absolute-path]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:32: Wrong include format for external header CommonConstants/LHCConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:33: Wrong include format for external header DataFormatsFT0/Digit.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:34: Wrong include format for external header DataFormatsParameters/AggregatedRunInfo.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:35: Wrong include format for external header DataFormatsParameters/GRPECSObject.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:36: Wrong include format for external header DataFormatsParameters/GRPLHCIFData.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:37: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:38: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:39: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:40: Wrong include format for external header Framework/ConfigParamSpec.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:41: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:42: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:43: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:44: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:45: Wrong include format for external header ITSMFTBase/DPLAlpideParam.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedcascadeanalysis.cxx:46: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:46: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:47: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:48: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:49: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:50: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:51: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:52: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedlambdakzeroanalysis.cxx:53: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:28: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:31: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:32: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/derivedupcanalysis.cxx:34: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:33: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:34: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:36: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:37: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:38: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hStrangeCorrelation.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/hyperon-reco-test.cxx`

```text
PWGLF/Tasks/Strangeness/hyperon-reco-test.cxx:21: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hyperon-reco-test.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hyperon-reco-test.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hyperon-reco-test.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hyperon-reco-test.cxx:25: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hyperon-reco-test.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hyperon-reco-test.cxx:27: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Strangeness/hyperon-reco-test.cxx:29: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/k0_mixed_events.cxx`

```text
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:29: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:30: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:31: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:32: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:35: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:36: Wrong include format for external header Framework/Expressions.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:37: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:38: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:39: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/k0_mixed_events.cxx:41: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:30: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:33: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:36: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:37: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:38: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaJetpolarization.cxx:39: Wrong include format for external header TProfile2D.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:24: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:25: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:26: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:27: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:28: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:29: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:33: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:34: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:35: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:36: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:37: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:39: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:40: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:41: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:42: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:43: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:44: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaTwoPartPolarization.cxx:45: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/lambdak0seff.cxx`

```text
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:29: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:30: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:31: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:35: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:37: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:41: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:42: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:43: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:44: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0seff.cxx:45: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx`

```text
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:29: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:31: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:32: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdak0sflattenicity.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx`

```text
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:34: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdakzeroanalysisMC.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/lambdalambda.cxx`

```text
PWGLF/Tasks/Strangeness/lambdalambda.cxx:26: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:27: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:28: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:29: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:30: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:32: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:35: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:36: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:37: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:41: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:42: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:43: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:44: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:45: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:46: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdalambda.cxx:47: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/lambdapolarization.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:27: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:28: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:29: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:30: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:31: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:35: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:37: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:38: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:39: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:40: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:42: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:43: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:44: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:45: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:46: Wrong include format for external header TLorentzVector.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:47: Wrong include format for external header TRandom3.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolarization.cxx:48: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/lambdapolsp.cxx`

```text
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:29: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:30: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:31: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:32: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:33: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:35: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:37: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:41: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:42: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:43: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:44: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdapolsp.cxx:45: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:21: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:25: Wrong include format for external header Framework/BinningPolicy.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:26: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:55: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:56: Wrong include format for external header CCDB/CcdbApi.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/nonPromptCascade.cxx`

```text
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:26: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:27: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:28: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:29: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:30: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:31: Wrong include format for external header DetectorsVertexing/PVertexer.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:32: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:37: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:39: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:40: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:41: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:42: Wrong include format for external header ReconstructionDataFormats/Vertex.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:44: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:45: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:46: Wrong include format for external header THnSparse.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:47: Wrong include format for external header TParticlePDG.h [wrong-format-external]
PWGLF/Tasks/Strangeness/nonPromptCascade.cxx:48: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx`

```text
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:33: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:34: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:35: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:36: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:37: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:38: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:39: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:41: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phiStrangeCorrelation.cxx:42: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:32: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:37: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/phik0shortanalysis.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/sigmaanalysis.cxx`

```text
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:35: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:36: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:37: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:38: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:39: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:40: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/sigmaanalysis.cxx:41: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/sjetTreeCreator.cxx`

```text
PWGLF/Tasks/Strangeness/sjetTreeCreator.cxx:29: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
PWGLF/Tasks/Strangeness/sjetTreeCreator.cxx:30: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/sjetTreeCreator.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/sjetTreeCreator.cxx:32: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/strangeCascTrack.cxx`

```text
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:24: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:28: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:29: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:30: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:33: Wrong include format for external header TF1.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangeCascTrack.cxx:34: Wrong include format for external header TF2.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx`

```text
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:42: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:43: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:44: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:45: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:46: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:47: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:48: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/strangenessderivedbinnedinfo.cxx:49: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx`

```text
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:31: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:32: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:33: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:34: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:35: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:36: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:37: Wrong include format for external header Framework/StepTHn.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:38: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:39: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:41: Wrong include format for external header Math/GenVector/Boost.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:42: Wrong include format for external header Math/Vector2D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:43: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
PWGLF/Tasks/Strangeness/taskLambdaSpinCorr.cxx:44: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/v0postprocessing.cxx`

```text
PWGLF/Tasks/Strangeness/v0postprocessing.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/v0postprocessing.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/v0postprocessing.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/v0ptinvmassplots.cxx`

```text
PWGLF/Tasks/Strangeness/v0ptinvmassplots.cxx:31: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Tasks/Strangeness/v0ptinvmassplots.cxx:32: Wrong include format for external header CommonUtils/StringUtils.h [wrong-format-external]
PWGLF/Tasks/Strangeness/v0ptinvmassplots.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/v0ptinvmassplots.cxx:34: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/Strangeness/v0ptinvmassplots.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/v0ptinvmassplots.cxx:37: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/v0topologicalcuts.cxx`

```text
PWGLF/Tasks/Strangeness/v0topologicalcuts.cxx:30: Wrong include format for external header CommonUtils/StringUtils.h [wrong-format-external]
PWGLF/Tasks/Strangeness/v0topologicalcuts.cxx:31: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/v0topologicalcuts.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx`

```text
PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx:26: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx:27: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/vzero_cascade_absorption.cxx:29: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/xiLambdaCorr.cxx`

```text
PWGLF/Tasks/Strangeness/xiLambdaCorr.cxx:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Tasks/Strangeness/xiLambdaCorr.cxx:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/Strangeness/xiLambdaCorr.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/xiLambdaCorr.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
PWGLF/Tasks/Strangeness/xiLambdaCorr.cxx:22: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGLF/Tasks/Strangeness/zdccalderived.cxx`

```text
PWGLF/Tasks/Strangeness/zdccalderived.cxx:28: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `PWGLF/Utils/collisionCuts.h`

```text
PWGLF/Utils/collisionCuts.h:28: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Utils/collisionCuts.h:29: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGLF/Utils/collisionCuts.h:515: Wrong include format for external header PWGLF/Utils/EventSelectionFlagsMapping.def [wrong-format-external]
```

#### `PWGLF/Utils/collisionCutsGroup.cxx`

```text
PWGLF/Utils/collisionCutsGroup.cxx:25: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGLF/Utils/collisionCutsGroup.cxx:36: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
PWGLF/Utils/collisionCutsGroup.cxx:50: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
PWGLF/Utils/collisionCutsGroup.cxx:78: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
```

#### `PWGLF/Utils/collisionCutsGroup.h`

```text
PWGLF/Utils/collisionCutsGroup.h:80: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
PWGLF/Utils/collisionCutsGroup.h:101: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
```

#### `PWGLF/Utils/decay3bodyBuilderHelper.h`

```text
PWGLF/Utils/decay3bodyBuilderHelper.h:19: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:20: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:21: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:22: Wrong include format for external header DetectorsVertexing/SVertexHypothesis.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:24: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:35: Wrong include format for external header KFPTrack.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:36: Wrong include format for external header KFPVertex.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:37: Wrong include format for external header KFParticle.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:38: Wrong include format for external header KFParticleBase.h [wrong-format-external]
PWGLF/Utils/decay3bodyBuilderHelper.h:39: Wrong include format for external header KFVertex.h [wrong-format-external]
```

#### `PWGLF/Utils/mcParticle.h`

```text
PWGLF/Utils/mcParticle.h:26: Wrong include format for external header ReconstructionDataFormats/PID.h [wrong-format-external]
```

#### `PWGLF/Utils/nucleiUtils.h`

```text
PWGLF/Utils/nucleiUtils.h:21: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Utils/nucleiUtils.h:22: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
PWGLF/Utils/nucleiUtils.h:23: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Utils/nucleiUtils.h:24: Wrong include format for external header Framework/HistogramSpec.h [wrong-format-external]
PWGLF/Utils/nucleiUtils.h:25: Wrong include format for external header MathUtils/BetheBlochAleph.h [wrong-format-external]
PWGLF/Utils/nucleiUtils.h:27: Wrong include format for external header TMCProcess.h [wrong-format-external]
```

#### `PWGLF/Utils/pidTOFGeneric.h`

```text
PWGLF/Utils/pidTOFGeneric.h:20: Incomplete absolute path CollisionTypeHelper.h to Common/Core/CollisionTypeHelper.h [incomplete-absolute-path]
PWGLF/Utils/pidTOFGeneric.h:21: Incomplete absolute path MetadataHelper.h to Common/Core/MetadataHelper.h [incomplete-absolute-path]
PWGLF/Utils/pidTOFGeneric.h:22: Incomplete absolute path TableHelper.h to Common/Core/TableHelper.h [incomplete-absolute-path]
PWGLF/Utils/pidTOFGeneric.h:26: Wrong include format for external header CommonDataFormat/InteractionRecord.h [wrong-format-external]
```

#### `PWGLF/Utils/rsnOutput.h`

```text
PWGLF/Utils/rsnOutput.h:19: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Utils/rsnOutput.h:20: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `PWGLF/Utils/strangenessBuilderHelper.h`

```text
PWGLF/Utils/strangenessBuilderHelper.h:18: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderHelper.h:19: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderHelper.h:20: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderHelper.h:21: Wrong include format for external header DetectorsBase/GeometryManager.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderHelper.h:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderHelper.h:31: Wrong include format for external header KFParticle.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderHelper.h:32: Wrong include format for external header KFPTrack.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderHelper.h:33: Wrong include format for external header KFPVertex.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderHelper.h:34: Wrong include format for external header KFParticleBase.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderHelper.h:35: Wrong include format for external header KFVertex.h [wrong-format-external]
```

#### `PWGLF/Utils/strangenessBuilderModule.h`

```text
PWGLF/Utils/strangenessBuilderModule.h:22: Incomplete absolute path TableHelper.h to Common/Core/TableHelper.h [incomplete-absolute-path]
PWGLF/Utils/strangenessBuilderModule.h:29: Wrong include format for external header DataFormatsCalibration/MeanVertexObject.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderModule.h:30: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderModule.h:31: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderModule.h:32: Wrong include format for external header Framework/AnalysisHelpers.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderModule.h:33: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderModule.h:34: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Utils/strangenessBuilderModule.h:35: Wrong include format for external header Framework/HistogramSpec.h [wrong-format-external]
```

#### `PWGLF/Utils/svPoolCreator.h`

```text
PWGLF/Utils/svPoolCreator.h:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Utils/svPoolCreator.h:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
PWGLF/Utils/svPoolCreator.h:22: Wrong include format for external header DCAFitter/DCAFitterN.h [wrong-format-external]
PWGLF/Utils/svPoolCreator.h:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `PWGLF/Utils/v0SelectionGroup.h`

```text
PWGLF/Utils/v0SelectionGroup.h:19: Wrong include format for external header Framework/Logger.h [wrong-format-external]
PWGLF/Utils/v0SelectionGroup.h:20: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

### PWGMM

#### `PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx`

```text
PWGMM/Mult/TableProducer/ambiguousTrackPropagation.cxx:21: Incomplete absolute path bestCollisionTable.h to PWGMM/Mult/DataModel/bestCollisionTable.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/TableProducer/particles2tracks.cxx`

```text
PWGMM/Mult/TableProducer/particles2tracks.cxx:19: Incomplete absolute path Index.h to PWGMM/Mult/DataModel/Index.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/TableProducer/percentiles.cxx`

```text
PWGMM/Mult/TableProducer/percentiles.cxx:11: Incomplete absolute path Gencentralities.h to PWGMM/Mult/DataModel/Gencentralities.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/TableProducer/reducer.cxx`

```text
PWGMM/Mult/TableProducer/reducer.cxx:12: Incomplete absolute path ReducedTables.h to PWGMM/Mult/DataModel/ReducedTables.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/TableProducer/reducerPostprocess.cxx`

```text
PWGMM/Mult/TableProducer/reducerPostprocess.cxx:12: Incomplete absolute path ReducedTables.h to PWGMM/Mult/DataModel/ReducedTables.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/Tasks/dndeta-hi.cxx`

```text
PWGMM/Mult/Tasks/dndeta-hi.cxx:12: Incomplete absolute path Index.h to PWGMM/Mult/DataModel/Index.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/Tasks/dndeta-mft.cxx`

```text
PWGMM/Mult/Tasks/dndeta-mft.cxx:18: Incomplete absolute path bestCollisionTable.h to PWGMM/Mult/DataModel/bestCollisionTable.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/Tasks/dndeta.cxx`

```text
PWGMM/Mult/Tasks/dndeta.cxx:14: Incomplete absolute path Gencentralities.h to PWGMM/Mult/DataModel/Gencentralities.h [incomplete-absolute-path]
PWGMM/Mult/Tasks/dndeta.cxx:16: Incomplete absolute path Index.h to PWGMM/Mult/DataModel/Index.h [incomplete-absolute-path]
PWGMM/Mult/Tasks/dndeta.cxx:18: Incomplete absolute path bestCollisionTable.h to PWGMM/Mult/DataModel/bestCollisionTable.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx`

```text
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:19: Incomplete absolute path Index.h to PWGMM/Mult/DataModel/Index.h [incomplete-absolute-path]
PWGMM/Mult/Tasks/dndetaMFTPbPb.cxx:20: Incomplete absolute path bestCollisionTable.h to PWGMM/Mult/DataModel/bestCollisionTable.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/Tasks/effpt-mft.cxx`

```text
PWGMM/Mult/Tasks/effpt-mft.cxx:12: Incomplete absolute path Index.h to PWGMM/Mult/DataModel/Index.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/Tasks/pseudoEffMFT.cxx`

```text
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:19: Incomplete absolute path bestCollisionTable.h to PWGMM/Mult/DataModel/bestCollisionTable.h [incomplete-absolute-path]
```

### Tutorials

#### `Tutorials/ML/applyMlSelection.cxx`

```text
Tutorials/ML/applyMlSelection.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/ML/applyMlSelection.cxx:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/ML/applyMlSelection.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/ML/applyOnnxModel.cxx`

```text
Tutorials/ML/applyOnnxModel.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/ML/applyOnnxModel.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/ML/applyOnnxModel.cxx:19: Wrong include format for external header Framework/Logger.h [wrong-format-external]
```

#### `Tutorials/OpenData/flowAnalysis.cxx`

```text
Tutorials/OpenData/flowAnalysis.cxx:18: Wrong include format for project header Common/CCDB/TriggerAliases.h [wrong-format-local]
Tutorials/OpenData/flowAnalysis.cxx:19: Wrong include format for project header Common/DataModel/Centrality.h [wrong-format-local]
Tutorials/OpenData/flowAnalysis.cxx:20: Wrong include format for project header Common/DataModel/EventSelection.h [wrong-format-local]
Tutorials/OpenData/flowAnalysis.cxx:21: Wrong include format for project header Common/DataModel/Multiplicity.h [wrong-format-local]
Tutorials/OpenData/flowAnalysis.cxx:22: Wrong include format for project header Common/DataModel/PIDResponseTOF.h [wrong-format-local]
Tutorials/OpenData/flowAnalysis.cxx:23: Wrong include format for project header Common/DataModel/PIDResponseTPC.h [wrong-format-local]
Tutorials/OpenData/flowAnalysis.cxx:24: Wrong include format for project header Common/DataModel/TrackSelectionTables.h [wrong-format-local]
```

#### `Tutorials/PWGCF/EventPlane/src/qVectorstutorial.cxx`

```text
Tutorials/PWGCF/EventPlane/src/qVectorstutorial.cxx:23: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/qVectorstutorial.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/qVectorstutorial.cxx:25: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/qVectorstutorial.cxx:26: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/qVectorstutorial.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/qVectorstutorial.cxx:28: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/qVectorstutorial.cxx:29: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/qVectorstutorial.cxx:38: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

#### `Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx`

```text
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:28: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:29: Wrong include format for external header DataFormatsParameters/GRPLHCIFData.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:30: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:31: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:32: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:34: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:35: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:37: Wrong include format for external header TF1.h [wrong-format-external]
Tutorials/PWGCF/EventPlane/src/spectatorPlaneTutorial.cxx:38: Wrong include format for external header TPDGCode.h [wrong-format-external]
```

#### `Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask1.cxx`

```text
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask1.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask1.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask2.cxx`

```text
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask2.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask2.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask3.cxx`

```text
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask3.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask3.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask4.cxx`

```text
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask4.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask4.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask5.cxx`

```text
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask5.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask5.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGCF/FemtoFramework/src/CFTutorialTask5.cxx:17: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx`

```text
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:14: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:16: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:17: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:18: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:25: Incomplete absolute path GFWPowerArray.h to PWGCF/GenericFramework/Core/GFWPowerArray.h [incomplete-absolute-path]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:26: Incomplete absolute path GFW.h to PWGCF/GenericFramework/Core/GFW.h [incomplete-absolute-path]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:27: Incomplete absolute path GFWCumulant.h to PWGCF/GenericFramework/Core/GFWCumulant.h [incomplete-absolute-path]
Tutorials/PWGCF/FlowGenericFramework/src/flowGFWTutorial.cxx:28: Wrong include format for external header TList.h [wrong-format-external]
```

#### `Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfcorrelations.cxx`

```text
Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfcorrelations.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfcorrelations.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfcorrelations.cxx:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfcorrelations.cxx:19: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfcorrelations.cxx:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfcorrelations.cxx:21: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfcorrelations.cxx:22: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
```

#### `Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfo2physics.cxx`

```text
Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfo2physics.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGCF/TwoParticleCorrelations/src/firstcfo2physics.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/PWGEM/emcclustertutorial.cxx`

```text
Tutorials/PWGEM/emcclustertutorial.cxx:17: Wrong include format for external header CommonDataFormat/InteractionRecord.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:18: Wrong include format for external header DataFormatsEMCAL/AnalysisCluster.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:19: Wrong include format for external header DataFormatsEMCAL/Cell.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:20: Wrong include format for external header DataFormatsEMCAL/Constants.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:21: Wrong include format for external header EMCALBase/Geometry.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:22: Wrong include format for external header EMCALCalib/BadChannelMap.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:24: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:26: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/PWGEM/emcclustertutorial.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGEM/pcm/pcmtutorial.cxx`

```text
Tutorials/PWGEM/pcm/pcmtutorial.cxx:18: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGEM/pcm/pcmtutorial.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGEM/pcm/pcmtutorial.cxx:20: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/PWGEM/pcm/pcmtutorial.cxx:22: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Resonance/resonancesCombine.cxx`

```text
Tutorials/PWGLF/Resonance/resonancesCombine.cxx:20: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonancesCombine.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonancesCombine.cxx:24: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonancesCombine.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Resonance/resonancesMicrotrack.cxx`

```text
Tutorials/PWGLF/Resonance/resonancesMicrotrack.cxx:20: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonancesMicrotrack.cxx:21: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonancesMicrotrack.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonancesMicrotrack.cxx:23: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonancesMicrotrack.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Resonance/resonances_step0.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step0.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step0.cxx:19: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step0.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Resonance/resonances_step1.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step1.cxx:19: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step1.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step1.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step1.cxx:22: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Resonance/resonances_step2.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step2.cxx:18: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step2.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step2.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step2.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Resonance/resonances_step3.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step3.cxx:16: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step3.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step3.cxx:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step3.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Resonance/resonances_step4.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step4.cxx:16: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step4.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step4.cxx:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step4.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Resonance/resonances_step5.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step5.cxx:16: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step5.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step5.cxx:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step5.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Resonance/resonances_step6.cxx`

```text
Tutorials/PWGLF/Resonance/resonances_step6.cxx:18: Wrong include format for external header CommonConstants/PhysicsConstants.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step6.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step6.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/PWGLF/Resonance/resonances_step6.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_skeleton.cxx`

```text
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_skeleton.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_skeleton.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step0.cxx`

```text
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step0.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step0.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step1.cxx`

```text
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step1.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step1.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step2.cxx`

```text
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step2.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step2.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step3.cxx`

```text
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step3.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step3.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step4.cxx`

```text
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step4.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Derived/Analysis/strangeness_derived_step4.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Original/strangeness_skeleton.cxx`

```text
Tutorials/PWGLF/Strangeness/Original/strangeness_skeleton.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Original/strangeness_skeleton.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Original/strangeness_step0.cxx`

```text
Tutorials/PWGLF/Strangeness/Original/strangeness_step0.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Original/strangeness_step0.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Original/strangeness_step1.cxx`

```text
Tutorials/PWGLF/Strangeness/Original/strangeness_step1.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Original/strangeness_step1.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Original/strangeness_step2.cxx`

```text
Tutorials/PWGLF/Strangeness/Original/strangeness_step2.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Original/strangeness_step2.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Original/strangeness_step3.cxx`

```text
Tutorials/PWGLF/Strangeness/Original/strangeness_step3.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Original/strangeness_step3.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Strangeness/Original/strangeness_step4.cxx`

```text
Tutorials/PWGLF/Strangeness/Original/strangeness_step4.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Strangeness/Original/strangeness_step4.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGLF/Utils/collisionCutsTutorial.cxx`

```text
Tutorials/PWGLF/Utils/collisionCutsTutorial.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGLF/Utils/collisionCutsTutorial.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGMM/myExampleTask.cxx`

```text
Tutorials/PWGMM/myExampleTask.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGMM/myExampleTask.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/PWGUD/UDTutorial_01.cxx`

```text
Tutorials/PWGUD/UDTutorial_01.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_01.cxx:22: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_01.cxx:24: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `Tutorials/PWGUD/UDTutorial_02a.cxx`

```text
Tutorials/PWGUD/UDTutorial_02a.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_02a.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_02a.cxx:22: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_02a.cxx:23: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `Tutorials/PWGUD/UDTutorial_02b.cxx`

```text
Tutorials/PWGUD/UDTutorial_02b.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_02b.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/PWGUD/UDTutorial_03a.cxx`

```text
Tutorials/PWGUD/UDTutorial_03a.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_03a.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_03a.cxx:25: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_03a.cxx:26: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `Tutorials/PWGUD/UDTutorial_03b.cxx`

```text
Tutorials/PWGUD/UDTutorial_03b.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_03b.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_03b.cxx:25: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_03b.cxx:26: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `Tutorials/PWGUD/UDTutorial_04.cxx`

```text
Tutorials/PWGUD/UDTutorial_04.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_04.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_04.cxx:19: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_04.cxx:20: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `Tutorials/PWGUD/UDTutorial_05.cxx`

```text
Tutorials/PWGUD/UDTutorial_05.cxx:14: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_05.cxx:15: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_05.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_05.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_05.cxx:19: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `Tutorials/PWGUD/UDTutorial_06.cxx`

```text
Tutorials/PWGUD/UDTutorial_06.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:19: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:24: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:25: Wrong include format for external header DataFormatsParameters/GRPLHCIFData.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:26: Wrong include format for external header DataFormatsParameters/GRPECSObject.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:29: Wrong include format for external header TSystem.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:30: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:31: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:32: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_06.cxx:33: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Tutorials/PWGUD/UDTutorial_07.cxx`

```text
Tutorials/PWGUD/UDTutorial_07.cxx:15: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_07.cxx:16: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_07.cxx:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/PWGUD/UDTutorial_07.cxx:19: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `Tutorials/Skimming/DataModel/DerivedExampleTable.h`

```text
Tutorials/Skimming/DataModel/DerivedExampleTable.h:15: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
Tutorials/Skimming/DataModel/DerivedExampleTable.h:16: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `Tutorials/Skimming/DataModel/JEDerived.h`

```text
Tutorials/Skimming/DataModel/JEDerived.h:16: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
Tutorials/Skimming/DataModel/JEDerived.h:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `Tutorials/Skimming/DataModel/LFDerived.h`

```text
Tutorials/Skimming/DataModel/LFDerived.h:19: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
Tutorials/Skimming/DataModel/LFDerived.h:20: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `Tutorials/Skimming/DataModel/UDDerived.h`

```text
Tutorials/Skimming/DataModel/UDDerived.h:16: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
Tutorials/Skimming/DataModel/UDDerived.h:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `Tutorials/Skimming/derivedBasicConsumer.cxx`

```text
Tutorials/Skimming/derivedBasicConsumer.cxx:14: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
Tutorials/Skimming/derivedBasicConsumer.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/derivedBasicConsumer.cxx:16: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/derivedBasicConsumer.cxx:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/derivedBasicConsumer.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/Skimming/derivedBasicProvider.cxx`

```text
Tutorials/Skimming/derivedBasicProvider.cxx:13: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
Tutorials/Skimming/derivedBasicProvider.cxx:14: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/derivedBasicProvider.cxx:15: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/derivedBasicProvider.cxx:16: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/derivedBasicProvider.cxx:24: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/Skimming/jetProvider.cxx`

```text
Tutorials/Skimming/jetProvider.cxx:14: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
Tutorials/Skimming/jetProvider.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/jetProvider.cxx:16: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/jetProvider.cxx:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/jetProvider.cxx:27: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/Skimming/jetSpectraAnalyser.cxx`

```text
Tutorials/Skimming/jetSpectraAnalyser.cxx:17: Wrong include format for external header TH1F.h [wrong-format-external]
Tutorials/Skimming/jetSpectraAnalyser.cxx:18: Wrong include format for external header TTree.h [wrong-format-external]
Tutorials/Skimming/jetSpectraAnalyser.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/Skimming/jetSpectraAnalyser.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/jetSpectraAnalyser.cxx:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/jetSpectraAnalyser.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
Tutorials/Skimming/jetSpectraAnalyser.cxx:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `Tutorials/Skimming/jetSpectraReference.cxx`

```text
Tutorials/Skimming/jetSpectraReference.cxx:17: Wrong include format for external header TH1F.h [wrong-format-external]
Tutorials/Skimming/jetSpectraReference.cxx:18: Wrong include format for external header TTree.h [wrong-format-external]
Tutorials/Skimming/jetSpectraReference.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/Skimming/jetSpectraReference.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/jetSpectraReference.cxx:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/jetSpectraReference.cxx:23: Wrong include format for external header Framework/ASoA.h [wrong-format-external]
Tutorials/Skimming/jetSpectraReference.cxx:24: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
```

#### `Tutorials/Skimming/spectraNucleiAnalyser.cxx`

```text
Tutorials/Skimming/spectraNucleiAnalyser.cxx:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiAnalyser.cxx:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiAnalyser.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiAnalyser.cxx:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiAnalyser.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiAnalyser.cxx:22: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `Tutorials/Skimming/spectraNucleiProvider.cxx`

```text
Tutorials/Skimming/spectraNucleiProvider.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiProvider.cxx:22: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiProvider.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiProvider.cxx:24: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiProvider.cxx:25: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiProvider.cxx:34: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/Skimming/spectraNucleiReference.cxx`

```text
Tutorials/Skimming/spectraNucleiReference.cxx:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiReference.cxx:19: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiReference.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiReference.cxx:21: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiReference.cxx:22: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/Skimming/spectraNucleiReference.cxx:23: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `Tutorials/Skimming/spectraTPCAnalyser.cxx`

```text
Tutorials/Skimming/spectraTPCAnalyser.cxx:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/spectraTPCAnalyser.cxx:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/spectraTPCAnalyser.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/spectraTPCAnalyser.cxx:20: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
Tutorials/Skimming/spectraTPCAnalyser.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/Skimming/spectraTPCProvider.cxx`

```text
Tutorials/Skimming/spectraTPCProvider.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/spectraTPCProvider.cxx:21: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/spectraTPCProvider.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/spectraTPCProvider.cxx:23: Wrong include format for external header MathUtils/Utils.h [wrong-format-external]
Tutorials/Skimming/spectraTPCProvider.cxx:24: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
Tutorials/Skimming/spectraTPCProvider.cxx:31: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/Skimming/spectraTPCReference.cxx`

```text
Tutorials/Skimming/spectraTPCReference.cxx:16: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/spectraTPCReference.cxx:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/spectraTPCReference.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/spectraTPCReference.cxx:19: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
Tutorials/Skimming/spectraTPCReference.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/Skimming/spectraUPCAnalyser.cxx`

```text
Tutorials/Skimming/spectraUPCAnalyser.cxx:17: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/spectraUPCAnalyser.cxx:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/spectraUPCAnalyser.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/spectraUPCAnalyser.cxx:20: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/Skimming/spectraUPCAnalyser.cxx:21: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
Tutorials/Skimming/spectraUPCAnalyser.cxx:23: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Tutorials/Skimming/spectraUPCAnalyser.cxx:29: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/Skimming/spectraUPCProvider.cxx`

```text
Tutorials/Skimming/spectraUPCProvider.cxx:18: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
Tutorials/Skimming/spectraUPCProvider.cxx:19: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/spectraUPCProvider.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/spectraUPCProvider.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/Skimming/spectraUPCProvider.cxx:22: Wrong include format for external header ReconstructionDataFormats/Track.h [wrong-format-external]
```

#### `Tutorials/Skimming/spectraUPCReference.cxx`

```text
Tutorials/Skimming/spectraUPCReference.cxx:12: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/Skimming/spectraUPCReference.cxx:13: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/Skimming/spectraUPCReference.cxx:14: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/Skimming/spectraUPCReference.cxx:19: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/Skimming/spectraUPCReference.cxx:22: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `Tutorials/include/configurableCut.h`

```text
Tutorials/include/configurableCut.h:15: Wrong include format for external header Framework/Array2D.h [wrong-format-external]
```

#### `Tutorials/src/IntermediateTables.h`

```text
Tutorials/src/IntermediateTables.h:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `Tutorials/src/TrainingTree.h`

```text
Tutorials/src/TrainingTree.h:13: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
```

#### `Tutorials/src/ZDCVZeroIteration.cxx`

```text
Tutorials/src/ZDCVZeroIteration.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/ZDCVZeroIteration.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/associatedExample.cxx`

```text
Tutorials/src/associatedExample.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/associatedExample.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/ccdbaccess.cxx`

```text
Tutorials/src/ccdbaccess.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/ccdbaccess.cxx:22: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/ccdbaccess.cxx:24: Wrong include format for external header CommonDataFormat/InteractionRecord.h [wrong-format-external]
```

#### `Tutorials/src/ccdbtableaccess.cxx`

```text
Tutorials/src/ccdbtableaccess.cxx:16: Wrong include format for external header CCDB/BasicCCDBManager.h [wrong-format-external]
Tutorials/src/ccdbtableaccess.cxx:17: Wrong include format for external header DataFormatsCalibration/MeanVertexObject.h [wrong-format-external]
Tutorials/src/ccdbtableaccess.cxx:18: Wrong include format for external header DataFormatsParameters/GRPMagField.h [wrong-format-external]
Tutorials/src/ccdbtableaccess.cxx:19: Wrong include format for external header DataFormatsParameters/GRPObject.h [wrong-format-external]
Tutorials/src/ccdbtableaccess.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/ccdbtableaccess.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/src/collisionTracksIteration.cxx`

```text
Tutorials/src/collisionTracksIteration.cxx:18: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/collisionTracksIteration.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/compatibleBCs.cxx`

```text
Tutorials/src/compatibleBCs.cxx:18: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/compatibleBCs.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/compatibleBCs.cxx:20: Wrong include format for external header CommonConstants/LHCConstants.h [wrong-format-external]
```

#### `Tutorials/src/conditionalExpressions.cxx`

```text
Tutorials/src/conditionalExpressions.cxx:14: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/conditionalExpressions.cxx:15: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/configurableObjects.cxx`

```text
Tutorials/src/configurableObjects.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/configurableObjects.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/consume.cxx`

```text
Tutorials/src/consume.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/consume.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/dynamicColumns.cxx`

```text
Tutorials/src/dynamicColumns.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/dynamicColumns.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/efficiencyGlobal.cxx`

```text
Tutorials/src/efficiencyGlobal.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/efficiencyGlobal.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/efficiencyPerRun.cxx`

```text
Tutorials/src/efficiencyPerRun.cxx:23: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/efficiencyPerRun.cxx:24: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/eventMixing.cxx`

```text
Tutorials/src/eventMixing.cxx:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/src/eventMixing.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/eventMixing.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/eventMixing.cxx:21: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `Tutorials/src/eventMixingValidation.cxx`

```text
Tutorials/src/eventMixingValidation.cxx:18: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/src/eventMixingValidation.cxx:19: Wrong include format for external header Framework/SliceCache.h [wrong-format-external]
Tutorials/src/eventMixingValidation.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/eventMixingValidation.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/eventMixingValidation.cxx:22: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `Tutorials/src/extendedColumns.cxx`

```text
Tutorials/src/extendedColumns.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/extendedColumns.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/extendedTables.cxx`

```text
Tutorials/src/extendedTables.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/extendedTables.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/filters.cxx`

```text
Tutorials/src/filters.cxx:16: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/filters.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/src/fullTrackIteration.cxx`

```text
Tutorials/src/fullTrackIteration.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/fullTrackIteration.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/hepMC.cxx`

```text
Tutorials/src/hepMC.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/hepMC.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/histogramRegistry.cxx`

```text
Tutorials/src/histogramRegistry.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/histogramRegistry.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/histogramRegistry.cxx:18: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/src/histogramRegistry.cxx:21: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
```

#### `Tutorials/src/histogramTrackSelection.cxx`

```text
Tutorials/src/histogramTrackSelection.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/histogramTrackSelection.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/histograms.cxx`

```text
Tutorials/src/histograms.cxx:22: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/histograms.cxx:23: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/histogramsFullTracks.cxx`

```text
Tutorials/src/histogramsFullTracks.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/histogramsFullTracks.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/jetAnalysis.cxx`

```text
Tutorials/src/jetAnalysis.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/jetAnalysis.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/mcHistograms.cxx`

```text
Tutorials/src/mcHistograms.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/mcHistograms.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/mcHistograms.cxx:18: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
Tutorials/src/mcHistograms.cxx:19: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
Tutorials/src/mcHistograms.cxx:20: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `Tutorials/src/mcOnly.cxx`

```text
Tutorials/src/mcOnly.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/mcOnly.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/mcOnly.cxx:18: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
Tutorials/src/mcOnly.cxx:19: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
Tutorials/src/mcOnly.cxx:20: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `Tutorials/src/multiProcess.cxx`

```text
Tutorials/src/multiProcess.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/multiProcess.cxx:25: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/src/multiplicityEventTrackSelection.cxx`

```text
Tutorials/src/multiplicityEventTrackSelection.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/multiplicityEventTrackSelection.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/muonIteration.cxx`

```text
Tutorials/src/muonIteration.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/muonIteration.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/newCollections.cxx`

```text
Tutorials/src/newCollections.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/newCollections.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/partitions.cxx`

```text
Tutorials/src/partitions.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/partitions.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/pidTpcTof.cxx`

```text
Tutorials/src/pidTpcTof.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/pidTpcTof.cxx:20: Wrong include format for external header Framework/StaticFor.h [wrong-format-external]
Tutorials/src/pidTpcTof.cxx:21: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/src/preprocess.cxx`

```text
Tutorials/src/preprocess.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/preprocess.cxx:20: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
Tutorials/src/preprocess.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/preprocess.cxx:22: Wrong include format for external header Framework/ConfigParamSpec.h [wrong-format-external]
```

#### `Tutorials/src/propagatedTracks.cxx`

```text
Tutorials/src/propagatedTracks.cxx:17: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
Tutorials/src/propagatedTracks.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/propagatedTracks.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/propagatedTracks.cxx:20: Wrong include format for external header Framework/RunningWorkflowInfo.h [wrong-format-external]
Tutorials/src/propagatedTracks.cxx:24: Wrong include format for external header ReconstructionDataFormats/DCA.h [wrong-format-external]
Tutorials/src/propagatedTracks.cxx:25: Wrong include format for external header DetectorsBase/Propagator.h [wrong-format-external]
Tutorials/src/propagatedTracks.cxx:26: Wrong include format for external header CommonUtils/NameConf.h [wrong-format-external]
Tutorials/src/propagatedTracks.cxx:27: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
Tutorials/src/propagatedTracks.cxx:28: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/src/reweighting.cxx`

```text
Tutorials/src/reweighting.cxx:32: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/reweighting.cxx:33: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/schemaEvolution.cxx`

```text
Tutorials/src/schemaEvolution.cxx:19: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/schemaEvolution.cxx:20: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/tableIOin.cxx`

```text
Tutorials/src/tableIOin.cxx:16: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/tableIOin.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/src/tableIOout.cxx`

```text
Tutorials/src/tableIOout.cxx:17: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/tableIOout.cxx:18: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/trackIteration.cxx`

```text
Tutorials/src/trackIteration.cxx:16: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/trackIteration.cxx:17: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/tracksCombinations.cxx`

```text
Tutorials/src/tracksCombinations.cxx:18: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/tracksCombinations.cxx:19: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/tracksCombinations.cxx:20: Wrong include format for external header Framework/ASoAHelpers.h [wrong-format-external]
```

#### `Tutorials/src/treeCreator.cxx`

```text
Tutorials/src/treeCreator.cxx:33: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/treeCreator.cxx:34: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```

#### `Tutorials/src/usingPDGService.cxx`

```text
Tutorials/src/usingPDGService.cxx:12: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
Tutorials/src/usingPDGService.cxx:13: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
Tutorials/src/usingPDGService.cxx:14: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `Tutorials/src/weakDecayIteration.cxx`

```text
Tutorials/src/weakDecayIteration.cxx:20: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
Tutorials/src/weakDecayIteration.cxx:21: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
```
