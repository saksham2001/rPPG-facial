# Robust Remote Heart Rate Monitoring via Multi-Region Facial Photoplethysmography

**Authors:** Mohamed Elgendi, Emilie Rolland-Piegue, Saksham Bhutani, Carlo Menon


## Overview

This code evaluates 18 anatomical facial landmarks as Regions of Interest (ROIs) for remote photoplethysmography (rPPG)-based heart-rate estimation. It compares single-landmark performance against combinations of landmarks across three public datasets (MR-NIRP, UBFC-PHYS, LGI-PPGI). The rPPG signal is extracted using the chrominance-based CHROM method via an extended version of the [pyVHR](https://github.com/phuselab/pyVHR) framework.

The framework is built on top of pyVHR by Bocconi et al.:
- Boccignone et al. (2022). pyVHR: a Python framework for remote photoplethysmography. *PeerJ Computer Science*. DOI: 10.7717/peerj-cs.929
- Boccignone et al. (2020). An Open Framework for Remote-PPG Methods and their Assessment. *IEEE Access*. DOI: 10.1109/ACCESS.2020.3040936

<img src="./img/landmarks_def.png" width="800">

---

## Repository Structure

```
rPPG-facial/
├── constants.py                          # Dataset paths, eliminated subjects, video metadata
├── setup.py                              # Package setup
├── pyVHR_env.yml / gpu_pyvhr.yml        # Conda environment files (CPU / GPU)
│
├── pyVHR/                               # Core framework (extended from pyVHR)
│   ├── analysis/
│   │   └── pipelineLandmarks.py         # Main landmark-based rPPG pipeline
│   ├── BVP/
│   │   └── methods.py                   # rPPG algorithms including CHROM (cpu_CHROM)
│   ├── BPM/
│   │   └── BPM.py                       # Heart rate estimation from BVP signals
│   ├── extraction/
│   │   └── sig_processing.py            # Landmark ROI definition and RGB extraction
│   ├── datasets/                        # Dataset interfaces (MR_NIRP, LGI_PPGI, UBFC_PHYS)
│   └── utils/
│       └── errors.py                    # Evaluation metrics: MAE (ΔBPM), DTW, PCC, SNR
│
├── notebooks_landmark/                  # All experiment notebooks
│   ├── dataset_inspection.ipynb         # Step 1: PPG quality filtering (Section: Data Pre-Processing)
│   ├── extract_landmarks.ipynb          # Step 2: Batch RGB extraction for all videos
│   ├── analyze.ipynb                    # Step 3: Individual + combination landmark analysis
│   ├── pipeline.ipynb                   # Example: run the pipeline on a single video
│   └── analyze.py                       # Helper functions used by analyze.ipynb
│
└── result/                              # Pre-computed HDF5 result files
    ├── MR_NIRP/
    │   ├── MR_NIRP_18.h5               # 18 individual landmark results
    │   ├── MR_NIRP_combine.h5          # Landmark combination results
    │   └── MR_NIRP_rPPG.h5            # Holistic (whole-face) baseline results
    ├── LGI_PPGI/
    │   ├── LGI_PPGI_18.h5
    │   ├── LGI_PPGI_combine.h5
    │   └── LGI_PPGI_rPPG.h5
    └── UBFC_PHYS/
        ├── UBFC_PHYS_18.h5
        └── UBFC_PHYS_combine.h5
```

---

## Installation

Create and activate the conda environment:

```bash
# GPU environment (recommended):
conda env create --name rppg_env --file=gpu_pyvhr.yml
conda activate rppg_env

# CPU-only environment:
conda env create --name rppg_env --file=pyVHR_env.yml
conda activate rppg_env
```

Install the package:

```bash
pip install -e .
```

---

## Dataset Setup

Download the three datasets and update the dataset root path in `constants.py` (line 15):

```python
path = f'D:/datasets_rppg/{dataset_name}'   # <-- change to your local path
```

The expected folder names under your dataset root are:
- `MR-NIRP_indoor/` for MR-NIRP
- `LGI-PPGI-DB/` for LGI-PPGI
- `UBFC-Phys/` for UBFC-PHYS

Dataset download links:
- **UBFC-PHYS**: https://ieee-dataport.org/open-access/ubfc-phys-2
- **LGI-PPGI**: https://github.com/partofthestars/LGI-PPGI-DB
- **MR-NIRP**: https://computationalimaging.rice.edu/mr-nirp-dataset/

---

## Reproducing the Paper Results

All analysis notebooks are in `notebooks_landmark/`. Steps 1–2 produce the pre-computed `.h5` files already included in `result/`. If you want to skip re-extraction and go straight to analysis, jump to Step 3.

### Step 1 — Data Pre-Processing: PPG Quality Filtering
**Notebook:** `notebooks_landmark/dataset_inspection.ipynb`
**Paper section:** *Data Pre-Processing*

Filters dataset videos by reference PPG signal quality using skewness (threshold: 0.11) and SNR (threshold: 6 dB). Videos where both metrics fall below threshold are excluded. The 14 excluded UBFC-PHYS subjects are already stored in `constants.py`:
```python
eliminated_subjects = ['s4', 's14', 's15', 's21', 's22', 's24', 's26',
                       's33', 's35', 's38', 's48', 's54', 's55', 's56']
```

### Step 2 — Signal Extraction: Batch Landmark RGB Extraction
**Notebook:** `notebooks_landmark/extract_landmarks.ipynb`
**Paper section:** *Skin and ROI Extraction*, *rPPG Signal Extraction*

Runs the `PipelineLandmarks` pipeline over all videos in each dataset and saves the per-landmark BPM and DTW results to HDF5 files in `result/`. Uses the CHROM method (`cpu_CHROM` in `pyVHR/BVP/methods.py`) with 10 s non-overlapping windows.

Two result types are generated per dataset:
- `*_18.h5` — results for each of the 18 individual landmarks
- `*_combine.h5` — results for all combinations of up to 5 landmarks from the top-11 candidate set

### Step 3 — Analysis: Individual and Combination Landmark Comparison
**Notebook:** `notebooks_landmark/analyze.ipynb`
**Paper section:** *Results*

Loads the pre-computed `.h5` files from `result/` and reproduces all figures and tables in the paper:
- Boxplots of ΔBPM, DTW, and Overall Score (OS) per landmark (Figures 8, 10)
- Tukey HSD post-hoc statistical comparisons (Figures 9, 11)
- Occlusion analysis — effect of beard, glasses, fringe (Table 1)
- Distribution of ΔBPM for combinations vs. individual landmarks (Figures 13, 14)
- Top combination tables (Tables 2, 3, 4)
- Best combination across still and motion conditions

Helper functions are in `notebooks_landmark/analyze.py`, including `format_data()` which computes the Overall Score (OS):
```python
OS = (1/2) * (ΔBPM_normalized + DTW_normalized)
```

---

## Single-Video Example

**Notebook:** `notebooks_landmark/pipeline.ipynb`

To run the landmark pipeline on a single video:

```python
from pyVHR.analysis.pipelineLandmarks import PipelineLandmarks

wsize = 10                  # window size in seconds
roi_approach = 'landmark'
sampling_method = 'random'
nb_sample_points = 2000
bpm_est = 'clustering'
methods = ['cpu_CHROM']

dataset_name = 'MR_NIRP'
videoIdx = 0
landmarks = ['glabella', 'chin', 'left_malar', 'right_malar']

pipe = PipelineLandmarks()
res = pipe.run_pipeline(dataset_name,
                        videoIdx,
                        res=None,
                        landmarks=landmarks,
                        roi_approach=roi_approach,
                        sampling_method=sampling_method,
                        nb_sample_points=nb_sample_points,
                        winsize=wsize,
                        methods=methods,
                        visualize=True,
                        verb=True,
                        cuda=False)

res.dataFrame   # view results
```

---

## Key Implementation Details

| Component | File | Description |
|-----------|------|-------------|
| Landmark pipeline | `pyVHR/analysis/pipelineLandmarks.py` | `PipelineLandmarks.run_pipeline()` — end-to-end processing |
| CHROM rPPG method | `pyVHR/BVP/methods.py` | `cpu_CHROM()` / `cupy_CHROM()` / `torch_CHROM()` |
| Landmark ROI definition | `pyVHR/extraction/sig_processing.py` | MediaPipe keypoint → polygon mapping |
| MediaPipe keypoints table | `notebooks_landmark/analyze.ipynb` (Appendix) | Correspondence between landmarks and MediaPipe indices |
| Bandpass filter | `pyVHR/BVP/filters.py` | Butterworth filter, 0.65–4.0 Hz (40–200 BPM) |
| Evaluation metrics | `pyVHR/utils/errors.py` | `getErrors()` — computes ΔBPM (MAE), DTW, PCC, RMSE, SNR |
| Overall Score | `notebooks_landmark/analyze.py` | `format_data()` — min-max normalisation + OS computation |
| PPG quality SQIs | `notebooks_landmark/dataset_inspection.ipynb` | Skewness and SNR thresholds |
| Dataset paths / metadata | `constants.py` | Paths, eliminated subjects, video category labels |

---

## Pre-Computed Results

The `result/` directory contains pre-computed HDF5 files that can be loaded directly in `analyze.ipynb` without re-running extraction:

| File | Contents |
|------|----------|
| `MR_NIRP/MR_NIRP_18.h5` | 18 individual landmarks, MR-NIRP dataset |
| `MR_NIRP/MR_NIRP_combine.h5` | Landmark combinations, MR-NIRP dataset |
| `MR_NIRP/MR_NIRP_rPPG.h5` | Holistic baseline, MR-NIRP dataset |
| `LGI_PPGI/LGI_PPGI_18.h5` | 18 individual landmarks, LGI-PPGI dataset |
| `LGI_PPGI/LGI_PPGI_combine.h5` | Landmark combinations, LGI-PPGI dataset |
| `LGI_PPGI/LGI_PPGI_rPPG.h5` | Holistic baseline, LGI-PPGI dataset |
| `UBFC_PHYS/UBFC_PHYS_18.h5` | 18 individual landmarks, UBFC-PHYS dataset |
| `UBFC_PHYS/UBFC_PHYS_combine.h5` | Landmark combinations, UBFC-PHYS dataset |

---

## License

MIT License

---

## Contact

For questions about the code, contact: emilie.rlpg@gmail.com, sakshambhutani2001@gmail.com or moe.elgendi@hest.ethz.ch

<!-- ## Authors and Acknowledgment

Research supervised by Dr. Mohamed Elgendi (Khalifa University / ETH Zurich) and Prof. Dr. Carlo Menon (ETH Zurich). Code developed by Emilie Rolland-Piegue and Saksham Bhutani. -->
