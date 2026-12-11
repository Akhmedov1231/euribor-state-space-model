# Euro Area Interest Rates and Market Volatility: State Space Models of the 3-Month EURIBOR

Course project (MSc in Financial Risk and Data Analysis, Sapienza University of Rome).

**Question:** does lagged market volatility (the VIX index) help explain the monthly 3-month EURIBOR, and does that relationship stay stable over time?

![12-month forecast of the 3-month EURIBOR with 95% prediction intervals](figures/forecast_2026.png)

## What the project does

- Builds a monthly dataset for 1996–2025: the 3-month EURIBOR from Eurostat and the VIX from Yahoo Finance (monthly average, lagged by one month and standardized).
- Starts with OLS and rolling-window regressions, then estimates ten state space models with the Kalman filter and smoother (`dlm`): static and dynamic regressions, local level, local trend, a stationary AR state, a general state space model, an autoregressive VIX coefficient and an autocorrelated error term.
- Compares the models by log-likelihood, AIC and BIC, checks the residuals, forecasts the 12 months of 2026 and backtests the forecast against realized 2026 values.

## Key results

- On its own, lagged VIX is statistically significant (β = 0.31, p = 0.002) but explains very little (R² ≈ 0.03). Once a time trend is added, it is no longer significant (p = 0.21).
- When the VIX coefficient is allowed to vary over time, it changes sign several times between 1996 and 2025, so the relationship between volatility and rates is not stable.
- Models with latent level and trend components fit far better than regressions on the VIX: the local trend model reaches a log-likelihood of 277.1 and the general state space model 299.5.
- The residuals of the general state space model show no remaining autocorrelation (Ljung–Box p = 0.145) but have heavy tails.
- The 12-month forecast declines from 2.05% in January 2026 to 1.80% in December 2026. For January–April 2026 the forecast errors were between −0.02 and +0.18 percentage points.

| Data: EURIBOR and lagged VIX | Time-varying VIX coefficient |
|---|---|
| ![Data](figures/data.png) | ![Dynamic VIX coefficient](figures/dynamic_vix_coefficient.png) |

## Methods

OLS and rolling-window regression · linear Gaussian state space models · Kalman filter and smoother · maximum likelihood estimation (`dlmMLE`) · AIC and BIC model comparison · Ljung–Box test and residual diagnostics · multi-step forecasting with prediction intervals · backtesting

## Repository structure

```
euribor_state_space_model.Rmd           full analysis in R Markdown
report/euribor_state_space_model.html   rendered report with all code outputs and plots
figures/                                selected plots used in this README
```

**[View the full report](https://akhmedov1231.github.io/euribor-state-space-model/report/euribor_state_space_model.html)** with all code outputs and plots.

## Known limitations

- In the models with an autoregressive VIX coefficient and with an autocorrelated error (Sections 13–14), the initial state variance is set to `1e-6`. This keeps the intercept and trend coefficients fixed at zero, so these two models fit worse than they would with a diffuse prior like the one used in the other models.
- The rolling-window analysis uses 16 windows of 13 months that cover 1996–2005 only.
- The report uses data downloaded in June 2026. Knitting it again downloads newer data, so the backtest table will include more months of 2026.

## How to run

Install the R packages:

```r
install.packages(c("eurostat", "quantmod", "dlm", "xts", "zoo", "tseries", "dplyr", "knitr", "forecast"))
```

Then open `euribor_state_space_model.Rmd` in RStudio and click **Knit**. The data is downloaded from Eurostat and Yahoo Finance, so an internet connection is needed.

## Authors

**Eldor Akhmedov** (lead author), Akbarkhon Tursunaliev.
