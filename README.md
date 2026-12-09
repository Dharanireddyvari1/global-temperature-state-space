# Global Temperature Trends with State-Space Models

**How fast is the planet warming once measurement noise is removed, and does land warm faster than the global average?**
This project models two NOAA temperature records (1850–2023) as noisy readings of one hidden warming trend.
It uses a **state-space model** fitted by maximum likelihood with the **Kalman filter**, then tests the
model's forecasts against ARIMA baselines.

**Tools:** R · `MARSS` (state-space models / Kalman filter & smoother) · `tidyverse` · ARIMA

---

## Data

The data are annual global temperature anomalies (°C relative to the 20th-century mean) from NOAA, 1850–2023,
as provided in the [`astsa`](https://cran.r-project.org/package=astsa) R package. A copy is in [`data/`](data/).

- `global_land_ocean`: combined land and ocean record
- `land`: land-only record

![Raw series](figures/raw_series.png)

## Model

There is one hidden state, the "true" temperature anomaly *xₜ*, which follows a random walk with drift.
Each observed record is a noisy reading of that state:

```
State:         x_t = x_{t-1} + u + w_t           w_t ~ N(0, q)
Observations:  y_global,t = 1      · x_t + v_1,t
               y_land,t   = a_land · x_t + v_2,t        v_t ~ N(0, R)
```

This separates real temperature changes (*w*) from measurement noise (*v*) without differencing the
series. It also models both records together.

## Results

### 1. Land responds about 1.7× more strongly than the global average

Six models were compared. They used either equal or estimated loadings, combined with three structures for the observation error covariance.

| Loadings | Observation error `R` | AICc | ΔAICc |
|----------|-----------------------|-----:|------:|
| **Land estimated** | **unconstrained (correlated)** | **−227.6** | **0** |
| Land estimated | diagonal, unequal | −168.9 | 58.7 |
| Land estimated | diagonal, equal | −112.2 | 115.4 |
| Equal (1, 1) | unconstrained | −83.4 | 144.2 |
| Equal (1, 1) | diagonal, unequal | 26.8 | 254.4 |
| Equal (1, 1) | diagonal, equal | 127.7 | 355.4 |

The best model estimates a **land loading of 1.71 (95% CI 1.63–1.78)**. For every 1 °C rise in the
global anomaly, land rises by about 1.7 °C. This matches the physics: oceans absorb heat and warm more slowly.
The two records' measurement errors are positively correlated, which is expected because the land
record is part of the global one.

### 2. The smoothed trend

The Kalman smoother combines both records into one estimate of the underlying trend, with uncertainty bands:

![Smoothed trend](figures/smoothed_trend.png)

### 3. Warming has accelerated

| Period | Warming rate |
|--------|-------------:|
| 1850–2023 | 0.077 °C / decade |
| **1970–2023** | **0.195 °C / decade** (SE 0.015) |

Since 1970 the estimated trend variance drops to essentially zero. Recent warming behaves like a
steady straight line, and almost all of the year-to-year variation is noise around it.

### 4. Forecasting

**Held-out test (fit on 1850–2013, forecast 2014–2023):**

| Model | RMSE global (°C) | RMSE land (°C) | Bias global (°C) |
|-------|:-----------:|:---------:|:-----------:|
| ARIMA(1,1,1) + drift | 0.395 | 0.772 | −0.36 |
| Random walk + drift | 0.401 | 0.864 | −0.37 |
| State-space (this model) | 0.406 | 0.877 | −0.37 |

The three models perform about the same, and **all under-predict** recent temperatures. A constant drift
fitted over 160 years cannot keep up with the faster warming since 1970.

**Forecast of annual global anomalies from the post-1970 model:**

![Forecast](figures/forecast.png)

| Year | Forecast | 95% interval |
|------|:--------:|:------------:|
| 2024 | 1.08 °C | 0.79 – 1.38 |
| 2028 | 1.16 °C | 0.86 – 1.46 |
| 2033 | 1.26 °C | 0.96 – 1.55 |

### 5. Diagnostics and limitations

![Innovation residuals](figures/innovation_residuals.png)

- **Global series:** the residuals look like white noise (Ljung–Box p = 0.88), so the model fits well.
- **Land series:** the residuals are **autocorrelated** (Ljung–Box p < 0.001). Land has its own swings
  lasting several years (for example 1900–1940) that the single shared trend doesn't capture.
  The model is adequate for the global record but not fully for land.
- The forecast intervals include year-to-year noise but not uncertainty in the estimated drift. Over 10 years that adds about ±0.03 °C.

**Possible extensions:**
- a local linear trend model, so the warming rate can change over time
- an AR(1) error or a second state for land
- covariates such as CO₂ concentration or ENSO
- the ocean-only series as a third observation

## Repository structure

```
├── data/
│   └── global_temperature_anomalies.csv   # NOAA anomalies 1850–2023 (via astsa)
├── analysis/
│   └── state_space_temperature.Rmd        # full analysis
├── figures/
└── README.md
```

## How to run

```r
install.packages(c("tidyverse", "MARSS", "broom", "rmarkdown"))
rmarkdown::render("analysis/state_space_temperature.Rmd")
```
Rendering needs Pandoc, which comes with RStudio. It writes an HTML report and refreshes `figures/`.

## Background

This started as an applied time series assignment (Fall 2024) that fitted MARSS models to
global temperature data. I extended it into a full project by making these changes:

- **Updated the data** to the current NOAA series (1850–2023).
- **Fixed an identifiability problem.** The original model estimated both loadings and the scale of the trend, so the same fit could be produced with different units. Fixing the global loading at 1 solves this.
- **Added the model's evaluation and limits:** residual diagnostics, the held-out ARIMA comparison, the recent-warming analysis and the forecast.

## Author

**Dharani Reddyvari**
