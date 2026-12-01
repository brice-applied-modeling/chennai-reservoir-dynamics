# Chennai Reservoir Dynamics and Water Resources Modeling

## 1. Project Overview

This independent computational research project investigates the historical behavior of Chennai's water supply reservoirs using hydrological analysis, mathematical modeling, numerical simulation, statistical methods, and machine learning. The study emphasizes physical conservation laws, verification against observed data, reproducibility, and uncertainty quantification.

**Suggested repository:** `chennai-reservoir-dynamics`

## 2. Research Objectives

- Characterize historical reservoir storage, inflow, outflow, and rainfall.
- Verify reservoir water balances against observed storage.
- Investigate seasonal variability, rainfall-inflow relationships, and drought conditions.
- Develop and evaluate physics-based simulations and statistical and machine learning forecasts.
- Explore water supply reliability, operational optimization, and uncertainty where supporting data permit.

## 3. Dataset

The Chennai Water Reservoirs dataset describes water availability over approximately 2004–2024. The stated source is the [Chennai Metropolitan Water Supply and Sewerage Board](https://cmwssb.tn.gov.in/lake-level). Actual coverage must be verified separately for each reservoir.

### 3.1 Reservoirs

- Poondi
- Cholavaram
- Puzhal
- Kannakottai Thervoy Kandigai
- Chembarambakkam
- Veeranam

### 3.2 Reported variables

| Variable | Reported units |
| --- | --- |
| Full tank level | ft |
| Full capacity | MCFT |
| Water level | ft |
| Storage | MCFT |
| Storage level | % |
| Inflow | cfs |
| Outflow | cfs |
| Rainfall | mm |
| Storage on same day last year | MCFT |

MCFT denotes million cubic feet. Preserve raw source files and document provenance, licensing, measurement definitions, observation intervals, and all transformations. Use US customary units in calculations, converting rainfall to inches where appropriate (25.4 mm = 1 in).

## 4. Mathematical Foundation

### 4.1 Conservation of mass

For a simplified reservoir:

$$
\frac{dV}{dt}=Q_{in}-Q_{out}
$$

where $V$ is storage (ft³), $t$ is time (s), and $Q_{in}$ and $Q_{out}$ are inflow and outflow (ft³/s).

An extended balance is:

$$
\frac{dV}{dt}=Q_{in}-Q_{out}+PA-EA-Q_s
$$

where $P$ and $E$ are precipitation and evaporation rates (ft/s), $A$ is water surface area (ft²), and $Q_s$ is seepage loss (ft³/s). Additional terms may be necessary for transfers and spillway releases. Avoid double-counting terms already included in reported flows. Surface area may vary with storage.

### 4.2 Numerical integration

The forward Euler approximation is:

$$
V_{n+1}=V_n+\Delta t(Q_{in,n}-Q_{out,n})
$$

For a one-day interval, storage in MCFT and representative daily average flows in cfs:

$$
V_{n+1}=V_n+0.0864(Q_{in,n}-Q_{out,n})
$$

The conversion follows from 86,400 seconds per day divided by 1,000,000 ft³ per MCFT. Verify the flow reporting convention and alignment of storage timestamps before applying this equation. Compare Euler integration with trapezoidal integration when the observation convention supports it.

### 4.3 Storage percentage

$$
S=100\frac{V}{V_{max}}
$$

where $S$ is storage percentage and $V_{max}$ is applicable full capacity. Aggregate storage percentage should be calculated using total storage divided by total capacity, not the arithmetic mean of individual percentages.

### 4.4 Water balance residual

$$
r_n=V_{obs,n+1}-V_{obs,n}-0.0864(Q_{in,n}-Q_{out,n})
$$

For daily intervals, $r_n$ is the unexplained storage change in MCFT. Residuals may reflect omitted fluxes, measurement errors, rounding, or inconsistent observation times. They are not automatically evidence of seepage.

## 5. Research Investigations

| ID | Investigation | Primary methods | Difficulty |
| --- | --- | --- | --- |
| WR-001 | Historical reservoir characterization | Descriptive statistics, visualization | Beginner |
| WR-002 | Reservoir water balance verification | Conservation of mass, numerical integration | Beginner |
| WR-003 | Seasonal reservoir storage variability | Time series decomposition | Beginner |
| WR-004 | Rainfall and reservoir inflow relationships | Correlation, lag analysis, regression | Intermediate |
| WR-005 | Historical drought characterization | Thresholds, duration and frequency analysis | Intermediate |
| WR-006 | Reservoir storage simulation | ODEs, numerical integration | Intermediate |
| WR-007 | Reservoir storage forecasting | ARIMA, exponential smoothing | Intermediate |
| WR-008 | Machine learning inflow prediction | Random forest, gradient boosting | Intermediate |
| WR-009 | Multi-reservoir system simulation | Coupled ODEs, systems modeling | Advanced |
| WR-010 | Water supply reliability analysis | Probability, reliability statistics | Advanced |
| WR-011 | Reservoir operations optimization | Constrained numerical optimization | Advanced |
| WR-012 | Water availability uncertainty | Monte Carlo simulation | Advanced |

## 6. Research Development Phases

### Phase I — Hydrological Characterization (WR-001–003)

Audit data, characterize historical storage and flows, verify reported storage percentages, calculate water balance residuals, and investigate seasonal patterns. Deliver a data quality report, descriptive statistics, and baseline figures.

### Phase II — Applied Hydrological Modeling (WR-004–006)

Investigate rainfall-inflow lags, define low-storage events and drought indicators, and implement reservoir storage simulations. Compare simulations against observations and document numerical and physical assumptions. Track spills and unmet releases explicitly when storage bounds are reached.

### Phase III — Predictive Modeling (WR-007–008)

Develop persistence and seasonal-naive baselines, statistical forecasts, and machine learning models. Evaluate predictive accuracy across forecast horizons and hydrological conditions using chronological validation.

### Phase IV — Computational Water Resources Research (WR-009–012)

Investigate coupled reservoir dynamics, supply reliability, release optimization, and uncertainty propagation. These investigations are conditional on obtaining network connectivity, demand, operational rules, and other required data. Where unavailable, clearly label simulations as hypothetical scenarios rather than operational models of Chennai.

## 7. Research Questions

| Research question | Computational approach |
| --- | --- |
| How accurately does conservation of mass reproduce observed storage? | Numerical integration and residual analysis |
| How long after rainfall does inflow increase? | Lag analysis and cross-correlation |
| Which reservoirs exhibit the greatest seasonal variability? | Seasonal statistics and decomposition |
| How frequently do reservoirs reach critically low storage? | Threshold frequency and duration analysis |
| Can historical observations predict future water availability? | Time series forecasting and machine learning |
| Can alternative release strategies improve supply reliability? | Constrained optimization and scenario simulation |
| How sensitive is reliability to uncertain hydrological conditions? | Monte Carlo simulation |

## 8. Predictive Modeling and Verification

### 8.1 Predictive targets

- Storage at 7-, 30-, and 90-day forecast horizons.
- Future inflow.
- Probability of storage falling below a defined threshold.
- Duration of low-storage conditions.
- Aggregate reservoir storage.

### 8.2 Validation methodology

Use chronological training, validation, and testing partitions. An illustrative split is 2004–2017 for training, 2018–2020 for validation, and 2021–2024 for testing, subject to actual data coverage. Use rolling-origin validation and ensure training target windows do not overlap held-out periods. Fit preprocessing transformations only on training data. Do not use future observed rainfall, flows, or storage as forecast inputs unless explicitly evaluating a conditional scenario.

Compare models against persistence and seasonal-naive forecasts. Report MAE, RMSE, bias, and performance by reservoir, season, and forecast horizon. For probabilistic forecasts, assess calibration and interval coverage. Verify numerical implementations using analytical constant-flow solutions and time-step sensitivity tests where appropriate.

## 9. Computational Environment

Use Python 3.12, uv for dependency management, and Spyder for scientific computing.

| Library | Application |
| --- | --- |
| NumPy | Numerical calculations |
| pandas | Data preparation and time series analysis |
| SciPy | Integration, statistics, optimization |
| Matplotlib | Scientific visualization |
| statsmodels | Statistical forecasting |
| scikit-learn | Machine learning and evaluation |
| XGBoost | Optional nonlinear predictive modeling |
| SymPy | Mathematical verification |
| pytest | Verification of numerical calculations |

Install additional libraries only as required by each investigation.

## 10. Research Deliverables

- Dataset inventory, data dictionary, and quality assessment.
- Reproducible data preparation and numerical analysis scripts.
- Mathematical model documentation and verification results.
- Historical storage, rainfall, inflow, and drought visualizations.
- Forecast evaluation tables and uncertainty estimates.
- Research logs documenting assumptions, experiments, and limitations.
- Standalone scientific reports with references and reproducibility instructions.

## 11. Potential Scientific Articles

1. Historical Characterization of Chennai's Reservoir Water Availability.
2. Numerical Verification of Reservoir Water Balance Models.
3. Seasonal Variability and Drought Vulnerability of Chennai's Water Supply Reservoirs.
4. Statistical Analysis of Rainfall and Reservoir Inflow Relationships.
5. Comparative Evaluation of Statistical and Machine Learning Reservoir Forecasting.
6. Physics-Based Simulation of Multi-Reservoir Water Supply Systems.
7. Optimization of Reservoir Release Strategies Under Water Supply Constraints.
8. Monte Carlo Analysis of Reservoir Water Supply Reliability.

## 12. Research Limitations

The project scope is based on the supplied dataset description; the underlying files have not yet been examined. Verify sample frequency, missing observations, duplicates, reporting changes, capacity changes, commissioning dates, and measurement units. Confirm whether flows represent instantaneous readings or daily averages and whether rainfall is measured locally or across catchments.

Evaporation, seepage, stage-area-storage relationships, transfers, demand, release policies, and operational constraints may require external data. Low storage alone does not establish a meteorological drought or a water supply failure. Historical relationships may not remain stationary under changing climate or operational conditions. The dataset alone does not establish the feasibility of realistic multi-reservoir optimization or supply reliability estimates.

## 13. Initial Research Checklist

- [ ] Acquire and preserve original dataset files and source metadata.
- [ ] Verify licensing and attribution requirements.
- [ ] Inventory columns, units, dates, and reservoir coverage.
- [ ] Identify missing, duplicate, and physically inconsistent observations.
- [ ] Establish unit conversions and a consistent time convention.
- [ ] Create initial storage, inflow, outflow, and rainfall plots.
- [ ] Complete WR-001 before expanding into predictive modeling.
- [ ] Verify the simplified water balance under WR-002.
- [ ] Document findings, assumptions, and reproducibility instructions.
