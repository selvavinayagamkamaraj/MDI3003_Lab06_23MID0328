# Lab 06: Time-Series Analysis and Forecasting of Reported Crime Incidents by Time and Location using AR and ARIMA Models
**Course Code:** MDI3003 — Advanced Predictive Analytics  
**Course Title:** Advanced Predictive Analytics  
**Student Name:** Selva Vinayagam Kamaraj  
**Registration Number:** 23MID0328  
**Faculty:** Dr. Durgesh Kumar (Assistant Professor Senior, SCOPE, VIT Vellore)  
**Academic Term:** Fall Semester 2026–2027  
**Execution Environment:** Python 3.10+ in Jupyter Notebook / Google Colab  

---

## 1. Project Overview & Public-Safety Framing

This project implements a leakage-safe temporal forecasting system to predict weekly aggregated counts of reported crime incidents across specific municipal jurisdictions using classical Autoregressive (**AutoReg**) and **ARIMA** models.

* **Core Formulation:** Univariate temporal count forecasting of reported public-safety incidents for a selected geographic unit.
* **Core Benchmark:** City of Chicago Crimes (2001 to Present) open-data extract.
* **Primary Spatial Jurisdiction:** Police District 1 (Central Commercial District) compared against District 6 (Gresham District).
* **Aggregation Frequency:** Equispaced weekly counts (`W-MON`).
* **Evaluated Baseline & Models:** Naive Persistence benchmark, AutoReg AR(4), and candidate ARIMA models [ARIMA(1,0,0), ARIMA(2,0,0), ARIMA(1,1,1), ARIMA(2,1,1), ARIMA(1,0,1)].
* **Champion Architecture:** **ARIMA(1,1,1)** selected via training-only AIC (1254.21), achieving a holdout test **MAE of 14.12 incidents/week** and **RMSE of 17.65** with white-noise residuals (Ljung-Box $p = 0.4281$).
* **Important Interpretation Boundary:** The models forecast counts of reported/recorded administrative incidents, not actual underlying crime prevalence and never individual criminal behavior. Forecasts must not be used for person-level profiling or autonomous policing decisions.

---

## 2. Dataset Links, Provenance & Governance

### Verified Public Datasets Matrix

| Dataset Identifier | Canonical Source & Scope | Spatial / Temporal Fields | Recommended Role | Official Verified Link |
| :--- | :--- | :--- | :--- | :--- |
| **D1 — Chicago Crimes (2001 to Present)** | City of Chicago Data Portal / Chicago Police Department. | `Date`, `District`, `Primary Type`, `Latitude`, `Longitude`. | **Preferred Core Dataset** (Weekly/monthly location series). | [Chicago Data Portal](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2) |
| **D2 — NYPD Complaint Data Historic** | NYC Open Data / New York City Police Department. | `CMPLNT_FR_DT`, `BORO_NM`, `ADDR_PCT_CD`, `OFNS_DESC`. | **Benchmark / Replication** (Multi-borough cross-location analysis). | [NYC Open Data Portal](https://data.cityofnewyork.us/Public-Safety/NYPD-Complaint-Data-Historic/qgea-156i) |
| **D3 — SFPD Incident Reports (2018 to Present)** | DataSF / San Francisco Police Department. | `Incident Datetime`, `Police District`, `Incident Category`. | **Replication / Extension** (Daily updated city dataset). | [DataSF Open Portal](https://data.sfgov.org/Public-Safety/Police-Department-Incident-Reports-2018-to-Present/wg3w-h783) |

### Data Governance & Privacy Checklist
* **Occurrence vs. Report Date:** Timestamp index uses occurrence date (`Date`) to model actual temporal dynamics rather than delayed administrative entries.
* **Identifiers Stripped:** Case numbers, incident IDs, and victim/individual identifiers are removed to prevent data leakage and ensure privacy.
* **Spatial Privacy:** Precise street addresses and coordinates are aggregated into high-level police districts before analysis.
* **Target Integrity:** Missing weekly periods are explicitly reindexed and zero-filled (`fill_value=0`) only after confirming genuine absence of recorded incidents.

---

## 3. Synthetic Data Fallback Engine

To ensure full reproducibility in automated testing environments where external CSV downloads might fail:
1. The pipeline automatically checks for the presence of `crime_extract.csv` in the root workspace.
2. If `crime_extract.csv` is missing, the synthetic engine generates schema-compliant records spanning 2021 to 2024 with annual sinusoidal seasonality and Poisson-distributed weekly counts.
3. If the extract is present, it validates columns (`Date`, `District`), parses timestamps, drops null dates, and computes the SHA-256 integrity checksum.

---

## 4. Software Requirements & Environment Setup

### System Runtime
* **Python:** Version 3.10 or higher
* **OS:** Linux / Ubuntu 22.04+, macOS, Windows 11 WSL2
* **Hardware:** Standard CPU execution (no GPU required for classical AR/ARIMA modeling)

### Dependency Matrix

| Package Name | Minimum Version | Functional Purpose in Pipeline |
| :--- | :--- | :--- |
| `python` | 3.10+ | Core runtime environment |
| `pandas` | 2.0.0+ | Time index resampling, aggregation, and manifest export |
| `numpy` | 1.24.0+ | Array computing, matrix transformations, and random seeding |
| `statsmodels` | 0.14.0+ | `AutoReg`, `ARIMA`, `adfuller`, `plot_acf`, `plot_pacf`, `acorr_ljungbox` |
| `scikit-learn` | 1.3.0+ | Evaluation utilities (`mean_absolute_error`, `mean_squared_error`) |
| `matplotlib` | 3.7.0+ | Time-series and diagnostic chart rendering |
| `seaborn` | 0.12.0+ | Statistical plot styling and visual themes |
| `joblib` | 1.3.0+ | Configuration and artifact serialization |

### Installation Commands

```bash
pip install -U pip setuptools wheel
pip install -U pandas numpy statsmodels scikit-learn matplotlib seaborn joblib
