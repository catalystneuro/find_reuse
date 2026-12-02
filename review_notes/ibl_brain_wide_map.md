---
dandisets: ["000045", "000149", "000409"]
---

# IBL Brain Wide Map

The International Brain Laboratory has three dandisets:

| Dandiset | Name | What it holds |
|---|---|---|
| [000045](https://dandiarchive.org/dandiset/000045) | IBL behavioral data | Behavior only, from the IBL behavior paper ([10.7554/eLife.63711](https://doi.org/10.7554/eLife.63711)) |
| [000149](https://dandiarchive.org/dandiset/000149) | IBL ephys data | An earlier release of the Brain Wide Map recordings |
| [000409](https://dandiarchive.org/dandiset/000409) | IBL - Brain Wide Map | The Brain Wide Map ([10.1038/s41586-025-09235-0](https://doi.org/10.1038/s41586-025-09235-0)) |

Most papers name none of them. They cite the Brain Wide Map paper and get the
data through the IBL ONE API, AWS (registry.opendata.aws/ibl-brain-wide-map) or
Figshare, which still counts as reuse. Call the pairs this way:

| The paper says it used | 000409 | 000149 | 000045 |
|---|---|---|---|
| Brain Wide Map neural data, or IBL Neuropixels or electrophysiology data | Reuse | Neither | Neither |
| IBL behavioral data only, from the behavior paper or its Figshare release | Neither | Neither | Reuse |
| IBL behavioral data only, with nothing that says which release | Ambiguous Reuse | Neither | Ambiguous Reuse |

Call 000149 **Reuse** only when the paper names it. A paper that cites the
Brain Wide Map paper only as background is a **Mention** on 000409.
