**Decision Memo – Zepto SKU-Level Demand Forecast**

Mumbai Cluster Category Lead needs to finalise SKU-level purchase orders every week for the next four weeks so that festive demand is covered while minimising excess inventory and expiry risk.

**Headline**

The model forecasts demand for 30 qualifying SKUs across weeks 145–148 (6 October to 2 November 2025). The forecast totals \[TOTAL\_UNITS\] units, with an estimated sales value of INR \[TOTAL\_VALUE\]. The forecast accuracy band is \[LOWER\_UNITS\] to \[UPPER\_UNITS\] units.

**Context**

The model uses 144 weeks of synthetic historical sales data from 2 January 2023 to 5 October 2025\. It calculates SKU-level baselines using the preceding 12 non-festive weeks and applies category-level festive multipliers. Three newly launched SKUs (SKU031, SKU032 and SKU033) are excluded from the main forecast because they do not meet the four-week non-festive history requirement.

**Insight**

The five highest-value SKUs over the four-week forecast period are:

1. \[SKU NAME 1\] – INR \[VALUE 1\]  
2. \[SKU NAME 2\] – INR \[VALUE 2\]  
3. \[SKU NAME 3\] – INR \[VALUE 3\]  
4. \[SKU NAME 4\] – INR \[VALUE 4\]  
5. \[SKU NAME 5\] – INR \[VALUE 5\]

Peak demand is expected in week \[WEEK NUMBER\], with \[PEAK UNITS\] units, compared with \[OTHER WEEK UNITS\] units in week \[OTHER WEEK NUMBER\]. The three cold-start SKUs have a separate forecast value of INR \[COLD START VALUE\], which is not included in the main cluster forecast.

**Recommendation**

The Mumbai cluster inventory planner should prepare purchase orders by 5 October 2025, using the \[LOWER/CENTRAL/UPPER\] edge of the forecast band according to SKU perishability and replenishment flexibility. The category lead should review weekly sales against forecast demand and adjust subsequent orders when actual demand moves outside the estimated band. Where the synthetic data cannot explain demand variation, cause unknown.

 

