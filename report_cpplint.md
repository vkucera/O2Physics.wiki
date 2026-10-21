# Report from cpplint

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `readability/casting` | 235 |
| total                 | 235 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`ALICE3`](#alice3)                 | 1 | 0.0397 |
| [`Common`](#common)                 | 11 | 0.256 |
| [`DPG`](#dpg)                       | 6 | 0.179 |
| [`EventFiltering`](#eventfiltering) | 7 | 0.408 |
| [`PWGCF`](#pwgcf)                   | 29 | 0.119 |
| [`PWGEM`](#pwgem)                   | 24 | 0.289 |
| [`PWGJE`](#pwgje)                   | 15 | 0.177 |
| [`PWGLF`](#pwglf)                   | 116 | 0.429 |
| [`PWGMM`](#pwgmm)                   | 14 | 0.652 |
| [`PWGUD`](#pwgud)                   | 7 | 0.134 |
| [`Tools`](#tools)                   | 3 | 0.493 |
| [`Tutorials`](#tutorials)           | 2 | 0.185 |
| total                               | 235 | 0.216 |

## Issues

### ALICE3

#### `ALICE3/Tasks/alice3-qa-multiplicity.cxx`

```text
ALICE3/Tasks/alice3-qa-multiplicity.cxx:44:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

### Common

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

#### `Common/Tasks/multiplicityQa.cxx`

```text
Common/Tasks/multiplicityQa.cxx:350:  Using C-style cast.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
```

### DPG

#### `DPG/Tasks/AOTTrack/qaEventTrackLite.cxx`

```text
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:339:  Using C-style cast.  Use static_cast<int16_t>(...) instead  [readability/casting] [4]
DPG/Tasks/AOTTrack/qaEventTrackLite.cxx:340:  Using C-style cast.  Use static_cast<int16_t>(...) instead  [readability/casting] [4]
```

#### `DPG/Tasks/AOTTrack/qaTrackSplitting.cxx`

```text
DPG/Tasks/AOTTrack/qaTrackSplitting.cxx:102:  Using C-style cast.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
```

#### `DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx`

```text
DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx:59:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
DPG/Tasks/Monitor/MC/taskMcSimpleQC.cxx:82:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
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
PWGCF/Core/CorrelationContainer.cxx:426:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:731:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:839:  Using C-style cast.  Use reinterpret_cast<THnBase*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1013:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1023:  Using C-style cast.  Use reinterpret_cast<TH2*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1173:  Using C-style cast.  Use reinterpret_cast<TH1D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1174:  Using C-style cast.  Use reinterpret_cast<TH3D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1179:  Using C-style cast.  Use reinterpret_cast<TH1D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1180:  Using C-style cast.  Use reinterpret_cast<TH3D*>(...) instead  [readability/casting] [4]
PWGCF/Core/CorrelationContainer.cxx:1433:  Using C-style cast.  Use reinterpret_cast<THnBase*>(...) instead  [readability/casting] [4]
```

#### `PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx`

```text
PWGCF/MultiparticleCorrelations/Tasks/multiparticle-correlations-ar.cxx:1307:  Using deprecated casting style.  Use static_cast<double>(...) instead  [readability/casting] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:121:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:255:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:391:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:535:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:683:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.cxx:685:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h`

```text
PWGCF/TwoParticleCorrelations/Core/SkimmingConfigurableCuts.h:80:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx`

```text
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.cxx:235:  Using C-style cast.  Use reinterpret_cast<SpecialCutBrick*>(...) instead  [readability/casting] [4]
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
PWGCF/TwoParticleCorrelations/Core/TrackSelectionFilterAndAnalysis.h:170:  Using C-style cast.  Use reinterpret_cast<TrackSelectionBrick*>(...) instead  [readability/casting] [4]
```

### PWGEM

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
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1145:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1162:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1202:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1736:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1791:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1804:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
PWGEM/Dilepton/Tasks/emEfficiencyEE.cxx:1812:  Using deprecated casting style.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
```

### PWGJE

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

### PWGLF

#### `PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx`

```text
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:72:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Nuspex/threebodymcfinder.cxx:73:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
```

#### `PWGLF/TableProducer/Strangeness/cascadefinder.cxx`

```text
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:226:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/TableProducer/Strangeness/cascadefinder.cxx:316:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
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
PWGLF/Tasks/QC/straRecoStudy.cxx:102:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:103:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:104:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:105:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:106:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:107:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:108:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:109:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:110:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:111:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:113:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:114:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:115:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:356:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:360:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:361:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:380:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:381:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:569:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:570:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:720:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:721:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/QC/straRecoStudy.cxx:722:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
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

#### `PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx`

```text
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:528:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:603:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:605:  Using deprecated casting style.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1035:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:1860:  Using C-style cast.  Use static_cast<size_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2076:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2243:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2268:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2457:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2473:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2562:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2577:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2675:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:2676:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3046:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3101:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3106:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3220:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3228:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3355:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3405:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3603:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3666:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3671:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3790:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3798:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3927:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:3980:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4168:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4230:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4235:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4348:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4355:  Using C-style cast.  Use static_cast<uint64_t>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4483:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
PWGLF/Tasks/Strangeness/lambdaspincorrderived.cxx:4538:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```

#### `PWGLF/Utils/mcCentralityModule.h`

```text
PWGLF/Utils/mcCentralityModule.h:380:  Using C-style cast.  Use reinterpret_cast<THist*>(...) instead  [readability/casting] [4]
PWGLF/Utils/mcCentralityModule.h:409:  Using C-style cast.  Use reinterpret_cast<TH1D*>(...) instead  [readability/casting] [4]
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
```

#### `PWGMM/Mult/Tasks/dndeta.cxx`

```text
PWGMM/Mult/Tasks/dndeta.cxx:477:  Using C-style cast.  Use static_cast<uint32_t>(...) instead  [readability/casting] [4]
```

#### `PWGMM/Mult/Tasks/effpt-mft.cxx`

```text
PWGMM/Mult/Tasks/effpt-mft.cxx:115:  Using C-style cast.  Use static_cast<int>(...) instead  [readability/casting] [4]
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

#### `Tutorials/OpenData/flowAnalysis.cxx`

```text
Tutorials/OpenData/flowAnalysis.cxx:90:  Using C-style cast.  Use static_cast<uint16_t>(...) instead  [readability/casting] [4]
```

#### `Tutorials/src/extendedTables.cxx`

```text
Tutorials/src/extendedTables.cxx:124:  Using C-style cast.  Use static_cast<float>(...) instead  [readability/casting] [4]
```
