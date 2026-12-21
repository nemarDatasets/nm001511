[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001511-blue)](https://doi.org/10.82901/nemar.nm001511)

# LFPs and EEGs from patients with Parkinson's disease or multiple system atrophy during gait

## What this dataset is

BIDS derivative iEEG dataset (`DatasetType: derivative`) of local field potentials (LFPs) from the pedunculopontine nucleus (PPN) with simultaneous scalp EEG, containing 11 participants (`sub-PD01`..`sub-PD07`, `sub-MSA01`..`sub-MSA04`, all male) and 26 continuous BrainVision recordings (`1.93 h` total at `2048 Hz`) across 5 tasks (`restsitting`, `reststanding`, `stepsitting`, `stepstanding`, `walk`). Source record: https://data.mrc.ox.ac.uk/data-set/lfps-and-eegs-patients-parkinsons-disease-or-multiple-system-atrophy-during-gait (`doi:10.60964/bndu-w6mx-gv64`).

Recordings were collected from 7 patients with Parkinson's disease (PD01–PD07) and 4 patients with multiple system atrophy (MSA01–MSA04) a few days after PPN DBS implantation while leads were externalised (3–7 days), after overnight withdrawal of dopaminergic medication. Protocols: rest sitting (all), rest standing (PD), stepping in place while seated (MSA) and while standing (MSA01, MSA02), guided by a walking cartoon man with a metronome, and free walking (PD01, PD02). Stepping force (MSA) and trunk accelerometers (some PD) were recorded simultaneously. The data were analysed in He et al. (2021).

THIS IS A DERIVATIVE DATASET. Signals were recorded with a TMSi Porti amplifier at 2048 Hz (monopolar LFPs and EEG with the amplifier's common reference; ground on the chest or wrist; first-order low-pass at 4.8 kHz and sinc3 filter at 553 Hz in the amplifier). The released MATLAB matrices also contain bipolar LFP/EEG channels computed by the authors, and in 13 of the 26 recordings the 50 Hz line is suppressed by an undocumented filter (`scans.tsv` `line50_suppressed`; `*_ieeg.json` `SoftwareFilters`). Signal values are repackaged unchanged.

## Source and Citation

- He S, Tan H. "LFPs and EEGs from patients with Parkinson's disease or multiple system atrophy during gait". University of Oxford (MRC Brain Network Dynamics Unit data sharing platform), 2024. `doi:10.60964/bndu-w6mx-gv64`.
- He S, Deli A, Fischer P, Wiest C, Huang Y, Martin S, Khawaldeh S, Aziz TZ, Green AL, Brown P, Tan H (2021). Gait-Phase Modulates Alpha and Beta Oscillations in the Pedunculopontine Nucleus. *J Neurosci* 41(40):8390–8402. `doi:10.1523/JNEUROSCI.0770-21.2021`.
- Funding: Medical Research Council (MR/P012272/1, MC_UU_00003/2), Rosetrees Trust, NIHR Oxford Biomedical Research Centre.
- Ethics: Approved by the local ethics committees of the University of Oxford Hospitals or University College London Hospitals NHS Foundation Trust; written informed consent (He et al. 2021).

## Licence

CC-BY-SA-4.0 (matching the Cambium record page and DataCite record; see `LICENSE`).

## Contents and Recording Setup

- **Participants and recordings:** 11 patients, 26 BrainVision recordings (`.vhdr`/`.vmrk`/`.eeg`), `1.93 h` total at `2048 Hz` (60–948 s per recording; no NaN, no gaps).
- **Tasks:** `restsitting`, `reststanding`, `stepsitting`, `stepstanding`, `walk`, assigned from the upstream release's protocol pointer files (`RestSitting.txt`, etc.). For `sub-PD03`, the upstream `RestStanding` pointer references a walking session containing `Marker.timeStand` standing periods, stored as `sub-PD03_task-walk` (events `stand_marker`).
- **Channels (`*_channels.tsv`):**
  - **DBS:** monopolar PPN contacts (`L0`–`L3`/`R0`–`R3`, or `L0`–`L7`/`R0`–`R7` for Abbott directional leads in MSA01–MSA03) and author-computed bipolar channels (`L01`, `L12`, ...).
  - **EEG:** monopolar scalp channels (`Fz`, `F3`, `F4`, `Cz`, `C3`, `C4`, `Pz`, `Oz`, `PC3`, `PC4`, `A1`, `A2` depending on patient; `sub-PD07` files include `Fz`, `Cz`, `A1`, `A2` kept as released) and author-computed bipolar derivations (`CzFz`, etc.).
  - **MISC/TRIG:** force plates, accelerometers, light-sensor, sync/trigger, and auxiliary channels (`GAST`, `TA1`, `TA2`, `LLeg`, `RLeg` typed `NA` upstream are kept as `MISC`). One duplicate release label (`Ligh` twice in `sub-MSA03` `stepsitting`) was renamed to `Ligh_2`.
- **Events (`*_events.tsv`):** Present on stepping and walking recordings from upstream `Marker` and `MarkerWalk` structs (`Marker.Marks(:,1)` = 0/1 block start/end; `MarkerWalk.Marks(:,1)` = 16 consistent walk phase per cycle). In `sub-PD01` `task-walk`, `MarkerWalk` duplicated `Marker`, so deduplicated events are listed once with `marker_set = Marker=MarkerWalk`. Resting recordings have no event markers.
- **Electrodes (`*_electrodes.tsv`):** Monopolar PPN contacts with `x, y, z = n/a` (no MRI/CT coordinates released), hemisphere, target, and lead model.
- **Participants (`participants.tsv` / `participants.json`):** Age, sex, disease duration, DBS lead, UPDRS-III and items 27–30 OFF/ON (PD), UMSARS-II and medication (MSA), LEDD, and surgery site from He et al. (2021) Table 1.

## Channel Units and `sub-MSA03` `task-restsitting` Scale Note

Consistent with `*_channels.tsv` across this release:
- **DBS and EEG channels in 25 of 26 recordings** (all recordings except `sub-MSA03_task-restsitting`) are recorded with units `µV`.
- **MISC and TRIG channels** across all recordings keep units `n/a` (physical units not stated upstream).
- **Exception — `sub-MSA03_task-restsitting`:** DBS and EEG channels in this single recording keep units `n/a` (marked `x10_export_scale_units_na` in `sub-MSA03/sub-MSA03_scans.tsv` and in its `*_channels.tsv` descriptions) because its stored values, Spike2 int16 quantization step (`0.6875` vs `0.06875`), and high-frequency amplifier noise floor (`300–600 Hz` ASD `0.680` vs `0.070`) are ~8.7–10x higher than the same patient's `task-stepsitting` recording and every other patient. This indicates a likely x10 Spike2 export scale factor; values were not rescaled and units are left `n/a` because the upstream release does not state the factor explicitly. Note that MNE-Python reads channels with unit `n/a` at scale 1 (labelling stored numbers as volts rather than µV; dividing stored values in this recording by ~10 aligns them with the µV scale of the other 25 recordings).

## Upstream Omissions and Privacy

Converted from the 26 upstream MATLAB files in the Oxford Cambium release (`doi:10.60964/bndu-w6mx-gv64`). Original upstream MAT files, MATLAB analysis scripts/toolboxes, byte-identical duplicates in `PreprocessedData&Code`, and derived analysis outputs (~26 GB) are omitted from this BIDS deposit and remain available from the upstream Cambium record. Patient names, initials, and recording dates present in upstream file names are excluded everywhere in this dataset.

## File Layout and Derivatives

- `sub-MSA01/`..`sub-MSA04/` and `sub-PD01/`..`sub-PD07/`: per-participant directories containing `*_scans.tsv` and `ieeg/` subdirectories with BrainVision recordings (`*_ieeg.vhdr`, `.vmrk`, `.eeg`), `*_ieeg.json`, `*_channels.tsv`, `*_electrodes.tsv`, `*_coordsystem.json`, and (where applicable) `*_events.tsv`.
- Root metadata: `dataset_description.json`, `participants.tsv`, `participants.json`, `scans.json`, `CHANGES`, `LICENSE`, and `README`.
- `derivatives/neuralreport/`: 4-file automated quality-control summary (`README.md`, `dataset_description.json`, `report.html`, and `summary.json`) generated for the 26 iEEG recordings.
