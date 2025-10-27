# Tempered Fractional Hawkes Processes Reveal Finite-Memory Dynamics in Drought Persistence

This repository contains the analysis workflow, parameter fields, and figures supporting the manuscript  
**"Tempered Fractional Hawkes Processes Reveal Finite-Memory Dynamics in Drought Persistence"** (submitted to _npj Climate and Atmospheric Science_).

## Overview

We introduce a **Tempered Fractional Hawkes Process (TFHP)** to model drought onset as a self-exciting point process with long-range but finite memory.

The model:
- uses a fractional memory kernel derived from a Caputo-type fractional derivative,
- introduces an exponential tempering term that truncates memory at a finite horizon,
- links the conditional intensity of drought onset to four physically interpretable parameters:
- **μ**: baseline (exogenous) drought onset rate,
- **κ**: excitation / endogenous amplification strength,
- **α**: fractional memory order (controls persistence of past drought),
- **θ** (effective): tempering rate → defines a finite memory horizon τₘ = 1/θ.

We apply the framework to 43 years (1980–2022) of daily precipitation from ERA5 over continental Chile and map the spatial organization of drought memory, excitation, and recovery.

---

## Repository contents

```text
notebooks/
Fractional_Hawkes-NPJ_CAS.ipynb
Jupyter notebook containing:
- event extraction (dry-spell onsets)
- maximum-likelihood estimation of (μ, κ, α)
- construction of effective tempering θ_eff and τₘ
- generation of main figures

data/
hawkes_results.csv
Gridded results of fitted parameters (μ, κ, α, etc.) for all analyzed locations.
stations_params.csv
Parameter summary (including medoid stations used in the figures).

figures/
[High-resolution figures from the main text and Supplementary Information]
parameter_maps_panel.png
alpha_distributions.png
medoid_dynamics_overlay_1.png
theta_map_memory_scale.pdf
...

manuscript/
Supplementary.pdf
Supplementary Information: additional figures, diagnostics, and methodological detail.
(optional) Fractional_Hawkes_NPJ_CAS.tex
LaTeX source of the manuscript.

CITATION.bib
BibTeX entries for citing the dataset (Harvard Dataverse DOI)
and this repository.
The precipitation time series used in this study come from ERA5 reanalysis and are publicly available from the Copernicus Climate Data Store. 
For reproducibility, we provide a curated dataset containing: daily precipitation records from 460 spatial locations across continental Chile, covering 1980–2022 (43 years), extracted near long-term meteorological stations, already screened for continuity. That curated dataset is permanently archived at Harvard Dataverse:
 Herrera, Mauricio. (2025). Precipitation records (ERA5 reanalysis, 1980 to 2022) from 460 spatial locations very close to meteorological stations in the territory of Chile (latitude -17.5 to -56.0; longitude -76.0 to -66.0). Harvard Dataverse. doi: 10.7910/DVN/IBZRJO. DOI: https://doi.org/10.7910/DVN/IBZRJO 
 We do not redistribute raw ERA5 in this repository. Instead, we provide: derived event onset times, fitted Hawkes parameters, code to reproduce the figures. How to reproduce the analysis Open notebooks/Fractional_Hawkes-NPJ_CAS.ipynb in Jupyter / JupyterLab. Make sure you have Python 3.9+ and these main packages installed: numpy scipy pandas matplotlib cartopy numba cupy (optional, for GPU acceleration) Run the notebook cells in order: extract drought onset events, fit (μ, κ, α) via maximum likelihood, derive effective tempering rate θ_eff from the subcriticality constraint η* = 0.9, compute τₘ = 1 / θ_eff, generate maps and diagnostic plots. All figures appearing in the manuscript are produced by this pipeline. Citation If you use this code or methodology, please cite: M. Herrera-Marín (2025). Tempered Fractional Hawkes Processes Reveal Finite-Memory Dynamics in Drought Persistence. GitHub repository: https://github.com/mauricio-herrera/tempered-fractional-hawkes-drought-persistence and the associated dataset: Herrera, Mauricio. (2025). Precipitation records (ERA5 reanalysis, 1980 to 2022) from 460 spatial locations very close to meteorological stations in the territory of Chile (latitude -17.5 to -56.0; longitude -76.0 to -66.0). Harvard Dataverse. doi:10.7910/DVN/IBZRJO BibTeX entries are provided in CITATION.bib. Contact For questions, please contact: Mauricio Herrera-Marín mherrera@udd.cl"
