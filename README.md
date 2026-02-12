# BIOPAC + LSL Data Alignment Example

This repository is a beginner-friendly example for aligning physiological data recorded in:

- `BIOPAC` AcqKnowledge file format (`.acq`)
- `LSL` recording file format (`.xdf`)

The goal is to put signals from both files on the same timeline so you can compare or combine them.

## What BIOPAC and LSL mean (quick intro)

- `BIOPAC` is commonly used for collecting physiology signals such as ECG and respiration via Acqknowledge Software.
- `LSL` (Lab Streaming Layer) is used to collect multiple time-synced streams (for example BIOPAC streams and computer vision streams) into one `.xdf` file via Lab Recorder.

In this example project, the `.xdf` includes both BIOPAC-related streams and OpenFace 3.0 streams.

For the OpenFace LSL aspect, see:
https://github.com/ulubilgeulusoy/OpenFace-3.0---real-time-from-video

## Why align ACQ and XDF?

You usually align ACQ and XDF so all streams share one time axis, then keep the best-quality physiology signal source.

- BIOPAC `.acq` data is often higher resolution and cleaner for ECG/respiration than the same channels stored in `.xdf`.
- After time sync achieved with .xdf, you can replace BIOPAC-related channels in the merged CSV with the ACQ-based channels while keeping timing aligned with other LSL streams (including OpenFace 3.0).

## Included example files

- `example.acq`: Example BIOPAC recording (only includes ECG and RESP data).
- `example.xdf`: Example LSL recording that includes BIOPAC ECG and RESP data, and OpenFace 3.0 data.

Use these two files to test the workflow before using your own data.

## Scripts in this repo

- `align_acq_xdf_dropout_merge_all_xdf.py`
  - Aligns `.acq` and `.xdf` using a dropout/flatline anchor.
  - Writes merged output CSV to `alignedData/aligned_dropout_merged.csv`.
  - Can include other XDF streams (such as OpenFace 3.0 channels) in the aligned output.

- `overlay_check_csv_vs_xdf.py`
  - Loads the aligned CSV and overlays selected XDF signals for visual quality checking.

## Important setup: update folder locations in both Python files

Before running, you must edit hardcoded paths in both scripts to match your machine.

1. In `align_acq_xdf_dropout_merge_all_xdf.py`, update:
   - `ACQ_PATH`
   - `XDF_PATH`
   - `OUT_CSV`

2. In `overlay_check_csv_vs_xdf.py`, update:
   - `CSV_PATH`
   - `XDF_PATH`

If these paths are not updated, the scripts will fail when trying to load files.

## Requirements

This project uses Python 3.9+ and the packages listed in `requirements.txt`.

Install:

```powershell
pip install -r requirements.txt
```

## Basic workflow

1. Edit file paths in `align_acq_xdf_dropout_merge_all_xdf.py`.
2. Run alignment:

```powershell
python align_acq_xdf_dropout_merge_all_xdf.py
```

3. Edit file paths in `overlay_check_csv_vs_xdf.py`.
4. Run visual check:

```powershell
python overlay_check_csv_vs_xdf.py
```

## Flatline/Dropout - How to Create the Data with it

- The alignment script expects a flatline/dropout segment that appears in both recordings, which both `example.acq` and `example.xdf` have.
- To create this in practice, if you want to create your worn data set, turn off the Bionomadix transmitter before you stop recording data both in Acqknowledge and Lab Recorder.

## Notes for new users

- The output CSV uses a shared time basis so ACQ and XDF data can be compared directly.
- XDF stream names/channels can vary by setup; adjust stream settings in the scripts if needed.
