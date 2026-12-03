---
dandisets: ["000574"]
---

# Boran et al. verbal working memory and OpenNeuro ds004752

[000574](https://dandiarchive.org/dandiset/000574) holds the recordings behind
Boran et al. 2019
([10.1126/sciadv.aav3687](https://doi.org/10.1126/sciadv.aav3687)), described
in the data descriptor Boran et al. 2020
([10.1038/s41597-020-0364-3](https://doi.org/10.1038/s41597-020-0364-3)): nine
epilepsy patients performing a verbal Sternberg task, with scalp EEG, iEEG and
medial temporal lobe units.

OpenNeuro
[ds004752](https://openneuro.org/datasets/ds004752/versions/1.0.1), released
with Dimakopoulos et al. 2022
([10.7554/eLife.78677](https://doi.org/10.7554/eLife.78677)), holds scalp EEG
and iEEG from 15 patients in the same task. Its sub-01 to sub-09 are the nine
patients in 000574:

- Both were recorded under the same ethics approval, PB-2016-02055. Boran et
  al. 2020 gives it under Subjects, and ds004752 gives it under
  `EthicsApprovals` in
  [dataset_description.json](https://github.com/OpenNeuroDatasets/ds004752/blob/1.0.1/dataset_description.json).
- The age, sex and pathology of sub-01 to sub-09 in ds004752's
  [participants.tsv](https://github.com/OpenNeuroDatasets/ds004752/blob/1.0.1/participants.tsv)
  match subjects 1 to 9 in Table 1 of Boran et al. 2020, and its
  `sciAdv_identifier` column numbers them 1 to 9.

A paper that reused ds004752 or the Dimakopoulos et al. 2022 recordings is
**Reuse** on 000574, even though ds004752 has six patients 000574 does not:

```text
Obtained from OpenNeuro ds004752, not DANDI. DANDI:000574 holds 9 of its 15 subjects.
```
