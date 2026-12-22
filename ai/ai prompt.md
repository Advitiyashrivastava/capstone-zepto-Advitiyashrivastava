## **Task**

Calculate the SKU-level festive uplift ratios (R3) and category-level festive multipliers (R4), using the 12-week non-festive baseline (R2), for the Zepto SKU-level demand-forecasting project.

## **Context**

We have synthetic weekly sales data for 30 core SKUs across 6 categories. The dataset covers 144 weeks, from 2 January 2023 to 5 October 2025\.

The weekly demand table is named `weekly_demand`.

### **Available Tables and Columns**

**Table: weekly\_demand**

| Column | Data Type | Description |
| ----- | ----- | ----- |
| sku\_id | TEXT | Unique SKU identifier |
| week\_no | INTEGER | Sequential week number |
| week\_start | TEXT | Monday date of the week |
| is\_festive\_week | INTEGER | 1 \= Festive, 0 \= Non-festive |
| festival\_label | TEXT | Festival name or NULL |
| weekly\_units | REAL | Weekly demand calculated using R1 |
| price\_inr | INTEGER | SKU selling price in INR |

**Table: sku\_master**

| Column | Data Type | Description |
| ----- | ----- | ----- |
| sku\_id | TEXT | Unique SKU identifier |
| sku\_name | TEXT | Product name |
| category | TEXT | Product category |
| launch\_date | TEXT | SKU launch date |

## **Constraints**

1. Use only the columns listed above. Do not introduce external data or additional assumptions.  
2. Calculate the baseline (R2) for each SKU and target week W using weeks W-12 through W-1.  
3. Include only non-festive weeks where `is_festive_week = 0` in the baseline calculation.  
4. Calculate the baseline as the average of `weekly_units` across eligible non-festive weeks.  
5. A SKU qualifies only when it has at least 4 eligible non-festive weeks. Otherwise, classify it as a cold-start SKU and exclude it from the R3 and R4 calculations.  
6. Calculate festive uplift ratio (R3) as:  
   Festive uplift ratio \= Festive week's weekly\_units / Baseline units for that week.  
7. Calculate category-level festive multiplier (R4) as the mean R3 ratio across all qualifying SKUs in the same category and festival label.  
8. Include only festive weeks with `week_no` less than or equal to the specified forecast origin.  
9. Never use data after the forecast origin. This prevents data leakage.  
10. If a baseline is zero or unavailable, do not divide by zero. Report the issue.  
11. Do not replace missing sales values with zero.  
12. List assumptions instead of guessing. If information is unavailable, explicitly state that it cannot be determined from the provided columns.

## **Format**

Return the results in three clearly labelled sections:

### **1\. SKU-Level Baseline (R2)**

Output columns:

* sku\_id  
* week\_no  
* baseline\_units  
* n\_non\_festive\_weeks  
* qualifies

### **2\. SKU-Level Festive Uplift (R3)**

Output columns:

* sku\_id  
* category  
* festival\_label  
* week\_no  
* weekly\_units  
* baseline\_units  
* uplift\_ratio

### **3\. Category-Level Festive Multiplier (R4)**

Output columns:

* category  
* festival\_label  
* n\_observations  
* festive\_multiplier

Round numerical results to 4 decimal places.

At the end, provide a short list of assumptions, excluded SKUs, missing or invalid values, and any limitations.

