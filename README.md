# saxs-rpa-fit

RPA (random phase approximation) fitting of disordered-state SAXS profiles of AB diblock copolymers, in one Google Colab notebook.

> Status: work in progress (course term project, "Chemical Engineering Technology in the Hyper-Connected Digital Era", 2026).

## What it does
1. Fits I(q) = K·S(q) + B with the Leibler RPA structure factor for a linear AB diblock (fitted: K, χ, R_g, B; inputs: N, f).
2. Reads every file in a folder (one file per temperature), fits each automatically, and extracts χ(T) = α/T + β.
3. Input form (N, f, q unit, q range) and upload of your own files; bad files are rejected with readable messages.
4. Combines files from several places in one flow: demo folder, URLs, Google Drive folder, upload (`.csv` or whitespace `.dat`).
5. Extension (approximate model): bottlebrush (Gaussian comb) diblock RPA — the framework of Liang et al. (2019) applied with A/B block contrast — with exact pair counting for backbone + side chains. Fits an **apparent** χ and an effective backbone segment length b_bb (b_bb/b_sc = model-dependent measure of backbone extension), and reports their sensitivity to the assumed side-chain segment length (systematic uncertainty, typically much larger than the fit's ±). Also shows that fitting bottlebrush data with the linear-diblock model biases χ, and that its fit quality reveals this. Limits: valid for q·b_K < 1; backbone not treated as a third species; ideal side chains.
6. Mean-field check before trusting χ: model-free peak features (1/I_max, FWHM², d = 2π/q*) vs 1/T and the RPA fit itself are tested against mean-field predictions (1/I_max linear in 1/T; q* independent of T; χ below the spinodal). A warning is raised for curvature of 1/I_max or χ at the spinodal limit. Passing is a necessary, not sufficient, condition. Includes an illustrative (not quantitative) fluctuation example.

## How to run
1. Open `saxs_rpa_fit.ipynb` in Google Colab (File → Upload notebook).
2. Runtime → Run all. Each test cell prints `PASS`.

## Data
**All data are synthetic**, generated inside the notebook from chosen parameters, or stored in `example_data/` (synthetic, see `example_data/ABOUT.md`). No experimental or unpublished data are included.
Literature values used only to generate synthetic data: χ = 0.028 + 3.9/T for PS/PMMA (Russell, Hjelm, Seeger, *Macromolecules* 1990, 23, 890, DOI 10.1021/ma00205a033).

## References
- L. Leibler, *Macromolecules* 1980, 13, 1602–1617. DOI 10.1021/ma60078a047
- H. Benoit, G. Hadziioannou, *Macromolecules* 1988, 21, 1449–1464. DOI 10.1021/ma00183a040
- G. H. Fredrickson, E. Helfand, *J. Chem. Phys.* 1987, 87, 697–705. DOI 10.1063/1.453566
- H. Liang, Z. Wang, A. V. Dobrynin, *Macromolecules* 2019, 52, 5555–5562. DOI 10.1021/acs.macromol.9b01034
- T. P. Russell, R. P. Hjelm, P. A. Seeger, *Macromolecules* 1990, 23, 890–893. DOI 10.1021/ma00205a033

## AI use
This project was developed with Claude (Anthropic) as a coding assistant. All code was run end to end in Google Colab and checked against synthetic data with known parameters by the author.
