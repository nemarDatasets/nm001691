[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001691-blue)](https://doi.org/10.82901/nemar.nm001691)

# A Conversational Brain-Artificial Intelligence Interface

Raw 6-channel EEG (BrainVision format) from five participants performing a code-modulated visual evoked potential (cVEP) brain-computer interface experiment, converted to BIDS from Zenodo record 10.5281/zenodo.15599286 (https://zenodo.org/records/15599286), licence CC-BY-4.0. Data are raw as deposited upstream ("the raw EEG recordings of the experiment"); no processing was applied during conversion.

## Source
Meunier, A., Žák, M. R., Munz, L., Garkot, S., Eder, M., Xu, J., Grosse-Wentrup, M. (2024). A Conversational Brain-Artificial Intelligence Interface. Zenodo. https://doi.org/10.5281/zenodo.15599286. The record points to the paper at https://arxiv.org/abs/2402.15011.

## Contents
- 5 participants (sub-01 to sub-05, upstream subject1 to subject5), one continuous recording each (task-cvep, run-01), 4.47 hours in total measured from the file headers (0.97, 0.83, 0.73, 0.77 and 1.17 h).
- Acquisition: 6 EEG channels (PO3, PO4, Oz, POz, O9, O10), 1000 Hz sampling rate, amplitude unit µV, IEEE float32 binary samples, as stored in the upstream BrainVision headers (written by a NeurOne to BrainVision conversion, Bittium Biosignals). The files were deposited at the acquisition rate; no downsampling was done in this conversion.
- Reference, ground, filter settings, power-line frequency and electrode placement scheme are not stated in the upstream files and are recorded as n/a.
- events.tsv: the BrainVision stimulus markers, with trial_type taken from the upstream trigger table (see below). Counts per recording are in the events files.

## Event codes (from the source record's trigger table)
experiment_start 100, rs_open_start 200, rs_open_end 201, rs_closed_start 210, rs_closed_end 211, calibration_block_start 110, calibration_block_end 111, training_start 120, new_block_train 129, training_end 121, evaluation_start 130, new_block_eval 139, evaluation_end 131, accucary_eval_block_start 140, accucary_eval_block_end 141 (spelling as upstream), experiment_end 101, trial_start 1, rec_audio_start 2, rec_audio_end 3, stim_start 4, stim_end 5, stim_new_rep 6, audio_start 7, audio_end 8, trial_end 9. The record states stim_start and stim_end are the most important markers, denoting the start and end of the cVEP flashing. Only codes that occur in the recordings appear in events.tsv. Upstream gives no further description of the codes.

## What was converted and what was not
The upstream record holds 40 files. Converted: the 15 raw recording files (.eeg, .vhdr, .vmrk for each of the 5 participants). Not included: 5 subjectX_info.json and 5 subjectX_trials.json experiment logs, 10 trained classifier models (.keras), and 5 zip archives of classifier train/test windows. These are analysis products or logs that can be fetched from the Zenodo record above.

## Ethics
EthicsApprovals is quoted verbatim from section 6 ("Ethical compliance") of the paper cited by the source record (arXiv:2402.15011v2): "The study protocol was evaluated and approved by the Ethics Committee of the University of Vienna prior to the start of the study." The same section states that informed consent was obtained from all participants. Demographic information is not given upstream, so participants.tsv lists identifiers only.

## Task label
The task label "cvep" is taken from the source record's description of cVEP selections; each recording contains resting-state (eyes open and closed), calibration, training and evaluation blocks, all in one continuous file.
