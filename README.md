# Resting-State High-Density EEG using EGI GES 300 with 256 Channels of Healthy Elders, People with Subjective and Mild Cognitive Impairment and Alzheimer's Disease

## Overview (3-Participant Subset)

This NEMAR BIDS-EEG release is a **three-participant subset** (`sub-01`, `sub-02`, `sub-03`; 3 continuous resting-state EEG recordings, 0.5000 hours total) converted from the public Zenodo repository *"Resting-State High-Density EEG using EGI GES 300 with 256 Channels of Healthy Elders, People with Subjective and Mild Cognitive Impairment and Alzheimer's Disease"* (https://doi.org/10.5281/zenodo.4316608, Version 1, `CC-BY-4.0`).

- **Scope vs. full study:** While the study description on Zenodo describes a full clinical cohort of 230 participants recruited at GAADRD / U.H. AHEPA, the public Zenodo archive (`10.5281/zenodo.4316608`) provides four sample `.mat` resting-state recordings. This BIDS release converts three of those four sample files (`sub-01`, `sub-02`, `sub-03`; 1 recording per participant, 257 channels at 250 Hz in BrainVision `.vhdr`/`.vmrk`/`.eeg` format) and omits the fourth sample file. No participant-level diagnoses or source clinical identifiers are included in the BIDS participant table.

## Channels and Acquisition

- **Subjects:** 3 (`sub-01`, `sub-02`, `sub-03`)
- **Recordings:** 3 continuous BrainVision EEG recordings (`task-rest`, 0.5000 h total)
- **Channels:** 257 channels per recording (EGI GES 300 high-density EEG, units `µV`, listed in `*_channels.tsv`)
- **Sampling rate:** 250 Hz (`*_eeg.json`)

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
