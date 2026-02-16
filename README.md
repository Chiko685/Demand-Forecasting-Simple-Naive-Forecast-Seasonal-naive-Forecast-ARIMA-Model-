
## 📌 Project Overview
This project aims to analyze historical sales data to build an accurate demand forecasting model. The analysis follows a rigorous data science workflow, from preprocessing and stationarity testing to model evaluation using baseline and advanced time series techniques. The goal is to provide data-driven insights for inventory management or supply chain planning.

## 📊 Workflow & Methodology

### 1. Data Preprocessing
  * To reduce noise and highlight long-term patterns, the data granularity is adjusted.

  * Granularity Change: Raw transactional or daily data is resampled to a monthly level.

  * Aggregation: Sales and profit data are aggregated (summed) to create a consistent monthly time series.

### 2. Stationarity Analysis

  * Before modeling, the data is checked for stationarity, a key requirement for many time series models.

  * ADF Test: The Augmented Dickey-Fuller (ADF) test is used to check for the presence of a unit root.

  * Results: In this project, the ADF test yielded a p-value of 0.000039, which is much lower than 0.05.

  * Conclusion: The null hypothesis is rejected, meaning the data is stationary and ready for ARIMA modeling.

### 3. Feature Engineering & Lag Analysis

  * Differencing: Used to transform non-stationary data by subtracting the previous observation from the current one.

  * ACF Plot: The Autocorrelation Function (ACF) plot is utilized to detect seasonality and identify the Moving Average (q) parameter for the ARIMA model.

## 🤖 Forecasting Models

A. Naive Forecast (Baseline)
   
    - Concept:
     The simplest forecasting method, assuming that future demand will be exactly the same as the last observed value (yt+ 1 = yt).
     
    - Implementation:
      Achieved in Python using the .shift(1) method to align current observations with the next time period.
      
    - Purpose: Acts as a basic benchmark; more complex models must outperform this to prove their value.
    
 <img width="1384" height="686" alt="image" src="https://github.com/user-attachments/assets/6fdb0926-0aeb-4290-ac59-205a7ddc0b7f" />



B. Seasonal Naive Forecast

    - Concept: This model accounts for seasonality by assuming the forecast for today is equal to the value from the same season in the previous cycle (e.g., this December's sales will equal last December's).
    
    - Application: Highly effective for monthly data that shows consistent seasonal peaks or troughs.
    
    - Python Logic: Typically implemented using .shift(12) for monthly data to capture year-over-year patterns.
    
<img width="692" height="338" alt="Screenshot 2026-02-16 at 19 45 48" src="https://github.com/user-attachments/assets/afc09230-2b78-4416-8286-f23b39b51020" />

C. ARIMA Model

    - Components: Combines AutoRegressive (p), Integrated (d), and Moving Average (q) components to capture trends and noise.
    
    - Optimization: Model parameters (p, d, q) are carefully selected based on the ADF Test for stationarity and the ACF/PACF plots to identify correlation lags.
    
    - Capability: Unlike the Naive models, ARIMA can mathematically model the underlying trend and autocorrelation in the series.
    
<img width="692" height="338" alt="Screenshot 2026-02-16 at 19 46 07" src="https://github.com/user-attachments/assets/46a46289-ed20-4329-8725-bf316156aa84" />

## 📈 Model Evaluation
<img width="1700" height="825" alt="image" src="https://github.com/user-attachments/assets/a2a4445e-1856-4ec0-94b6-da47cddbc5ca" />

  * Time Series Cross-Validation
    
Strategy: The data is split into a Training Set (historical data) and a Test Set (the last 12 months of the series).

Evaluation Metrics: To measure prediction error and compare the Naive vs. ARIMA performance, we calculate:

    - MAE (Mean Absolute Error): Measures the average magnitude of errors.

    - RMSE (Root Mean Squared Error): Penalizes larger errors more heavily.


## 🛠️ Tools Used
Python: Core programming language.

Pandas: Data manipulation and resampling.

Statsmodels: ADF testing, ACF plots, and ARIMA modeling.

Matplotlib/Seaborn: Data visualization.


## Counclusion 
Based on the evaluation metrics (RMSE and MAE), the Seasonal Naive Forecast demonstrates the best overall performance among the models tested. It achieves the lowest RMSE (4473.38) and the lowest MAE (3747.03), indicating that it most accurately captures the underlying demand pattern compared to the Simple Naive and ARIMA(13,0,5) models.

<img width="692" height="158" alt="Screenshot 2026-02-16 at 20 10 13" src="https://github.com/user-attachments/assets/12bfee71-f536-4650-a9f4-4444d7dcbfed" />
