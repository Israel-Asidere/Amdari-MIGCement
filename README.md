Now I have a thorough picture of the notebook. Here's the GitHub project review:

---

# Cement Demand Forecasting for MIG (Midlands Infrastructure Group)

## 🏢 About MIG
Midlands Infrastructure Group (MIG) is a UK-based cement and construction services company operating across multiple sites and regions. Despite reliable supply chains, MIG faces a critical operational problem: poor forecast accuracy leading to costly stockouts that delay project schedules, and overstocking that drives up waste, excess inventory costs, and embodied carbon. This project was commissioned to build a data-driven forecasting system that gives MIG site-level visibility into future cement demand, so supply chain decisions can be made proactively rather than reactively. The goal is to reduce operational risk, cut waste, support sustainability targets, and strengthen MIG's competitive position in the UK construction sector.

---
<img width="855" height="378" alt="Image" src="https://github.com/user-attachments/assets/5a3e76e9-866f-40dd-876e-2686f9577a3d" />
> *Fig. 1 — Random Forest vs Actual*
<img width="861" height="375" alt="Image" src="https://github.com/user-attachments/assets/4d04067d-cf56-4034-b7ba-90d8b59aec9d" />
> *Fig. 1 — SARIMAX Forecast vs Actual*

## 📌 Project Overview
This project connects to a structured SQLite database (MIG_Cement_Records.db) joining an Operations table with a Sites table to produce a unified dataset covering daily cement consumption, planned pours, inventory movements, deliveries, silo capacity, weather conditions, and site behaviour across all MIG sites. A full EDA and data quality pipeline was built before two forecasting models were developed and compared: a **SARIMAX** time series model and a **Random Forest** regression model with extensive feature engineering. Models were evaluated using MAPE (Mean Absolute Percentage Error) and RMSE (Root Mean Squared Error) on an 80/20 train/test split.

**Key dataset features:**

| Feature | Description |
|---|---|
| planned_pour_tonnes | Scheduled cement volume per site per day |
| consumed_tonnes | Actual cement used (forecast target) |
| opening / closing inventory | Silo stock levels at start and end of day |
| deliveries_tonnes | Incoming cement deliveries |
| rain_mm / avg_temp_c | Weather conditions affecting pour activity |
| silo_capacity | Maximum storage per site |
| region / behavior | Site classification groupings |
| cement_type | Product type consumed |

**Engineered features added:**

- Lag features at 1, 3, and 7 days to capture recent consumption momentum
- Rolling mean (3-day) and rolling standard deviation (7-day) per site
- Temporal features including day of week, week of year, and month
- Interaction terms for rain and temperature crossed with planned pour volume
- Inventory gap and inventory ratio to reflect supply buffer at time of forecast
- Site average consumption as a baseline signal per location

**Operational KPIs computed per site:**

- Stockout rate (planned pour exceeds available inventory)
- Overcapacity rate (closing inventory exceeds silo capacity)
- Idle rate (no pour and no delivery activity)
- Waste risk rate (high silo fill with low upcoming demand)
- Pour disruption rate (pour planned but zero consumption recorded)

> **Visualisations included:** Missingness matrix and heatmap confirming data completeness · Boxplots of all numeric features for outlier detection · Top 15 sites by total cement consumption (bar chart, coloured by region) · Regional consumption horizontal bar chart · Top 10 sites by stockout rate and overcapacity rate · KPI comparison bar chart by site behaviour type · Cement type demand share pie chart · Monthly cement demand trend line · SARIMAX forecast vs actual line chart (SITE_001) · Random Forest forecast vs actual line chart (SITE_012) · Feature importances horizontal bar chart

---

## 💡 Key Findings and Recommendations

**Stockouts and overcapacity are site-specific problems, not system-wide ones.** The KPI summary reveals that a small number of high-risk sites drive the majority of stockout and overcapacity events. Prioritising forecasting effort and delivery scheduling at these sites will have the greatest operational impact.

**Planned pour volume is the strongest demand signal.** Feature importance from the Random Forest model shows that planned_pour_tonnes, alongside its weather interaction terms (rain_x_pour, temp_x_pour), are the top predictors of actual consumption. Improving the accuracy of pour planning upstream directly improves forecast accuracy downstream.

**Weather conditions materially affect consumption.** Rain and temperature interact with pour schedules in ways a naive forecast misses entirely. Integrating live or short-range weather forecasts into the demand model is a practical next step with measurable accuracy gains.

**Lag and rolling features significantly improve Random Forest performance.** The engineered version of the model with inventory gap, inventory ratio, and lag features outperformed the baseline, demonstrating that recent consumption history and current stock levels are highly informative inputs.

**SARIMAX captures weekly seasonality that tree-based models can miss.** The SARIMAX model with a 7-day seasonal order reflects the weekly rhythm of construction site activity. For sites with strong and consistent weekly patterns, SARIMAX provides interpretable forecasts that non-technical stakeholders can act on directly.

**Top 5 sites account for a disproportionate share of total consumption.** These high-volume sites represent the highest return on investment for more granular, site-specific models and tighter delivery scheduling.



> **Visualisations to add:** Side-by-side MAPE and RMSE bar chart comparing SARIMAX vs Random Forest across multiple sites · Rolling forecast error chart showing model accuracy over time · Heatmap of stockout rate by site and month to identify seasonal risk clusters · Scatter plot of forecast error vs planned pour volume to identify where the model struggles most · Site-level inventory simulation chart showing projected silo levels under the forecast vs actual deliveries
