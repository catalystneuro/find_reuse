---
dandisets: ["000020"]
---

# Allen Patch-seq, mouse visual cortex

The Allen Cell Types Database is a collection of separate projects
([list](https://knowledge.brain-map.org/data?filter.subProgram.shortTitle=CONTAINS%7EAllen+Cell+Types+Database)).
000020 sits inside one of them:

- **Allen Cell Types Database**
  - **Mouse PatchSeq VIS** ("Neurons in Mouse Primary Visual Cortex",
    [project page](https://knowledge.brain-map.org/data/1HEYEW7GMUKWIQW37BO)).
    Primary paper: Gouwens et al. 2020, "Integrated Morphoelectric and
    Transcriptomic Classification of Cortical GABAergic Cells", Cell
    ([10.1016/j.cell.2020.09.057](https://doi.org/10.1016/j.cell.2020.09.057)).
    Allen cites it as "Allen Cell Types Database -- Mouse Patch-seq". Its data
    are split across three archives:
    - Electrophysiology: DANDI, [000020](https://dandiarchive.org/dandiset/000020)
    - Morphology: Brain Image Library
    - Transcriptomics: NeMO
  - **Mouse Cell Types ME**
    ([project page](https://knowledge.brain-map.org/data/96Z2YF631OXV8E9QRE9)).
    Primary paper: Gouwens et al. 2019, "Classification of electrophysiological
    and morphological neuron types in the mouse visual cortex", Nature
    Neuroscience
    ([10.1038/s41593-019-0417-0](https://doi.org/10.1038/s41593-019-0417-0)).
    Allen cites it as "Allen Cell Types Database -- Mouse
    Morphology-Electrophysiology". Not in 000020.
  - Other projects (human cells, transcriptomics surveys and more). Not in
    000020.

A paper that says only that it used the Allen Cell Types Database may have
used any of these projects. Take particular care with Mouse Cell Types ME: it
shares the first author, the brain area and the recording method with Mouse
PatchSeq VIS, and papers often cite Gouwens et al. 2019 and 2020 together, but
none of its cells are in 000020.

Call the pair this way:

| The paper says it used | 000020 |
|---|---|
| Electrophysiology from Mouse PatchSeq VIS: Patch-seq data, or Allen Cell Types data with Gouwens et al. 2020 or the Mouse Patch-seq dataset cited as the source | Reuse |
| Only the morphology or transcriptomics from Mouse PatchSeq VIS | Neither |
| Allen Cell Types data with Gouwens et al. 2019 or celltypes.brain-map.org cited as the source, and Gouwens et al. 2020 cited only as background | Mention |

A paper that used only the morphology or transcriptomics did reuse data from
Gouwens et al. 2020, but not data that 000020 holds. The citing paper's text
cannot show what the dandiset holds, so the pair is a pipeline error, not a
model error.
