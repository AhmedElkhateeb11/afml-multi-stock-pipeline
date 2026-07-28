# AFML Financial Machine Learning Pipeline

An end-to-end financial machine learning pipeline inspired by the methodologies in *Advances in Financial Machine Learning* by Marcos López de Prado.

The project applies event-driven sampling, triple-barrier labeling, sample weighting, fractional differentiation, leakage-aware validation, feature-importance analysis, meta-labeling, bet sizing, and backtesting to daily NVIDIA (NVDA) market data from 2005–2025.

> The current public implementation and stored artifacts focus on NVDA. The pipeline is modular and can be extended to additional assets.

## Project Highlights

- Built a staged ML workflow from raw OHLCV data through out-of-sample strategy evaluation
- Applied CUSUM event sampling and the triple-barrier labeling method
- Computed concurrency, average uniqueness, return-attribution weights, and time decay
- Implemented fixed-width fractional differentiation to improve stationarity while preserving memory
- Engineered momentum, volatility, volume, microstructure, entropy, and structural-break features
- Trained Random Forest and XGBoost classifiers
- Used purged cross-validation and combinatorial purged cross-validation to reduce leakage
- Compared MDI, MDA, and SFI feature-importance methods
- Added hyperparameter tuning, meta-labeling, probability-based bet sizing, and backtesting
- Preserved processed artifacts, evaluation outputs, reports, reusable source modules, and tests

## Pipeline

```mermaid
flowchart LR
    A[Raw OHLCV Data] --> B[Cleaning and Validation]
    B --> C[Dollar Bars and CUSUM Events]
    C --> D[Triple-Barrier Labels]
    D --> E[Concurrency and Sample Weights]
    E --> F[Fractional Differentiation]
    F --> G[Feature Engineering]
    G --> H[Random Forest and XGBoost]
    H --> I[Purged CV and CPCV]
    I --> J[Feature Importance]
    J --> K[Hyperparameter Tuning]
    K --> L[Meta-Labeling and Bet Sizing]
    L --> M[Backtesting and Reporting]
```

## Methodology

### 1. Data Preparation

The pipeline begins with daily adjusted OHLCV data and performs:

- schema and data-quality validation
- date ordering and duplicate checks
- return and dollar-volume calculations
- cleaned Parquet output for downstream stages

### 2. Event-Driven Sampling

Instead of treating every timestamp as equally informative, the project uses:

- approximate dollar bars
- a symmetric CUSUM filter
- event timestamps for downstream labeling and modeling

### 3. Triple-Barrier Labeling

Events are labeled using:

- profit-taking barriers
- stop-loss barriers
- vertical time barriers
- volatility-scaled thresholds

### 4. Sample Weighting

The pipeline accounts for overlapping labels and non-independent observations through:

- event concurrency
- average uniqueness
- sequential bootstrap utilities
- return-attribution weights
- time-decay weighting

### 5. Fractional Differentiation

Fixed-width fractional differentiation is used to seek a practical balance between:

- statistical stationarity
- preservation of long-memory information

The documented implementation selected `d = 0.25`, achieving an ADF p-value of approximately `0.0119` while retaining a correlation of approximately `0.916` with the original log-price series.

### 6. Feature Engineering

The feature set includes signals from several families:

- momentum and trend
- volatility and distribution
- volume and liquidity
- market microstructure
- entropy and information complexity
- structural-break diagnostics

### 7. Modeling and Validation

The project trains and compares:

- Random Forest
- XGBoost

To reduce temporal leakage and overly optimistic performance estimates, model evaluation uses:

- purged K-fold cross-validation
- embargo periods
- combinatorial purged cross-validation
- sample-weighted scoring
- out-of-sample predictions

### 8. Feature Importance

Three complementary methods are implemented:

- **MDI** — Mean Decrease in Impurity
- **MDA** — Mean Decrease in Accuracy
- **SFI** — Single Feature Importance

Using several methods reduces dependence on a single, potentially biased interpretation technique.

### 9. Meta-Labeling and Bet Sizing

The later stages add:

- a secondary classifier for trade filtering
- probability-based confidence estimates
- position sizing based on predicted probability
- out-of-sample position construction

### 10. Backtesting

The final stages generate:

- out-of-sample predictions
- position series
- transaction-aware strategy returns
- performance statistics
- final report plots

## Repository Structure

```text
afml-multi-stock-pipeline/
├── data/
│   ├── raw/                  # Source OHLCV data
│   └── processed/            # Labels, features, predictions, and backtest artifacts
├── models/                   # Serialized model artifacts
├── notebooks/                # Staged notebooks 00–14
├── reports/
│   ├── figures/              # Generated project visualizations
│   └── final_report.pdf      # Final written report
├── src/                      # Reusable AFML and modeling modules
├── tests/                    # Unit and validation tests
├── afml_audit_report.md      # Independent technical audit
├── afml_implementation_plan.md
├── afml_stage7_8_plan.md
└── requirements.txt
```

## Notebook Workflow

Run the notebooks in numerical order:

```text
00_data_inspection.ipynb
01_data_structures.ipynb
02_labeling.ipynb
03_sample_weights.ipynb
04_fracdiff.ipynb
05_feature_engineering.ipynb
06_model_training.ipynb
07_purged_cv.ipynb
08_feature_importance.ipynb
09_hyperparameter_tuning.ipynb
10_meta_labeling_bet_sizing.ipynb
11_backtesting.ipynb
12_structural_breaks.ipynb
13_entropy_microstructure.ipynb
14_final_report_plots.ipynb
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AhmedElkhateeb11/afml-multi-stock-pipeline.git
cd afml-multi-stock-pipeline
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install the core dependencies

```bash
pip install pandas numpy scipy scikit-learn xgboost statsmodels matplotlib seaborn pyarrow joblib jupyter
```

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open the `notebooks/` directory and execute the notebooks in numerical order.

## Key Artifacts

The repository includes stored outputs for:

- cleaned NVDA data
- CUSUM events and approximate dollar bars
- triple-barrier labels
- sample weights
- fractionally differentiated prices
- engineered modeling features
- purged-CV and CPCV results
- feature-importance outputs
- tuned models
- meta-label predictions
- out-of-sample predictions and positions
- backtest statistics and report figures

## Design Principles

This project emphasizes:

- leakage-aware model evaluation
- reproducible, staged data processing
- honest comparison against simple baselines
- separation of notebooks from reusable source code
- multiple feature-importance perspectives
- explicit documentation of assumptions and limitations

## Limitations

- The public implementation currently focuses on one asset: NVDA.
- Daily OHLCV data limits the fidelity of dollar bars and market-microstructure estimates.
- The final modeling dataset is relatively small after event sampling, lookback windows, and alignment.
- Financial backtests are sensitive to costs, execution assumptions, and regime changes.
- Historical model performance does not imply future profitability.

## Project Context

This project was developed collaboratively as an academic financial machine learning project. This repository is maintained as a portfolio presentation of the complete pipeline and its supporting artifacts.

## Reference

López de Prado, M. (2018). *Advances in Financial Machine Learning*. Wiley.

## Disclaimer

This project is for educational and research purposes only. It is not financial advice and should not be used as the sole basis for investment decisions.
