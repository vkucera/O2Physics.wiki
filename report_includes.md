# Report from Include analyser

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `ambiguous`                | 1 |
| `explicit-relative-path`   | 11 |
| `incomplete-absolute-path` | 50 |
| `incomplete-relative-path` | 3 |
| `unused`                   | 2 |
| `wrong-format-external`    | 22 |
| `wrong-format-local`       | 33 |
| total                      | 122 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`ALICE3`](#alice3)                 | 12 | 0.551 |
| [`Common`](#common)                 | 17 | 0.406 |
| [`DPG`](#dpg)                       | 7 | 0.219 |
| [`EventFiltering`](#eventfiltering) | 11 | 0.646 |
| [`PWGCF`](#pwgcf)                   | 16 | 0.0839 |
| [`PWGEM`](#pwgem)                   | 8 | 0.107 |
| [`PWGHF`](#pwghf)                   | 3 | 0.0262 |
| [`PWGJE`](#pwgje)                   | 7 | 0.102 |
| [`PWGLF`](#pwglf)                   | 29 | 0.141 |
| [`PWGMM`](#pwgmm)                   | 12 | 0.591 |
| total                               | 122 | 0.134 |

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

#### `Common/Core/PID/PIDTOFParamService.cxx`

```text
Common/Core/PID/PIDTOFParamService.cxx:33: Incomplete relative path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-relative-path]
Common/Core/PID/PIDTOFParamService.cxx:33: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `Common/Core/PID/ParamBase.cxx`

```text
Common/Core/PID/ParamBase.cxx:21: Incomplete relative path PID/ParamBase.h to Common/Core/PID/ParamBase.h [incomplete-relative-path]
Common/Core/PID/ParamBase.cxx:21: Wrong include format for project header PID/ParamBase.h [wrong-format-local]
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
Common/TableProducer/PID/pidTOFMerge.cxx:43: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
Common/TableProducer/PID/pidTOFMerge.cxx:43: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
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

#### `Common/Tasks/orbitRangeTask.cxx`

```text
Common/Tasks/orbitRangeTask.cxx:14: Incomplete absolute path OrbitRange.h to Common/Core/OrbitRange.h [incomplete-absolute-path]
```

#### `Common/Tools/Multiplicity/macros/runGlauberFit.C`

```text
Common/Tools/Multiplicity/macros/runGlauberFit.C:16: Incomplete relative path multGlauberNBDFitter.h to Common/Tools/Multiplicity/multGlauberNBDFitter.h [incomplete-relative-path]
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

#### `PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx`

```text
PWGCF/EbyEFluctuations/Tasks/v0ptHadPiKaProt.cxx:39: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `PWGCF/Femto/Core/pairHistManager.h`

```text
PWGCF/Femto/Core/pairHistManager.h:23: Wrong include format for project header Common/Core/RecoDecay.h [wrong-format-local]
```

#### `PWGCF/Femto/Tasks/femtoPairEfficiency.cxx`

```text
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:20: Wrong include format for project header Common/CCDB/EventSelectionParams.h [wrong-format-local]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:21: Wrong include format for project header Common/Core/RecoDecay.h [wrong-format-local]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:22: Wrong include format for project header Common/DataModel/Centrality.h [wrong-format-local]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:23: Wrong include format for project header Common/DataModel/EventSelection.h [wrong-format-local]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:24: Wrong include format for project header Common/DataModel/McCollisionExtra.h [wrong-format-local]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:25: Wrong include format for project header Common/DataModel/Multiplicity.h [wrong-format-local]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:26: Wrong include format for project header Common/DataModel/PIDResponseTOF.h [wrong-format-local]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:27: Wrong include format for project header Common/DataModel/PIDResponseTPC.h [wrong-format-local]
PWGCF/Femto/Tasks/femtoPairEfficiency.cxx:28: Wrong include format for project header Common/DataModel/TrackSelectionTables.h [wrong-format-local]
```

#### `PWGCF/FemtoWorld/Core/FemtoWorldUtils.h`

```text
PWGCF/FemtoWorld/Core/FemtoWorldUtils.h:0: Unused header [unused]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:16: Wrong include format for project header Common/DataModel/Centrality.h [wrong-format-local]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:17: Wrong include format for project header Common/DataModel/EventSelection.h [wrong-format-local]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:18: Wrong include format for project header Common/DataModel/Multiplicity.h [wrong-format-local]
PWGCF/MultiparticleCorrelations/Tasks/multiparticleCumulants.cxx:19: Wrong include format for project header Common/DataModel/TrackSelectionTables.h [wrong-format-local]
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

#### `PWGJE/Tasks/jetFragmentation.cxx`

```text
PWGJE/Tasks/jetFragmentation.cxx:17: Incomplete absolute path JetDerivedDataUtilities.h to PWGJE/Core/JetDerivedDataUtilities.h [incomplete-absolute-path]
```

#### `PWGJE/Tasks/jetPlanarFlow.cxx`

```text
PWGJE/Tasks/jetPlanarFlow.cxx:18: Incomplete absolute path JetDerivedDataUtilities.h to PWGJE/Core/JetDerivedDataUtilities.h [incomplete-absolute-path]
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

#### `PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx`

```text
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:44: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
PWGLF/TableProducer/Nuspex/hyperkinkRecoTask.cxx:44: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx`

```text
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:40: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
PWGLF/TableProducer/Nuspex/pidTOFGeneric.cxx:40: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:31: Incomplete absolute path ctpRateFetcher.h to Common/CCDB/ctpRateFetcher.h [incomplete-absolute-path]
```

#### `PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx`

```text
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:27: Wrong include format for external header CommonConstants/MathConstants.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:28: Wrong include format for external header Framework/AnalysisDataModel.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:29: Wrong include format for external header Framework/AnalysisHelpers.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:30: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:31: Wrong include format for external header Framework/Configurable.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:32: Wrong include format for external header Framework/DataTypes.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:33: Wrong include format for external header Framework/HistogramRegistry.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:34: Wrong include format for external header Framework/HistogramSpec.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:35: Wrong include format for external header Framework/InitContext.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:36: Wrong include format for external header Framework/O2DatabasePDGPlugin.h [wrong-format-external]
PWGLF/Tasks/GlobalEventProperties/dndetaHi.cxx:37: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Tasks/QC/hypertriton3bodyQa.cxx`

```text
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:37: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
PWGLF/Tasks/QC/hypertriton3bodyQa.cxx:37: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
```

#### `PWGLF/Tasks/Strangeness/cascadecorrelations.cxx`

```text
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:18: Incomplete absolute path ZorroSummary.h to Common/Core/ZorroSummary.h [incomplete-absolute-path]
```

#### `PWGLF/Tasks/Strangeness/cascpostprocessing.cxx`

```text
PWGLF/Tasks/Strangeness/cascpostprocessing.cxx:25: Wrong include format for external header Framework/AnalysisTask.h [wrong-format-external]
PWGLF/Tasks/Strangeness/cascpostprocessing.cxx:26: Wrong include format for external header Framework/runDataProcessing.h [wrong-format-external]
```

#### `PWGLF/Utils/collisionCuts.h`

```text
PWGLF/Utils/collisionCuts.h:524: Wrong include format for external header PWGLF/Utils/EventSelectionFlagsMapping.def [wrong-format-external]
```

#### `PWGLF/Utils/collisionCutsGroup.cxx`

```text
PWGLF/Utils/collisionCutsGroup.cxx:36: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
PWGLF/Utils/collisionCutsGroup.cxx:50: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
PWGLF/Utils/collisionCutsGroup.cxx:78: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
```

#### `PWGLF/Utils/collisionCutsGroup.h`

```text
PWGLF/Utils/collisionCutsGroup.h:78: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
PWGLF/Utils/collisionCutsGroup.h:99: Wrong include format for external header EventSelectionFlagsMapping.def [wrong-format-external]
```

#### `PWGLF/Utils/nucleiUtils.h`

```text
PWGLF/Utils/nucleiUtils.h:27: Incomplete absolute path PID/PIDTOF.h to Common/Core/PID/PIDTOF.h [incomplete-absolute-path]
PWGLF/Utils/nucleiUtils.h:27: Wrong include format for project header PID/PIDTOF.h [wrong-format-local]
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

#### `PWGMM/Mult/Tasks/effpt-mft.cxx`

```text
PWGMM/Mult/Tasks/effpt-mft.cxx:12: Incomplete absolute path Index.h to PWGMM/Mult/DataModel/Index.h [incomplete-absolute-path]
```

#### `PWGMM/Mult/Tasks/pseudoEffMFT.cxx`

```text
PWGMM/Mult/Tasks/pseudoEffMFT.cxx:19: Incomplete absolute path bestCollisionTable.h to PWGMM/Mult/DataModel/bestCollisionTable.h [incomplete-absolute-path]
```
