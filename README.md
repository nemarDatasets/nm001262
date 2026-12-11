[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001262-blue)](https://doi.org/10.82901/nemar.nm001262)

# 4/24 Extended Wake EEG and Pupillometry

## What this dataset is

BIDS (raw) EEG dataset: 4/24 Extended Wake EEG and Pupillometry. This deposit contains 18 participant(s); 215 EEG recording(s); task(s): fixationbaselinepostclean, fixationbaselinepreclean, fixationmain1clean, fixationmain2clean, fixationmain3clean, fixationmain4clean, fixationmain5clean, fixationmain6clean, fixationmain7clean, fixationmain8clean, fixationmainpostclean, fixationmainpreclean. Source record: https://data.mendeley.com/datasets/72k5vcwk7n/1.
This is the data used in "How and when EEG reflects changes in neuronal connectivity due to time awake" (Snipes et al. 2023, iScience). The purpose of this dataset was to replicate Finelli et al. (2000, Neuroscience), and investigate what explains the changes in theta power with time awake. The dataset includes data from 18 young healthy adults recruited in Switzerland, collected in 2020. Participants performed three "tasks": a fixation, an auditory oddball, and standing with eyes closed, recorded at 12 timepoints (see publication). For space reasons, only some of the preprocessed data is included here. The rest of the data is available upon request. Included here are: the detected EEG bursts from all conditions (/Bursts), saved as both a .csv file and a structure saved in a .mat file; the preprocessed 123 channels EEG data of the Fixation condition (/Fixation), the raw pupillometry from the Fixation and Oddball (/Pupils), and the final individual averages used in the statistics of Table 1 and the scatterplot figures (/Metadata/Final_Data.csv). Anonymized information about the participants is in /Metadata/Participants.csv, information of the various fields of the burst structure ar

This BIDS dataset contains 215 recordings (215 EDF) from 18 subject labels, 22.7 h of data in total (measured from the file headers).


## Citation and contact

Sophia Snipes. "4/24 Extended Wake EEG and Pupillometry". https://data.mendeley.com/datasets/72k5vcwk7n/1. This deposit packages that release into BIDS format.

## Source
Upstream record: 4/24 Extended Wake EEG and Pupillometry, https://doi.org/10.17632/72k5vcwk7n.1 (version 1, CC-BY-4.0)
Associated publication: https://doi.org/10.1016/j.isci.2023.107138, retrieved 2026-12-06.
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 18 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in EDF format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.
- The upstream record describes these recordings as preprocessed; they are deposited exactly as the upstream files provide them (no processing was added or removed here), so signal values are not raw amplifier output.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 2127 .csv file(s); 664 .mat file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 250.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Snipes et al., iScience 2023, doi:10.1016/j.isci.2023.107138): Zurich cantonal ethics approval BASEC-Nr. 2019-01193; participants signed informed consent before the study.

## At a glance

- 18 participant(s); 215 EEG recording(s); task(s): fixationbaselinepostclean, fixationbaselinepreclean, fixationmain1clean, fixationmain2clean, fixationmain3clean, fixationmain4clean, fixationmain5clean, fixationmain6clean, fixationmain7clean, fixationmain8clean, fixationmainpostclean, fixationmainpreclean; device (sidecar): n/a; sampling 250.0 Hz (raw recordings packaged into BIDS; details in Conversion above).

## Ethics

From Snipes et al. (2023, iScience, doi:10.1016/j.isci.2023.107138): Research was conducted under Zurich cantonal ethics approval BASEC-Nr. 2019-01193 in accordance with Swiss law and the Declaration of Helsinki; all participants signed informed consent before the study.
