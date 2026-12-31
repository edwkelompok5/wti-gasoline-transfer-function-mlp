# Seasonal Transfer Function and MLP Hybrids for Ex-Ante Forecasting of U.S. Gasoline Prices from WTI Crude Oil

Replication files for the final project of the course **Ekonometrika Deret Waktu (Time Series Econometrics)**,
Department of Statistics, Institut Teknologi Sepuluh Nopember (ITS), Surabaya.

The study estimates the monthly pass-through of West Texas Intermediate (WTI) crude oil prices to U.S. regular
gasoline prices (January 2018 – December 2025) with a rational seasonal transfer function (TF), and compares the TF
with four TF–MLP hybrid designs (C1–C4) in an ex-ante forecasting setting.

**Paper:** *Combining a Seasonal Transfer Function with Neural Networks for Ex-Ante Forecasting of Monthly U.S.
Gasoline Prices from WTI Crude Oil* (`paper.pdf` in this repository).

**Authors:** Danella Citra Aldarena, Abellia Ayu Fernanda, Suhanur Haliza, Devi Salsabila Noorqamaridia,
Anastasia Adelia Evangeline, Talitha Vania Ramadhani, Najwa Azzura Kamila.

---

## 1. Repository contents

| File | Description |
|---|---|
| `README.md` | This file: contents, requirements and how to run the analysis. |
| `dataset kel 5.csv` | Monthly data used in the study (96 observations, Jan 2018 – Dec 2025). |
| `FT_MLP_WTI_Bensin.ipynb` | Main notebook. Runs the full analysis in order and reproduces every number, table and figure in the paper. The saved outputs are the ones reported in the paper. |
| `requirements.txt` | Python package versions used for the reported run. |
| `paper.pdf` | Final paper (IEEE format). |

## 2. Data

| Column | Description | Unit | Source |
|---|---|---|---|
| `Tanggal` | Month (first day of the month) | date | — |
| `WTI_USD_per_barel_X` | WTI crude oil spot price, Cushing, Oklahoma (FRED: `MCOILWTICO`) | US$ per barrel | U.S. EIA via FRED |
| `Bensin_reguler_USD_per_galon_Y` | U.S. regular gasoline retail price, all formulations, including taxes (FRED: `GASREGM`) | US$ per gallon | U.S. EIA via FRED |

- FRED series: https://fred.stlouisfed.org/series/MCOILWTICO and https://fred.stlouisfed.org/series/GASREGM
- No missing values. The analysis uses monthly log changes: x_t = Δln(WTI_t), y_t = Δln(Gas_t).

## 3. Requirements

- Python 3.12 (the reported run used Google Colab).
- Packages and versions are listed in `requirements.txt` (numpy, pandas, scipy, statsmodels, scikit-learn, matplotlib).

> **Note on reproducibility.** All random seeds are fixed (MLP seeds 0–9). The transfer function results are stable
> across library versions, but the results of the MLP-based combinations C2 and C4 can change slightly with different
> versions of scikit-learn, SciPy or NumPy. To obtain exactly the numbers in the paper, install the versions in
> `requirements.txt`.

## 4. How to run (in order)

### Option A — Google Colab (recommended)

1. Open https://colab.research.google.com, choose **File → Open notebook → GitHub**, paste the URL of this
   repository and open `FT_MLP_WTI_Bensin.ipynb`.
2. (Optional, for exact replication) run `!pip install -r requirements.txt` in a new cell after uploading
   `requirements.txt`, then restart the runtime.
3. Choose **Runtime → Run all**.
4. When Section 1 opens the file picker, upload `dataset kel 5.csv`.
5. The notebook runs from Section 0 to Section 15 without further input (about 3–5 minutes).

### Option B — Local Jupyter

1. Clone or download this repository and keep the notebook and `dataset kel 5.csv` in the same folder.
2. Install the packages: `pip install -r requirements.txt jupyter`
3. Start Jupyter (`jupyter notebook`), open `FT_MLP_WTI_Bensin.ipynb` and choose **Run All**.
   Outside Colab, Section 1 reads `dataset kel 5.csv` directly from the folder.

The sections must be run in order, because later sections use objects created earlier
(for example the selected model `utama` from Section 5a and the 2025 experiment `E25` from Section 12a).

## 5. Notebook structure and link to the paper

| Section | Content | Result in the paper |
|---|---|---|
| 0 | Libraries and settings (train/test dates, horizon, seeds) | — |
| 1 | Data loading, descriptive statistics, minimum and maximum prices | Sec. III-A |
| 2 | ADF and KPSS tests on the training data | Sec. IV-A |
| 3a | ARMA model for the input (WTI) | Sec. IV-A (MA(1)) |
| 3b | Prewhitening of input and output | Sec. IV-A |
| 3c | Cross-correlation function (CCF) of the prewhitened series | Sec. IV-A, Fig. 2(a) |
| 3d | Granger causality test (feedback check) | Sec. IV-A |
| 4 | Helper functions for the transfer function models | — |
| 5a | Ten candidate transfer functions on the common sample | Table IV |
| 5b | ACF and PACF of the preliminary noise | Fig. 3 |
| 5c | Candidate noise models | Sec. IV-A |
| 5d | Number of Fourier pairs (LR tests) | Sec. IV-A |
| 6a | Parameter estimates and gain | Table V |
| 6b | Impulse response weights and cumulative share | Sec. IV-B, Fig. 2(b) |
| 6c | Profile-likelihood interval for δ and free-lag weights | Sec. IV-B |
| 6d | Gain in cents per gallon | Sec. IV-B |
| 6e | Seasonal effects by month | Sec. IV-B |
| 7a–7d | Residual diagnostics (Ljung–Box, Jarque–Bera, ARCH LM, Q₀, LR test for lag 11) | Table VI |
| 8 | CCF and impulse response figure | Fig. 2 |
| 9 | Ex-ante forecasting functions (rolling origins, fixed parameters) | — |
| 10 | MLP functions and combinations C1–C4 | — |
| 11 | Experiment engine: validation → C3 and C4 weights → test | — |
| 12a | 2025 experiment: selected MLP settings, C3 and C4 weights, ARIMA order | Table III |
| 12b | Forecast accuracy and Diebold–Mariano tests, 2025 | Tables VII(a)–(b) |
| 12c | Market conditions 2024–2025 and accuracy of the WTI forecasts | Sec. IV-D |
| 13 | One-month-ahead forecast plot, 2025 (supplementary, not used in the paper) | — |
| 14a–14d | Robustness: identification repeated with 2024 as the test year | Table VIII, Sec. IV-E |
| 15 | Sensitivity of the MLP-based models to the random seeds | Sec. IV-E |

Fig. 1 of the paper (research workflow) is a schematic diagram and is not produced by the notebook.

## 6. Output files

The notebook creates the folder `OUTPUT_JURNAL/` with:

| File | Content |
|---|---|
| `fig1_ccf_impulse.png` | CCF and impulse response weights (Fig. 2 in the paper) |
| `acf_pacf_noise_awal.png` | ACF and PACF of the preliminary noise (Fig. 3 in the paper) |
| `table3_2025.csv` | Forecast accuracy and DM tests, test year 2025 (Table VII in the paper) |
| `table4_2024.csv` | Robustness results, test year 2024 (Table VIII in the paper) |
| `fig2_forecasts_2025.png` | Supplementary forecast plot (not used in the paper) |
