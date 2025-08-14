# Sea Level Predictor Analysis

## Overview
This analysis quantifies historical sea level change and projects future levels using regression models. It reproduces baseline linear trends, probes structural breaks, and produces transparent projections with uncertainty.

## Dataset
# - **Location**: data/sea_level.csv
# - **Columns**: Year, SeaLevel (mm or inches depending on source)
# - **Preprocessing**: unit normalization and handling missing measurements

## Implementation
# 1. Exploratory analysis and unit checks; visualize long-run trend with confidence intervals.
# 2. Baseline ordinary least squares (OLS) regression on full history.
# 3. Segmented (piecewise) or two-window regressions to inspect structural breaks.
# 4. Prediction to a target year (e.g., 2050/2100) with prediction intervals.
# 5. Sensitivity analysis: refit excluding early/late decades to gauge robustness.
# 6. All plots saved to eports/figures/.

## Tech Stack
# Python, Pandas, NumPy, Matplotlib, SciPy/Statsmodels, Scikit-learn

## Results
# - Estimated linear trend (slope and intercept) with standard errors.
# - Projections with 95% prediction intervals for requested target years.
# - Visual diagnostics showing residual patterns and potential breaks.

## How to Run
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   python src/analyze.py        # trains models and exports figures

## Project Structure
# - data/sea_level.csv
# - src/analyze.py
# - reports/figures/
# - requirements.txt
# - README.md

## Reproducibility
# - Python 3.9+ recommended
# - Install exact package versions via equirements.txt
# - Set a global random seed where applicable for deterministic splits

## Future Improvements
# - Model nonlinearity with splines or Gaussian Process regression.
# - Add sea-level contributors (thermal expansion, ice mass) as features if available.
# - Automate ingestion of updated measurements for rolling forecasts.

# ---
Author: Hardik Raut • GitHub: https://github.com/hardikkkraut

