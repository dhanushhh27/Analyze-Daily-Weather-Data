# Daily Weather Analysis: New Delhi, 2020–2024

An exploratory and statistical analysis of five years of daily weather data for New Delhi.
It covers temperature, precipitation, humidity and wind. The steps are data cleaning, summaries, time-series and distribution plots, hypothesis tests and a simple next-day temperature forecasting model.

![Daily temperature](figures/01_temperature_timeseries.png)

## Repository contents

| Path | What it is |
|---|---|
| `weather_analysis.ipynb` | The full analysis notebook, with outputs |
| `data/delhi_daily_weather_raw.csv` | Raw download (1,827 days) |
| `data/delhi_daily_weather_clean.csv` | Cleaned data with derived columns (season, anomaly, outlier flags, wet day) |
| `figures/` | All charts as PNG |
| `requirements.txt` | Python packages |

## Dataset

- **Source:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api), based on ECMWF **ERA5** reanalysis. Licence: CC BY 4.0.
- **Location:** grid point nearest to New Delhi (28.61° N, 77.21° E). Elevation 214 m, timezone Asia/Kolkata.
- **Period:** 1 Jan 2020 – 31 Dec 2024 (1,827 days)
- **Variables:** daily max/min/mean temperature (°C), precipitation sum (mm), mean relative humidity (%), max wind speed at 10 m (km/h)
- **Download URL:**
  `https://archive-api.open-meteo.com/v1/archive?latitude=28.6139&longitude=77.2090&start_date=2020-01-01&end_date=2024-12-31&daily=temperature_2m_max,temperature_2m_min,temperature_2m_mean,precipitation_sum,relative_humidity_2m_mean,wind_speed_10m_max&timezone=Asia%2FKolkata&format=csv`

## Method

1. **Cleaning** (each step is logged in the notebook):
   - Parse dates and force numeric types.
   - Remove duplicate rows and dates.
   - Reindex to a full daily calendar so any missing day becomes visible.
   - Check physical validity: humidity within 0–100 %, rain ≥ 0, tmin ≤ tmean ≤ tmax, plausible temperature range.
   - Fill gaps of up to 3 days by time interpolation. A missing rain value is set to 0 only when both neighbouring days are dry.
   - Flag outliers in a seasonally aware way: a day's temperature counts as an outlier if it is more than 3 SD away from its day-of-year normal. Extreme rain uses Q3 + 3·IQR of wet days.
   - Outliers are **flagged, not removed**, because they are real weather events.
   - Result: the data had no missing, duplicate or invalid values. 8 temperature outliers and 10 extreme-rain days were flagged.
2. **EDA:**
   - Summary statistics, including skewness.
   - Monthly, seasonal and yearly tables.
   - Time-series plots, a seasonal-cycle overlay by year, and month × year heatmaps.
   - Histograms and box plots, plus a Spearman correlation matrix.
3. **Statistical tests:**
   - Linear trend of monthly temperature anomalies.
   - Welch's t-test with Cohen's d for monsoon vs non-monsoon humidity.
   - Spearman correlation between humidity and the daily temperature range.
4. **Model:** next-day mean temperature, predicted with linear regression (numpy least squares). Inputs are lagged temperatures, humidity, rain, wind and seasonal sine/cosine terms.
   - Split by time: train on 2020–2023, test on 2024.
   - Compared with persistence and climatology baselines.

## Key insights

**Data quality.** The ERA5-based data turned out clean: no missing days, duplicates or impossible values.
The cleaning pipeline still runs every check, so it will catch problems if the date range or city changes.
Eight temperature outliers and ten extreme-rain days were flagged but kept, because they are real events, not errors.

1. **The seasonal cycle dominates everything.** Monthly mean temperature runs from 12.3 °C in January to 32.9 °C in June,
   a 20 °C swing. The temperature histogram is bimodal (cool winter and hot summer), so one annual average describes little.
2. **The hottest time is May–June, before the monsoon, not July.** Once the monsoon arrives, temperatures drop about 3 °C and humidity jumps from about 40 % to 76–78 %.
   April is the driest month, with 31 % mean humidity and rain on only about 1 day.
3. **Rain is highly concentrated.** July–September brings **69 % of the year's rain**. More than half of monsoon days are wet (≥1 mm), against under 10 % in the post-monsoon months.
   Daily rain is extremely skewed (skew 8.4): most days are dry, and a few storms dominate the totals (up to 122.7 mm on 19 July 2021).
4. **Year-to-year variation is large.** Annual rain ranged from 585 mm (2020) to 1,101 mm (2024).
   Days at or above 40 °C ranged from 13 (2020) to 48 (2022); 2024 had 42 days and the period's hottest day (46.1 °C).
5. **The outliers match known events.** The coldest anomalies came on 19–20 May 2021 (about 10 °C below normal), on the same day as 98.7 mm of rain. That fits the remnants of Cyclone Tauktae reaching north India.
   Early May 2023 was also unusually cool and wet. The warmest anomalies came during the late-May 2024 heatwave (+7 °C).
6. **No significant warming trend over 5 years.** The monthly temperature anomaly shows +0.11 °C/year, but p = 0.32 and R² = 0.02.
   Five years is far too short to separate a climate trend from natural variability.
7. **Humidity strongly controls the day–night temperature range** (Spearman ρ = −0.72). Humid, cloudy days hold heat at night and block sun by day.
   Monsoon humidity (76.6 %) is far higher than in the rest of the year (57.7 %): Welch t = 26.4, p < 1e-100, Cohen's d = 1.22.
8. **Tomorrow's temperature is very predictable from today's, and hard to beat.** On unseen 2024 data:
   | Model | MAE |
   |---|---|
   | Climatology baseline | 2.07 °C |
   | Persistence (tomorrow = today) | 0.78 °C |
   | Linear regression | 0.76 °C |

   The regression is within ±1 °C on 72 % of days and within ±2 °C on 95 %. It only slightly beats persistence, so most of the skill comes from today's temperature itself.
   The temperature features are strongly correlated with each other, so read the individual coefficient sizes with caution.

**Limitations.** ERA5 is a ~25 km reanalysis grid, not a weather-station record. It smooths extremes: for example, the 46.1 °C maximum is below the highest values reported by Delhi stations in May 2024.
Five years is enough to describe seasonality, but not to draw climate-trend conclusions.

## Charts

| | |
|---|---|
| ![](figures/02_precip_humidity_timeseries.png) | ![](figures/03_seasonal_cycle_by_year.png) |
| ![](figures/04_month_year_heatmaps.png) | ![](figures/05_distributions.png) |
| ![](figures/06_monthly_boxplots.png) | ![](figures/07_correlations.png) |
| ![](figures/08_temperature_anomaly_trend.png) | ![](figures/09_forecast_model.png) |

## How to run

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook weather_analysis.ipynb
```
