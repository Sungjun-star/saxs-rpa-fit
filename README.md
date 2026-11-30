# saxs-rpa-fit

RPA (random phase approximation) fitting of disordered-state SAXS profiles of AB diblock copolymers, in one Google Colab notebook.

> Status: work in progress (course term project, "Chemical Engineering Technology in the Hyper-Connected Digital Era", 2026).

## What it does
1. Fits I(q) = K·S(q) + B with the Leibler RPA structure factor for a linear AB diblock (fitted: K, χ, R_g, B; inputs: N, f).
2. Reads every file in a folder (one file per temperature), fits each automatically, and extracts χ(T) = α/T + β.
3. Input form (N, f, q unit, q range) and upload of your own files; bad files are rejected with readable messages.
4. Combines files from several places in one flow: demo folder, URLs, Google Drive folder, upload (`.csv` or whitespace `.dat`).

## How to run
1. Open `saxs_rpa_fit.ipynb` in Google Colab (File → Upload notebook).
2. Runtime → Run all. Each test cell prints `PASS`.

## Data
**All data are synthetic**, generated inside the notebook from chosen parameters, or stored in `example_data/` (synthetic, see `example_data/ABOUT.md`). No experimental or unpublished data are included.
Literature values used only to generate synthetic data: χ = 0.028 + 3.9/T for PS/PMMA (Russell, Hjelm, Seeger, *Macromolecules* 1990, 23, 890, DOI 10.1021/ma00205a033).

## References
- L. Leibler, *Macromolecules* 1980, 13, 1602–1617. DOI 10.1021/ma60078a047

## AI use
This project was developed with Claude (Anthropic) as a coding assistant. All code was run end to end in Google Colab and checked against synthetic data with known parameters by the author.
