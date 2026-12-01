# Chennai Reservoir Dynamics

## Overview

Chennai Reservoir Dynamics is an independent computational research project investigating historical reservoir behavior, water availability, and water supply reliability in Chennai, Tamil Nadu, India.

The project combines hydrology, conservation of mass, numerical methods, statistical analysis, and machine learning to characterize reservoir systems and evaluate methods for simulating and forecasting water availability.

The emphasis is on scientific understanding, mathematical verification, reproducibility, and practical water resources engineering applications.

## Research Objectives

- Characterize historical reservoir storage, inflow, outflow, and rainfall.
- Investigate seasonal variability and historical drought conditions.
- Develop and verify physics-based reservoir water balance models.
- Evaluate relationships between rainfall and reservoir inflow.
- Compare statistical and machine learning forecasting methods.
- Investigate water supply reliability, operational optimization, and uncertainty.

## Dataset

The project uses the **Chennai Water Reservoirs** dataset, covering approximately 2004–2024 and derived from records published by the Chennai Metropolitan Water Supply & Sewerage Board (CMWSSB).

### Reservoirs

- Poondi
- Cholavaram
- Puzhal
- Kannakottai Thervoy Kandigai
- Chembarambakkam
- Veeranam

### Available Variables

| Variable | Source units |
| --- | --- |
| Full tank level | ft |
| Full storage capacity | MCFT |
| Observed water level | ft |
| Observed storage | MCFT |
| Storage percentage | % |
| Inflow | cfs |
| Outflow | cfs |
| Rainfall | mm |
| Storage on the same day of the previous year | MCFT |

MCFT denotes million cubic feet. Calculations will primarily use US customary units, with source units preserved in raw data and rainfall converted to inches where appropriate.

Source: [Chennai Metropolitan Water Supply & Sewerage Board](https://cmwssb.tn.gov.in/lake-level).

## Mathematical Foundation

The fundamental reservoir water balance is governed by conservation of mass:

$$
\frac{dV}{dt}=Q_{in}-Q_{out}
$$

where $V$ is storage in cubic feet, $t$ is time in seconds, and $Q_{in}$ and $Q_{out}$ are inflow and outflow in cubic feet per second.

For daily average flows in cfs and storage in MCFT, a discrete water balance is:

$$
V_{n+1}=V_n+0.0864(Q_{in,n}-Q_{out,n})
$$

The model will be evaluated against observed storage. Additional processes, including direct precipitation, evaporation, seepage, and transfers, may be incorporated where supported by available data and consistent accounting boundaries.

## Research Roadmap

| ID | Investigation | Primary methods |
| --- | --- | --- |
| WR-001 | Historical reservoir characterization | Descriptive statistics |
| WR-002 | Reservoir water balance verification | Conservation of mass, numerical integration |
| WR-003 | Seasonal storage variability | Time series decomposition |
| WR-004 | Rainfall-inflow relationships | Correlation, lag analysis, regression |
| WR-005 | Historical drought characterization | Thresholds, duration analysis |
| WR-006 | Reservoir storage simulation | ODEs, numerical integration |
| WR-007 | Reservoir storage forecasting | Statistical time series models |
| WR-008 | Machine learning inflow prediction | Random forest, gradient boosting |
| WR-009 | Multi-reservoir system simulation | Coupled ODEs, systems modeling |
| WR-010 | Water supply reliability | Probability, reliability statistics |
| WR-011 | Reservoir operations optimization | Constrained optimization |
| WR-012 | Water availability uncertainty | Monte Carlo simulation |

## Applications

- Reservoir storage and water availability forecasting.
- Drought assessment and water supply planning.
- Hydrological model verification and calibration.
- Reservoir operations and release strategy evaluation.
- Water supply reliability and uncertainty assessment.
- Computational research in hydrology and water resources engineering.

## Computational Environment

| Tool | Purpose |
| --- | --- |
| Python 3.12 | Scientific computing |
| uv | Dependency and environment management |
| Spyder | Interactive scientific analysis |
| NumPy | Numerical calculations |
| pandas | Data preparation and time series analysis |
| SciPy | Numerical integration, statistics, and optimization |
| Matplotlib | Scientific visualization |
| statsmodels | Statistical forecasting |
| scikit-learn | Machine learning |
| SymPy | Symbolic mathematical verification |
| pytest | Computational verification tests |

Additional libraries may be introduced as individual investigations require them.

## Model Verification and Validation

Research methods will emphasize:

- Verification against analytical solutions where available.
- Comparison of simulated and observed reservoir storage.
- Water balance residual analysis and numerical sensitivity testing.
- Persistence and seasonal-naive forecasting baselines.
- Chronological and rolling-origin validation to avoid future-data leakage.
- Appropriate error metrics, documented assumptions, and reproducible results.

## Documentation

- [Project Overview](docs/01_project_overview.md): detailed research scope, mathematical foundations, development phases, and initial research checklist.

Individual investigations will include methodology, results, figures, limitations, and conclusions as research progresses.

## Project Status

**Research planning and initial dataset assessment.**

The research roadmap describes proposed investigations, not completed results. Dataset coverage, measurement conventions, missing observations, and reservoir commissioning dates must be verified before modeling. Advanced system simulation, reliability assessment, and optimization may require additional information about reservoir connectivity, operating policies, demand, and physical characteristics.

## License

The project source code is intended to be released under the MIT License. Third-party datasets remain subject to their original licensing and redistribution terms.

## Acknowledgements

The Chennai Metropolitan Water Supply & Sewerage Board is acknowledged as the original source of the reservoir observations. The research is independent and is not affiliated with or endorsed by the board.
