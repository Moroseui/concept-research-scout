# Data notice: credit and licences

This repository's **code** is under the MIT licence (see `LICENSE`).

Some files here were **derived from public medical imaging datasets**. Those files are not covered by the MIT licence. They are shared under each dataset's own licence, which is **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**: https://creativecommons.org/licenses/by-nc-sa/4.0/

The original datasets are not copied here. Get them from their official sources.

## ISLES'24 (ischemic stroke)

- **Source:** ISLES'24 training release, Zenodo record 16813698 (version 3), https://doi.org/10.5281/zenodo.16813698. Licence: CC BY-NC-SA 4.0.
- **Please cite both works:**
  1. de la Rosa, Su, Reyes et al. "ISLES'24: Final stroke infarct prediction with multimodal imaging and clinical data. Where do we stand?" *Medical Image Analysis* 116 (2027), 104362. https://doi.org/10.1016/j.media.2026.104362 (earlier version: arXiv 2408.10966).
  2. Riedel, de la Rosa et al. "ISLES'24 – A Real-World Longitudinal Multimodal Stroke Dataset." arXiv 2408.11142 (2024). Also described in *Radiology: Artificial Intelligence* 8(3):e250603 (2026), https://doi.org/10.1148/ryai.250603.
- **Files derived from it** (changed from the original: processed, resampled, summarised or used to compute results), all under CC BY-NC-SA 4.0:
  - `probes/023/`, `probes/045/`, `probes/046/`, `probes/047/`: per-patient and per-case result tables, split lists, exclusion lists and archive manifests that name ISLES'24 case IDs;
  - on the `results/probe-023-*` branches, `probes/023/results_v2/phase_c_cache/`: per-patient processed blood-volume (CBV) maps with tissue bands and region masks;
  - logs and records under `ideas/`, `evidence/`, `campaigns/` and `docs/` that quote case IDs or results from these files.

## CT-RATE (chest CT)

- **Source:** CT-RATE dataset (validation split), https://huggingface.co/datasets/ibrahimhamamci/CT-RATE. Licence: CC BY-NC-SA 4.0.
- **Please cite:** Hamamci et al. "Developing Generalist Foundation Models from a Multimodal Dataset for 3D Computed Tomography." arXiv 2403.17834.
- **Files derived from it**, under CC BY-NC-SA 4.0: the per-volume model score tables and analyses in `probes/004/` (scores computed by running a released model on CT-RATE volumes).

## Use

Files derived from these datasets may be used for **non-commercial** purposes only, with credit to the sources above, and anything you share that is derived from them must carry the same licence. The licence covers copyright and database rights only; it gives no permission concerning the patients themselves. Do not attempt to identify any patient.
