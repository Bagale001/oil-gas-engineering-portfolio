# Oil & Gas Engineering Portfolio

Petroleum engineering projects in Python, built step by step toward reservoir simulation.
Author: Ayush Thapa, B.E. Chemical Engineering (Pulchowk Campus, IOE, Tribhuvan University)

| # | Project | Data | Key result |
|---|---|---|---|
| 1 | [Decline curve analysis](02_volve_dca.ipynb) | Equinor Volve field, well 15/9-F-12 (real) | Harmonic Arps model selected: 7.4% hindcast error, 1,240 thousand Sm³ remaining oil to a 100 Sm³/d limit |
| 2 | [Pressure buildup analysis](03-pressure-buildup/buildup.ipynb) | Synthetic buildup with wellbore storage and skin | Recovered k within 3% using Horner + Bourdet derivative; showed a 4× permeability error from fitting the wrong time window |
| 3 | [PVT correlations](04-pvt/pvt.ipynb) | Volve Eclipse model PVT tables (real, lab-based EOS) | Standing / Beggs–Robinson within 3% of Volve PVT at reservoir conditions; errors up to 23% at low pressure |
| 4 | [Material balance](05-material-balance/mbal.ipynb) | Volve production, injection, 45 shut-in pressures, PVT tables (real) | With injection replacing almost all withdrawals, STOOIP depends strongly on injection efficiency: η = 97% gives 23.4 million Sm³ (PUD: 24.5); η ≥ 99% is physically impossible |
| 5 | [Volve full-field simulation](06-volve-model/) | Equinor's Eclipse model, 108×100×63 grid, 183,545 active cells (real) | Eclipse model within ±8 bar of measured pressures 2008–10; converted the deck to open-source OPM Flow (7 fixes) and reproduced Eclipse: same oil in place (21.97 million Sm³), field pressure within 1.7 bar |
| 6 | [Diffusivity equation](07-diffusivity-ch3/1d_pressure.ipynb) | Textbook 1D case (Berg & Slotte, Ch. 3), 200 m, 100 mD | Derived the equation from mass balance + Darcy + compressibility; exact solution shows a ~10 h transient; k = 200 mD and φ = 0.1 give identical pressures (same diffusivity) |


## Project 1: Decline curve analysis (Volve)
- `01_dca.ipynb`: Part 1, Arps decline models
- `02_volve_dca.ipynb`: Part 2, real Volve production data: cleaning, fitting exponential / hyperbolic / harmonic models, hindcast and forecast vs actual

## Project 2: Pressure buildup analysis
- Part 1: Horner analysis validated on data with known answers (k = 49.9 md vs 50, s = 2.99 vs 3)
- Part 2: wellbore storage, log-log Bourdet derivative for flow-regime identification, correct vs wrong analysis window

![Horner plot](03-pressure-buildup/horner_plot.png)
![Log-log derivative](03-pressure-buildup/loglog_derivative.png)

## Project 3: PVT correlations
- Part 1: bubble point, Rs, Bo and viscosity from API, gas gravity, GOR and temperature (Standing, Vasquez–Beggs, Beggs–Robinson)
- Part 2: read Volve's PVTO table directly from the Eclipse include file and compared the correlations at six bubble points (region 1, wells F-12 / F-14)

![Volve vs correlations](04-pvt/volve_vs_correlations.png)


## Data
Volve data: Equinor Open Data Licence. Buildup data: synthetic, generated in the notebook.
