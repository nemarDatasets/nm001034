[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001034-blue)](https://doi.org/10.82901/nemar.nm001034)

# Fractal-HKB-Code-and-Data

NEMAR BIDS-NIRS copy of a public data release (figshare 24986436), converted to SNIRF. Please cite the original release and paper.

## Dataset type: derivative

- The release holds region-averaged HbO/HbR time series in one table (all_hemoglobin_data.csv), not raw intensities and not single channels.
- dataset_description.json therefore says DatasetType "derivative".

## Processing applied before release (as described by the source)

- From the figshare record: "Pre SMA (hbo): Oxygenated hemoglobin data in the anterior supplementary motor area (channels in ROI averaged together)"; the other three columns are described the same way (Pre SMA hbr, SMA Proper hbo, SMA Proper hbr).
- The record does not describe how the concentrations were computed (filtering, motion correction, conversion). The paper notes that for its figures the average of the first ~8 to 10 s before the trial was subtracted; the released columns are not baseline-subtracted by this copy.


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-4.0. Matches the CC-BY-4.0 license on the Figshare source record (see `LICENSE`).
- Ethics approvals recorded in dataset_description.json: The study received approval from the Institutional Review Board at the University of Nebraska Medical Center, and all participants provided written informed consent before participation. (Brink et al. 2024, PNAS, doi:10.1073/pnas.2400687121; Europe PMC PMC11294992).


## At a glance

- 15 participant(s); 120 SNIRF recording(s); task(s): apbrown, apiso, appink, apwhite, ipbrown, ipiso, ippink, ipwhite; sampling 10.1725 Hz (converted from the upstream release table, not raw recordings; details in Conversion notes below).

## Contents of this copy

- 120 recordings from 15 participant IDs (S001...): one per participant and condition (8 conditions = initial phase AP/IP x metronome noise BROWN/ISO/PINK/WHITE), each about 100 to 160 s at about 10.17 Hz.
- BIDS task labels are the release's Phase and Noise values joined (for example `apbrown`). events.tsv holds the release's Epoch column: `baseline` (epoch 0), `freq_epoch_1..8`, `post_rest` (epoch 9); these three names were chosen for this copy.
- Not included: the kinematic table (All_Hand_Position_Data.csv), simulated_data.csv and the R scripts.

## Channels, optodes and units

- Four signals per recording: Pre-SMA HbO, Pre-SMA HbR, SMA-Proper HbO, SMA-Proper HbR. Each is an average over several channels of a region, so there is no source-detector pair. They are written as S1_D1 (Pre-SMA) and S2_D2 (SMA Proper); S<k>/D<k> are placeholder labels, not physical optodes, and the optode counts in the sidecars (2/2) count placeholders.
- optodes.tsv coordinates are n/a.
- Units: not stated by the release; channels.tsv units are n/a.


## Citation and contact

Kolby Brink. "Fractal-HKB-Code-and-Data". https://doi.org/10.6084/m9.figshare.24986436.v1 (Figshare v1). This deposit is a NIRS-only BIDS conversion of `all_hemoglobin_data.csv` from that release.

## Source and licence

- Repository: Figshare, https://doi.org/10.6084/m9.figshare.24986436.v1 ("Fractal-HKB-Code-and-Data"), creator Kolby Brink
- Licence stated by figshare: CC BY 4.0
- Associated paper: doi:10.1073/pnas.2400687121

## Ethics

- "The study received approval from the Institutional Review Board at the University of Nebraska Medical Center, and all participants provided written informed consent before participation." (paper, Methods)

## Not stated by the source / not in the release

- Device, wavelengths, optode layout, channel-to-region assignment and units are not in the release files.

## Conversion notes

- The table was split by ID, Phase and Noise and written to SNIRF as processed HbO/HbR (dataType 99999); values are unchanged.
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).

## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- All 120 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Scope of this converted subset

This NEMAR release converts only the fNIRS modality (`all_hemoglobin_data.csv`: 15 participants, 120 SNIRF runs, 4 ROI-averaged HbO/HbR signals at 10.1725 Hz) from the upstream Figshare v1 package `"Fractal-HKB-Code-and-Data"` (`10.6084/m9.figshare.24986436.v1`). The upstream hand kinematics table (`All_Hand_Position_Data.csv`), simulated data (`simulated_data.csv`), and R analysis scripts (`hemoglobin_graphs_and_analyses.R`, `kinematic_data_graphs_and_analyses.R`) are not included in this BIDS-NIRS tree and remain available at the Figshare source DOI.

## File layout

Top level:

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: dataset overview, converted subset scope, conversion notes, ethics, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: CC-BY-4.0 license text.
- `participants.tsv`: participant list (15 participants, `participant_id` column).
- `.bidsignore`: BIDS validator ignore rules for repository metadata directories.
- `.gitattributes`: git-annex attribute rules for text and metadata files.
- `.gitignore`: ignores `.nemar/`.
- `.nemar/metadata.json`: NEMAR platform metadata (title, description, formats, related identifiers).
- `.github/workflows/`: `bids-validation.yml`, `pr-merge.yml`, `version-check.yml` (NEMAR CI dispatch workflows).

Per participant (`sub-S001` ... `sub-S020`, 15 directories, no `ses-*` level), in `sub-*/nirs/`:

- `sub-*_coordsystem.json`: one per participant (15 files); NIRS coordinate system is `Other`, units `n/a`.
- `sub-*_optodes.tsv`: one per participant (15 files); placeholder S1, S2 (sources) and D1, D2 (detectors), coordinates `n/a`.
- `sub-*_task-<task>_nirs.snirf`: one SNIRF recording per task (120 files).
- `sub-*_task-<task>_nirs.json`: NIRS sidecar per recording (120 files).
- `sub-*_task-<task>_channels.tsv`: four channels per recording (120 files).
- `sub-*_task-<task>_events.tsv`: epoch events per recording (120 files).
- `sub-*_task-<task>_events.json`: event column descriptions per recording (120 files).

No `ses-*` subdirectories, `sub-*_scans.tsv` tables, or `derivatives/` / `sourcedata/` folders are included in this release.
