# MIT-BIH ECG Arrhythmia Classification

## Project Overview

This project investigates automated ECG heartbeat classification using
the **MIT-BIH Arrhythmia Database**. The workflow covers dataset
acquisition and auditing, ECG preprocessing, heartbeat-window
preparation, and the development of a baseline deep-learning classifier.

This repository snapshot documents the project through the **preliminary
Baseline 1D CNN training stage**. It is an intermediate research
milestone, not a report of completed final evaluation.

## Dataset

-   **Dataset:** MIT-BIH Arrhythmia Database
-   **Source:** PhysioNet
-   **Sampling frequency:** 360 Hz
-   **Heartbeat window length:** 321 samples
-   **Classification scheme:** Five AAMI classes

  Class   Description
  ------- --------------------------------
  N       Normal and related beats
  S       Supraventricular ectopic beats
  V       Ventricular ectopic beats
  F       Fusion beats
  Q       Unknown or paced-related beats

The project uses a documented annotation-mapping policy and preserves
its data-audit and split decisions.

## Data Auditing and Preprocessing

The project established an auditable preprocessing workflow that
includes:

-   Dataset-file integrity and checksum verification.
-   ECG signal and annotation inspection.
-   ECG lead selection.
-   Beat-window extraction and quality assessment.
-   Patient-wise dataset splitting to reduce patient-level data leakage.

### ECG Lead Selection

MLII is the preferred lead. V5 is used as a fallback only for records
102 and 104, according to the project's documented lead-selection
policy.

### Frozen Signal-Processing Configuration

The approved preprocessing configuration is:

-   Butterworth bandpass filter
-   Passband: 1.0--40.0 Hz
-   Filter order: 3
-   Second-order sections (SOS)
-   Zero-phase filtering using `sosfiltfilt`
-   Sampling frequency: 360 Hz
-   No resampling
-   No notch filter

### Dataset Split

The frozen patient-wise split contains:

-   Training: 34 records
-   Validation: 7 records
-   Testing: 7 records

The split and preprocessing decisions are maintained in the project's
configuration and audit documentation.

### Extracted Heartbeat Windows

The preprocessing pipeline retained **109,435 windows** from **109,494
annotated beats** (approximately **99.95%** retention).

## Methodological Reference

A key methodological reference for the five-class AAMI
heartbeat-classification framework is:

> de Chazal, P., O'Dwyer, M., and Reilly, R. B. (2004). "Automatic
> Classification of Heartbeats Using ECG Morphology and Heartbeat
> Interval Features." *IEEE Transactions on Biomedical Engineering*,
> 51(7), 1196--1206.

DOI:
[10.1109/TBME.2004.827359](https://doi.org/10.1109/TBME.2004.827359)

This paper is used as a methodological reference. The current project
retains its own documented data-handling, preprocessing, and
experimental decisions.

## Baseline Model

### 1D Convolutional Neural Network

A one-dimensional convolutional neural network (1D CNN) was selected as
the initial baseline model. It is intended to learn temporal and
morphological patterns directly from one-dimensional ECG heartbeat
windows.

-   **Input:** 321-sample ECG heartbeat windows
-   **Output:** Five classes (`N`, `S`, `V`, `F`, `Q`)
-   **Training environment:** Google Colab
-   **Model-selection metric:** `macro_f1_nsvq`

The accompanying notebook contains the training implementation and
recorded cell outputs.

## Preliminary Training Status

The available checkpoint records the following intermediate result:

  Metric                   Recorded value
  --------------------- -----------------
  Checkpoint epoch                      7
  Validation Macro F1            0.704052
  Selection metric        `macro_f1_nsvq`

The checkpoint and training history were saved as experiment artifacts.
These values describe the recorded intermediate checkpoint only. They
must not be interpreted as final test performance or completed model
performance.

## Repository Contents

The repository is intended to be organized as follows (actual filenames
may differ slightly depending on the uploaded report and experiment
export):

``` text
MIT-BIH-Arrhythmia-Research/
├── README.md
├── training/
│   └── MITBIH_01_Baseline_CNN_Training.ipynb
├── results/
│   ├── best_model.pt
│   ├── training_history.csv
│   ├── training_config.json
│   ├── model_summary.txt
│   └── normalization_stats.json
└── reports/
    └── Training_Report.pdf
```

Only include files that are actually present in the repository. The
model checkpoint (`best_model.pt`) may be large; if it exceeds GitHub's
regular file-size limit, use Git LFS or provide a suitable external
storage link rather than omitting that limitation.

## Current Project Status

### Completed

-   Dataset acquisition and integrity auditing.
-   Annotation handling and five-class mapping.
-   ECG lead-selection policy.
-   Preprocessing configuration approval and freezing.
-   Patient-wise train/validation/test split.
-   Heartbeat-window extraction and quality assessment.
-   Initial Baseline 1D CNN implementation.
-   Preliminary training through the recorded Epoch 7 checkpoint.
-   Preservation of the model checkpoint and training history.

### Remaining Work

-   Continue and complete model training.
-   Perform final evaluation on the held-out test set.
-   Analyze class-wise metrics and confusion matrix.
-   Assess minority-class performance.
-   Compare subsequent experiments against the baseline.

## Reproducibility

The project maintains configuration files, audit decisions, split
information, notebook code, and experiment outputs to support
transparent tracking and reproducibility. Consult the accompanying
notebook and reports for the implementation details available at this
project stage.

## Disclaimer

This is an academic research and engineering project involving ECG
signal processing and heartbeat classification. It is not a medical
device and must not be used as a substitute for professional medical
diagnosis or clinical decision-making.

------------------------------------------------------------------------

**Project:** MIT-BIH ECG Arrhythmia Classification\
**Current milestone:** Baseline 1D CNN --- Preliminary Training\
**Recorded checkpoint:** Epoch 7
