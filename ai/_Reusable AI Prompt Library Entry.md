# **D3 – Reusable AI Prompt Library Entry**

## **Name**

SKU-Level Festive Uplift Calculation and SQL Validation

## **Use When**

Use this prompt when calculating SKU-level festive uplift ratios (R3) and category-level festive multipliers (R4) using the 12-week non-festive baseline (R2) in the Zepto demand-forecasting project.

## **Inputs**

* {weekly\_table}: Name of the cleaned weekly demand table.  
* {sku\_table}: Name of the SKU master table.  
* {forecast\_origin}: Last historical week allowed for calculations.  
* {target\_week}: Festive week for which uplift is required.  
* {festival\_label}: Name of the festival.  
* {baseline\_window}: Previous 12 weeks.  
* {minimum\_weeks}: Minimum 4 eligible non-festive weeks.

## **Prompt**

You are a SQL data analyst working on SKU-level demand forecasting.

Calculate the SKU-level festive uplift ratio and category-level festive multiplier using the supplied tables.

Follow these instructions strictly:

1. Use only the columns listed in the supplied table schemas. Do not invent columns or table names.  
2. Normalize SKU identifiers using TRIM and UPPER before joining raw tables.  
3. Check for and remove exact duplicate records before aggregating sales.  
4. Treat sales quantities above 1,000 as invalid entry errors and convert them to NULL. Do not replace missing values with zero.  
5. Calculate the baseline using the previous 12 weeks, excluding all festive weeks with `is_festive_week = 0`.  
6. Include only SKUs with at least four valid non-festive weekly observations.  
7. Calculate the SKU-level festive uplift ratio:  
   R3 \= Festive weekly units / SKU baseline units.  
8. Calculate the category-level festive multiplier as the arithmetic mean of individual qualifying SKU uplift ratios.  
9. Verify the target week against `calendar.csv`. Do not confuse a festival run-up week with the actual festival week.  
10. Use no data after the forecast origin to avoid data leakage.  
11. Check for NULL values, zero baselines, incorrect joins and missing SKUs.  
12. Provide evidence for every identified data-quality issue using SQL queries or numerical results.  
13. Do not fabricate query results. If a value cannot be calculated, explain why.

## **Check Before Sending**

* Have SKU IDs been normalized using TRIM and UPPER?  
* Have exact duplicate records been removed?  
* Have sales values above 1,000 been converted to NULL?  
* Have missing sales values remained NULL rather than becoming zero?  
* Have festive weeks been excluded from the baseline?  
* Have at least four eligible non-festive weeks been checked for each SKU?  
* Has the correct festival week been verified using the calendar?  
* Has uplift been calculated at SKU level before category aggregation?  
* Has data after the forecast origin been excluded?  
* Have zero baselines and missing values been handled?  
* Have SQL results been checked against the source tables?  
* Have all assumptions and limitations been documented?

## **Last Updated**

21 December 2026

