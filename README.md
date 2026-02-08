# SSVEP-Personal-DS

## Overview
This repository contains a personalized SSVEP EEG dataset collected to support research on personalization of SSVEP-based brain–computer interfaces (BCIs). The dataset and accompanying analysis charts were produced as part of the research study. Please consult [1] for complete methods and analysis details.

## Repository structure
Each subject has a dedicated folder named `S<number>` (e.g., `S1`, `S2`, …).
Inside each subject folder you will find:
- A set of EDF files (`.edf`) named according to the following pattern:
```
freq_<frequency> trial_<trial>.edf
```
where `<frequency>` is the stimulation frequency in Hz (decimal format, e.g. `7.50`), and `<trial>` is the trial index.
A file with `freq_0.00` corresponds to a baseline (background) EEG recording acquired without visual stimulation before the start of each new trial.
- Two PNG files:
  - `S<number> B_kfa.png` — bar charts of the six most compatible frequencies.
  - `S<number> W_kfa.png` — bar charts of the six least compatible frequencies.

## Charts interpretation and usage notes
- The PNG charts visualize the dataset-specific **[compatibility coefficient]**.
- `S<number> B_kfa.png` shows bar charts for the six frequencies that are most compatible with a given subject. The coefficient is computed using the fundamental stimulation frequency and its second and third harmonics (f, 2·f, 3·f).
- `S<number> W_kfa.png` shows the six least compatible frequencies. This must be taken into account when using the dataset, since half of the frequency set was intentionally selected to evoke a strong SSVEP response, while the other half was selected to evoke weak or absent responses.
- If any harmonic (2·f or 3·f) falls into the notch filter band (45–55 Hz), the corresponding **[compatibility coefficient]** value is automatically set to zero on the chart.

## Technical summary
- Number of subjects: 8
- Recording device: portable 24-channel Mitsar-EEG SmartBCI
- Channels & analysis focus: 6 occipital–parietal channels: `O1`, `O2`, `Oz`, `PO3`, `POz`, `PO4`
- Sampling rate: **250 Hz**
- Trial duration: **6 seconds** per recorded baseline/stimulus epoch
- Notch (bandstop) filter: 50 Hz mains suppression implemented with a rejection band approximately **45–55 Hz**
- Refer to [1] for exact preprocessing pipeline and recommended filtering/artefact rejection steps

## Usage recommendations
This dataset is intended for research on SSVEP frequency selection and personalization in BCI systems. Users should explicitly consider the presence of both highly compatible and intentionally incompatible frequencies when training, evaluating, or benchmarking models.

## Citation
Please cite the accompanying paper when using this dataset in academic or technical work:

[1] Kozin A. V. **Personalization of Brain–Computer Interfaces Based on the SSVEP Paradigm Considering Individual User Response Characteristics** //*International Journal of Open Information Technologies*. – 2026. – Т. 14. – №. 2. – С. 98-110.  
Available at: http://injoit.org/index.php/j1/article/view/2342/
