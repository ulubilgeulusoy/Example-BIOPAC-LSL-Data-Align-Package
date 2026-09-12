# BIOPAC + LSL Data Alignment Example

This repository demonstrates how to align physiological data from BIOPAC (`.acq`) with Lab Streaming Layer recordings (`.xdf`) and export a merged `.csv` on a shared timeline.

## Repository Contents

- `align_acq_xdf_dropout_merge_all_xdf.py`
  - Main alignment script.
  - Uses a dropout/flatline anchor to align ACQ and XDF timelines.
  - Writes merged output CSV (default example output goes under `alignedData/`).

- `overlay_check_csv_vs_xdf.py`
  - Validation/visualization script.
  - Overlays aligned CSV channels against XDF channels for quality checks.

- `example.acq`
  - Example BIOPAC recording (ECG/RESP).

- `example.xdf`
  - Example LSL recording containing BIOPAC-related streams and additional streams.

- `alignedData/aligned_dropout_merged.csv`
  - Example aligned output CSV.

- Additional large sample files:
  - `pilot_test_2.acq`
  - `pilot_test_2.xdf`
  - `pilot_test_2_combined.csv`
  - `pilot_test_2_combined_p102_trial_start_t2_option3_15min_4elbows_to_p102_trial_end_t2_option3_manual.csv`

## Why This Alignment Is Useful

- ACQ often provides cleaner/high-resolution physiology channels.
- XDF provides synchronized timing across many streams.
- After alignment, you can analyze physiology channels together with other LSL streams on one time base.

## Setup

Requires Python 3.9+.

Install dependencies:

```powershell
pip install -r requirements.txt
```

## Usage

1. Open `align_acq_xdf_dropout_merge_all_xdf.py` and set file paths:
   - `ACQ_PATH`
   - `XDF_PATH`
   - `OUT_CSV`
2. Run alignment:

```powershell
python align_acq_xdf_dropout_merge_all_xdf.py
```

3. Open `overlay_check_csv_vs_xdf.py` and set:
   - `CSV_PATH`
   - `XDF_PATH`
4. Run overlay check:

```powershell
python overlay_check_csv_vs_xdf.py
```

## Notes

- This workflow expects a clear dropout/flatline segment visible in both recordings.
- Stream names/channel mappings may differ by acquisition setup; adjust script parameters as needed.
- Output CSVs can be large.

## License

This project is licensed under the MIT License. See `LICENSE`.

## AI Assistance Disclosure

This repository was developed with assistance from OpenAI Codex. Codex was used to generate and refine portions of the codebase, documentation, and repository structure.
