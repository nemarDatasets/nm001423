[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001423-blue)](https://doi.org/10.82901/nemar.nm001423)

# Resting-State High-Density EEG using EGI GES 300 with 256 Channels of Healthy Elders, People with Subjective and Mild Cognitive Impairment and Alzheimer's Disease

## Overview (3-Participant Subset)

This NEMAR BIDS-EEG release is a **three-participant subset** (`sub-01`, `sub-02`, `sub-03`; 3 continuous resting-state EEG recordings, 0.5000 hours total) converted from the public Zenodo repository *"Resting-State High-Density EEG using EGI GES 300 with 256 Channels of Healthy Elders, People with Subjective and Mild Cognitive Impairment and Alzheimer's Disease"* (https://doi.org/10.5281/zenodo.4316608, Version 1, `CC-BY-4.0`).

- **Scope vs. full study:** While the study description on Zenodo describes a full clinical cohort of 230 participants recruited at GAADRD / U.H. AHEPA, the public Zenodo archive (`10.5281/zenodo.4316608`) provides four sample `.mat` resting-state recordings. This BIDS release converts three of those four sample files (`sub-01`, `sub-02`, `sub-03`; 1 recording per participant, 257 channels at 250 Hz in BrainVision `.vhdr`/`.vmrk`/`.eeg` format) and omits the fourth sample file. No selection rule for the three converted files, and no reason for omitting the fourth, is recorded in the source or in this release. No participant-level diagnoses or source clinical identifiers are included in the BIDS participant table.

## Channels and Acquisition

- **Subjects:** 3 (`sub-01`, `sub-02`, `sub-03`)
- **Recordings:** 3 continuous BrainVision EEG recordings (`task-rest`, 0.5000 h total)
- **Channels:** 257 channels per recording (EGI GES 300 high-density EEG, units `µV`, listed in `*_channels.tsv`)
- **Sampling rate:** 250 Hz (`*_eeg.json`)
- **Recording length:** Each release recording is 600 s long (150,000 samples per channel at 250 Hz; each `.eeg` file holds 154,200,000 bytes, i.e. 257 channels x 150,000 samples x 4-byte float). The source describes fifteen-minute resting recordings ("Fifteen-minute resting EEG activity was recorded for all the participants", with eyes-open and eyes-closed periods of "at least 2–3 min for each period"). The four public source sample files are named as filtered and segmented (`.fil.seg..mat`), and the source does not state which portion of the fifteen-minute recording they contain.

## Source Preprocessing

The source describes this preprocessing (verbatim from Zenodo `10.5281/zenodo.4316608`):

> In detail, the HD-EEG data were analyzed offline in order to detect any artifact, as well as to conduct pre-processing (filtering, segmentation, bad channel replacement) using Net Station 4.3 software (EGI). HD-EEG data were initially filtered with a 5th-order bandpass Butterworth IIR filter of 0.3–30 Hz. Once the segmentation was completed, the detection of artifacts was performed by using the Net Station artifact detection tool for the automatic detection of excessive eye blinking and movement. Afterward, the signals were baseline corrected using 200 msec before the start of the experiment period and average re-referenced to transform them into reference-independent values.

The release data are converted from those preprocessed source sample files (named `.fil.seg`), not from unprocessed recordings. The source states that the signals were recorded relative to a vertex reference electrode (Cz) with AFz as ground; it does not state separately which of the steps above (artifact detection, baseline correction, average re-reference) are included in the four sample files.

## Ethics

Source ethics approval and informed consent (verbatim from Zenodo `10.5281/zenodo.4316608`):

> The study was carried out in accordance with the Declaration of Helsinki and received approval by the Scientific and Ethics Committee of GAADRD (No56_27/11/2016), and written informed consent was obtained from all participants prior to their participation in the study.

No new human-subjects data were collected for this BIDS format conversion.

## Source and License

- **Source DOI:** `10.5281/zenodo.4316608` (Version 1, https://doi.org/10.5281/zenodo.4316608)
- **Authors:** Ioulietta Lazarou, Kostas Georgiadis, Spiros Nikolopoulos, Vangelis Oikonomou, Ioannis Kompatsiaris
- **License:** `CC-BY-4.0` (see `LICENSE`)

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: 3-participant subset scope, acquisition summary, ethics, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: official CC-BY-4.0 license text.
- `participants.tsv` / `participants.json`: participant table (3 participants).
- `sub-01/eeg/` .. `sub-03/eeg/` and `sub-*/sub-*_scans.tsv`: 3 continuous 257-channel 250 Hz BrainVision resting-state EEG recordings with sidecars and channel tables.
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary.
