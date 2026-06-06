# 🫀 CDC Cardiovascular Disease Mortality Forecasting Using Prophet

## 📌 Project Overview

This project presents a county-level forecasting framework for predicting cardiovascular disease (CVD) mortality rates across the United States through 2030 using Meta Prophet.

The study analyzes historical cardiovascular mortality patterns from 2010–2020 and generates future mortality forecasts for more than 3,100 U.S. counties.

The forecasting pipeline includes data cleaning, exploratory data analysis (EDA), model validation, county-wise forecasting, risk assessment, and interactive geospatial visualizations.

---

## 🎯 Project Objectives

* Analyze historical cardiovascular disease mortality trends across U.S. counties.
* Forecast mortality rates through 2030 using Prophet.
* Evaluate forecasting performance using standard regression metrics.
* Identify high-risk counties projected to experience elevated mortality rates.
* Visualize county-level mortality patterns using interactive U.S. maps.

---

## 🗂 Dataset Information

**Source:** Centers for Disease Control and Prevention (CDC)

**Dataset:** Cardiovascular Disease Death Rates, Trends, and Excess Death Rates Among US Adults (35+) by County and Age Group

### Coverage

* 🇺🇸 3,142 U.S. Counties
* 📅 Years: 2010–2020
* 👥 Age Groups:

  * Ages 35–64 Years
  * Ages 65+ Years

---

## ⚙️ Methodology

### Phase 1 — Exploratory Data Analysis (EDA)

* Data profiling
* Missing value analysis
* Outlier detection
* County-wise trend analysis
* State-level comparisons
* Interactive visualizations

### Phase 2 — Data Cleaning & Preparation

* Data quality auditing
* Duplicate checks
* County FIPS standardization
* Missing value handling
* County completeness verification

### Phase 3 — Prophet Validation Strategy

Training Period:

2010–2018

Testing Period:

2019–2020

Evaluation Metrics:

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* MAPE (Mean Absolute Percentage Error)

### Phase 4 — County-Level Forecasting

* Separate forecasting models for:

  * Ages 35–64 Years
  * Ages 65+ Years
* Forecast Horizon:

  * 2021–2030

### Phase 5 — Risk Analysis

* Top 10 Highest-Risk Counties
* Top 10 Lowest-Risk Counties
* County Ranking Analysis

### Phase 6 — Interactive Geospatial Analytics

* U.S. County Choropleth Maps
* Forecast Heatmaps
* Spatial Mortality Distribution Analysis

---

## 📊 Model Performance

| Age Group        | MAE   | RMSE  | MAPE  |
| ---------------- | ----- | ----- | ----- |
| Ages 35–64 Years | 9.65  | 12.99 | 4.50% |
| Ages 65+ Years   | 44.69 | 56.18 | 2.61% |

### Key Finding

The Prophet model achieved low forecasting error across both age groups, indicating strong capability in capturing long-term county-level cardiovascular mortality trends.

---

## 📁 Project Outputs

### Forecast Files

* county_forecast_2030_35_64.csv
* county_forecast_2030_65_plus.csv

### Risk Assessment Files

* top10_high_risk_counties_35_64.csv
* top10_high_risk_counties_65_plus.csv

### Validation Results

* validation_metrics.csv

---

## 📈 Visualizations

* Interactive Plotly Dashboards
* Historical Mortality Trends
* Forecast Trend Analysis
* Top Risk County Rankings
* County-Level U.S. Heatmaps
* 2030 Mortality Forecast Maps

---

## 🛠 Technologies Used

* Python
* Meta Prophet
* Pandas
* NumPy
* Plotly
* Scikit-Learn
* Matplotlib
* Google Colab

---

## 🚀 Future Improvements

* Compare Prophet with ARIMA and LSTM models
* Incorporate socioeconomic and healthcare indicators
* Develop a web-based forecasting dashboard
* Extend forecasting beyond 2030

---

## 👨‍💻 Author

**Gaurav Kumar**

M.Sc. Artificial Intelligence

Computer Vision • Machine Learning • Data Analytics

GitHub: https://github.com/Gauravkumar8864

---

⭐ If you find this project useful, consider starring the repository.
