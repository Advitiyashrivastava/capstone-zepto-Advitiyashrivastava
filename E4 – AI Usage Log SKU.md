# **E4 – AI Usage Log**

**Project:** Zepto – SKU-Level Demand-Forecasting Model  
**Program:** Applied AI & Data Intelligence – Vishlesan i-hub, IIT Patna

## **1\. AI Tool Used**

**Tool:** ChatGPT (OpenAI)

AI assistance was used to understand the project requirements, develop Python and SQL code, explain forecasting concepts, identify possible coding errors and prepare documentation.

## **2\. AI Usage by Task**

| Task | What I Asked AI | What I Checked | What I Changed |
| ----- | ----- | ----- | ----- |
| A1 – Data Cleaning | How to remove duplicates, standardise SKU IDs, clean prices and handle missing sales values using pandas. | Checked row counts, distinct SKU IDs, blank values and duplicate records against acceptance criteria. | Adjusted cleaning operations to follow the required order and preserve missing sales as blank. |
| A2 – Weekly Demand | How to calculate weekly demand using SQL and join the calendar table. | Checked weekly row count, SKU coverage and weekly demand calculations. | Ensured weekly demand followed the 7 × average non-blank daily units formula. |
| B1 – Forecast Functions | How to calculate rolling baselines and historical festive multipliers. | Checked the 12-week lookback, minimum four non-festive weeks and forecast origin. | Restricted calculations to historical information available at each origin. |
| B2 – Four-Week Forecast | How to generate SKU-level forecasts and calculate INR values. | Checked forecast weeks, SKU count and festive labels. | Adjusted output columns and saved the forecast to the required CSV file. |
| B3 – SQL Ranking | How to rank SKUs by four-week INR value using SQL window functions. | Checked category ranking and category value shares. | Used ranking and window-sum calculations to produce category-level results. |
| C1 – Backtesting | How to run forecasts at historical origins and calculate absolute percentage error. | Checked actual demand, forecast values and origin-specific historical data. | Ensured no future information was used at each backtest origin. |
| C2 – Accuracy | How to calculate MAPE overall, by festive status and by category. | Compared model errors against the no-uplift baseline. | Organised the accuracy results into separate tables. |
| C3 – Accuracy Band | How to calculate relative error, standard deviation and forecast uncertainty bands. | Checked the mean, standard deviation and empirical-rule coverage. | Added lower and upper forecast bounds to the forecast output. |
| D1 – Prompt Design | How to structure a Task/Context/Constraints/Format prompt. | Checked that the prompt included the required tables, columns and forecasting rules. | Added explicit constraints and instructed the AI not to guess missing information. |
| D2 – Draft Audit | How to identify SQL errors in the supplied AI-generated query. | Checked joins, duplicate handling, aggregation, baseline periods and festive filtering. | Corrected the query using the cleaned weekly demand table. |
| E1 – Decision Memo | How to structure a concise inventory recommendation. | Checked all reported numbers against the forecast CSV files. | Revised recommendations to match forecast values and uncertainty bands. |
| E3 – Cold-Start | How to forecast SKUs with insufficient historical demand. | Checked sample size, category multipliers and confidence interval calculations. | Used SKU-specific non-festive baselines and documented the limitations. |
| E5 – Repository Quality | How to organise the repository and document the execution sequence. | Checked filenames, folder structure and relative paths. | Organised the project into the required folders and documented the run order. |

## **3\. Human Verification**

AI-generated suggestions were treated as drafts rather than automatically correct answers.

The following checks were performed:

* Compared generated code with the assignment's reference definitions.  
* Checked calculations against the specified acceptance criteria.  
* Verified that missing sales values were not converted to zero.  
* Checked that forecast calculations did not use future information.  
* Reviewed SQL joins, aggregations and window functions.  
* Checked that all monetary values were represented in INR.  
* Reviewed generated documentation for consistency with CSV outputs.

## **4\. Analysis Limits**

The dataset is synthetic and does not represent actual Zepto sales. It cannot establish real customer behaviour, actual stock availability, supplier lead times, promotions, competitor activity or stockout-related lost sales. It also cannot establish the actual demand response to future festivals. Each festival has only two or three historical occurrences, limiting the reliability of estimated festive multipliers. The model therefore demonstrates a forecasting methodology rather than providing verified operational purchasing recommendations.

## **5\. Responsibility Statement**

AI was used as an assistance tool for coding, explanations and documentation. All submitted code, SQL queries, calculations and interpretations must be reviewed and verified by the project author before submission.

