# Decline Curve Analysis of a Volve Field Well (Python)

Production forecasting for well **15/9-F-12** on Equinor's Volve field (North Sea) using Arps decline curves, with a hindcast check and a comparison against what the well actually produced.

![Forecast vs actual](figures/07_F12_forecast_vs_actual.png)

## Why this project
Decline curve analysis is one of the most widely used tools for forecasting production and estimating reserves. I wanted to test it honestly: first on a synthetic well where the right answer is known, then on real field data where it isn't.

## What I did
**Part 1: synthetic well** (`01_dca.ipynb`)
- Generated a hyperbolic decline (qi = 1000 bbl/d, Di = 0.15/month, b = 0.5) with 5% noise.
- Fitted exponential, hyperbolic and harmonic models with `scipy.optimize.curve_fit`.
- The hyperbolic fit recovered EUR within about 2% of the true value, and had an 8.4% hindcast error against roughly 50% for the other two models.

**Part 2: Volve well 15/9-F-12** (`02_volve_dca.ipynb`)
- Cleaned daily data: kept days with at least 20 hours on stream, scaled them to 24-hour rates and averaged by month.
- Chose the natural decline period Jan 2010 – Aug 2013, leaving out the plateau, a step change and a later intervention.
- Fitted the three Arps models, ran a 12-month hindcast and forecast to an assumed economic limit of 100 Sm³/d.

## Results (Volve well 15/9-F-12)

| Model | History RMSE (Sm³/d) | Hindcast error | Remaining oil (thousand Sm³) |
|---|---|---|---|
| Exponential | 334 | 56.7% | 60 |
| Hyperbolic (b = 1.16) | 118 | 16.8% | 1,871 |
| **Harmonic (b = 1), selected** | 126 | **7.4%** | 1,240 |

![Arps fits](figures/06_F12_fits.png)

## What I learned
- **The best fit to history is not always the best forecast.** Hyperbolic matched the past best, but harmonic predicted the hidden year about twice as accurately.
- **b above 1 is a warning sign.** The fitted b was 1.16 to 1.25 and moved with the amount of data used, probably because water injection was supporting reservoir pressure. I capped it at 1.
- **Real wells change.** Harmonic predicted 430 thousand Sm³ for Sep 2013 – Sep 2016, while the well actually produced 338 thousand Sm³ (27% less). A sudden drop in late 2013, a 2015 intervention and the 2016 field shutdown all broke the decline curve's "nothing changes" assumption.

## Limitations
The economic limit is assumed, only one well is analysed, water cut is not modelled, and the causes of the production events are inferred rather than confirmed.

## Data
Volve field data by **Equinor**, released under the Equinor Open Data Licence. The raw data file is not included in this repository. To reproduce the work, download `Volve production data.xlsx` from Equinor's Volve data page (https://www.equinor.com/energy/volve-data-sharing) and place it in a `data/` folder.

## Tools
Python, pandas, NumPy, SciPy, Matplotlib, Jupyter.

## Reference
Arps, J. J. (1945). Analysis of Decline Curves. *Transactions of the AIME*, 160, 228–247.
