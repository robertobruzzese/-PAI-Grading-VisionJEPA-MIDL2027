# What Drives PAI Grading?

**Disentangling Annotation Geometry, Local Appearance, and Global Context in Panoramic Radiographs**

Research code and experimental notebooks accompanying a manuscript prepared for **Medical Imaging with Deep Learning (MIDL) 2027**.

## Overview

This project investigates which information sources contribute to classification of **Periapical Index (PAI) grades 3, 4, and 5** in panoramic dental radiographs, assuming that lesion bounding boxes are already available. It compares:

- **Annotation geometry:** bounding-box area and other geometric features without image pixels.
- **Scale-normalized local appearance:** a lesion-centered CNN using bounding-box-relative crops.
- **Scale-Preserving Local Control (SP-LC):** the same CNN architecture using fixed-size local windows.
- **Global panoramic representation:** frozen Vision-JEPA features extracted from panoramic images.
- **Global–Local fusion:** classification using concatenated frozen global and local features.

The work studies information sources and representation design; it is **not** an end-to-end lesion detection system.

## Notebooks

The `notebooks/` directory contains the original research notebooks (filenames retained for traceability):

| Notebook | Main purpose |
| --- | --- |
| `Project8_VisionJEPA_ApicalPeriodontitis_PRESENTATION_v3 (1)(1).ipynb` | Vision-JEPA pipeline, global representation, and original evaluation. This is a curated presentation notebook. |
| `Project8_POSTHOC_MEDICAL_IMAGING_EXTENSIONS_v2-1_AUTONOMOUS (1)(1).ipynb` | Post-hoc medical-imaging experiments, including local representations, geometry-related analyses, and fusion. |
| `Project8_PUBLICATION_01_SP_LC_Geometry_Audit_RIPRODOTTO (1)(1).ipynb` | Geometry and crop-construction audit for the SP-LC comparison. |
| `Project8_PUBLICATION_02_SP_LC_Experiment_PRETRAINING (1)(1).ipynb` | Fixed-window SP-LC experiment and its experimental protocol. |

These are **research notebooks**, not yet a unified, one-command reproduction pipeline. Some cells may depend on intermediate artifacts or earlier notebook stages. Review notebook-specific instructions before running them.

## Dataset

The experiments use the public **Panoramic Radiographs with Periapical Lesions** dataset (Mendeley Data, Version 3):

- Dataset DOI: **10.17632/kx52tk2ddj.3**
- Reference: Do et al., *A dataset of apical periodontitis lesions in panoramic radiographs for deep-learning-based classification and detection*, *Data in Brief* **54** (2024), 110486. DOI: **10.1016/j.dib.2024.110486**.

The study used **3,924 panoramic radiographs** and **6,741 usable PAI 3–5 lesion annotations**. The experimental partition was performed at the **radiograph level**, not the patient level; patient identifiers were unavailable.

**The dataset is not included in this repository.** Obtain it from the original provider and follow its licensing and use conditions.

### Expected local data layout

The original notebooks commonly resolve dataset paths relative to the **current working directory**. In particular, they expect directories named:

```text
Original JPG Images/
Image Annots/
```

Place those directories in the working directory used to launch the notebooks, or adapt the configuration cells to your local layout. The `notebooks/` directory can remain separate. Do not commit the downloaded radiographs or annotations to GitHub without confirming redistribution permissions.

## Environment and execution

1. Install a compatible Python environment with Jupyter, PyTorch, torchvision, NumPy, pandas, Pillow, scikit-learn, and the other libraries imported by the relevant notebook.
2. Download and unpack the dataset locally.
3. Set the working directory and dataset paths in the notebook configuration cells.
4. Execute the notebook sections in their documented order and verify any referenced checkpoints or cached features.

Exact package versions and full cross-notebook dependencies have **not yet been locked** into a validated `requirements.txt` or environment file. Results may depend on hardware, library versions, random seeds, and saved intermediate artifacts.

## Results reported in the manuscript

The following are **validation** Macro-F1 results, not independent held-out test estimates for the post-hoc experiments:

| Representation / control | Validation Macro-F1 |
| --- | ---: |
| Global RAW-JEPA | 0.3867 ± 0.0024 |
| Scale-Preserving Local (SP-LC) | 0.4330 ± 0.0314 |
| Scale-Normalized Local | 0.7663 ± 0.0031 |
| Global–Local fusion | 0.7693 ± 0.0055 |
| Area-only | 0.7850 |
| Geometry-only | 0.7887 |

Neural results summarize seeds **42, 123, and 456**; geometry-only controls are single-run baselines. Only the original global RAW-JEPA pipeline underwent held-out test evaluation, with test Macro-F1 **0.3174 ± 0.0021**. The held-out test partition was not reused for the post-hoc comparisons.

**Interpretation:** annotation geometry is strongly associated with PAI grades, while discrimination remains substantial with scale-normalized lesion-centered crops. The local-versus-SP-LC comparison jointly changes lesion scale, anatomical context, and effective resolution; it does not isolate a causal scale effect. These results do not prove that an image-based model exploits annotation shortcuts.

## Reproducibility and responsible sharing

- Keep the train/validation/test protocol unchanged when comparing reported results.
- Do not use the held-out test partition to tune post-hoc experiments.
- Inspect notebook outputs, local paths, credentials, and any embedded clinical imagery before publishing a public repository.
- Large datasets, model checkpoints, and generated artifacts are not included by default.
- Patient-level independence cannot be guaranteed from the available metadata.

## Citation

If you use this repository, please cite the accompanying MIDL 2027 manuscript once its official bibliographic record is available:

> Bruzzese, R. *What Drives PAI Grading? Disentangling Annotation Geometry, Local Appearance, and Global Context in Panoramic Radiographs.* Manuscript submitted to MIDL 2027.

## License

**No software license has been selected yet.** Until a license is added, do not assume permission to reuse or redistribute the code beyond what applicable law permits. The dataset is governed separately by its original terms.
