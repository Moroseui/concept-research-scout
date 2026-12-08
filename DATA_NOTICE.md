# Data notice: credit and licences

This repository's **code** is under the MIT licence (see `LICENSE`).

Some files here were **derived from public medical imaging datasets**. Each dataset's own terms apply to them, as set out below.

The original datasets are not copied here. Get them from their official sources.

## ISLES'24 (ischemic stroke)

- **Source:** ISLES'24 training release, Zenodo record 16813698 (version 3), https://doi.org/10.5281/zenodo.16813698. Licence: CC BY-NC-SA 4.0.
- **Please cite both works:**
  1. de la Rosa, Su, Reyes et al. "ISLES'24: Final stroke infarct prediction with multimodal imaging and clinical data. Where do we stand?" *Medical Image Analysis* 116 (2027), 104362. https://doi.org/10.1016/j.media.2026.104362 (earlier version: arXiv 2408.10966).
  2. Riedel, de la Rosa et al. "ISLES'24 – A Real-World Longitudinal Multimodal Stroke Dataset." arXiv 2408.11142 (2024). Also described in *Radiology: Artificial Intelligence* 8(3):e250603 (2026), https://doi.org/10.1148/ryai.250603.
- **Licence for material adapted from it:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0), https://creativecommons.org/licenses/by-nc-sa/4.0/
- **Files adapted from it** (changed from the original: processed, resampled, summarised or used to compute results):
  - `probes/023/`, `probes/045/`, `probes/046/`, `probes/047/`: per-patient and per-case result tables, split lists, exclusion lists and archive manifests that name ISLES'24 case IDs;
  - on the `results/probe-023-*` branches, `probes/023/results_v2/phase_c_cache/`: per-patient processed blood-volume (CBV) maps with tissue bands and region masks;
  - logs and records under `ideas/`, `evidence/`, `campaigns/` and `docs/` that quote case IDs or results from these files.

## CT-RATE (chest CT)

- **Source:** CT-RATE dataset (validation split), https://huggingface.co/datasets/ibrahimhamamci/CT-RATE. Access is gated: its terms allow academic, research and educational use only, do not allow redistributing the dataset or any portion of it, and require any shared derived data to respect the dataset's privacy and confidentiality terms.
- **Please cite:** Hamamci et al. "Developing Generalist Foundation Models from a Multimodal Dataset for 3D Computed Tomography." arXiv 2403.17834.
- **What this repository keeps:** in `probes/004/results_v2/`, only aggregate results (summary statistics per reconstruction-kernel stratum and model output, with confidence intervals) and run records with volume names removed. Files that listed CT-RATE volume names, patient numbers, reconstruction settings or file hashes, or scores per volume, were removed from the main branch on 8 Dec 2026 to follow these terms. Earlier commits and other branches still hold them; anyone using them must hold CT-RATE access and follow its terms.

## Use

Material adapted from ISLES'24 may be used for **non-commercial** purposes only, with credit to the sources above, and adaptations of it that you share must carry the same licence. CT-RATE material is subject to CT-RATE's own terms above. These licences and terms cover copyright and database rights only; they give no permission concerning the patients themselves. Do not attempt to identify any patient.
