# Report from Include analyser

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `ambiguous`                | 1 |
| `explicit-relative-path`   | 11 |
| `incomplete-absolute-path` | 30 |
| `incomplete-relative-path` | 1 |
| `wrong-format-external`    | 16 |
| total                      | 59 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`ALICE3`](#alice3)                 | 5 | 0.2 |
| [`Common`](#common)                 | 3 | 0.0704 |
| [`DPG`](#dpg)                       | 1 | 0.0303 |
| [`EventFiltering`](#eventfiltering) | 11 | 0.642 |
| [`PWGDQ`](#pwgdq)                   | 7 | 0.105 |
| [`PWGEM`](#pwgem)                   | 3 | 0.0363 |
| [`PWGHF`](#pwghf)                   | 1 | 0.00816 |
| [`PWGJE`](#pwgje)                   | 7 | 0.0889 |
| [`PWGLF`](#pwglf)                   | 9 | 0.0367 |
| [`PWGMM`](#pwgmm)                   | 12 | 0.541 |
| total                               | 59 | 0.0578 |

## Issues

### ALICE3

#### `ALICE3/Core/DelphesO2LutWriter.cxx`

```text
ALICE3/Core/DelphesO2LutWriter.cxx:53: Wrong include format for external header fwdRes.C [wrong-format-external]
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

#### `ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx`

```text
ALICE3/TableProducer/OTF/onTheFlyTrackerPid.cxx:23: Incomplete absolute path GeometryContainer.h to ALICE3/Core/GeometryContainer.h [incomplete-absolute-path]
```

### Common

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

#### `DPG/Tasks/AOTTrack/qaTrackSplitting.cxx`

```text
DPG/Tasks/AOTTrack/qaTrackSplitting.cxx:18: Ambiguous path TrackSelection.h [ambiguous]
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

### PWGDQ

#### `PWGDQ/Tasks/tableReader_withAssoc_AsymmetricPairing_workflowSpec.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_AsymmetricPairing_workflowSpec.cxx:15: Wrong include format for external header PWGDQ/Tasks/tableReader_withAssoc.cxx [wrong-format-external]
```

#### `PWGDQ/Tasks/tableReader_withAssoc_DileptonTrackPairing_workflowSpec.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_DileptonTrackPairing_workflowSpec.cxx:15: Wrong include format for external header PWGDQ/Tasks/tableReader_withAssoc.cxx [wrong-format-external]
```

#### `PWGDQ/Tasks/tableReader_withAssoc_DileptonTrackTrackPairing_workflowSpec.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_DileptonTrackTrackPairing_workflowSpec.cxx:15: Wrong include format for external header PWGDQ/Tasks/tableReader_withAssoc.cxx [wrong-format-external]
```

#### `PWGDQ/Tasks/tableReader_withAssoc_SameEventPairingBarrelOnly_workflowSpec.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_SameEventPairingBarrelOnly_workflowSpec.cxx:15: Wrong include format for external header PWGDQ/Tasks/tableReader_withAssoc.cxx [wrong-format-external]
```

#### `PWGDQ/Tasks/tableReader_withAssoc_SameEventPairingMuonOnly_workflowSpec.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_SameEventPairingMuonOnly_workflowSpec.cxx:15: Wrong include format for external header PWGDQ/Tasks/tableReader_withAssoc.cxx [wrong-format-external]
```

#### `PWGDQ/Tasks/tableReader_withAssoc_SameEventPairing_workflowSpec.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_SameEventPairing_workflowSpec.cxx:15: Wrong include format for external header PWGDQ/Tasks/tableReader_withAssoc.cxx [wrong-format-external]
```

#### `PWGDQ/Tasks/tableReader_withAssoc_workflowSpec.cxx`

```text
PWGDQ/Tasks/tableReader_withAssoc_workflowSpec.cxx:15: Wrong include format for external header PWGDQ/Tasks/tableReader_withAssoc.cxx [wrong-format-external]
```

### PWGEM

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

#### `PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx`

```text
PWGLF/TableProducer/Resonances/resonanceModuleInitializer.cxx:520: Wrong include format for external header PWGLF/Utils/EventSelectionFlagsMapping.def [wrong-format-external]
```

#### `PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx`

```text
PWGLF/TableProducer/Strangeness/lambdaJetPolarizationIons.cxx:31: Incomplete absolute path ctpRateFetcher.h to Common/CCDB/ctpRateFetcher.h [incomplete-absolute-path]
```

#### `PWGLF/Tasks/Strangeness/cascadecorrelations.cxx`

```text
PWGLF/Tasks/Strangeness/cascadecorrelations.cxx:18: Incomplete absolute path ZorroSummary.h to Common/Core/ZorroSummary.h [incomplete-absolute-path]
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
