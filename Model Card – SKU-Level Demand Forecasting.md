**Model Card – SKU-Level Demand Forecasting**

**1\. Model Purpose**

This model forecasts weekly demand in units and estimated sales value in INR for 30 qualifying SKUs in one Mumbai dark-store cluster. It predicts demand for weeks 145–148 (6 October to 2 November 2025).

**2\. Data Used**

The model uses synthetic daily sales data covering 144 whole weeks, from 2 January 2023 to 5 October 2025\. Supporting datasets include the SKU master and festival calendar. The data is generated specifically for this assignment and is not actual Zepto sales data.

**3\. Forecasting Method**

1. Clean daily sales data by removing exact duplicates, standardising SKU IDs, converting prices and blanking invalid sales entries.  
2. Aggregate daily sales into weekly demand using SQL.  
3. Calculate SKU baselines using the average of the previous 12 non-festive weeks, requiring at least four valid weeks.  
4. Calculate category-level festive multipliers using historical festive-week demand ratios.  
5. Forecast the next four weeks by multiplying the SKU baseline by the applicable category festive multiplier.

**4\. Model Accuracy and Validation**

Backtesting was performed at origins 94, 113 and 134, producing 360 forecast observations.

* Overall model MAPE: \[MODEL\_MAPE\]%.  
* No-uplift baseline MAPE: \[BASELINE\_MAPE\]%.  
* Festive-week model MAPE: \[FESTIVE\_MAPE\]%.  
* Non-festive-week model MAPE: \[NON\_FESTIVE\_MAPE\]%.  
* Mean relative error (μ): \[MU\].  
* Standard deviation of relative error (s): \[SD\].  
* Observations within μ ± 1s: \[PERCENT\_1\]%.  
* Observations within μ ± 2s: \[PERCENT\_2\]%.  
* Backtest actuals inside forecast band: \[BAND\_COVERAGE\]%.

**5\. Drift Monitoring**

1. Monitor the latest four-week average APE. Trigger a model refit if it exceeds 1.5 times the overall backtest MAPE.  
2. Monitor non-festive weekly demand. Trigger a review if its latest four-week average differs by more than 20% from the corresponding historical baseline.  
3. Monitor festive uplift. Trigger a multiplier review if observed category-level festive uplift differs from the historical multiplier by more than 25%.

**6\. Limitations**

1. The dataset is synthetic and does not represent actual Zepto sales.  
2. Each festival has only two or three historical occurrences, limiting the reliability of festive multipliers.  
3. The model does not account for stockouts, promotions, competitor activity, inventory constraints or unexpected external events.

 

