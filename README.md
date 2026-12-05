[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001157-blue)](https://doi.org/10.82901/nemar.nm001157)

# Data set of manuscript entiteld Sigma Oscillations Protect or Reinstate Motor Memory Depending on their Temporal Coordination with Slow Waves

## What this dataset is

BIDS (raw) EEG dataset: Data set of manuscript entiteld Sigma Oscillations Protect or Reinstate Motor Memory Depending on their Temporal Coordination with Slow Waves. This deposit contains 18 participant(s); 18 EEG recording(s); task(s): nap. Source record: https://zenodo.org/records/6642860.
Upstream record description (quoted, including the typo in the title; it names files of the upstream record, several of which are NOT in this deposit: the .edf copies, the *_Pauselog.txt marker logs, the sleep-score archive, the survey and behavioural files and ID_correspondance.txt): Data set of manuscript entiteld Sigma Oscillations Protect or Reinstate Motor Memory Depending on their Temporal Coordination with Slow Waves EEG files : Brainvision *.dat; *.edf : eeg files of the experimental nap *.vhdr: corresponding header files *.vmrk: corresponding marker files time starting from recording sample *._Pauselog.txt: markers with condition in the stimulation computer time Sleep Scores: Scores by the sleep technician (one file per participants). Surveys: General survey (first screening) and complete survey (for inclusion). Code correspondance is provided in ID_correspondance.txt BehavData: For each participant, a text file with all the cues and responses logged for each tasks. *_raw.txt are present when an issue arised during experiment and a task needed to be re-started.

This BIDS dataset contains 18 recordings (18 BrainVision) from 18 subject labels, 28.2 h of data in total (measured from the file headers).


## Citation and contact

Judith Nicolas, Geneviève Albouy, Brad R. King. "Data set of manuscript entiteld Sigma Oscillations Protect or Reinstate Motor Memory Depending on their Temporal Coordination with Slow Waves". https://zenodo.org/records/6642860. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Data set of manuscript entiteld Sigma Oscillations Protect or Reinstate Motor Memory Depending on their Temporal Coordination with Slow Waves, https://doi.org/10.5281/zenodo.6642860 (CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1101/2021.09.02.458683
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 18 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Every BrainVision recording of the upstream record that has its three files (header .vhdr, marker .vmrk, data file) is one BIDS recording (18). The subject label is the number in the upstream file name OL_<number>; the task label is explained below. The record holds data files for 19 recording numbers: OL_05 has only a data file (OL_05.dat, no header and no marker file), so it could not be converted and is not in this deposit.
- BrainVision files (header, marker and data file) are copied apart from file renaming and the references between the three files (anonymisation edits, if any were made, are listed below); the markers are also listed in `events.tsv`.
- The upstream record holds each nap recording twice, as EDF and as BrainVision (`.vhdr`, `.vmrk`, `.dat`); only the BrainVision files are deposited, so every recording appears once.
- The upstream BrainVision data files carry the extension `.dat`; they are renamed to `.eeg` and the DataFile entries of the header and marker files are changed to match (no signal byte is touched).

- Anonymisation edit in BrainVision marker files: the acquisition date/time field of the `New Segment` marker is set to `19000101000000000000` in 18 of the 18 .vmrk files (the NEMAR identifier sanitiser replaces the recording date); marker positions, types and descriptions are unchanged.
- The task label `nap` was taken from the associated paper (eLife 10.7554/eLife.73930: participants were offered a 90-min nap monitored with polysomnography during which sounds were played); the upstream file names read OL_<number>, the prefix OL occurs in every file name and the analysis repository named in the paper is MotorMemory_OpenLoop_TMR, so OL is treated as a study prefix and not as a task name. The paper reports 34 participants recruited and 24 analysed; the tree holds 18 recordings, one per subject label (see above for OL_05).

- The converter wrote template electrode positions (CapTrak labelled) for every recording; they are not digitised positions of this study, so the electrodes and coordinate-system files were removed (kept in the lane quarantine) and the deposit has no electrode positions.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 28 .txt file(s); 2 .csv file(s); everything in the 2 upstream archive(s) other than the recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sampling frequency: 1000 Hz in 17 recordings and 500 Hz in sub-01 (the paper states one participant was recorded at 500 Hz); each recording sidecar carries its own value.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Participants gave written informed consent before participating in this research protocol, approved by the local Ethics Committee (B322201525025) and conducted according to the declaration of World Medical Association, 2013. (sentence of the associated paper, https://doi.org/10.1101/2021.09.02.458683).

## At a glance

- 18 participant(s); 18 EEG recording(s); task(s): nap; device (sidecar): Brain Products; sampling 1000 Hz (17 recordings) and 500 Hz (sub-01) (conversion is signal-identical; details in Conversion above).
