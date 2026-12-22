**Audit of the eight errors**

| \# | Quoted claim | Correct statement | Error type |
| :---- | :---- | :---- | :---- |
| 1 | "The file holds 20,702 orders" | 20,702 is the raw row count. It includes 240 exact duplicates and 30 test records. The file holds 20,432 real order records, of which 19,772 were delivered and 660 cancelled. The date range, 2 to 29 November 2026, is correct. | Wrong population (duplicates and test rows not removed) |
| 2 | "Mumbai delivered 3,380 orders" | Mumbai delivered 9,947 orders (Bengaluru 9,825). | Wrong figure |
| 3 | "Average customer satisfaction is 4.2 out of 5" | There is no satisfaction or rating column, so this cannot be computed. | Fabricated or unsupported figure |
| 4 | "The average delivery takes 7.7 minutes, so the 10-minute promise is met for almost every order" | The mean is 7.68 minutes, so the number is right, but the conclusion is wrong. Only 84.26% of delivered orders are on time. 3,113 were late, and 173 sit at exactly 10.0 minutes. | Faulty inference (average used for a per-order threshold) |
| 5 | "The fastest delivery took 1.0 minute, a new record" | The 1.0 comes from the test records, which all have delivery\_minutes \= 1.0. In the clean delivered data the fastest is 2.6 minutes. Nothing in the data supports "record" either. | Data quality (test records) and unsupported claim |
| 6 | "Compliance fell from 86.5% in week 1 to 81.3% in week 4, a 12-point drop" | Both percentages are right, but the fall is 5.25 percentage points (about 6.1% in relative terms), not 12\. | Arithmetic error |
| 7 | "Late deliveries are caused by a shortage of riders" | The data has no rider, weather or staffing columns, so this cause cannot be shown. It can only be labelled a Hypothesis, or "cause unknown". | Unsupported causal claim |
| 8 | "Delays are skyrocketing everywhere, so the worst cluster should be closed" | The fall is not everywhere. Outside Evening, compliance is flat (92.29% in week 1, 92.44% in week 4), while Evening fell from 75.81% to 64.91%. Whitefield, the worst cluster, also has the smallest fall of all 8 clusters (3.30 points). Nothing here supports closing it. | Overgeneralisation and unsupported recommendation |

 

