[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001409-blue)](https://doi.org/10.82901/nemar.nm001409)

# ERP evidence of embodiment of action-verbs at lexical stages in L1 and L2

## What this dataset is

BIDS (raw) EEG dataset: ERP evidence of embodiment of action-verbs at lexical stages in L1 and L2. This deposit contains 29 participant(s); 58 EEG recording(s); task(s): embodimentbloc1, embodimentbloc2. Source record: https://zenodo.org/records/13790279.
EEG data for the article : Britz J., Collaud E., Jost L., Sato S., Bugnon A., Mouthon M. and Annoni JM. ERP evidence of embodiment of action-verbs at lexical stages in L1 and L2. Brain sciences 2024 The data used in the study were organized using the Brain Imaging Data Structure (BIDS) (Gorgolewski, K., Auer, T., Calhoun, V. et al., 2016) with the extension for EEG data (Pernet, C.R., Appelhoff, S., Gorgolewski, K.J. et al., 2019). .....

This BIDS dataset contains 58 recordings (58 BDF) from 29 subject labels, 12.1 h of data in total (measured from the file headers).


## Citation and contact

Mouthon, Michaël, Britz, Juliane, annoni, jean-marie. "ERP evidence of embodiment of action-verbs at lexical stages in L1 and L2". https://zenodo.org/records/13790279. This deposit is a signal-preserving BIDS conversion of that release.

## Source
Upstream record: ERP evidence of embodiment of action-verbs at lexical stages in L1 and L2, https://doi.org/10.5281/zenodo.13790279 (CC-BY-4.0), retrieved 2026-12-11.
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 29 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in BDF format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: everything in the 1 upstream archive(s) other than the recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 1024.0 Hz.

## At a glance

- 29 participant(s); 58 EEG recording(s); task(s): embodimentbloc1, embodimentbloc2; device (sidecar): Biosemi; sampling 1024.0 Hz (conversion is signal-preserving; details in Conversion above).

## Ethics
This study was conducted in accordance with the Declaration of Helsinki and approved by the Institutional Ethics Committee of CER-VD no 2016-02010 on 7 January 2017. (Companion publication: `https://doi.org/10.3390/brainsci14111056`.)
