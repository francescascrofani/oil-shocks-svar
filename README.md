# Do Oil Shocks Drive the Business Cycle? An Internal-Instrument Structural VAR Approach

Final project for the course Macroeconomic Policy Evaluation (M.Sc. Applied Economics, University of Padova, 2025/26).
The paper is in [`paper/scrofanifrancesca2026.pdf`](paper/scrofanifrancesca2026.pdf).

## What the project does

The question is how much exogenous oil supply shocks affect the U.S. economy, and whether they start a wage-price spiral or only a temporary jump in headline inflation.

I start from Bernanke and Blanchard (2024), but instead of treating energy prices as exogenous I put them in a six-variable SVAR. To identify the oil shock I use the oil supply news series of Känzig (2021) as an internal instrument (Stock and Watson, 2012; Mertens and Ravn, 2013): it is ordered first in a Cholesky decomposition, so the responses to the oil shock don't depend on the order of the other variables.

Variables, in this order:
- `oilnews`: Känzig (2021) oil supply news shock, monthly surprises summed by quarter
- `Δrpe`: relative energy-price inflation, 400·Δlog(CPI Energy / ECI)
- `π`: CPI inflation, 400·Δlog(CPI)
- `Δw`: wage growth, quarterly % change of the ECI (wages and salaries, private industry) × 4
- `π1e`, `π10e`: 1-year and 10-year inflation expectations from the Cleveland Fed

The VAR has 4 lags and a constant. Sample: U.S. quarterly data 1990Q1-2019Q4 (pre-COVID); the first four quarters are used as lags. The descriptive statistics in Table 1 cover 1989Q1-2019Q4. Confidence bands (68% and 90%) come from a recursive bootstrap with 500 replications. I also look at the forecast error variance decomposition and the historical decomposition (Lütkepohl, 2005), and I check the residuals with the Ljung-Box test, the stability of the VAR, and the results with 5 lags.

Figure 1 plots the oil news instrument against CPI energy inflation from 1989 to 2020. For the historical decomposition (Figure 7) the VAR is estimated on the data from 1989Q2 to 2020Q2 and the figure shows 1990-2019.

## Main findings

After an adverse oil news shock (one standard deviation), CPI inflation goes up by about 0.8 percentage points on impact and relative energy-price inflation by about 9 points, but the effect is gone within a year. Wage growth does not react (the response is not different from zero), so there is no sign of a wage-price spiral. Short-term expectations move a bit in the first quarter, while 10-year expectations stay anchored.

After 8 quarters the oil shock explains 28.8% of the variance of CPI inflation and 31.1% of relative energy-price inflation, but only 0.6% of wage growth. This is in line with the idea of Bernanke and Blanchard that energy shocks are shocks to prices given wages.

![IRFs to the oil supply news shock](figures/fig5_irf_oil_shock_all_vars.png)

## Files

- `oil_shocks_svar.ipynb`: all the code, from the raw data to the figures
- `data/`: the raw data files
- `figures/`: the figures produced by the notebook
- `paper/`: the paper
- `requirements.txt`: Python packages

To run it:
```
pip install -r requirements.txt
jupyter notebook oil_shocks_svar.ipynb
```
The bootstrap has a fixed seed, so the results are always the same.

## Data

| File | Series | Source |
|---|---|---|
| `oilSupplyNewsShocks_2020M12.xlsx` | Oil supply news shock (monthly) | Känzig (2021) |
| `CPIAUCSL_month.xlsx` | CPI, all items | BLS, via FRED |
| `CPIENGSL_month1.xlsx` | CPI, energy | BLS, via FRED |
| `eci_continuous_dataset_1975_quart.xlsx` | Employment Cost Index, wages and salaries, private industry | BLS |
| `Inflation_expectations.xlsx` | 1-year and 10-year expected inflation | Federal Reserve Bank of Cleveland |

## References

- Bernanke, B. and Blanchard, O. (2024). What caused the U.S. pandemic-era inflation? American Economic Journal: Macroeconomics, 16(1), 1–45.
- Jordà, Ò. (2005). Estimation and Inference of Impulse Responses by Local Projections. American Economic Review, 95(1), 161–182.
- Känzig, D. (2021). The macroeconomic effects of oil supply news: Evidence from OPEC announcements. American Economic Review, 111(4), 1092–1125.
- Lütkepohl, H. (2005). New Introduction to Multiple Time Series Analysis. Springer.
- Mertens, K. and Ravn, M. (2013). The dynamic effects of personal and corporate income tax changes in the United States. American Economic Review, 103(4), 1212–1247.
- Stock, J. and Watson, M. (2012). Disentangling the channels of the 2007–2009 recession. Brookings Papers on Economic Activity, Spring, 81–135.
